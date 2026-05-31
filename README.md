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

Or run without installing:

```bash
npx @ivy-apps/deslop check .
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

Each rule has a `fix` field — a plain-language description of how to correct the violation. Write it as you would explain the fix to a junior developer: this text is surfaced directly in violation output and is read by AI agents to auto-remediate issues. The more specific your `fix`, the more useful it is to both humans and agents.

> [!TIP]
> Browse production-ready example rulebooks for MVI, Clean Architecture, Feature Sliced Design, Next.js App Router, and more in [`deslop/rules/`](./deslop/rules/).

### Why not ESLint or Dependency Cruiser?

ESLint and Dependency Cruiser are great tools — but they weren't built for the AI era. They report violations as raw text with no structured remediation guidance, leaving agents with no clear signal on what to fix or how.

Deslop is different. Every violation surfaces the rule's `fix` field as actionable, LLM-friendly markdown — so agents can read the violation, understand the architectural intent, and apply the correct fix without guessing. Deslop is designed from the ground up for codebases where humans and AI agents collaborate.

Writing and maintaining Deslop rules is also significantly easier:

- **One tool, full coverage** — import boundaries, transitive dependency checks, and quality gates (e.g. every View must have a Storybook story, every Service must have a spec) are all first-class clauses in a single tool; no need to combine multiple third-party plugins that each need upgrading, configuring, and debugging
- **No plugin authoring** — no AST knowledge, no JavaScript boilerplate, just YAML
- **Named variables** — `{{FileName}}` and `{{TARGET_DIR}}` let a single rule cover an entire pattern across hundreds of modules
- **~5 lines per rule** — vs 20–40 lines of JS config or dense regex in alternatives
- **Self-documenting** — `id`, `description`, and `fix` fields make every rule readable by anyone on the team, including non-engineers
- **Isolated from build config** — rules live in `deslop/rules/`, separate from your ESLint, TypeScript, and bundler config, so they're easy to find, review, and PR

On top of that, Deslop is built in **Haskell** — giving it the mathematical correctness and speed that JavaScript-based tools cannot match. The feature set is purpose-built for declarative architecture enforcement:

|  | **Deslop** | **ESLint + plugin** | **Dependency Cruiser** |
|--|--|--|--|
| **Rule format** | Declarative YAML | JS config objects | Regex-heavy JS/JSON |
| **Forbid dependencies** | `forbids` | Yes | `forbidden` |
| **Allow exceptions** | `allows` | Yes | `allowed` |
| **Require a dependency** | `uses` | No | `required` |
| **Require companion files** | `exists` | No | No |
| **Transitive checks** | Yes — `transitive: true` on any rule | No | Limited — `reachable` attr, restricted to path conditions only |
| **Named path variables** | `{{FileName}}`, `{{TARGET_DIR}}` | No | No |
| **AI-native** | Yes — `fix` field gives agents and humans structured remediation steps; output is LLM-friendly markdown | No | No |
| **Dependency graph visualization** | No | No | Yes |
| **Typical rule length** | ~5 lines of YAML | ~20–40 lines of JS | ~10–20 lines of regex |
| **Engine** | Haskell | JavaScript | JavaScript |

> Deslop is not a replacement for ESLint, Biome, or other linters — use those alongside it. Deslop focuses on a bigger-picture problem: enforcing the project architecture by analysing the entire module dependency graph, something line-by-line linters are not designed to do.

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
        transitive: true # indirect imports are also flagged as violation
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
    target: "@/domain/**/{{FileName}}Service"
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
