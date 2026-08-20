# Arythmatic LMS MCP Server

Model Context Protocol (MCP) server for the Arythmatic LMS Backend REST API.
Exposes 124 tools across Courses, Batches, Groups, Enrollments, Certificates,
Contents, SCORM, Live Meetings and Payments.

Source lives in
[`askmeidentitycorp/arythmatic-lms-backend`](https://github.com/askmeidentitycorp/arythmatic-lms-backend/tree/main/mcp-arythmatic-backend);
this repo holds the published distributions.

## Install

```bash
pip install arythmatic-lms-mcp
```

## Connect to Claude

```bash
claude mcp add arythmatic-lms -- uvx arythmatic-lms-mcp
```

Or in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "arythmatic-lms": {
      "command": "uvx",
      "args": ["arythmatic-lms-mcp"]
    }
  }
}
```
