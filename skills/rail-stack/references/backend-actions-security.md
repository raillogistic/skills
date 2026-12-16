# Backend Custom Logic, Actions, RBAC & Access Control

Use this reference when adding domain actions, custom GraphQL queries/mutations, or configuring role, operation, object, and field security.

---

## 1. Where Should Custom Logic Go?

| Need | Use | Why |
|---|---|---|
| One-click confirm action on one record (approve, validate, cancel) | `@confirm_action(...)` on the model | Auto-generates mutation + confirm dialog metadata for `CustomConfirmMutation` / `CustomMutationAction` |
| Small parameterized action on one record (schedule, reject with reason) | `@action_form(...)` on the model | Method signature builds input type + dialog form metadata automatically |
| Complex single-record mutation (custom `InputObjectType` or `Upload`) | `@mutation(input_type=..., access_resolver=...)` on the model | Keeps record lookup, row lock, audit, and atomic rollback automatic |
| Multi-model workflow, batch orchestration, or no target `id` | Standalone `graphene.Mutation` in `schema_settings.mutation_extensions` | Full control over args, files, and response fields |
| Custom read aggregation, preview, or cross-model report | Standalone `graphene.ObjectType` in `schema_settings.query_extensions` | Clean typed query without polluting a single model |
| Per-record UI button visibility (`canSubmit`, `canCancel`) | `@field(type=graphene.Boolean)` in a model `PermissionsMixin` | Reuses the exact same Python predicates as mutations, queried per row |

---

## 2. Model Method Mutations (`@mutation`, `@confirm_action`, `@action_form`)

Import from `rail_django.core.decorators`:

```python
from datetime import date
from django.core.exceptions import ValidationError
from rail_django.core.decorators import action_form, confirm_action, custom_mutation_name, mutation

class PurchaseOrder(models.Model):
    @confirm_action(
        title="Valider le bon",
        message="Confirmer la validation ?",
        confirm_label="Valider",
        severity="destructive",
        roles=["bc_supervisor"],
    )
    def validate(self, context=None) -> bool:
        user = getattr(context, "user", None)
        ...
        return True

    @action_form(title="Planifier", submit_label="Planifier", permissions=["purchasing.change_purchaseorder"])
    def schedule(self, planned_start: date, notes: str = "") -> bool:
        ...
        return True

    @mutation(input_type=ImportWorkbookInput, access_resolver=can_import_workbook)
    def import_workbook(self, file, apply: bool = False) -> dict:
        ...
```

### Key Runtime Rules
- **Generated name:** `{methodCamel}{ModelName}` (e.g. `validatePurchaseOrder`). Override with `@custom_mutation_name("customName")`.
- **Arguments:** always `id: ID!` plus `input: {Model}{Method}Input!` when the method takes parameters (or `input_type=...`).
- **`context` parameter:** naming a parameter `context` injects `info.context` (the Django request) automatically and excludes `context` from the GraphQL input type.
- **Return shape:** `{ ok: Boolean, result: <return_type or Boolean>, errors: [MutationError] }`. If the method returns a Django `Model`, `rail-django` automatically calls `full_clean()` and `save()`.
- **Transactions & errors:** atomic by default (`@transaction.atomic`); raising `ValidationError` rolls back and populates structured `errors`.
- **Hidden methods:** decorate helper methods with `@private_method` if needed so they are never exposed.
- **Decorator access options:** `permissions=[...]`, `roles=[...]`, `access_resolver=fn`, `match="all"|"any"` (default `"all"`).
  - `access_resolver` receives any subset of `(user, info, instance, input, input_data, model, method, root)` and returns `bool` or `{"allowed": bool, "reason": str}`.
- **Guard trap:** Before calling the decorator's access check, `rail-django` ALSO enforces `GraphQLMeta.access.operations[inferred_op]` where `inferred_op` is `"create"` (prefixes `create`/`add`/`import`), `"delete"` (`delete`/`remove`/`archive`), or `"update"` (everything else, including `@confirm_action`). If a role can run `approve` on a model without general `update` rights, allow that mutation in the `update` guard (e.g. check `getattr(info, "field_name", "")`) or grant the role on `"update"` with a condition.

---

## 3. Standalone GraphQL Extensions (`query_extensions` / `mutation_extensions`)

Register dotted paths in `RAIL_DJANGO_GRAPHQL["schema_settings"]`:
```python
"query_extensions": ["apps.purchasing.queries.PurchasingQueries"],
"mutation_extensions": ["apps.purchasing.mutations.PurchasingMutations"],
```

- **Auth is manual here:** standalone extensions do NOT inherit `GraphQLMeta` guards — check `info.context.user` and your app's `access_control` predicate at the top of every `resolve_*` / `mutate`.
- **File uploads:** import `Upload` from `rail_django.generators.types.constants` (never redefine if avoidable) for multipart GraphQL uploads.
- **Keep business logic in `services/`:** thin GraphQL resolver/mutation → `transaction.atomic()` → service function → return `{ ok, ..., errors }`.

---

## 4. `GraphQLMeta.access` (Roles, Operation Guards, Field Guards)

Centralize shared roles and a `build_operation_guards(...)` helper in `apps/access_control.py`, and put app-specific guards in `apps/<app>/access_control.py`.

```python
from rail_django.core.meta import GraphQLMeta as GraphQLMetaBase

class SupplierIntakeBatch(models.Model):
    class GraphQLMeta(GraphQLMetaBase):
        access = GraphQLMetaBase.AccessControl(
            roles=SUPPLIER_ROLES,             # dict[str, GraphQLMeta.Role]
            operations={
                "*": GraphQLMetaBase.OperationGuard(roles=READ_ROLES, require_authentication=True),
                "list": GraphQLMetaBase.OperationGuard(roles=READ_ROLES),
                "retrieve": GraphQLMetaBase.OperationGuard(roles=READ_ROLES),
                "create": GraphQLMetaBase.OperationGuard(roles=MANAGER_ROLES, condition=in_purchasing_dept, match="any"),
                "update": GraphQLMetaBase.OperationGuard(roles=MANAGER_ROLES, condition=can_update_batch, match="all",
                                                         deny_message="Acces refuse."),
                "delete": GraphQLMetaBase.OperationGuard(roles=["admin_system"]),
                "history": GraphQLMetaBase.OperationGuard(roles=["history_auditor"]),
            },
            fields=[
                GraphQLMetaBase.FieldGuard(field="*", access="write", condition=intake_write_access),
                GraphQLMetaBase.FieldGuard(field="internal_cost", access="read", visibility="masked",
                                           mask_value=None, roles=["dfc_manager"]),
            ],
        )
```

### Critical Rules & Traps

1. **Roles = Django `Group` names:** `role_manager.get_user_roles(user)` reads `user.groups.values_list("name", flat=True)` plus `"superadmin"` (`is_superuser`) and `"admin"` (`is_staff`). `GraphQLMeta.Role(name=..., permissions=[...], parent_roles=[...])` registers role metadata and permission inheritance.
2. **OperationGuard replaces Django model perms:** When `access.operations` defines an operation (or `"*"`), it replaces the default `<app>.<add|change|delete|view>_<model>` check for that operation. Superusers bypass `OperationGuard`.
3. **`match` defaults to `"any"` (OR):** In `OperationGuard`, supplying both `roles=[...]` AND `condition=fn` passes if **either** succeeds unless you set `match="all"`.
4. **Two DIFFERENT condition signatures (common bug!):**
   - **`OperationGuard.condition`:** keyword args → `def check(user=None, operation=None, info=None, instance=None, model=None, **kwargs) -> bool`
   - **`FieldGuard.condition`:** single `FieldContext` arg → `def check(context) -> bool` (read `context.user`, `context.instance`, `context.field_name`, `context.operation_type`).
5. **FieldGuard values:** `access` ∈ `{"none", "read", "write", "admin"}`; `visibility` ∈ `{"visible", "hidden", "masked", "redacted"}`. Supports `field="*"` wildcard. On writes, `security_settings.field_permission_input_mode = "reject"` rejects unauthorized input fields (instead of silently stripping).
6. **OperationGuard vs Queryset Scoping:** `OperationGuard` decides *if* a user may query a model (or mutate a specific `instance` on `retrieve`/`update`/`delete`). To restrict *which rows* appear in `list`/`page`/`group`, pair it with `GraphQLMeta.Resolvers(queries={"list": "resolve_visible_queryset", "retrieve": "resolve_visible_queryset"})`.
7. **Always check live DB for dynamic org rules:** JWT tokens can outlive a user's department change or deactivation; for sensitive org-scoped predicates (like `has_procurement_role`), query `User.objects.filter(pk=user.pk, is_active=True, ...).exists()`.

---

## 5. How Security Flows to the Frontend (and Debugging)

- **Session snapshot (`me` query):** returns `roles`, `permissions` (effective list), `modelPermissions { modelName canCreate canRead canUpdate canDelete canList canHistory }`, and `settings`.
- **Per-row CRUD state:** every model type exposes `rowPermissions { canUpdate canDelete updateReason deleteReason }`.
- **Per-row workflow state:** add a `*PermissionsMixin` with `@field(type=graphene.Boolean)` (`canEdit`, `canSubmit`, `canApprove`, ...) so UI buttons disable/hide using the exact backend rules.
- **Metadata-driven UIs:** `modelSchema` exposes field read/write permissions and `@confirm_action` / `@action_form` UI metadata + permission evaluation.
- **Route metadata (`frontend_route_access_registry`):** optional backend UX registry for `project` / `route` / `navigation-group` / `navigation-entry` rules; **never** a substitute for backend GraphQL guards.
- **Built-in debug queries:**
  - `myPermissions(modelName: "suppliers.supplier")` — inspect effective model CRUD matrix for current user.
  - `explainPermission(permission: "suppliers.change_supplier", modelName: "suppliers.supplier", objectId: "1", operation: "update")` — traces RBAC/ABAC/policy decision and denial reason.
