# Claude-Dev-Commands
Houses global custom commands for Claude. 

## Install

```
/plugin marketplace add DaegorDude/Claude-Dev-Commands
/plugin install dev@dev-commands
```

Commands are namespaced by plugin, so they run as `/dev:<command>`.

## Commands

- `/dev:handoff`: reach a graceful stopping point, then write a paste-ready summary for a new session.
- `/dev:refresh`: update the installed dev plugin from GitHub in a running session.
- `/dev:create-command`: interview me, then add a new command to this repo (the repo must be attached to the session).
