Prioritise @AGENTS.local.md, if present.

Use British English.

# Tasks

Install Git hooks: `make install-hooks`
Install dependencies across the monorepo: `make install`
Run all linters: `make lint`
Bring up / tear down Docker Compose services: `make docker-up` / `make docker-down`

For backend code, read @api/README.md
For frontend code, read @frontend/README.md and @frontend/CLAUDE.md
For docs.flagsmith.com source, read @docs/README.md
For MCP code, read @mcp/README.md

# Repository layout

- `api/` — Django backend (Core API). Settings live in `api/app/settings/`; most other top-level folders are Django apps.
  - Flag evaluation uses the external `flagsmith-flag-engine` package; `sdk/` holds the evaluation context/result schemas and `openapi.yaml`.
  - `edge_api/` and `environments/dynamodb/` serve the Edge API, which reads environment documents from DynamoDB.
  - Background work uses the task processor from `flagsmith-common` (`tasks.py` modules; `make serve-with-task-processor` runs it locally).
- `frontend/` — React/Redux Toolkit dashboard; see `frontend/CLAUDE.md` and `frontend/.claude/context/`.
- `docs/` — Docusaurus site for docs.flagsmith.com.
- `mcp/` — MCP server generated from OpenAPI specs (`make -C api generate-mcp-openapi`).
