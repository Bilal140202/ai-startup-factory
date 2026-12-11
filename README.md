# AI Startup Factory

Four agents in a loop that go from "what problem is worth solving" to "here is the app and its launch copy", with a human approval gate in the middle. It runs on GitHub Actions, keeps its state in JSON files in the repo, and calls an LLM for the thinking.

## The problem

Deciding what to build is the slow part of shipping small products: finding a real, repeated complaint, validating it, then building something. This was an experiment in automating that loop end to end.

## The agents

| Agent | File | Job |
| --- | --- | --- |
| Liam | `agents/liam/scout.py` | Scans Reddit posts and comments, Hacker News "Ask HN" and GitHub feature requests, picks the best validated problem, writes it to `data/problems.json` |
| Vera | `agents/vera/gatekeeper.py` | Sends the idea to a Discord channel and polls for the owner's reply. Nothing proceeds without approval |
| Kyle | `agents/kyle/builder.py` | Takes an approved problem and drafts the app |
| Nick | `agents/nick/marketer.py` | Writes the marketing content and publishes it |

`agents/shared.py` holds the model call: it tries `ai.ezif.in` first (OpenAI-style endpoint) and falls back to NVIDIA NIM with `meta/llama-3.1-70b-instruct`.

State lives in `data/`: `pipeline_state.json` drives the next stage, alongside `problems.json`, `research_cache.json`, `pending_approval.json`, `marketing_queue.json` and `app_database.json`.

## How it runs

Four workflows in `.github/workflows/` (`liam.yml`, `nick.yml`, `kyle.yml`, `vera-test.yml`). Liam's is triggered by a change to `data/pipeline_state.json` or by hand; the others follow. Tests are in `tests/test_pipeline.py`.

Environment it expects: `AI_API_KEY` (ezif) and/or `NVIDIA_API_KEY`, `DISCORD_BOT_TOKEN`, `DISCORD_APPROVAL_CHANNEL_ID`, `DISCORD_OWNER_USER_ID`, `GITHUB_USERNAME`.

```bash
pip install -r requirements.txt
python -m unittest discover tests
```

## What it does not do

- No web UI. The whole interface is JSON files in the repo and Discord messages.
- Kyle builds inside the Actions runner and commits the result; it is a scripted generator, not a product manager.
- No cost control: every run spends model tokens, and the fallback chain is a single retry.
- It is an experiment from May 2026. Treat the pipeline state files as history, not as a running system.
