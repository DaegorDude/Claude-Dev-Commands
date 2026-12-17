---
description: Refresh the dev plugin from GitHub to pick up the latest commands
allowed-tools: Bash(claude plugin marketplace update:*), Bash(claude plugin update:*)
---

Run these two commands in order and report each result in a line:

1. `claude plugin marketplace update dev-commands`
2. `claude plugin update dev@dev-commands`

Say whether the plugin version changed. If it didn't, remind me that edits only update when `version` in `plugins/dev/.claude-plugin/plugin.json` was bumped.

End with: "Cloud sessions only pick up description changes. For new commands or edited command text, start a new session. On a PC terminal, run /reload-plugins."
