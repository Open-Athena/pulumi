# Pulumi Reusable Workflow

A GitHub Actions reusable workflow for running Pulumi with nice PR comments and diff highlighting.

## Features

- **Diff highlighting**: Uses `--patch` flag for GitHub-compatible diff output (markers at column 0)
- **PR comments**: Automatically posts Pulumi output as collapsible PR comments with deep links
- **Caching**: Caches the Pulumi binary build across runs
- **Flexible auth**: Supports GCP (for Pulumi backend) and AWS (for resources)

## Usage

```yaml
name: Infrastructure

on:
  workflow_dispatch:
    inputs:
      cmd:
        description: 'Pulumi command'
        required: true
        default: 'preview'
        type: choice
        options: [preview, up, refresh]
      stack:
        description: 'Pulumi stack'
        required: true
        default: 'dev'

permissions:
  id-token: write
  contents: read
  pull-requests: write
  actions: read

jobs:
  pulumi:
    uses: Open-Athena/pulumi/.github/workflows/pulumi.yml@<commit SHA> # v1
    with:
      cmd: ${{ inputs.cmd }}
      stack: ${{ inputs.stack }}
      working-directory: infra  # optional, defaults to repo root
    secrets: inherit
```

Pin a commit SHA from the `v1` branch, not `@v1` itself: orgs that require SHA-pinned actions reject `@v1`, and a pin keeps a later push to `v1` from changing what runs with your cloud credentials.

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `cmd` | Yes | - | Pulumi command: `preview`, `up`, or `refresh` |
| `stack` | Yes | - | Pulumi stack name |
| `working-directory` | No | `.` | Directory containing Pulumi project |
| `python-version` | No | `3.11` | Python version |
| `aws-region` | No | `us-east-1` | AWS region |
| `aws-role` | No | - | AWS role ARN (overrides `PULUMI_AWS_ROLE` var) |
| `comment-on-pr` | No | `true` | Post output as PR comment |
| `environment` | No | - | GitHub Environment for the job (see [Security](#security)) |
| `allowed-actors` | No | - | Space-separated GitHub logins allowed to run the job (see [Security](#security)) |

## Security <a id="security"></a>

Inputs are validated (`cmd` ∈ {`preview`, `up`, `refresh`}; stack / project / directory names restricted to `[A-Za-z0-9._/-]`, no `..`) before any cloud credentials are issued, and reach shell scripts only via `env:`, never `${{ }}` interpolation.

The workflow `uses:` only GitHub-owned actions, pinned to commit SHAs. GCP Workload Identity Federation and AWS `AssumeRoleWithWebIdentity` are done inline, not via `google-github-actions/auth` / `aws-actions/configure-aws-credentials`.

Callers that can `pulumi up` privileged infrastructure should pass `environment:`, configure that GitHub Environment with required reviewers and a deployment-branch policy, and pin cloud trust to it, e.g. an AWS role trust condition `token.actions.githubusercontent.com:sub` = `repo:<owner>/<repo>:environment:<name>` (and the GCP equivalent, a `principal://…/subject/repo:<owner>/<repo>:environment:<name>` binding). A trust on `repo:<owner>/<repo>:*` lets any branch, or any `workflow_dispatch` by anyone with write access, assume the role.

Where required reviewers aren't available (GitHub offers them for private repos only on Enterprise plans), `allowed-actors` limits who can run the job: both the user who triggered the run and whoever starts a re-run of it must be listed. It's checked in the job that gets credentials, before authenticating, because a partial re-run reuses earlier jobs' results: an allowlist check in a separate `needs:` job is skipped when a non-listed user re-runs only the failed job.

## Required Variables

Set these as repository or organization variables:

- `GCP_WORKLOAD_IDENTITY_PROVIDER`: GCP Workload Identity provider (if using GCS backend)
- `GCP_SERVICE_ACCOUNT`: GCP service account (if using GCS backend)
- `PULUMI_AWS_ROLE`: AWS role ARN for Pulumi to assume

## Secrets

- `PULUMI_ACCESS_TOKEN`: Pulumi Cloud access token (if using Pulumi Cloud backend)

## About

This workflow uses a [Pulumi fork](https://github.com/Open-Athena/pulumi) that adds a `--patch` flag
for unified diff format output. This enables proper syntax highlighting in GitHub PR comments.

See [patch-output-spec.md](./patch-output-spec.md) for the spec.
