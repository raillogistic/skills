# Backend Extensions (Metadata, Form/Table APIs, Templates, Export, Import & Reporting)

Use this reference to wire `rail-django`'s built-in extensions so `rail-react` consumes them automatically — without writing custom endpoints or serializers.

All REST extension URLs are mounted automatically when `root/urls.py` includes `path("", include("rail_django.urls"))` (under `/api/v1/`).

---

## 1. Extension Map (Purpose → Backend Wiring → Frontend Consumer)

| Extension | Purpose | Backend Wiring | Frontend Consumer |
|---|---|---|---|
| **Metadata** | Model fields, filters, permissions, actions, templates, detail layout | Auto-enabled (`schema_settings.show_metadata = True`); customize via `GraphQLMeta` | `ModelTable`, `ModelForm`, `DynamicDetail`, `CustomMutationAction`, `ModelTemplateAction`, `npm run getModels` |
| **Form API** | Server-driven form contract + initial record payload (incl. nested) | Auto-included (`FormQuery`: `modelFormContract`, `modelFormInitialData`, `formConfig`) | `ModelForm` |
| **Table API** | Progressive table bootstrap + server-resolved rows | Auto-included (`TableQuery`: `tableBootstrap`, `tableBootstrapMinimal`, `tableRows`) | `ModelTable` / `DynamicTable` |
| **PDF Templates** | Printable WeasyPrint/wkhtmltopdf documents (per-record or standalone) | `@model_pdf_template` on model method or `@pdf_template` on function | `ModelTemplateAction`, `ModelTemplatesDropdown` |
| **Excel Templates** | Custom formatted single/multi-sheet `.xlsx` reports | `@model_excel_template` on model method or `@excel_template` on function | `ModelTemplateAction` or authenticated file download |
| **Generic Export** | Ad-hoc CSV/Excel export of filtered model rows | Zero code (`/api/v1/export/`); respects model `export`/`list` guards | `ModelTable` export toolbar |
| **Importing** | Staged CSV/XLSX bulk import (upload → validate → patch → simulate → commit) | Zero code (`ImportQuery`/`ImportMutations` + `/api/v1/import/templates/<app>/<model>/`) | `rail` `model-import` feature |
| **Reporting** | BI datasets, visualizations, studio & scheduled/export jobs | Add `ReportingQuery`/`ReportingMutation` to schema extensions + `RAIL_DJANGO_REPORTING` | Custom BI/reporting UI |

---

## 2. Metadata, Form & Table Contracts

You rarely query these manually — `rail-react` widgets call them under the hood. Know how to feed and debug them:

- **Key metadata queries:**
  - `modelSchema(app, model, objectId)` — fields, relations, choices, field permissions, mutations, templates.
  - `filterSchema(app, model)` / `fieldFilterSchema(app, model, field)` — filter UI schema.
  - `customMutations(app, model, objectId)` & `modelTemplates(app, model, objectId)` — action/print buttons + access evaluation.
  - `modelDetailContract` / `detailBootstrapMinimal(app, model, objectId)` — drives `DynamicDetail`.
  - `availableModels(app)` — model discovery (used by `npm run getModels`).
  - `metadataDeployVersion(key)` — cache-busting token configured via `RAIL_METADATA_DEPLOY_VERSION` (`mode`: `"migration"` | `"startup"` | `"command"` | `"none"`).
- **UI metadata hooks in `GraphQLMeta`:** attach `field_metadata = {...}`, `field_groups = [...]`, or `custom_metadata = {...}` on a model's `GraphQLMeta` when you need extra hints in `modelSchema`.
- **Form & Table APIs:** `modelFormContract` / `modelFormInitialData` and `tableBootstrap` / `tableRows` automatically reflect `GraphQLMeta.fields`, `relations`, `filtering`, `ordering`, and `access`.

---

## 3. PDF Templates (`@model_pdf_template` & `@pdf_template`)

Use `@model_pdf_template` for a record-bound printable document (auto-discovered in `modelTemplates` and rendered by `ModelTemplateAction` / `ModelTemplatesDropdown`). Use `@pdf_template` for standalone functions without a model record.

```python
from rail_django.extensions import model_pdf_template

class PaymentRequest(models.Model):
    @model_pdf_template(
        content="pdf/payments/payment_request_summary.html",
        # header="pdf/custom_header.html",  # optional; defaults from RAIL_DJANGO_GRAPHQL_TEMPLATING
        # footer="pdf/custom_footer.html",
        url="payments/payment-request/print",
        title="Imprimer DP",
        roles=PAYMENTS_READ_ROLES,          # or permissions=[...], guard="retrieve"
        # config={"orientation": "landscape", "page_size": "A4"},
        # allow_client_data=True, client_data_fields=["copy_label"],
    )
    def print_summary(self, request=None):
        # Return self or a context dict passed to the Django template
        return self
```

- **Endpoints (auto-mounted under `/api/v1/<url_prefix>/`, default prefix `templates`):**
  - Render PDF: `GET /api/v1/templates/<url_path>/<pk>/` (default `<url_path>` is `<app>/<model>/<method_name>`).
  - Catalog: `GET /api/v1/templates/catalog/`
  - HTML preview (dev only, gated by `enable_preview`): `GET /api/v1/templates/preview/<url_path>/<pk>/`
  - Async jobs (when `async_jobs.enable = True`): `/api/v1/templates/jobs/<job_id>/` and `.../download/`.
- **Global defaults:** configured in `RAIL_DJANGO_GRAPHQL_TEMPLATING` (`default_header_template`, `default_footer_template`, `renderer` `"weasyprint"`/`"wkhtmltopdf"`, `default_template_config`, `url_fetcher_allowlist`, `rate_limit`, `cache`, `async_jobs`, `catalog`).

---

## 4. Excel Templates & Generic Table Export

### Custom Excel Workbooks (`@model_excel_template` & `@excel_template`)
Use when you need custom columns, computed summaries, or multi-sheet workbooks.

```python
from rail_django.extensions import model_excel_template, excel_template

# 1. Per-record model export (surfaces in modelTemplates / ModelTemplateAction)
class PaymentRequest(models.Model):
    @model_excel_template(
        url="payments/payment-request/export",
        title="Export DP",
        roles=PAYMENTS_READ_ROLES,
    )
    def export_report(self, request=None):
        # Return list[list[Any]] (1 sheet, row 0 = headers) OR dict[sheet_name, list[list[Any]]]
        return {
            "Resume": [["Ref", "Montant"], [self.reference, self.total_amount]],
            "Lignes": [["#", "Designation", "Montant"], ...],
        }

# 2. Standalone report (no model record required)
@excel_template(url="workflow/achat-consolidated-export", title="Export chaine achat", roles=REPORT_ROLES)
def export_consolidated_chain(request=None, pk=None):
    return [["Ref DA", "Statut"], ...]
```

- **URL shape trap:** Unlike PDF templates (`/<url_path>/<pk>/`), Excel endpoints pass `pk` as a **query parameter**:
  - `GET /api/v1/excel/<url_path>/` or `GET /api/v1/excel/<url_path>/?pk=<pk>`
  - Catalog: `GET /api/v1/excel/catalog/`
  - Async jobs: `/api/v1/excel/jobs/<job_id>/` and `.../download/`.

### Generic Model Export (`/api/v1/export/`)
For standard table exports (CSV/XLSX of any model with current filters and columns), **do not** write a custom template — `ModelTable` calls `/api/v1/export/` (and `/api/v1/export/jobs/<job_id>/` for async) automatically, enforcing the model's `export` / `list` guards.

---

## 5. Spreadsheet Importing (`model-import`)

Works automatically for any Django model with zero model boilerplate:

- **Access rule:** requires authentication + Django `add`, `change`, or `view` permission on `<app>.<model>` (or `is_staff` / `is_superuser`).
- **Standard workflow (driven by `rail`'s `model-import` UI):**
  1. Download template: `GET /api/v1/import/templates/<app_label>/<model_name>/` (or query `modelImportTemplate(appLabel, modelName)`).
  2. Upload & stage: `createModelImportBatch(input: { appLabel, modelName, file, fileFormat, ... })`.
  3. Validate / patch rows / dry-run / commit: `updateModelImportBatch(input: { batchId, action, ... })` (actions: validate, patch rows, simulate, commit).
  4. Inspect errors or download report: `modelImportBatch(batchId)` / `modelImportErrorReport(batchId, format: CSV|XLSX)`.
  5. Cleanup: `deleteModelImportBatch`.
- **When NOT to use generic import:** if a workbook maps into custom staging batches, multi-model joins, or custom deduplication (e.g., `SupplierIntakeBatch.import_workbook`), write a `@mutation(input_type=...)` with `Upload` instead.

---

## 6. Reporting Runtime & Studio

- **Enable in settings:**
  1. Add `"rail_django.extensions.reporting.ReportingQuery"` to `schema_settings.query_extensions` and `"rail_django.extensions.reporting.ReportingMutation"` to `mutation_extensions`.
  2. Configure `RAIL_DJANGO_REPORTING = {"viewer_roles": [...], "author_roles": [...], "admin_roles": [...]}`.
- **Customize per-model reporting data:** define `@classmethod def filter_reporting_queryset(cls, queryset, user)` on any model to enforce user row scoping and attach computed SQL annotations (`Subquery`, `Coalesce`, aggregates) exposed to reporting datasets.
