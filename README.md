# Deslop

[![npm](https://img.shields.io/npm/v/%40ivy-apps%2Fdeslop)](https://www.npmjs.com/package/@ivy-apps/deslop)
[![npm downloads](https://img.shields.io/npm/dw/%40ivy-apps%2Fdeslop)](https://www.npmjs.com/package/@ivy-apps/deslop)
[![Haskell](https://img.shields.io/badge/Haskell-5e5086?logo=haskell&logoColor=white)](https://www.haskell.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![GitHub Stars](https://img.shields.io/github/stars/Ivy-Apps/deslop?style=social)](https://github.com/Ivy-Apps/deslop)

Deslop is a deterministic architecture guardrail for TypeScript in the AI era. Define your architectural rules once in YAML (or copy-paste from the examples), and Deslop enforces them on every run. When a rule is violated, Deslop reports exactly what broke and how to fix it — in plain language that both your team and your AI agents can act on. Check **[deslop.dev](https://deslop.dev)** to learn more.

---

## Quick Start

```bash
npm install --save-dev @ivy-apps/deslop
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

> Or run without installing: `npx @ivy-apps/deslop check .`

### Commands

| Command | What it does |
|---------|-------------|
| `deslop check <project>` | Report all rule violations |
| `deslop fix <project>` | Auto-fix violations where possible |
| `deslop baseline <project>` | Write `deslop/baseline.yaml` to silence current violations |

> [!TIP]
> Use `baseline` for known true positives you're not fixing right now. For false positives, narrow the rule target with `exclude` instead.

### CI with GitHub Actions

Deslop is free for local development. Running it in CI requires a license key — [get one at deslop.dev](https://deslop.dev). Store it as `DESLOP_LICENSE_KEY` in your repository's GitHub Secrets.

<details>
<summary>Deslop GitHub Action</summary>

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
</details>

---

## How It Works

You describe your architecture in declarative YAML rulebooks and drop them in `deslop/rules/`. Multiple files are supported — split rules by concern, team, or layer however you like. On every run, Deslop reads all rulebooks and enforces them across your entire codebase.

Rules are concise and self-documenting. A non-engineer can read a rulebook and understand the intended architecture. No plugins to author, no regex to wrestle with — just YAML that says what's allowed and what isn't.

Deslop works with **module IDs** — the aliased import paths your code already uses, like `@/features/auth/AuthService`, rather than relative file paths (not `src/features/auth/AuthService.ts`).

> [!TIP]
> Make sure your project has a `@/` path alias configured in `tsconfig.json` so Deslop can resolve all modules.

## Example: Feature-Sliced (Vertical-Sliced) Architecture

The rulebook below enforces a demo Feature-Sliced architecture and demonstrates all Deslop clause types: `forbids` (direct and transitive), `allows` (exceptions to forbids), `uses` (requires an import), and `exists` (requires a module to exist in the module graph).

```yaml
id: feature-sliced
name: Feature-Sliced Architecture
description: A demo for Feature-Sliced (Vertical-Sliced) architecture.
rules:
  - id: feature-isolation
    description: Features must not import from other features.
    target: "@/features/**" # all TS modules in features
    forbids:
      - import: "@/features/**" # can't import anything from features
    allows: # except:
      - import: "{{TARGET_DIR}}/**" # own feature is always fine
    fix: >-
      Promote shared logic to @/components, @/hooks, @/lib or an appropriate shared folder.

  - id: lib-feature-agnostic
    description: src/lib must not be coupled to specific features.
    target: "@/lib/**"
    forbids:
      - import: "@/features/**"
    fix: Promote the violating code to @/lib or an appropriate shared folder.

  # @/components, @/hooks, @/types should be feature-agnostic

  - id: no-server-in-client
    description: Client components must not import server-only modules, even transitively.
    target: "@/components/**"
    forbids:
      - import: "**/*.server"
        transitive: true
      - import: "@/server/**"
        transitive: true # a helper that imports a server action is still a violation
    fix: Move the logic to a Server Component, a server action, or an API route.

  - id: hooks-has-tests
    description: Each hook must have unit tests.
    target: "@/hooks/use{{FileName}}"
    exists:
      - module: "{{TARGET_DIR}}/use{{FileName}}.spec"
    fix: Add a use{{FileName}}.spec.ts test suite in the same directory as the hook.

  - id: tests-test-the-module-under-test
    description: Each test suite must import the TS module that it's testing.
    target: "**/{{FileName}}.spec"
    uses:
      - import: "{{TARGET_DIR}}/{{FileName}}" 
    fix: Import the TypeScript module that the test is named after.

  # components/pages has a Storybook using "exists: module"

  - id: no-tests-in-prod
    description: Production code must never import test utilities, even transitively.
    target: "**/*"
    exclude:
      - "**/*.spec"
      - "**/*.stories"
      - "@test/**"
      - "**/vitest.*"
    forbids:
      - import: "@test/**/*"
        transitive: true
      - import: "**/*.spec"
        transitive: true
    fix: Remove the import. If needed in production, extract to a non-test utility.
```

> [!TIP]
> Browse production-ready example rulebooks for MVI, Clean Architecture, Feature Sliced Design, Next.js App Router, and more in [`deslop/rules/`](./deslop/rules/).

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
    example: Optional code example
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

## Metadata

### `fix`

Plain-text instructions telling developers (and AI agents) how to resolve a violation. Deslop prints this message alongside every violation it reports.

```yaml
fix: Promote shared logic to @/components, @/hooks, @/lib, or an appropriate shared folder.
```

Keep `fix` actionable — describe what to move, extract, or remove, not just what went wrong.

### `example`

Optional TypeScript snippet showing what correct code looks like. Used in violation output to guide the fix.

```yaml
example: |
  import { HomeStateEvent } from "@/features/home/HomeStateEvent";
  export function HomeContainer() { ... }
```

---

## Comparison to popular alternatives

Check [the comparison table on deslop.dev](https://deslop.dev/#comparison).
