# action-workflow-dispatch

A GitHub Actions action that triggers a [`workflow_dispatch`](https://docs.github.com/en/rest/actions/workflows#create-a-workflow-dispatch-event) event on a target repository.

## Usage

```yaml
- uses: sinofseven/action-workflow-dispatch@v1.0.0
  with:
    target_repo: org/target-repo
    workflow_id: deploy.yml
    ref: main
    token: ${{ secrets.PAT }}
```

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `target_repo` | ✅ | — | Target repository (e.g. `org/repo`) |
| `workflow_id` | ✅ | — | Workflow file name or ID (e.g. `deploy.yml`) |
| `ref` | ✅ | — | Branch or tag to run the workflow on (e.g. `main`) |
| `token` | ✅ | — | PAT with Actions (Read and write) permission on the target repository |
| `inputs` | — | `{}` | JSON object string to pass as workflow inputs |

### Token permissions

When using a fine-grained PAT, the following permission is required on the target repository:

- **Repository permissions > Actions > Read and write**

## Examples

### Passing inputs

```yaml
- uses: sinofseven/action-workflow-dispatch@v1.0.0
  with:
    target_repo: org/target-repo
    workflow_id: deploy.yml
    ref: main
    token: ${{ secrets.PAT }}
    inputs: '{"env": "production", "sha": "${{ github.sha }}"}'
```

In the target workflow, the inputs are available via `github.event.inputs`:

```yaml
on:
  workflow_dispatch:
    inputs:
      env:
        required: true
      sha:
        required: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - run: echo "env=${{ github.event.inputs.env }}"
```

## License

[MIT](LICENSE)
