# Deslop

[![npm](https://img.shields.io/npm/v/%40ivy-apps%2Fdeslop)](https://www.npmjs.com/package/@ivy-apps/deslop)
[![npm downloads](https://img.shields.io/npm/dw/%40ivy-apps%2Fdeslop)](https://www.npmjs.com/package/@ivy-apps/deslop)
[![Haskell](https://img.shields.io/badge/Haskell-5e5086?logo=haskell&logoColor=white)](https://www.haskell.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

Deslop is a deterministic architecture guardrail for TypeScript in the AI era. Define your architectural rules once in YAML (or copy-paste from the examples), and Deslop enforces them on every run. When a rule is violated, Deslop reports exactly what broke and how to fix it — in plain language that both your team and your AI agents can act on.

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

### CI with GitHub Actions

Deslop is free for local development. Running it in CI requires a license key — [get one at deslop.dev](https://deslop.dev). Store it as `DESLOP_LICENSE_KEY` in your repository's GitHub Secrets.

```yaml
name: Architecture Check

on:
  push:
    branches: [main]
  pull_request:

jobs:
  deslop:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v6
        with:
          node-version: 20
          cache: npm

      # Assumes Deslop is listed in package.json devDependencies
      # and "deslop": "deslop check ." is in your scripts
      - run: npm ci

      - run: npm run deslop
        env:
          DESLOP_LICENSE_KEY: ${{ secrets.DESLOP_LICENSE_KEY }}
```

---

## How It Works

Deslop works with **module IDs** — the aliased import paths your code already uses, like `@/features/auth/AuthService`, rather than relative file paths. Drop your rules in `deslop/rules/*.yaml` and run `deslop check`.

> [!TIP]
> Make sure your project has a `@/` path alias configured in `tsconfig.json` so Deslop can resolve all modules.

Each rule has a `fix` field — a plain-language description of how to correct the violation. Write it as you would explain the fix to a junior developer: this text is surfaced directly in violation output and can be read by AI agents to auto-remediate issues.

> [!TIP]
> Browse production-ready example rulebooks for MVI, Clean Architecture, Feature Sliced Design, Next.js App Router, and more in [`deslop/rules/`](./deslop/rules/).

---

## Example: Next.js Layered Architecture

The rulebook below enforces a clean layered architecture for a Next.js app. It demonstrates all Deslop clause types: `forbids` (direct and transitive), `forbids` + `allows`, `uses`, and `exists`.

```yaml
id: nextjs-layered
name: Next.js Layered Architecture
description: >-
  Clean separation between UI, domain, and data.
  Features stay isolated from each other.
  Server actions are always authenticated.
rules:
  # forbids + allows: feature isolation with a shared exception
  - id: feature-isolation
    description: Features must not import from sibling features.
    target: "@/features/**/*"
    forbids:
      - import: "@/features/**"
    allows:
      - import: "{{TARGET_DIR}}/**"      # own feature is always fine
      - import: "@/features/shared/**"   # shared feature is the sanctioned exception
    fix: >-
      Move shared logic to @/features/shared, or pass data via props and events.

  # forbids (transitive): UI components must never touch the DB layer
  - id: ui-no-db
    description: UI components must not depend on the DB layer, even transitively.
    target: "@/components/**"
    forbids:
      - import: "@/server/db/**"
        transitive: true
    fix: >-
      Fetch data in a server action or page component, then pass it as props.
      UI components must not import anything that reaches into the DB layer.

  # forbids (direct): domain logic stays pure TypeScript
  - id: domain-no-framework
    description: Domain logic must not import Next.js or React.
    target: "@/domain/**"
    forbids:
      - import: "next/**"
      - import: "react"
    fix: >-
      Domain logic is plain TypeScript. Move any framework-specific code
      to the UI layer or a server action.

  # uses: every server action must verify the session
  - id: action-requires-auth
    description: Every server action must verify the user session before doing work.
    target: "@/server/actions/**"
    uses:
      - import: "@/server/auth/session"
    fix: >-
      Import getSession from @/server/auth/session at the top of the action
      and handle the unauthenticated case before proceeding.

  # exists: every domain service must have a unit test
  - id: domain-service-has-spec
    description: Every domain service must have a unit test.
    target: "@/domain/**/*Service"
    exists:
      - module: "{{TARGET_DIR}}/{{FileName}}Service.spec"
    fix: Add a spec file next to the service file.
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
