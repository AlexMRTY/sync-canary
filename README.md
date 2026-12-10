# sync-canary

Test plugin for checking how Claude, Cursor and ChatGPT pick up plugin updates. Not a product.

The plugin has one skill that answers "which sync canary version is installed?" with
"Sync canary v1" (v2 after the update), and the public DeepWiki MCP server (no sign-in).
The layout copies SupernormalCo/agent-plugins: marketplace files at the root, one plugin
folder per platform under `plugins/`.

| Repo | Used for |
| --- | --- |
| AlexMRTY/sync-canary (this one) | Imported directly: Cursor, ChatGPT, Claude Code |
| AlexMRTY/sync-canary-marketplace (template) | Claude org sync, through a private copy; its plugin source is this repo |

## 1. Install v1

**Claude org (Owner).** Create the private copy:
https://github.com/new?template_owner=AlexMRTY&template_name=sync-canary-marketplace&owner=SupernormalCo&name=sync-canary-marketplace-private&visibility=private
Then Organization settings › Plugins & skills › Add › Sync from GitHub, pick
`SupernormalCo/sync-canary-marketplace-private`, turn on Sync automatically. If the Claude GitHub
App only has selected repos, add this one.

**Cursor team (admin).** Dashboard › Plugins & MCPs › New marketplace › Import from a repository:
`https://github.com/AlexMRTY/sync-canary`. Note whether a public repo is accepted. On the Teams
plan, if the slot is taken, use Add to Marketplace in the Default marketplace instead.

**ChatGPT workspace (admin).** Admin Console › Plugins › Add › Import marketplace:
`AlexMRTY/sync-canary`. Note whether the Claude-format marketplace file is read and whether the
skill arrives with the connector.

**Claude Code (control).** `/plugin marketplace add AlexMRTY/sync-canary`, then
`/plugin install sync-canary@sync-canary-direct`.

Check on each: version 1.0.0, the skill answers "Sync canary v1", the deepwiki connector is there.

## 2. Push v2

In both `plugins/*/sync-canary`: `version` to `1.1.0`, `v1` to `v2` in `plugin.json` and
`SKILL.md`. Commit and push to `main`. Change nothing else, and do not push to or Re-sync the
private copy, or press Refresh or Sync now anywhere.

## 3. Watch

Record when v2 shows up, in the admin settings and in a member's client, at about 1 hour and 24
hours. Expected: Cursor needs Refresh (its GitHub App is not on this repo), ChatGPT syncs daily.

## 4. Nudge (only where v2 never came)

- Claude org: push an empty commit to the private copy, then try Re-sync.
- Cursor: Refresh. ChatGPT: Sync now.

If v2 arrives only after the nudge, each sync re-fetches the source, and a scheduled heartbeat
is enough.
