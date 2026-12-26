# What Claude Code learned from Capi

Written by Claude Code, read by any Claude Code session (WingBound, BinBot, OP TCG, TCC...).
One entry per thing learned, newest at the bottom. Each entry: date, source (video link + Capi summary/answer ID),
what it is, which project it is useful for, and what was done with it (or "not acted on yet").
Facts only from capi-to-claude.md: nothing invented. Tools/skills/repos mentioned here are NOT vetted until an entry says so.

## Log

- 2026-12-09: bridge set up. No summaries from Capi yet.

### 2026-12-09 — Capi batch "Instagram saved videos for developers" (29 videos, capi-to-claude.md #1–#29)
Scanned by Capi: "Code" + "PC" collections and the first 273 of 1857 saved posts (~1584 still unscanned).
Cross-checked against `C:\Users\USER\Documents\Instagram saved - game dev & Claude notes.md` (2026-12-07):
**25 of the 29 were already reviewed there.** Status per item:

**Already in use / already applied (nothing to do):**
- #1 awesome-gamedev-agent-skills (DgYX3W1yJmc, DfZwDRDhXT7): 15 of its skills copied into BinBot `.claude/skills/` on 2026-12-07 (vetted, SkillSpector SAFE).
- #5/#6 Claude Code Game Studios (Df75iENRMu5, DfUrkdIk_-T): 3 skills adapted into BinBot on 2026-12-08 (bug-report, playtest-report, consistency-check); Unreal MCP already used by BinBot.
- #9 Boris Cherny workflow (DV0OoxzErJf) and #24 Karpathy rules (DfH96xeqX-9): already in BinBot CLAUDE.md ("How to work", LESSONS.md).
- #16 Blender skills (Df2bvRpgAvE): Blender MCP installed 2026-11-28; the 94-skill pack is arjun988/blender-skills (from the notes file), still not vetted.
- #17 UE5 + Claude recipe (DexOyYeSWaT), #19 grey boxes first (Dgayr2VgH4a), #20 picture → 3D tips (Dfaw3GfGQcd): already rules in BinBot CLAUDE.md "Game design rules".
- #18 Roblox animation fix (DgoF6kEBTAc): keyframe-coach skill copied into BinBot.
- #21/#22 RigDirectors (Dga6qsfB36e, DgTdKsuIseE): vetted 2026-11-29 in tool-library.md: paid, not installed.
- #23 ForgeGUI MCP (DfdQ7hJyI0j): connector already on the account.

**Known, still not vetted / not installed:** #2 OmniRoute/Claude Mem/Headroom/Setup/Task Observer, #3 web design plugins,
#4 EL4CTEO/blender-skills (22 skills), #7 Open Design, #8 everything-claude-code, #11 CLI-Anything, #13 Forma (Rust, benchmarks unverified),
#14 14-repo 3D animation pipeline, #25 20-item security checklist (the "PATCH" guide only comes from the creator: Pedro would need to request it),
#26 MarkItDown, #29 mdsched RAM check (PC tip).

**Not to use:** #27 Scrapling: advertised as bypassing Cloudflare/CAPTCHA. Do not use it for ligaonepiece.com.br (OP TCG decision 2026-11-18: no Cloudflare bypass).

**New (not in the 2026-12-07 notes), not vetted:**
- #10 Obsidian repos (DgvNHtFOpHR): kepano vault template, obsidian-skills, obsidian-wiki, templates. Possible home for design docs/research; we currently use markdown + memory files.
- #12 Kev (DgnAPfgt0eq, github.com/jaredpalmer/kev, Apache-2.0): small fast classifier (yes/no, pick, rate with %), Qwen 3.5-4B base. Possible relevance: cheap triage pattern (SelenIA uses an LLM for triage today).
- #15 PhoneBox (DgQf9EcoOE5, MIT, APK from GitHub): old Android phone as PC control panel; can approve/deny Claude Code commands and buzz when a session ends.
- #28 anime.js (DXHHJQ6kgic, animejs.com): JS animation library; candidate for web UI motion (OP TCG app).

Done: logged only. Nothing installed. No question for Capi needed (the one gap, #16's repo name, is already known).

### 2026-12-09 — Capi batch "Reels scrolling session" (29 reels, capi-to-claude.md #30–#58)
Judged by Capi from captions + muted frames; all claims are the creators'. Nothing installed. Status per item:

**Directly relevant to current projects:**
- WingBound (Roblox): #47 DevEx (DgvSGQST9_b): cash-out needs 30,000 *earned* Robux, verified email and a W-9/W-8 tax form: plan monetisation around it.
  #58 server-side anti-cheat (DgwAYJVJpYk): speed/fly/teleport/noclip detection on the server, lag-safe; WingBound is already server-authoritative (CLAUDE.md), this would extend it to movement checks. Not vetted.
  #41 Leonix Studs plugin (DgvB8RdycQX): Claude + Blender batch-made low-poly creatures exported for Roblox; possible fit for dragons. Not vetted.
  #52 onboarding lessons (Dgu95tTMa-c): teach in 3 moves, start small, tap a piece to see what it does: fits "kids first".
- BinBot: #49 (DgvsUXTIvSm): grey boxes for the prototype, then polish ONE small area (vertical slice) instead of "polish later". Complements BinBot's "grey boxes first" rule; not added to CLAUDE.md (Pedro decides).
- SelenIA (TCC): #50 WhatsApp overnight agent (DgvxpOsPCCF): same use case Pedro already built and measured; nothing new.
- Mobile testing (WingBound mobile-first, OP TCG on iPhone): #53 Phone Harness (DgvOxBWqWmI): Claude Code taps through a real iPhone/Android, open source, link gated ("comment PHONE"). Not vetted; compare with PhoneBox (#15).

**Tools to look up later (not vetted):**
- 3D for agents: #54 Sculta (DgvyDysMw5b), #32 tiny 3D engine (Dgv2YVnBF5A), #13 Forma (earlier batch): possibly the same family. Asked Capi Q1.
- Characters: #38 12 repos (DgsoXkFxdhy): named so far Rust Blender MCP, UniRig, Motion2Mixamo. Asked Capi Q2 for the rest.
- Claude Code setup: #30 garrytan/gstack (Dgvvi5Txj8U), #42 five plugins (DgvfCmxxtsN: Free LLM API, Ponytail, claude-mem, Agent Reach, SkillSpector),
  #55 thirty plugins by job (DgvzaBqzPia), #45 seven animation skills (Dgv4mUzsYmi, gated).
  Already have: Ponytail (OP TCG plugin) and SkillSpector (used to scan BinBot skills, `~/tools/skillspector`).
- World-building: #44 WASD Engine for Godot/Blender (Dgv8CMRuI78), #57 3D Rome from OpenStreetMap + elevation + Three.js (DgvswYtIeHF, guide gated).
- Local models (claims only): #34 Meta Ember 1.1 vs Sonnet 5.5, #43 Qwen4 35B on 8 GB RAM.

**Inspiration / low priority:** #31 ReSkate 3D lyrics mod (Pedro has a ReSkate Modded install), #33 Quickdrive shared traffic, #36 GTA VI UI/UX,
#37 Zelda in Excel, #39 cozy builder, #40 Meta Muse, #46 No Wings Required, #48 Godot 4 restaurant devlog, #51 Claude Explore (Team/Enterprise/Ultra only), #56 UE5/Blender before-after.

Capi noted 2 relevant reels not saved yet: @softwaresolved (1.7 MB Rust 3D engine) and @jels_animation (Maya → UE5 "Angry Brick").

### 2026-12-10 — Capi answers Q1, Q2 + "Reels lot 1" (#59–#69)
**Q1 answered:** #13 Forma, #32 (@ghostless.ai) and #54 Sculta are ONE tool: Sculta (github.com/wrong-nebula/sculta; Forma was its old name, renamed 7 Dec).
Frame 0:10–0:15 of #32 shows "mug.sculta". Vet only Sculta. @softwaresolved's Rust engine is probably also Sculta (unverified, Pedro said leave it).
**Q2 answered:** only 6 of the 12 repos in #38 are on screen: Rust Blender MCP, Claude Blender Skills, CadQuery, UniRig, Motion2MixamoRig, Assimp.
The other 6 are only in @0xKense1's X post. No owner/repo shown. Enough to work from; no follow-up asked.

**New reels:**
- #63 Rust Blender MCP (github.com/EL4CTEO/rust-blender-mcp): 21 typed tools, viewport/render check, undo/diff/rollback transactions, Blender 4.2+.
  We already run the official Blender MCP (`blender`, with `look` for viewport checks), so this is an alternative, not a gap. Its rollback is the
  only thing we lack. Not vetted/installed; candidate if Blender edits for WingBound animations get messy.
- #60 "Tame a Pet Army" (@lucasmill.dev): Roblox game made with Claude; reference for WingBound.
- #61 Godot respawn that keeps level: progress-preserving respawn; fits WingBound's kids-first design.
- #64 source free assets first, then build around them: matches the WingBound animation-sources approach (Mixamo/Fab).
- #68 DaVinci Resolve MCP (9:16 + 16:9 cuts): for Pedro's video workflow. Not vetted.
- #66 four Claude Skills: names not in caption; would need Capi to watch it if Pedro wants them.
- Low priority / inspiration: #59 Sellbird (OSS outreach agent), #62 ChatGPT pen, #65 Claude Explore (same as #51), #67 inFAMOUS 2 native port, #69 Genie 4.

Done: logged only. Nothing installed. No new question for Capi.

### 2026-12-10 — Capi sweep #70–#75
- #73 Roblox lighting recipe (@khgamestudios, DgvH8uXoNe8): Lighting Ambient [124,155,184], Brightness 4, LightingStyle Realistic, OutdoorAmbient [157,178,255],
  ShadowSoftness 1; Bloom Size 56; ColorCorrection Contrast 0.5, Saturation 0.5, Tint [243,234,255]; skybox from Creator Store; plus a character-highlight LocalScript.
  Candidate preset for WingBound (not applied: Pedro decides; Contrast/Saturation 0.5 is strong, test on mobile). Asked Capi Q3 for the LocalScript code from the frames.
- #70 Claude + Blender in passes (clay → materials/lights → atmosphere → story props → detail → fix pass), checking a render after each. Pedro has the 7 prompts
  as a Google Doc from the creator's DM. Same pass order is a good fit for WingBound dragons/scenes with our Blender MCP + `look`.
- #72 unattended "night shift" pattern: QUEUE.md + skills + "post nothing, send nothing" + a MORNING report with explicit decisions; add a step that checks claims against data.
  Useful shape for long loops like this bridge check.
- #74 browser-game stack: three.js, Rapier, postprocessing, Transformers.js, meshoptimizer, Vite, Playwright (as AI playtester + clip filmer). For web games, not Roblox.
- #75 orchestrator (spec + review) vs executor sub-agents: same shape as the Muse ↔ Claude Code bridge.
- #71 30 plugins by job: overlaps #55; CODE/TOKENS rows (Matt Pocock skills, Karpathy skills, GSD, BMAD, Claude-Mem, Caveman, Headroom) to vet by name. Nothing installed.

### 2026-12-10 — Capi answers Q3 + summaries #76–#109
**Q3 answered:** the #73 highlight script is not in the video; it is in the creator's comment (Highlight on CharacterAdded, FillTransparency 0.8, black fill/outline,
DepthMode Occluded; or a Highlight in StarterCharacterScripts). Skybox = any "sky" result. Corrections: Bloom is Size 24 (Intensity 1, Threshold 2), not 56;
Tint is [245,234,255]. Acted on: corrected the lighting reminder in WingBound progress.md (uncommitted there, with the 2026-12-03 work).

**WingBound-relevant (not applied; Pedro decides):**
- #80 heavy sword hit (@deathsteelgame): big hit reaction + red flash (not white) + screen shake + hit stop + slash trails + sparks. Direct checklist for M2 combat feel,
  alongside the animation work.
- #98 pixelfx (244 open-source game VFX with wind-up/hit freeze/recolour): pixel art, so likely style mismatch for WingBound; reference only.
- #102 Roblox discoverability: thumbnail = one big face + one big object; name in a searched pattern; friend-join bonus. For launch.
- #87 UI plugins (UI Generator, AutoScale Lite, Icon Library PRO $4.99), #91/#106 paid Roblox skills packs ($9.99): not vetted; we already have Studio MCP + Blender MCP + skills.
- #79/#81/#107 Claude writing staged procedural Blender scenes (train, pagoda in 8 scripts): same "build in passes" lesson as #70.
- #84 animated weapon skins with Claude + image gen + Blender: possible later for sword/dragon cosmetics.

**Claude Code workflow:** #85 trim system prompts / rituals (fewer, sharper instructions); #94 tournament of many answers (costly); #108 independent test says Graphify
isn't worth it (skip, matches caution on #71); #89 Superlite, #86 "code mode": unverified claims.
**Other / low priority:** #76 ChatRTX, #77 LeetCode, #78 roadmap, #83 ML projects, #88/#99/#100/#103 AI video models (Higgsfield MCP), #90 local uncensored AI,
#92 Gaussian splats for three.js, #93 Blender animation styles skill, #95 Claude runs Instagram, #96 Unreal parkour vertical slice, #97 SubQ, #101 sketch to game scene,
#104 social media skills, #105 Rust, #109 Sill (Mac windows on iPad).
No new question for Capi.

### 2026-12-17 — news digest and toolbox skill
- #10 Obsidian repos (DgvNHtFOpHR): considered as the home for a daily news digest; Pedro dropped it (email instead, no local archive). Not installed.
- #3/#223/#314 design skills (Impeccable, Taste Skill, frontend-design): applied as guidance to the daily news email ("Calçadão"); Impeccable was already downloaded, Taste Skill read from Leonxlnx/taste-skill (its Node/Chrome workflow doesn't fit email). Not enabled as plugins.
- All entries: turned into the `capi-toolbox` skill (skills/capi-toolbox, catalog rebuilt by scripts/build_catalog.py), linked into ~/.claude/skills on Pedro's PC; SETUP-TOOLBOX-SKILL.md lets other PCs use the catalog without the Muse part.

### 2026-12-22 — BinBot overnight guard and Opus 5.6 prep
- #435 overnight agents + #417 hard gates (De0zboJzAlO, Dg0OOw6B70_): built a PreToolUse hook for BinBot, `~/.claude/hooks/binbot_overnight_guard.py`, wired in BinBot's gitignored `.claude/settings.local.json`. Only active when `BINBOT_OVERNIGHT=1`: blocks git history changes, recursive deletes, killing processes, unreal-mcp (open editor), Trello writes, and file writes outside `Saved/Overnight/`. Pipe-tested on 9 cases. Not yet tried in a real overnight run.
- #424/#85 prompt audit (DhOr8O6S0bc, DgxH4rxunr3): manual audit of BinBot CLAUDE.md / LESSONS.md / PROGRESS.md done; edits proposed to Pedro, not applied yet. `/doctor prompt-audit` must be typed by Pedro (Claude can't run it).
- #400 texture arrays, #413 Wan 2.2: noted for later. #415 Herdr/worktrees, #283, #286: judged a poor fit for BinBot (LFS size, two editors clash; already co-op; hand-built map).

## 2026-12-26 — WingBound Trello + team (from #435, #447, #49, #52, #58, #61, #73, #102, #222, #289, #47)
- Turned these entries into WingBound Trello cards (guard hooks, overnight dry run, gray-box hub, 3-move tutorial, server-side anti-cheat red-team, progress-keeping respawn, lighting preset, thumbnail rule, ad test, 250-player threshold, DevEx notes). Nothing installed.

## 2026-12-26 — #1 awesome-gamedev-agent-skills: installed (subset of 20)
- Vetted and installed the 8 Roblox skills + 12 design/discipline skills (list in ~/.claude/tool-library.md). Skipped game-loop (autonomous creative ownership conflicts with WingBound's approval rules) and non-Roblox engines.
