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
  exclude: "**/*.spec" # exclude test files from the target
  # the rule will apply to all routes excluding their tests
```

> final target = target - excludes
> The rule is applied on a module only if: 1) the module matches target and 2) the module does **not** match any of the excludes.

#### Glob+ (Glob + variables)

Glob with support for `{{FileName}}` (PascalCase), `{{fileName}}` (camelCase),
`{{file-name}}` (kebab-case), `{{FILE_NAME}}` (CONSTANT_CASE) variables. This allows for targeting enforcing specific naming conventions for your TypeScript modules.

```yaml
- id: repo-viewmodel-view
  target: "@/features/**/use{{FileName}}ViewModel" # matches useUserAuthViewModel.ts
  # the target all modules starting with "use" then having PascalCase "UserAuth"
  # and having "ViewModel" suffix
  exists:
    - "{{TARGET_DIR}}/{{FileName}}View" # requires UserAuthView.tsx
    - "{{TARGET_DIR}}/data/{{file-name}}-repo" # requires data/user-auth-repo.ts
    # must have the same words as the target but kebab-case
    - "{{TARGET_DIR}}/{{FILE_NAME}}_CONFIG" # requires USER_AUTH_CONFIG.ts
    # same words as the target but in CONSTANT_CASE
```

### `forbids` clause

Restricts the `target` module from using what's forbidden.

#### `forbids: import`

```yaml
- id: no-http-in-views
  target: "@/features/**/*View"
  forbids:
    - import: "@/data/http-client"
```

```yaml
- id: no-react-in-data-layer
  target: "@/data/**"
  forbids:
    - import: "react"
      transitive: true # forbids indirect imports, too!
  # e.g. violation: @/data/auth-repo -> @/lib/common -> @/components/input -> react
```

### `uses` clause

Forces the `target` TypeScript module to use (have) something.

#### `uses: import`

Requires the target module to import another module matching the "uses" pattern.

```yaml
- id: container-wires-view-viewmodel
  target: "@/features/**/{{FileName}}"Container" # e.g. AuthNewUserContainer
  uses:
   - import: "{{TARGET_DIR}}/{{FileName}}View"
     # the container must import from 'AuthNewUserView'
   - import: "{{TARGET_DIR}}/use{{FileName}}ViewModel"
     # the container must import from 'useAuthNewUserViewModel'
```

### `exists` claude

Require a given TS module to exist. Usually built relative to the target.

```yaml
- id: views-have-storybook-and-viewmodel
  target: "**/{{FileName}}View" # e.g. features/HomeView
  exists:
    - "{{TARGET_DIR}}/{{FileName}}View.stories" # must have features/HomeView.stories
    - "{{TARGET_DIR}}/use{{FileName}}ViewModel" # must have features/useHomeViewModel
```

> [!NOTE]
> Glob `*` and `**` can't be used for `exists` because we assert for single unique file.

### Rule metadata (making complete rules)

### Rulebook (a set of rules)
