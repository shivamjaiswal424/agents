# Financial researcher crew

A [CrewAI](https://docs.crewai.com) crew that researches a **company** via web search, then an analyst writes a structured report. The main artifact is `output/analysis.md`.

## Requirements

- Python **3.10–3.13** (see `pyproject.toml`)
- LLM API access for the models set in `src/financial_researcher/config/agents.yaml`
- **[Serper](https://serper.dev)** API key if you keep `SerperDevTool` on the researcher (see `crew.py`)

## Setup

From this directory (`financial_researcher/`):

```bash
uv sync
```

Or:

```bash
crewai install
```

For a flat `pip install -r requirements.txt`, use `requirements.txt` in this folder (exported from `uv.lock`). Prefer `uv sync` when possible.

## Environment variables

Use `.env` here or in the parent `agents/` folder. Both are loaded by `src/financial_researcher/main.py` (project root first, then parent).

| Variable | Used for |
|----------|-----------|
| `OPENAI_API_KEY` | Typical default LLM; set others per provider in YAML |
| `SERPER_API_KEY` | Google search via Serper (`SerperDevTool`) |
| `GEMINI_API_KEY` | Google Gemini, if you use a `gemini/...` model in YAML |

Exact names must match what CrewAI and each provider expect.

## Run

```bash
crewai run
```

If another virtualenv is active (e.g. `agents/.venv`) and it is not this project’s `.venv`, `deactivate` first, or use `crewai run --active` only when you mean to use that env.

Default `kickoff` inputs are set in `main.py` (e.g. `company`). Edit there or extend `run()` to accept CLI args.

## Outputs

- Research task: in-memory / logs (configure `output_file` in `tasks.yaml` if you want a separate research file)
- Analysis task: **`output/analysis.md`**

## Layout

| Path | Role |
|------|------|
| `src/financial_researcher/crew.py` | Crew, agents, Serper tool wiring |
| `src/financial_researcher/main.py` | Entry point, `.env` loading, `kickoff` inputs |
| `src/financial_researcher/config/agents.yaml` | Researcher & analyst roles / models |
| `src/financial_researcher/config/tasks.yaml` | Research and analysis tasks |
| `knowledge/` | Optional knowledge files for the crew |

## Other commands

```bash
crewai train <iterations> <filename>
crewai test
```

See `pyproject.toml` `[project.scripts]` and [CrewAI CLI docs](https://docs.crewai.com) for details.
