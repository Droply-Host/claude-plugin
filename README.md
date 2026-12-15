# Droply Host for Claude

Publish static websites to [Droply Host](https://droply.host) from Claude. This repository holds:

- **The Droply Host MCP server connection** (`.mcp.json`), pointing Claude at `https://droply.host/mcp`.
- **The `droply-publish` skill** (`skills/droply-publish`), which teaches Claude to build sites that publish cleanly
  and to use Droply Host's seven tools.

It works on every Droply Host plan, including Free, and your plan's limits apply.

## Claude Code

```
/plugin install droply-host --marketplace droply-host/claude-plugin
```

On Claude Code older than 2.1.275, add the marketplace first:

```
/plugin marketplace add droply-host/claude-plugin
/plugin install droply-host@droply-host
```

Then run `/mcp`, choose **droply-host** and sign in to Droply Host in your browser. Nothing secret is stored in this
repository: Claude signs in with OAuth.

## Claude.ai and Claude Desktop

1. Connect the MCP server with the [step-by-step guide](https://droply.host/docs/integrations/claude).
2. Optionally add the skill: download `droply-publish.zip` from the latest release, then in Claude open
   **Customize**, **Skills**, **+**, **Upload a skill** and choose the ZIP. Code execution must be switched on.

## What Claude can do with it

- See which plan the connected account is on, list its sites and check whether a subdomain is free.
- Read the files of a site you already have, so it can change them instead of starting over. It never reads a
  password-protected site or a private collection.
- Publish one HTML page, or a folder of files, as a new site or over an existing one at the same address.
- Follow a publish until it is live, or explain why it failed.

It cannot delete sites, change domains or see billing. Everything is published to your own Droply Host account.

## What this plugin runs and sends

- It runs nothing on your computer: no hooks, no scripts, no packages. It is one skill (instructions for Claude) and
  the address of one remote MCP server.
- Claude connects to `https://droply.host/mcp` only after you sign in to Droply Host and approve the connection. It
  sends the pages and files you ask it to publish, and the site and file it asks to read. Droply Host answers with your
  sites, their status, your plan and its limits, and the files it reads. Nothing goes anywhere else.
- What Droply Host stores, and for how long, is in the [privacy policy](https://droply.host/legal/privacy).

## Links

- What the MCP server does: https://droply.host/mcp-server
- Help: https://droply.host/support
- Privacy policy: https://droply.host/legal/privacy
- Terms of service: https://droply.host/legal/terms

## License

Copyright (c) 2026 Droply Host. All rights reserved. You may install and use this plugin and skill with a Droply Host
account; see [LICENSE](LICENSE) for what else is and is not allowed.
