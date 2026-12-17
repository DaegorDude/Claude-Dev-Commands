---
description: "Local only: Refresh the dev plugin from GitHub to pick up the latest commands"
allowed-tools: Bash(claude plugin marketplace update:*), Bash(claude plugin update:*), Bash(printenv CLAUDE_CODE_REMOTE)
---

Run these two commands in order and report each result in a line:

1. `claude plugin marketplace update dev-commands`
2. `claude plugin update dev@dev-commands`

Say whether the plugin version changed. If it didn't, remind me that edits only update when `version` in `plugins/dev/.claude-plugin/plugin.json` was bumped.

Then run `printenv CLAUDE_CODE_REMOTE` to see where this session runs.

- If it prints anything, this is a cloud session. End with: "This is a cloud session, so this refresh probably didn't do what you intended. Cloud sessions only pick up description changes, not new commands or edited command text. Start a new session instead."
- If it prints nothing, this is a local session. End with: "Run /reload-plugins to load the changes into this session."
