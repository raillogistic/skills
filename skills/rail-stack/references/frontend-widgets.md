# Frontend Data Widgets (`DynamicModelTable`, `ModelForm`, `ModelDynamicDetail`, Actions & Import)

Use this reference to assemble CRUD, detail, workflow action, print/export, and spreadsheet import screens from `rail/` metadata-driven widgets instead of hand-coding queries, forms, or tables.

> **Core rule:** Always keep field lists **explicit** in tables (`baseTable.fields`), forms (`onlyFields` / `generatedSections`), and details (`includeFields` + `includeUnassignedFields: false`). Never rely on dumping every model column.

---

## 1. Widget Picker

| Need | Widget & Import |
|---|---|
| Full-featured model list (filters, quick search, sorting, export, CRUD actions, bulk) | `DynamicModelTable` from `@/widgets/model-table` |
| Lightweight embedded model table (minimal chrome) | `LightModelTable` from `@/widgets/model-table` |
| Custom client-side / non-model array table | `DynamicTable` from `@/widgets/model-table/dynamic-table` |
| Metadata-driven create/update/view model form (incl. nested relations) | `ModelForm` from `@/widgets/model-form` |
| Schema-only custom form (not bound to a single model) | `DynamicForm` from `@/widgets/model-form` |
| Metadata-driven model detail page (fields, nested child tables, actions, templates) | `ModelDynamicDetail` from `@/widgets/model-details` |
| Custom multi-tab/custom-section detail shell | `DynamicDetail`, `TabHost`, `SectionFrame` from `@/widgets/model-details` |
| Single `@mutation` / `@action_form` button + modal/drawer | `CustomMutationAction` from `@/widgets/components/CustomMutationAction` |
| Single `@confirm_action` button + confirm dialog | `CustomConfirmMutation` from `@/widgets/components/CustomConfirmMutation` |
| Dropdown of all custom mutations on a model | `CustomMutationsDropdown` from `@/widgets/components/CustomMutationsDropdown` |
| Single `@model_pdf_template` / `@model_excel_template` button | `ModelTemplateAction` from `@/widgets/components/ModelTemplateAction` |
| Dropdown of all templates on a model | `ModelTemplatesDropdown` from `@/widgets/components/ModelTemplatesDropdown` |
| File upload input | `UploadFile` from `@/widgets/components` |
| Bulk CSV/XLSX spreadsheet import UI | `ModelImportPage` (or panels) from `@/features/model-import` |

> **Import trap:** `@/widgets/components` barrel only exports `UploadFile`. Always import `CustomMutationAction`, `CustomConfirmMutation`, `CustomMutationsDropdown`, `ModelTemplateAction`, and `ModelTemplatesDropdown` from their own file paths above.

---

## 2. List Screens (`DynamicModelTable`)

```tsx
import { DynamicModelTable } from "@/widgets/model-table";

<DynamicModelTable
  app="purchasing"
  model="PettyCash"
  create={{ type: "link", hrefTemplate: "/regie/cashes/new" }}          // or "modal" | "drawer" | { disabled: true }
  update={{ type: "link", hrefTemplate: "/regie/cashes/:id/edit" }}     // omit/disable when read-only
  detail={{ type: "link", hrefTemplate: "/regie/cashes/:id" }}
  baseTable={{
    fields: [
      "name",
      { accessor: "department.name", title: "Département" },
      { accessor: "balance", title: "Reste (DZD)" },
    ],
    tableConfig: { title: "Caisses" },
  }}
  navFilters={{
    fixedWhere: { isActive: { eq: true } },                             // retained even when user clears filters
    count: true,
    groups: [{
      key: "status",
      defaultItemKey: "all",
      items: [
        { key: "all", label: "Tous", clear: true },
        { key: "draft", label: "Brouillons", variables: { where: { status: { eq: "draft" } } } },
      ],
    }],
  }}
/>
```

- **Presentation modes:** `create`, `update`, and `detail` each support `type: "link" | "modal" | "drawer"` (or `{ disabled: true }`).
- **Scope locking:** use `navFilters.fixedWhere` for permanent query/count/export scoping (e.g., tab or workspace scope).
- **Custom columns, inline quick filters & row actions (inside `baseTable`):**
  - **Custom cell renderer:** `{ accessor: "status", title: "Statut", render: (value, row) => <Badge>{String(value)}</Badge> }`.
  - **Inline quick filters:** `quickFilters: ["status", "department"]` adds quick filter pills above the table.
  - **Custom row actions:** `columnActions` adds conditional per-row buttons/menu items alongside built-in CRUD actions.
- **Imperative ref (`DynamicModelTableHandle`):** exposes `refetch()` and `getSnapshot()` (`data`, `selectedRows`, `pagination`, `metadata`).

---

## 3. Create & Edit Screens (`ModelForm`)

```tsx
import { ModelForm } from "@/widgets/model-form";

<ModelForm
  title={id ? "Modifier la caisse" : "Créer une caisse"}
  app="purchasing"
  model="PettyCashVoucher"
  mode={id ? "UPDATE" : "CREATE"}          // "CREATE" | "UPDATE" | "VIEW"
  objectId={id}
  onlyFields={["cash", "title", "amount", "date", "beneficiaryDepartment", "scan"]}
  generatedSections={[
    { id: "main", title: "Bon", columns: 2, fields: ["cash", "title", "amount", "date", "beneficiaryDepartment", "scan"] },
  ]}
  fieldOverrides={{
    // Filter & format a relation picker, disable inline creation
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
  }}
  onSubmitResult={(result) => {
    if (result.ok) navigate("/regie/vouchers");
  }}
/>
```

### Nested Inline Relations (`nested`)
Pass `includeNested` + `nested={{ lines: { ... } }}` for parent-child forms:
- `fields` / `onlyFields` / `excludeFields`, `columns`, `itemLabel`, `addButton`, `sortable: { enabled: true, orderField: "sequence" }`, `minItems`, `maxItems`, `collapsible`.
- `scalarListOperation`: `"set"` (replace) or `"connect"` (additive); `removeOperation`: `"disconnect"` or `"delete"`.
- `fieldOverrides` inside each nested definition works identically to top-level `fieldOverrides`.

---

## 4. Detail Screens (`ModelDynamicDetail` vs `DynamicDetail`)

Use **`ModelDynamicDetail`** for standard model details (auto-loads `modelSchema` + record + nested child tables + edit/delete + custom mutations + templates):

```tsx
import { ModelDynamicDetail } from "@/widgets/model-details";

<ModelDynamicDetail
  app="purchasing"
  model="PettyCash"
  id={id}
  baseDetail={{
    layout: {
      includeFields: ["name", "department.name", "totalFunded", "totalSpent", "balance", "createdAt"],
      includeUnassignedFields: false,
      defaultColumns: 2,
      sections: [{ id: "cash", title: "Caisse", columns: 2, fields: ["name", "department.name", "totalFunded", "totalSpent", "balance", "createdAt"] }],
      fieldOverrides: { "department.name": { label: "Département" } },
    },
    nestedFields: {
      vouchers: {
        title: "Bons",
        mode: "table",
        fields: [{ path: "reference", label: "Référence" }, { path: "amount", label: "Montant" }],
        table: { initialPageSize: 10, enableQuickSearch: false },
      },
    },
    actions: { showUpdate: true, showDelete: false },
  }}
/>
```

- **Tabs & bespoke sections inside `ModelDynamicDetail` (`baseDetail.layout`):**
  - `tabs`: `[{ id: "overview", title: "Aperçu", order: 1 }, { id: "docs", title: "Documents", order: 2 }]` (target via `tabId` on `sections`, `customSections`, or `nestedFields`).
  - `customSections`: `[{ id: "attachments", tabId: "docs", title: "Pièces jointes", visible: (ctx) => Boolean(ctx.data), render: ({ data }) => <MyAttachmentsPanel record={data} /> }]`.
  - `fieldOverrides`: supports `label`, `format`, `render`, `colSpan`, `hidden`, `emptyText`.
- **Shared CRUD config pattern (`achat`):** co-locate `tableFields`, `formSections` (+ derived `formOnlyFields`), `formFieldOverrides`, `detailSections`, `detailFieldOverrides`, `detailCustomSections`, and `detailNestedFields` in a single `config/views.ts` helper so list/form/detail stay aligned.
- Use **`DynamicDetail` + `TabHost` + `SectionFrame`** only when building a bespoke workflow workspace with custom tabs/charts/components.

---

## 5. Custom Actions, Templates & Bulk Import

### Backend Method Mutations (`@confirm_action` / `@action_form` / `@mutation`)
```tsx
import { CustomConfirmMutation } from "@/widgets/components/CustomConfirmMutation";
import { CustomMutationAction } from "@/widgets/components/CustomMutationAction";

// Confirmation-only action (@confirm_action)
<CustomConfirmMutation
  data={{ app: "suppliers", model: "SupplierIntakeBatch", funcName: "approve", objectId: id }}
  button={{ label: "Approuver", variant: "default" }}
  onSuccess={() => refetch()}
/>

// Form-based action (@action_form / @mutation)
<CustomMutationAction
  data={{ app: "purchasing", model: "PurchaseOrder", funcName: "schedule", objectId: id }}
  popup={{ type: "modal" }}
  onSuccess={() => refetch()}
/>
```
- `funcName` is the Python method name (snake_case or camelCase; backend normalizes it). Access and UI hints are fetched automatically from `customMutation` metadata.
- Use `CustomMutationsDropdown` to render all allowed mutations for a record in one menu.

### Printable PDF & Excel Templates (`@model_pdf_template` / `@model_excel_template`)
```tsx
import { ModelTemplateAction } from "@/widgets/components/ModelTemplateAction";

<ModelTemplateAction
  data={{ app: "payments", model: "PaymentRequest", funcName: "print_summary", objectId: id }}
  button={{ label: "Imprimer DP", variant: "outline" }}
/>
```
- Automatically detects whether `allow_client_data` requires a prompt modal before downloading/previewing PDF or Excel. Use `ModelTemplatesDropdown` to list all templates for a record.

### Spreadsheet Bulk Import (`model-import`)
- `ModelImportPage` (from `@/features/model-import`) reads `?app=<app_label>&model=<ModelName>` from URL query params (falls back to `test_app`/`Product` if omitted) and wires directly to `rail-django`'s `ImportQuery`/`ImportMutations` and `/api/v1/import/templates/<app>/<model>/`.
- For a fixed model without query params, compose `useModelImportTemplate(app, model)`, `useModelImportReview(app, model)`, `useModelImportExecution()`, and the panels (`TemplateDownloadCard`, `ImportUploadPanel`, `ImportReviewGrid`, `ImportSimulationPanel`, `ImportCommitPanel`, `ImportIssuesPanel`) from `@/features/model-import`.
