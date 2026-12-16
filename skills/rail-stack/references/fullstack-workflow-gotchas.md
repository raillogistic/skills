# Full-Stack Workflow, CLI Reference & High-Cost Gotchas

Use this reference for the end-to-end build loop, scaffolding/sync commands, shared `rail/` updates, and avoiding the most common mistakes.

---

## 1. End-to-End Feature Loop

Follow this exact sequence when adding a new model and UI screens:

1. **Backend model & `GraphQLMeta`:** Add the Django model (with `clean()`/`save()` invariants), `class GraphQLMeta(GraphQLMetaBase)` (`fields`, `filtering`, `relations`, `resolvers`, `access`), plus any `@field`, `@filter`, `@confirm_action`/`@action_form`, or `@model_pdf_template`/`@model_excel_template`.
2. **Roles & guards:** Wire permissions/roles in `apps/access_control.py` and `apps/<app>/access_control.py`.
3. **Migrate & verify backend:**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   python manage.py check
   python manage.py bump_metadata_deploy_version   # required when RAIL_METADATA_DEPLOY_VERSION.mode == "command"
   ```
4. **Sync frontend types (with backend running):**
   ```bash
   npm run schema      # introspects VITE_API_ENDPOINT -> src/types/schema.ts
   npm run getModels   # logs in with VITE_TEST_USERNAME/PASSWORD -> src/models.ts
   ```
5. **Scaffold frontend module/screens (optional fast path):**
   ```bash
   npm run startapp -- <module>                                            # creates src/projects/<module>/
   npm run register -- --model <app.model> --project <module>              # scaffolds list/form/detail + manifest wiring
   # use --type inline for modal/drawer CRUD; --dry-run to preview; unregister to revert
   ```
6. **Customize explicit views:** Define explicit columns/sections/overrides (`config/views.ts`), wire `DynamicModelTable`, `ModelForm`, `ModelDynamicDetail`, and `manifest.tsx` (re-exported via `manifest.ts` if using JSX).
7. **Verify full stack before finishing:**
   ```bash
   # Backend
   python manage.py test apps.<app>
   # Frontend
   npm run check:architecture
   npm run check:encoding
   npm run test:unit
   npm run build
   ```

---

## 2. CLI Cheatsheet

### Backend (`rail-django`)
| Command | Purpose |
|---|---|
| `rail-admin startproject <name>` | Scaffold a new `rail-django` backend project |
| `python manage.py startapp <app>` | Create a Django app inside `apps/<app>` |
| `python manage.py bump_metadata_deploy_version` | Invalidate cached frontend `modelSchema` metadata after deploys/changes |
| `python manage.py security_check` | Audit GraphQL security settings |
| `python manage.py profile_graphql_queries` | Inspect N+1 / slow GraphQL resolvers |
| `python manage.py eject_schema` | Export SDL schema snapshot |

### Frontend (`rail-react`, run from app root)
| Command | Purpose |
|---|---|
| `npx --yes --package="git+https://github.com/raillogistic/rail-react.git#master" create-rail-app <name>` | Bootstrap a new consumer app with `rail/` subtree |
| `npm run startapp -- <project>` | Scaffold `src/projects/<project>/` |
| `npm run register -- --model <app.model> --project <project>` | Generate CRUD pages/routes for a model (`--type pages\|inline`, `--dry-run`, `--force`) |
| `npm run unregister -- --model <app.model> --project <project>` | Remove registered model screens/routes |
| `npm run schema` | Generate GraphQL schema TypeScript types (`src/types/schema.ts`) |
| `npm run getModels` | Generate typed model interfaces from `modelSchema` (`src/models.ts`) |
| `npm run check:architecture` | Enforce FSD layers (`check:layers`), shared boundary (`check:shared`), and manifests (`check:manifests`) |
| `npm run test:unit` / `npm run test:integration` | Run Vitest unit suite or live-backend integration tests |
| `npm run build` | Type-check (`tsc -b`) and Vite production build |

---

## 3. Syncing Shared `rail/` Code (`shared:push` / `shared:pull`)

When you improve reusable code inside `rail/`:

1. **Commit or stash app-owned `src/` changes first.**
2. **Push from the consuming app root:**
   ```bash
   npm run shared:push -- "Describe reusable change"
   ```
   Commits only `rail/`, merges upstream, runs `check:architecture`, `test:unit`, and `build`, and tags the next sequential release (`v1`, `v2`, `v3`, ...). Failed checks abort without publishing.
3. **Pull into another app:**
   ```bash
   npm run shared:pull              # latest numbered release
   npm run shared:pull -- v2        # pin or downgrade to a specific version
   npm run shared:pull -- --list    # list available releases
   ```
   Requires a clean git tree; commit `package-lock.json` if dependencies change.

---

## 4. High-Cost Gotchas (Read Before Debugging)

1. **CamelCase mismatch:** Python `snake_case` (`is_active`, `has_balance`, `created_at`) becomes `camelCase` (`isActive`, `hasBalance`, `createdAt`) in GraphQL queries, `where`, `fields`, and `ModelForm` overrides.
2. **`filtering.fields` is an allow-list:** Setting `GraphQLMeta.Filtering(fields={"name": ...})` removes every unlisted field from `WhereInput`. Leave `fields` empty unless intentionally restricting filters.
3. **Unrestricted relations allow inline writes:** By default, unified relation inputs allow `connect`, `create`, `update`, `disconnect`, `set`. Lock down reference FKs/M2Ms via `GraphQLMeta.relations` (`FieldRelation(style="id_only")` or disabling `create`/`update`).
4. **`OperationGuard.match` defaults to `"any"` (OR):** Combining `roles=[...]` and `condition=fn` passes if *either* succeeds unless you explicitly set `match="all"`.
5. **Two different guard condition signatures:** `OperationGuard.condition` takes keyword args `(user=..., operation=..., info=..., instance=..., model=..., **kwargs)`; `FieldGuard.condition` takes a single `FieldContext` object `(context)`.
6. **Method mutations also trigger `OperationGuard`:** `@mutation`/`@confirm_action`/`@action_form` enforce `GraphQLMeta.access.operations[inferred_op]` (`create`/`delete`/`update`, with `@confirm_action` → `"update"`) *before* decorator permissions/resolvers.
7. **PDF vs Excel URL shape:** PDF templates use path `<pk>` (`/api/v1/templates/<url>/<pk>/`); Excel templates use query param `?pk=<pk>` (`/api/v1/excel/<url>/?pk=<pk>`).
8. **Shared boundary violations:** Never import `@/models`, `@/schema`, `@/application`, or `@/projects/<non-core>` inside `rail/src/` — `npm run check:shared` rejects it.
9. **Removed legacy/shadcn CSS tokens:** Never write `bg-muted`, `text-muted-foreground`, `bg-card`, `bg-popover`, `border-input`, `bg-destructive`, `var(--primary)`, or `var(--border)`. Use daisyUI 5 (`bg-base-100/200/300`, `text-base-content/60`, `bg-primary`, `bg-error`, `var(--app-border)`). *Watch out:* `startapp.mjs` currently emits placeholder `bg-card`/`text-muted-foreground` classes — replace them immediately.
10. **Widget component import path trap:** `@/widgets/components` only re-exports `UploadFile`. Import `CustomMutationAction`, `CustomConfirmMutation`, `CustomMutationsDropdown`, `ModelTemplateAction`, and `ModelTemplatesDropdown` from `@/widgets/components/<ComponentName>`.
11. **Bootstrap order:** `configureApplication(application)` must run in `src/main.tsx` *before* dynamically importing `./App.tsx`.
12. **Explicit field lists everywhere:** Always specify `baseTable.fields`, `ModelForm` `onlyFields`/`generatedSections`, and `ModelDynamicDetail` `layout.includeFields` + `includeUnassignedFields: false`.
13. **Protected media downloads:** Always use `fetchProtectedFile()` from `@/shared/api/files/protected-file` — never attach backend auth headers to external URLs or link raw `/media/` directly.
14. **Stale frontend metadata cache:** After changing `GraphQLMeta`, guards, or model fields, run `python manage.py bump_metadata_deploy_version` (when `mode == "command"`) and re-run `npm run getModels` / `npm run schema`.
