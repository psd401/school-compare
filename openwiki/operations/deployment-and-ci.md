---
type: Operations Guide
title: Setup, deployment and CI
description: How to install and run the app locally, which environment variables and secrets it reads and what happens when they are absent, Streamlit Community Cloud deployment, dev container and Streamlit server settings, and the GitHub Actions workflows (Claude review, security scan, scheduled OpenWiki update, Dependabot auto-merge).
tags: [deployment, ci, streamlit-cloud, configuration]
openwiki:
  roles: [operations, delivery]
  change_kinds: [config, ci, dependencies]
  source_paths: [pyproject.toml, requirements.txt, README.md, .streamlit/config.toml, .devcontainer/devcontainer.json, .github/workflows/openwiki-update.yml, .github/workflows/security-scan.yml, .github/workflows/claude-review.yml]
  validation_commands: ["pytest tests/ -q", "ruff check ."]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:14:53.212Z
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
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:14:53.212Z" }
---

# Setup, deployment and CI

This page explains how to run the app locally, which environment variables and secrets it reads, how it is deployed to Streamlit Community Cloud, what the dev container and Streamlit server settings do, and what each GitHub Actions workflow runs. Generated OpenWiki pages should not be hand-edited unless asked; see [AGENTS.md](../../AGENTS.md).

## Run locally

1. Use Python 3.11 or newer (`requires-python` in `pyproject.toml`).
2. Create a virtual environment and run `pip install -e ".[dev]"`. This installs the runtime dependencies plus the dev extras (pytest, pytest-cov, ruff). The build backend is hatchling.
3. Copy `.env.example` to `.env` as the README instructs and fill in the keys. This wiki does not read either file.
4. Start the app with `streamlit run app.py`.

Runtime dependencies declared in `pyproject.toml` are streamlit, pandas, plotly, sodapy, google-genai, python-dotenv, pyyaml and openpyxl. `requirements.txt` lists the same eight packages without the dev extras; it is the file used for hosted installs and by the dev container. The offline `analysis/` package also imports numpy, which is not declared and arrives through pandas.

Lint and test settings live in `pyproject.toml`: ruff uses line length 100, target `py311`, rules `E`, `F`, `I` and `UP`, with `E501` ignored. pytest collects from `tests/` with `.` on the import path. The validation commands are `pytest tests/ -q` and `ruff check .`; see [Testing](../testing/testing.md) for what the tests cover.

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
- Never commit values. `.env`, `.env.local` and `.env.*.local` are ignored by `.gitignore`. `.env*` and `.streamlit/secrets.toml*` are excluded from OpenWiki reading by `.openwikiignore`, so this page documents only their names and purpose, not their contents. The F-196 spending files under `data/` are likewise outside this wiki.

## Deployment on Streamlit Community Cloud

The README describes the hosted deployment: fork the repository, create a new app on Streamlit Community Cloud with the main file set to `app.py`, and add secrets under Advanced settings. The live app may take a few seconds to wake after inactivity.

On the first page load, `app.py` does two things. It starts one daemon thread per session that warms the district and school caches through `get_all_district_data()` and `get_all_school_data()`; failures there are logged, not raised. It then calls `validate_datasets()` on the client, and any dataset reported invalid produces a sidebar warning. The homepage counts come from `_get_homepage_stats()`, which is cached for 24 hours and falls back to fixed values (295 districts, 2,400 schools, 1.1 million students) when its queries fail. If the first load shows stale-data warnings, the README's advice is to refresh the page.

## Dev container

`.devcontainer/devcontainer.json` uses the `mcr.microsoft.com/devcontainers/python:1-3.11-bookworm` image. Its `updateContentCommand` installs `packages.txt` through apt only when that file exists, installs `requirements.txt` with `pip3 install --user`, and then installs `streamlit`. Because it installs `requirements.txt` rather than `.[dev]`, the container does not install pytest or ruff; install the dev extras yourself to run the validation commands there.

After attach, `postAttachCommand` runs `streamlit run app.py --server.enableCORS false --server.enableXsrfProtection false`. Port 8501 is forwarded with the label "Application" and opens in a preview automatically. These two protection flags apply only to this container command; they are not set in `.streamlit/config.toml` or in the Streamlit Cloud deployment.

## Streamlit server settings

`.streamlit/config.toml` is the only Streamlit configuration file in the repository. It sets theme colours (primary `#1f77b4`, background `#ffffff`, secondary background `#f0f2f6`, text `#262730`) and `server.headless = true`, which keeps the server from trying to open a browser. It does not change CORS, XSRF or port settings.

## GitHub Actions

All workflows live in `.github/workflows/`. Three of them are thin callers of reusable workflows owned by the organisation in `PSD401/.github`; the reusable workflows' internals are not in this repository and are not verified here.

| Workflow | Triggers | Permissions | Secrets passed |
|---|---|---|---|
| `claude-review.yml` | pull request `opened`, `synchronize`, `ready_for_review`, `reopened`; skipped when the actor is `dependabot[bot]` | `contents`, `pull-requests` and `issues` read; `id-token: write` | `BEDROCK_API_KEY` |
| `security-scan.yml` | pull request, push to `main`, cron `0 9 * * 1` (Mondays 09:00 UTC), manual dispatch | `contents: read` | none |
| `openwiki-update.yml` | push to `main`, cron `0 8 * * 1` (Mondays 08:00 UTC), manual dispatch | `contents: write`, `pull-requests: write` | `BEDROCK_API_KEY`, `PSD_AUTOMATION_APP_PRIVATE_KEY` |
| `dependabot-auto-merge.yml` | pull request, only when the author is `dependabot[bot]` | job-level `contents` and `pull-requests` write; workflow-level permissions are empty | none |

Details that matter when changing these files:

- **Pinning.** `claude-review.yml`, `security-scan.yml` and `openwiki-update.yml` each call `PSD401/.github` at commit `406c3d2a3881c95086e2b92981b95992e78344d8` with a `# v1.21.0` comment, not a branch. `dependabot-auto-merge.yml` pins `fee7c33b6f3f1d4cb522d9a1241862da643d3874` with `# v1.23.0`, so the pins are not all at the same release.
- **Dependabot.** `.github/dependabot.yml` watches only the `github-actions` ecosystem, weekly, with a 7-day default cooldown. Pin bumps therefore arrive as pull requests for review. No Dependabot entry covers the Python dependencies.
- **Claude review.** The caller must grant `id-token: write` because the org default token is read-only and reusable workflows cannot elevate it. Dependabot-triggered callers cannot grant that permission and would fail at startup, so the caller skips them; the reusable workflow also self-guards.
- **OpenWiki update.** Runs share the concurrency group `openwiki` with `cancel-in-progress: true`, so a newer run cancels a superseded one. The reusable workflow receives `base_branch: main`. This is the workflow that regenerates this wiki.
- **Dependabot auto-merge.** The caller enables squash auto-merge for Dependabot pull requests. Its header comment says the reusable workflow merges only patch updates to development dependencies and patch or minor bumps of the shared PSD401 workflows once required checks pass; every other Dependabot pull request waits for a person.
- **No pytest in CI.** No workflow runs `pytest` or `ruff`. Run the tests and lint locally before pushing; see [Testing](../testing/testing.md).

## Troubleshooting pointers

From the README: if `python --version` is below 3.11, recreate the virtual environment with Python 3.11. Rate-limit or timeout errors are reduced by adding a Socrata app token to `.env`. A chat that is unavailable usually means `GOOGLE_API_KEY` is missing. Stale-data warnings on first load clear after a refresh.
