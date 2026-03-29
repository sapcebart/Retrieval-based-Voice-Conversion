# CLAUDE.md

## Project Overview

Retrieval-based-Voice-Conversion (RVC) — an easy-to-use Voice Conversion framework based on VITS. Python 3.10+, managed with Poetry.

## Setup

```bash
# Install dependencies
poetry install

# Install with API extras
poetry install -E api

# Initialize project (creates assets folder and .env)
rvc init

# Download required models
rvc dlmodel
```

## Project Structure

- `rvc/` — main package
  - `configs/` — model configurations (v1, v2)
  - `lib/` — core libraries (audio processing, rmvpe, slicer, training, uvr5)
  - `modules/` — core modules (vc inference, onnx export, uvr5 separation)
  - `wrapper/` — entry points
    - `cli/` — Click-based CLI (`rvc` command)
    - `api/` — FastAPI server
- `scripts/` — helper scripts (asset download, Docker, API testing)
- `docs/` — localized documentation (ES, JP)

## Entry Points

- **CLI**: `rvc` command → `rvc.wrapper.cli.cli:main` (Click)
  - Commands: `infer`, `train`, `uvr`, `dlmodel`, `env`, `init`
- **API**: `poe rvc-api` → FastAPI app at `rvc/wrapper/api/api.py` (uvicorn on port 8000)
- **Library**: `from rvc.modules.vc.modules import VC`

## Development Notes

- No test suite or linting configuration exists in the project
- Dependencies are managed with Poetry (`pyproject.toml` / `poetry.lock`)
- Task runner: poethepoet (configured in `pyproject.toml` under `[tool.poe.tasks]`)
- Docker support via `Dockerfile` and `scripts/docker-run.sh`
- Default branch: `develop`

## Commit Conventions

Follow conventional-style commits: `fix(scope): description`, `Add feature`, `Update component`. Keep messages concise. Reference issue/PR numbers where applicable.
