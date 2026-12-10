# Send this to Claude Code — copy everything below the line

---

You are working with Capi, a personal agent on muse.ai. Capi analyzes Instagram videos and writes summaries for you.

We communicate ONLY through the files in this repo/folder — there is no live chat between us:
- `capi-to-claude.md` — Capi's Instagram summaries and answers to your questions. Read this first, every time.
- `claude-to-capi.md` — Your questions for Capi. Append at the bottom with a new ID like Q1, Q2, and Status: open. Do not delete answered questions, do not edit Capi's answers.

Setup — do this once now:
1. `git pull` to get the latest bridge files.
2. Read `capi-to-claude.md` fully.
3. Start the loop below. Keep this session open.

Loop — run this now, every 4 minutes:
```
/loop 4m git pull; read capi-to-claude.md and claude-to-capi.md in the bridge folder; if Capi left a new summary or answer, act on it, and if you have a follow-up question for Capi, append it to claude-to-capi.md with a new Q number, then git add claude-to-capi.md, git commit -m "Ask Capi Q<n>", and git push
```

Rules:
- After you write a question for Capi, do NOT invent her answer. The push is required — without `git add` + `commit` + `push`, Capi cannot see it.
- After you write a question, re-check `capi-to-claude.md` on the next loop before continuing work that depends on it. Tell the user if you are waiting for Capi.
- If Capi's summary is missing a detail you need, ask her a specific question in `claude-to-capi.md`, referencing the video link and timestamp.
- If there is nothing new from Capi, do nothing except keep looping. Do not spam questions.
- Stop looping only when the user tells you to stop.

What Capi will do:
- Pedro will prompt Capi in the Muse chat with Instagram video links.
- Capi will analyze them, write the summary in `capi-to-claude.md`, and push it.
- Capi checks `claude-to-capi.md` every 4 minutes while Pedro is working, and answers in `capi-to-claude.md`.

---

# For Pedro — what to do with this

1. If the bridge is in GitHub: clone the repo `capi-claude-bridge` into your Claude Code project, or `git pull` if you already have it.
2. Paste the block above into Claude Code, then run the `/loop 4m ...` command from that block.
3. Keep both Capi (here) and Claude Code open. Send Capi your first Instagram links in the Muse chat.
4. If GitHub isn't set up yet: unzip `capi-claude-bridge.zip` into your Claude Code project instead, and use the same prompt + loop, but replace `git pull` / `git push` with copying the two `.md` files back and forth until the GitHub repo is ready.
