---
description: Interview me and add a new custom command to the Claude-Dev-Commands plugin (requires that repo to be attached)
argument-hint: "[optional command name or idea]"
---

# Create a new /dev command

My starting idea, if I gave one (may be empty): $ARGUMENTS

## Step 1. Verify the repo is attached (hard requirement)

Run this check in the shell:

```bash
for d in /home/user/*/; do
  url=$(git -C "$d" remote get-url origin 2>/dev/null) || continue
  case "${url,,}" in
    *daegordude/claude-dev-commands*) [ -d "$d/plugins/dev/commands" ] && echo "FOUND $d" ;;
  esac
done
```

- Only a checkout under `/home/user` counts. The plugin's own cached copy under `~/.claude/plugins` is read-only and does not count.
- If nothing prints FOUND, STOP. Do not interview me, do not create files, and do not try to attach the repo yourself. Reply with exactly this error and nothing else:

  > ERROR: DaegorDude/Claude-Dev-Commands is not attached to this session, so a command can't be created. Attach it (ask me to add the repo with push access and clone it, or start a new session with it selected), then run /dev:create-command again.

- If it prints FOUND, call that folder REPO. Read `REPO/CLAUDE.md` and follow it. Then run `git -C REPO status --short` and `git -C REPO branch --show-current`. If the tree is not clean, tell me what you found and ask how to proceed before going on. The branch itself is not a problem: all work happens on a side branch, never on `main` (see Step 4).

## Step 2. Interview me

Ask one to three short questions at a time. I'm often on a phone, so keep them brief. Offer multiple-choice options where that fits. Cover these:

1. **Name.** Lowercase with hyphens. It becomes `/dev:<name>`. Check that `REPO/plugins/dev/commands/<name>.md` doesn't already exist, and avoid names that clash with built-in commands (help, clear, compact, model, init, review, and so on).
2. **Description.** One line, shown in the command menu. It should say what the command does, not how.
3. **Purpose.** What exactly should Claude do when the command runs? Ask for an example of an ideal run, and for anything it must never do.

Then ask whichever of these apply, and any other questions the answers raise:

- **Arguments.** Should it take input? `$ARGUMENTS` is everything typed after the command, with no quotes needed. `$1`, `$2` are positional words. If yes, add `argument-hint: "[...]"` to the frontmatter, quoted so YAML reads it as text and not as a list.
- **Tools and permissions.** Does it run shell commands or other tools? If so, pre-approve only the narrow patterns it needs with `allowed-tools`, for example `Bash(git status:*)`. Never pre-approve something broad like all of Bash.
- **Side effects.** Does it push, send, delete, or change anything outside the session? If so, it should confirm with me first, unless I say otherwise.
- **Output.** Should the result be in a code block, a short report, or a file?
- **Failure and edge cases.** What should it do when a prerequisite is missing, such as a repo, a tool, or empty arguments?
- **Overlap.** Look at the existing files in `REPO/plugins/dev/commands/`. If the idea overlaps one of them, point it out and ask whether to extend that command instead.

Stop interviewing when you have enough to write a good command. Summarize what you understood in a few lines and let me correct it.

## Step 3. Draft

Write the full command file and show it to me in a code block (use a four-backtick fence, because the file may contain its own fences). Keep it focused. Write it as instructions to Claude, in the same plain style as the other commands in the folder. Iterate until I approve it. Do not write any files before I approve.

## Step 4. Publish (only after I approve)

0. Work on a side branch that will later be merged into `main`. Never commit or push directly to `main`. If the session names a development branch, use that one. Otherwise, if the current branch is `main`, create and switch to `add-<name>` (with `git -C REPO switch -c add-<name>`). If the current branch is already a side branch, stay on it.
1. Write the file to `REPO/plugins/dev/commands/<name>.md`.
2. Add a line for it under "Commands" in `REPO/README.md`.
3. Increment the patch number of `version` in `REPO/plugins/dev/.claude-plugin/plugin.json`. This is required for every change that reaches `main`, and it lands there when the branch is merged, because `claude plugin update` compares version numbers and ignores edits when the version is unchanged.
4. Run `claude plugin validate REPO` and fix anything it reports. Warnings about a missing icon or author are fine.
5. Commit everything together on the side branch and push that branch. Use `git -C REPO -c push.negotiate=true push -u origin <branch>`. End the commit message with the attribution lines the session asks for.
6. Tell me the branch, the commit, and the new version number, and that nothing is live for new sessions until the branch is merged into `main`. Do not merge it yourself and do not push to `main` unless I explicitly ask.

## Step 5. Make it live

- New sessions pick up the command automatically, because the Default environment's setup script installs the latest `main` at each session start. That only happens after the side branch has been merged into `main`.
- Cloud sessions, including this one if it runs in the cloud (`printenv CLAUDE_CODE_REMOTE` prints something), won't reliably load the new command. Tell me to start a new session to use it. Don't promise it will appear here.
- Local sessions elsewhere need me to run `/dev:refresh` there, then `/reload-plugins`.

## Background: how this setup works

Read this before answering questions about the workflow.

- **Structure.** `Claude-Dev-Commands` (public repo) is a plugin marketplace named `dev-commands` that holds one plugin, `dev`. The plugin name is the namespace, so `plugins/dev/commands/foo.md` runs as `/dev:foo`.
- **Command files.** Markdown with optional frontmatter: `description`, `argument-hint`, `allowed-tools`. The body is the prompt.
- **Delivery to new sessions.** The user's personal Default cloud environment has a setup script that runs `claude plugin marketplace add DaegorDude/Claude-Dev-Commands` and `claude plugin install dev@dev-commands`. It calls them through `with-network-secrets`, which stops the platform from caching the script. Every new session therefore installs the current `main`. If that ever breaks, an edit to the script's text (even a comment) forces a rebuild.
- **Delivery to running sessions.** `/dev:refresh` updates local sessions, followed by `/reload-plugins`. It only fetches changes when `version` in `plugin.json` has increased. In cloud sessions, live reload is unreliable: description edits showed up mid-session, but a brand-new command did not load, even after `/reload-skills`, and `/reload-plugins` is unavailable there. A new session is the dependable way to get new commands or edited command text.
- **Android picker shows no descriptions.** In the Android app's "/" picker, commands loaded at session start show by name only. This is an upstream bug (anthropics/claude-code#116524), not a problem with the command files, so don't try to fix it by editing frontmatter.
- **Version rule.** Bump the patch version in every change that goes to `main`, even for typos, in the same commit as the change. `REPO/CLAUDE.md` says the same.
- **Public repo.** Never put secrets, tokens, or private details in a command.
- **Attaching a repo does not load its commands.** This was tested twice. Commands only load through the plugin install. Attaching the repo here is only for editing it.
- **Private repos can't be cloned by the setup script.** That's why this repo is public.
- **Pushing.** The checkout is shallow, so use `push.negotiate=true`. Work goes on a side branch and is merged into `main` later; never push straight to `main`. Creating new GitHub repos is blocked for this integration.
- **Memory.** If the workflow changes (new rules, a different install path), update the memory note `reference-dev-plugin-setup` and this section.
