# Claude-Dev-Commands

This repo is a Claude Code plugin marketplace (`dev-commands`) holding one plugin, `dev`. Its commands live in `plugins/dev/commands/` and run as `/dev:<filename>`.

## Version bump rule

After every push to `main`, increment the patch number of `version` in `plugins/dev/.claude-plugin/plugin.json` (for example 1.0.2 to 1.0.3) and push that too. Do this even for small edits, such as a typo in a command.

Why: `claude plugin update dev@dev-commands`, which `/dev:refresh` runs, compares version numbers. If the version doesn't change, running sessions never receive the edit. New sessions are unaffected because they install from scratch.

Easiest way: include the version bump in the same commit as the change, so there is a single push.

## Keep the README current

Whenever you add, remove, or rename a command, or change what one does, its arguments, or where it works, update its entry under "Commands" in `README.md` in the same commit. Each entry should match the command's current behavior, not just its name.

## Other notes

- This repo is public. Never put secrets or private details in it.
- Run `claude plugin validate .` before pushing.
