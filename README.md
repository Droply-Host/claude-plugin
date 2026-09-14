# Droply for Claude

Publish static websites to [Droply](https://droply.host) from Claude. This repository holds:

- **The Droply MCP server connection** (`.mcp.json`), pointing Claude Code at `https://droply.host/mcp`.
- **The `droply-publish` skill** (`skills/droply-publish`), which teaches Claude to build sites that publish cleanly
  and to use Droply's six publishing tools.

It works on every Droply plan, including Free, and your plan's limits apply.

## Claude Code

```
/plugin marketplace add droply-host/claude-plugin
/plugin install droply@droply
```

Then run `/mcp`, choose **droply** and sign in to Droply in your browser. Nothing secret is stored in this
repository: Claude Code signs in with OAuth.

## Claude.ai and Claude Desktop

1. Connect the MCP server with the [step-by-step guide](https://droply.host/docs/integrations/claude).
2. Optionally add the skill: download `droply-publish.zip` from the latest release, then in Claude open
   **Customize**, **Skills**, **+**, **Upload a skill** and choose the ZIP. Code execution must be switched on.

## What Claude can do with it

- See which plan the connected account is on, list its sites and check whether a subdomain is free.
- Publish one HTML page, or a folder of files, as a new site or over an existing one at the same address.
- Follow a publish until it is live, or explain why it failed.

It cannot delete sites, change domains or see billing. Everything is published to your own Droply account.

## Links

- What the MCP server does: https://droply.host/mcp-server
- Privacy policy: https://droply.host/legal/privacy

## License

Copyright (c) 2026 Droply. All rights reserved. You may install and use this plugin and skill with a Droply account;
see [LICENSE](LICENSE) for what else is and is not allowed.
