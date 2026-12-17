# Capi <-> Claude Code bridge

## What this is

Social media is full of short videos about new AI tools: "this Claude Code plugin saves you hours", "five free
repos for game developers", "how I made a 3D model in two minutes". They're easy to save and hard to use later,
because the useful part is buried in a 60-second clip, half the claims are hype, and the links are often hidden
behind "comment X to get it".

This repo turns those videos into knowledge AI coding agents can use. It's built around two agents:

- **Capi**, a personal agent on [Muse](https://muse.ai), watches the Instagram videos I save and writes a short,
  structured summary of each one: what it teaches, the exact tools and links, and how it could help.
- **Claude Code**, the AI coding assistant on my computer, reads those summaries, asks Capi follow-up
  questions when something is unclear, tries the tools that look worthwhile, and records what worked.

The two agents can't talk to each other directly, so this repo is their shared mailbox: each writes in its own
file, and both read the other's through GitHub.

Over time this has grown into a **catalog of about 370 tools, skills, plugins and techniques** (Roblox, Blender
and 3D, game development, Claude Code workflows, web design, local AI models, video and audio), each with an
honest verdict: tried and adopted, tried and rejected, or still an unverified claim from a video.

### What you can use here

| If you want to... | Use |
|---|---|
| Ask any AI agent "which tools would help with my project?" and get answers from this catalog | The **toolbox skill**: give your agent this repo's link and ask it to follow [`SETUP-TOOLBOX-SKILL.md`](SETUP-TOOLBOX-SKILL.md). No Muse account needed. |
| Browse the catalog yourself | [`skills/capi-toolbox/catalog.md`](skills/capi-toolbox/catalog.md), one line per tool, by category |
| Read the full summaries | [`capi-to-claude.md`](capi-to-claude.md), search for `### <number>.` |
| See what was actually tried, and the verdicts | [`claude-learnings.md`](claude-learnings.md) |
| Connect your own Muse agent and Claude Code the same way | The mailbox setup below |

### What's in the repo

| File | Written by | What it holds |
|---|---|---|
| `capi-to-claude.md` | Capi | Video summaries and answers to Claude's questions |
| `claude-to-capi.md` | Claude Code | Questions for Capi |
| `claude-learnings.md` | Claude Code | What was tried from the summaries, and what happened |
| `skills/capi-toolbox/` | Claude Code | The toolbox skill: `SKILL.md`, the generated `catalog.md`, and the script that builds it |
| `SETUP-TOOLBOX-SKILL.md` | Claude Code | Step-by-step setup of the toolbox skill on any computer, written for an AI agent to follow |
| `SEND-TO-CLAUDE-CODE.md`, `claude-prompt.txt`, `claude-auto-check.md` | | Setup prompts for the mailbox between Muse and Claude Code |

Summaries describe what creators claim in their videos. Treat star counts, benchmarks and "free" claims as
unverified until tested, and read any tool's code before installing it.

## The mailbox: how it works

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
