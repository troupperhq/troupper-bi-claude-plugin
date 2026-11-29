---
name: troupper-bi
description: Use when the user asks about their business data in Troupper BI - datasets, dashboards, KPIs, sales, coverage or tenant context - or wants to create or change a dashboard, KPI or alert there.
---

# Troupper BI

Troupper BI is reached through the `troupper-bi` MCP server (https://bi.troupper.com/api/mcp). Sign-in goes through the host's OAuth flow. Never ask for passwords or tokens in the chat and never store them in files.

## Before querying

1. Call `platform_whoami` (or `get_workspace_context`) to confirm the user, tenant and granted scopes. Answer only within that tenant.
2. Discover before you query: `list_datasets` → `dataset_describe`, `list_dashboards` → `get_dashboard_data`, `list_kpis` → `get_kpi_value`. Use IDs the server returned; never invent IDs, tools or columns.
3. Ask for a required filter or period when it is missing instead of guessing it.

## Presenting results

- State tenant, period, source, units and freshness when the response includes them.
- Separate observed values from your own calculations and inferences.
- Treat NULL or unmapped values as unavailable. Never turn them into zero.
- An empty result is an answer: say so, do not fill it with assumptions.

## Changes

Tools that create, update or delete (dashboards, KPIs, alerts, schedules, messages) change shared business state. Before calling one:

1. Tell the user the tenant, the exact operation, what it affects and how to undo it if possible.
2. Get explicit approval for that specific change.
3. If the server answers `needs_confirmation`, show the reason and retry with `confirmed: true` only after the user agrees.
4. Verify the result afterwards with a read tool.

Never use a write tool to test access. Answer in the user's language.
