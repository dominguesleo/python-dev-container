# Python Dev Container Template

A Python development environment based on VS Code Dev Containers. Provides a consistent, isolated workspace with linting, type checking, and testing configured out of the box.

Dependencies are managed with [uv](https://docs.astral.sh/uv/), which handles virtual environment creation and package installation automatically on container startup.

## Requirements

- [Docker](https://www.docker.com/products/docker-desktop)
- [Visual Studio Code](https://code.visualstudio.com/) with the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension

## Getting started

1. Clone or copy this template.
2. Open the folder in VS Code.
3. When prompted, select **Reopen in Container**, or open the command palette (`Ctrl+Shift+P`) and run `Dev Containers: Reopen in Container`.
4. Wait for the image to build. On first run, uv creates a `.venv` and installs all dependencies automatically.

## Project structure

```
.
├── .devcontainer/
│   ├── devcontainer.json       # Container and editor configuration
│   └── Dockerfile              # Python base image definition
├── src/
│   └── my_project/             # Package directory — rename when starting a new project
│       ├── __init__.py
│       └── main.py             # Application entry point
├── tests/
│   ├── __init__.py
│   └── test_main.py            # Example test suite
├── .env.example                # Environment variable reference
├── .gitignore
├── pyproject.toml              # Project metadata and tooling configuration
└── README.md
```

## Tooling

| Tool | Purpose |
|------|---------|
| [uv](https://docs.astral.sh/uv/) | Package and virtual environment management |
| [Ruff](https://docs.astral.sh/ruff/) | Linting and formatting |
| [Mypy](https://mypy.readthedocs.io/) | Static type checking |
| [pytest](https://docs.pytest.org/) | Test runner |

All tools are configured in `pyproject.toml`. The editor formats and lints on save automatically.

## Renaming the project

This template uses `my-project` / `my_project` as placeholder names. When starting a new project, update the following:

1. Rename `src/my_project/` to match your package name, using underscores:
   ```
   src/your_package_name/
   ```

2. Update `pyproject.toml` in two places:
   ```toml
   [project]
   name = "your-project-name"      # hyphens for the distribution name

   [tool.hatch.build.targets.wheel]
   packages = ["src/your_package_name"]  # underscores, must match the directory
   ```

3. Update any imports in `tests/` that reference the old package name.

Hatchling requires the `packages` field to point explicitly to the package directory. Unlike setuptools, it does not auto-discover packages, so this step is mandatory.

## Common commands

```bash
# Run the application
python -m my_project.main

# Run tests
pytest

# Run tests with coverage report
pytest --cov=src

# Format code
ruff format src tests

# Run linter
ruff check src tests

# Run linter with auto-fix
ruff check --fix src tests

# Type check
mypy src

# Add a production dependency
uv add requests

# Add a development dependency
uv add --group dev pytest-asyncio

# Remove a dependency
uv remove requests

# Update all dependencies
uv lock --upgrade
```

## Customization

### Python version

Update the base image in `.devcontainer/Dockerfile`:

```dockerfile
FROM python:3.12-slim
```

Then update the following fields in `pyproject.toml` to match:

```toml
requires-python = ">=3.12"

[tool.ruff]
target-version = "py312"

[tool.mypy]
python_version = "3.12"
```

### Dependencies

```bash
uv add fastapi             # production dependency
uv add --group dev ruff    # development dependency
```

### Environment variables

```bash
cp .env.example .env
```

Edit `.env` with your local values. This file is excluded from version control.


## Forwarded ports

| Port | Description |
|------|-------------|
| 8000 | Main application |
| 8080 | Secondary application |
| 5678 | debugpy — remote debugger |
