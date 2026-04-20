# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**jira-worklog** is a CLI tool that connects to Jira via MCP (Model Context Protocol) to log work hours (worklogs) on issues. It allows users to register time spent on tasks directly from the terminal, without opening the Jira web interface.

## Purpose

- Register worklogs on Jira issues through the Jira MCP server
- Query existing worklogs per issue or per user
- Summarize hours worked in a given period

## MCP Integration

This project uses the **official Atlassian MCP server** (`@atlassian/mcp-server-atlassian`) configured in `.claude/settings.local.json`. Claude Code loads it automatically when working in this directory.

Key MCP tools available:
- `jira_add_worklog` — log hours to an issue
- `jira_get_worklogs` — retrieve worklogs for an issue
- `jira_get_issue` — fetch issue metadata (summary, status, assignee)

## Environment Variables

Fill in `.env` before using the MCP server. The file is gitignored.

| Variable | Description |
|---|---|
| `ATLASSIAN_URL` | Base URL of the Jira instance (e.g. `https://company.atlassian.net`) |
| `ATLASSIAN_EMAIL` | Jira account email |
| `ATLASSIAN_API_TOKEN` | Jira API token (generate at id.atlassian.com) |

## Architecture

```
jira-worklog/
├── src/
│   ├── index.ts          # CLI entry point (argument parsing)
│   ├── jira/
│   │   ├── client.ts     # MCP client wrapper for Jira operations
│   │   └── worklog.ts    # Worklog domain logic (add, list, summarize)
│   └── config.ts         # Load and validate environment/config
├── .env.example          # Template for required environment variables
└── package.json
```

## Key Design Decisions

- All Jira communication goes through the MCP client, never direct HTTP calls — this keeps the tool decoupled from Jira API versioning.
- Time input is accepted in Jira format (`1h 30m`, `2h`, `45m`) and validated before sending to MCP.
- Issue keys are always uppercase (e.g. `PROJ-123`) and validated client-side before making any MCP call.
