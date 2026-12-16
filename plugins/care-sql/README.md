# care-sql plugin for Claude Code

Generates correct PostgreSQL for CARE (Open Healthcare Network) reports run in Metabase.

## Install

```bash
claude plugin marketplace add ohcnetwork/care_analytics_sql#care-sql-plugin
claude plugin install care-sql@ohc-plugins
```

Then start a new Claude Code session and ask for a CARE or Metabase SQL report, or type `/care-sql:care-sql-assistant`.

## Update

```bash
claude plugin marketplace update ohc-plugins
```

## For maintainers

Edit the skill in `skills/care-sql-assistant/`, raise `"version"` in `.claude-plugin/plugin.json`, and push to the `care-sql-plugin` branch.
