## CI/CD

CI/CD runs on GitHub Actions. Workflows live in [`.github/workflows/`](../.github/workflows). The repository is a monorepo, so every workflow has a path filter and **does not run when its folder is untouched**.

## Overview

| Workflow | File | Runs when | What it does |
| --- | --- | --- | --- |
| Backend CI | `backend-ci.yml` | Pull request touching `backend/**` | Tests and a Docker build check |
| Backend CD | `backend-cd.yml` | Push to `main` touching `backend/**` | Builds and pushes the image, deploys it to Cloud Run (stage) |
| Mobile CI | `mobile-ci.yml` | Pull request to `main` touching `mobile/**` | Format, analysis and tests |
| Web CI | `web-ci.yml` | Pull request to `main` touching `web/**` | Format, lint, typecheck, tests and build |
| Infrastructure | none yet | planned | See [Infrastructure](#infrastructure-not-automated-yet) |

Each workflow also runs when its own file changes, so a change to a pipeline is tested by the PR that makes it. A new run on the same branch cancels the previous CI run (`concurrency`).

## Continuous integration (pull requests)

### Backend CI (`backend-test`)

Compiles the backend and runs all tests against a real PostgreSQL started in a container, so database migrations and schema validation are checked too. It also builds the Docker image to catch a broken image before it reaches `main`. The image is not pushed.

### Mobile CI (`check`)

Installs dependencies with the Flutter version from [mobile/README.md](../mobile/README.md), then checks formatting, runs static analysis and runs the tests. There is no build in CI.

### Web CI (`check`)

Installs dependencies with the Node version from [`web/.nvmrc`](../web/.nvmrc), then checks formatting, lints, type-checks, runs the tests and builds the app. The build result is not published, and no environment values are needed for it.

### Required checks

The jobs `backend-test` (Backend CI) and `check` (Mobile CI and Web CI) can be set as required status checks in a branch ruleset for `main`, so a PR cannot be merged until they pass.

A workflow skipped by its path filter never reports a status, so a required check stays "Pending" on a PR that does not touch that folder. Make a check required only after solving this, for example with an always-triggered workflow that skips its jobs when nothing relevant changed.

## Continuous deployment (merge to `main`)

### Backend CD

Runs after a merge that touches `backend/**`, in the GitHub environment `stage`. It authenticates to Google Cloud without a key (Workload Identity Federation, as the `zpi-cicd-stage` service account), builds the backend image, pushes it to Artifact Registry tagged with the commit SHA and `latest`, and deploys that image to the Cloud Run service `zpi-backend-stage`. Only the image changes. The rest of the service configuration stays as Terraform set it.

The mobile and web apps have no delivery pipeline yet.

## Authentication and permissions

- The service account `zpi-cicd-<env>`, the workload identity pool and its provider are defined in [`infrastructure/modules/app/iam.tf`](../infrastructure/modules/app/iam.tf).
- The provider only accepts tokens from this repository on `refs/heads/main`. The CI workflows do not authenticate to Google Cloud, so pull requests never get cloud access.
- The service account can push images to the `zpi-studio` repository, deploy a new revision of the backend Cloud Run service, and act as the backend runtime service account (required by Cloud Run for a deploy). It has no other permissions.
- New permissions for future pipelines are added to the same service account in `iam.tf`.

## GitHub configuration

**Environment `stage`** (Settings → Environments), with these variables. They are not secrets.

| Variable | Value |
| --- | --- |
| `GCP_PROJECT_ID` | ID of the stage project |
| `GCP_REGION` | `europe-central2` |
| `GCP_ENV` | `stage` |
| `GCP_SERVICE_ACCOUNT` | `terraform output cicd_service_account` |
| `GCP_WORKLOAD_IDENTITY_PROVIDER` | `terraform output github_workload_identity_provider` |

The service account and provider come from `terraform apply` in [`infrastructure/envs/stage`](../infrastructure/README.md), so apply it before the first delivery run.

**Branch ruleset for `main`:** require a pull request and the status checks above.

## Infrastructure (not automated yet)

There is no pipeline for [`infrastructure/`](../infrastructure/README.md). Terraform is run manually (`terraform plan` and `apply` from a developer machine).

A pipeline is planned: `terraform validate` and `plan` on pull requests, and `apply` after a merge to `main`, with an additional approval before `apply`.

## Adding another environment (prod)

Create a second GitHub environment with its own variables and call the infrastructure module for the new project. Resource names derive from the environment name (`zpi-cicd-prod`, `github-prod`), so no names clash. A delivery job for prod then targets that environment.
