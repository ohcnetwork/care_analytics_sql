# care-sql plugin for Claude Code

Generates correct PostgreSQL for CARE (Open Healthcare Network) reports run in Metabase.

## Install

```bash
claude plugin marketplace add ohcnetwork/care_analytics_sql#care-sql-plugin
claude plugin install care-sql@ohc-plugins
```

Then start a new Claude Code session and ask for a CARE or Metabase SQL report, or type `/care-sql:care-sql-assistant`.

## Update

Updates are not automatic by default. Either:

- **Turn on auto-update once:** in a terminal Claude Code session, type `/plugin` → **Marketplaces** → **ohc-plugins** → **Enable auto-update**. Claude Code then updates the plugin each time it starts.
- **Or update by hand** when a new version is announced:

  ```bash
  claude plugin marketplace update ohc-plugins
  claude plugin update care-sql@ohc-plugins
  ```

  In the Claude desktop app you can instead click **Update** under **Settings → Plugins → Care sql**.

Start a new session afterwards to use the new version.

## For maintainers

Edit the skill in `skills/care-sql-assistant/` and push to the `care-sql-plugin` branch. There is no version number to raise: every commit on the branch counts as a new version.

Don't delete or rename the `care-sql-plugin` branch. Everyone's install and updates come from it.
