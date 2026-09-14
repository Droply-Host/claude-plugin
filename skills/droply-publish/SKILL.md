---
name: droply-publish
description: "Build static websites that publish cleanly on Droply, then put them live with the Droply MCP tools: pick a free address, send finished files, follow the publish, update the same site."
---

# Publishing websites to Droply

Droply hosts static websites: HTML, CSS, JavaScript, images and fonts, served over HTTPS at
`https://<subdomain>.droply.id`. Nothing runs on the server: no PHP, no Node.js, no database, no build step.

Use this skill when the user wants a page or a site online, a link they can share, or a change to a site they
already have on Droply.

## The tools

The Droply MCP server gives you six tools. Use them; never ask the user to upload files by hand.

| Tool | Use it to |
|---|---|
| `whoami` | See the connected account, its plan, how many sites it has and may have, and the upgrade link. |
| `list_sites` | Find an existing site and its `site_id` before you update it. |
| `check_subdomain` | Confirm a new address can be used before you create a site. |
| `publish_html` | Publish ONE self-contained HTML page. |
| `publish_files` | Publish a site made of several files: `index.html` at the root plus CSS, JavaScript, images and fonts. |
| `get_deployment` | Follow a publish until it is `live` (share `url`) or `failed` (fix what `error` says). |

## New site, or an update?

- **The user means a site that already exists** ("change the phone number on my bakery site"): call `list_sites`,
  pick the matching site and publish with its `site_id`. The address stays the same. Never create a second site for
  an update.
- **A new site**: pick a short subdomain from its name, 3 to 63 lowercase letters, numbers or hyphens, with no hyphen
  at either end. Call `check_subdomain`, then publish with `subdomain`. If the name is taken or reserved, offer two or
  three close alternatives and use the one the user chooses.

## One page, or several files?

- **One page**: `publish_html` with a complete document that starts with `<!doctype html>`. Inline the CSS and
  JavaScript, or load libraries and fonts from a public CDN.
- **Several files**: `publish_files` with every file of the finished site, each with its path from the site root.
  Text files use `encoding: "utf8"`; images and fonts use `encoding: "base64"`.
- Every file you send is output you write out in full, and base64 is expensive. Prefer SVG, CSS and emoji for
  visuals, keep binary files small, and link to images that already live on the web when the user has them.

## Build first, then publish

Droply installs and builds nothing. For React, Vue, Svelte, Astro, a Next.js static export or any project with a
build step, run the build first (for example `npm run build`) and publish the files in its output folder (`dist`,
`build` or `out`), not the source code.

## After publishing

1. Call `get_deployment` with the `deployment_id` you got back. The status moves through `uploaded`, `processing`
   and `scanning` to `live` or `failed`. While it is still running, wait `retry_after_seconds` and call again.
2. When it is `live`, give the user the `url`.
3. When it is `failed`, read `error`, fix the files and publish again to the same site.

## Limits to design for

- One publish carries up to 300 files and 8 MB in total, and a page sent with `publish_html` can be up to 5 MB.
  Anything bigger goes through the Droply dashboard as a ZIP.
- An account can publish from an assistant up to 30 times an hour, on top of its plan's own limits (how many sites,
  how much storage).
- When a plan limit refuses a publish, the result names the limit and includes `upgrade_url`. Tell the user plainly
  what happened and share the link. Do not retry.
- On the Free plan, sites show a small Droply banner and search engines do not index them.

## Rules that keep a static site from breaking

- **Forms and logins** cannot run on Droply. Use a hosted form service or a `mailto:` link, and never check a
  password in JavaScript: anyone can read it.
- **Secrets**: never put an API key, token or password in any file. Everything published is public, and Droply's
  security check reports exposed keys to the site's owner.
- **Client-side routing**: deep links into a single-page app only work when the single-page app option is on in the
  site's settings on Droply, which you cannot switch. Otherwise use hash routes (`/#/about`) or plain pages.
- **Not found**: include a `404.html` for a custom not-found page.
- **Paths**: link files relatively or from the site root (`/assets/app.css`). Never point at `localhost`, `file://`
  or a folder on the user's computer.

## Pages worth sharing

- `<html lang="…">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`, a real `<title>` and a
  meta description.
- Semantic structure (`header`, `nav`, `main`, `footer`), alt text on images, a visible focus style, readable contrast.
- Responsive from 360 px wide, with no sideways scrolling on a phone.
- Fast: system fonts or a single web font, small images, and no tracking scripts unless the user asks for them.
- Tell the user which details are placeholders (address, phone, prices) before they share the link.
