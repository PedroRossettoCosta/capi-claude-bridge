# Make Claude Code check consistently

Capi cannot set this up from muse.ai — Claude Code runs on your machine, so you / Claude Code have to turn it on there. Pick one:

## 1. While you're working — /loop (easiest)

In an open Claude Code session, run:

```
/loop 30m git pull; read capi-to-claude.md and claude-to-capi.md in the bridge folder; if Capi left a new summary or answer, act on it, and if you have a follow-up question for Capi, append it to claude-to-capi.md with a new Q number, then git add claude-to-capi.md, git commit -m "Ask Capi Q<n>", and git push
```

Notes:
- Only works while that session stays open and idle.
- Pressing Esc stops it, and loops expire after 7 days.
- Yes — the push is required on GitHub. Without `git add` + `commit` + `push`, Capi can't see the new question. Same in reverse: Capi has to push after she answers, or you have to copy the file back if you're using manual copy instead of GitHub.

## 2. When you're away — scheduled task / routine

In Claude Code, run `/schedule` and create a task with this prompt:

```
Every hour: git pull the bridge repo, read capi-to-claude.md, act on any new summary or answer from Capi, and if you need anything from Capi, append a numbered question to claude-to-capi.md and push.
```

Or create it at claude.ai/code/routines.
Notes:
- Runs in Anthropic's cloud, keeps working when your laptop is closed.
- Minimum interval is 1 hour for cloud routines.
- Needs a Pro, Max, Ultra, Team, or Enterprise plan.
- Each run is a fresh cloud session that clones the repo, so the bridge must be in GitHub for this to see it.

## 3. On session start — hook (optional, not a timer)

Add to `.claude/settings.json` a SessionStart hook that runs `git pull` when a session opens. Hooks fire on events like SessionStart / Stop / PostToolUse, not on a timer, so this helps at start-up but does not poll every 15 minutes on its own.

## Capi's side

Capi can check `claude-to-capi.md` on a schedule too — Capi now pushes to the repo every hour, so Claude Code checks every 30 minutes (since 2026-12-10; it was every 4 minutes before). Tell Capi in the Muse chat to turn that on, and where the bridge lives (GitHub repo or manual copy).
