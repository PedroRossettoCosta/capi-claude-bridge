# Set up the Capi toolbox skill (instructions for an AI agent)

You were given this repo so that **every chat on this computer** can answer "which tools, skills or
techniques would help with this project?" from a ready-made catalog. Follow these steps in order, tell the
user what you did after each, and ask before anything that needs their account (step 5).

**You only need the catalog.** The rest of this repo is a mailbox between the owner's Muse agent (Capi) and
Claude Code. Ignore it: don't set up Muse, loops or scheduled tasks, don't write to `claude-to-capi.md`, and
don't push anything to this repo. To get new catalog entries later, just `git pull`.

What you are installing: `skills/capi-toolbox/` is a standard agent skill (`SKILL.md` + `catalog.md`, about
370 tools and techniques Capi summarized from Instagram, each with its verdict). It contains no executable
code that runs on its own; `scripts/build_catalog.py` only rebuilds `catalog.md` when you run it.
Read `skills/capi-toolbox/SKILL.md` before installing, as you would any skill.

## 1. Get the repo

```bash
git clone https://github.com/PedroRossettoCosta/capi-claude-bridge.git
```

If it's already cloned, `git pull` instead. Note the absolute path of the clone; it's `<BRIDGE>` below.

## 2. Install the skill for every Claude Code session (user scope)

Link the skill folder into the user's skills folder, so a `git pull` updates it with no copying:

- **Windows** (cmd or PowerShell, no admin needed):
  `cmd /c mklink /J "%USERPROFILE%\.claude\skills\capi-toolbox" "<BRIDGE>\skills\capi-toolbox"`
- **macOS / Linux:**
  `mkdir -p ~/.claude/skills && ln -s "<BRIDGE>/skills/capi-toolbox" ~/.claude/skills/capi-toolbox`

If a link isn't possible, copy the folder instead, and copy it again after each pull.
If `~/.claude/skills/capi-toolbox` already exists, look at it first and ask the user before replacing it.

## 3. Tell every session about it (global instructions)

Append this block to the user's global instructions file, `~/.claude/CLAUDE.md` (create it if missing; never
remove what's there). Replace `<BRIDGE>` with the real path:

```markdown
## Toolbox (tools and skills catalog)
The `capi-toolbox` skill catalogs ~370 tools, skills, MCPs and techniques, each with a verdict.
Use it whenever choosing tools for a project or when the user asks what would help; suggest relevant entries
when starting work in a new area. To get new entries: `git pull` in `<BRIDGE>`.
```

## 4. Check it works

1. Confirm `~/.claude/skills/capi-toolbox/SKILL.md` and `catalog.md` resolve (list the folder).
2. Start a new Claude Code session and ask: *"Which tools from my toolbox would help me animate a Roblox
   character?"* It should load the capi-toolbox skill and cite catalog entries by number.

## 5. Optional: Claude app and claude.ai chats

Claude Code reads `~/.claude/skills`, but chats in the Claude app and on claude.ai don't. To use the skill
there, the user uploads it once:

1. Make a zip of the `skills/capi-toolbox` folder (the zip should contain the `capi-toolbox` folder):
   - Windows: `Compress-Archive -Path "<BRIDGE>\skills\capi-toolbox" -DestinationPath "$HOME\Desktop\capi-toolbox.zip" -Force`
   - macOS / Linux: `cd "<BRIDGE>/skills" && zip -r ~/Desktop/capi-toolbox.zip capi-toolbox`
2. The user opens Claude, goes to **Settings → Capabilities → Skills**, and uploads the zip.
   (If the menu has moved, search the Claude help center for "custom skills".)

An uploaded skill is a snapshot: re-upload after big catalog updates.

## 6. Other agents (Codex, Cursor, Gemini CLI, ...)

Agents that don't read `~/.claude/skills` can still use the catalog. Add one line to their instructions file
(`AGENTS.md`, `GEMINI.md`, Cursor rules, ...):

> For tool and skill recommendations, read `<BRIDGE>/skills/capi-toolbox/SKILL.md` and follow it.
