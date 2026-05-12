# Deslop

[![npm](https://img.shields.io/npm/v/%40ivy-apps%2Fdeslop)](https://www.npmjs.com/package/@ivy-apps/deslop)
[![npm downloads](https://img.shields.io/npm/dw/%40ivy-apps%2Fdeslop)](https://www.npmjs.com/package/@ivy-apps/deslop)
[![Haskell](https://img.shields.io/badge/Haskell-5e5086?logo=haskell&logoColor=white)](https://www.haskell.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

Enforce any architecture across your TypeScript codebase with YAML rules.

Deslop works with **module IDs** — aliased paths like `@/features/home/HomeView` instead of relative ones. Drop rules in `deslop/rules/*.yaml` and run `deslop check`.

> [!TIP]
> Browse production-ready example rulebooks for MVI, Clean Architecture, Feature Sliced Design, Next.js App Router, and more in [`deslop/rules/`](./deslop/rules/).

---

## Quick Start

```bash
npm install --save-dev @ivy-apps/deslop
```

Or run without installing:

```bash
npx @ivy-apps/deslop check .
```

**Recommended `package.json` scripts:**

```json
{
  "scripts": {
    "deslop": "deslop check .",
    "deslop:fix": "deslop fix . && npm run lint:fix",
    "deslop:baseline": "deslop baseline ."
  }
}
```

### Commands

| Command | What it does |
|---------|-------------|
| `deslop check <project>` | Report all rule violations |
| `deslop fix <project>` | Auto-fix violations where possible |
| `deslop baseline <project>` | Write `deslop/baseline.yaml` to silence current violations |

> [!TIP]
> Use `baseline` for known true positives you're not fixing right now. For false positives, narrow the rule with `exclude` instead.

---

## Example: MVI Architecture Rulebook

The rulebook below enforces the Model-View-Intent pattern across a Next.js feature tree. It demonstrates the full range of Deslop clauses: `uses`, `forbids` (direct and transitive), `exists`, and `allows`.

```yaml
id: mvi
name: MVI Architecture
description: >-
  Enforces the Model-View-Intent pattern: Containers wire View and ViewModel,
  Views are pure rendering components, ViewModels hold logic without UI dependencies,
  and features stay isolated from each other.
rules:
  # uses: require specific imports
  - id: container-wires-view-and-viewmodel
    description: The Container wires the View with its ViewModel.
    target: "@/features/**/{{FileName}}Container"
    uses:
      - import: "{{TARGET_DIR}}/{{FileName}}View"
      - import: "{{TARGET_DIR}}/use{{FileName}}ViewModel"
    fix: >-
      Create a consistently named View and useViewModel hook for the feature
      and wire them in the Container.

  # exists: require companion files
  - id: view-has-storybook
    description: Each View must have a Storybook story.
    target: "@/features/**/{{FileName}}View"
    exists:
      - module: "{{TARGET_DIR}}/{{FileName}}View.stories"
    fix: Add a Storybook at the same directory for the view.

  - id: viewmodel-has-spec
    description: Each ViewModel must have a test.
    target: "@/features/**/use{{FileName}}ViewModel"
    exists:
      - module: "{{TARGET_DIR}}/use{{FileName}}ViewModel.spec"
    fix: Add a spec file in the same directory.

  # forbids (direct): block specific direct imports
  - id: view-no-data-layer
    description: Views are pure rendering. They must not import repositories or call the HTTP client.
    target: "@/features/**/*View"
    forbids:
      - import: "**/*.repository"
      - import: "@/lib/api/client"
    fix: Pass data through props from the ViewModel instead.

  # forbids (transitive): enforce deep dependency boundaries
  - id: viewmodel-abstracted-from-ui
    description: ViewModels must not depend on Views or UI components, even transitively.
    target: "@/features/**/use*ViewModel"
    forbids:
      - import: "**/*View"
        transitive: true
      - import: "@/components/**"
        transitive: true
    fix: Remove UI dependencies from the ViewModel.

  # forbids + allows: broad prohibition with explicit exceptions
  - id: feature-isolation
    description: >-
      Features must not import from other features directly.
      Use @/features/shared for any cross-cutting concerns.
    target: "@/features/**/*"
    forbids:
      - import: "@/features/**"
    allows:
      - import: "{{TARGET_DIR}}/**"      # own feature is always fine
      - import: "@/features/shared/**"   # shared feature is the sanctioned exception
    fix: Move the shared logic to @/features/shared, or pass data via props and events.

  # forbids + uses: ban one import and require its replacement
  - id: stories-use-nextjs-vite
    description: Stories must import from @storybook/nextjs-vite, not @storybook/react.
    target: "**/*.stories"
    forbids:
      - import: "@storybook/react"
    uses:
      - import: "@storybook/nextjs-vite"
    fix: Replace `from '@storybook/react'` with `from '@storybook/nextjs-vite'`.
```

---

## Rulebook Structure

```yaml
id: my-rulebook
name: My Rulebook
description: What this rulebook enforces
rules:
  - id: my-rule
    description: What this rule checks
    target: "@/features/**/*View"
    # ... clauses
    fix: How to fix a violation
```

Required on a rulebook: `id`, `name`, `description`, `rules`.
Required on each rule: `id`, `description`, `target`, `fix`.

---

## Targeting Modules

### `target`

Glob+ pattern selecting which modules the rule applies to.

```yaml
target: "@/app/**/route"        # all API routes
target: "@/features/**/*View"   # all View modules
```

### `exclude`

Removes modules from the effective target. Accepts a list of Glob+ patterns.

```yaml
target: "@/features/**/*"
exclude:
  - "**/*.spec"
  - "**/*.stories"
```

> **Effective target = `target` − `exclude`**

---

## Glob Syntax

| Pattern | Matches |
|---------|---------|
| `*` | Any string within a single path segment (no `/`) |
| `**` | Any string across any number of path segments |

```yaml
"@/features/**/data/*"   # any module inside any data/ subfolder
"@/app/**/page"          # any page module anywhere under app/
```

---

## Glob+ — Variables in Patterns

Glob+ extends glob with **casing variables** that capture and transform a name from the matched target module.

### Available variables

| Variable | Casing | Example (captured: `UserAuth`) |
|----------|--------|-------------------------------|
| `{{FileName}}` | PascalCase | `UserAuth` |
| `{{fileName}}` | camelCase | `userAuth` |
| `{{file-name}}` | kebab-case | `user-auth` |
| `{{FILE_NAME}}` | CONSTANT_CASE | `USER_AUTH` |

When `target` contains a casing variable, all four casings are derived automatically — use any of them freely in clause patterns.

**Example:** target `@/features/**/{{FileName}}Container` matches `@/features/home/HomeContainer`.
- Captured name: `Home`
- In clause patterns: `{{FileName}}` → `Home`, `{{fileName}}` → `home`, `{{file-name}}` → `home`, `{{FILE_NAME}}` → `HOME`

Variables are available in: `target`, `exclude`, and all clause patterns.

### `{{TARGET_DIR}}`

Available in clause patterns only. Expands to the directory of the matched module.

```
target matched:  @/features/home/HomeContainer
{{TARGET_DIR}} → @/features/home
```

---

## Clauses

### `forbids`

Prevents the target module from importing something.

```yaml
forbids:
  - import: "@/data/http-client"   # direct import forbidden
  - import: "react"
    transitive: true               # indirect imports forbidden too
```

`transitive: true` checks the entire reachable import graph — if the module is reachable via any chain, it's a violation.

Use Glob+ variables to make patterns relative to the matched target:

```yaml
target: "@/features/**/use{{FileName}}ViewModel"
forbids:
  - import: "{{TARGET_DIR}}/{{FileName}}View"   # viewmodel must not import its View
  - import: "@/**/components/**/*"
```

**Forbid a function call:**

```yaml
forbids:
  - functional-call: fetch
```

> [!WARNING]
> `functional-call` is not yet enforced — the syntax is parsed but violations are not reported.

---

### `allows`

Whitelists imports that would otherwise be caught by a `forbids` clause. Use `allows` to carve out exceptions from a broad `forbids` rule.

**Example — a feature may only import from one other feature:**

```yaml
- id: checkout-cross-feature-imports
  description: Checkout must not depend on other features, except auth.
  target: "@/features/checkout/**"
  forbids:
    - import: "@/features/**"   # no cross-feature imports
  allows:
    - import: "@/features/auth/**"   # except: checkout needs the auth session
  fix: Remove the cross-feature import. Only @/features/auth is allowed.
```

---

### `uses`

Requires the target module to import something.

```yaml
uses:
  - import: "{{TARGET_DIR}}/{{FileName}}StateEvent"   # must directly import
  - import: "{{TARGET_DIR}}/{{FileName}}View"
    transitive: true                                   # must be in the import chain
```

`transitive: true` passes if the import appears anywhere in the reachable graph, not just as a direct import.

All `uses` entries are required — a missing import is a violation.

---

### `exists`

Requires a module file to exist at a given path.

```yaml
exists:
  - module: "{{TARGET_DIR}}/{{FileName}}View.stories"
  - module: "{{TARGET_DIR}}/use{{FileName}}ViewModel.spec"
```

> [!NOTE]
> Wildcards (`*`, `**`) are not allowed in `exists` patterns — each entry must resolve to a single deterministic path.

---

## `example`

Optional TypeScript snippet showing what correct code looks like. Used in violation output to guide the fix.

```yaml
example: |
  import { HomeStateEvent } from "@/features/home/HomeStateEvent";
  export function HomeContainer() { ... }
```
