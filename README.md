# octopus-platform-hub

Platform Hub config for [markharrison.octopus.app](https://markharrison.octopus.app). Octopus reads and writes the files under `.octopus/` through its Platform Hub Git connection, so most changes here come from publishing in the Octopus UI rather than hand edits.

## What's in here

### Process templates

Found in `.octopus/markharrison/process-templates/`.

| Template | What it does |
|---|---|
| `kubernetes-yaml-deployment` | Golden path Kubernetes deployment, where the application team supplies the YAML manifests |
| `argocd-update-image-tags` | Updates image tags in an Argo CD application |
| `argocd-update-application-manifests` | Updates manifests in an Argo CD application from a template |
| `github-verify-build-artifacts-docker` | Verifies GitHub build attestations for a Docker image before it's deployed |

### Project templates

`kubernetes-yaml-manifests` lives in `.octopus/markharrison/project-templates/`. It builds a project around the Kubernetes YAML deployment template, with its own channel, Dev/Test/Prod lifecycle, parameters and variables.

### Policies

Found in `.octopus/markharrison/policies/`:

- `itsm_require_octopus_approval`: projects in scope need an Octopus approval before production. It's scoped to the Harrison Group space.
- `require_attestation_verification`: projects must include the attestation verification process template.
- `octopus_space_runbook_ref_rules`: rules for which Git refs runbooks can run from.

### Other folders

- `.octopus/octopus.markharrison.dev/` holds a sample process template for a separate test instance.
- `scripts/` has `HelloWorld.ps1` and `hello_world.sh`, two small scripts for testing steps that run a script from Git.

## Workflows

Both workflows in `.github/workflows/` run by hand from the Actions tab.

**Create Octopus Project from Template** takes a project name and:

1. Creates the project in the Harrison Group space from the `kubernetes-yaml-manifests` project template.
2. Copies `manifests/sample-app/sample-app.yaml` in [kubernetes-apps](https://github.com/harrisonmeister/kubernetes-apps) to `manifests/<name>/<name>.yaml` and pushes it.
3. Puts the project under version control in [markharrison.octopus.app](https://github.com/harrisonmeister/markharrison.octopus.app), under `.octopus/harrison-group/<name>`, using the `GitHub-harrisonmeister` library Git credential.
4. Fills in the template parameters: worker pool, target tag, environments and the manifest path.

**Delete Octopus Templated Project** takes a project name, deletes the project, and removes its folders from both repos.

### Setup

The workflows sign in to Octopus with GitHub OIDC, so there's no Octopus API key.

| Kind | Name | Value |
|---|---|---|
| Variable | `OCTOPUS_URL` | `https://markharrison.octopus.app` |
| Variable | `OCTOPUS_SPACE` | `Harrison Group` |
| Variable | `OCTOPUS_SERVICE_ACCOUNT_ID` | The service account's ID |
| Environment secret (`automation`) | `GH_ACTIONS_PAT` | A token with contents read and write on kubernetes-apps and markharrison.octopus.app |

The `automation` environment holds `GH_ACTIONS_PAT` and only allows the `main` branch to deploy to it.

On the Octopus side, the service account needs:

- an OIDC identity for this repo's `automation` environment (subject `repo:harrisonmeister/octopus-platform-hub:environment:automation`)
- a team role in Harrison Group with project create, edit and delete, plus process and variable view and edit
- `GitCredentialView`, so the create workflow can look up the Git credential

Project conversion uses a library Git credential, not the GitHub App connection, because service accounts can't authorize with GitHub.
