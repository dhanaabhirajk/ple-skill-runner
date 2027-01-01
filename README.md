# ple-skill-runner

Thin GitHub Actions runner repository for executing evaluation workflows against a **private** target repository while keeping all code, logs, transcripts, artifacts, and history strictly inside the private repository.

## Required Repository Secrets

Configure these under **Settings → Secrets and variables → Actions**:

| Secret | Required | Purpose |
|---|---|---|
| `PRIVATE_REPO_TOKEN` | Yes | Fine-grained PAT scoped to the private repo with `contents: write` (clone repo, upload release assets, update `eval-history`). |
| `MODEL_API_KEYS` | One of these | Comma-separated API keys for LiteLLM proxy load balancing/failover. |
| `MODEL_API_KEY` | One of these | Single API key fallback if `MODEL_API_KEYS` is not set. |
| `HF_TOKEN` | Yes | Token for downloading benchmark task inputs. |
| `JUDGE_BASE_URL` | No | Optional external OpenAI-compatible judge endpoint. |
| `JUDGE_API_KEY` | No | Optional API key for `JUDGE_BASE_URL`. |

## Privacy & Storage Guarantees

- **No artifacts are uploaded to this public repository** (`actions/upload-artifact` is never used).
- **Verbose runner/agent/container logs are redirected to files** and never streamed to the public Actions console.
- **Full run archives** (`eval-<task>-<run_id>.zip`, including `timeout_snapshot/` on soft timeout) are uploaded as release assets on the private repository's `eval-artifacts` prerelease tag.
- **No secrets or task data** are stored in this repository.

## Usage

Go to **Actions → Run eval (private storage) → Run workflow** and provide:

- `tasks`: comma-separated task IDs
- `max_parallel`: concurrent jobs (`1`–`4`)
- `timeout_minutes`: per-job timeout (`15`–`350`)
- `ref`: branch, tag, or SHA of the private repository (default `main`)
