# SchemGuard GitHub Action

Detect breaking API changes in your pull requests. Automatically blocks PRs that break API contracts and posts a summary comment.

## Quick Start

```yaml
name: API Compatibility Check
on: [pull_request]

jobs:
  schema-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: schemaguard/action@v1
        with:
          spec: './openapi.yaml'
          baseline: './baseline/openapi.yaml'
```

That's it. Every PR gets checked for breaking API changes.

## What It Does

1. ✅ Compares your current OpenAPI spec against a baseline
2. ❌ Blocks the PR if breaking changes are detected
3. 💬 Posts a comment on the PR with the full diff
4. 📊 Outputs structured results for downstream steps

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `spec` | Yes | — | Path to current OpenAPI spec |
| `baseline` | Yes | — | Path to baseline OpenAPI spec |
| `format` | No | `human` | Output format: `human` or `json` |
| `fail-on-breaking` | No | `true` | Fail the check on breaking changes |
| `comment-on-pr` | No | `true` | Post summary comment on PR |
| `node-version` | No | `20` | Node.js version |

## Outputs

| Output | Description |
|--------|-------------|
| `has-breaking` | `true` if breaking changes detected |
| `breaking-count` | Number of breaking changes |
| `total-changes` | Total changes detected |
| `diff-output` | Full human-readable diff |

## Example: Use Outputs in Workflow

```yaml
- uses: schemaguard/action@v1
  id: schema-check
  with:
    spec: './openapi.yaml'
    baseline: './baseline.yaml'
    fail-on-breaking: 'false'  # Don't fail, handle manually

- name: Notify on breaking changes
  if: steps.schema-check.outputs.has-breaking == 'true'
  run: |
    echo "Found ${{ steps.schema-check.outputs.breaking-count }} breaking changes!"
    # Send Slack notification, create issue, etc.
```

## Example: Multiple Specs

```yaml
- uses: schemaguard/action@v1
  with:
    spec: './api/v1/openapi.yaml'
    baseline: './api/v1/baseline.yaml'

- uses: schemaguard/action@v1
  with:
    spec: './api/v2/openapi.yaml'
    baseline: './api/v2/baseline.yaml'
```

## Breaking Changes Detected

SchemGuard catches these breaking changes:

- 🗑️ Removed endpoints or HTTP methods
- ⚠️ New required parameters or request fields
- 🔄 Changed field types (string → integer)
- 📉 Removed response fields
- 🔒 Changed authentication requirements
- 📋 Narrowed enum values
- ❌ Removed response status codes

## PR Comment Preview

When breaking changes are found, SchemGuard posts:

> ## 🚨 SchemGuard: Breaking API Changes Detected
> 
> <details>
> <summary>❌ View full diff</summary>
> 
> ```
> Found 3 change(s):
> 
> ❌ BREAKING CHANGES (2):
>   ⛔ [endpoint-removed]
>      Endpoint removed: DELETE /users/{id}
>   ⛔ [field-type-changed]
>      Parameter type changed: id (string → integer)
> ```
> </details>

## Links

- [SchemGuard CLI](https://github.com/sethclawd-prog/schemaguard)
- [npm package](https://www.npmjs.com/package/@sethclawd/schemaguard)

## License

MIT
