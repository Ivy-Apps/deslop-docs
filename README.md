# Deslop

Write any arbitrary architecture as Deslop YAML rules and enforce it across your TypeScript codebase.

## Overview

Deslop works with **module IDs** — aliased paths like `@/features/home/HomeView` instead of `src/features/home/HomeView.ts`. Rules are placed in `deslop/rules/*.yaml` at the project root. Each file is a **Rulebook**.

## Rulebook structure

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

Each rulebook require fields: `id`, `name`, `description`, `rules`.
Each rule requires: `id`, `description`, `target`, `fix`.

---

## Targeting modules

### `target`

Glob+ pattern selecting which modules the rule applies to.

```yaml
target: "@/app/**/route"        # all API routes
target: "@/features/**/*View"   # all View modules
```

### `exclude`

Removes modules from the target. Accepts a list of Glob+ patterns.

```yaml
target: "@/features/**/*"
exclude:
  - "**/*.spec"   # skip test files
  - "**/*.stories"
```

> **Effective target = `target` − `exclude`**

---

## Glob syntax

| Pattern | Matches |
|---------|---------|
| `*` | Any string within a single path segment (no `/`) |
| `**` | Any string across any number of path segments |

```yaml
"@/features/**/data/*"   # any module inside any data/ subfolder
"@/app/**/page"          # any page module anywhere under app/
```

---

## Glob+ — variables in patterns

Glob+ extends glob with **casing variables** that capture and transform a name from the target module.

### Available variables

| Variable | Casing | Example |
|----------|--------|---------|
| `{{FileName}}` | PascalCase | `HomeFeature` |
| `{{fileName}}` | camelCase | `homeFeature` |
| `{{file-name}}` | kebab-case | `home-feature` |
| `{{FILE_NAME}}` | CONSTANT_CASE | `HOME_FEATURE` |

Variables are available in: `target`, `exclude`, and all clause patterns.

### How casing capture works

When `target` contains a casing variable, the matched text is captured and **all four casings are derived automatically** — you can freely use any of them in clause patterns, regardless of which variable appeared in `target`.

**Example:** target `@/features/**/{{FileName}}Container` matches `@/features/home/HomeContainer`.
- Captured name: `Home`
- In clause patterns: `{{FileName}}` → `Home`, `{{fileName}}` → `home`, `{{file-name}}` → `home`, `{{FILE_NAME}}` → `HOME`

**Multi-word example:** target matches `@/features/auth/UserAuthContainer`.
- Captured name: `UserAuth`
- `{{FileName}}` → `UserAuth`, `{{fileName}}` → `userAuth`, `{{file-name}}` → `user-auth`, `{{FILE_NAME}}` → `USER_AUTH`

The tokenizer splits on `UpperCase` boundaries, `-`, and `_`.

### `{{TARGET_DIR}}`

Available in clause patterns (not in `target`/`exclude`). Expands to the directory of the matched module.

```
target: @/features/home/HomeContainer
{{TARGET_DIR}} → @/features/home
```

---

## Clauses

### `forbids`

Prevents the target module from importing something.

```yaml
forbids:
  - import: "@/data/http-client"          # direct import forbidden
  - import: "react"
    transitive: true                       # indirect imports forbidden too
```

`transitive: true` checks the entire reachable import graph — if `react` is reachable via any chain, it's a violation.

Use Glob+ variables to make it relative to the target:

```yaml
target: "@/features/**/use{{FileName}}ViewModel"
forbids:
  - import: "{{TARGET_DIR}}/{{FileName}}View"  # viewmodel must not import its View
  - import: "@/**/components/**/*"
```

**Forbid a function call:**

```yaml
forbids:
  - functional-call: fetch   # disallow calling fetch() directly
```

### `uses`

Requires the target module to import something.

```yaml
uses:
  - import: "{{TARGET_DIR}}/{{FileName}}StateEvent"  # must directly import
  - import: "{{TARGET_DIR}}/{{FileName}}View"
    transitive: true                                  # must be in import chain
```

`transitive: true` passes if the import is anywhere in the reachable graph, not just a direct import.

Multiple `uses` entries are all required.

### `exists`

Requires a module file to exist at a given path.

```yaml
exists:
  - module: "{{TARGET_DIR}}/{{FileName}}View.stories"
  - module: "{{TARGET_DIR}}/use{{FileName}}ViewModel.spec"
```

> Wildcards (`*`, `**`) are **not allowed** in `exists` patterns — each entry must resolve to a single deterministic path.

---

## `execution-context`

Annotates a rule's target as client-side or server-side code. Optional.

```yaml
execution-context: client   # or: server
```

---

## `example`

Optional TypeScript example showing what correct code looks like.

```yaml
example: |
  import { HomeStateEvent } from "@/features/home/HomeStateEvent";
  export function HomeContainer() { ... }
```

---

## Complete example

```yaml
id: feature-architecture
name: Feature Architecture
description: Enforces the Container / View / ViewModel pattern
rules:

  - id: container-wires-view-and-viewmodel
    description: A Container must import its View and ViewModel from the same directory.
    target: "@/features/**/{{FileName}}Container"
    execution-context: client
    uses:
      - import: "{{TARGET_DIR}}/{{FileName}}StateEvent"
      - import: "{{TARGET_DIR}}/use{{FileName}}ViewModel"
      - import: "{{TARGET_DIR}}/{{FileName}}View"
        transitive: true
    fix: Import the StateEvent, ViewModel, and View from {{TARGET_DIR}}.

  - id: viewmodel-no-ui
    description: ViewModels must not import UI components or use fetch directly.
    target: "@/features/**/use{{FileName}}ViewModel"
    execution-context: client
    forbids:
      - functional-call: fetch
      - import: "{{TARGET_DIR}}/{{FileName}}View"
      - import: "@/**/components/**/*"
    fix: Move fetch calls to a repository. Move JSX to the View.

  - id: viewmodel-has-spec
    description: Every ViewModel must have a corresponding spec file.
    target: "@/features/**/use{{FileName}}ViewModel"
    exists:
      - module: "{{TARGET_DIR}}/use{{FileName}}ViewModel.spec"
    fix: Create use{{FileName}}ViewModel.spec.ts in the same directory.

  - id: data-layer-no-react
    description: Data layer must not transitively depend on React.
    target: "@/features/**/data/**"
    forbids:
      - import: "react"
        transitive: true
    fix: Remove React imports. Move React-dependent code to a ViewModel or Container.
```
