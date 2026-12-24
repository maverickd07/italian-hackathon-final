![Relay CRM — From legacy records to a working CRM](cover.svg)

<p align="center">
  <a href="../MIGRATION.md"><strong>Migration</strong></a> &nbsp; · &nbsp;
  <a href="../README.md#implemented-contract">API contract</a> &nbsp; · &nbsp;
  <a href="../ASSISTANT.md">Assistant</a> &nbsp; · &nbsp;
  <a href="#local-development">Run locally</a>
</p>

**How do you move a legacy CRM without losing the links between customers, deals and support tickets?** Relay imports the records, reconstructs their relationships and exposes them through a FastAPI service and a shared web interface.

## Follow a record through Relay

| Stage | What to inspect |
| :--- | :--- |
| [Migration](../MIGRATION.md) | How source fields become records and which reconciliation checks were performed. |
| [Object API](../API_TRACKING.md) | How clients create, search, update and associate objects. |
| [Workspace](../README.md#local-relay-crm-ui) | How personal and team views present the same records in the browser. |
| [Assistant](../ASSISTANT.md) | How the assistant handles user context and requests. The object API runs independently of the model. |

## Local development

Use Python 3.12 and `uv` from the repository root.

```sh
uv sync
uv run uvicorn app.main:app --reload
```

Open [the health endpoint](http://127.0.0.1:8000/health) to check readiness. Authenticated endpoints require a locally configured `CRM_TOKEN`. Development uses persistent SQLite by default. Production requires PostgreSQL.

> [!NOTE]
> Live assistant calls are disabled in the documented local preview. The [development log](../README.md) preserves earlier implementation and deployment snapshots alongside later corrections.

## Verification

```sh
uv run pytest -q tests/test_api_conformity.py
uv run pytest -q tests/test_ui.py tests/test_ui_workspace.py
```

See the [delivery notes](../DELIVERY.md), [test suite](../tests/) and [migration report](../MIGRATION.md) for the scope of the checks and remaining limitations.
