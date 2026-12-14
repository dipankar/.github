# Release secrets standard

Every project releases with the same secret names. This makes setting up a new project a matter of inheriting the organisation's secrets rather than inventing new ones.

## Prefer no secret at all

Where a registry supports **trusted publishing** (OpenID Connect from GitHub Actions), use it instead of a long-lived token. Each package is configured once on the registry's website, and the workflow needs `permissions: id-token: write`.

| Registry | How to publish | Secret needed |
|---|---|---|
| PyPI | `pypa/gh-action-pypi-publish` with a trusted publisher on pypi.org (environment `pypi`) | none |
| crates.io | `rust-lang/crates-io-auth-action` with a trusted publisher on crates.io | none (fallback: `CARGO_REGISTRY_TOKEN`) |
| npm | `npm publish --provenance` with a trusted publisher on npmjs.com | none (fallback: `NPM_TOKEN`) |
| GitHub Container Registry | `docker/login-action` with `GITHUB_TOKEN` and `packages: write` | none |

## Standard secret names

Set these once as **organisation secrets** so every repository inherits them. For the personal `dipankar` account, which has no organisation secrets, set them per repository.

| Secret | What it is | Used for |
|---|---|---|
| `PACKAGE_REPOS_TOKEN` | Fine-grained personal access token with **Contents: read and write** on the organisation's package repositories only (`homebrew-tap`, `scoop-bucket`, and any winget fork) | Updating Homebrew formulae, Scoop manifests and similar after a release |
| `CARGO_REGISTRY_TOKEN` | crates.io API token scoped to `publish-update` for the organisation's crates | `cargo publish` until trusted publishing is configured |
| `NPM_TOKEN` | npm granular access token, publish rights on the organisation's packages | `npm publish` until trusted publishing is configured |
| `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` | Docker Hub user and access token | Only for projects that also publish to Docker Hub; prefer GHCR |
| `AUR_SSH_PRIVATE_KEY` | SSH key registered with the AUR account | Arch User Repository packages |
| `CHOCOLATEY_API_KEY`, `WINGET_TOKEN`, `SNAPCRAFT_STORE_CREDENTIALS`, `NUGET_API_KEY`, `RUBYGEMS_API_KEY`, `VSCE_PAT`, `OVSX_PAT` | Store-specific credentials, named as each store's documentation does | Only the projects that publish there |
| `<PROJECT>_SIGNING_KEY` | Project-specific signing key, e.g. `STOUT_SIGNING_KEY` | Signing release artefacts or indexes |

Code-signing secrets for desktop apps keep the names their tooling expects (`APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID`, `APPLE_SIGNING_IDENTITY`, `WINDOWS_CERTIFICATE`, `WINDOWS_CERTIFICATE_PASSWORD`, `TAURI_SIGNING_PRIVATE_KEY`, `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`).

## Retired names

Workflows read the standard name first and fall back to the old one during the transition, so nothing breaks before the organisation secret is set. Once `PACKAGE_REPOS_TOKEN` is set at organisation level, delete these repository secrets:

| Old name | Replaced by |
|---|---|
| `HOMEBREW_TAP_TOKEN` | `PACKAGE_REPOS_TOKEN` |
| `PACKAGE_MANAGERS_TOKEN` | `PACKAGE_REPOS_TOKEN` |
| `AUR_SSH_KEY` | `AUR_SSH_PRIVATE_KEY` |
| `DOCKER_USERNAME`, `DOCKER_PASSWORD` | `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` |

## Rules

- Never print secrets, and never pass them to steps that run pull-request code.
- Release jobs run only on tags or published releases, never on `pull_request` or `pull_request_target`.
- Give each job the least permissions it needs; set `permissions: {}` or `contents: read` at the top of the workflow and widen per job.
- A failed publish must fail the job. Don't hide it with `|| true` or `|| echo`.
