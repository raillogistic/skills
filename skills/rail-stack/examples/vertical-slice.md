# Vertical Slice Example: Petty Cash (`regie`) from `achat`

A minimal, real-world vertical slice showing how `rail-django` and `rail-react` connect through `GraphQLMeta`, `@field`, `@filter`, `@action_form`, explicit `views.ts`, metadata widgets, and manifests.

---

## 1. Backend: Models, Guards, Computed Fields, Custom Filter & Action

From `achat_backend/apps/purchasing/models/petty_cash.py`:

```python
import graphene
from django.core.exceptions import ValidationError
from django.db import models, transaction
from rail_django.core.decorators import action_form, field, filter as graphql_filter, mutation
from rail_django.core.meta import GraphQLMeta

class PettyCash(models.Model):
    name = models.CharField(max_length=255, verbose_name="nom de la caisse")
    department = models.ForeignKey("organization.Department", on_delete=models.PROTECT, related_name="+")
    created_by = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.PROTECT, null=True, blank=True, related_name="+")
    created_at = models.DateTimeField(auto_now_add=True)

    class GraphQLMeta(GraphQLMeta):
        access = GraphQLMeta.AccessControl(roles=include_achat_roles({}), operations=petty_cash_operations(deletable=True))
        fields = GraphQLMeta.Fields(read_only=["created_by", "created_at", "fundings", "vouchers"])
        relations = {"department": procurement_relation(many=False)}       # connect existing only; no inline create/update
        resolvers = GraphQLMeta.Resolvers(queries={"list": "visible", "retrieve": "visible"})
        filtering = GraphQLMeta.Filtering(quick=["name", "department__name"])

    @staticmethod
    def visible(queryset, info, **kwargs):
        user = info.context.user
        if has_roles(user, ADMIN_ONLY_ROLES):
            return queryset
        return queryset.filter(department_id=getattr(user, "department_id", None))

    @graphql_filter(name="has_balance", filter_type=BOOLEAN_FILTER)
    def filter_has_balance(queryset, value):
        if not value:
            return queryset
        return queryset.alias(funded=active_total(PettyCashFunding), spent=active_total(PettyCashVoucher)).filter(funded__gt=F("spent"))

    @field(type=graphene.Decimal)
    def balance(self, info):
        return self.available()

class PettyCashFunding(PettyCashMovement):
    cash = models.ForeignKey(PettyCash, on_delete=models.PROTECT, related_name="fundings")
    designation = models.CharField(max_length=255)

    class GraphQLMeta(GraphQLMeta):
        access = GraphQLMeta.AccessControl(roles=include_achat_roles({}), operations=petty_cash_operations())
        fields = GraphQLMeta.Fields(read_only=["created_by", "created_at", "canceled_at", "cancel_reason"])
        relations = {"cash": procurement_relation(many=False)}
        resolvers = GraphQLMeta.Resolvers(queries={"list": "visible", "retrieve": "visible"})
        filtering = GraphQLMeta.Filtering(quick=["designation", "cash__name"])

    @action_form(title="Annuler le mouvement", submit_label="Enregistrer l'annulation", fields={"reason": {"label": "Motif"}})
    @mutation(access_resolver=petty_cash_access)
    def cancel(self, reason: str) -> bool:
        if not reason.strip():
            raise ValidationError("Le motif d'annulation est obligatoire.")
        ...
        return True
```

**What this automatically exposes in GraphQL & metadata:**
- Queries: `pettyCash`, `pettyCashList`, `pettyCashPage`, `pettyCashGroup` (all row-scoped by `visible`, searchable via `quick`, filterable via `where: { hasBalance: true }`).
- Mutations: `createPettyCash`, `updatePettyCash`, `deletePettyCash`, `createPettyCashFunding`, `cancelPettyCashFunding(id, input: { reason })`.
- Metadata (`modelSchema` / `modelFormContract`): exposes `balance`, read-only timestamps, and the `cancel` action dialog form.

---

## 2. Frontend: Explicit View Config (`src/projects/regie/config/views.ts`)

Keep table columns, form sections/overrides, and detail sections/nested child tables in one file:

```ts
export const REGIE_VIEWS = {
  cashes: defineCrudViewConfig({
    tableFields: ["name", { accessor: "department.name", title: "Département" }, { accessor: "balance", title: "Reste (DZD)" }],
    formSections: [{ id: "cash", title: "Caisse", columns: 2, fields: ["name", "department"] }],
    detailSections: [{ id: "cash", title: "Caisse", columns: 2, fields: ["name", "department.name", "balance", "createdBy.username", "createdAt"] }],
    detailNestedFields: {
      fundings: {
        title: "Alimentations",
        mode: "table",
        fields: [{ path: "designation", label: "Désignation" }, { path: "amount", label: "Montant (DZD)" }, { path: "canceledAt", label: "Annulée le" }],
        table: { initialPageSize: 10, enableQuickSearch: false },
      },
    },
  }),
  vouchers: defineCrudViewConfig({
    tableFields: ["reference", { accessor: "cash.name", title: "Caisse" }, "title", "amount", "scan"],
    formSections: [{ id: "voucher", title: "Bon", columns: 2, fields: ["cash", "title", "amount", "date", "scan"] }],
    formFieldOverrides: {
      // Consumes the backend @filter(name="has_balance") + @field balance!
      cash: {
        inlineCreate: { enabled: false },
        where: { hasBalance: true },
        graphql: {
          relatedModel: "purchasing.PettyCash",
          extraFields: ["balance"],
          mapRecord: (r) => ({ value: String(r.id), label: `${r.desc} — reste ${r.balance} DZD` }),
        },
      },
      scan: { required: true, colSpan: 2, inputProps: { accept: ".pdf,.jpg,.jpeg,.png" } },
    },
    detailSections: [{ id: "voucher", title: "Bon", columns: 2, fields: ["reference", "cash.name", "title", "amount", "scan", "canceledAt", "cancelReason"] }],
  }),
};
```

---

## 3. Frontend: Thin List, Form & Detail Screens

```tsx
// List (RegieListPage.tsx)
<DynamicModelTable
  app="purchasing"
  model={model}
  create={{ type: "link", hrefTemplate: createPath }}
  update={editPath ? { type: "link", hrefTemplate: editPath } : { disabled: true }}
  detail={{ type: "link", hrefTemplate: detailPath }}
  baseTable={{ fields: REGIE_VIEWS[view].tableFields, tableConfig: { title } }}
/>

// Create / Edit (RegieFormPage.tsx)
<ModelForm
  title={`${id ? "Modifier" : "Créer"} ${title}`}
  app="purchasing"
  model={model}
  mode={id ? "UPDATE" : "CREATE"}
  objectId={id}
  onlyFields={view.formOnlyFields}
  generatedSections={view.formSections}
  fieldOverrides={view.formFieldOverrides}
  onSubmitResult={(result) => { if (result.ok) navigate(listPath); }}
/>

// Detail (AchatModelDetailPage.tsx — automatically renders nested tables + the @action_form `cancel` dialog)
<ModelDynamicDetail app="purchasing" model={model} id={id} baseDetail={view.detailConfig} />
```

---

## 4. Frontend: Project Manifest (`src/projects/regie/manifest.tsx` + `manifest.ts`)

```tsx
const REGIE_ACCESS: RouteAccessRequirement = { anyRoles: ["regie_manager", "admin_system", "superadmin"] };

export const REGIE_MANIFEST = defineProjectManifest({
  projectId: "regie",
  label: "Caisses de régie",
  icon: Banknote,
  order: 45,
  defaultRoute: ROUTES.CASHES.LIST,
  routes: [
    protectedRoute("regie", { id: "regie:cashes:list", path: ROUTES.CASHES.LIST, title: "Caisses", access: REGIE_ACCESS, element: <RegieListPage ... /> }),
    protectedRoute("regie", { id: "regie:cashes:create", path: ROUTES.CASHES.CREATE, title: "Créer", hidden: true, access: REGIE_ACCESS, element: <RegieFormPage ... /> }),
    protectedRoute("regie", { id: "regie:cashes:detail", path: ROUTES.CASHES.DETAIL, title: "Caisse", hidden: true, access: REGIE_ACCESS, element: <AchatModelDetailPage ... /> }),
  ],
  navigation: [navGroup("regie", { id: "regie", label: "Caisses de régie", order: 45, access: REGIE_ACCESS, entries: [...] })],
});
export default REGIE_MANIFEST;
```
Re-export `export { default, REGIE_MANIFEST } from "./manifest.tsx";` in `manifest.ts` so `src/application.ts` auto-discovers it.
