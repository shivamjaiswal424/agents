# Coder Crew

A single-agent AI system built with [crewAI](https://crewai.com) that acts as a Python Developer — planning, writing, and executing Python code to complete a given programming assignment. Code runs in an isolated **Docker container** for safety.

## How It Works

One agent handles the full coding loop:

| Agent | Role |
|-------|------|
| `coder` | Plans the solution, writes Python code, executes it in Docker, and verifies the output |

### Task

- **coding_task** — Given an `assignment` input, writes and runs the Python code, then saves the code + output to `output/code_and_output.txt`

## Requirements

- Python `>=3.10, <3.14`
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) — must be running for code execution
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

> **Important:** Docker must have file sharing enabled for your project directory.
> Go to **Docker Desktop → Settings → Resources → File Sharing** and add your project path.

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

Add your API key to the `.env` file:

```env
MODEL=gpt-4o-mini
OPENAI_API_KEY=your_openai_api_key_here
```

| Key | Where to get it |
|-----|----------------|
| `OPENAI_API_KEY` | [platform.openai.com](https://platform.openai.com) |

## Running

```bash
crewai run
```

The output is saved to `output/code_and_output.txt` — containing both the generated code and its execution result.

To change the assignment, edit `src/coder/main.py`:

```python
assignment = 'Write a python program to ...'
```

## Project Structure

```
coder/
├── src/coder/
│   ├── config/
│   │   ├── agents.yaml       # Agent definition
│   │   └── tasks.yaml        # Task definition
│   ├── crew.py               # Crew and agent setup
│   └── main.py               # Entry point + assignment
├── output/
│   └── code_and_output.txt   # Generated code and output
├── .env                      # API keys (not committed)
├── pyproject.toml
└── requirements.txt
```

## Customizing

- **Agent behavior** — edit `src/coder/config/agents.yaml`
- **Task description** — edit `src/coder/config/tasks.yaml`
- **Assignment** — edit the `assignment` variable in `src/coder/main.py`
