# MAD-OPS

Automated workflow engine for managing and executing operational pipelines.

## Project Overview

MAD-OPS is a CLI-driven automation system designed to orchestrate multi-step operational workflows. Workflows are defined as composable units that can be triggered manually, on a schedule, or via events.

## Architecture

```
MAD-OPS/
├── workflows/        # Workflow definitions (YAML or Python)
├── runners/          # Execution engines that run workflow steps
├── triggers/         # Event listeners (cron, webhooks, file watchers)
├── integrations/     # Connectors to external services (APIs, DBs, etc.)
├── config/           # Environment and app configuration
├── scripts/          # One-off utility scripts
└── logs/             # Runtime logs (gitignored)
```

**Key concepts:**
- **Workflow** — a named sequence of steps with inputs, outputs, and error handling
- **Runner** — executes steps in order, handles retries and failures
- **Trigger** — what starts a workflow (manual, scheduled, or event-driven)
- **Integration** — a reusable connector to an external service (Slack, GitHub, cloud APIs, etc.)

## Environment Setup

### Prerequisites

Install these before working on the project:

- **Python 3.11+** (recommended runtime) — `python --version`
- **pip / pipenv / uv** — for managing Python dependencies
- **Git** — version control
- **make** (optional) — for shorthand commands

### Clone and install

```bash
git clone https://github.com/sanwellz/mad-ops.git
cd MAD-OPS
pip install -r requirements.txt   # once requirements.txt exists
```

### Environment variables

Copy the example env file and fill in your values:

```bash
cp .env.example .env
```

Key variables to configure in `.env`:

| Variable | Description |
|----------|-------------|
| `APP_ENV` | `development`, `staging`, or `production` |
| `LOG_LEVEL` | `DEBUG`, `INFO`, `WARNING`, `ERROR` |
| `WEBHOOK_SECRET` | Secret for validating incoming webhook payloads |
| `API_KEY` | Key for any external API integrations |

> Never commit `.env` to git. It is listed in `.gitignore`.

## Build & Run Commands

### Run a workflow manually

```bash
python -m mad_ops run --workflow <workflow-name>
```

### List available workflows

```bash
python -m mad_ops list
```

### Run with a specific trigger

```bash
python -m mad_ops trigger --event <event-name> --payload '{"key": "value"}'
```

### Run tests

```bash
pytest                        # run all tests
pytest tests/unit/            # unit tests only
pytest tests/integration/     # integration tests only
```

### Lint and format

```bash
ruff check .                  # lint
ruff format .                 # auto-format
```

### Start in watch mode (auto-reload on file changes)

```bash
python -m mad_ops serve --reload
```

## Adding a New Workflow

1. Create a new file in `workflows/` (e.g., `workflows/my_workflow.yaml` or `.py`)
2. Define the steps, inputs, and outputs
3. Register any required integrations in `integrations/`
4. Write a test in `tests/` that covers the happy path and failure cases
5. Run `python -m mad_ops validate --workflow my_workflow` to check for errors

## Logging

Logs are written to `logs/mad_ops.log` and also streamed to stdout. Set `LOG_LEVEL=DEBUG` in `.env` for verbose output during development.

## Git Workflow

- Branch from `main` for all features: `git checkout -b feature/my-feature`
- Commit messages should be concise and describe the *why*, not just the *what*
- Open a pull request against `main` when ready for review
