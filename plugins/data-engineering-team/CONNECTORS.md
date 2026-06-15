# Connectors

## How tool references work

This plugin describes workflows in terms of tool *categories* rather than
specific products, so you can connect whatever you already use. Where a skill
mentions alerting or chat, map it to your tool via Cowork connectors.

## Connectors for this plugin

| Category          | Used for                                  | Options                          |
| ----------------- | ----------------------------------------- | -------------------------------- |
| Data warehouse    | Run/inspect queries, costs, schemas       | Snowflake, Databricks, Athena, BigQuery |
| Chat / alerting   | DQ failure & incident alerts (R3, SRE)    | Slack, PagerDuty, Microsoft Teams |

## Notes

- This plugin does not bundle MCP servers. Connect platforms in Cowork via
  Settings → Connectors.
- In Cowork, connectors reach external services through Anthropic's cloud, not
  your local network.
