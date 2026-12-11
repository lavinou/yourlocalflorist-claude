# Your Local Florist for Claude

Ask Claude about your flower shop on [Your Local Florist](https://www.yourlocalflorist.app):
your orders, deliveries, sales, where orders come from and which ZIP codes you
deliver to most — the reports you'd otherwise ask for.

It is **read-only**: Claude can look things up but can't change anything. It sees
one shop at a time, and only what your role in that shop allows. You can
disconnect it any time in Your Local Florist under *Settings → AI apps*.

## Install

### Claude (claude.ai, desktop, Cowork)

1. Go to **Customize → Plugins** → **Add** → **Add marketplace**.
2. Enter `lavinou/yourlocalflorist-claude` and add the **yourlocalflorist** plugin.
3. On the plugin's page, connect **yourlocalflorist** under *Connectors*: sign in to
   Your Local Florist, pick your shop and approve.

Plugins added here also show up in Claude Code.

Or download `yourlocalflorist-plugin-vX.Y.Z.zip` from the
[latest release](https://github.com/lavinou/yourlocalflorist-claude/releases/latest)
and use **Add** → **Upload plugin** instead.

### Claude Code (terminal)

```
/plugin marketplace add lavinou/yourlocalflorist-claude
/plugin install yourlocalflorist@yourlocalflorist
```

Then run `/mcp`, pick **yourlocalflorist** and sign in.

### ChatGPT and other AI apps

No plugin needed: add a custom connector (MCP server) with this URL, then sign in
to Your Local Florist when asked.

```
https://mcp.yourlocalflorist.app/mcp
```

## Things to ask

- "How did we do in November compared with October?"
- "Revenue by week for the last three months."
- "Which florists sent us the most orders this year?"
- "Which ZIP codes did we deliver to most in the last 90 days? Any we don't serve?"
- "Compare this Mother's Day with the report I imported for last year."
- "Find the order going to Jane Smith on Friday."
- "What needs attention today?"

## What's in this repo

- `plugin/.mcp.json` — the connection to `https://mcp.yourlocalflorist.app/mcp`.
  No keys or secrets: each person signs in with their own account.
- `plugin/skills/shop-reports` — tells Claude which report answers which question.

## Releasing a change

1. Change the plugin on a branch, raise `version` in
   `plugin/.claude-plugin/plugin.json` ([semver](https://semver.org): patch for a
   fix, minor for something new, major when something stops working the old way)
   and add a `## X.Y.Z` section to `CHANGELOG.md`. The check fails without both:
   installed copies only update when the version moves.
2. Open a pull request. *Check the plugin* runs Claude Code's validator on it.
3. Merge it. *Release the plugin* tags `vX.Y.Z` and publishes a release with the
   zip, its notes taken from the changelog. People who added the marketplace get the new version from `main`.

Privacy: https://www.yourlocalflorist.app/privacy
