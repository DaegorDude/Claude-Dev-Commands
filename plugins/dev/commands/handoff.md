---
description: Reach a graceful stopping point, then write a paste-ready summary for a new session
---

If you're mid-task, bring it to a clean stopping point first.

Before writing the summary, find out which repositories are attached to this session. Run:

```bash
for d in /home/user/*/; do
  url=$(git -C "$d" remote get-url origin 2>/dev/null) || continue
  echo "$url | branch: $(git -C "$d" branch --show-current) | $d"
done
```

If you have a tool that lists this session's repositories, trust it over this check. Then decide which of those repositories the continuing work actually needs.

Now write a self-contained summary of this session that I can paste into a new session so it can pick up where we left off. Format your reply like this:

1. **Preamble, one or two short lines before the code block.** List the attached repositories (owner/name) and say which ones the new session needs, so I remember to attach them when I start it, for example: "Attach before pasting: owner/a (needed), owner/b (needed). Not needed: owner/c." Also remind me to pick the right environment. If no repository is attached or needed, say so.
2. **The summary itself, entirely inside a single fenced code block** so it is easy to copy. If the summary contains code fences, wrap it in a longer fence (four backticks).
3. **Inside the code block, a "REPOS NEEDED" section** that lists only the repositories the work actually needs, each with owner/name, branch, and its role. Add one line telling the new session to confirm these repositories are attached before doing any work, and if one is missing, to stop and tell me instead of working somewhere else. Leave the section out if no repository is needed.

Keep any other commentary outside the block to a minimum.
