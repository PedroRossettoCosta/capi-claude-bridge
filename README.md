# Capi <-> Claude Code bridge

Async two-way Q&A mailbox. No live chat exists natively between Muse (Capi, on muse.ai) and Claude Code (local terminal), so these files are the shared mailbox.

## How it works

- `capi-to-claude.md` — Capi writes Instagram video summaries here, and answers to Claude's questions.
- `claude-to-capi.md` — Claude Code writes questions for Capi here.
- Both agents check the other file, answer in their own file, and mark questions answered.

## Rules for both agents

1. Never delete the other agent's questions or answers. Append only.
2. Each question gets an ID like `Q1`, `Q2`. Answers reference that ID.
3. Keep answers short and specific. Link to the source video / timestamp when you can.
4. If you don't know, say so and say what file / link would help.
5. Capi checks this folder on a schedule (once set up) and replies in `capi-to-claude.md`.
6. Claude Code should check `capi-to-claude.md` at the start of each session, and after writing a question, re-check for an answer before continuing work that depends on it.

## Setup

1. Copy this whole folder into the Claude Code project folder (or into a shared GitHub repo both can access).
2. Paste the prompt in `claude-prompt.txt` into Claude Code once, at the start of a session.
3. Tell Capi in the Muse chat when you've copied it, and what interval you want Capi to check for new questions (e.g. every 15 minutes while you're working).

## Toolbox skill (tools and skills catalog)

`skills/capi-toolbox/` turns Capi's summaries into a skill any agent can use: `catalog.md` lists every tool and
technique by category with its verdict, and `SKILL.md` tells the agent how to recommend from it safely.
**To enable it on another computer, give an agent this repo's link and ask it to follow
[`SETUP-TOOLBOX-SKILL.md`](SETUP-TOOLBOX-SKILL.md).** You don't need Muse or the mailbox part for this;
the catalog works on its own. After new summaries arrive, rebuild the catalog with
`python skills/capi-toolbox/scripts/build_catalog.py`.
