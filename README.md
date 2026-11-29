# Troupper BI plugin for Claude

Connects Claude to Troupper BI (https://bi.troupper.com/api/mcp) and adds a skill that teaches Claude to discover datasets, dashboards and KPIs before querying, report periods and units, and ask before changing anything.

## Requirements

- An existing Troupper BI account with access to a tenant.
- Sign-in through OAuth when Claude first connects. Available tools depend on the user's role, scopes and enabled modules.

## Contents

- `.mcp.json`: the Troupper BI remote MCP server.
- `skills/troupper-bi`: usage guidance for Claude.

## Support and privacy

- Support: https://troupper.com/soporte/
- Privacy policy: https://troupper.com/privacidad
- Terms: https://troupper.com/terminos

## Install in Claude Code

```
/plugin marketplace add troupperhq/troupper-bi-claude-plugin
/plugin install troupper-bi@troupper
```

## License

The plugin files in this repository are MIT licensed. Troupper BI itself is a commercial service governed by the terms above.
