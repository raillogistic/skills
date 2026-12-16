# Frontend Foundation (Bootstrap, Manifests, Routing, Auth & UI Rules)

Use this reference when configuring a consuming app, adding a project module/routes/sidebar entries, extending auth or route checks, downloading protected files, or styling UI with daisyUI 5.

---

## 1. `src/` vs `rail/` Boundaries & Alias Resolution

Consuming apps keep business code in `src/` and reusable framework code in `rail/` (linked via npm workspace + Vite aliases):

- **Shared aliases → `rail/src/`:** `@/app/*`, `@/entities/*`, `@/features/*`, `@/shared/*`, `@/widgets/*`, `@/projects/core/*`, `@rail/application`.
- **Local aliases → `src/`:** `@/projects/<your-module>/*`, `@/application/*`, `@/models`, `@/types/*`.
- **Hard boundary rule (`npm run check:shared`):** `rail/src/` must **never** import `@/models`, `@/schema`, `@/application`, or any `@/projects/*` outside `core`. Put all business pages, generated types, branding, and custom auth hooks in `src/`.
- **Layer rule (`npm run check:layers`):** strict unidirectional order `shared → entities → features → widgets → pages → processes → app` (lower layers never import higher layers).
- **Verify after wiring changes:** `npm run check:architecture` (runs `check:layers`, `check:shared`, `check:manifests`).

---

## 2. App Bootstrap (`src/main.tsx` + `src/application.ts`)

`configureApplication(application)` **must** run before loading `./App.tsx` so `rail/` reads your app config before rendering:

```tsx
// src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import './index.css';
import application from './application';
import { configureApplication } from '../rail/src/application';

configureApplication(application);
void import('./App.tsx').then(({ default: App }) => {
  createRoot(document.getElementById('root')!).render(<StrictMode><App /></StrictMode>);
});
```

### `RailApplication` Extension Points (`src/application.ts`)
- `defaultRoute`: landing path after login.
- `manifests`: project manifests auto-collected via `import.meta.glob('./projects/**/manifest.ts', { eager: true })`.
- `branding`: `{ productName, productNameLong, logo, logoWide, logoAlt, description, loginCircuit }`.
- `quickLogin`: dev-only quick-login helper (guard password literals behind `import.meta.env.DEV`; `VITE_TEST_*` vars are stripped automatically from production builds).
- `auth`: `{ currentUserQuery, extendUser }` — extend `me` with app-specific fields (e.g. `department`) and derive extra client roles/permissions without touching `rail/`.
- `useRouteAccess`: optional hook returning `{ isLoading, canAccessRoute(route) }` layered on top of `rail`'s built-in role/permission checks (UX only; backend remains authoritative).
- `slots`: `{ NewDocumentMenu, Notifications, AccountExtras, AiSettings }` to inject app widgets into the shared shell.
- `coreRoutes`: extra routes registered under `projectId: 'core'` (e.g. custom settings pages).

### Backend `.env` Configuration
```env
VITE_BACKEND_URL=http://localhost:8080
VITE_API_ENDPOINT=/graphql/gql/
VITE_AUTH_ENDPOINT=/graphql/auth/
VITE_API_EXPORTING=/api/v1/export/
VITE_CSRF_ENDPOINT=/csrf/
```

---

## 3. Project Modules, Routes & Navigation (`manifest.tsx`)

Create a module under `src/projects/<module>/` (or scaffold with `npm run startapp -- <module>`). If your manifest uses JSX (`manifest.tsx`), re-export it from `manifest.ts` so `import.meta.glob('./projects/**/manifest.ts')` discovers it.

```tsx
import { Wallet } from "lucide-react";
import { defineProjectManifest, navGroup, protectedRoute } from "@/app/router/manifestFactory";
import type { RouteAccessRequirement } from "@/shared/routing/access";

const ACCESS: RouteAccessRequirement = { anyRoles: ["regie_manager", "admin_system"] };

const listRoute = protectedRoute("regie", {
  id: "regie:cashes:list",
  path: "/regie/cashes",
  title: "Caisses",
  icon: Wallet,
  access: ACCESS,
  element: <RegieListPage />,
});

const createRoute = protectedRoute("regie", {
  id: "regie:cashes:create",
  path: "/regie/cashes/new",
  title: "Créer une caisse",
  hidden: true,           // hidden from sidebar, kept for breadcrumbs & route guard
  access: ACCESS,
  element: <RegieFormPage />,
});

export const REGIE_MANIFEST = defineProjectManifest({
  projectId: "regie",
  label: "Caisses de régie",
  shortLabel: "Régie",
  icon: Wallet,
  order: 45,
  defaultRoute: "/regie/cashes",
  routes: [listRoute, createRoute],
  navigation: [
    navGroup("regie", {
      id: "regie",
      label: "Caisses de régie",
      order: 45,
      access: ACCESS,
      entries: [
        {
          id: listRoute.id, routeId: listRoute.id, title: "Caisses", path: listRoute.path,
          guard: "protected", icon: Wallet, access: ACCESS,
          children: [{ id: createRoute.id, routeId: createRoute.id, title: "Créer", path: createRoute.path, guard: "protected", hidden: true, access: ACCESS }],
        },
      ],
    }),
  ],
});
export default REGIE_MANIFEST;
```

- **`RouteAccessRequirement` keys:** `requireAuthentication`, `anyPermissions`, `allPermissions`, `anyRoles`, `allRoles` (attach to routes, navigation groups, or entries).
- **Shell layout:** fixed full sidebar (`Barre latérale complète`) with mobile drawer — do not build alternate shell layouts.

---

## 4. Auth, Custom GraphQL & Protected File Downloads

- **Auth & permission hooks** (from `@/features/auth`):
  - `useAuth()` / `useAuthContext()` — current user, login/logout, auth loading state.
  - `usePermissions()` / `<RequirePermission>` — check user permissions/roles in UI.
- **Custom GraphQL operations:** use standard `@apollo/client` (`useQuery`, `useMutation`, `gql`). `rail`'s Apollo client automatically attaches JWT/cookie credentials + CSRF headers and handles a single 401 token refresh + retry (HTTP 403 is treated as a permission error, not refreshed).
- **Protected file downloads:** **always** use `@/shared/api/files/protected-file`:
  ```ts
  import { fetchProtectedFile, resolveProtectedFileUrl, assertBackendFileUrl } from "@/shared/api/files/protected-file";

  const { blob, filename } = await fetchProtectedFile(attachment.file);
  ```
  - Automatically rewrites `/media/...` or relative paths to `/api/v1/media/...`, enforces same-origin backend verification via `assertBackendFileUrl`, and attaches auth + CSRF headers. Never attach backend credentials to external URLs.

---

## 5. Styling & UI Kit (daisyUI 5 + Radix)

- **UI kit primitives:** import from `@/shared/ui/kit/<name>` (`button`, `card`, `badge`, `dialog`, `alert-dialog`, `sheet`, `drawer`, `dropdown-menu`, `popover`, `tooltip`, `select`, `input`, `textarea`, `checkbox`, `switch`, `tabs`, `table`, `form`, `calendar`, `command`, `scroll-area`, `skeleton`, `sonner`, `alert`, `avatar`, `progress`, `separator`). Open `/kit.html` in dev to inspect all components.
- **Theme hook:** `useTheme()` from `@/shared/ui/theme` returns `{ theme, setTheme, availableThemes, mode, setMode }` (35 built-in daisyUI themes via `data-theme`).
- **Mandatory daisyUI 5 token vocabulary:**
  - **USE:** `bg-base-100`, `bg-base-200`, `bg-base-300`, `text-base-content`, `text-base-content/60` (muted), `bg-primary`, `text-primary-content`, `bg-secondary`, `bg-accent`, `bg-error`, `var(--color-primary)`, `var(--app-border)`.
  - **NEVER USE (removed tokens):** `bg-muted`, `text-muted-foreground`, `bg-card`, `bg-popover`, `bg-sidebar`, `border-input`, `ring-ring`, `bg-destructive`, `var(--primary)`, `var(--border)` (daisyUI reserves `--border` for border width!).
