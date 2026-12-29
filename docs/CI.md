# Continuous Integration and Security Scanning

Tavi uses GitHub Actions to validate code, publish attestable container images,
scan artifacts, and automate reviewed dependency maintenance. The supported
Node baseline is 26, declared in `.node-version` and `package.json`.

See [`WORKFLOWS.md`](./WORKFLOWS.md) for the public/private lane map and
sequence, [`LCM.md`](./LCM.md) for promotion and rollback, and
[`GITHUB-SETUP.md`](./GITHUB-SETUP.md) for required repository settings.

## Workflows

| Workflow                        | When it runs                                               | What it does                                                                                                                                                                                                                                           |
| ------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Publish container images`      | Every PR, `main`, `v*` tags, or manual dispatch            | Detects container-relevant PR changes; validates and builds API/web/worker images only when needed, publishing public GHCR images and internal Artifactory images from the trusted `docker-wtg` runner outside PRs. After each internal digest is pushed, Trivy blocks unexcepted fixable High/Critical findings before `deploy-tavi-dev`. A `v*` tag also opens a release-pin PR. |
| `Scan container images`         | Every PR, `main`, manual dispatch, or a successful refresh | Detects container-relevant PR changes; scans applicable API, web, and worker images with Trivy and uploads High/Critical SARIF findings to GitHub code scanning.                                                                                       |
| `Refresh container images`      | Mondays at 08:17 UTC or manual dispatch                    | Re-validates, tests, rebuilds, attests, and scans candidate `latest` and timestamped refresh images. Public GHCR refresh scans are informational (`exit-code: 0`); internal Artifactory refreshes from `docker-wtg` use the same fixable High/Critical gate as internal publish. It does not deploy them. |
| `Refresh BSI images`            | Mondays 07:23 UTC, push to `main` touching BSI pins, or manual dispatch | Internal lane only: resolves latest Bitnami Secure Image tags from `sv4.art` on `docker-wtg`, updates `infra/images/bsi-*.pin.json`, syncs k8s consumers to `repo.ops` pull refs, opens a pin PR when the candidate moves, and deploys the pin to `tavi-dev` after it lands on `main`. |
| `Cut weekly release`            | Fridays 13:00 UTC (GitHub may start it late) or manual     | Opens a version-bump PR from the latest default-branch tip when there is work to release. Patch by default; minor when `CHANGELOG.md` Unreleased contains a marked Features or Breaking section. Enables auto-merge after required checks.           |
| `Tag release`                   | Push to `main` that lands a `Release x.y.z` commit         | Creates the annotated `v*` tag and GitHub Release notes from the changelog section. Then dispatches `Publish container images` on the tag (a `GITHUB_TOKEN` tag push does not trigger it), which publishes images and opens the release-pin PR.                                                                                                       |
| `Auto-merge dependency updates` | Dependabot PR events                                       | Approves supported npm, GitHub Actions, and Docker updates of every version type after required checks succeed.                                                                                                                                        |

## Validation

The publish and refresh workflows run:

1. `corepack pnpm install --frozen-lockfile`
2. Builds for `@tavi/config` and `@tavi/schemas`
3. API Prisma client generation
4. `corepack pnpm lint`
5. `corepack pnpm typecheck`
6. `corepack pnpm test`

Image builds are independent per service. Every pull request creates the
required workspace, image-build, and image-scan check runs. Pull requests that
do not modify container-relevant inputs skip those jobs successfully; changes
to application code, packages, container definitions, dependency metadata, or
the relevant workflows run the full candidate-image validation without
publishing. If change detection fails, the workflows run the full validation
instead of skipping it. Run the same root commands locally with Node 26 before
opening a change.

## Internal Artifactory publication

Trusted pushes to the default branch or a version tag (`v*`) build API, web,
and worker images again on the repository-scoped `docker-wtg` self-hosted
runner. Those images are published to
`sv4.art.e2open.com/dcops-docker-repo/tavi-{api,web,worker}` with the same
`latest`, ref, and SHA tag policy as public images. The job logs in with
repository secrets `ARTIFACTORY_USERNAME` and `ARTIFACTORY_RW_TOKEN` via
`docker/login-action` so the write credential can be rotated in GitHub without
touching runner host config. (`sv4.art` and `repo.ops` are CNAME aliases in
dev; push always targets `sv4.art`.)

The `build-and-publish-internal` job is gated to
`github.event_name == 'push'` limited to `refs/heads/main` or
`refs/tags/v*`, and uses `always()` plus an explicit
`needs.validate.result == 'success'` check so a skipped PR-only `changes`
ancestor does not suppress the job on main/tag pushes. Neither
`workflow_dispatch` nor any other branch ref can reach it. Scheduled
refreshes enforce the same default-branch guard and the same Artifactory
login secrets.

After each internal image is pushed, `build-and-publish-internal` scans the
exact `sv4.art.e2open.com` digest with `aquasecurity/trivy-action@v0.36.0`
(fixable High/Critical findings, subject to `.trivyignore.yaml`, with a table
report retained 180 days as `internal-<service>-trivy-report`). That scan uses
`exit-code: "1"`, so an unexcepted fixable High/Critical finding fails the
matrix job and blocks `deploy-tavi-dev`. This is stricter than the public GHCR publish scan, which
keeps `exit-code: "0"` and leaves enforcement to `trivy-scan.yml`.

The internal matrix is serialized because Tavi currently has one matching
runner. GitHub-hosted runners continue to build and publish public GHCR
images, while Kubernetes deployments consume the internal Artifactory service
through `repo.ops.e2open.com`.

### Dependabot and private app images

Dependabot Docker updates use read-only registries `artifactory-sv4` and
`artifactory-repo-ops` with Dependabot secrets `ARTIFACTORY_USERNAME` and
`ARTIFACTORY_RO_TOKEN`. Kubernetes pins for `tavi-api` / `tavi-web` /
`tavi-worker` remain ignored: those are immutable release pins managed by
publish/release-pin automation.

### Image lanes: public vs internal/BSI

Tavi keeps two parallel image supply chains:

| Lane | Registries | Runners | Used by |
| ---- | ---------- | ------- | ------- |
| **Public** | Docker Hub, GHCR | GitHub-hosted, dockerhost-home | Local compose (`infra/docker`), public GHCR app images, Dependabot for compose base images |
| **Internal / BSI** | `sv4.art` (push/source), `repo.ops` (cluster pull) | `docker-wtg` self-hosted | Artifactory `tavi-{api,web,worker}`, Bitnami Secure Images, `tavi-dev` Kubernetes |

Do not point `tavi-dev` at Docker Hub or GHCR for runtime images.

### BSI PostgreSQL candidates

In-cluster Postgres (internal-db path / tavi-dev) uses Broadcom **Bitnami Secure
Images** already published into Artifactory, not a mirrored Docker Hub
`postgres` image.

| Item | Value |
| ---- | ----- |
| Source (resolve latest) | `sv4.art.e2open.com/bitnami-docker-secure/containers/debian-12/postgresql:latest` |
| Pin file | `infra/images/bsi-postgresql.pin.json` |
| Cluster pull ref | `repo.ops.e2open.com/bitnami-docker-secure/containers/debian-12/postgresql@sha256:…` |
| Consumer | `infra/k8s/k8s-with-internal-db/postgres-statefulset.yaml` |
| Sync command | `node scripts/sync-bsi-pins.mjs` |
| Workflow | `Refresh BSI images` (RO Artifactory login via `ARTIFACTORY_RO_TOKEN`) |

Weekly (and on dispatch) the workflow pulls `:latest` on `docker-wtg`, compares
the digest to the pin, and opens a PR when Broadcom/BSI refreshes land on
`sv4.art`. After the pin merges to `main`, the same workflow deploys to
`tavi-dev` through the jump-host `update.sh` path (with `VKS_PASSCODE`).

Public compose continues to use Docker Hub `postgres:…` pins for
dockerhost-home / local development.

### Candidate deploy to `tavi-dev`

After all three internal images publish successfully, the `Deploy candidates to
tavi-dev` job runs on the same `docker-wtg` runner and SSHes to the jump host
configured by repository secrets. It invokes the external
`tavi-dev/update.sh` helper with the short commit id that matches the
Artifactory `sha-<shortsha>` tags (docker metadata short SHA, 7 hex chars).

| Input | Source |
| ----- | ------ |
| SSH private key | secret `TAVI_DEV_SSH_KEY` |
| SSH host | secret `TAVI_DEV_SSH_HOST` (for example `sv4d-jump`) |
| SSH user | secret `TAVI_DEV_SSH_USER` |
| VKS login passcode | secret `VKS_PASSCODE` (exported on the jump host as `PASSCODE` / `VKS_PASSCODE` for `k8s-login`) |
| Remote helper path | optional variable `TAVI_DEV_UPDATE_SCRIPT` (default `/e2open/home/mkronvold/src/tavi-dev/update.sh`) |
| Candidate id | first 7 chars of `github.sha` (no `sha-` prefix) |
| Image digests | workflow artifacts from internal publish, exported as `TAVI_{API,WEB,WORKER}_DIGEST` |

This path targets namespace `tavi-dev` on the non-prod cluster defaults from
`infra/k8s/tavi-dev.defaults.env`. It is intentionally separate from the
immutable release-pin PR used for production promotion. Weekly `refresh-*`
images are not deployed here.

App images still build from public/GitHub-hosted bases today; expanding BSI base
images for `tavi-api`/`web`/`worker` Dockerfiles and Xray policy gates remain
follow-on work. PostgreSQL on tavi-dev is already on the BSI lane.

## Weekly product release

Dependabot runs on its weekly cadence (typically Monday). The product release is a separate Friday workflow so dependency updates can land and soak before a version cut.

1. `Cut weekly release` runs Fridays at 13:00 UTC (07:00 or 08:00 America/Chicago, depending on DST) or on demand. There is no wall-clock gate: GitHub often starts scheduled runs hours late, and an exact-hour gate previously skipped every run. Re-runs are safe because an existing release branch or PR is reused.
2. [`scripts/cut-release.mjs`](../scripts/cut-release.mjs) inspects commits since the last `Release x.y.z` commit and the `## Unreleased` changelog section.
3. If there is nothing to ship, the workflow exits successfully without opening a PR.
4. If the computed `release/vx.y.z` branch or its open release PR already exists, the workflow exits successfully without changing it and logs the existing PR URL when one is available.
5. Otherwise it bumps every workspace `package.json` and `packages/config/src/app-version.ts`, folds Unreleased notes into a dated version section, opens `Release x.y.z`, and enables auto-merge.
6. After that PR merges, `Tag release` creates `vx.y.z` and a GitHub Release. Existing `Publish container images` tag handling publishes images and opens the immutable release-pin PR.

Bump rule:

- **patch** by default
- **minor** when Unreleased contains a marked `### Features` or `### Breaking Changes` section
- major remains manual

### Release recovery and security prerequisites

Release candidates must not bypass outstanding runtime security remediation.
Merge the approved security fixes to the default branch before recovering or
approving a release candidate. Major npm/framework updates are separately
reviewed and do not auto-merge with the routine dependency lanes.

When the weekly cut reports an existing release branch or release PR:

1. Open the URL emitted in the `Existing release candidate` workflow notice,
   or run `gh pr list --repo mkronvold-wtg/tavi --state open --base main --head release/vX.Y.Z --json url,mergeable,headRefOid`.
2. Do **not** rerun the cut expecting it to overwrite the candidate, and never
   force-push, delete, or recreate `release/vX.Y.Z`.
3. After the security fixes are on `main`, update the existing candidate through
   its reviewed PR: fetch `origin/main`, merge it into `release/vX.Y.Z`, resolve
   conflicts, run the required checks, and push the resulting normal
   fast-forward/non-force update.
4. Confirm the PR's version and changelog are still correct, obtain required
   approvals, and allow auto-merge (or merge it through the approved release
   path). `Tag release` then creates the tag, `Publish container images`
   publishes the images and deploys the `tavi-dev` candidate, and the tag opens
   the immutable release-pin PR.
5. Only if the candidate is explicitly abandoned, close its PR and delete the
   branch after recording why; then run a new cut from the current default
   branch. Do not use this path to bypass security remediation.

### Bot pull requests and the release GitHub App

GitHub does not start workflows for events caused by `GITHUB_TOKEN` (pushes,
opened PRs, `update-branch` commits); this prevents workflow recursion. A bot PR
opened with `GITHUB_TOKEN` therefore never runs its required checks, and its
auto-merge never completes without someone reopening the PR or approving runs.

To avoid that, the bot PR workflows mint a short-lived token from a GitHub App
(`actions/create-github-app-token`) and use it for checkout, pushes, `gh` and
`peter-evans/create-pull-request`:

| Workflow | Job | Uses the App token for |
| -------- | --- | ---------------------- |
| `Cut weekly release` | `cut-release` | `release/v*` branch push, release PR, auto-merge |
| `Publish container images` | `create-release-pin-pull-request` | release-pin PR (auto-merge stays off) |
| `Refresh BSI images` | `resolve-latest` | BSI candidate branch and PR |
| `Update behind pull requests` | `update` | `update-branch` commits, so checks re-run |

Required repository secrets (see [GitHub setup](./GITHUB-SETUP.md#release-github-app)):

| Secret | Purpose |
| ------ | ------- |
| `RELEASE_APP_ID` | The App's ID |
| `RELEASE_APP_PRIVATE_KEY` | A private key generated for the App (PEM) |

The App needs repository permissions **Contents: read/write**, **Pull requests:
read/write** and **Workflows: read/write**, and is installed only on
`mkronvold-wtg/tavi`.

`Tag release` intentionally keeps `GITHUB_TOKEN`: it pushes the tag and then
dispatches `Publish container images` for that tag explicitly
(`workflow_dispatch` is exempt from the rule above), so tagging does not depend
on the App.

### Auto-merge and the `Tag release` push trigger

Native auto-merge completes the merge as the actor that enabled it. Because the
release PR's auto-merge is enabled with the App token, the merge is attributed
to the App and its push to `main` triggers `Tag release` and `Publish` normally.

`Tag release` also runs on a 15-minute `schedule` as a safety net (for example
for a merge completed via a `GITHUB_TOKEN` path). Its detection logic is
idempotent (it exits early if the tag already exists), so scheduled runs are a
no-op except when a release landed without a working `push` trigger. If a
release still isn't tagged within ~15 minutes of the release PR merging, check
`gh run list --workflow tag-release.yml` before assuming it is stuck.

## Image evidence and version promotion

Every published image receives BuildKit SBOM and provenance attestations.
Public GHCR publication also generates a CycloneDX SBOM and a High/Critical
Trivy report from the exact remote digest for each service, retaining them as
workflow artifacts for 180 days alongside the published digest. Internal
Artifactory publication retains the same digest artifact plus a Trivy table
report of fixable High/Critical findings (`internal-<service>-trivy-report`, 180 days)
from the exact `sv4.art` digest.

For a `v*` tag, the workflow downloads the public GHCR digest records and the
internal Artifactory digest records, then uses
[`scripts/update-release-pins.mjs`](../scripts/update-release-pins.mjs) to
create a pull request that updates:

- `infra/docker/compose-prod.images.env` — GHCR `tag@sha256:digest` references
- API, web, and worker deployments in all supported raw Kubernetes variants — `repo.ops.e2open.com/dcops-docker-repo` `tag@sha256:digest` references

The PR is the promotion handoff. Images are always expressed as
`tag@sha256:digest`; candidate `latest` and `refresh-*` tags never alter a
deployment by themselves.

## Trivy container scanning

Trivy scans High and Critical vulnerabilities for locally built candidates on
pull requests and `main`. After a successful weekly refresh it also scans the
published GHCR `latest` images. Findings are separated by SARIF category:

| Service      | Category            |
| ------------ | ------------------- |
| API          | `trivy-api`         |
| Web          | `trivy-web`         |
| Worker       | `trivy-worker`      |
| Filesystem   | `trivy-filesystem`  |

Scan jobs write SARIF artifacts only. A final `Upload Trivy code scanning results`
job downloads every artifact and uploads all categories in one place so GitHub
code scanning never evaluates a pull request while `trivy-api` / `trivy-web` /
`trivy-worker` are still in flight (which produced the “configurations not found”
warning). When image scans are skipped for a non-container PR, that upload job
sends empty placeholder SARIF for the missing image categories so the same
configuration set remains present; required `Scan * image` checks and the
High/Critical enforce step still own the security gate.

Review findings in **GitHub Security > Code scanning alerts**. The workflow
uses `security-events: write`; remote-image scans also use `packages: read`.

Filesystem misconfiguration scanning uses [`trivy.yaml`](../trivy.yaml) and
check data under [`trivy-data/`](../trivy-data/). KSV-0125 (restrict images to
trusted registries) treats `repo.ops.e2open.com` as trusted alongside Trivy's
built-in Azure Container Registry, Amazon ECR, and Google Container Registry
suffixes. Kubernetes app and BSI PostgreSQL pins pull from that Artifactory
host, so they are not untrusted-registry findings. Adding a registry to
`trivy-data/ksv0125.yaml` replaces the check's default list; keep the existing
suffixes when extending it.

### Enforced policy

The gate fails on High/Critical findings with a fixed package available
unless covered by an approved exception. Findings without a fix do not block
(`ignore-unfixed: true`). This applies to local and refreshed image gates in
`trivy-scan.yml` and to the private Artifactory lane
(`build-and-publish-internal` and `refresh-internal`). SARIF and informational
GHCR publish/refresh scans still use `exit-code: "0"` and report both fixable
and unfixed High/Critical findings, subject to existing ignore entries.

First remediate findings through dependency updates, base-image digest updates,
or image-content reduction before approving a release. Exceptions in
[`.trivyignore.yaml`](../.trivyignore.yaml) are only needed for fixable
findings that cannot be promptly remediated. Add them only with explicit
approval from the security owner and:

1. A specific vulnerability `id`
2. An owner and mitigation in `statement`
3. An `expired_at` date

Exceptions are time-boxed: review them before expiry and remove them once the
fix is applied. The three service scan jobs are required checks
on `main`; do not add broad, unapproved, or permanent suppressions.

## Pull-request expectations

Every pull request must pass:

1. `Validate workspace`
2. All three image build jobs
3. All three Trivy scan jobs
4. New code-scanning alerts
5. SBOM/provenance and the generated release-pin PR for a version-tagged build

### Dependabot workflow approvals

Dependabot's routine npm updates are grouped separately into production/runtime
and development/tooling minor or patch lanes. Major npm and framework updates
remain separate review work and are not auto-merged. GitHub Actions and Docker
Dependabot behavior remains unchanged.

A repository maintainer must approve workflow runs awaiting approval for every
Dependabot or other bot PR before its required Actions checks can execute.
Approve only the expected bot revision, then wait for the required checks and
normal review policy before merging; do not treat workflow approval as a code
approval.
