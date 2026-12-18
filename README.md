# Claude-Dev-Commands
Houses global custom commands for Claude. 

## Install

```
/plugin marketplace add DaegorDude/Claude-Dev-Commands
/plugin install dev@dev-commands
```

Commands are namespaced by plugin, so they run as `/dev:<command>`.

## Commands

- `/dev:handoff`: reach a graceful stopping point, then write a paste-ready summary for a new session. Before the summary, it lists the attached repositories and says which ones the new session needs. The summary sits in a single code block and includes a "REPOS NEEDED" section with each repository's branch and role.
- `/dev:refresh`: local sessions only. Updates the installed dev plugin from GitHub, then tells you to run `/reload-plugins`. It only picks up changes when the plugin version was bumped. In a cloud session it warns you to start a new session instead, because running cloud sessions don't reliably load new commands or edited command text.
- `/dev:create-command [optional command name or idea]`: interview me, draft a new command for approval, then add it to this repo, update this README, bump the version, and push to a side branch (never `main`) for later merging. The repo must be attached to the session, or it stops with an error.
- `/dev:test [optional text]`: placeholder command that confirms the dev plugin loaded. It replies "Test command works." and, if you typed any text after the command, echoes it back. It uses no tools and changes nothing.
