# Debate crew

A small [CrewAI](https://docs.crewai.com) project that runs a three-step debate: propose the motion, oppose it, then a judge picks the stronger side. Outputs are written under `output/`.

## Requirements

- Python **3.10–3.13** (see `pyproject.toml`)
- API keys for the models you use in `src/debate/config/agents.yaml` (e.g. OpenAI for the debater, Gemini for the judge)

## Setup

From this directory (`debate/`):

```bash
uv sync
```

Or install the CLI and let the project manage its own env:

```bash
crewai install
```

If you prefer `pip` and a shared lockfile export, the repo root has `../requirements.txt` generated from `uv.lock`.

## Environment variables

Create `../.env` next to the `debate` folder or `.env` in this folder. The app loads both (see `src/debate/main.py`).

| Variable | Used for |
|----------|-----------|
| `OPENAI_API_KEY` | Default / OpenAI models (e.g. debater) |
| `GEMINI_API_KEY` | Google Gemini (e.g. judge), if configured |

Use exact names; optional keys depend on which tools and providers you enable.

## Run

```bash
crewai run
```

If your shell has another virtualenv active that is not this project’s `.venv`, either `deactivate` first or use `crewai run --active` only when you intend that environment.

Artifacts:

- `output/propose.md`
- `output/oppose.md`
- `output/decide.md`

## Layout

| Path | Role |
|------|------|
| `src/debate/crew.py` | Crew definition (agents & tasks) |
| `src/debate/main.py` | Entry point and `kickoff` inputs |
| `src/debate/config/agents.yaml` | Agent roles, models |
| `src/debate/config/tasks.yaml` | Task descriptions and agent assignments |

## Other commands

```bash
crewai train <iterations> <filename>   # training loop
crewai test                           # evaluation helpers
```

See `pyproject.toml` `[project.scripts]` and [CrewAI CLI docs](https://docs.crewai.com) for details.
