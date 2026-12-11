# Colba Model Context Protocol (MCP) Server

Official MCP server for **Colba** (`https://colba.pl`) — JSON-first business process automation, Polish KSeF e-invoicing, human-in-the-loop Telegram & web approvals, and BYOK AI orchestration.

- **Remote MCP Endpoint**: `https://app.colba.pl/api/v1/mcp` (Streamable HTTP)
- **Registry Manifest**: [`colba_mcp/server.json`](colba_mcp/server.json) (`pl.colba/colba`)
- **LLM Entrypoint**: https://colba.pl/llms.txt
- **Full LLM Reference**: https://colba.pl/llms-full.txt
- **Workflow JSON Schema**: https://colba.pl/workflow-schema.json
- **Workflow Cookbooks & Agent Skills**: https://github.com/mysiteby/colba-workflows
- **Workflow JSON Guide**: [`colba_mcp/docs/workflow_json_creation.md`](colba_mcp/docs/workflow_json_creation.md)

---

## 1. Quickstart: Remote MCP (Recommended)

Connect directly to the hosted Colba MCP server over Streamable HTTP. Generate a personal MCP token (`tk_mcp_...`) in Colba under **Organization Settings → Integrations → MCP** (or **Settings → MCP Agent Integration**).

### Claude Code
```bash
claude mcp add --transport http colba https://app.colba.pl/api/v1/mcp \
  --header "Authorization: Bearer YOUR_MCP_TOKEN"
```

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "colba": {
      "url": "https://app.colba.pl/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

### Windsurf (`mcp_config.json`)
```json
{
  "mcpServers": {
    "colba": {
      "serverUrl": "https://app.colba.pl/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)
```json
{
  "servers": {
    "colba": {
      "type": "http",
      "url": "https://app.colba.pl/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

### OpenAI Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.colba]
url = "https://app.colba.pl/api/v1/mcp"

[mcp_servers.colba.http_headers]
Authorization = "Bearer YOUR_MCP_TOKEN"
```

---

## 2. Local `stdio` Mode (Self-Hosted / Development)

Requires Python 3.12+ and [`uv`](https://docs.astral.sh/uv/) (or `pip install -e .`).

| Variable | Description | Default Value |
| :--- | :--- | :--- |
| `COLBA_API_URL` | Base URL of the running Colba REST API | `http://localhost:9000` |
| `COLBA_TOKEN` | Personal Colba MCP token (`tk_mcp_...`) | *Required for stdio* |

```json
{
  "mcpServers": {
    "colba": {
      "command": "uv",
      "args": [
        "run",
        "--quiet",
        "--directory",
        "/ABSOLUTE/PATH/TO/colba-mcp",
        "python",
        "-m",
        "colba_mcp"
      ],
      "env": {
        "COLBA_API_URL": "https://app.colba.pl",
        "COLBA_TOKEN": "tk_mcp_your_token_here"
      }
    }
  }
}
```

---

## 3. Available MCP Tools

The server exposes tools across these capability groups:

- **Workflows & JSON Process Builder**: `get_pipeline_generation_rules`, `validate_pipeline_schema`, `create_pipeline`, `update_pipeline`, `archive_pipeline`, `list_pipelines`, `preview_pipeline_changes`, `set_pipeline_access`, `get_ksef_pipeline_guide`
- **Blueprints & Super-Processes**: `list_blueprints`, `get_blueprint`, `instantiate_blueprint`, `get_compatible_super_process_templates`, `create_super_process`, `list_super_processes`, `get_super_process`
- **Process Execution & Human-in-the-Loop Approvals**: `validate_process_input`, `start_process`, `list_processes`, `get_process_details`, `list_pending_requests`, `get_request_details`, `submit_decision`
- **Cron Schedules**: `create_workflow_schedule`, `list_workflow_schedules`, `get_workflow_schedule`, `update_workflow_schedule`, `toggle_workflow_schedule`, `delete_workflow_schedule`, `trigger_workflow_schedule`, `get_workflow_schedule_runs`, `validate_schedule_cron`
- **Public Form Embeds**: `get_pipeline_embed`, `enable_pipeline_embed`, `refresh_pipeline_embed`, `disable_pipeline_embed`
- **Directory, Vendors & Custom Fields**: `get_organization_context`, `list_members`, `update_member`, `list_workgroups`, `create_workgroup`, `update_workgroup`, `delete_workgroup`, `list_job_titles`, `create_job_title`, `update_job_title`, `delete_job_title`, `list_vendors`, `create_vendor`, `update_vendor`, `delete_vendor`, `list_custom_fields`, `create_custom_field`, `update_custom_field`, `delete_custom_field`, `sync_directory`, `preview_directory_changes`
- **MCP Approvals & Agent Runs**: `list_mcp_approvals`, `resolve_mcp_approval`, `get_pending_approvals`, `start_agent_run`, `get_agent_run`, `get_agent_run_events`, `transition_agent_run`, `record_agent_context`, `record_agent_draft`, `record_agent_mutation`, `record_agent_approval`, `record_agent_verification`, `verify_expected_route`, `get_update_log`

See [`colba_mcp/README.md`](colba_mcp/README.md) and [`colba_mcp/docs/update_log.md`](colba_mcp/docs/update_log.md) for detailed client setup and changelog notes.
