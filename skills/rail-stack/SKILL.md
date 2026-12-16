---
name: rail-stack
description: >-
  Token-efficient guide for building full-stack applications with rail-django
  (Django + Graphene GraphQL backend) and rail-react (shared React + Apollo +
  daisyUI 5 frontend in rail/). Use whenever creating or modifying Django models,
  GraphQLMeta, queries, filters, nested/custom mutations, RBAC/field permissions,
  PDF/Excel templates, imports, React manifests, DynamicModelTable/DynamicTable,
  ModelForm, ModelDynamicDetail/DynamicDetail, or syncing schema/shared frontend code.
---

# Rail Stack (`rail-django` + `rail-react`)

## Mental Model

`rail-django` introspects Django models + `class GraphQLMeta` to auto-generate GraphQL types, queries (`{model}`, `{model}List`, `{model}Page`, `{model}Group`), Prisma-style `where` filters, CRUD/bulk/nested mutations, RBAC/field guards, and `modelSchema` metadata. `rail-react` (`rail/`) consumes that metadata directly to render `DynamicModelTable`, `ModelForm`, `ModelDynamicDetail`, custom actions, print/export templates, and spreadsheet imports — so you declare intent once instead of hand-coding boilerplate.

---

## Task Router (Progressive Disclosure — Open Only What You Need)

| Task | Read |
|---|---|
| Model `GraphQLMeta`, schema settings, auto-CRUD, `where`/`quick`/`@filter`, `@field`, nested relation writes, queryset scoping | [references/backend-models-crud.md](./references/backend-models-crud.md) |
| `@confirm_action`, `@action_form`, `@mutation`, standalone `query_extensions`/`mutation_extensions`, RBAC `Role`/`OperationGuard`/`FieldGuard` | [references/backend-actions-security.md](./references/backend-actions-security.md) |
| Metadata/Form/Table contracts, `@model_pdf_template`, `@model_excel_template`, generic `/api/v1/export/`, `model-import`, reporting | [references/backend-extensions.md](./references/backend-extensions.md) |
| `src/` vs `rail/` boundaries, `configureApplication`, `manifest.tsx`, routing, `useAuth`/`extendUser`, `fetchProtectedFile`, daisyUI 5 kit | [references/frontend-app-wiring.md](./references/frontend-app-wiring.md) |
| `DynamicModelTable`/`LightModelTable`/`DynamicTable`, `ModelForm`, `ModelDynamicDetail`/`DynamicDetail`, `CustomMutationAction`, `ModelTemplateAction`, `ModelImportPage` | [references/frontend-widgets.md](./references/frontend-widgets.md) |
| `useModel*` query/mutation hooks, backend/frontend testing (`sync_roles_to_groups`, Vitest mocks), actor tracking, `django-fsm` workflows, file uploads | [references/hooks-testing-patterns.md](./references/hooks-testing-patterns.md) |
| End-to-end feature loop, CLI cheatsheet, `shared:push`/`shared:pull`, and top 14 traps | [references/fullstack-workflow-gotchas.md](./references/fullstack-workflow-gotchas.md) |
| Complete real-world vertical slice from `achat` (model → guards → filter/action → views → manifest) | [examples/vertical-slice.md](./examples/vertical-slice.md) |

---

## Non-Negotiable Golden Rules

1. **CamelCase in GraphQL & frontend configs:** Python `snake_case` fields/filters/args become `camelCase` in GraphQL, `where`, `tableFields`, and `ModelForm` overrides (`is_active` → `isActive`).
2. **Lock down relations in `GraphQLMeta.relations`:** Unified relation inputs allow `connect`/`create`/`update`/`disconnect`/`set` by default — restrict reference FKs/M2Ms (`FieldRelation(style="id_only")` or disable `create`/`update`).
3. **Backend auth is authoritative:** Enforce access via `GraphQLMeta.access` (`OperationGuard` + `FieldGuard`) and `GraphQLMeta.Resolvers(queries=...)` row scoping; frontend `RouteAccessRequirement` / `useRouteAccess` is UX-only.
   - `OperationGuard.match` defaults to `"any"` (OR) — pass `match="all"` when both role and condition are required.
   - `OperationGuard.condition` takes keyword args `(user=..., instance=..., **kwargs)`; `FieldGuard.condition` takes a single `(context)` (`FieldContext`).
4. **Never rely on `rail_django/docs`:** Verify uncertain behavior against live source (`rail_django/` and `rail/src/`).
5. **Respect `src/` vs `rail/` boundaries:** Put business pages, generated types (`src/models.ts`, `src/types/schema.ts`), and `src/application.ts` in `src/`. Never import `@/models`, `@/schema`, `@/application`, or non-core `@/projects/*` inside `rail/src/`.
6. **Keep widget field lists explicit:** Always declare `baseTable.fields`, `ModelForm` `onlyFields`/`generatedSections`, and `ModelDynamicDetail` `layout.includeFields` + `includeUnassignedFields: false`.
7. **Use daisyUI 5 tokens only:** Use `bg-base-100/200/300`, `text-base-content` (`/60` for muted), `bg-primary`, `bg-error`, `var(--app-border)` — never removed tokens (`bg-muted`, `text-muted-foreground`, `bg-card`, `bg-popover`, `border-input`, `bg-destructive`, `var(--border)`).
8. **Direct imports for action/template widgets:** Import `CustomMutationAction`, `CustomConfirmMutation`, `CustomMutationsDropdown`, `ModelTemplateAction`, and `ModelTemplatesDropdown` from `@/widgets/components/<Name>` (barrel only exports `UploadFile`).
9. **Protected downloads:** Always use `fetchProtectedFile()` from `@/shared/api/files/protected-file` for backend files/media.
10. **Prefer `useModel*` hooks over hand-written CRUD `gql`:** Use `useModelSingleQuery`/`ListQuery`/`PageQuery` and `useModelCreate`/`Update`/`Delete`/`MethodMutation` for custom UI; in backend RBAC tests always call `role_manager.sync_roles_to_groups()`.

---

## Quick CLI Loop

```bash
# 1. Backend
python manage.py makemigrations && python manage.py migrate
python manage.py check
python manage.py bump_metadata_deploy_version   # when metadata deploy version mode == "command"

# 2. Frontend codegen & scaffolding (from frontend root)
npm run schema                                  # -> src/types/schema.ts
npm run getModels                               # -> src/models.ts
npm run startapp -- <module>                    # scaffold src/projects/<module>/
npm run register -- --model <app.model> --project <module>

# 3. Verification gate (run before finishing)
python manage.py test apps.<app>
npm run check:architecture && npm run check:encoding && npm run test:unit && npm run build
```
