# StockPicker Crew

A multi-agent AI system built with [crewAI](https://crewai.com) that automatically finds trending technology companies in the news, researches them, and recommends the best one for investment — delivering the decision via push notification.

## How It Works

The crew runs three agents in a **hierarchical process** managed by a Manager agent:

| Agent | Role |
|-------|------|
| `trending_company_finder` | Searches the web for trending tech companies in the news |
| `financial_researcher` | Researches each company's market position, outlook, and investment potential |
| `stock_picker` | Picks the best company and sends a push notification with the decision |

### Tasks

1. **find_trending_companies** — Searches for trending companies in the configured sector and outputs `output/trending_companies.json`
2. **research_trending_companies** — Deep-dives each company and outputs `output/research_report.json`
3. **pick_best_company** — Picks the winner and writes the full report to `output/decision.md`

## Requirements

- Python `>=3.10, <3.14`
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

## Installation

```bash
# Install uv if you haven't
pip install uv

# Install project dependencies
crewai install
```

Or with pip:

```bash
pip install -r requirements.txt
```

## Configuration

Copy the `.env` file and fill in your API keys:

```env
MODEL=gpt-4o-mini
OPENAI_API_KEY=your_openai_api_key
EMBEDDINGS_OPENAI_MODEL_NAME=text-embedding-3-small
SERPER_API_KEY=your_serper_api_key
PUSHOVER_USER=your_pushover_user_key
PUSHOVER_TOKEN=your_pushover_app_token
CREWAI_TRACING_ENABLED=true
```

| Key | Where to get it |
|-----|----------------|
| `OPENAI_API_KEY` | [platform.openai.com](https://platform.openai.com) |
| `SERPER_API_KEY` | [serper.dev](https://serper.dev) |
| `PUSHOVER_USER` / `PUSHOVER_TOKEN` | [pushover.net](https://pushover.net) |

To change the sector being researched, edit `src/stock_picker/main.py`:

```python
inputs = {
    'sector': 'Technology',  # change this
}
```

## Running

```bash
crewai run
```

Output files are written to the `output/` folder:
- `output/trending_companies.json` — companies found
- `output/research_report.json` — research on each company
- `output/decision.md` — final investment recommendation

## Project Structure

```
stock_picker/
├── src/stock_picker/
│   ├── config/
│   │   ├── agents.yaml       # Agent definitions
│   │   └── tasks.yaml        # Task definitions
│   ├── tools/
│   │   └── push_tool.py      # Pushover notification tool
│   ├── crew.py               # Crew, agents, and tasks
│   └── main.py               # Entry point
├── output/                   # Generated reports
├── .env                      # API keys (not committed)
├── pyproject.toml
└── requirements.txt
```

## Customizing

- **Agents** — edit `src/stock_picker/config/agents.yaml`
- **Tasks** — edit `src/stock_picker/config/tasks.yaml`
- **Logic / tools** — edit `src/stock_picker/crew.py`
- **Inputs** — edit `src/stock_picker/main.py`
