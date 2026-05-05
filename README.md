# Deslop

Write any arbitrary architecture as Deslop YAML DSL rules and enforce it.

## Deslop Rules DSL syntax

Deslop is optimized to describe TypeScript modules architecture.
So everything in Deslop speaks about aliased module ids (e.g. `@/lib/util`
instead of `src/lib/util.ts`).

### Target with `target` and `exclude`

#### Simple Globs

```yaml
- id: routes-rule
  target: "@/app/api/**/route" # all API routes in src/app/api
  exclude: "**/*.spec" # exclude test files
```

#### Glob+ (Glob + variables)

Glob with support for `{{FileName}}` (PascalCase), `{{fileName}}` (camelCase),
`{{file-name}}` (kebab-case), `{{FILE_NAME}}` (CONSTANT_CASE) variables.

```yaml
- id: repo-viewmodel-view
  target: "@/features/**/use{{FileName}}ViewModel" # matches useUserAuthViewModel.ts
  exists:
    - "{{TARGET_DIR}}/{{FileName}}View" # requires UserAuthView.tsx
    - "{{TARGET_DIR}}/data/{{file-name}}-repo" # requires data/user-auth-repo.ts
    - "{{TARGET_DIR}}/{{FILE_NAME}}_CONFIG" # requires USER_AUTH_CONFIG.ts
```

### `forbidden` clause

Restricts the `target` module from using what's `forbidden`.

#### `forbidden: import`

```yaml
- id: no-http-in-views
  target: "@/features/**/*View"
  forbidden:
    - import: "@/data/http-client"
```

```yaml
- id: no-react-in-data-layer
  target: "@/data/**"
  forbidden:
    - import: "react"
      transitive: true # forbids indirect import, too!
```

### `uses` clause

#### `uses: import`

### `exists` claude

### Rule metadata (making complete rules)

### Rulebook (a set of rules)
