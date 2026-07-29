---
name: "Jira Tracker MCP Server (Dry-Run Ticketing)"
author: "tarhou"
github_url: "https://github.com/tarhou/jira-tracker-mcp-server"
description: "Jira-shaped dry-run ticketing for agentic workflows: create, search, and transition issues with REST v3 semantics and workflow validation -- no live Jira touched."
license: "MIT"
tier: "contributed"
tags: ["jira", "ticketing", "dry-run", "agent-development", "automation", "python"]
integrations: ["Atlassian"]
date_added: 2026-07-29
contribution_agreement_date: 2026-07-29T09:01:52Z
works_with_tenable_hexa_mcp: false
transport: "both"
runtime: "python"
auth_method: "none"
compatible_clients: ["Claude Code", "Claude Desktop"]
tools_exposed:
  - name: "jira_create_issue"
    description: "Create an issue (project, type, priority, labels) -- returns the issue key"
  - name: "jira_search_issues"
    description: "List issues filtered by project / status / label"
  - name: "jira_get_issue"
    description: "Fetch full issue detail by key"
  - name: "jira_transition_issue"
    description: "Apply a workflow transition -- invalid transitions rejected like real Jira"
resources_exposed: []
prompts_exposed: []
---

An MCP server shaped after Atlassian Jira REST v3 that gives AI agents a full ticketing surface — create, search, fetch, transition — **without touching a live Jira**. The missing piece when developing, rehearsing, or demoing agentic workflows that file tickets. Used exactly that way in a live orchestration demo at Tenable EXPOSURE 2026 (Boston), where an agent fanned out remediation tickets on stage with zero real Atlassian quota burned.

## What it does

Agents that remediate need to file tickets, but every test run spamming a production Jira is somewhere between embarrassing and destructive. This server is the third option between test-layer mocks and a sandbox Jira instance: a real MCP surface with Jira semantics — issue keys, typed fields, priorities, labels, and a workflow state machine that rejects invalid transitions — backed by deterministic in-memory state. The agent exercises exactly the tool-calling it will use in production; the audit trail reads exactly like real Jira.

## How it works

FastMCP v3 server with a lifespan-managed in-memory state store. Issue keys are monotonic per project, transitions validate against the standard To Do → In Progress → In Review → Done state machine, and seed projects are configurable via a single env var. Zero credentials, zero network, deterministic across a session — ideal for CI, demos, and recordings. For live writes, pair with the official Atlassian MCP; tool semantics are aligned so switching backends doesn't change agent behaviour.
