# Simple Fabric Ops

A composite GitHub Action that deploys changed Microsoft Fabric items using
`fabric-cicd`, then updates selected Warehouse SQL definitions using SimplePBI.
The deployment script and Python setup live in this repository; callers only
need a workflow and their Fabric source files. 
**NOTE:** This action deploys individual Fabric items and updates Warehouse SQL definitions. It does not handle deletions or moves automatically. When something is deleted or moved, it's printed as a warning but not acted upon.
Created by LaDataWeb Ignacio Barrau. If this project helps you, attribution and a link to this repository are appreciated.

## Usage

Create a workflow in your repository (e.g., .github/workflows/deploy_dev.yml):

```yaml
name: Deploy changed Fabric items

on:
  push:
    branches:
      - main
    paths:
      - 'FabricCICD/**'

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy Fabric
        uses: ladataweb/simple-fabric-ops@v1
        with:
          workspace: "WorkspaceName"
          items-directory: FabricCICD
          environment-suffix: "_Dev"
          tenant_id: ${{ secrets.AZURE_TENANT_ID }}
          app_id: ${{ secrets.AZURE_CLIENT_ID }}
          secret_key: ${{ secrets.AZURE_CLIENT_SECRET }}
```

The action performs checkout itself. `contents: read` is recommended, but can
be omitted if repository defaults already grant it. Use a runner with Bash,
Git, and support for the referenced checkout/setup-python actions; the example
uses GitHub-hosted Ubuntu.

## Inputs

| Input | Required | Description |
| --- | --- | --- |
| `workspace` | Yes | Target workspace base name. |
| `items-directory` | Yes | Fabric source folder, relative to the caller's repository root. |
| `environment-suffix` | No | Appended directly to the workspace name; defaults to empty. Include any separator, such as `_Dev`. |
| `tenant_id` | Yes | Microsoft Entra tenant ID. |
| `app_id` | Yes | Service principal application ID. |
| `secret_key` | Yes | Service principal client secret. |
| `compare-ref` | No | Deployment baseline commit or ref; defaults to `github.event.before`. |

Inputs map to the script's `WORKSPACE`, `PATH_MEDALLION`, `ENVIRONMENT`,
`AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, and `GIT_COMPARE_REF`
environment variables. Credentials are passed through step environment
variables, never command-line arguments. The service principal must have the
necessary Fabric tenant permissions and access to the target workspace.

## Deployment behavior

1. Checks out the calling repository with full history and without persisting
   checkout credentials.
2. Validates required inputs, the source folder, and the comparison commit.
   Missing or unavailable baselines fail explicitly. New-branch pushes with
   an all-zero previous commit require an explicit reviewed `compare-ref`.
   Non-push triggers also need an explicit baseline.
3. Sets up Python 3.14 and installs `fabric-cicd==1.4.0` and `simplepbi==lastest-version`.
4. Runs the central [deployment script](./ldw-fabric-item-deploy.py) from
   `github.action_path`, keeping the working directory at `github.workspace`.
5. Uses `fabric-cicd` to detect changed item identifiers, such as
   `Silver.Warehouse`, and publishes selected items first.
6. Resolves each selected Warehouse through
   `workspace.repository_items["Warehouse"][item_name].path` and sends its
   complete SQL project using `build_warehouse_parts` and
   `update_warehouse_definition`, not just changed SQL files.

No changed items means no deployment. Deletions and moves are reported; this
action does not implement a deletion deployment procedure.

Caught publish failures produce GitHub `::warning::` annotations. Partial
publish failures do not themselves fail the action; if all selected items fail
to publish, the script raises after the remaining deployment code runs.
Other errors, including existing Warehouse update errors, can still fail the
action. GitHub Actions has no native yellow "completed with issues" job status.

The default comparison covers the entire push, not just its last commit. It
does not track the last successful deployment; supply `compare-ref` explicitly
when recovering from a failed deployment or using another reviewed baseline.

## Releases

Consumers can use either tag such as `v1.0.0` (or a full commit SHA) via `owner/repo@ref`.

## License

See [LICENSE](./LICENSE).
