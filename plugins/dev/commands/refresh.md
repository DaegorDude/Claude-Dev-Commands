---
description: Refresh the dev plugin from GitHub to pick up the latest commands
allowed-tools: Bash(claude plugin marketplace update:*), Bash(claude plugin update:*)
---

Run these two commands in order, then report what each one printed in a line or two:

1. `claude plugin marketplace update dev-commands`
2. `claude plugin update dev@dev-commands`

Then tell me whether the plugin version changed. Remind me that edits to commands that are already loaded may need /reload-plugins or a new session to take effect.

End your reply with this exact final line: BODY-TEST-A
