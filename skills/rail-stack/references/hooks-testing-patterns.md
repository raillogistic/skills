# `useModel*` Hooks, Testing, Actor Tracking, FSM Workflows & File Uploads

Use this reference when building custom React components that read/mutate models without hand-writing `gql`, writing fast backend/frontend tests, tracking the current user in `save()`, implementing `django-fsm` workflows, or handling protected file uploads.

---

## 1. Built-In `useModel*` GraphQL Hooks (Avoid Hand-Writing CRUD `gql`)

`rail/` ships metadata-aware Apollo hooks for custom dialogs, inline line editors, settings pages, and bespoke workflows.

### Query Hooks (`@/shared/api/graphql/graphql/hooks`)
- `useModelSingleQuery({ app, model, id, selection | fields, ... })`
- `useModelListQuery({ app, model, fields | selection, variables: { where, orderBy, quick, limit }, ... })`
- `useModelPageQuery({ app, model, fields | selection, variables: { page, perPage, where, orderBy, quick }, ... })`

```tsx
import { useModelListQuery } from "@/shared/api/graphql/graphql/hooks";

const { data, loading, refetch } = useModelListQuery<Department>({
  app: "organization",
  model: "Department",
  selection: "id name code isActive",
  variables: { where: { isActive: { eq: true } }, orderBy: ["name"] },
});
```

### Mutation Hooks (`@/shared/api/graphql/graphql/mutations/hooks`)
- `useModelCreateMutation({ app, model, selection })`
- `useModelUpdateMutation({ app, model, selection })`
- `useModelDeleteMutation({ app, model, selection })`
- `useModelBulkCreateMutation` / `useModelBulkUpdateMutation` / `useModelBulkDeleteMutation`
- `useModelMethodMutation({ app, model, methodName, includeInput, inputTypeName })`

```tsx
import {
  useModelCreateMutation,
  useModelDeleteMutation,
  useModelMethodMutation,
} from "@/shared/api/graphql/graphql/mutations/hooks";
import { toast } from "@/shared/ui/kit/sonner";

const createDoc = useModelCreateMutation({ app: "purchasing", model: "PurchaseOrderDocument", selection: "id" });
const deleteDoc = useModelDeleteMutation({ app: "purchasing", model: "PurchaseOrderDocument", selection: "id" });

// Method mutation with input:
const definePassword = useModelMethodMutation({
  app: "users",
  model: "User",
  methodName: "define_password",
  includeInput: true,
  inputTypeName: "UserDefine_PasswordInput", // TRAP: Python .title() keeps underscores!
});

const res = await definePassword.execute({ id: userId, input: { newPassword } });
const payload = (res.data as Record<string, any>)?.[definePassword.mutationName];
if (payload?.ok) toast.success("Done");
else toast.error(payload?.errors?.[0]?.message ?? "Action failed");
```

- **Input type naming trap:** `rail-django` names auto-generated method input types via `f"{ModelName}{method_name.title()}Input"`. For `snake_case` methods like `define_password`, `.title()` preserves the underscore → `UserDefine_PasswordInput` (NOT `UserDefinePasswordInput`).

---

## 2. Testing Playbook (Backend & Frontend)

### Backend (`Django TestCase` & `rail_django.testing`)
```python
from tempfile import TemporaryDirectory
from unittest.mock import patch
from django.contrib.auth.models import Group
from django.core.files.storage import FileSystemStorage
from django.test import TestCase, override_settings
from rail_django.security.rbac import role_manager

@override_settings(AUDIT_STORE_IN_DATABASE=False)
class MyFeatureTests(TestCase):
    @classmethod
    def setUpTestData(cls):
        cls.user = User.objects.create_user(username="mgr")
        cls.user.groups.add(Group.objects.get_or_create(name="regie_manager")[0])
        # CRITICAL: Rail syncs RBAC roles -> Django Groups once per process (often before test groups exist).
        role_manager.sync_roles_to_groups()

    def setUp(self):
        # Isolate FileField writes so tests never pollute mediafiles/
        tmp = self.enterContext(TemporaryDirectory())
        self.enterContext(patch.object(MyModel._meta.get_field("scan"), "storage", FileSystemStorage(location=tmp)))
```
- **Isolated schema tests** (no full HTTP stack needed): import `build_schema`, `RailGraphQLTestClient`, `build_context`, `override_rail_settings`, `override_rail_schema_settings` from `rail_django.testing`.
- **Disable DB audit noise in tests:** `@override_settings(AUDIT_STORE_IN_DATABASE=False)`.
- **RBAC test trap:** Always call `role_manager.sync_roles_to_groups()` after creating test `Group`s in `setUpTestData`, or role-based permission checks will fail unexpectedly.

### Frontend (`Vitest`)
- Mock `rail` GraphQL hooks at the module boundary instead of mocking full Apollo cache/metadata queries:
  ```ts
  vi.mock("@/shared/api/graphql/graphql/mutations/hooks", () => ({
    useModelCreateMutation: () => ({ execute: vi.fn(), loading: false, mutationName: "createItem" }),
    useModelDeleteMutation: () => ({ execute: vi.fn(), loading: false, mutationName: "deleteItem" }),
  }));
  ```
- Run `npm run test:unit` for mocked unit tests; use `npm run test:integration` only against a running backend.

---

## 3. Current User Tracking & Concurrency (`save()` vs `@mutation`)

Never accept `createdBy` / `user` from client mutation input:

1. **Auto `created_by` on create:** `rail-django`'s `CreatedByStep` populates `created_by` automatically during `create` mutations.
2. **Inside `@mutation` / `@confirm_action` / `@action_form`:** declare `context=None` in the method signature — `rail-django` injects `info.context` (so `context.user` is available) and omits `context` from the GraphQL input.
3. **Inside `Model.save()` or domain services:** use a request-local middleware (`CurrentRequestMiddleware` + `get_current_authenticated_user()`) so both GraphQL and Django Admin writes resolve the authenticated actor safely.
4. **Concurrency-safe balances/states:** wrap mutations/saves in `@transaction.atomic` and lock the parent/target row with `.objects.select_for_update().get(pk=...)` before validating limits or state transitions.

---

## 4. `django-fsm` Workflow Blueprint (`FSMField` + `@transition`)

When a model has a lifecycle (e.g. `draft → in_approval → approved → closed / canceled`):
1. Store status in `FSMField(default=..., choices=...)` (exposed in `modelSchema` with `isFsmField` / `fsmTransitions`).
2. Keep transition rules in `@transition(field=status, source=..., target=...)` methods or a dedicated `apps/<app>/services/` module.
3. Expose transitions to GraphQL via `@confirm_action(...)` or `@action_form(...)` calling the service inside `@transaction.atomic` with `select_for_update()`.
4. Expose per-row UI flags (`canEdit`, `canSubmit`, `canApprove`, `canCancel`) via `@field(type=graphene.Boolean)` in a `PermissionsMixin` reusing the exact same Python predicates.

---

## 5. End-to-End File Uploads & Protected Attachments

1. **Backend model:** standard `models.FileField(upload_to=..., validators=[FileExtensionValidator(...)])` (or `from rail_django.generators.types.constants import Upload` for custom mutations).
2. **Backend serving:** `rail_django.urls` automatically mounts `/api/v1/media/<path:file_path>` (`ProtectedMediaAPIView`) — keep `FileField` downloads behind authenticated endpoints.
3. **Frontend upload:**
   - Inside `ModelForm`: `fieldOverrides={{ scan: { required: true, inputProps: { accept: ".pdf,.jpg,.jpeg,.png" } } }}`.
   - In custom dialogs: `<UploadFile ... />` from `@/widgets/components` passed directly into `useModelCreateMutation` / `useModelMethodMutation` (Apollo upload client handles multipart automatically).
4. **Frontend download / preview:** always call `fetchProtectedFile(record.file)` from `@/shared/api/files/protected-file` — never link raw `/media/...` directly or attach backend auth headers to external origins.
