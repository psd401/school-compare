---
type: Operations Guide
title: Setup, deployment and CI
description: How to install and run the app with uv (uv sync --frozen, uv run), how requirements.txt is generated from uv.lock and enforced by the requirements-sync workflow, which environment variables and secrets the app reads, Streamlit Community Cloud deployment, dev container and Streamlit server settings, Dependabot update entries, and every GitHub Actions workflow.
tags: [deployment, ci, streamlit-cloud, configuration, dependencies, uv, dependabot]
openwiki:
  roles: [operations, delivery]
  change_kinds: [config, ci, dependencies]
  source_paths: [pyproject.toml, uv.lock, requirements.txt, README.md, .streamlit/config.toml, .devcontainer/devcontainer.json, .github/dependabot.yml, .github/workflows/openwiki-update.yml, .github/workflows/security-scan.yml, .github/workflows/claude-review.yml, .github/workflows/dependabot-auto-merge.yml, .github/workflows/requirements-sync.yml]
  validation_commands: ["uv run pytest tests/ -q", "uv run ruff check ."]
sources:
  - id: openwiki-source-f7c89635dfc6efb0ecec007f
    resource: repo://.devcontainer/devcontainer.json
  - id: openwiki-source-79b37831c9c81206da1d88ec
    resource: repo://.github/dependabot.yml
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-fcd036c2eed7840036a7155d
    resource: repo://.github/workflows/requirements-sync.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-ea70eb6c045047448e446296
    resource: repo://.gitignore
  - id: openwiki-source-e119253b3c3737247dc63f2a
    resource: repo://.openwikiignore
  - id: openwiki-source-ea1410db2f32ca9e03aefece
    resource: repo://.streamlit/config.toml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-f0c56b251761ff32ca9a68f7
    resource: repo://analysis/fetch.py
  - id: openwiki-source-dfd1d767f0239f4f271b2b0a
    resource: repo://analysis/stats_lite.py
  - id: openwiki-source-17dded95897e01ee430228e3
    resource: repo://app.py
  - id: openwiki-source-9c5fc04f7e107f028c450dc9
    resource: repo://config/settings.py
  - id: openwiki-source-6640e067252304b63d1016b7
    resource: repo://pages/3_chat.py
  - id: openwiki-source-05ccef8d4cf1698187f20464
    resource: repo://pyproject.toml
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-373640cd8a0886cee69db282
    resource: repo://requirements.txt
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:12:39.228Z" }
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:12:39.228Z
---

# Setup, deployment and CI

This page explains how to install and run the app with uv, how `requirements.txt` is kept in step with `uv.lock`, which environment variables and secrets the app reads, how it is deployed to Streamlit Community Cloud, what the dev container and Streamlit server settings do, how Dependabot is configured, and what each GitHub Actions workflow runs. For a first-run walkthrough, start with the [Quickstart](../quickstart.md). Generated OpenWiki pages should not be hand-edited unless asked; see [AGENTS.md](../../AGENTS.md).

## Run locally

1. Use Python 3.11 or newer (`requires-python` in `pyproject.toml`).
2. From the repository root, run `uv sync --frozen`. This installs the runtime dependencies pinned in `uv.lock` together with the default `dev` dependency group (pytest, pytest-cov, ruff). `--frozen` uses the lockfile as committed and does not re-resolve it.
3. The README tells you to copy `.env.example` to `.env` and fill in the keys. That template does not appear in the repository listing, so do not assume it exists. This wiki does not read `.env*` files; see [Configuration and secrets](#configuration-and-secrets).
4. Start the app with `uv run streamlit run app.py`.

Setup uses `uv`, not `pip install -e`. `pyproject.toml` has no `[build-system]` table. A comment there explains why: this is a flat Streamlit app rather than a package, and an editable install failed because the build backend found no package to build. The editable install was removed. Do not look for a hatchling build step.

Runtime dependencies are declared in `pyproject.toml` at lines 7-16: streamlit, pandas, plotly, sodapy, google-genai, python-dotenv, pyyaml and openpyxl. The `dev` dependency group at lines 18-23 holds pytest, pytest-cov and ruff. The offline `analysis/` package imports numpy, which `pyproject.toml` does not declare. `requirements.txt` pins numpy only as a transitive dependency of pandas, pydeck and streamlit. The README says `analysis/` is not imported at runtime.

Lint and test settings live in `pyproject.toml`: ruff uses line length 100, target `py311`, rules `E`, `F`, `I` and `UP`, with `E501` ignored. pytest collects from `tests/` with `.` on the import path. Run the checks through uv: `uv run pytest tests/ -q` and `uv run ruff check .`. See [Testing](../testing/testing.md) for what the tests cover.

## Dependency management

`pyproject.toml` declares dependencies and `uv.lock` is the source of truth for exact versions. `requirements.txt` is a generated export of that lockfile. It is kept for Streamlit Community Cloud and the dev container, which install from it with pip. Regenerate it after dependency changes with:

```bash
uv export --format requirements-txt --no-dev --no-hashes --no-emit-project -o requirements.txt
```

The header of `requirements.txt` records the variant `uv export --locked --format requirements-txt ...` with the same remaining flags; that `--locked` form is the one the requirements-sync workflow runs. `--no-dev` leaves out the dev group, so the file lists the full transitive runtime closure (for example `streamlit==1.68.0` and `pandas==3.0.5`) and no pytest or ruff. Edit `pyproject.toml` and run `uv lock`, not `requirements.txt`, when you change a dependency.

The requirements-sync workflow enforces this. It runs on every pull request, regenerates the export from `uv.lock` and fails if the committed `requirements.txt` differs. Dependabot's uv entry updates only `uv.lock`, so a dependency update PR must include the regenerated `requirements.txt` or it fails this check. The repository has no pip ecosystem entry in Dependabot because `uv.lock` is the source of truth.

Dependabot is configured in `.github/dependabot.yml` with two entries, both checked weekly:

- **`uv`** (directory `/`) groups minor and patch updates into one `minor-and-patch` group. Semver-major updates are ignored, because major bumps are migration work that people schedule. Ignore rules do not suppress Dependabot security alerts.
- **`github-actions`** (directory `/`) keeps SHA-pinned `uses:` references current. It applies a 7-day default cooldown. The `PSD401/.github/*` reusable workflows are excluded from the cooldown, because the organisation's own reusables skip it.

## Configuration and secrets

| Name | Needed for | Behavior when absent |
|---|---|---|
| `SOCRATA_APP_TOKEN` | data.wa.gov rate limits | the app works, but API requests are rate limited |
| `GOOGLE_API_KEY` | Chat page | the Chat page shows an error and returns; see [Chat agent](../workflows/chat-agent.md) |
| `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` | none (reserved) | ignored |

Behavior to keep in mind:

- `config/settings.py` calls `load_dotenv()` at import and captures each variable as a class attribute at that moment. `get_settings()` returns one `lru_cache`d instance. A changed environment variable therefore needs a process restart. The keys are documented in [Dataset vocabulary](../domain/dataset-vocabulary.md#settings-and-secrets).
- The Chat page is the only UI path that checks `GOOGLE_API_KEY`. It tests `has_google_key` before it creates any `ChatAgent`.
- The offline `analysis/fetch.py` adds the `X-App-Token` header only when a Socrata token is set.
- `ANTHROPIC_API_KEY` and `OPENAI_API_KEY` are read into `Settings` and exposed as `has_*` properties, but nothing else in the code consumes them.
- The code reads secrets only from environment variables and has no `st.secrets` access. The README tells Streamlit Community Cloud users to enter secrets under Advanced settings and says the chat works with them, so that path depends on the platform exposing those values to the process as environment variables.
- Never commit values. `.env`, `.env.local` and `.env.*.local` are ignored by `.gitignore`. `.env*` and `.streamlit/secrets.toml*` are excluded from OpenWiki reading by `.openwikiignore`, so this page documents only their names and purpose, not their contents. The README refers to a secrets template at `.streamlit/secrets.toml.example`; it matches the excluded pattern and is not read here. The F-196 spending files under `data/` are likewise outside this wiki.

## Deployment on Streamlit Community Cloud

The README describes the hosted deployment: fork the repository, create a new app on Streamlit Community Cloud with the main file set to `app.py`, and add secrets under Advanced settings. The live app may take a few seconds to wake after inactivity. Streamlit Cloud installs the packages from the committed `requirements.txt`, which is why that file must stay in step with `uv.lock`.

On the first page load, `app.py` does two things. It starts one daemon thread per session that warms the district and school caches through `get_all_district_data()` and `get_all_school_data()`; failures there are logged, not raised. It then calls `validate_datasets()` on the client, and any dataset reported invalid produces a sidebar warning. The homepage counts come from `_get_homepage_stats()`, which is cached for 24 hours and falls back to fixed values (295 districts, 2,400 schools, 1.1 million students) when its queries fail. If the first load shows stale-data warnings, the README's advice is to refresh the page.

## Dev container

`.devcontainer/devcontainer.json` uses the `mcr.microsoft.com/devcontainers/python:1-3.11-bookworm` image. Its `updateContentCommand` installs `packages.txt` through apt only when that file exists, installs `requirements.txt` with `pip3 install --user`, and then installs `streamlit`. The container therefore runs the generated export, not `uv sync`, and it does not install the dev group. pytest, pytest-cov and ruff are absent, so install them yourself before running the validation commands there.

After attach, `postAttachCommand` runs `streamlit run app.py --server.enableCORS false --server.enableXsrfProtection false`. Port 8501 is forwarded with the label "Application" and opens in a preview automatically. These two protection flags apply only to this container command; they are not set in `.streamlit/config.toml` or in the Streamlit Cloud deployment.

## Streamlit server settings

`.streamlit/config.toml` is the only Streamlit configuration file in the repository. It sets theme colours (primary `#1f77b4`, background `#ffffff`, secondary background `#f0f2f6`, text `#262730`) and `server.headless = true`, which keeps the server from trying to open a browser. It does not change CORS, XSRF or port settings.

## GitHub Actions

All workflows live in `.github/workflows/`. Three of them are thin callers of reusable workflows owned by the organisation in `PSD401/.github`; the reusable workflows' internals are not in this repository and are not verified here. The requirements-sync workflow is the exception: it runs its steps directly in this repository.

| Workflow | Triggers | Permissions | Secrets passed |
|---|---|---|---|
| `claude-review.yml` | pull request `opened`, `synchronize`, `ready_for_review`, `reopened`; skipped when the actor is `dependabot[bot]` | `contents` read, `pull-requests` write, `issues` read | `BEDROCK_API_KEY` |
| `security-scan.yml` | pull request, push to `main`, cron `0 9 * * 1` (Mondays 09:00 UTC), manual dispatch | `contents: read` | none |
| `openwiki-update.yml` | push to `main`, cron `0 8 * * 1` (Mondays 08:00 UTC), manual dispatch | `contents: write`, `pull-requests: write` | `BEDROCK_API_KEY`, `PSD_AUTOMATION_APP_PRIVATE_KEY` |
| `dependabot-auto-merge.yml` | pull request, only when the author is `dependabot[bot]` | job-level `contents` and `pull-requests` write; workflow-level permissions are empty | none |
| `requirements-sync.yml` | pull request | `contents: read` | none |

Details that matter when changing these files:

- **Requirements sync.** `requirements-sync.yml` runs on `ubuntu-latest` with a 5-minute timeout. It checks out the repository with `actions/checkout` (pinned to `3d3c42e5aac5ba805825da76410c181273ba90b1` with a `# v7.0.1` comment, `persist-credentials: false`) and sets up uv with `astral-sh/setup-uv` (pinned to `36300bab3f61b84e19f32b6bd26b7897f3c7e951` with a `# v10.4.2` comment). It then runs `uv export --locked --format requirements-txt --no-dev --no-hashes --no-emit-project -o requirements.txt` and `git diff --exit-code requirements.txt`. On a difference it emits an error annotation on `requirements.txt` and exits 1, telling the author to run the export command from the file header and commit the result. The workflow uses no secrets.
- **Pinning.** Every reusable-workflow call pins `PSD401/.github` to a full commit SHA with a version comment, never a branch. `security-scan.yml`, `openwiki-update.yml` and `dependabot-auto-merge.yml` all use `498efc8d277028669f871439e34e0a1998e8e61c` with `# v1.25.0`. `claude-review.yml` uses `599c4f15b9441b76f34bd20a8fbfc427517c3f7c` with `# v1.28.4`, so it is pinned to a later release than the other callers.
- **Claude review.** The caller grants `pull-requests: write` because the reusable workflow posts the review; the file's comment says the caller must grant it. It grants `contents: read` and `issues: read` and no other permission. Dependabot-authored pull requests are skipped by the `if:` condition because they cannot read the `BEDROCK_API_KEY` Actions secret.
- **OpenWiki update.** Runs share the concurrency group `openwiki` with `cancel-in-progress: true`, so a newer run cancels a superseded one. The caller grants `contents: write` because the org default token is read-only. The reusable workflow receives `base_branch: main`. This is the workflow that regenerates this wiki.
- **Dependabot auto-merge.** The caller passes `merge_method: squash` and `psd_reusable_pins: true` to the reusable workflow. The workflow-level `permissions` block is empty; the job grants `contents: write` and `pull-requests: write`. Its header comment says the reusable workflow merges only patch updates to development dependencies and patch or minor bumps of the shared PSD401 workflows once required checks pass; every other Dependabot pull request waits for a person. The Dependabot update entries themselves are described in [Dependency management](#dependency-management).
- **No pytest in CI.** No workflow runs `pytest` or `ruff`. Run the tests and lint locally with `uv run pytest tests/ -q` and `uv run ruff check .` before pushing; see [Testing](../testing/testing.md).

## Troubleshooting pointers

From the README: if `python --version` is below 3.11, recreate the virtual environment with Python 3.11. Rate-limit or timeout errors are reduced by adding a Socrata app token to `.env`. A chat that is unavailable usually means `GOOGLE_API_KEY` is missing. Stale-data warnings on first load clear after a refresh.

If `requirements-sync` fails on a pull request, `requirements.txt` no longer matches `uv.lock`. Run the export command from the file header, review the diff and commit the result.
