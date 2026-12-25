# MCP Server Template

Reusable Python + `uv` project structure for building Model Context Protocol (MCP) servers.

## Structure

```text
mcp-template/
├── .env.example
├── .gitignore
├── .python-version
├── pyproject.toml
├── requirements.txt
├── README.md
├── src/
│   └── mcp_server/
│       ├── __init__.py
│       ├── main.py            # CLI / transport entrypoint
│       ├── server.py          # MCP server instance & capability wiring
│       ├── tools/             # MCP tool definitions
│       ├── resources/         # MCP resource definitions
│       ├── prompts/           # MCP prompt definitions
│       ├── services/          # External APIs, scrapers, DB clients
│       ├── models/            # Pydantic input/output schemas
│       ├── config/            # App settings (.env)
│       └── utils/             # stderr logging & shared helpers
└── tests/
    ├── __init__.py
    ├── conftest.py
    └── test_tools.py
```

## Quick Start

1. Rename `src/mcp_server` and update `name` / `[project.scripts]` / `[tool.hatch.build.targets.wheel]` in `pyproject.toml`, then copy `.env.example` to `.env`.

2. Initialize `uv` and create the virtual environment (skip `uv init` if keeping the existing `pyproject.toml` from this template):

   ```bash
   uv init
   uv venv
   ```

   Activate the virtual environment:
   - Windows (PowerShell): `.venv\Scripts\Activate.ps1`
   - macOS / Linux: `source .venv/bin/activate`

3. Install dependencies from `requirements.txt`:

   ```bash
   uv add -r requirements.txt
   ```

4. Add the MCP package with CLI support:

   ```bash
   uv add "mcp[cli]"
   ```

5. Install the MCP server entrypoint:

   ```bash
   mcp install main.py
   ```

   > With this template's `src/` layout, pass the path to your `main.py` (or use `uv run`):
   > ```bash
   > uv run mcp install src/mcp_server/main.py
   > ```

## Tests

```bash
uv run pytest
```
