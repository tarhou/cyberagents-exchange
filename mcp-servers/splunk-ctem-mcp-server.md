---
name: "Splunk CTEM MCP Server"
author: "tarhou"
github_url: "https://github.com/tarhou/splunk-mcp-server"
description: "Curated pre-flight and post-action Splunk queries for agentic security workflows: asset posture, EDR silence checks, firewall theatre detection, runtime dependency mapping."
license: "MIT"
tier: "contributed"
tags: ["splunk", "exposure-management", "pre-flight-checks", "verification", "automation", "python"]
integrations: ["Splunk", "Tenable"]
date_added: 2026-07-29
contribution_agreement_date: 2026-07-29T09:01:52Z
works_with_tenable_hexa_mcp: false
transport: "both"
runtime: "python"
auth_method: "token"
compatible_clients: ["Claude Code", "Claude Desktop"]
tools_exposed:
  - name: "splunk_get_asset_posture"
    description: "Pre-flight: full posture row for a hostname (EDR/backup/vuln coverage, IT/OT class, ghost and EOL flags)"
  - name: "splunk_check_recent_detections"
    description: "Pre-flight: any EDR detections on this host in the last N hours? Powers the 'refuse to patch during an incident' behaviour"
  - name: "splunk_check_priority_score"
    description: "Pre-flight: pre-computed remediation priority for an asset"
  - name: "splunk_get_country_posture"
    description: "Enrichment: per-country EDR / vuln-scan / MDM / EOL / OT coverage counts"
  - name: "splunk_get_user_risk"
    description: "Routing: user risk tier + top drivers, for escalation vs routine-ticket decisions"
  - name: "splunk_check_traffic_baseline"
    description: "Theatre detection: would this firewall Drop rule actually block observed traffic, or is it theatrical?"
  - name: "splunk_check_runtime_dependencies"
    description: "Pre-change: observed peers from firewall telemetry vs what the CMDB claims"
  - name: "splunk_check_post_action_silence"
    description: "Verification: zero new EDR detections since the change timestamp?"
resources_exposed: []
prompts_exposed: []
---

An MCP server exposing a **curated** set of pre-flight and post-action Splunk queries for agentic security workflows — the evidence layer that decides whether an AI agent's remediation is safe to fire, and verifies afterwards that it didn't break anything. Originally built as exactly that layer for a live orchestration demo at Tenable EXPOSURE 2026 (Boston).

## What it does

Instead of letting an LLM write arbitrary SPL, each of the eight read-only tools wraps one vetted, parameterised query template: asset posture, recent EDR detections (the "I refuse to patch during an incident" check), remediation priority, per-country coverage, user risk routing, firewall **theatre detection** (would this Drop rule actually block observed traffic?), **runtime dependency mapping** (what is this asset really talking to, vs what the CMDB claims?), and post-action silence verification. Every response carries an explicit decision hint (HOLD / PROCEED / surface to operator) a calling agent can act on.

## How it works

FastMCP v3 server over Splunk's REST oneshot-search API (Bearer token, https pinned). Typed arguments pass strict character-allowlist sanitization before SPL interpolation, defanging injection at the boundary. Most tools read curated CSV lookups (schemas documented in the README — any EDR/VM/MDM vendor mix works; normalization stays in your pipeline), while the two firewall tools read raw CIM-standard indexes configured via SPLUNK_FIREWALL_INDEXES. A mock client keyed on SPL substrings runs the full tool surface and test suite offline.
