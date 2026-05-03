# Deslop

Write any arbitrary architecture as Deslop YAML DSL rules and enforce it.

## Deslop Rules DSL syntax

Deslop is optimized to describe TypeScript modules architecture.
So everything in Deslop speaks about aliased module ids (e.g. `@/lib/util`
instead of `src/lib/util.ts`).

### Target with `target` and `excludes`
```yaml
- id: routes-rule
  target: "@/app/api/**/route" # all API routes in src/app/api
  exclude: "**/*.spec" # exclude test files
```

### `forbidden` clause

#### `forbidden: import`

### `uses` clause

#### `uses: import`

### `exists` claude
