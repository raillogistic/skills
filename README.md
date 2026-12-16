# Rail Skills

Reusable Agent Skills for building full-stack applications with **`rail-django`** (Django + Graphene GraphQL) and **`rail-react`** (shared React + Apollo + daisyUI 5 frontend).

## Install

Install globally for all supported coding agents (Antigravity, Claude Code, Cursor, Codex, etc.):

```bash
npx skills add raillogistic/skills --skill rail-stack -g -y
```

Or install into a single project:

```bash
npx skills add raillogistic/skills --skill rail-stack -y
```

Update anytime:

```bash
npx skills update
```

## Available Skills

| Skill | Description |
|---|---|
| `rail-stack` | Token-efficient, progressive-disclosure guide for `rail-django` + `rail-react`: `GraphQLMeta`, auto-CRUD, filters, nested writes, `@confirm_action`/`@action_form`/`@mutation`, RBAC/field guards, PDF/Excel templates, `model-import`, app manifests, `DynamicModelTable`, `ModelForm`, `ModelDynamicDetail`, daisyUI 5 rules, and CLI workflows. |
