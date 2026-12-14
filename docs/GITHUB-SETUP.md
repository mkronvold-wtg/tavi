# GitHub Setup

This page lists repository settings that support Tavi's lifecycle automation.

## Required repository features

1. Enable GitHub Actions.
2. Enable GitHub Packages access for `GITHUB_TOKEN` so workflows can publish GHCR images.
3. Enable Dependabot alerts and Dependabot security updates.
4. Enable Dependabot version updates from `.github/dependabot.yml`.
5. Enable code scanning so Trivy SARIF findings appear under GitHub Security.
6. Enable auto-merge for the repository if supported Dependabot PRs should merge automatically after required checks pass.
7. Create and install the release GitHub App and add its secrets (see [Release GitHub App](#release-github-app)), so bot-opened release, pin and BSI PRs run their required checks.

## Workflow permissions

The image publish workflow uses `GITHUB_TOKEN` with:

- `attestations: write`
- `contents: read`
- `id-token: write`
- `packages: write`

The version-release / release-pin job additionally needs:

- `contents: write`
- `pull-requests: write`

The weekly release cut and tag workflows also need:

- `contents: write` (create release branches/tags and GitHub Releases)
- `pull-requests: write` (open and auto-merge the Friday release PR)

Repository settings must allow GitHub Actions to create and approve pull requests so the Friday release PR can enable auto-merge the same way Dependabot does.

The Trivy scanning workflow uses:

- `contents: read`
- `packages: read`
- `security-events: write`

The Dependabot auto-merge workflow uses `pull_request` (GitHub blocks `pull_request_target` on public repositories by default) and does not check out PR code. It needs:

- `contents: write`
- `pull-requests: write`

Repository settings must allow GitHub Actions to create and approve pull requests for the approval step to work.

## Branch protection

Use branch protection on `main` so auto-merge waits for required checks.
Require:

1. `Validate workspace`
2. container image build jobs from `Publish container images`
3. `Scan api image`
4. `Scan web image`
5. `Scan worker image`

All supported Dependabot updates, including major updates, wait for the same
required checks before merging. Confirm that Dependabot security updates are
enabled in repository settings as well as version updates from
`.github/dependabot.yml`.

TypeScript major upgrades are ignored in Dependabot until Nest CLI and
`typescript-eslint` officially support TypeScript 7+. Workspace packages pin
`typescript` to the 6.0.x line (`~6.0.2`).

## GHCR package visibility

If the repository or packages are private, deployment hosts need permission to pull:

- `ghcr.io/mkronvold-wtg/tavi-api`
- `ghcr.io/mkronvold-wtg/tavi-web`
- `ghcr.io/mkronvold-wtg/tavi-worker`

Use `docker login ghcr.io` for Docker hosts or an image pull secret for Kubernetes clusters.

## Artifactory registry secrets

In dev, `sv4.art.e2open.com` (push edge) and `repo.ops.e2open.com` (pull / ops
LB) are CNAME aliases of the same Artifactory. Use separate tokens so publish
keeps write access while Dependabot and pull paths stay read-only:

| Secret | Purpose |
| ------ | ------- |
| `ARTIFACTORY_USERNAME` | Shared Artifactory username (often an email identity) |
| `ARTIFACTORY_RW_TOKEN` | Write token for `docker-wtg` push to `sv4.art` / `dcops-docker-repo` |
| `ARTIFACTORY_RO_TOKEN` | Read-only token for Dependabot (and other pull clients) |

Set the same names as **Dependabot secrets** as well
(`gh secret set … --app dependabot`). Dependabot registries use
`ARTIFACTORY_USERNAME` + `ARTIFACTORY_RO_TOKEN` for both `sv4.art` and
`repo.ops` URLs. Publish/refresh workflows use
`ARTIFACTORY_USERNAME` + `ARTIFACTORY_RW_TOKEN` on `sv4.art` only.

Rotate tokens in GitHub only; workflows pick up the new values on the next run.

## Release GitHub App

Events caused by `GITHUB_TOKEN` never start workflows, so PRs that workflows
open with it never run their required checks. The release cut, release-pin,
BSI refresh and update-behind workflows instead mint a token from a GitHub App.
See [CI: bot pull requests](./CI.md#bot-pull-requests-and-the-release-github-app).

1. Create a GitHub App owned by the repository owner (no webhook needed) with
   these **repository permissions**:
   - Contents: read and write
   - Pull requests: read and write
   - Workflows: read and write
2. Install it on **only** `mkronvold-wtg/tavi`.
3. Generate a private key, then add repository secrets:

   | Secret | Value |
   | ------ | ----- |
   | `RELEASE_APP_ID` | The App ID from the App's settings page |
   | `RELEASE_APP_PRIVATE_KEY` | The full contents of the downloaded `.pem` key |

4. Under **Settings → Actions → General**, set *Approval for running fork pull
   request workflows from contributors* to **Require approval for all external
   contributors**. This only gates pull requests from forks; the App opens its
   PRs from branches in this repository, so their workflows start without
   approval. If an App PR ever shows `action_required`, check this setting
   first.

## `tavi-dev` candidate deploy secrets

After internal Artifactory publish, CI deploys `sha-*` candidates to non-prod
`tavi-dev` by SSHing from the `docker-wtg` runner to the jump host and running
`update.sh`. Configure these repository secrets before the job can succeed:

| Secret | Purpose |
| ------ | ------- |
| `TAVI_DEV_SSH_KEY` | Private key accepted by the jump host for the deploy user |
| `TAVI_DEV_SSH_HOST` | Jump host hostname (for example `sv4d-jump`) |
| `TAVI_DEV_SSH_USER` | SSH username on the jump host |
| `VKS_PASSCODE` | Passcode for jump-host `k8s-login` to decrypt stored VKS/AD credentials (`PASSCODE` env) |

Optional repository variable:

| Variable | Purpose | Default |
| -------- | ------- | ------- |
| `TAVI_DEV_UPDATE_SCRIPT` | Absolute path to `update.sh` on the jump host | `/e2open/home/mkronvold/src/tavi-dev/update.sh` |

Cluster-side prerequisites (not stored in GitHub):

1. Jump host can run `update.sh` and reach cluster `sv4d-cops-nonp`.
2. Namespace `tavi-dev` exists with image pull secret `regcred` for
   `repo.ops.e2open.com`.
3. The helper's Tavi source checkout stays usable for manifest generation.

This automation does not deploy weekly `refresh-*` tags and does not modify
checked-in production pins.
