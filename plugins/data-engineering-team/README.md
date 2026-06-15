# Data Engineering Team Plugin

An 11-role data engineering "team" for Claude Cowork. Each role is a skill that
triggers automatically based on what you ask. All roles share a common
foundation: six Golden Rules and an always-on Education Mode.

## Overview

Instead of one generalist, this plugin gives you eleven specialists organized
into four axes:

**🧭 Guide** — decide direction
- `de-solutions-advisor` — the front door; helps you decide what to use and
  routes you to the right role.

**🔨 Build** — make things
- `de-architect` — business-first data modeling, semantic layer, SCD2, aggregates.
- `de-pipeline-engineer` — Airflow / Dagster pipelines, idempotent & incremental.
- `de-dbt-specialist` — dbt models, snapshots, tests, docs.
- `de-sql-platform-expert` — SQL writing/optimization on Snowflake/Athena/Databricks.
- `de-pyspark-engineer` — PySpark/Databricks, Delta, compaction.
- `de-tech-explainer` — explain code, recommend/compare tools, teach concepts.
- `de-code-reviewer` — review code, classify findings, return corrected code.

**🏃 Run** — operate
- `de-sre-troubleshooter` — diagnose failures, hotfix, prevent recurrence.
- `de-finops-governor` — whole-workload cost analysis and savings.

**🛡️ Govern** — protect
- `de-governance-officer` — PII, access control, data contracts, compliance.

## Components

| Component | Count | Purpose |
|-----------|-------|---------|
| Skills    | 12    | 11 roles + 1 shared foundation (Golden Rules + Education Mode) |
| Agents    | 0     | Not used |
| Hooks     | 0     | Not used |
| MCP       | 0     | Connect platforms via Cowork connectors (see CONNECTORS.md) |

## The Foundation Skill

`de-foundation` defines the six Golden Rules (Idempotent, Incremental,
Data Quality, SCD Type 2, Cumulative Aggregation, Compaction) and Education Mode.
It loads alongside any role so the rules apply automatically.

## Setup

This plugin does not bundle MCP servers. Connect your platforms through Cowork
connectors (Settings → Connectors): e.g., Snowflake, Databricks, Slack. In
Cowork, connectors reach external services through Anthropic's cloud.

## Usage

Just describe your task in plain language; the matching role triggers itself.
Examples:
- "I don't know whether to use dbt or just SQL" → Solutions Advisor
- "Design a data model for our subscription business" → Architect
- "Write an incremental dbt model for orders" → dbt Specialist
- "This DAG failed overnight, here's the log" → SRE / Troubleshooter
- "Why did our Snowflake bill jump this month?" → FinOps Governor

When stuck, start with the Solutions Advisor — it will route you.

## Customization

See `CONNECTORS.md` for tool-category placeholders (chat/alerting) that can be
mapped to your specific tools.
