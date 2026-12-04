# .github

Public, org-wide GitHub defaults and reusable workflows for Opportify.
Our public repos (the SDKs) use the reusable workflows and actions here.

## Policy

Workflows may only use actions built by us (`opportify/*`) or by GitHub (`actions/*`, `github/*`).
No third-party actions and no `docker://` images. `allowed-actions.yml` enforces this in CI.

## Org defaults

GitHub uses these files for every public Opportify repository that does not have its own.

| Path | What it does |
|---|---|
| `SECURITY.md` | Default security policy: how to report a vulnerability privately |
| `.github/pull_request_template.md` | Default pull request template |
| `.github/release-drafter.yml` | Default release notes for repos that call `release-drafter.yml` without their own config: one "What's Changed" list. Labels set the next version: `major`; `minor`, `feature` or `enhancement`; anything else is a patch |

## Reusable workflows and actions

| Path | What it does |
|---|---|
| `.github/workflows/release-drafter.yml` | Drafts the next release (own script, no third-party action) |
| `.github/workflows/labeler.yml` | Labels PRs by branch name |
| `.github/workflows/allowed-actions.yml` | Fails on any action outside the policy |
| `.github/workflows/packagist-update.yml` | Tells Packagist about a new release of a PHP package. Call it on published releases only, with the Packagist SAFE API token |
| `.github/actions/setup-php` | Installs PHP and Composer (replaces `shivammathur/setup-php`). Versions not preinstalled come from packages.sury.org; list the extensions you need in `extensions`. |

Never use `secrets: inherit`. Only `packagist-update.yml` takes secrets, and callers pass the two it needs by name: `PACKAGIST_USERNAME` and `PACKAGIST_API_TOKEN` (org secrets for the repos that publish to Packagist).
