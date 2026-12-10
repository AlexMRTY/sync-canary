# sync-canary

Test plugin for checking how Claude, Cursor and ChatGPT pick up plugin updates. Not a product.

The layout copies SupernormalCo/agent-plugins: marketplace files at the root, one plugin
folder per platform under `plugins/`. Import this repo directly to test a public marketplace.
`sync-canary-marketplace` points at the Claude plugin here from a separate repo.

## Push v2 (the update under test)

In both `plugins/*/sync-canary`: set `version` to `1.1.0`, and change `v1` to `v2` in
`plugin.json` and `SKILL.md`. Commit and push to `main`. Change nothing else.
