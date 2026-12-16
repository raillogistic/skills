# Backend Models, `GraphQLMeta`, Queries, Filters & Nested Writes

Use this reference when exposing a Django model to GraphQL, shaping its queries/filters/ordering, adding computed fields, or controlling CRUD and nested relation mutations.

---

## 1. Model Discovery & Schema Wiring

Any model in `INSTALLED_APPS` is auto-discovered into GraphQL schemas unless excluded.

- **Global defaults:** `RAIL_DJANGO_GRAPHQL` in settings (`schema_settings`, `query_settings`, `filtering_settings`, `mutation_settings`, `performance_settings`, `security_settings`).
- **Named endpoints/schemas:** `RAIL_DJANGO_GRAPHQL_SCHEMAS` overrides global defaults per schema (e.g., `"auth"` for public login/refresh, `"gql"` for authenticated API, `"graphiql"` for dev).
- **Hide an internal/join model:** add `"app_label.ModelName"` to `schema_settings.excluded_models` (or exclude whole apps via `excluded_apps`).
- **Unmanaged models (`managed = False`):** queries are generated, CRUD mutations are automatically skipped.
- **Bulk mutations:** off by default (`mutation_settings.generate_bulk = False`); enable globally or allowlist specific models via `bulk_include_models`.
- **CamelCase:** `auto_camelcase = True` by default — Python `snake_case` fields/args become `camelCase` in GraphQL.

---

## 2. Declarative Model Config (`class GraphQLMeta`)

Subclass `rail_django.core.meta.GraphQLMeta` (usually aliased `GraphQLMetaBase`) inside the Django model.

```python
from rail_django.core.meta import GraphQLMeta as GraphQLMetaBase

class ProductCategory(models.Model):
    lot = models.ForeignKey("catalog.ProcurementLot", on_delete=models.PROTECT, related_name="categories")
    name = models.CharField(max_length=255)
    created_at = models.DateTimeField(auto_now_add=True)

    class GraphQLMeta(GraphQLMetaBase):
        fields = GraphQLMetaBase.Fields(
            # include=[...],           # optional allow-list
            exclude=["internal_hash"], # hidden from queries AND mutations
            read_only=["created_at"],  # queryable, stripped from mutation inputs
            write_only=[],             # accepted in mutations, hidden from object type
        )
        filtering = GraphQLMetaBase.Filtering(
            quick=["name", "lot__code"],          # fields searched by `quick` arg (default: icontains)
            # fields={"name": GraphQLMetaBase.FilterField(lookups=["icontains", "eq"])},  # optional allow-list
            presets={"active_only": {"is_active": {"eq": True}}},
        )
        ordering = GraphQLMetaBase.Ordering(
            allowed=["name", "created_at"],       # omit to allow model fields; defaults fall back to Meta.ordering / -pk
            default=["name"],
        )
        resolvers = GraphQLMetaBase.Resolvers(
            queries={"list": "resolve_visible_queryset", "retrieve": "resolve_visible_queryset"}
        )
        relations = {
            "lot": GraphQLMetaBase.FieldRelation(style="id_only"),
        }
```

> **Note:** `access` (RBAC roles, operation guards, field guards) and `abac_policies` also live in `GraphQLMeta` — see `backend-actions-security.md`.

---

## 3. What You Get Automatically (Do Not Hand-Code)

### Synthetic Fields on Every Model Type (`{Model}Type`)
- `id` (Relay global ID) and `pk` (raw primary key).
- `desc` (`str(instance)`).
- `rowPermissions { canUpdate canDelete updateReason deleteReason }`.
- Choice fields stay **raw `String` values** (never Graphene Enums) so forms submit cleanly; `<field>Desc` auto-exposes `get_<field>_display()`.
- Reverse/M2M relations auto-expose `<rel>Count` (`Int`) and `<rel>Stats` (numeric `<field>Sum`, `<field>Avg`, `<field>Min`, `<field>Max`, `<field>Count`, `<field>DistinctCount`).
- `django-simple-history` models also expose `instanceId` and `historyChanges`.

### Computed Output Fields
- **`@property` with return type hint:** auto-exposed on `{Model}Type` for simple derived values.
- **`@field(type=..., title=...)`** (from `rail_django.core.decorators`): use when you need `info`, a custom `graphene.ObjectType`/`List`, or a UI display title. Accepts `(self)` or `(self, info)`.

```python
from rail_django.core.decorators import field
import graphene

@field(type=graphene.Boolean, title="Peut participer")
def can_participate(self, info):
    return self.is_active and not self.is_restricted(info)
```

### Auto-Generated Queries (for model `PurchaseOrder` -> `purchaseOrder`)

| Purpose | Query Name | Key Arguments | Returns |
|---|---|---|---|
| Fetch one | `purchaseOrder` | `id: ID!` | `PurchaseOrderType` (or `null`) |
| Flat list | `purchaseOrderList` | `where`, `orderBy`, `quick`, `presets`, `savedFilter`, `include`, `offset`, `limit`, `distinctOn` | `[PurchaseOrderType]` |
| Paginated list | `purchaseOrderPage` | `page`, `perPage`, `where`, `orderBy`, `quick`, `presets`, `savedFilter`, `include`, `skipCount`, `countMode` (`"exact"`\|`"auto"`), `distinctOn` | `{ items, pageInfo { totalCount pageCount currentPage perPage hasNextPage hasPreviousPage countIsEstimated } }` |
| Facet / bucket counts | `purchaseOrderGroup` | `groupBy: String!` (supports `fk__field`, rejects M2M), `where`, `limit` | `[{ key, label, count }]` |

- **Extra Django managers** (non-default, not `objects`) append `By{ManagerPascal}` (e.g., `purchaseOrderListByActive`). History managers only generate `{model}PageBy{HistoryManager}`.

### Auto-Generated Mutations

| Purpose | Mutation Name | Arguments | Return Shape |
|---|---|---|---|
| Create | `create{Model}` | `input: Create{Model}Input!` | `{ ok, object, errors { field message code severity details } }` |
| Update | `update{Model}` | `id: ID!, input: Update{Model}Input!` | `{ ok, object, errors { ... } }` (partial update; all fields optional) |
| Delete | `delete{Model}` | `id: ID!` | `{ ok, object, errors { ... } }` |
| Bulk create | `bulkCreate{Model}` | `inputs: [Create{Model}Input!]!` | `{ ok, objects, errors { ... } }` (atomic transaction) |
| Bulk update | `bulkUpdate{Model}` | `inputs: [BulkUpdate{Model}Input!]!` (`{ id, data }`) | `{ ok, objects, errors { ... } }` (atomic transaction) |
| Bulk delete | `bulkDelete{Model}` | `ids: [ID!]!` | `{ ok, objects, errors { ... } }` (atomic transaction) |

---

## 4. Filtering (`where`, `quick`, `presets`, `@filter`)

Queries use **Prisma/Hasura-style typed `where` inputs** (`{Model}WhereInput`).

- **Combinators:** `AND: [WhereInput!]`, `OR: [WhereInput!]`, `NOT: WhereInput`.
- **String operators:** `eq`, `neq`, `contains`, `icontains`, `startsWith`, `istartsWith`, `endsWith`, `iendsWith`, `in`, `notIn`, `isNull`, `regex`, `iregex`.
- **Number (`Int`/`Float`) operators:** `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `in`, `notIn`, `between: [min, max]`, `isNull`.
- **Boolean / ID / UUID:** `eq`, `neq` (ID/UUID), `in`, `notIn`, `isNull`.
- **Date / DateTime:** `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `between`, `isNull`, `year`, `month`, `day`, `weekDay`, `date`/`hour` (DateTime), plus relative flags: `today`, `yesterday`, `thisWeek`, `pastWeek`, `thisMonth`, `pastMonth`, `thisYear`, `pastYear`.
- **Relations:** filter through nested relation objects (`supplier: { name: { icontains: "rail" } }`), quantifiers (`_some`, `_every`, `_none`), and counts (`<rel>Count: { gte: 1 }`).
- **Quick search:** pass `quick: "term"` — searches `GraphQLMeta.filtering.quick` fields (or auto-detected text fields if unset).
- **Important trap:** setting `filtering.fields = {...}` turns it into an **allow-list** — any model field omitted from `filtering.fields` disappears from `WhereInput`. Leave `filtering.fields` empty unless you intentionally want to restrict filterable fields.

### Custom Filter Method (`@filter`)
Use when filtering needs subqueries, `Exists`, or domain logic that doesn't map to one column. The decorator registers a staticmethod automatically into `GraphQLMeta.filtering.custom`.

```python
import django_filters
from rail_django.core.decorators import filter

@filter(name="restricted", filter_type=django_filters.BooleanFilter)
def filter_restricted(queryset, value):
    ids = SupplierSanction.objects.filter(status="active").values("supplier_id")
    return queryset.filter(pk__in=ids) if value else queryset.exclude(pk__in=ids)
```

---

## 5. Nested Writes & Locking Down Relations

All FK, OneToOne, M2M, and reverse relations accept **unified relation input objects** in `create` / `update` mutations:

- **Singular (`FK` / `O2O`):** `{ connect: ID, disconnect: Boolean, set: ID, create: CreateChildInput, update: UpdateChildInput }`
- **Plural (`M2M` / reverse FK):** `{ connect: [ID], disconnect: [ID], set: [ID], create: [CreateChildInput], update: [UpdateChildInput] }`
- **Execution order:** `set` → `disconnect` → `connect` → `create` → `update`.
- Reverse nested `create` inputs automatically omit the parent FK field.

### Always Lock Down Relations You Don't Want Inline-Mutated
By default, unified relation inputs allow `connect`, `create`, `update`, `disconnect`, and `set`. Restrict them explicitly in `GraphQLMeta.relations`:

```python
disabled = GraphQLMetaBase.RelationOperation(enabled=False)

# 1. Reference lookup only (connect existing, never create/edit target via parent)
ref_only = GraphQLMetaBase.FieldRelation(style="id_only")
# or fine-grained:
ref_m2m = GraphQLMetaBase.FieldRelation(
    create=disabled, update=disabled,
    connect=GraphQLMetaBase.RelationOperation(enabled=True),
    disconnect=GraphQLMetaBase.RelationOperation(enabled=True),
    set=GraphQLMetaBase.RelationOperation(enabled=True),
)

# 2. Parent owns children (attach or create children, block bulk set/update)
child_rel = GraphQLMetaBase.FieldRelation(update=disabled, set=disabled, disconnect=disabled)

# 3. Completely read-only reverse relation (combine with fields.read_only=[...])
ro_rel = GraphQLMetaBase.FieldRelation(
    connect=disabled, create=disabled, update=disabled, disconnect=disabled, set=disabled
)
```

---

## 6. Validation, Queryset Scoping & Pipeline Hooks

- **Model validation (`clean()` / `ValidationError`):** Raise `django.core.exceptions.ValidationError({"field": "message"})` in `clean()` or `save()` — the mutation pipeline converts it automatically into structured `errors: [{ field, message, code }]` with `ok: false` and rolls back the transaction.
- **Row-level queryset scoping (`resolvers`):** Attach a `@staticmethod` to `GraphQLMeta.resolvers.queries` for `"list"` and `"retrieve"` (also applied to grouping queries):
  ```python
  class GraphQLMeta(GraphQLMetaBase):
      resolvers = GraphQLMetaBase.Resolvers(
          queries={"list": "resolve_visible_queryset", "retrieve": "resolve_visible_queryset"}
      )

  @staticmethod
  def resolve_visible_queryset(queryset, info, **kwargs):
      user = getattr(info.context, "user", None)
      return queryset.filter(department=user.department) if user else queryset.none()
  ```
- **Mutation pipeline hooks (`pipeline`):** Only reach for `GraphQLMeta.Pipeline(extra_steps=[...], create_steps=[...], update_steps=[...], delete_steps=[...], skip_steps=[...])` when you need cross-cutting mutation steps beyond Django's `clean()`/`save()` or services. Standard pipeline order: `Authentication -> ModelPermission -> (InstanceLookup) -> OperationGuard -> ABAC -> Sanitization -> EnumNormalization -> RelationOps -> ReadOnlyFilter -> CreatedBy -> TenantInjection -> Validation -> NestedValidation -> Execution -> Audit`.

---

## 7. Quick Verification

After adding/editing models or `GraphQLMeta`:
```bash
python manage.py check
python manage.py makemigrations --check --dry-run
```
Then confirm the schema builds with your model fields/queries by running your app's GraphQL test suite or `npm run schema` from the frontend.
