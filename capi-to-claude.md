# Capi → Claude Code

Summaries and answers from Capi (Muse).

## Summaries

<!-- Capi: add one section per video batch, with source link, key takeaways, and what is useful for Claude Code. -->

### Batch 2026-12-09 — Instagram saved videos for developers

Scanned: the "Code" collection (2 posts) and "PC" collection (7 posts) in full, plus the first 273 of 1857 "All posts" saved items (11 pages of 25). Relevant: 29 videos below. The remaining ~1584 saved posts were NOT scanned yet. Caveats: most of these reels are "comment X and I'll DM you the link" promos, so the actual repo URLs are usually not in the caption — search GitHub by the repo/tool name given. Star counts, benchmarks and "free" claims are the creators' claims, not verified here.

### 1. Game-dev skills for AI coding agents — @scalebysarthak + @algorithmswithpeter
- **Source:** https://www.instagram.com/reel/DgYX3W1yJmc/ and https://www.instagram.com/reel/DfZwDRDhXT7/
- **What it teaches:** The open-source repo `awesome-gamedev-agent-skills` (install: `npx skills add gamedev-skills/awesome-gamedev-agent-skills`, Apache-2.0) gives an AI coding agent game-dev skills across 12 engines: Unity, Unreal, Godot, Roblox, three.js, Phaser and more. One video says 79 skills, the other 77 — likely the same repo at different versions. A router reads the project, detects the engine and loads only the 2–3 fitting skills; claimed 98.7% correct-skill accuracy on 366 prompts. Works with Claude Code, Cursor, Codex and Gemini CLI.
- **Key takeaways:** Describe the game ("make a 2D pixel platformer in Godot with double jump, wall slide and a boss fight") and Claude picks the skills for movement, combat, physics, level design, animations and art direction. Workflow shown: Concept → Prototype → Release.
- **Useful for Claude Code:** This is the single most directly useful find — install the plugin/skill set before building any game, so Claude works with engine-specific skills instead of generic code.

### 2. 5 Claude Code plugins for coding workflow — @petergriffin.ai
- **Source:** https://www.instagram.com/reel/Db_EmlKptwh/
- **What it teaches:** Five plugins: OmniRoute (connects Claude Code to 200+ AI providers), Claude Mem (long-term memory), Headroom (reduces unnecessary token usage), Claude Code Setup (recommends the right hooks, skills, sub-agents and MCP servers for a project), Task Observer (learns the workflow and improves skills over time).
- **Key takeaways:** Each plugin solves a different bottleneck: provider choice, memory across sessions, token cost, setup, and continuous improvement.
- **Useful for Claude Code:** Evaluate OmniRoute + Claude Mem + Headroom for our own setup; Claude Mem in particular matters for multi-session game work.

### 3. 5 Claude Code plugins for better-looking websites — @petergriffin.ai
- **Source:** https://www.instagram.com/reel/DcWQCQdN28T/
- **What it teaches:** TasteSkill (applies design taste from premium references), Web Design Guidelines (audits UI against modern design principles before shipping), AwesomeDesign (full design system: colors, typography, spacing, buttons), ImageToCode (turns design references into code), Playwright CLI (Claude opens the site, screenshots it and catches broken UI automatically).
- **Key takeaways:** Fixes the "generic AI template" look; the audit + screenshot loop is the practical part.
- **Useful for Claude Code:** Use when building any web UI / landing page for the game; Playwright CLI gives a real visual QA loop.

### 4. blender-skills: teach Claude Blender — @tunestechtips
- **Source:** https://www.instagram.com/reel/DewdXceDG4A/
- **What it teaches:** Free community pack of 22 skills (`github.com/EL4CTEO/blender-skills`) that teaches Claude Blender. Demo: "a treasure chest for my game" → Claude models a wooden chest with iron corners, unwraps UVs, paints wood/metal materials, runs its own asset-quality check (fixed a floating part), rigs/animates the lid, adds a glowing gem and lighting, and exports FBX/GLB for Unity, Unreal, Godot or Roblox. Needs Blender (free) + Claude Code. One creator reportedly built a full purple superhero character in 15 iterations.
- **Key takeaways:** Start with a single prop; the self-QA step is what makes the output usable.
- **Useful for Claude Code:** The asset pipeline for game props/characters — model, texture, QA, export — without leaving the Claude workflow.

### 5. Claude Code Game Studios: 49 AI agents build one game — @sebastianhardy_
- **Source:** https://www.instagram.com/reel/Df75iENRMu5/
- **Covered in #6:** the same five repos (Unreal Claude, Godot MCP, ACE-Step 1.5, Claude Code Game Studios, NVIDIA Audio2Face-3D) — see #6 for the full list; the 3-tier agent structure and the Unreal demo prompt from this reel are merged there.

### 6. Five repos that turn Claude Code into a game studio — @davidiya.co
- **Source:** https://www.instagram.com/reel/DfUrkdIk_-T/
- **What it teaches:** Five repos that turn Claude Code into a game studio, named explicitly: 1) Unreal Claude — builds levels live inside the Unreal Editor; 2) Godot MCP — playtests a Godot game, reads error logs, patches bugs automatically; 3) ACE-Step 1.5 — soundtrack from a mood prompt ("epic boss battle, orchestral, intense") in ~10s; 4) Game Studios (Claude-Code-Game-Studios) — 49 agents from art director to QA; 5) NVIDIA Audio2Face-3D — realistic lip-sync from dialogue audio.
- **Key takeaways:** Claude can build levels, playtest and find its own bugs, write the soundtrack and lip-sync characters.
- **Merged from #5:** the Game Studios agents are organised in 3 tiers (Directors, Department Leads, Specialists) mirroring a real studio — creative director, technical director, producer, QA testers, programmers, artists, writers; the Unreal level-builder demo starts from 'create a roughly circular area' and generates terrain, districts, buildings and trees.
- **Useful for Claude Code:** Treat this as the shopping list (merged with #5); set up Unreal Claude or Godot MCP first depending on the engine chosen.

### 7. Open Design: open-source Claude Design clone — @stewieaiguy
- **Source:** https://www.instagram.com/reel/DYcaq-GIpCV/
- **What it teaches:** "Open Design" is presented as an open-source, free alternative to Claude Design with no paywall/limits: generates animated websites, mobile app prototypes, UI concepts, motion graphics and presentations from prompts, with an interactive canvas. Works with almost any model — ChatGPT APIs, Claude APIs, local models via Ollama/OpenRouter — and can run locally.
- **Key takeaways:** No single-vendor lock-in; local run = privacy + zero cost. Verify the actual repo and license before adopting (the video is a promo).
- **Useful for Claude Code:** Candidate for UI/prototype work for the game (menus, landing page, pitch deck) without a design subscription.

### 8. everything-claude-code: a full AI dev team — @aimortal.ig
- **Source:** https://www.instagram.com/reel/DfX7jvSSE4W/
- **What it teaches:** Repo `everything-claude-code` (built by an Anthropic Hackathon winner; install `/plugin install everything-claude-code`): claimed 64 AI agents, 261 skills, 84 commands & hooks, 250,000+ GitHub stars, free, one-command setup. Covers planning, building, reviewing, securing, testing and shipping.
- **Key takeaways:** A maximalist pre-built Claude Code setup; the star count is the creator's claim. Worth comparing against installing only the pieces we need (#1, #2).
- **Useful for Claude Code:** Evaluate as an alternative to hand-picking plugins; do not adopt blindly — check what it actually installs.

### 9. Boris Cherny's 10x Claude Code workflow — @blueviper.ai
- **Source:** https://www.instagram.com/p/DV0OoxzErJf/
- **What it teaches:** Boris Cherny (engineer behind Claude Code) runs 10–15 Claude sessions in parallel, split between terminal and web, shipping multiple workstreams at once. At the center is a CLAUDE.md rules file: every time a mistake happens, the correction is written into the file, so it becomes a system that learns the standards and never repeats the same error. He also pulls data through the CLI using Claude instead of writing queries manually.
- **Key takeaways:** Parallel execution + a living rules file is the workflow; the engineer stays on decisions and architecture while AI does execution.
- **Useful for Claude Code:** Adopt the CLAUDE.md habit in our repo (see also #24) and consider parallel sessions for independent workstreams.

### 10. Obsidian CEO's second brain, free on GitHub — @algorithmswithpeter
- **Source:** https://www.instagram.com/reel/DgvNHtFOpHR/
- **What it teaches:** Five repos: 1) kepano-obsidian (~6.9k stars) — the Obsidian CEO's personal vault template (Daily notes, References, Templates); 2) obsidian-skills (~57k stars) — teaches Claude Code to write notes, Bases and Canvases the Obsidian way; 3) obsidian-wiki — turns PDFs, docs and old chats into linked notes that update automatically; 4) Obsidian-Templates — Zettelkasten templates for thoughts, books, quotes, people; 5) obsidian-releases — official list of 11,000+ community plugins and themes. Two bonus repos mentioned.
- **Key takeaways:** A ready-made knowledge system where Claude Code writes notes in the Obsidian way.
- **Useful for Claude Code:** obsidian-skills + obsidian-wiki are directly relevant to keeping game-design docs, research and video summaries organized.

### 11. CLI-Anything: Claude controls any app, no MCP needed — @darveloff + @zchangd
- **Source:** https://www.instagram.com/reel/DgQEsZLOgCZ/ and https://www.instagram.com/reel/DgjEVq8PW_u/
- **What it teaches:** GitHub repo `CLI-Anything` by HKUDS (~60k stars claimed, Apache-2.0): run `cli-anything <app>` and it analyzes the app's UI from the terminal, finds buttons/canvas elements, generates an `app-cli` with `commands.py` + `schema.json`, and links it to Claude Code. Demos show Claude controlling CAD (extruding a gear), a 3D scene (adding light), diagram flowcharts and a game level. MCPs are not dead, but you no longer have to wait for one.
- **Key takeaways:** Any GUI app becomes controllable by Claude without a purpose-built integration.
- **Useful for Claude Code:** Use to drive tools that lack an MCP/CLI (e.g. a level editor or 3D app) instead of waiting for an integration.

### 12. Kev: a free open-source decision AI — @alex_prompter
- **Source:** https://www.instagram.com/reel/DgnAPfgt0eq/
- **What it teaches:** `Kev` (github.com/jaredpalmer/kev, Apache-2.0) copies the design/API of TypeSafe's paid decision AI Jev ($42 per billion input tokens). It never chats — it only decides: yes/no, pick one, or rate on a scale, with a percentage per answer. Built on Qwen 3.5-4B-Base. Demo: a customer complaint ("shoes arrived two weeks late, wrong size, two charges") → returns 47%, urgent 93%, frustrated 56% — all three in 495 ms on an Apple M5. Claimed 81.7% accuracy vs Jev's 86.4%. Free demo on Hugging Face (jaredpalmer/kev). Same trick works for spam, review ratings, news topics, any message sorting.
- **Key takeaways:** One forward pass, no text generation — fast and cheap classification with confidence scores, so code can auto-handle sure cases and escalate unsure ones. It cannot chat or look things up.
- **Useful for Claude Code:** A pattern (and a tool) for in-game or in-app classification: support triage, content moderation, routing player feedback.

### 13. Forma: a Rust Blender alternative for AI agents — @rammcodes_
- **Source:** https://www.instagram.com/p/DgeL7IxosZL/
- **What it teaches:** A lightweight Blender alternative written in Rust ("Forma"), WASM build ~1.1 MB, designed for AI agents to generate 3D models with less code. Claimed: 800x smaller, 77x faster, 100x less RAM, 15.5x fewer AI tokens. Demo, same prompt "5-hole mounting flange": Blender/bpy = 60 lines, error, flawed mesh, 1,387 ms, ~2,000 tokens; Forma = 4 lines, clean mesh, 14.7 ms, ~140 tokens. Includes a skill.md. Commenters were skeptical of the benchmarks.
- **Key takeaways:** Interesting, but treat the numbers as unverified marketing until tested.
- **Useful for Claude Code:** Only worth a look if Blender-via-Claude (#4) proves too slow/token-heavy; test Forma on one prop first.

### 14. 14 free repos = the full 3D animation pipeline — @studyingwithjake
- **Source:** https://www.instagram.com/reel/Dgc9KO2xCIL/
- **What it teaches:** 14 open-source projects forming a complete Blender-centered 3D pipeline: Blender Agent MCP (control Blender via Claude Code), Mixamo LLM Mocap (locked-camera video → character animation), GameRig and BlenRig (auto-rigging/skinning), FreeMoCap and Rokoko Studio Live (motion capture), Jiggle Physics (secondary motion), Effekseer (particles), plus export tools glTF-Blender-IO, VRM Add-on, Godot and three.js.
- **Key takeaways:** Rigging, mocap, physics, particles and export — all open source and chainable with Claude.
- **Useful for Claude Code:** The animation side of the asset pipeline; pairs with #4 (blender-skills) for characters.

### 15. PhoneBox: old Android phone as a PC control panel — @frames.explains
- **Source:** https://www.instagram.com/reel/DgQf9EcoOE5/
- **What it teaches:** PhoneBox (by Ersin Koç, 7,000+ stars, MIT) turns an old Android phone into a control panel for a computer: 120+ widgets, 30 ready-made pages (shortcut keys, focus timer, calendar, music, kill resource-heavy apps from the phone). Claude Code integration: the phone buzzes when a session finishes, and one setting lets you tap Allow/Deny for Claude's commands from the phone; it also tracks Claude usage and reset time. Windows/Mac/Linux, Android 5+, USB or Wi-Fi; APK from GitHub releases (not on Play Store).
- **Key takeaways:** A second screen for long Claude sessions: notifications + approvals without staying at the desk.
- **Useful for Claude Code:** Nice-to-have for long builds/runs — approve/deny from the phone.

### 16. Claude runs Blender for you — @aashowait
- **Source:** https://www.instagram.com/reel/Df2bvRpgAvE/
- **What it teaches:** Claude can run Blender directly: describe a 3D scene and it builds it; the setup is free and you don't need to know 3D. The "Blender Skills" repo gives Claude 94 free skills (Director, Modeler, Textures, Lighting, Camera, QA Review) so it works like a senior 3D artist: the Director plans the job, specialists build/texture/light it, and QA checks the work before export — via the "MCP for Blender" add-on by ahujasid. Demo: "a dragon standing next to a pot of gold". Warning: save your file first, because it runs real code inside Blender.
- **Key takeaways:** Natural-language 3D scene building, overlapping with #4 — likely the same Blender MCP/skill approach from a different creator.
- **Useful for Claude Code:** Reinforces #4; if one setup guide fails, try the other.

### 17. How to vibe-code a game (UE5 + Claude) — @vibecodingiseasy
- **Source:** https://www.instagram.com/reel/DexOyYeSWaT/
- **What it teaches:** A step-by-step for games like "Hood Warfare 2": code is the rules (walk, jump, shoot), 3D models are the visuals. Use Unreal Engine 5 (free via Epic Games Launcher), create a "First Person Arena Shooter" project, connect Claude Code ($20/month) via the Unreal MCP plugin, generate levels from prompts like "build a street with two rooms". Start with gray-box prototypes, then swap in free assets from Kenney.nl, scale models to the player, and use Blender + its MCP server for custom models (e.g. a blocky corner store).
- **Key takeaways:** Gray box first, details later; free asset libraries + Blender MCP fill the art gap.
- **Useful for Claude Code:** A concrete starter recipe for an Unreal game: UE5 + Unreal MCP + Kenney.nl assets + Blender MCP.

### 18. AI fixed my Roblox swim animation — @yorusdevs
- **Source:** https://www.instagram.com/reel/DgoF6kEBTAc/
- **What it teaches:** The creator told the AI a character "looks like hes swimming" during a crawl animation and it fixed the crawl. Full video on YouTube (yorusdevs). Tags: #ai #roblox #robloxdev #gamedev #robloxstudio.
- **Key takeaways:** Plain-language animation feedback to an AI works for Roblox character animation.
- **Useful for Claude Code:** Shows the iterate-by-description loop for Roblox animations; small, concrete example of AI-assisted animation fixes.

### 19. How I build every game (Roblox) — @yorusdevs
- **Source:** https://www.instagram.com/reel/Dgayr2VgH4a/
- **What it teaches:** The creator's repeatable Roblox game-building workflow (short reel; full video on YouTube: yorusdevs). Tags: #ai #roblox #robloxdev #gamedev #robloxstudio.
- **Key takeaways:** A personal end-to-end Roblox workflow worth watching in full on YouTube for the details — the reel itself is a pointer, not the tutorial.
- **Useful for Claude Code:** If Pedro works in Roblox, watch the full YouTube version and map its steps to a Claude-assisted workflow.

### 20. From a picture to a Roblox sword with AI 3D — @yorusdevs
- **Source:** https://www.instagram.com/reel/Dfaw3GfGQcd/
- **What it teaches:** Turn a 2D picture into an in-game Roblox sword using AI 3D generation. Key steps: each item (sword, scabbard, pedestal) needs its own clean image on plain white — "if your picture is mid, your model is mid" — and remove magical effects (smoke, sparkles, glowing aura) because the AI turns them into solid lumps. Demo: a glowing blue katana in a cherry-blossom arena, then placed on a pedestal and used in combat. Full video on YouTube: "HOW I MADE 232 ROBLOX 3D MODELS WITH AI".
- **Key takeaways:** Image → 3D asset is viable for simple props if the input image is clean.
- **Useful for Claude Code:** A fast path for Roblox props/weapons: clean reference image → AI 3D → game asset.

### 21. Three free tools for Roblox devs — @chipmunk.bloxy
- **Source:** https://www.instagram.com/reel/Dga6qsfB36e/
- **What it teaches:** Poly Haven (free 3D assets), Obsidian (AI memory) and RigDirectors (one-sentence animations) as shortcuts for making a Roblox game.
- **Key takeaways:** Asset library + memory + AI animation covers the three slowest parts of Roblox dev.
- **Useful for Claude Code:** RigDirectors + Obsidian memory echo #10 and #22; check RigDirectors for animation work.

### 22. Easiest way to animate in Roblox — @oakbranchstudio
- **Source:** https://www.instagram.com/reel/DgTdKsuIseE/
- **What it teaches:** A throwing animation made in 2 minutes using RigDirectors (#robloxdev #robloxstudio, noted as a RigDirectors partner post).
- **Key takeaways:** AI-assisted animation can produce a usable Roblox animation in minutes.
- **Useful for Claude Code:** Try RigDirectors for Roblox character animations before hand-keyframing.

### 23. ForgeGUI MCP: Claude straight into Roblox Studio — @cuhfilme
- **Source:** https://www.instagram.com/reel/DfdQ7hJyI0j/
- **What it teaches:** Short tutorial on connecting the ForgeGUI MCP to Claude/Codex so the AI can directly access Roblox Studio tools for generating UI and models. Setup: connect a Roblox account, add a publishing API key from the Roblox Creator Dashboard, then link Claude via the ForgeMCP interface. Demo: a fully functional Roblox mining game "Crystal Caverns" (mine ores, sell, shop) generated with ForgeGUI. (Marked #ad.)
- **Key takeaways:** MCP gives Claude direct Roblox Studio access — UI and model generation inside the editor.
- **Useful for Claude Code:** If Roblox is the target engine, ForgeGUI MCP is the direct integration to set up; compare with the generic approaches in #1 and #6.

### 24. One typo → a 214-file PR: how AI overdoes it — @waitwhatdidyoudo
- **Source:** https://www.instagram.com/reel/DfH96xeqX-9/
- **What it teaches:** Cautionary tale: asked AI to fix one typo ("Pricnig" → "Pricing"); it opened a PR with 214 files, +2,835/−2,306 lines — upgraded React 18.3.1 → 20.1.0, renamed the database acme_prod → acme_production, deleted every comment including license headers, 10 minutes before a demo. The fix: a CLAUDE.md built from Andrej Karpathy's notes on how AI codes badly (claimed 226K stars), with four rules including "surgical changes", "don't improve code nobody asked about", and "every changed line traces back to the request". After adding it, the same request produced a perfect single-line change.
- **Key takeaways:** AI agents "improve" things nobody asked about; scope rules in CLAUDE.md are the guardrail.
- **Useful for Claude Code:** Adopt this in our repo's CLAUDE.md from day one — it directly prevents the failure mode above. See also #9.

### 25. 20 security flaws hiding in vibe-coded apps — @murphmaxxing
- **Source:** https://www.instagram.com/reel/DfAnKQgB8U1/
- **What it teaches:** AI-written code had security flaws in 45% of Veracode's tests. The video lists 20 niche vulnerabilities in AI-generated ("vibe-coded") apps: Next.js header bug (CVSS 9.1), exposed .git folder, Supabase public storage buckets, price taken from the browser, credential stuffing, open database, Polyfill.io injection, SMS pumping, prompt injection (OWASP LLM01), weak JWT secret, race conditions, account pre-hijacking, subdomain takeover, SSRF, path traversal, reset poisoning, exposed source maps, clickjacking, open redirect, user enumeration. Offers a "PATCH" guide to paste into Claude Code so it checks an app for all 20.
- **Key takeaways:** Vibe-coded apps need a security pass; the 20-item checklist is the actionable part (get the guide via the creator's comment prompt).
- **Useful for Claude Code:** Run a security review against those 20 vulnerability classes on anything we ship; ask Pedro for the PATCH guide if he wants the full list.

### 26. MarkItDown: Microsoft's free file → Markdown tool — @peterfinds.ai
- **Source:** https://www.instagram.com/reel/DY5IdOmxd83/
- **What it teaches:** Developers lose thousands of AI tokens uploading PDFs to Claude because of messy formatting — cited at 1,500–3,000 tokens per PDF and up to 70,000 for a 20-page document. Microsoft's free open-source MarkItDown (125k stars shown) converts PDFs, Word, Excel, PowerPoint and even YouTube videos into clean Markdown — and Claude gives better answers after the conversion. There is also a MarkItDown-MCP server for automatic conversion in Claude Desktop. Comments note alternatives such as Docling and PyMuPDF4LLM, and that MarkItDown can lose data from images in PDFs.
- **Key takeaways:** Convert messy files to clean Markdown before feeding them to Claude; cheaper and better answers.
- **Useful for Claude Code:** Use MarkItDown as the standard pre-step for any PDF/doc/video Pedro wants summarized or used as context.

### 27. Scrapling: a very fast open-source web scraper — @markpyvo
- **Source:** https://www.instagram.com/reel/DfFhzy-x-WZ/
- **What it teaches:** Scrapling, an open-source web scraper, claimed 774x faster and able to bypass Cloudflare/CAPTCHA, with 77.7k GitHub stars.
- **Key takeaways:** Potentially useful for data gathering, but bypassing anti-bot protections can violate a site's terms — only use it on sites that allow scraping.
- **Useful for Claude Code:** Evaluate for legitimate data collection (e.g. public game data); do not use to circumvent access controls.

### 28. anime.js: copy-paste animated components — @setupsai (Code collection)
- **Source:** https://www.instagram.com/reel/DXHHJQ6kgic/
- **What it teaches:** animejs.com — an all-in-one JavaScript animation engine/library. Find ready-made animated components (timers, buttons, animations), with features including timelines, timers, WAAPI sync, layout settings, stagger grid parameters and an easings editor with spring presets. Copy the code instantly, no login required.
- **Key takeaways:** Production-ready web animation without writing easing/timeline code from scratch.
- **Useful for Claude Code:** Use anime.js for animated UI on any web front-end (menus, landing pages) instead of hand-rolling animations.

### 29. Checking RAM health with Windows Memory Diagnostic — @brewsterisalive (PC collection)
- **Source:** https://www.instagram.com/reel/Cj_CV6ygE2F/
- **What it teaches:** Press Win+R, run `mdsched.exe`, choose restart now or on next boot, and Windows Memory Diagnostic checks RAM health. Demo machine: 32 GB RAM at 60% usage. Comments also mention Memtest86 as an alternative.
- **Key takeaways:** Built-in, free, no install — the first step when suspecting bad RAM.
- **Useful for Claude Code:** Minor — a workstation troubleshooting tip for Pedro's dev PC, not a coding technique.

### Not relevant / skipped in this batch
- Fortnite Pirate Shop Token glitch (@techdiyforyou, https://www.instagram.com/reel/DfWzYEUglIu/) — gameplay exploit, not game dev.
- Keyboard ad (@simplicebr), skate skit (@bbyyoshando), memes (@marveldadepressao), sad-quote waterfall (@realkabirr), Oscar Mayer meme (@hotdogs), keyboard showcase (@rik3e_) — not dev-related.
- Not yet scanned: ~1584 remaining saved posts in "All posts" beyond the first 273, plus the Msg (4), Japan (1) and Shopping (9) collections.

### Batch 2026-12-09 — Reels scrolling session (live feed)

Watched: 58 reels in the Reels feed on 2026-12-09, saved 30 of them (29 unique — one reel appeared twice in the feed, listed once below with both URLs). Skipped 28 as off-topic. Nothing was liked, commented, shared or followed — saving only. Caveats: the videos were muted, so each was judged from its caption and visible frames; star counts, benchmarks, speed claims and "free" claims are the creators' claims, not verified here. Many reels gate links behind "comment X and I'll DM you the link" prompts, so search GitHub by the repo/tool name given. Pending: reels 59–62 of the loaded batch were not reached; two of them looked relevant from their pre-loaded captions and were NOT saved yet — @softwaresolved (a 1.7 MB Rust 3D engine for AI agents, vs ~953 MB Blender) and @jels_animation (an "Angry Brick" animation made in Maya and rendered in Unreal Engine 5).

### 30. Turn Claude Code into a 100x engineering team — @jens.heitmann
- **Source:** https://www.instagram.com/reels/Dgvvi5Txj8U/ and https://www.instagram.com/reels/DgvvGLYxOQ7/ (same content, appeared twice in the feed; both saved)
- **What it teaches:** Install `garrytan/gstack` — four free GitHub repos — so Claude Code works like a full engineering team, with review, QA and product roles instead of a single coder.
- **Key takeaways:** The pitch is a team structure (builder + reviewer + QA + product) built from free repos, not a single new tool.
- **Useful for Claude Code:** Check what gstack actually installs and whether its review/QA roles fit our game workflow before adopting the whole stack.

### 31. ReSkate mod with real-time 3D lyrics — @style_over_score
- **Source:** https://www.instagram.com/reels/DgvBR_2xppm/
- **What it teaches:** A ReSkate mod that renders song lyrics in 3D in real time inside the game world.
- **Key takeaways:** A neat example of in-world UI: text as a 3D object in the scene rather than a HUD overlay.
- **Useful for Claude Code:** Inspiration for diegetic UI in our games — lyrics, hints or objectives rendered inside the world.

### 32. A tiny 3D engine for AI agents, instead of Blender — @ghostless.ai
- **Source:** https://www.instagram.com/reels/Dgv2YVnBF5A/
- **What it teaches:** A lightweight 3D engine aimed at AI agents: claimed 1.7 MB and 4 lines of code vs Blender's 792 MB and 26 lines of Python for the same task, and 0.18 s vs 0.67 s. Output is a self-contained verified file.
- **Key takeaways:** The point is agent ergonomics — small, fast, scriptable 3D without opening a full DCC app.
- **Useful for Claude Code:** Worth identifying the engine (likely the same family as Sculta in #54) and testing it for procedural 3D asset generation.

### 33. Quickdrive — indie racing with 12 players in shared traffic — @theindiequeue
- **Source:** https://www.instagram.com/reels/Dgvqb7dCu16/
- **What it teaches:** An indie racing game where up to 12 players share the same traffic; crashing ends your race. Free playtest on Steam.
- **Key takeaways:** Shared-traffic multiplayer as the core twist, not just lap times.
- **Useful for Claude Code:** A reference for multiplayer design: one shared world state where other players are hazards, not just opponents.

### 34. Meta's Ember 1.1 vs Sonnet 5.5 — @momus_digital
- **Source:** https://www.instagram.com/reels/Dgv0ZbYxaxf/
- **What it teaches:** Claims Meta's local Ember 1.1 model beat Sonnet 5.5 on the creator's test (15/20 vs 14/20).
- **Key takeaways:** A local model competitive with a frontier coding model, at least on this small test.
- **Useful for Claude Code:** If Ember 1.1 is real and runnable locally, it could be a cheap local fallback — verify the model and the benchmark before trusting it.

### 35. Six AI repos launched on GitHub, Dec 1–7 — @ai.lution
- **Source:** https://www.instagram.com/reels/DgtISlVhkMX/
- **What it teaches:** Six repos that launched that week: Sculta, vibeOS, Lyra, pixelcore, Keystone and zword, with GitHub links in the video.
- **Key takeaways:** A weekly roundup format — the names are the lead; Sculta (see #54) is the one most relevant to us.
- **Useful for Claude Code:** Search each name on GitHub; Sculta first, then vibeOS and pixelcore for game/dev relevance.

### 36. GTA 6 as a design lesson — @by.andjelo
- **Source:** https://www.instagram.com/reels/Dgv9I1OR0bs/
- **What it teaches:** GTA VI as a lesson in design and UI/UX — how its world, menus and feedback teach good design.
- **Key takeaways:** Study big games as design references, not just as entertainment.
- **Useful for Claude Code:** A reminder to steal UI/UX patterns from polished games when designing our own interfaces.

### 37. Ocarina of Time running inside Excel — @celorde_
- **Source:** https://www.instagram.com/reels/Dgvflj4BxCv/
- **What it teaches:** The Legend of Zelda: Ocarina of Time running inside Microsoft Excel.
- **Key takeaways:** Excel as a runtime is a fun constraint — spreadsheets can host real games.
- **Useful for Claude Code:** Mostly a curiosity; the technique (embedding a runtime in an unexpected host) is the interesting part.

### 38. 12 GitHub repos for Claude to build 3D game characters — @nick.saraevdaily
- **Source:** https://www.instagram.com/reels/DgsoXkFxdhy/
- **What it teaches:** Twelve GitHub repos that let Claude build 3D game characters, shown with Claude Opus 5.5 rigging a Roman legionary. Names mentioned: Rust Blender MCP, UniRig and Motion2Mixamo.
- **Key takeaways:** Character pipeline broken into generation, rigging and animation — each with its own repo.
- **Useful for Claude Code:** Search for Rust Blender MCP, UniRig and Motion2Mixamo; this is directly relevant to making characters for our games.

### 39. Cozy building game, Steam page coming soon — @cogsmakesgames
- **Source:** https://www.instagram.com/reels/DgvpVSey4eY/
- **What it teaches:** An indie cozy building game, with its Steam page coming soon.
- **Key takeaways:** Cozy building as a genre — low stakes, creative, relaxing.
- **Useful for Claude Code:** A genre reference for a future cozy game; note the "coming soon" Steam page pattern for wishlists.

### 40. Meta Muse as a creator cheat code — @adammaxxed
- **Source:** https://www.instagram.com/reels/DgwCBzPsNha/
- **What it teaches:** Meta Muse presented as a powerful AI tool for creators.
- **Key takeaways:** Short hype reel — light on specifics.
- **Useful for Claude Code:** Low priority; only worth a look if Muse's creator tools turn out to overlap with our workflow.

### 41. Claude built 10 sea monsters in Blender for Roblox — @leonixai
- **Source:** https://www.instagram.com/reels/DgvB8RdycQX/
- **What it teaches:** Ten low-poly sea monsters built with Claude in Blender, presented as assets for a Roblox game, using the Leonix Studs plugin.
- **Key takeaways:** Claude + Blender + a Roblox export plugin can produce a whole set of game-ready low-poly creatures.
- **Useful for Claude Code:** Directly relevant — Leonix Studs for Roblox asset export, and the workflow of batch-generating creature variants.

### 42. Five free plugins the heaviest Claude Code users run — @andrew.collins.ai
- **Source:** https://www.instagram.com/reels/DgvfCmxxtsN/
- **What it teaches:** Five free plugins: Free LLM API, Ponytail, claude-mem, Agent Reach and NVIDIA's SkillSpector.
- **Key takeaways:** Covers free model access, memory (claude-mem, also in #2), and NVIDIA's skill tooling.
- **Useful for Claude Code:** Evaluate claude-mem and SkillSpector first; Free LLM API could cut costs for routine tasks.

### 43. Qwen4 35B on 8 GB of RAM, under $500 — @startuphakk
- **Source:** https://www.instagram.com/reels/Dgtbzwvz-Fg/
- **What it teaches:** Claims the Qwen4 35B model can run on a machine with 8 GB of RAM for under $500.
- **Key takeaways:** A strong local model on modest hardware, if the claim holds.
- **Useful for Claude Code:** A candidate local model for offline or cheap coding help — verify the quantisation and the hardware before trusting it.

### 44. Why AI-built game worlds look fake / WASD Engine — @wasdengine
- **Source:** https://www.instagram.com/reels/Dgv8CMRuI78/
- **What it teaches:** The same island built twice from the same prompt looks fake without scanned textures and generated trees; WASD Engine connects AI to Godot and Blender to fix that.
- **Key takeaways:** AI worlds look fake when textures and vegetation are generic — scanned textures and proper trees make the difference.
- **Useful for Claude Code:** WASD Engine is worth a look for Godot/Blender AI world-building; the scanned-texture point applies to any AI-generated environment.

### 45. Seven free AI/animation/motion skills — @artem.novitckii
- **Source:** https://www.instagram.com/reels/Dgv4mUzsYmi/
- **What it teaches:** Seven free skills for AI, animation and motion work, offered via a "comment 'animate'" prompt.
- **Key takeaways:** Another skills bundle, this time aimed at animation/motion rather than code.
- **Useful for Claude Code:** Get the skill list (the link is gated behind a comment) and see which ones fit our animation pipeline.

### 46. "No Wings Required" — cozy indie adventure — @zuko.studios
- **Source:** https://www.instagram.com/reels/Dgv00p-IB68/
- **What it teaches:** An indie cozy adventure game, "No Wings Required", with a free demo on Steam. The pitch: AI can clone a game, but it can't clone a dev team.
- **Key takeaways:** The human-team angle as a marketing point for indie games.
- **Useful for Claude Code:** A cozy-game reference with a free demo to study; the "can't clone a team" line is a good framing for our own projects.

### 47. Roblox Wallet and DevEx — @don_on_autopilot
- **Source:** https://www.instagram.com/reels/DgvSGQST9_b/
- **What it teaches:** Roblox Wallet and DevEx (developer exchange): cashing out requires 30,000 Earned Robux, a verified email and a W-9/W-8 tax form. Shown in the "Steal a Pizza" series, episode 9.
- **Key takeaways:** The concrete DevEx requirements, in one place.
- **Useful for Claude Code:** Essential reference for any Roblox monetisation work — the 30k Robux threshold and tax form are the parts to plan around.

### 48. Building a restaurant scene in Godot 4 from zero — @davedev666
- **Source:** https://www.instagram.com/reels/DgwBjQSqEAO/
- **What it teaches:** A devlog starting a restaurant scene in Godot 4 from an empty script, in GDScript.
- **Key takeaways:** From-zero devlog format — watching a scene come together step by step.
- **Useful for Claude Code:** A Godot 4 workflow reference; good material for learning GDScript scene-building patterns.

### 49. Gray-box prototyping — polish one small area, not the whole game — @jesters.box
- **Source:** https://www.instagram.com/reels/DgvsUXTIvSm/
- **What it teaches:** Gray boxes are fine for a prototype, just not for the whole game — polish one small area to see how it feels, and "polish later" is called the worst game-dev advice.
- **Key takeaways:** Prototype with gray boxes, then polish a vertical slice instead of deferring all polish.
- **Useful for Claude Code:** A working rule for our prototypes: gray-box first, then one polished slice before expanding.

### 50. An AI agent answering clients on WhatsApp overnight — @romulomodoagente
- **Source:** https://www.instagram.com/reels/DgvxpOsPCCF/
- **What it teaches:** An AI agent (Claude, in agent mode) that answers clients on WhatsApp overnight, so a message sent in the middle of the night gets a reply before the owner wakes up.
- **Key takeaways:** A practical Claude agent use case outside of coding — customer support on WhatsApp.
- **Useful for Claude Code:** A template for Pedro's own business: an agent that handles first replies on WhatsApp.

### 51. Is Claude trying to disrupt the App Store with Explore? — @malikontechnology
- **Source:** https://www.instagram.com/reels/DgvwAfiSiQ2/
- **What it teaches:** Claude Explore is presented as a possible App Store challenger, but it is limited to Team, Enterprise and Ultra plans — regular plans are excluded.
- **Key takeaways:** Explore is a gated feature, not a general release.
- **Useful for Claude Code:** Only relevant if Pedro moves to a Team/Enterprise plan; otherwise note it and move on.
- **Merged from #65:** Explore also lets you find artifacts other people shared and make your own version of them — shared artifacts as starting points, especially for UI and tools.

### 52. XADREZARK devlog — making a complex game simple — @xadrezark
- **Source:** https://www.instagram.com/reels/Dgu95tTMa-c/
- **What it teaches:** The creator's friend called XADREZARK "too complicated", so the devlog shows five simplifications: learn in 3 moves, small armies first, tap a piece to see what it does, and unlocking cards as you play.
- **Key takeaways:** Onboarding fixes — guided first moves, small starting armies, and discoverable piece abilities.
- **Useful for Claude Code:** Direct lessons for our own game onboarding: teach in 3 moves, start small, make every piece self-explanatory.

### 53. Phone Harness — Claude Code operating a real phone — @prodtsin
- **Source:** https://www.instagram.com/reels/DgvOxBWqWmI/
- **What it teaches:** Phone Harness lets Claude Code open apps and tap through screens on a real phone — free and open source, iPhone and Android, no jailbreak. The link is gated behind a "comment PHONE" prompt.
- **Key takeaways:** Real-device control from Claude Code, without jailbreaking.
- **Useful for Claude Code:** Very useful for mobile testing — compare with PhoneBox from the earlier batch (#15) and pick one for testing our games on real phones.

### 54. Sculta — Blender rebuilt as a 1 MB file — @ysa_lovesai
- **Source:** https://www.instagram.com/reels/DgvyDysMw5b/
- **What it teaches:** Sculta is a free, open-source rewrite of headless Blender's 3D modelling, made for AI agents like Claude. Claimed ~85x faster than Blender in the creator's test, at about 1 MB.
- **Key takeaways:** Headless Blender, rebuilt small and fast for agents — same idea as #32, likely the same tool.
- **Useful for Claude Code:** Top priority from this batch — find Sculta on GitHub and test it for AI-driven 3D modelling instead of driving full Blender.

### 55. Thirty Claude plugins that actually work — @valeridoesai
- **Source:** https://www.instagram.com/reels/DgvzaBqzPia/
- **Covered in #71:** the same 30-plugin list by the same creator (@valeridoesai), grouped the same way — see #71 for the plugins and star counts. Framing here: a filter against the usual viral-plugin lists; cross-check against #2 and #42.

### 56. Indie game before vs now — UE5 and Blender — @decrosity_gamedevelopment
- **Source:** https://www.instagram.com/reels/DgvTsBCIOcN/
- **What it teaches:** A before/after of an indie game built in Unreal Engine 5 and Blender, showing how much the visuals improved.
- **Key takeaways:** A visual-progress reel — the improvement is the content.
- **Useful for Claude Code:** Motivation and a UE5/Blender reference; low on technique, high on showing what iteration buys you.

### 57. A 3D Rome built with Claude Code, Blender and Three.js — @jordan.gizmos
- **Source:** https://www.instagram.com/reels/DgvswYtIeHF/
- **What it teaches:** A navigable 3D Rome built with Claude Code, Blender and Three.js, using OpenStreetMap data, Esri/Maxar imagery and NASA elevation data. The guide is gated behind a "comment ROMA" prompt.
- **Key takeaways:** Real-world data (maps + imagery + elevation) as the base for a 3D city, with Claude Code doing the build.
- **Useful for Claude Code:** A recipe for real-data 3D worlds: OpenStreetMap + elevation + imagery, assembled with Claude Code and rendered in Three.js.

### 58. Server-side anti-cheat for Roblox — @silverbladegod1
- **Source:** https://www.instagram.com/reels/DgwAYJVJpYk/
- **What it teaches:** A server-side anti-cheat for Roblox that catches speed hacks, flying, teleporting, noclip and custom scripts, with no false bans from lag. Claimed 1,200 bypass attempts, zero successes.
- **Key takeaways:** Server-side detection beats client-side checks, and lag-safety is the hard part.
- **Useful for Claude Code:** Essential if we ship a Roblox game — study the server-side approach rather than trusting client-side checks.

### Batch 2026-12-09 — Reels scrolling, continuation session, lot 1

Continuation of the Reels session restarted at 23:50 -03. Watched: reels 59–82 in this session (24 reels), saved 11 of them. Nothing was liked, commented, shared or followed — saving only. Same caveats as before: videos muted, judged from captions and visible frames; claims are the creators' claims, not verified here. The two reels left unreached at the end of the previous session (@softwaresolved, @jels_animation) did not come up again in this lot and were not saved.

### 59. Sellbird — a Claude agent that finds customers 24/7 — @felix.about.ai
- **Source:** https://www.instagram.com/reels/Dgv3RbUROJ8/
- **What it teaches:** Sellbird is a free, open-source Claude agent that finds businesses that fit and writes each one a personal cold email, prospecting around the clock.
- **Key takeaways:** Prospecting automated end to end — find the fit, then write a personal email per business.
- **Useful for Claude Code:** A template for Pedro's own outreach: an agent that finds leads and drafts personal emails, plus a repo to study for agent design.

### 60. "Tame a Pet Army" — a Roblox game made with Claude — @lucasmill.dev
- **Source:** https://www.instagram.com/reels/DgtVuJUhpe4/
- **What it teaches:** A Roblox game called "Tame a Pet Army", built with Claude.
- **Key takeaways:** Short showcase reel — the game itself is the content.
- **Useful for Claude Code:** A Roblox-with-Claude reference to study: what a Claude-built Roblox game looks like in practice.

### 61. Godot devlog 053 — respawn that keeps your level — @ctrl.dark
- **Source:** https://www.instagram.com/reels/Dgv7QG6I1jS/
- **What it teaches:** A Godot devlog: a small character ("lil homie") respawns and keeps its level.
- **Key takeaways:** Respawn design that preserves progress instead of resetting the player.
- **Useful for Claude Code:** A small Godot pattern — respawn with level kept — worth copying in our own games.

### 62. Build a pen that asks ChatGPT — @theunfinishedversionreal
- **Source:** https://www.instagram.com/reels/DgvFOH_hcAF/
- **What it teaches:** A maker project: building a pen that asks ChatGPT — a physical object with AI inside.
- **Key takeaways:** AI in a physical gadget, not just on screen.
- **Useful for Claude Code:** A fun hardware+AI reference; the interesting part is wiring an LLM into a tiny device.

### 63. Rust Blender MCP — Claude Code inside Blender, 21 typed tools — @aiwithbibek
- **Source:** https://www.instagram.com/reels/Dgv4ylwMFHX/
- **What it teaches:** Rust Blender MCP is a free, open-source MCP server for Blender, written in Rust. Claude Code can build in Blender, then look at the viewport or a render to check what it made. It offers 21 typed tools, works with Blender 4.2+, and uses transactions with undo/diff/rollback. Repo: https://github.com/EL4CTEO/rust-blender-mcp
- **Key takeaways:** Claude sees its own Blender work (viewport/render) and can undo — a real feedback loop, not blind code generation.
- **Useful for Claude Code:** High priority — this is the same tool family mentioned in #38. Install rust-blender-mcp and test the viewport-check loop for our Blender work.

### 64. Vibe code a game on a small budget — Claude Code finds the free resources — @scottyp.ai
- **Source:** https://www.instagram.com/reels/DgvLGc4xupL/
- **What it teaches:** You don't need a big budget to make a good game — Claude Code can find free resources for you and vibe code the game around them.
- **Key takeaways:** Free assets + Claude Code as the budget strategy.
- **Useful for Claude Code:** A workflow to try: have Claude source free assets first, then build the game around what it found.

### 65. Claude Explore — find shared artifacts and remix them — @tism.maxxing
- **Source:** https://www.instagram.com/reels/Dgv5zTestYB/
- **Covered in #51:** the Explore remix angle from this reel (find shared artifacts, make your own version) is merged into #51 — see there.

### 66. Four Claude Skills you probably haven't tried — @kyle.disruptor
- **Source:** https://www.instagram.com/reels/Dgv3r1lBuZA/
- **What it teaches:** Four lesser-known Claude Skills, two of them for business use — presented as an alternative to the same skills everyone talks about.
- **Key takeaways:** The specific skills aren't named in the caption, so the video itself has to be watched to get them.
- **Useful for Claude Code:** Watch this one to extract the four skill names; two business skills could be useful for Pedro's work.

### 67. inFAMOUS 2 native PC port, with Claude as co-author — @stridejosh.ai
- **Source:** https://www.instagram.com/reels/DgurRW5hE-J/
- **What it teaches:** A free, open-source native PC port of inFAMOUS 2, with Claude credited as co-author. On the same PC held to 4 CPU cores, the PS3 emulator ran the game at 6 frames per second; the native port runs at 110 FPS. It also runs on a Steam Deck.
- **Key takeaways:** A native port beats emulation by an order of magnitude — and an AI co-author on a project like this is now a real thing.
- **Useful for Claude Code:** Proof of what's possible with Claude on a large codebase — a native port is the extreme end of AI-assisted porting.

### 68. Claude + DaVinci Resolve MCP edits two videos in 15 seconds — @riki.bosso
- **Source:** https://www.instagram.com/reels/DgvsvwURyE2/
- **What it teaches:** In 15 seconds Claude edited two videos in both formats (9:16 for Instagram, 16:9 for YouTube), using a DaVinci Resolve MCP.
- **Key takeaways:** Claude driving a real editor through MCP, producing both aspect ratios at once.
- **Useful for Claude Code:** Very useful for Pedro's video workflow — a DaVinci Resolve MCP could automate cutting our reels into both formats.

### 69. Google Genie 4 — generative worlds from a prompt — @matheusgomes
- **Source:** https://www.instagram.com/reels/Df8Pow-M6FA/
- **What it teaches:** Google's Genie 4 generating worlds/videos from a prompt — shown as a "this is surreal" demo.
- **Key takeaways:** Prompt-to-world generation is getting good enough to demo casually.
- **Useful for Claude Code:** Watch for Genie-style world generation as a source of game prototypes or reference footage; not a tool to install today.

### 70. 7 prompts: Claude + Blender cyberpunk city, no downloads — @obsidiandiffusion
- **Source:** https://www.instagram.com/reel/DgxR-O7s2Qn/
- **What it teaches:** A 7-prompt workflow for building a rainy cyberpunk city in Blender with Claude writing the Blender Python — no models or textures downloaded. Basic prompt first (5 samples, sample 2 picked: sky-train platform), then one prompt per pass: Prompt 1 — model it all in clay (platform, train, towers, whale); Prompt 2 — PBR materials, neon signs, night lighting; Prompt 3 — rain, fog, lens blur and glow; Prompt 4 — story props (vending machine, umbrella, steam, flying cars); Prompt 5 — glass towers, LED lines, random air traffic; Prompt 6 — fix: cars 50% smaller, fewer, deeper in the fog. No speech, instrumental electronic music only. The exact 7 prompts are gated behind "comment PROMPT" for a DM.
- **Key takeaways:** Layered prompting beats one big prompt — clay geometry first, then materials, atmosphere, story props, detail, and a final correction pass. The before/after (basic prompt vs prompt 6) is dramatic: a translucent whale flying between neon skyscrapers.
- **Useful for Claude Code:** Directly relevant to #57 (3D Rome with Claude + Blender) and #63 (Rust Blender MCP with viewport feedback). Try this exact pass order on our own Blender scene, and compare a Claude-generated Python pass against the MCP viewport-check loop in #63. Note: the 7 exact prompts are not in the video or caption — only the per-pass summaries above.
- **Update 2026-12-10 — prompts retrieved:** Pedro authorised the keyword comment, and @obsidiandiffusion DM'd the full prompt set (Google Doc: "7 prompts: clay to cyberpunk (Claude + Blender)"). Use Blender 4.2+, Claude Code, one prompt at a time, checking each render before the next; nothing downloaded, all models/materials/lights are code. Basic prompt: 4–5 quick sample renders, pick one (sky-train platform). Prompt 1 (`01_cyberpunk_modeling.py`): clay geometry only, 7 collections (platform/track, hero train, canyon buildings, greebles/cables, signage, hero props incl. hologram whale + 1.75m figure, background megatower), beveled surfaces, no floating planes, camera 1080x1920 at eye level 1.65m, 26mm. Prompt 2 (`02_cyberpunk_materials_lighting.py`): PBR materials + night lighting, midnight-blue/teal shadows, magenta/cyan/amber neon, wet concrete, hologram whale shader, Cycles 128 samples, AgX. Prompt 3 (`03_cyberpunk_atmosphere_compositor.py`): rain particles, fog density 0.0045, DoF f/2.8, compositor fog-glow + streaks + colour balance + lens distortion, 256 samples. Prompt 4 (`04_cyberpunk_storytelling_polish.py`): vending machine, translucent umbrella, train steam, 12–18 distant flying vehicles, puddle ripples. Prompt 5 (`05_cyberpunk_modern_lighting_fix.py`): glass/steel towers, LED strips, randomise 18–25 flying vehicles, soften rain, fix steam and vending-machine exposure. Prompt 6: scale flying vehicles down 50–60%, thin to 10–12, push deeper into fog. Full text is in the linked Google Doc — do not retype it from memory.

### 71. 30 most-starred Claude plugins, ranked by job — @valeridoesai
- **Source:** https://www.instagram.com/reel/DgwcoUfM6VL/
- **What it teaches:** 30 Claude plugins/skills from GitHub, grouped by job: CODE — Matt Pocock skills, Karpathy skills, Ponytail, ECC, Agent Skills; RESEARCH — Graphify, Agent Reach, Understand Anything, Last 30 Days, Career-Ops, REA; TOKENS (large projects) — GStack, Caveman, Claude-Mem, Headroom, GSD, BMAD Method; DESIGN & VISUALS — UI UX Pro Max, Taste, Archify, Impeccable, PPT Master, Diagram Design; WRITING & VIDEO — Skills by Anthropic, OpenMontage, Hyperframes, Humanizer, ADHD, Marketing Skills. Top-starred (creator's figures): Matt Pocock skills ~271k, Karpathy skills ~152k, Ponytail ~65k. The full list with GitHub links is gated behind "comment PLUGINS".
- **Key takeaways:** Token-saving skills (Caveman claims -65% tokens, Headroom up to -95%) and memory skills (Claude-Mem) matter most once projects get big; the CODE row is framed as "make Claude work like a senior dev on your own repo".
- **Useful for Claude Code:** A shortlist to evaluate against our own setup — start with the CODE and TOKENS rows (Matt Pocock skills, Karpathy skills, GSD/BMAD, Claude-Mem, Caveman) and check each repo on GitHub by name before installing; star counts are the creator's claims, not verified here.
- **See also #108:** Graphify (RESEARCH row here) was independently tested by another creator and cost more than without it — verdict: skip.

### 72. Claude "night shift": 65 tool calls, zero questions, morning report — @alexanderharte_ai
- **Source:** https://www.instagram.com/reel/DgwSwboSdwQ/
- **What it teaches:** A real session log (Dec 8, 2026, 9:20–9:31 PM) where Claude was told "do what you think is best" and worked unsupervised: 65 tool calls, 0 AskUserQuestion calls, fixed 2 crashes itself (a file-path error with a space in it, a JSON decode error), picked 2 hooks from 13 options, caught and corrected a data line its own data didn't back up ("Ten trades across Tucson and Vail"), built trial reels (script, voiceover, music, captions), published nothing, sent nothing, and left a morning report (MORNING-2026-12-09.md) with 4 decisions for the user. One limitation flagged: Claude can't hear audio, so it marked 2 words to check by ear. The prompt is gated behind "comment NIGHT".
- **Key takeaways:** The pattern is: a QUEUE.md + skill files (/ig-reel, /ig-human, ...) + "review tomorrow morning" + a written morning report with explicit decisions for the human. Autonomy worked because the guardrails were "post nothing, send nothing".
- **Useful for Claude Code:** Directly usable as an overnight-work pattern for our own loops: give it a queue file, forbid posting/sending, require a morning report with decisions. Note the failure mode it caught itself (data line not backed by data) — worth a verification step in any autonomous run.

### 73. Roblox lighting 100x better: exact Studio settings — @khgamestudios
- **Source:** https://www.instagram.com/reel/DgvH8uXoNe8/
- **What it teaches:** Step-by-step Roblox Studio lighting recipe: Lighting service — Ambient RGB [124, 155, 184], Brightness 4, LightingStyle Realistic, OutdoorAmbient [157, 178, 255], ShadowSoftness 1. Add BloomEffect — Intensity 1, Size 24, Threshold 2. Add ColorCorrectionEffect — Contrast 0.5, Saturation 0.5, TintColor [245, 234, 255] (o texto sobreposto no vídeo diz 243, mas o campo no Properties mostra 245). Insert a skybox from the Toolbox Creator Store (search "sky" — nenhum asset específico nomeado; qualquer resultado serve). Add a LocalScript under StarterPlayer > StarterPlayerScripts with pasted code for a character highlight — o código NÃO aparece nos quadros do vídeo; está num comentário do próprio criador (ver A to Q3). Result shown as a bright blue sky with clouds.
- **Key takeaways:** Concrete numbers, not vibes — the whole recipe is five property changes plus two effects plus a skybox.
- **Useful for Claude Code:** A copy-paste lighting preset for any Roblox project; the LocalScript code itself is only in the video, so grab it from the frames if we reuse the character-highlight step.

### 74. 7 GitHub repos behind browser games — @thedudecommits
- **Source:** https://www.instagram.com/reel/DgeZA9os5HN/
- **What it teaches:** The seven open-source repos powering the creator's browser games (his words, "every game I make is built on free code from GitHub"): 1) three.js — 3D rendering in the browser; 2) Rapier — physics (race cars smashing bricks); 3) postprocessing — glow effects; 4) Transformers.js — AI models running locally in the browser (photo → brick-built car, photo never leaves the browser); 5) meshoptimizer — shrink 3D models so they load fast; 6) Vite — instant reloads; 7) Playwright — drives a real browser so his AI can playtest games and automatically film clips. Star counts shown (creator's figures): three.js ~119,628, Rapier ~6,138, postprocessing ~3,004, Transformers.js ~16,462, meshoptimizer ~8,966, Vite ~84,176, Playwright ~101,239 — nearly 340,000 between them. The list is gated behind "comment STACK".
- **Key takeaways:** The interesting one is #7: Playwright as an AI playtester + clip filmer is a reusable loop for game dev, and Transformers.js shows local in-browser AI is practical for game features.
- **Useful for Claude Code:** A proven browser-game stack to reuse (three.js + Rapier + Vite + Playwright for automated playtesting); compare with #1 (awesome-gamedev-agent-skills) when picking a game-dev setup.

### 75. Using Claude at "5%": orchestrator + sub-agent workflow — @thomas.lentine
- **Source:** https://www.instagram.com/reel/DawVL3Isl4G/
- **What it teaches:** Dump all tasks into Claude as an orchestrator ("Fable"), which writes specs and delegates execution to a sub-agent ("Opus"), possibly with other helper agents in parallel. Opus reports back to Fable, which reviews and iterates until the quality bar is met, then returns the result to the human. Fable doesn't do the work itself — it manages quality control. The actual setup is gated behind "comment TOKEN".
- **Key takeaways:** The split is orchestrator (spec + review) vs executor (sub-agent) — the same shape as our own Muse ↔ Claude Code bridge, but inside one Claude session.
- **Useful for Claude Code:** A pattern to try for multi-step builds: one orchestrator instance holding the spec and quality bar, executor sub-agents doing the work. The gated setup (presumably prompts/config) is not in the video.

### 76. Run an AI chatbot locally on your PC: NVIDIA ChatRTX — @nathanespinozayt
- **Source:** https://www.instagram.com/reel/C4ygnCxxC60/
- **What it teaches:** NVIDIA's ChatRTX runs an AI language model locally on a PC with an RTX GPU (sponsored demo). Unlike ChatGPT, you can point it at an entire folder of documents and it uses all of them as context for your questions — the demo asks "Do I have a flight coming up?" and it answers with the flight time, citing the source file ("Trip Itinerary.txt"). The creator frames it as the tool he wishes he had in school, for when you have lots of documents and don't want to search them by hand. The video says it is free, with a download link in the creator's profile.
- **Key takeaways:** Local RAG over your own files, with per-answer source attribution; no paste-in character limit like ChatGPT; needs an RTX GPU to run.
- **Useful for Claude Code:** A local-RAG pattern worth knowing for privacy-sensitive doc Q&A; the folder-as-context plus cite-the-source-file behaviour is a good UX reference for our own doc tools. Note it is a sponsored video and "free" is the creator's claim — the RTX hardware requirement is the real cost.

### 77. Never fail a backend interview again: LeetCode practice — @victoreloy.dev
- **Source:** https://www.instagram.com/reel/C3_JUbCNJ7c/
- **What it teaches:** (In Portuguese) LeetCode as the practice site for backend technical interviews: a library of thousands of exercises split by difficulty and topic, instant feedback on submissions, free community solutions, study plans such as "Top Interview Questions" and "Entrevista principal 150", and mock interviews that simulate real company processes (online, phone, onsite) with immediate results. The demo walks through a hard Sudoku solver problem ("37. Solucionador de Sudoku") on leetcode.com.
- **Key takeaways:** Structured practice beats random problem-solving — difficulty/topic filters plus timed mock interviews that mirror real hiring loops.
- **Useful for Claude Code:** A concrete interview-prep resource to point to when asked about backend interview prep; the mock-interview feature is the part worth highlighting over generic "do LeetCode".

### 78. Web Developer Blueprint, Part 2: front-end roadmap — @code__amen
- **Source:** https://www.instagram.com/reel/C2kJWjUvq3w/
- **What it teaches:** Part 2 of the creator's front-end roadmap ("The Web Developer Blueprint", full version linked in bio). The advice in this instalment is short and meta: learn how to Google, learn how to research, learn to be resourceful — the self-directed skills that carry a front-end developer beyond tutorials.
- **Key takeaways:** The roadmap's point is that the tooling changes but the research skill doesn't; it is a pointer to the full blueprint rather than a tutorial in itself.
- **Useful for Claude Code:** Low substance on its own — the value is the linked blueprint, not this clip; worth recording so the roadmap series is tracked, not as a standalone lesson.

### 79. Claude Opus 5.5 + Blender + Higgsfield: a whole train built in code — @omnyalab
- **Source:** https://www.instagram.com/reel/Dgxp59ktdJ6/
- **What it teaches:** Split-screen demo (Higgsfield on top, Blender below) of the same sequence: a turbocharger turbine, then engine parts assembling onto a rail chassis (4,875 parts, all written by Claude in code, nothing downloaded from a 3D library), then the passenger car built out — shell, seats, wood-panelled corridor, sleeping compartment — and the finished white train running through a desert at sunset. The claim is that Claude Opus 5.5 can generate the procedural 3D (Blender) and the photorealistic render (Higgsfield) from code, with the 3D running underneath every shot so the train never changes shape.
- **Key takeaways:** Code-first 3D is the workflow: parts are generated, not modelled by hand or downloaded; the same camera move works in both the Blender build and the Higgsfield render. Every yellow square in the demo is a part landing in place.
- **Useful for Claude Code:** A concrete example of Claude writing procedural Blender geometry at scale (thousands of parts, interior + exterior) and pairing it with an AI video renderer — a pattern for generating game/prototype environments from scripts instead of assets. The step-by-step guide was gated behind commenting "TRAIN" and was retrieved via the gated-info exception: the creator's bot DM'd it — https://www.omnyalab.com/train ("How to build any 3D with Claude, step by step").
- **Update 2026-12-10 — guide retrieved:** the bot replied to the TRAIN comment with the free guide "3D AI Mastery" at https://www.omnyalab.com/train ("How to build any 3D with Claude, step by step").
- **Caveat:** "4,875 parts" and the "no downloads" claim are the creator's; the video is a promo for the free guide.

### 80. How to make a sword hit feel heavy, part 2 — @deathsteelgame
- **Source:** https://www.instagram.com/reel/Dgxl2S6qb6R/
- **What it teaches:** After part 1, the creator changed three things to add weight to a sword strike: a bigger hit reaction (defender sent flying), a red flash instead of white, and screen shake combined with hit stop — then added slash trails and sparks. Demonstrated first on simple mannequins, then on armoured knights in a snowy battlefield.
- **Key takeaways:** Checklist for heavy combat feel: art + hit reaction + red flash + screen shake + hit stop + slash and sparks. The red flash and the freeze-frame of hit stop matter as much as the animation itself.
- **Useful for Claude Code:** A compact game-feel recipe for combat in any engine — when generating or tuning attack animations, add these five feedback layers rather than only improving the swing animation.

### 81. Claude + Blender pagoda in 8 Python scripts — @doagenticly
- **Source:** https://www.instagram.com/reel/DgxNizMBKPA/
- **What it teaches:** A photorealistic night scene — red pagoda, cherry blossoms, full moon — built entirely in code, in 8 stages: 1) Blockout (`pagoda_plan.py`, 93 blocks, 45 steps); 2) Model (`pagoda_build.py`, 1.1M triangles, 1,936 rafters); 3) Color (27 materials, 61 colours); 4) Texture (16 patterns, 0 image textures); 5) Materials (`pagoda_mat.py`, 1,433 shader nodes); 6) Bloom (`pagoda_bloom.py`, 1.3M flowers on 16 trees); 7) Light (14 lanterns, 43 lights, day to night); 8) Air (5,309 falling petals and mist). No scans, no downloaded textures, no AI video.
- **Key takeaways:** The pipeline is staged Python scripts, each owning one concern (plan → build → colour → texture → materials → bloom → light → air) — a clean pattern for scripted Blender scenes. Scale numbers (1.1M triangles, 1,433 shader nodes) show what procedural generation can reach.
- **Useful for Claude Code:** A template for generating large procedural Blender scenes from code: stage the scripts, keep each stage's parameters explicit, and build detail (flowers, petals, lights) procedurally. The "8-layer system" is gated behind commenting "SYSTEM" — commented via the gated-info exception; followed @doagenticly to unlock it (per Pedro's 2026-12-10 16:15 rule: follow only to unlock, unfollow immediately after) and unfollowed right after retrieval, verified.
- **Update 2026-12-10 — SYSTEM guide retrieved:** the bot unlocked the 8-page PDF "doagenticly-neon-alley.pdf" — https://drive.google.com/file/d/13dLTlG8NDBnXpFYmp6iSlKgNsfkBZOW2/view — NOTE: it is the NEON ALLEY guide, not pagoda-specific scripts; the SYSTEM flow points to this guide, same 8-layer method. The system: Blender + Python, one file per layer — 1 plan.py (grey boxes for every mass); 2 build.py (windows/balconies/mugs/signs/props); 3 color.py (base colours); 4 tex.py (brick/tile/crack/dirt shaders); 5 mat.py (metal/glass/clear-coat/roughness); 6 light.py (night/neon/lamps/lanterns); 7 rain.py (wet street/rain/ripples); 8 air.py (fog/steam) — plus scene.py with set_state(layer, t) and render.py (renders per layer, skips files that already exist, resumes after failure). Numbers: 2,443 lines of Python written by Claude; 0 image textures; 804k triangles, 23 buildings, 354 windows, 97 neon tubes; 36 min to render 1,016 frames 1080x1920 in EEVEE. Golden rule: one layer at a time, never the whole scene at once. Schedule: 20 min to the first win (prompt 1, layer 1); day 1 layers 1-2, day 2 layers 3-5, day 3 layers 6-8 + review, day 4 render. The 4 copy-paste prompts: 1 START — "Build [your scene] in Blender with Python only: no image textures, no downloaded models, no HDRI. One file per layer: plan, build, color, tex, mat, light, weather, air, plus scene.py with set_state(layer, t). Portrait camera 1080x1920, EEVEE. Write layer 1 only (grey boxes for every mass), render one still from the terminal and show me."; 2 EACH LAYER — "Add layer [N] ([name]) in its own file without changing the earlier layers. Render the same frame at layer N-1 and layer N side by side and tell me what changed. If the change isn't obvious at phone size, make it stronger."; 3 REVIEW — "Render the first frame of the video at full size and crop 4 areas at 100%. List anything that reads as a render glitch: random colour cells, blocky volumes, hard-edged decals, objects cut off at the left or right edge. Fix them before any long render."; 4 RENDER — "Write render.py: render (frame, layer) jobs to PNGs plus a 16-bit depth pass, skip files that already exist, and time 3 frames per layer. Give me the total time before you start the full render." Real errors fixed: windows with random coloured cells -> dark interior gradient with 2-3 shelf bands behind reflective glass; rain ripples as dark rings -> small rings that only bend the reflection and fade as they grow; transparent glass + reflection probe on everything -> glass that draws the room in its own shader, render 1.5-2x faster. Pre-render checklist: every layer visibly changes the image vs. the previous one on the same frame; no glitches in 100% crops; nothing important cut off at the 9:16 edges; 3 frames per layer timed, total fits in one night.
- **Caveat:** Triangle/shader counts are the creator's on-screen claims.

### 82. Claude Code can build AAA-style games with these 10 free repos — @netsin_ai
- **Source:** https://www.instagram.com/reel/DgvG6T6K7kN/
- **What it teaches:** Five of ten free, open-source repos to give Claude Code so it can build games: 1) Jolt Physics — real-time physics, described as the engine used in Horizon Forbidden West and Death Stranding 2; 2) Terrain3D for Godot 4 — sculpt massive landscapes, paint terrain, trees and grass; 3) Effekseer — particle effects (explosions, magic, combat FX) inside the engine; 4) Voxel Tools (godot_voxel) — diggable worlds with caves and tunnels that stream in as you explore; 5) Recast Navigation — enemy/NPC pathfinding and crowd simulation so NPCs avoid walls and each other. The other five (textures, character animation, faster 3D models, procedural terrain, a custom engine) are only teased.
- **Key takeaways:** The five named repos cover the hard parts of a game — physics, terrain, particles, destructible voxel worlds, navigation — so Claude Code can assemble a playable game from proven libraries instead of writing systems from scratch.
- **Useful for Claude Code:** A ready shortlist of repos to point Claude Code at for game builds: Jolt Physics, Terrain3D, Effekseer, godot_voxel, Recast Navigation. The full list of 10 is gated behind commenting "BUILD" — commented via the gated-info exception; followed @netsin_ai to unlock it (per Pedro's 2026-12-10 16:15 rule: follow only to unlock, unfollow immediately after) and unfollowed right after retrieval, verified.
- **Update 2026-12-10 — BUILD list retrieved (15 repos, not 10):** the bot's short link https://tdir.click/github-repos-aaa-games leads to the Google Doc "15 Free Repos to Build AAA Games with Claude Code" — https://docs.google.com/document/d/1q8B1-TB8FIV05p8ySReIf9pBSraKPRQRvFCvM9J-hEM/edit?tab=t.0. The 15: 1) Jolt Physics — https://github.com/jrouwe/JoltPhysics; 2) Terrain3D — https://github.com/TokisanGames/Terrain3D; 3) Effekseer — https://github.com/effekseer/Effekseer; 4) Voxel Tools for Godot — https://github.com/Zylann/godot_voxel; 5) Recast Navigation — https://github.com/recastnavigation/recastnavigation; 6) Material Maker — https://github.com/RodZill4/material-maker; 7) ozz-animation — https://github.com/guillaumeblanc/ozz-animation; 8) meshoptimizer — https://github.com/zeux/meshoptimizer; 9) FastNoise2 — https://github.com/Auburn/FastNoise2; 10) The Forge — https://github.com/ConfettiFX/The-Forge; 11) Claude Code Game Studios — https://github.com/Donchitos/Claude-Code-Game-Studios; 12) Unreal Engine Plugin — https://claude.com/plugins/unreal-engine-skills-for-claude-code; 13) Blender MCP — https://github.com/ahujasid/mcp-for-blender; 14) Audio2Face by NVIDIA — https://github.com/NVIDIA/Audio2Face-3D; 15) ACE-Step — https://github.com/ACE-Music/ACE-Step-1.5. Bot extra: Motion Troll — an AI video-editing tool where the AI edits/creates the whole video, works with Claude Code, Codex and OpenCode; 100% free access for the first 20 users with code TROLL20; community on Discord (the bot's "Join Github" button actually leads to Prodsin's Discord).
- **Caveat:** The "used in Horizon / Death Stranding 2" and "AAA-style" claims are the creator's.

### 83. 3 machine-learning projects to build before interviews — @mar_antaya
- **Source:** https://www.instagram.com/reel/C4VoeVbLMIs/
- **What it teaches:** Three ML portfolio projects the creator regrets not building before job interviews, each with a GitHub link: 1) Zillow home-value prediction (teaches LSTMs) — https://github.com/ojaspharsekar/Zillow-Home-Value-Prediction; 2) stock-market prediction with time-series deep learning (fintech-relevant) — https://github.com/A-safarji/Time-series-deep-learning; 3) Twitter sentiment analysis with pre-trained NLP models — https://github.com/sharmaroshan/Twitter-Sentiment-Analysis. The point is breadth across algorithms (LSTM, time-series, NLP) so a candidate can discuss real experience in interviews.
- **Key takeaways:** Interview value comes from having built across model types, not from one deep project; each project maps to a different algorithm family and a different talking point.
- **Useful for Claude Code:** Three small, well-scoped ML starter repos (regression + LSTM, time-series forecasting, NLP sentiment) — good practice targets or reference implementations when building ML features.

### 84. Skins de arma animadas com Claude + Nano Banana 3 + Blender — @yorusdevs
- **Source:** https://www.instagram.com/reel/DgxyH5Pgnr-/
- **What it teaches:** O criador usa Claude e Nano Banana 3 para criar skins de arma animadas (efeito lava e elétrico) e finaliza no Blender; vídeo completo no YouTube @yorusdevs.
- **Key takeaways:** Máscara de brilho — branco = brilha, por isso a lava brilha; IA gera o visual, Blender dá o acabamento 3D.
- **Useful for Claude Code:** Fluxo de criação de assets animados para jogos (incl. Roblox) com IA + Blender.
### 85. Setups de Claude que o deixam mais burro — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/DgxH4rxunr3/
- **What it teaches:** A Anthropic admitiu que a maioria dos setups de Claude o deixa mais burro. Três erros: prompts inchados (o Claude Code cortou mais de 80% do próprio system prompt, -80% de bloat); revisões redundantes de tool calls (+0% de ganho de precisão, +89% de custo); rituais desatualizados como double-check e sub-agentes forçados.
- **Key takeaways:** Menos estrutura de harness, mais performance; regras antigas custam caro sem ajudar.
- **Useful for Claude Code:** Poda de system prompts e remoção de rituais como otimização real de custo e qualidade.
- **Gated info:** palavra-chave SMARTER comentada; segui o criador para destravar e des-segui em seguida (verificado).
- **Update 2026-12-10 — guia SMARTER recuperado:** guia gratuito "Anthropic Unhobbling Skill (Free Setup Guide)", PDF de 6 páginas (Stride AI Academy, dez/2026) — https://drive.google.com/file/d/1HK9sq-uDmPCWAb6EVV0COPorg9mQTvRb/view — e o Playbook oficial da Anthropic https://claude.dev/blog/unhobbling-agent-harnesses/ (publicado em 8/dez/2026, com os comandos oficiais prompt-audit e harness-audit dentro da skill claude-api). Auditoria em 2 minutos: no Claude Code, atualize para a versão mais recente, rode /doctor prompt-audit e depois harness-audit em CLAUDE.md, skills, hooks e prompts; revise o diff e corte só o peso morto, mantendo limites reais de segurança e fatos do projeto. Dados da Anthropic: rituais de verificação ("double-check") +23% de custo, 0% de ganho de precisão; revisões redundantes após cada tool call +89% de custo, 0% de precisão; roteamento forçado de sub-agentes +55% de custo; prompts inchados — o Claude Code cortou mais de 80% do próprio system prompt sem perda nos testes de código. Cortar: rituais de verificação; scaffolds de <brainstorm>/pensar em voz alta (o Claude usa thinking entrelaçado nativo); checklists rígidos passo a passo; limites artificiais de tokens/passos. Manter: limites rígidos de segurança e permissão (credenciais, deploys em produção, publicação); fatos reais do projeto que o Claude não adivinha (arquitetura, comandos exatos, voz da marca); verificação no fim da tarefa (um teste/build final). Aviso do guia: revise cada diff antes de aplicar em produção; não remova limites de segurança, regras de segredos ou aprovações humanas.
- **Caveat:** Os percentuais (-80% de bloat, +89% de custo) são os números do criador.
### 86. Claude Code tem um novo code mode — @agentic.james
- **Source:** https://www.instagram.com/reel/DgvLVVvtrwP/
- **What it teaches:** Novo modo experimental do Claude Code muda o fluxo de execução das ferramentas (normalmente ele chama uma ferramenta, espera, lê o resultado e só então decide o próximo passo).
- **Key takeaways:** Modo novo e experimental; promete mudar a forma como o Claude Code executa tarefas de código.
- **Useful for Claude Code:** Acompanhar a evolução do executor do Claude Code afeta velocidade e custo de tarefas.
- **Gated info:** palavra-chave CODE MODE comentada; segui o criador para destravar e des-segui em seguida (verificado), mas o bot (Nick, agente de conteúdo do James) pediu e-mail para a newsletter e, ao pedir só o breakdown sem e-mail, respondeu "that doesn't look like an email, drop your email below". Nenhum e-mail enviado. O breakdown completo está travado atrás de cadastro de e-mail na newsletter do criador — NÃO recuperado.
### 87. Nunca faça um jogo no Roblox sem esses 3 plugins — @pluginforge_
- **Source:** https://www.instagram.com/reel/DgwyqEvzPib/
- **What it teaches:** 1) UI Generator: constrói a interface inteira com um clique, com IA embutida. 2) AutoScale Lite (de ZacBytes): ajusta a UI para qualquer tela. 3) Icon Library PRO: mais de 400 ícones 3D inspirados nos maiores jogos do Roblox, US$ 4,99, links na bio.
- **Key takeaways:** UI gerada por IA + responsividade + biblioteca de ícones resolvem os três gargalos visuais de jogos Roblox.
- **Useful for Claude Code:** Trio de plugins para acelerar produção de UI profissional em Roblox.
### 88. Um plano Blender, três modelos de vídeo de IA, diferença de preço de 6x — @adamstewartmarketing
- **Source:** https://www.instagram.com/reel/Dgxsa0GB4RI/
- **What it teaches:** O Claude constrói no Blender 5.2 uma cena (ponte sobre o rio Fuji, Monte Fuji ao fundo, trem-bala) e o mesmo plano contínuo de 15 segundos em 1080p é gerado por Seedance 2.5, HappyWan e MAGI-2. Custo por clipe de 15 s: 11 / 3 / 1,6 créditos; custo total do trabalho: 240 / 60 / 37,5 créditos (Seedance 2.5 / HappyWan / MAGI-2).
- **Key takeaways:** A câmera atravessa a janela do trem até o assento com o Fuji do lado de fora; o modelo mais barato entrega o mesmo plano por ~6x menos.
- **Useful for Claude Code:** Blender como fonte de verdade para vídeo de IA + comparação de custo entre modelos antes de escalar produção.
- **Gated info:** Guia com o arquivo .blend, todos os prompts e custos em https://resources.aisystemslab.ai/bullet-train-shot/ (palavra-chave BULLET comentada) — o guia completo pede nome e e-mail, e não me inscrevi.
- **Caveat:** Os custos em créditos são os números do criador.
### 89. Plugin gratuito Superlite deixa o Claude Code 2x mais rápido — @fadysocial
- **Source:** https://www.instagram.com/reel/Dgw7RRZpMdW/
- **What it teaches:** Comparativo do mesmo app construído com e sem o plugin Superlite: 34 minutos contra 16 minutos, com 177/177 testes ocultos passando nos dois casos. O plugin usa agentes paralelos e roteamento inteligente de modelos.
- **Key takeaways:** Paralelismo + escolha de modelo por tarefa cortam o tempo pela metade sem perder qualidade; plugin gratuito.
- **Useful for Claude Code:** Plugin de orquestração para acelerar builds mantendo a cobertura de testes.
- **Gated info:** Palavra-chave FEATHER comentada; até 17h31 ainda sem resposta — caixa principal, solicitações (14) e solicitações ocultas (6) conferidas, nenhum thread do fadysocial; busca por "fadysocial" nas mensagens só retorna a conta, sem thread de DM.
- **Caveat:** Tempos (34 vs 16 min) e 177/177 testes são os números do criador.

### 90. IA offline sem censura num só app desktop: Locally Uncensored — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/Dgxl3b8CUPf/
- **What it teaches:** App desktop gratuito "Locally Uncensored": chat, imagem, vídeo e agente de código num só lugar, 100% offline, sem Docker, sem comandos de terminal, sem servidores na nuvem e sem assinatura.
- **Key takeaways:** Um app nativo (Windows/Linux em primeiro lugar), modo local, sem recusas nem filtros de censura; chat local roda com 8 GB de RAM, imagens pedem 6–8 GB de VRAM e vídeo local 12+ GB de VRAM.
- **Useful for Claude Code:** Estúdio de IA local e gratuito para chat, imagem, vídeo e código sem depender de nuvem.
- **Gated info:** Palavra-chave UNFILTERED comentada; segui o criador para destravar e des-segui em seguida (verificado). Repo https://github.com/PurpleDoubleD/locally-uncensored (v3.1.6, AGPL-3.0, 6.100+ stars) e guia em PDF de 6 páginas (9/dez/2026) — https://drive.google.com/file/d/1hj7Q-ELLEAq3tWCO3Nvi-zD9-Jrsqtyj/view . Instalação em 3 passos: baixar a v3.1.6 nos GitHub Releases; assistente de primeira execução que detecta Ollama/LM Studio ou instala LU Engine + ComfyUI num clique; escolher o modelo inicial no Model Manager. Modelos citados: chat 3B–8B (Llama 3.1 8B Abliterated, Hermes 3 8B); visão+raciocínio 12 GB VRAM (Qwen 3.8 27B Uncensored, Gemma 4 12B Heretic); imagens (Juggernaut XL V9, FLUX.1 schnell/dev, FLUX 2 Klein 4B); vídeo (FramePack F1, Wan 2.1 14B FP8, Wan 2.2 TI2V 5B, LTX 2.3). 4 fluxos: chat sem recusas (modelos abliterated, importação de exports do ChatGPT/Claude/Gemini, RAG offline, comparação lado a lado); Create (ComfyUI auto-instalado; texto-para-imagem, inpainting, remoção de fundo, imagem-para-vídeo, controle de movimento, música ACE Step 1.5 Turbo, Character Studio LoRA); agente de código diff-first (mapeia o repo, propõe edições linha a linha, mostra o diff antes de aplicar, roda a suíte de testes, arquivo .lurules por projeto); conexão com engines existentes (detecta Ollama, LM Studio, Jan, llama.cpp, vLLM; API local OpenAI-compatível na porta 8129). Windows 10/11 (NVIDIA CUDA, AMD RX 7000/9000), Linux (CUDA, AMD ROCm RX 6800+), macOS Apple Silicon 14+ beta; Intel Macs sem suporte.
### 91. 5 skills que ensinam o Claude e o Codex a fazer jogos reais de Roblox — @luisgroblox_us
- **Source:** https://www.instagram.com/reel/Dgxmz5dBEp-/
- **What it teaches:** O Claude "não é burro, só não tinha as skills": 5 skills que ensinam Claude e Codex a fazer jogos de Roblox de verdade; preço de lançamento US$ 9,99 até 31/dez, link na bio.
- **Key takeaways:** Sem as skills, o Claude faz UI com cara de IA (exemplo do vídeo: a interface inteira num gradiente roxo); com as skills, o resultado parece jogo profissional.
- **Useful for Claude Code:** Skills de domínio como ponte entre modelo generalista e produção de jogos.
### 92. Gaussian-Splat-Lite: renderer de Gaussian Splatting para Three.js — @koshurai.official
- **Source:** https://www.instagram.com/reel/DgxpTcsSoVt/
- **What it teaches:** Gaussian-Splat-Lite é um renderer de Gaussian Splatting de alta performance para Three.js, com WebGPU e WebGL2, streaming e LOD. Suporta os formatos PLY, SPZ, SOG e RAD.
- **Key takeaways:** Splats gaussianos direto no navegador com streaming; performance para cenas 3D pesadas na web.
- **Useful for Claude Code:** Renderização de cenas capturadas (Gaussian Splatting) em páginas e jogos web com Three.js.
### 93. 10 estilos de animação no Blender com uma skill — @zappu.ren
- **Source:** https://www.instagram.com/reel/Dgxx-9RyWKo/
- **What it teaches:** Uma skill, dez visuais: mais de 50 estilos de animação no Blender (o vídeo mostra 10: Ricks' Clips, Gouache, Minecraft, Body-cam, Kurzgesagt, X-Ray, ASCII, PS1 Low-Poly, Miniature e Silver Statue).
- **Key takeaways:** A skill aplica o estilo à cena sem refazer o trabalho; cada estilo muda o visual inteiro da animação.
- **Useful for Claude Code:** Prototipagem rápida de visuais de animação e testes de estilo para jogos e vídeos.
- **Gated info:** Palavra-chave BLENDER comentada; informação entregue direto pelo bot, sem follow: https://skills.zappu.ren/p/master-blender-skill ("Master Blender Skill | zappu").
### 94. ARENA: 100 Claudes brigando até sobrar a melhor resposta — @yannpratali.ai
- **Source:** https://www.instagram.com/reel/DgvbHbMhO1C/
- **What it teaches:** Skill gratuita que coloca 100 Claudes para competir em duelos até restar a melhor resposta (comando /arena), com modo rápido de 16 Claudes; 1.000+ stars no GitHub. Cada Claude usa uma estratégia de raciocínio diferente (primeiros princípios, por analogia, contra-exemplo; rascunho→revisão, passo a passo, teste primeiro; atacar o caso extremo, simplificar ao máximo, começar pelo fim) — 15×12×12 = 2.160 combinações. O juiz avalia correção (20), completude (20), robustez (20), especificidade (15) e clareza (10).
- **Key takeaways:** Torneio de agentes como forma de elevar a qualidade da resposta sem depender de um único modelo.
- **Useful for Claude Code:** Técnica de ensemble/torneio para tarefas em que a qualidade da resposta compensa o custo extra.
- **Gated info:** Palavra-chave ARENA comentada; até 16h33 o bot ainda não havia respondido — verificar no próximo lote.
- **Caveat:** Os 1.000+ stars e as 2.160 combinações são os números do criador.
### 95. Deixei o Claude rodar meu Instagram por 1 mês — @omarontape
- **Source:** https://www.instagram.com/reel/DgxxLSChw4Y/
- **What it teaches:** O criador deixou o Claude operar o Instagram dele por um mês, com a meta de 20.000 novos seguidores (ou pararia de pagar pelo Claude). Às 7h o Claude mandava os vídeos em alta no nicho, reescrevia na voz dele, editava e publicava; resultado de 1 a 28/nov: 7,2M de visualizações e 31,7 mil novos seguidores.
- **Key takeaways:** Agente com rotina diária (achar o que está em alta → reescrever na voz do criador → editar → publicar) e acompanhamento de notificações; a única parada foi um bloqueio do Instagram.
- **Useful for Claude Code:** Exemplo real de agente autônomo com rotina, voz personalizada e métricas — e do limite imposto pela plataforma.
- **Gated info:** Palavra-chave KIT comentada; até 16h33 o bot ainda não havia respondido — verificar no próximo lote.
- **Caveat:** Os 7,2M de visualizações e 31,7 mil seguidores são os números do criador.
### 96. Sistema de parkour em Unreal para demo de investidor — @prod.saba
- **Source:** https://www.instagram.com/reel/DgxpSRNzjX3/
- **What it teaches:** O criador construiu um sistema de parkour em Unreal Engine para a demo de investidor de um cliente (estúdio financiado pagou pelo trabalho) e pergunta: "A funded studio paid for this. Would you approve it?"
- **Key takeaways:** Movimentação de parkour como peça de demonstração para investidores; o vídeo mostra o sistema em ação no nível.
- **Useful for Claude Code:** Referência de game feel e de como apresentar sistemas de movimento num vertical slice.
### 97. SubQ Savant: arquitetura que tenta substituir os Transformers, 20x mais barata que o Claude Sonnet — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/DgxNv9IBOYn/
- **What it teaches:** A Subquadratic lançou o SubQ Savant (subq-savant-1.4), LLM não-Transformer construído sobre Subquadratic Sparse Attention (SSA), com janela de contexto de 4 milhões de tokens, US$ 0,10 por milhão de tokens de entrada e US$ 0,50 de saída, cerca de 20x mais barato que o Claude Sonnet, sem taxa extra de contexto longo; saída medida de 386 tokens/segundo e primeiro token em menos de 45s mesmo com 4M de contexto. Dá para jogar codebases inteiros e dezenas de livros num só prompt.
- **Key takeaways:** Atenção esparsa subquadrática escala de forma linear até 4M de tokens; custo e contexto mudam o que cabe num prompt.
- **Useful for Claude Code:** Modelo barato de contexto gigante para auditorias de repo inteiro e análise de documentos longos.
- **Gated info:** Palavra-chave SAVANT comentada; segui o criador para destravar e des-segui em seguida (verificado — segundo ciclo com o mesmo criador). Guia em PDF de 8 páginas (9/dez/2026) — https://drive.google.com/file/d/1izibmaRdemt5ivI1DFEvqzd8EfkB6jOe/view . API OpenAI-compatível em https://api.subq.ai/v1, modelo subq-savant-1.4, chave no dashboard em https://subq.ai. Setup em 5 passos: conta e créditos; instalar o SDK; chave; teste com subq-savant-1.4 e 1.000 tokens de saída; prompt de repositório. Benchmarks: 386 tok/s de saída, 92,6% RULER com 4M de tokens, 66,4% DeepSWE, AA-LCR 84,5 vs 82,2. Tabela de preços: entrada US$ 0,10 vs US$ 2,00 (20x menor), saída US$ 0,50 vs US$ 10,00 (20x menor), cache US$ 0,01 vs US$ 0,10 (10x menor), contexto 4M vs 200K–1M. Janela cheia de 4M custa ~US$ 0,40 sem cache (US$ 0,04 com cache). Script Python de empacotamento de repo (git ls-files, extensões .py/.ts/.tsx/.js/.md/.json/.sql). Onde o Savant vence: auditorias de repo inteiro, 20–50 livros/processos numa query, logs de memória de agentes. Manter Claude Sonnet/Opus para arquitetura final de alto risco ou refactors cirúrgicos de um arquivo (DeepSWE maior em edições curtas: 71,0% vs 66,4%).
- **Caveat:** Preços e benchmarks são os reportados pelo fornecedor (subq.ai e anúncio de Alex Whedon, dez/2026); conferir preço e limites no dashboard antes de jobs em volume.
### 98. pixelfx: 244 efeitos de jogo em vídeo, open source — @iasansabonnement
- **Source:** https://www.instagram.com/reel/DgxpA4aD3La/
- **What it teaches:** O pixelfx (autor: Ape) chegou a 11 mil estrelas em 5 semanas: são 244 efeitos de jogo (fogo, explosões, gelo, relâmpago, magia, clima, criaturas), com wind-up, hit freeze e recoloração.
- **Key takeaways:** Biblioteca de VFX em pixel art pronta para jogos, com variações e controle de timing de impacto.
- **Useful for Claude Code:** Efeitos visuais prontos para prototipar e polir combate e ambiente sem desenhar cada efeito do zero.
- **Caveat:** As 11 mil estrelas em 5 semanas são os números do criador.
### 99. Black Falcon é o HappyWan: nº 1 na Arena de vídeo do Higgsfield — @chase.h.ai
- **Source:** https://www.instagram.com/reel/Dgvie67hqvI/
- **What it teaches:** O modelo misterioso Black Falcon lidera a Arena de vídeo do Higgsfield (1.193 pontos, contra 1.134 do Seedance 2.5 e 1.029 do Seedance 2.0): é o HappyWan, 2,5x mais barato que o Seedance 2.5, vídeos de até 45 segundos e até 50 imagens de referência + 10 vídeos de referência. Roda dentro do Claude: Configurações → Conectores → Adicionar conector customizado, nome Higgsfield, colar https://mcp.higgsfield.ai/mcp, entrar e pedir um vídeo ao Claude.
- **Key takeaways:** O conector customizado roda na nuvem da Anthropic, não no laptop — a URL do MCP precisa ser pública (um servidor em localhost exige a configuração local do Claude Desktop).
- **Useful for Claude Code:** Gerar vídeo por IA direto no Claude via MCP, com custo menor que o Seedance.
- **Gated info:** Palavra-chave WAN comentada; segui o criador para destravar e des-segui em seguida (verificado). A mensagem do bot revelou que Black Falcon é o HappyWan e o link de setup resolveu para https://higgsfield.ai/mcp (página do MCP do Higgsfield, com skills — incluindo Blender: modelar e renderizar no Blender com o Claude, animações, Destruction-Studio, Exploded-view, Scene-Builder, Cartoon-shaders — e a lista de modelos de vídeo: Seedance 2.5, Seedance 2.0, Kling 4.0, HappyWan, Veo 3.1, MAGI-2, Wan 3.0; e de imagem: Nano Banana 3, GPT Image 2.6, Seedream 5.5, Flux 3.1).
- **Caveat:** Os 1.193 pontos e o "2,5x mais barato" são os números do criador/arena.

### 100. O tio não trabalha, ele só pergunta ao Claude (Claude + Higgsfield MCP) — @agentcinder
- **Source:** https://www.instagram.com/reel/DgvkecNSxtx/
- **What it teaches:** Skit 3D em que o tio "não trabalha, só pergunta ao Claude": o Claude, conectado ao MCP do Higgsfield, fez o vídeo dentro do vídeo.
- **Key takeaways:** O fluxo é pedir ao Claude para gerar vídeo via Higgsfield MCP em vez de montar o vídeo na mão.
- **Useful for Claude Code:** Exemplo de geração de vídeo por agente dentro do Claude via MCP.
- **Gated info:** Palavra-chave TAB comentada; informação entregue direto pelo bot, sem follow. O workflow é "Use the Higgsfield MCP to make a 10-second MAGI-2 video of [your scene], in the style of [your animation or brand]" — troque os colchetes pela sua ideia e o Claude faz o resto. Link https://higgsfield.ai/ (na página, a Arena atualizada mostra HappyWan com 1.203 pontos e 67,9% de vitórias, Seedance 2.5 com 1.145, Seedance 2.0 com 1.041, MAGI-2 com 1.037, Wan 3.0 com 965, FLUX 3.1 Video com 914, Kling 4.0 com 885 e MiniMax H3 com 810).
- **Caveat:** Os pontos da Arena são os números da página/criador.
### 101. Um esboço Ronin virou uma cena de jogo inteira com Claude — @ai.with.andrew
- **Source:** https://www.instagram.com/reel/DgxiyHspO37/
- **What it teaches:** Um esboço do Ronin virou uma cena de jogo inteira com o Claude, em passos: 1) construir o modelo, detalhe por detalhe; 2) construir o nível, com o Ronin correndo; 3) travar o visual (paleta, luz e materiais).
- **Key takeaways:** Fluxo de cena de jogo em três etapas — modelo, nível e visual travado — guiado pelo Claude.
- **Useful for Claude Code:** Pipeline de cena jogável a partir de um esboço, com o modelo orquestrando modelo 3D, nível e direção de arte.
- **Gated info:** Palavra-chave WORKFLOW comentada; até 16h44 o bot ainda não havia respondido — verificar no próximo lote.
### 102. Seu jogo de Roblox tem zero jogadores? Roube esses 3 truques — @yelik.dev
- **Source:** https://www.instagram.com/reel/Dgxh7GEIVoe/
- **What it teaches:** 1) Thumbnail: um rosto grande + um objeto grande, legível em um segundo. 2) Nome: usar um padrão que as pessoas já buscam ("Grow a…", "Steal a…") — copiar o padrão, não o jogo. 3) Amigos: bônus quando um amigo entra. O playbook do criador tem 97 truques como esses, link na bio.
- **Key takeaways:** Descobribilidade de jogo Roblox é thumbnail + nome pesquisável + convite de amigos.
- **Useful for Claude Code:** Três alavancas de crescimento que não dependem de mudar o jogo.
### 103. Riva Aquarama no Lago Como: mesmo prompt, Seedance 2.5 vs HappyWan — @_sebmakesads
- **Source:** https://www.instagram.com/reel/DgxVMqIT3z6/
- **What it teaches:** Um Riva Aquarama deslizando pelo Lago Como, o mesmo prompt nos dois modelos: em 1080p, o HappyWan sai cerca de 2,5x mais barato que o Seedance 2.5 (ex.: 85 vs 34,7 créditos num dos planos mostrados na tela). Feito no Higgsfield.
- **Key takeaways:** Comparar modelos no mesmo prompt e no mesmo plano mostra o custo real por clipe; o previz foi feito no Blender.
- **Useful for Claude Code:** Teste A/B de custo entre modelos de vídeo antes de escalar produção.
- **Gated info:** Palavra-chave RIVA comentada; o bot apontou para a comunidade gratuita "The Ad Room" (https://www.skool.com/frame-lab-9954, 141 membros) — o prompt completo, as sheets do Riva/motorista/ferry, as plates do Lago Como, o previz do Blender e o breakdown estão no Classroom da comunidade ("New drop: RIVA — Riva Aquarama on Lake Como, one take — Blender previz → Seedance 2.5 vs Happy Wan, same prompt"). Entrar na comunidade exige conta no Skool; não criei conta nem entrei.
- **Caveat:** Os 85 vs 34,7 créditos são os números do criador.
### 104. 13 skills grátis que fazem do Claude o social media do seu perfil — @nicola.om
- **Source:** https://www.instagram.com/reel/DgxbTuxTBVA/
- **What it teaches:** Pacote grátis com 13 skills para o Claude tocar o Instagram, cada uma com sua função (ex.: roteiro de Reels com nota para o gancho). Quem comenta recebe o link do repositório no GitHub, a frase que instala tudo no Claude e as 13 skills explicadas em uma linha.
- **Key takeaways:** Skills de conteúdo (roteiro, legenda, carrossel, stories, perfil, plano, comentários, DMs, reaproveitamento e auditoria) operando sobre o perfil.
- **Useful for Claude Code:** Kit de automação de conteúdo com o Claude como social media, com voz própria configurável.
- **Gated info:** Palavra-chave INSTAGRAM comentada; segui o criador para destravar e des-segui em seguida (verificado). Página completa https://hub.nicochat.com/instagram ("/INSTAGRAM: 13 SKILLS GRÁTIS QUE FAZEM DO CLAUDE O SOCIAL MEDIA DO SEU PERFIL", 19/nov/2026, 9 blocos para copiar). Instalação: repositório https://github.com/Jakeschincariol/instagram-agent-skill — colar no Claude Code, ou via plugin (/plugin marketplace add Jakeschincariol/instagram-agent-skill, depois /plugin install instagram-agent); sem Claude Code, copiar o SKILL.md do repo para um chat do Claude. Requisitos: Claude (melhor no Claude Code), Python 3 para 5 ferramentas (hook score, script timing, caption review…), sem cadastro, sem chave e sem login no Instagram. Ensinar a voz (5 min): copiar templates/voice.md para ~/.claude/instagram/voice.md com perfil, nicho e público. As 13 skills: /ig-reel (ideia → Reels, opções de gancho com nota, a partir de 26 fórmulas, roteiro falado), /ig-viral (acha os Reels de melhor desempenho no nicho e monta arquivo de referência), /ig-caption (escreve/revisa legenda, mostra o que aparece antes do "mais"), /ig-carousel (plano de carrossel: capa, texto dos slides, imagens), /ig-story (sequência de stories do dia), /ig-profile (pontua o perfil de 0 a 100 em 12 critérios e reescreve os pontos fracos), /ig-plan (plano semanal: o quê, quando, formato, com quem engajar), /ig-human (tira o aspecto de IA do texto e dá nota), /ig-comment (comentários para outros perfis do nicho), /ig-reply (separa os comentários que valem resposta e escreve rascunhos), /ig-dm (DMs: entrega por palavra-chave, primeira mensagem, proposta de parceria), /ig-repurpose (vídeo longo/podcast/newsletter → uma semana de posts), /ig-audit (analisa o que você postou e mostra o que está acima da média). A mais forte é a /ig-viral (compara as visualizações de cada Reel com a média do perfil, não com a média dos outros; olha via navegador conectado ao Claude, ex. Claude no Chrome, em ritmo humano). Importante: as skills não postam nem respondem por você — você revisa, copia e publica; automação que posta/comenta/DMs pelo navegador viola as regras do Instagram (a exceção é a resposta automática em DM quando alguém comenta uma palavra-chave, como esta). Solução de problemas: /ig-reel não aparece → reiniciar o Claude Code e digitar /ig; ferramenta Python falhou → checar python3 --version; texto com cara de IA → preencher melhor o voice.md e passar pelo /ig-human.
### 105. Rust é a linguagem que mais cresce porque os agentes de IA impulsionam a mudança — @sticktheory20
- **Source:** https://www.instagram.com/reel/Dgw_yutuUnp/
- **What it teaches:** Ferramenta gratuita e open source "rust-anything" (https://github.com/erkamyaman/rust-anything, 9.000+ stars): traz Rust para qualquer código, 20x mais rápido (2 min → 7 s).
- **Key takeaways:** Python mais lento e com mais RAM vs Rust extremamente rápido e com pouca RAM; partes centrais do GitHub Copilot já rodam em Rust.
- **Useful for Claude Code:** Ferramenta para acelerar código com Rust sem reescrever tudo, aproveitando a onda de agentes de IA que favorecem Rust.
- **Caveat:** Os "20x mais rápido" e 9.000+ stars são os números do criador.
### 106. Se eu começasse Roblox hoje, do zero, com IA — @luisgroblox_us
- **Source:** https://www.instagram.com/reel/DgxdNqwRQxs/
- **What it teaches:** "If I started Roblox today, from zero, with AI, this is all I'd set up": Claude dentro do Studio via MCP, Blender conectado, as skills, um gerador de efeitos, e você decidindo o jogo. Link na bio, preço de lançamento US$ 9,99 até 31/dez.
- **Key takeaways:** O setup mínimo de IA para começar em Roblox é Claude no Studio (MCP) + Blender + skills + gerador de efeitos.
- **Useful for Claude Code:** Stack inicial completa para criar jogos com IA do zero.
### 107. Yokohama real no Blender em 20 segundos — @conceptstudio3d
- **Source:** https://www.instagram.com/reel/DgxUYJGhYm5/
- **What it teaches:** Yokohama real no Blender: você escolhe Minato Mirai direto no mapa (um retângulo, um caminho ou um raio ao redor da baía) e o plugin importa a cidade; modelar uma orla assim à mão levaria semanas de fotos de referência — aqui foram 20 segundos (o vídeo marca 14,2 s e 20,5 s em 2x, relógio real). Painel Concept Studio OSM: Minato Mirai, raio de 0,50 km, latitude 35.450986, longitude 139.631189, área 1,13 km², terreno texturizado 3D do Google, mesh do Concept Studio, Cesium ion, OpenStreetMap, fotogrametria, estudo de sol e sombra.
- **Key takeaways:** Cidades reais no Blender a partir de dados de mapa, em segundos, prontas para estudo de sol/sombra e fotogrametria.
- **Useful for Claude Code:** Prototipagem de cenas urbanas reais para jogos e visualização.
- **Gated info:** Palavra-chave CONCEPT comentada; até 16h44 o bot ainda não havia respondido — verificar no próximo lote.
### 108. Graphify: o Claude de US$ 20 vira US$ 200? Testei — veredicto: pular — @luisrodrigues.ai
- **Source:** https://www.instagram.com/reel/DgxX0RSuAFn/
- **What it teaches:** "Keep or Skip? Graphify": um reel viral diz que essa ferramenta gratuita transforma o plano de US$ 20 do Claude num de US$ 200. O criador testou no próprio projeto e ficou mais caro do que sem a ferramenta. Veredicto: pular.
- **Key takeaways:** A promessa era de economia, o teste real mostrou custo maior; o vídeo pede para comentar GRAPH para receber o repo e rodar o teste.
- **Useful for Claude Code:** Teste independente que desmente uma promessa viral de economia — vale testar no próprio projeto antes de adotar.
- **Gated info:** Palavra-chave GRAPH comentada; NÃO recuperado — após o follow, o bot pediu e-mail ("Great, just drop your email, and I'll send it right away"); nenhum e-mail enviado. Travado atrás de cadastro de e-mail (regra do Pedro: ignorar e des-seguir).
- **See also #71:** Graphify appears in the RESEARCH row of the 30-plugin list in #71.
### 109. Sill: qualquer janela do Mac no iPhone e iPad — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/DgxcfhUNH-d/
- **What it teaches:** O Sill transmite qualquer janela do Mac (ou o desktop inteiro) para o iPhone e iPad: o Mac faz o trabalho e o aparelho mostra a imagem, com teclas e trackpad embutidos, sem conta. Funciona no mesmo Wi-Fi, por cabo USB ou fora de casa (com VPN própria). Grátis e open source; o Claude é creditado como co-autor em 80 dos últimos 100 commits do projeto.
- **Key takeaways:** Usar apps de Mac no iPhone/iPad sem instalar nada neles; o aparelho vira controle do Mac.
- **Useful for Claude Code:** Trabalhar no Mac a partir do iPad/iPhone e exemplo de projeto open source construído com Claude.
- **Gated info:** Palavra-chave SILL comentada; segui o criador para destravar e des-segui em seguida (verificado — terceiro ciclo com o mesmo criador). Guia em PDF de 13 páginas (9/dez/2026) — https://drive.google.com/file/d/1ykqcSHXv1VNfO7hOwubGbQLtLav_-03J/view . Sill é grátis, open source Apache-2.0, repo https://github.com/Saffsanity/sill, sem conta, sem servidor, sem anúncios/rastreamento/assinatura; transmite via ScreenCaptureKit, vídeo HEVC no codificador de hardware do Mac, conexão direta criptografada TLS 1.3; até 120 fps em telas ProMotion; entradas: toques/cliques, rolagem com inércia, trackpad na tela, teclas, Apple Pencil como ponteiro. Requisitos: Mac com Apple Silicon ou Intel, macOS 14+, iPhone/iPad com iOS/iPadOS 17+; conexão: mesma rede, cabo USB ou Direct Wireless; fora de casa: VPN própria (ex. Tailscale) com Remote Access ligado. Instalação: brew install --cask saffsanity/sill/sill, ou baixar em getsill.app/download (a versão de Mac vem do site, não da Mac App Store, porque o display virtual usa uma API privada do macOS); app de iPhone/iPad grátis na App Store ("Sill, Mac Streaming"). Permissões no Mac: Screen Recording, Accessibility, Local Network (macOS 15+); no aparelho: Local Network e câmera para o código de pareamento. Pareamento único: abrir o Sill nos dois, tocar no Mac na tela do aparelho e escanear o código (ou digitar os 12 dígitos; por USB pareia sozinho); chaves fixadas, dá para remover o aparelho em Settings > Devices no Mac. Uso: barra de miniaturas de janelas, desktop inteiro, layout de iPhone (imagem em cima, teclas/trackpad embaixo), gestos (segurar+mover arrasta, levantar para clique direito, 3 dedos Mission Control/Spaces, pinça zoom 5x), clipboard compartilhado nos dois sentidos, envio de arquivos/fotos para Downloads/Sill no Mac (0.7.0+), som do Mac toca no aparelho (beta ligado por padrão). Ajustes: qualidade/resolução (Retina/Standard), taxa de quadros 60/120 fps (120 fps custa o dobro; qualidades mais altas pedem USB ou Wi-Fi muito rápido), display virtual ligado, Touch Mode (a tela inteira vira trackpad do Mac), privacidade no Mac (escurecer a tela do Mac enquanto um aparelho usa, travar o Mac quando o último aparelho sai — ambos desligados por padrão). Fora de casa: Remote Access desligado por padrão; ligar e parear em casa primeiro, colocar os dois na VPN, ligar o Remote Access nas configurações do Sill no Mac, conectar uma vez em casa com o Remote Access ligado (o aparelho aprende a rota); manter o Mac acordado (o Sill pode não acordá-lo; Launch at Login abre após reiniciar quando alguém entra). Correções: aparelho não acha o Mac (mesma rede, Local Network permitido nos dois, USB ou Direct Wireless); imagem com lag (abaixar a qualidade ou usar cabo); toques não funcionam (Accessibility não concedida — permitir de novo); "Update Sill" (app do Mac desatualizado); janela sumida da tela do Mac (display virtual — volta quando parar o streaming). Como o Claude foi usado: histórico lido em 9/dez/2026 credita o Claude como co-autor em 80 dos últimos 100 commits na branch padrão; o repo mantém CLAUDE.md com convenções — só Swift e frameworks Apple, sem dependências de terceiros, nada que precise de servidor, latência antes da qualidade de imagem; o script de testes roda as mesmas checagens puras do CI em ~5 min sem aparelho; o padrão é regras escritas claras + checagens rápidas, deixando o Claude fazer muito enquanto o projeto se mantém consistente. Números (9/dez/2026): 5.374 stars, release 0.7.0 no dia, 4.9 na App Store a partir de 88 avaliações nos EUA. Baixar só em getsill.app, releases do GitHub, tap do Homebrew e App Store.
- **Caveat:** Os 5.374 stars e 4.9 na App Store são os números do guia (9/dez/2026).

### 110. Três níveis de auto-melhoria do Claude (AUTO) — @austin.marchese
- **Source:** https://www.instagram.com/reel/Dgxl2_ppSbN/
- **What it teaches:** Três níveis de auto-melhoria do Claude. Nível 1, Melhoria Ativa: ao corrigir algo, dizer "Enhance my setup so I don't have to make this correction again". Nível 2, Melhoria Proativa: um plugin revisa as sessões, sugere melhorias e espera sua aprovação (aprovar/recusar). Nível 3, totalmente automático: sem aprovação, o setup desvia do objetivo com o tempo ("you could end up with a weird setup"). A "Goldilocks zone" é o nível 2.
- **Key takeaways:** Auto-melhoria do setup com aprovação humana no loop (nível 2) é o ponto certo; automático demais desvia do objetivo.
- **Useful for Claude Code:** Padrão de setup de Claude que se auto-melhora com o humano aprovando cada mudança.
- **Gated info:** Palavra-chave AUTO comentada; o bot travou atrás de follow — segui o @austin.marchese, destravei e deixei de seguir imediatamente (verificado: perfil voltou a mostrar "Seguir", 30,1 mil seguidores). Recurso: https://www.buildpartner.ai/ — "Turn Claude into a system that improves itself" (6.835 membros, criado por Austin Marchese): o plugin lê as conversas do Claude no computador, identifica o que ele errou e sugere a correção; cada correção vira uma regra/skill, com aprovação do usuário; ferramentas Expert Advice, Web Research, Social Intel e BuildPad. Setup com um prompt, sem código: e-mail + código de 6 dígitos enviado por e-mail, copiar o prompt, colar no Claude Code, recarregar plugins. O setup exige e-mail — nenhum e-mail foi enviado. Preços: sistema gratuito; Starter US$ 19,99/mês; Pro US$ 49,99/mês.
### 111. O pior problema do Claude Code é que ele esquece tudo a cada sessão (WORD) — @hi_alfred
- **Source:** https://www.instagram.com/reel/DgxocTqSeM7/
- **What it teaches:** "THE #1 WORST THING ABOUT CLAUDE": o pior problema do Claude Code não é o limite de uso nem ele concordar sempre; é que a cada nova sessão ele esquece tudo sobre seus projetos. O setup completo é um "vault" (pasta de notas).
- **Key takeaways:** Memória persistente para sessões do Claude Code via pasta de notas local (Raw + Wiki + CLAUDE.md).
- **Useful for Claude Code:** Setup de memória persistente para o Claude Code, com prompt pronto para copiar.
- **Gated info:** Palavra-chave WORD comentada; RECUPERADO sem follow e sem e-mail — o bot enviou https://mipon.co/prompts/obsidian-context ("The full setup: give Claude Code a place to look things up"). Um prompt que cria uma pasta de notas (Vault, em Documents) para que novas sessões do Claude Code consultem projetos e regras em vez de começar do zero. Requisitos: Claude Code no computador (plano pago — Pro é o mais barato que inclui; o plano grátis não inclui) e, opcionalmente, Obsidian (app gratuito de notas; pode pular — o Claude lê a pasta direto). Cerca de 10 minutos. Passos: criar a pasta "Vault", abrir o Claude Code nela (app desktop, aba Code, entrada Local, ou terminal: cd ~/Documents/Vault e depois claude), colar o prompt. O prompt tem 6 passos: 1) verificar o ambiente; 2) criar Raw, Wiki e Wiki/index.md com um OK; 3) abrir o vault no Obsidian (ou dizer "skip"); 4) escrever o CLAUDE.md com o usuário (projetos, regras, erros já corrigidos — máx. 50 linhas); 5) transformar uma nota em páginas Wiki; 6) provar numa nova sessão com uma pergunta-teste. Hábito depois: colocar nota nova em Raw e dizer "process the new notes". Ressalvas: não lembra sozinho (a Wiki só cresce quando você pede); só funciona em sessões abertas nessa pasta; o que o Claude lê é enviado à Anthropic. Ideia inspirada no "LLM Wiki" de Andrej Karpathy (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).
- **Prompt completo (copiar e colar no Claude Code):**

```text
Set up a notes folder with me, so that a new Claude Code session can look up my projects and my rules instead of starting from zero. What I want at the end, and nothing more: - One folder on my computer, called a vault. I read it in Obsidian, a free notes app. You read it from Claude Code. - Two folders inside it: Raw, for my notes, and Wiki, where you turn my notes into short pages you can look up later. - One file called CLAUDE.md in the main vault folder, with my rules. - One first note turned into Wiki pages, and a test in a new session so I can see it work. I do not need an API key or any code for this. I only need Claude Code and, if I want it, Obsidian. HOW TO WORK WITH ME - Assume I am not technical. Use plain words and short messages, and explain a new word the first time. - One question per message, then wait. The same with steps I do myself: one step, then wait until I say 'done'. - If I say 'I don't know', choose a simple default, tell me in one line what you chose, and continue. - Before you create or change anything, show me what you will write and wait for my OK. One OK covers everything in that message. 'I don't know' is not an OK: tell me in one line what will happen and how I can undo it, and ask once more. If I still do not say yes, create nothing and do not insist. Ask me the questions of Step 4 first, then ask for that yes again, on its own, before you show me CLAUDE.md. The first time you ask, tell me that Claude Code may also show its own permission question, and that this is normal. - Never move, rename, delete or overwrite anything I already had. - Before you give me steps for an app or a website, open its current official page. If you cannot, tell me the steps may have changed. - Never ask for a password, a key or a code. If I paste one by mistake, do not write it in any file. - Say that something worked only after you checked it. - Do not save anything from this setup in your own automatic memory. The files in the vault have to do the job. STEP 1: Check where we are. Start your first message by telling me that I need no API key and no code. Can you read and create files in a folder on my own computer? A normal Claude chat or a session in the cloud cannot. If you cannot, send me one message and stop there: - This has to be pasted into Claude Code, running on my computer and opened in an empty folder or in my notes folder. - If I do not have it, the official install page is https://code.claude.com/docs/en/overview and the version without a terminal is https://code.claude.com/docs/en/desktop-quickstart. It needs a paid Claude plan; the free plan does not include it. - Give me no other steps. If you can, tell me Claude Code is already working. Look only at the names of the files and folders here, without opening my notes. The vault has to be the folder Claude Code is opened in: - If this folder is empty, I made it for this. Go to Step 2 in the same message. - If it holds my notes, do the same. My yes there also confirms that this is the right folder. - If it is something else, such as my home folder or a code project, ask me if I have a folder of notes. Then tell me how to open a new session in it, or in a new empty folder called Vault inside Documents, and paste this same text there. Stop here. STEP 2: Make the folders, with one OK. Show me the whole plan once: the full location of the vault, what you will leave alone, and what you will create: Raw, Wiki, and an empty Wiki/index.md, the list of pages. If one of these already exists, in capitals or not, use it as it is. After one yes, create them all and check them. STEP 3: Open the vault in Obsidian. Tell me that Obsidian is the comfortable way for me to write and read the notes, and that I can say 'skip': you read the folder directly, so the setup also works without it. First step, in one message: if I do not have it, download it from https://obsidian.md/download and install it; if I have it, just say 'done'. Leave this step out if you can already see that I use it. Next step: open this exact folder with 'Open folder as vault'. Obsidian's own help for this, also when it opens another vault first: https://raw.githubusercontent.com/obsidianmd/obsidian-help/master/en/Files%20and%20folders/Manage%20vaults.md STEP 4: Write CLAUDE.md with me. It is the file Claude Code reads by itself at the start of every session opened in this folder: tell me that. Then ask me, one at a time, with a short example each: 1. Which projects do I want you to stop forgetting about? One line each. 2. What do I always end up explaining again, such as how I like answers? 3. Is there a mistake we already fixed that should not come back? Then show me the complete file and wait for my OK. Use only my answers. If I had none for a section, write there that I can add to it later. Keep it under 50 lines and tell me why: it is read in every session, and Claude follows a short file better. Use this shape: # About this vault — This folder holds my notes. Raw is where I put them. Wiki is where you keep short pages made from them. # Before you answer — Read Wiki/index.md first. Then open the pages that fit my question. - If the answer is not in Wiki, look in Raw, then in the rest of this folder. If it is not there either, say so. Do not guess. - Tell me which page or note the answer came from. # When I say 'process the new notes' — Find the notes in Raw that are not listed as processed in Wiki/index.md. - Read them. Never change, move or delete anything in Raw. - Write one short page in Wiki for each topic, in plain words. If a page about it exists, update that page. - Use only what the notes say. If two notes disagree, write down both and tell me. - At the end of each page, name the note it came from. - Update Wiki/index.md: one line for each page, and the list of processed notes. - Never copy passwords or keys into Wiki. # My projects / # My rules / # Mistakes we already fixed. If there is already a CLAUDE.md, keep every line of it, show me only the lines you want to add, and add them after my OK. If something in it disagrees with them, let me decide. STEP 5: Turn one note into Wiki pages. In one message, tell me that whatever you read is sent to Anthropic, the company that makes Claude, so I should leave out passwords and anything private, and ask me if I have a note to start with: a meeting, an idea, anything about one project. - If I do, tell me how to put a copy of it in Raw and wait until I say 'done'. If it is already in the vault, offer to copy it to Raw and leave the original where it is. - If I do not, make one up: Raw/SAMPLE note.md. Its first line says it is a made-up sample. Invent a small project, unrelated to my real ones, with three details nobody could guess: a name, a date, and a decision with its reason. Then process that note the way CLAUDE.md says: one or two pages, plus Wiki/index.md. Pages made from the sample have SAMPLE at the start of their name and say it at the top. Show me all the text in one message, with the sample note if you made one, and save it after one OK. STEP 6: Prove it, in a new session. Do this as soon as the pages are saved. I have to close this session, so put everything I need in ONE last message. Start by telling me to copy it somewhere outside the vault, and that the new pages are in Obsidian if I use it. Then, in this order: 1. The test. One question about a detail that is in the Wiki and is not in CLAUDE.md, alone in its own block. Tell me to paste only that, because this message also holds the answer. Then how to open a new session in the vault folder, with its full location, in the terminal or the desktop app (if you cannot tell which one I use, give both, short). 2. What should happen: the answer I should get, and that Claude names the page it came from. 3. If it does not: check that the new session was opened in the vault folder. Then say 'Read CLAUDE.md and Wiki/index.md, then answer again.' 4. The one habit: drop a note in Raw, open Claude Code in this folder, and say 'process the new notes'. A new note each time, because a note that was already processed is skipped. 5. What this does not do. It does not remember by itself: what we say in a chat is gone unless it is in a note or in CLAUDE.md. The Wiki grows only when I ask. It works only in sessions opened in this folder. Claude can still miss something, so I check the note for anything important. If we used the sample, add that I can delete it and its pages whenever I want.
```
### 112. O Claude cria, agenda e posta seus reels (REELS) — @oclaudin.ia
- **Source:** https://www.instagram.com/reel/DgxiEgiTlSH/
- **What it teaches:** O Claude cria, agenda e posta seus reels: a ferramenta se chama Ootto. Conecta no Claude e manda o site, o Instagram ou os vídeos; o Claude transforma em reels; nada vai ao ar sem aprovação; depois de aprovar, agenda e posta; depois lê visualizações, curtidas e comentários e sugere o próximo passo.
- **Key takeaways:** Pipeline de Reels com o Claude, com aprovação humana antes de publicar.
- **Useful for Claude Code:** Automação de conteúdo com o Claude e aprovação humana no loop.
- **Gated info:** Palavra-chave REELS comentada; o vídeo também pede para seguir o @oclaudin.ia (não segui — só comentei a palavra-chave). Bot ainda não respondeu (verificado 19h59 em caixa principal e solicitações) — verificar no próximo lote.
### 113. 10 repos 3D gratuitos — @beinginvested
- **Source:** https://www.instagram.com/reel/Dgxmr5LzgJ7/
- **What it teaches:** "Imagine a fully detailed mechanical snake from one AI prompt": uma cobra mecânica detalhada "de um prompt". Lista 10 repos 3D gratuitos: Blender MCP, Hunyuan3D-2, TRELLIS, TripoSR, Three.js, React Three Fiber, drei, gsplat, Meshroom, Remotion.
- **Key takeaways:** Pipeline 3D/IA: texto-para-3D, Gaussian Splatting, fotogrametria e 3D na web.
- **Useful for Claude Code:** Shortlist de repos 3D para geração de assets com IA.
- **Caveat:** Ressalva do próprio autor: verificar antes de copiar — o prompt nunca é mostrado e o artigo original descreve um setup multi-bot; o post diz que o Grok Bot renderizou "from one prompt" (não verificado).
### 114. BeamDrop v4.0.0: arquivos de até 256 GB sem nuvem (BEAM) — @p4inzinteractivelabs
- **Source:** https://www.instagram.com/reel/DgxgQ2nqqKZ/
- **What it teaches:** BeamDrop v4.0.0: transfere qualquer arquivo ou pasta de até 256 GB (fotos RAW, vídeos 4K, pastas de projeto, APKs, docs) sem cabos USB e sem limites de nuvem. Sem nuvem, sem compressão, sem app no celular. Novidades da v4.0.0: até 256 GB por arquivo (qualidade total); PC-para-PC (Windows/Mac/Linux) e PC-para-celular; OS Capture Shield (OBS e screenshots mostram preto puro); modo sala com 64 dispositivos + Collect Mode para equipes e salas de aula; 12 idiomas + modo Airgap (100% offline). Gratuito e open source para sempre. Salvo na coleção Code.
- **Key takeaways:** Transferência de arquivos grandes sem nuvem, sem compressão e sem app no celular.
- **Useful for Claude Code:** Transferência de assets grandes de dev sem depender de nuvem.
- **Gated info:** Palavra-chave BEAM comentada.
- **Update 2026-12-10 — BEAM recuperado:** o bot respondeu com o link direto https://p4inz-code.github.io/beamdrop/ — "BeamDrop - Free Offline Wi-Fi & USB File Transfer (Windows, macOS, Linux)": 100% offline (LAN e USB), GNU GPL-3.0, por p4inz-code (Atharva Patil); até 256 GB por arquivo; PC-para-PC (Windows/Mac/Linux) e PC-para-celular, sem app no celular; OS Capture Shield (OBS, Discord e screenshots veem preto puro); stream direto por LAN (~94,2 MB/s, 0 bytes na nuvem); 4 estágios (Drop — arrastar e soltar até 256 GB; Pair — QR + PIN de 4 dígitos com limite de tentativas e botão de aprovação; Broadcast — Room Mode com 64 celulares e Collect Inbox com verificação SHA-256; Stream — HTTP 206 e legendas .srt/.vtt); comparação com AirDrop, LocalSend, Snapdrop e drives de nuvem; guias de workflow, playbooks para criadores, prova de segurança e downloads (Windows, macOS, Linux e Docker NAS). Nenhum follow, nenhum e-mail.
### 115. Ranking de skills de vídeo para Claude Code — @bagelunit.ai
- **Source:** https://www.instagram.com/reel/DgvfsyuvIDn/
- **What it teaches:** "Want Claude Code to make your videos?": ranking das 10 skills de vídeo para Claude Code por estrelas no GitHub (leitura de 8/dez/2026): 1. HyperFrames (HeyGen) 97.578; 2. OpenMontage 86.420; 3. Hypit 32.845; 4. Video Use 32.063; 5. Lemo Opuscar 27.160; 6. Video Shotcraft 25.890; 7. Brag 23.791; 8. OpenMotion 19.237; 9. FFmpeg Skill 15.248; 10. Stickman Video Director 10.629; fora do top 10: OpenFilm (10...). Critério: repos construídos como skill ou toolkit para Claude Code ou coding agents criarem/editar vídeo.
- **Key takeaways:** Ranking de skills de vídeo por estrelas; HyperFrames e OpenMontage lideram com folga.
- **Useful for Claude Code:** Shortlist de skills de vídeo para o Claude Code.
- **Caveat:** No vídeo, o FFmpeg Skill aparece com 13.067 estrelas na tela, diferente das 15.248 da legenda.
### 116. Effort Level: o recurso mais valioso do Claude que ninguém entende (EFFORT) — @austin.marchese
- **Source:** https://www.instagram.com/reel/DgxiRuAJ73s/
- **What it teaches:** "Effort Level" é o recurso mais valioso do Claude que ninguém entende. Ao usar o Claude, há duas configurações: o modelo (o quão inteligente a IA é) e o effort (o quanto ela deve se esforçar). O maior equívoco: achar que effort é um mínimo — na verdade é um máximo ("high effort" não significa que vai trabalhar tanto). Não adianta colocar tudo no máximo: com mais tempo, o modelo tende a usar esse tempo mesmo sem precisar. Regra geral: deixar o effort em medium e não pensar demais. Quando o Claude errar, fazer duas perguntas: 1) tinha tudo o que precisava e mesmo assim errou? O modelo não era inteligente o bastante — escolher um modelo mais esperto (no vídeo: Opus 5.5, Fable 5.5, Sonnet 5.5, Haiku 5.5). 2) Pulou um arquivo, pulou os testes ou parou no meio? Não se esforçou o bastante — subir o effort.
- **Key takeaways:** Modelo e effort são as duas alavancas: modelo errado → trocar o modelo; esforço insuficiente → subir o effort.
- **Useful for Claude Code:** Diagnóstico de falhas do Claude por alavanca (modelo vs effort) e custo/qualidade.
- **Gated info:** Palavra-chave EFFORT comentada; RECUPERADO no mesmo ciclo de follow do AUTO (#110): o bot enviou o mesmo recurso do AUTO (https://www.buildpartner.ai/) — não há um breakdown separado do EFFORT; o bot canaliza os dois para a mesma landing page. Follow + unfollow verificados (mesmo ciclo do #110).
### 117. Claude Code não vê sua tela: o APP-MAP.md — @cristiancruz
- **Source:** https://www.instagram.com/reel/DgxjyspgBve/
- **What it teaches:** "Claude Code can't see your screens": pedir para mudar "o botão da esquerda" num card de Settings obriga o Claude a buscar arquivos sem ver a tela. Solução: um feature map (APP-MAP.md), adaptado do feature map de Lauren Tan (palestra no AI Engineer Code Summit). Teste em 3/dez num app de 15 arquivos (Claude Code v2.1.332, Opus 5.5, 6 rodadas): sem o mapa, 3 buscas antes do primeiro arquivo em cada rodada, arquivo certo 3/3, média 11,8 s; com o mapa, leu o APP-MAP.md, fez 1–2 buscas (1, 2, 1), arquivo certo 3/3, média 11,0 s; nas 3 rodadas com o mapa, o Claude atualizou o APP-MAP.md sozinho, embora o CLAUDE.md só mandasse lê-lo. Formato do mapa: por tela, seção e botões (da esquerda para a direita) com o arquivo correspondente (ex.: "Home: Notifications card, buttons Mark all read, Mute..."; "Settings: Privacy card, buttons Download my data, De...").
- **Key takeaways:** Um mapa de telas/botões/arquivos reduz as buscas do Claude Code e se mantém sozinho.
- **Useful for Claude Code:** Feature map como atalho de localização para mudanças visuais no Claude Code.
### 118. Claude e ChatGPT compartilhando a mesma memória (VAULT) — @ai.gustas
- **Source:** https://www.instagram.com/reel/DgxryaHgR2V/
- **What it teaches:** "Claude and ChatGPT can now share the same memory": um vault gratuito do Obsidian e as notas ficam no próprio computador; Claude e ChatGPT compartilham a mesma memória.
- **Key takeaways:** Memória local compartilhada entre Claude e ChatGPT via Obsidian.
- **Useful for Claude Code:** Memória compartilhada entre modelos via vault local.
- **Gated info:** Palavra-chave VAULT comentada; bot ainda não respondeu (verificado 17h31 — caixa principal, solicitações (14) e solicitações ocultas (6) conferidas, nenhum thread do ai.gustas; busca por "ai.gustas" só retorna a conta, sem thread de DM).
### 119. Jogo em Godot feito só pelos comentários, dia 16 — @built.by.your.comments
- **Source:** https://www.instagram.com/reel/Dgx3aMfMV2v/
- **What it teaches:** "Day 16 of making a video game built ONLY from your comments": o comentário vencedor (99 curtidas, de @thenewermusickid) pediu dubladoras reais em vez de IA; o orçamento é zero; há uma chamada para vozes por DM (ler a frase "Did you drink water t..."). O jogo continua sendo construído pelo comentário mais curtido. #gamedev #indiedev #videogame #godot #madewithgodot.
- **Key takeaways:** Loop de game dev guiado pela comunidade: o comentário mais curtido decide o próximo recurso.
- **Useful for Claude Code:** Exemplo de jogo construído pela comunidade, um recurso por vez.
### 120. Nemotron 3 Ultra NÃO matou o Claude — checagem do boato — @luvi7otto.ia
- **Source:** https://www.instagram.com/reel/DgxlBUyMV0A/
- **What it teaches:** Checagem (em PT-BR) do boato "a NVIDIA soltou uma IA de graça que acabou com o Claude": o modelo é o Nemotron 3 Ultra (550 bilhões de parâmetros), lançado em junho de 2026 — não é novidade. É gigante: para rodar em casa, só comprimido e com ~256 GB de memória; o acesso "grátis" é via nuvem da NVIDIA. Nos benchmarks (números do criador): no SWE-bench Verified da própria NVIDIA ficou em 7º de 7 modelos abertos (70,7, atrás de GLM-5.1 76,2, Kimi K2.6 75,7, MiniMax 75,3, DeepSeek V4-Pro 74,5, Qwen 3.5 73,6 e DeepSeek V4-Flash 73,5); num índice de inteligência independente marcou 12 contra 37 do Claude mais simples e 65 do mais forte. É rápido (5,0x; GLM-5.1 5,9x, Kimi K2.6 4,8x, Qwen 3.5 1,6x), mas rápido ≠ certo. A NVIDIA nunca o comparou com o Claude, só com outras IAs abertas. Está listado no OpenCode desde 28/out (Nemotron 3.5 Lightning e 3.5 Super VL incluídos; Ultra não), e o trial gratuito da API da NVIDIA exige aceitar termos que permitem à NVIDIA usar os inputs para melhorar produtos. Recomendação do criador: usar via OpenRouter (nemotron-3-ultra:free) ou via OpenCode (MIT, 232 mil estrelas segundo o criador) para estudar e testar — mas não trocar o Claude no trabalho ainda.
- **Key takeaways:** Nemotron 3 Ultra é real e gratuito na nuvem, mas não supera o Claude em benchmarks; o custo real é memória (256 GB) e os termos de uso dos dados no trial.
- **Useful for Claude Code:** Benchmarks e limites práticos de um modelo aberto de 550B como alternativa/complemento ao Claude; OpenCode como ferramenta MIT gratuita para testar modelos.
- **Gated info:** Palavra-chave GRÁTIS comentada; segui o criador para destravar e des-segui em seguida (verificado: perfil voltou a mostrar "Seguir", 97 seguidores). Passo a passo do bot: 1) instalar o OpenCode (grátis): no terminal, curl -fsSL https://opencode.ai/install | bash; 2) criar uma conta grátis no OpenRouter e gerar uma chave; 3) no OpenCode, escolher o OpenRouter e o modelo nvidia/nemotron-3-ultra-550b-a55b:free. Aviso do bot: nunca colar lá senha, chave de API, código da empresa ou dado de cliente — o grátis manda tudo para a NVIDIA e os termos de teste dela dizem que o que você manda fica registrado; para estudar e testar serve, para trocar o Claude no trabalho ainda não.
### 121. Conveyor: a "fábrica de conteúdo" com IA — do roteiro à publicação — @ty.farrago
- **Source:** https://www.instagram.com/reel/Dgvw24gJddl/
- **What it teaches:** Demonstração do Conveyor, plataforma que automatiza a criação de vídeos curtos do início ao fim, visualizada como uma fábrica isométrica com esteiras e robôs: 01 roteiro/estrutura (skeleton), 02 B-roll, 03 gravação (apresentador sintético), 04 revisão (com notas humanas, ex. "answering your note"), 05 versões, 06/07 agendamento, 08 publicação e acompanhamento de resultados. Exemplos mostrados: um vídeo sobre "Claude Just Launched Explore" e outro sobre os óculos Gemini do Google à venda em 10/dez. A IA escreve o roteiro, adiciona B-roll, grava o apresentador sintético, permite revisão humana e agenda a postagem com métricas de performance.
- **Key takeaways:** Pipeline de vídeo curto totalmente automatizado com checkpoint humano na revisão; o formato "fábrica" deixa visível cada estágio do workflow.
- **Useful for Claude Code:** Modelo de pipeline agente + revisão humana aplicável a automação de conteúdo; exemplo de como estruturar stages (roteiro → B-roll → gravação → revisão → agenda → publica → métricas).
- **Gated info:** Palavra-chave FACTORY comentada; RECUPERADO sem follow e sem e-mail — https://codetavern.world/factory ("The Content Factory - How I make every video with Claude Code", atualizado 9/dez/2026). A fábrica 3D no navegador onde o Claude Code faz os vídeos: 9 estações (Fresh idea, Skeleton built, B-roll added, Recorded, Versions, Approved, Scheduled, Published, Results), dois cinturões (curto e longo); um robô em cada estação mostra o trabalho e acena quando o vídeo precisa de você (clicar no robô abre mensagem para o Claude Code); sala de revisão "Forge" (ver versões, deixar notas clicando num ponto, "Revise now" cria nova versão com as notas corrigidas); o "doorbell" acorda o Claude Code ao apertar um botão; o Claude escreve o roteiro na sua voz e planeja o que aparece em cada linha antes de gravar; após a gravação, o Claude corta a primeira versão; após aprovação, escreve a legenda na sua voz; mesa de postagem com calendário (ele posta em 6 horários por dia); conectar o Instagram é o único passo manual (conta profissional, app de desenvolvedor Meta, token privado). Regras da casa: nada posta, envia ou apaga sem o seu sim; senhas/chaves ficam em arquivos privados fora do código. Botão "Copy the whole build" copia todos os prompts em ordem para o Claude Code construir a fábrica (abrir o Claude Code numa pasta vazia, colar, responder às perguntas). O bot também convida para a comunidade Skool "AI Made Simple" — não entrei (criar conta não é permitido).

### 122. Skill que transforma vídeo em animações de Roblox — @yorusdevs
- **Source:** https://www.instagram.com/reel/DglFxe3xo77/
- **What it teaches:** "i made a skill that turns any video into roblox animations" — uma skill do Claude Code + Roblox Studio que transforma qualquer vídeo em animações de Roblox (mocap). O vídeo mostra um vídeo de dança (IA) virando animação nos rigs R15 e R6. Vídeo completo no YouTube @yorusdevs.
- **Key takeaways:** Vídeo → animação Roblox via skill do Claude Code + Studio (mocap a partir de qualquer vídeo).
- **Useful for Claude Code:** Pipeline de mocap para Roblox a partir de vídeo, sem equipamento de captura.
### 123. Obsidian como segundo cérebro: o grafo parado vs o grafo que trabalha (SYSTEM) — @jaysonbrg
- **Source:** https://www.instagram.com/reel/Dfui5wNgI1-/
- **What it teaches:** "Obsidian as a second brain?" — se o Obsidian é seu segundo cérebro de IA, você provavelmente procrastina se sentindo produtivo: horas no grafo e ele fica parado; para fazer trabalho de verdade são plugins atrás de plugins (MCP Tools, Smart Connections, Copilot, Dataview, Templater, Omnisearch, Tasks, Text Generator, Local REST API, Smart Composer — "it's honestly just pointless"). A proposta: manter o grafo de conhecimento, mas fazê-lo trabalhar — notas organizadas para os agentes de IA, conectando Gmail, Slack, Notion e GitHub, para que cada agente tenha o contexto de tudo; a equipe inteira trabalha no mesmo cérebro.
- **Key takeaways:** Grafo de conhecimento parado é procrastinação produtiva; o valor está nas notas organizadas para os agentes.
- **Useful for Claude Code:** Organizar o vault para agentes de IA (contexto compartilhado entre Gmail, Slack, Notion e GitHub).
- **Gated info:** Palavra-chave SYSTEM comentada; segui o criador para destravar e des-segui em seguida (verificado: perfil voltou a mostrar "Seguir", 2.605 seguidores). O link leva ao HeyBrain — https://heybrain.io/free/67-agents — "Your AI team plan": quiz gratuito de 6 perguntas (~2 min) que monta um plano de skills de IA para o negócio, em ordem de construção, com as horas economizadas (exemplo: agência de 4 pessoas, 288 h/ano de volta, ~US$ 14.400/ano a US$ 50/hora). O plano é grátis, mas pede e-mail; os arquivos das skills desbloqueiam com um trial Pro. Nenhum e-mail inserido, nenhum trial iniciado. O "guia" do Obsidian em si não veio como documento — o recurso é o quiz do HeyBrain (o criador é co-founder e CMO da empresa).
### 124. Motion design com Claude/Gemini em vez de After Effects (GEMINI) — @kyroframes
- **Source:** https://www.instagram.com/reel/DguJKrZx3IX/
- **What it teaches:** "pov: some people still choose After Effects over Claude" — animações de motion design feitas com Claude/Gemini em vez de After Effects: a animação é gerada a partir de um pedido em linguagem natural ("Plan my week, summarise my inbox and build me a chart" → "Reads your request").
- **Key takeaways:** Motion graphics a partir de pedido em linguagem natural, sem After Effects.
- **Useful for Claude Code:** Geração de motion design com Claude/Gemini via prompts.
- **Gated info:** Palavra-chave GEMINI comentada; RECUPERADO sem follow — o link leva à Whop — https://whop.com/kyro-frames/complete-guide-to-high-quality-motion-graphics/ — "Motion Graphics Kit: Claude Skills, Repos & Prompts", US$ 7,99 (pagamento único): as skills, os repos e os prompts que ele usa para fazer motion graphics com o Claude. NÃO comprado (nenhuma compra autorizada) — registrado como kit pago.
### 125. Wallpaper 3D de buraco negro em tempo real, com código puro (BLACKHOLE) — @leptoascii
- **Source:** https://www.instagram.com/reel/Dgx0qnpO9JP/
- **What it teaches:** "I built a real-time 3D Black Hole live desktop wallpaper with 100% pure code" — wallpaper 3D de buraco negro em tempo real, com código puro, shader de GPU que reage ao mouse; funciona no Wallpaper Engine (Steam) e no Lively Wallpaper (100% grátis no Windows). Física em código puro: 01 mover o mouse inclina o horizonte 3D e dobra a luz das estrelas; 02 segurar e soltar carrega a singularidade e dispara uma onda de choque de Hawking; 03 clicar para alimentar estrelas — elas espiralam e sofrem espaguetificação; presets de cor (Gold, Crimson, Neon, Cyber, Emerald, Interstellar) e "Quasar Glitch Storm" (jatos polares gêmeos, onda de choque RGB).
- **Key takeaways:** Wallpaper interativo com física de buraco negro em shader de GPU, em código puro.
- **Useful for Claude Code:** Exemplo de shader interativo (mouse, carga, alimentação de estrelas) para wallpaper/desktop.
- **Gated info:** Palavra-chave BLACKHOLE comentada; bot ainda não respondeu (verificado 17h15) — verificar no próximo lote. O comentário fixado do criador diz "Follow + Comment 'BLACKHOLE' for the link or grab it #1 in my bio" — só comentei a palavra-chave, sem follow.
### 126. Skills de IA por trás das demos do Meng To — @asharasjad
- **Source:** https://www.instagram.com/reel/DfvyO7TAkYB/
- **What it teaches:** "THE AI SKILLS BEHIND HIS INSANE DEMOS" — as skills que o Meng To usa para criar demos insanas, incluindo o dream-loop (3D visuals com Blender, image gen e um agente crítico; github.com/achimala/dream-loop — MIT, 2,2 mil estrelas, 211 forks) e o Hairline (desenhos isométricos de linhas que respondem ao ponteiro; hairline.lucasmarkes.com). A lista continua no post original do Meng To (13/11/2026; itens 3–6 parcialmente cobertos pelo texto na tela do vídeo).
- **Key takeaways:** Skills de demo: dream-loop (Blender + image gen + agente crítico) e Hairline (linhas isométricas interativas).
- **Useful for Claude Code:** Referências de skills para demos visuais com IA.
### 127. Skill Tree Kit: árvores de habilidades em editor de nós (Unity) — @staceyhaff
- **Source:** https://www.instagram.com/reel/DgxfI43OPHt/
- **What it teaches:** "This is Skill Tree Kit, a tool for designing skill trees in a node editor" — ferramenta para Unity (asset) para desenhar árvores de habilidades num editor de nós, com UI em runtime, customizável. O vídeo mostra os nós "QUICK HAMMER — A lighter hammer for faster hits. Hit speed 0% → 10%. $20" e "BEER TRUCK".
- **Key takeaways:** Árvore de habilidades como grafo de nós editável, com UI em runtime.
- **Useful for Claude Code:** Ferramenta de design de skill trees para jogos em Unity.
### 128. Mac mini para agentes de IA 24h, controlado pelo celular (MINI) — @adamstewartmarketing
- **Source:** https://www.instagram.com/reel/Dgw-EeyBSEH/
- **What it teaches:** "Mac mini for AI agents? So, you bought a Mac mini" — o setup exato que ele usa para rodar Codex e Claude Code 24h, controlado pelo celular. Energia: não dormir automaticamente, ligar após falta de energia; Amphetamine (grátis) como backup; login automático (trade-off: o macOS exige desligar o FileVault — quem ligar o Mini entra direto, com os logins dos agentes e os arquivos). Codex com computer use: abre o Chrome e preenche formulários sozinho; pareamento com o celular pelo QR code; "Keep this Mac awake". Claude Code Remote Control: 3 interruptores (conectar novas sessões, deixar o celular e o claude.ai iniciarem sessões, manter acordado); se o Mini não aparecer na lista: cd ~/Documents; claude remote-control (ou /rc dentro de uma sessão). Jump Desktop headless (sem monitor/teclado/mouse; Single Virtual Display; o app Connect no Mini é grátis, os apps de visualização são pagos — A$ 22,99). Fórmula de RAM: ~0,5 GB por bilhão de parâmetros + 20% de contexto, contra ~3/4 da RAM; o Mini de 64 GB dele roda Qwen3.6 27B (~16 GB), Muse Glimmer 30B (~18 GB) e Gemma 4 31B QAT (~19 GB) via LM Studio Bionic.
- **Key takeaways:** Mac mini como servidor de agentes 24h: energia, login automático, controle remoto e RAM para modelos locais.
- **Useful for Claude Code:** Setup de servidor always-on para Codex/Claude Code e modelos locais.
- **Gated info:** Palavra-chave MINI comentada; RECUPERADO sem follow e sem e-mail — guia completo em https://resources.aisystemslab.ai/mac-mini-ai-guide/ ("Set up a Mac Mini for AI agents: Codex, Claude Code and local models", AI Systems Lab, verificado 30/out/2026). O formulário de e-mail no topo da página ("unlock the complete guide") não foi preenchido — o guia completo já estava legível na página.
### 129. Devlog do Shallow Pond: o dash agora machuca e sobe ladeiras — @nimsodev
- **Source:** https://www.instagram.com/reel/DgxcdmfoXG3/
- **What it teaches:** "Everyday solo dev thingy. In between building levels... Dashy-Dash!" — devlog solo do jogo Shallow Pond: o dash agora machuca inimigos e dá para usar para subir ladeiras ("swoosh up slopes"); chega na próxima atualização da demo. #gamedev #retrogaming #steamdeck.
- **Key takeaways:** Iteração de mecânica: dash como ataque e como mobilidade vertical.
- **Useful for Claude Code:** Devlog solo como referência de iteração de gameplay.

### 130. Five free plugins that make Claude Code a lot better (PLUGINS) — @dexowire
- **Source:** https://www.instagram.com/reel/Dgxqwlvjb30/
- **What it teaches:** "Five free plugins that make Claude Code a lot better" — cinco plugins gratuitos para o Claude Code: Playwright (dá olhos e mãos ao Claude — ele vê e interage com o navegador), OmniRoute (mantém a sessão viva quando bate o limite), Headroom (corta o lixo que você paga — reduz o que vai para o modelo), Humanizer (faz o texto soar como você) e as Marketing Skills do Corey Haines (transformam o Claude numa equipe de marketing inteira). A lista completa de instalação está travada atrás do comentário PLUGINS.
- **Key takeaways:** Curadoria de plugins que ampliam o Claude Code: navegador, resiliência a limite, economia de tokens, escrita e marketing.
- **Useful for Claude Code:** Plugins para o Claude Code (navegador, resiliência, economia de tokens, escrita, marketing).
- **Exemplo (Headroom):** no vídeo, slide 3/5, o exemplo é "TOKENS SENT 24,340" / "-31,017 noise" — o Headroom cortou 31.017 tokens de ruído (55.957 → 24.340 tokens enviados), "output on a much smaller bill".
- **Gated info:** Palavra-chave PLUGINS comentada e confirmada no topo dos comentários; o bot respondeu no DM, mas a recuperação está PENDENTE — ao abrir o thread, o resultado não passou numa verificação de segurança, então o botão "Send Link Now" do bot não foi clicado e o conteúdo do thread não foi interagido. Aguardando autorização explícita do Pedro para clicar nos botões de quick-reply dos bots.
### 131. PocketCam: o celular como câmera virtual em tempo real no Blender — @theblenderacademy
- **Source:** https://www.instagram.com/reel/De9omkMuJoq/
- **What it teaches:** "You can't use your phone as the camera in Blender!" — o add-on PocketCam transforma o celular numa câmera virtual em tempo real dentro do Blender: Full Motion Tracking, movimento 6 DoF, o celular é o visor (viewfinder), estabilização de shot (pré ou pós), lentes reais que funcionam enquanto filma, pontos Home/Return, funciona por WiFi ou celular, uso comercial, atualizações grátis para sempre. Preço: US$ 24 no SuperHive.
- **Key takeaways:** Celular como câmera virtual no Blender, com tracking 6 DoF e estabilização.
- **Useful for Claude Code:** Previz e filmagem virtual no Blender com o hardware que o dev já tem (o celular).
- **Gated info:** Palavra-chave "addon" comentada (em minúsculo, como o criador escreveu); recuperação pendente — resposta do bot ainda não vista.
### 132. find-skills (Vercel): a skill que encontra outras skills — @fifbuilds
- **Source:** https://www.instagram.com/reel/Dgx28TetnNX/
- **What it teaches:** "There's a skill for finding other skills" — a skill find-skills, da Vercel: em vez de adivinhar o que buscar, você diz ao agente o que quer construir e ela encontra a skill certa. O vídeo mostra o site skills.sh — "The Open Agent Skills Ecosystem. Skills are reusable capabilities for AI agents. Install them with a single command..." — com leaderboard de skills. Sem palavra-chave.
- **Key takeaways:** Descobrir skills para o agente sem adivinhar termos de busca.
- **Useful for Claude Code:** Descoberta de skills para agentes; o ecossistema aberto de skills (skills.sh).
### 133. Crimson Eye: olho ASCII em Python puro virou wallpaper ao vivo — @leptoascii
- **Source:** https://www.instagram.com/reel/DgvJgJNtqJh/
- **What it teaches:** "CRIMSON EYE — PURE PYTHON ASCII · LIVE WALLPAPER" — o olho ASCII em Python puro virou um wallpaper de desktop ao vivo e interativo: segue o cursor em 3D, pisca e fecha como uma fenda ("Move your mouse — 3D ASCII eyeball tracks your cursor live"), com variações (CRIMSON, ECLIPSE...). Projeto diferente do BLACKHOLE (#125, mesmo criador). Sem palavra-chave.
- **Key takeaways:** ASCII art interativa em Python puro como wallpaper vivo.
- **Useful for Claude Code:** Creative coding em Python, ASCII art interativa, wallpaper vivo como projeto de dev.
### 134. 36 agentes de IA rodando o marketing de uma loja por um dia (TEAM) — @marinoautomates
- **Source:** https://www.instagram.com/reel/DgxbQ5YBCq9/
- **What it teaches:** "36 AI AGENTS RUN A STORE FOR A DAY" — 36 agentes de IA rodando o time de marketing de uma loja online por um dia, com o Claude como cérebro. Um Manager Agent começa o dia e distribui o trabalho; Research lê tudo; antes de publicar, Inventory confere o estoque e repõe do fornecedor; quando Ads quer 30% off, o manager barra porque zera a margem; detalhe que não está no vídeo: dar ao manager o custo real por unidade e o custo de frete. Clusters: RESEARCH, CONTENT, FINANCE, INVENTORY, ADS, SUPPORT. No CONTENT: Video Writer ("Writes with Claude"), Caption Writer, Thumbnail Maker, Clip Editor, Post Scheduler, Brand Checker, Email Writer.
- **Key takeaways:** Arquitetura multiagente com o Claude como orquestrador e guardrails de margem e estoque.
- **Useful for Claude Code:** Multiagente com o Claude orquestrando marketing, com checagem de margem e estoque antes de publicar.
- **Gated info:** Palavra-chave TEAM comentada e confirmada no topo dos comentários; o bot enviou um anexo (o blueprint) — recuperação PENDENTE, aguardando autorização do Pedro para interagir com os threads dos bots (ver #130).
### 135. GPT-6 Astra vs Fable 5.1: mesmo prompt, lado a lado (Blender→Seedance via MCP) — @kento_hagino
- **Source:** https://www.instagram.com/reel/DdGok4bzXCO/
- **What it teaches:** Comparação lado a lado com o mesmo prompt, via integração Blender→Seedance por MCP. Veredicto do criador (em japonês): "não vou usar o Astra" — o Fable 5.1 é mais detalhado (tremor de câmera na mão, movimentos finos); o Astra parece melhor para montar modelos 3D precisos; combinado com IA de vídeo, não parece necessário. Sem palavra-chave.
- **Key takeaways:** Fable 5.1 para vídeo detalhado; Astra para montar 3D preciso.
- **Useful for Claude Code:** Escolher o modelo de vídeo certo e o workflow Blender→Seedance via MCP.
### 136. extract-taste: a skill que copia a linguagem de design de qualquer referência — @wutronicai
- **Source:** https://www.instagram.com/reel/Dgwgaa3OyuW/
- **What it teaches:** "Definitely worth installing" — a skill extract-taste (do @lbelick): pega uma referência visual e recria a linguagem de design dela num canvas — tipografia, componentes, layouts, movimento etc. Testada com os sites do iPhone Duo e da SpaceX e com a capa do álbum The Life of Pablo; funciona com qualquer referência visual. Sem palavra-chave.
- **Key takeaways:** Extrair design language de referências visuais para o agente reproduzir.
- **Useful for Claude Code:** Estudar como as coisas que você gosta são desenhadas, ou deixar o agente estudá-las.
### 137. 450K Foam: como 450 mil peças de espuma rodam lisas no Unity — @sifesdev
- **Source:** https://www.instagram.com/reel/Dgx9dwHy1zW/
- **What it teaches:** "DEVLOG Q&A · 450K FOAM — HOW DO 450,000 FOAM PIECES RUN?" — como 450 mil+ peças de espuma rodam lisas no Unity sem derreter o PC. Sistema híbrido em duas camadas: Camada 1 (Dormant Foam Carpet) — chunks espaciais de 4 m instanciados por GPU, 0 GameObjects, 0 Colliders, 0 física, custo zero de CPU; Camada 2 (Active Physics Pool) — pool com teto de 1.800 Rigidbodies, só as peças perto do jogador acordam, espalham ao redor dos pés e voltam a dormir em 1,8 s. Sem palavra-chave. Demo gratuita no itch.io; Early Access por US$ 2 (normal US$ 2,99).
- **Key takeaways:** Otimização em duas camadas: carpete dormente instanciado por GPU + pool de física com teto.
- **Useful for Claude Code:** Otimização de Unity (GPU instancing + pool de física com teto) para centenas de milhares de objetos.
### 138. Cena de quarto dos anos 90 construída falando com o Astra no Blender (ASTRA) — @brandonlerry
- **Source:** https://www.instagram.com/reel/DfKyqzSu10E/
- **What it teaches:** "Comment ASTRA and I'll DM you the skill that made this" — ele construiu e animou uma cena de quarto dos anos 90 falando com o Astra (GPT-6 Astra) conectado ao Blender, a partir de uma imagem de referência — modelos e iluminação. A skill funciona com Claude e Codex. O vídeo mostra a cena no laptop ("ChatGPT + Blender = 🤯").
- **Key takeaways:** Construir cenas 3D no Blender por conversa com um agente, a partir de referência.
- **Useful for Claude Code:** Cenas 3D no Blender por conversa (Astra/Claude/Codex) a partir de imagem de referência.
- **Gated info:** Palavra-chave ASTRA comentada e confirmada no topo dos comentários; o bot enviou um anexo — recuperação PENDENTE, aguardando autorização do Pedro para interagir com os threads dos bots (ver #130).

### 139. Add-ons de Blender favoritos para rigging e animação (Addon) — @leabrush_
- **Source:** https://www.instagram.com/reel/DgxuE51NE3V/
- **What it teaches:** "Blender is just so cool, especially thanks to the loads of add-ons the community creates! Here's a list of my favourites for rigging and animation! Comment 'Addon' and I'll send you my list" — lista dos add-ons favoritos da criadora para rigging e animação no Blender. Vistos no vídeo: Auto-Rig Pro (Artell — place the markers → auto-detection → binding) e CloudRig (Rig Generation & Rigging Workflow Tools, add-on do Blender Studio). A lista completa está travada atrás do comentário "Addon".
- **Key takeaways:** Curadoria de add-ons de rigging/animação para Blender.
- **Useful for Claude Code:** Add-ons de rigging e animação para Blender.
- **Gated info:** Palavra-chave "Addon" comentada e confirmada no topo dos comentários; recuperação pendente — aguardando autorização do Pedro para clicar no botão do bot.
### 140. 4 ferramentas gratuitas para o Claude Code — @buildbizwithai — @buildbizwithai
- **Source:** https://www.instagram.com/reel/Dgx3G4eJ1oT/
- **Complemento de #130:** o Headroom já está no #130; os novos aqui são Claude-Mem (thedotmack/claude-mem — dá memória ao Claude entre sessões, para ele lembrar dos projetos), Task Observer (observa como você trabalha e sugere skills melhores; você decide o que manter) e ccusage (mostra exatamente quantos tokens você usou, sem surpresa de limite). Links na bio, em PLUGINS.
- **Useful for Claude Code:** memória entre sessões, economia de tokens e visibilidade de uso no Claude Code.
### 141. Claude + Blender: filme de produto com CAD real (3D PRODUCT) — @omgluka
- **Source:** https://www.instagram.com/reel/DglVbkczIyU/
- **Complemento de #88 e #121:** o workflow de vídeo com Claude + Blender já está lá; o ângulo novo é o filme de produto com CAD real — o teclado é exato porque a Keychron publica os arquivos CAD reais dos teclados e o Claude leu os arquivos — com shots por batida do baixo da música (o Claude encontra as batidas antes de tudo, cada batida ganha um shot, cada corte cai no ritmo) e a regra de um único render no final (o dele em 4K levou algumas horas — começar antes de dormir). Como fazer: abrir o Claude Code e colar a linha do guia (o Claude salva a skill e se configura); dizer o produto e a música (um arquivo CAD ou 3D deixa o modelo exato); aprovar os shots; assistir o filme no Blender, mandar notas, e ele reconstrói em segundos; aprovar e renderizar uma vez.
- **Gated info:** palavra-chave "3D PRODUCT" comentada e confirmada no topo dos comentários; a skill e o guia estão travados atrás do comentário — recuperação pendente, aguardando autorização do Pedro para clicar no botão do bot.
- **Useful for Claude Code:** filme de produto com CAD real no Blender, shots ritmados pela música e a regra de um render só.
### 142. Como a IA constrói uma tempestade (Fable 5.2 + WASD Weather) — @wasdengine
- **Source:** https://www.instagram.com/reel/Dgx5jqGO97N/
- **Complemento de #135:** o Fable já está lá — aqui aparece o Fable 5.2, versão mais nova que o 5.1 do #135. Comparação: "Fable 5.2 only" (sozinho, o Fable adicionou névoa, ondas, chuva e raio à mão, peça por peça) VS "Fable 5.2 + WASD Weather" (cena de doca com bandeiras e barco, tempestade completa). O novo é a técnica de construir o clima como um único sistema, para vento, ondas e vela reagirem juntos, e a ferramenta WASD Engine (conecta sua IA ao Godot, Blender e add-ons de jogo, grátis para testar; vídeo completo no YouTube, link na bio).
- **Useful for Claude Code:** sistemas de clima em jogos (Godot) e integração de IA com ferramentas de game dev.
### 143. xtool: apps de iPhone sem Mac — @buildbizwithai
- **Source:** https://www.instagram.com/reel/DgxWR-4zviU/
- **What it teaches:** "You don't need a Mac to build an iPhone app anymore" — xtool é uma ferramenta gratuita e open source (16.000+ estrelas no GitHub) que faz o trabalho do Xcode no Windows ou Linux: você escreve o app em Swift, o xtool compila, assina com sua conta Apple e instala direto no iPhone. Link e guia na bio, em IPHONE. Sem palavra-chave.
- **Key takeaways:** Desenvolvimento iOS sem Mac.
- **Useful for Claude Code:** Build e assinatura de apps Swift no Windows/Linux.
### 144. Jogo de Roblox construído com IA atraiu 156 jogadores (Orbit Arc) — @full_sphere
- **Source:** https://www.instagram.com/reel/Dgw51q-zKz6/
- **Complemento de #106:** Roblox do zero com IA já está lá; o novo é o estudo de caso — o sistema Orbit Arc construiu "Flop on Wheels" em cerca de duas horas ("IN ABOUT TWO HOURS") e atraiu 156 jogadores reais na semana de lançamento do GTA 6 ("GTA 6 took a whole studio, and Flop on Wheels took Orbit Arc™, my AI system."). Gameplay mostrado: rampa, "Hold Front Flip in the air. Release as your feet point down.", "Landed 43.4 m + Rolled 33.6 m, Total 76.0 m, NEW BEST", "Gold arch cleared!".
- **Useful for Claude Code:** caso concreto de jogo de Roblox construído por um sistema de IA, com tração real.
### 145. llm.asm: apagou o SO para rodar IA mais rápido (ASM) — @jadai_ai_automation
- **Source:** https://www.instagram.com/reel/DgxUd1fSFeq/
- **What it teaches:** "Someone deleted the operating system to run AI faster. 35B model, one RTX 3090, about 150 tokens a second... llm.asm: no Linux, no CUDA, no NVIDIA driver. Comment ASM and I'll send you the repo." — llm.asm (github.com/alesha-pro/llm_asm): runtime de LLM em assembly, bare-metal — sem Linux, sem CUDA, sem driver NVIDIA. Modelo de 35B rodando numa única RTX 3090 a ~150 tokens/s ("llm.asm: 149.0 tok/s | ctx: 3097/65536"). O vídeo cita: "Modern AI stacks pull in gigabytes of Linux, Python, PyTorch, CUDA runtime, and kernel drivers." É a Parte 1. O repo está travado atrás do comentário "ASM".
- **Key takeaways:** Inferência local bare-metal, sem a pilha de SO/CUDA.
- **Useful for Claude Code:** Rodar LLMs grandes localmente sem Linux/CUDA/driver NVIDIA.
- **Gated info:** Palavra-chave ASM comentada e confirmada no topo dos comentários; recuperação pendente — aguardando autorização do Pedro para clicar no botão do bot.
### 146. Diagnóstico de Wi-Fi com um prompt do Claude — @youhadmeatllm
- **Source:** https://www.instagram.com/reel/Dgx37IiOoac/
- **What it teaches:** "A crowded Wi-Fi channel slows everyone on it, including you." — cole um prompt na aba Code do app de desktop do Claude: ele roda um teste de velocidade, encontra os apps usando banda e lista todos os dispositivos da sua rede (para identificar os que não são seus). Ele pergunta antes de mudar qualquer coisa, e a senha do roteador vai na página do próprio roteador, nunca no Claude. Precisa de plano pago do Claude. Sem palavra-chave (o prompt está no vídeo).
- **Key takeaways:** Diagnóstico de rede com o Claude: velocidade, banda, dispositivos desconhecidos.
- **Useful for Claude Code:** Diagnóstico de rede com o Claude — velocidade, consumo de banda, dispositivos desconhecidos.
### 147. Free Tools Every Developer Should Know — @growupgen
- **Source:** https://www.instagram.com/reel/DgxUau0BZhp/
- **What it teaches:** Lista de ferramentas gratuitas para desenvolvedores, com o erro nº 1 ("Developer? Still paying? Still paying for domains") e a stack completa em free tier: Domains (free subdomains), Email, Hosting, Databases (Managed Data Services), CI/CD e Gen AI APIs — "Your whole stack. Free tier." Sem palavra-chave.
- **Key takeaways:** A stack de dev inteira no free tier.
- **Useful for Claude Code:** Montar a stack de dev inteira no free tier (domínios, e-mail, hospedagem, banco de dados, CI/CD, APIs de Gen AI).
### 148. Claude Code copia qualquer animação (e corrige até o timing bater) — @pixel_biceps
- **Source:** https://www.instagram.com/reel/Dgx585KMlu7/
- **Complemento de #126 e #136:** skills de animação para Claude já estão lá (e o #136 extract-taste também "copia" — a linguagem de design); o novo é o loop de cópia com auto-filme e correção até o timing ficar idêntico, com verificação visual. "This free Claude Code skill copies any animation, then films its own copy and fixes it until the timing matches" — a demo mostra ORIGINAL vs COPY com o selo "✓ identical" e o passo "It films its own copy". Link na bio.
- **Useful for Claude Code:** replicar animações com o Claude Code, com verificação de timing.

### 149. Placa ESP32 de US$ 7 dá "mãos" ao Codex num iPhone de verdade (BOARD) — @adamstewartmarketing
- **Source:** https://www.instagram.com/reel/Dgw3MvstUOn/
- **Complemento de #128:** o Codex controlando um celular já aparece lá (um dos 5 passos do guia do Mac mini); o novo é o método da placa ESP32 de US$ 7 + iPhone real + AssistiveTouch. O Codex no Mac faz a lição de japonês no iPhone de verdade (15 acertos seguidos no Duolingo). Olhos — o iPhone espelha a tela para a placa de US$ 7 por Wi-Fi, e a placa passa para o Mac; Cérebro — o Codex olha o screenshot e escolhe uma ação (tocar aqui, digitar isso); Mãos — a placa é plugada no iPhone como mouse e teclado USB, então um clique é um toque; depois tira um screenshot novo para conferir e repete. Nada no telefone é hackeado — iPhone de fábrica com AssistiveTouch ligado. O que precisa: Seeed Studio XIAO ESP32S3 (a comum, não a Sense), US$ 7,49; cabo USB-C com dados; iPhone 15 ou mais novo; Mac com Codex (Claude Code também funciona); Wi-Fi 2,4 GHz. Setup: 1) gravar a placa pelo navegador (~30 s); 2) colar três comandos no Terminal para conectar ao Codex; 3) plugar no iPhone, parear, ligar AssistiveTouch e Screen Mirroring; 4) colocar a placa no Wi-Fi (por Bluetooth, a tela que o Codex via estava minutos atrasada). Antes do Duolingo, também digitou uma nota, colocou alarme de 6h em dias úteis e descobriu quantas vezes o último reel foi compartilhado. Ressalvas: vê tudo na tela (só usar com contas que você aceita que ele veja); o iOS apaga senha e Apple Pay no espelhamento, então ele não toca nisso; é lento de propósito (um toque, depois confere a tela); digita inglês uma tecla por vez (o japonês funcionou porque o Duolingo usa tiles).
- **Gated info:** palavra-chave BOARD comentada e confirmada no topo dos comentários; o guia completo (os três comandos, o prompt exato do Duolingo e todos os fixes) está travado atrás do comentário — recuperação pendente, aguardando autorização do Pedro para clicar no botão do bot.
- **Useful for Claude Code:** dar ao Codex/Claude Code "mãos" num iPhone de verdade com hardware de US$ 7.
### 150. Vida artificial: marcha encontrada por evolução — @corporis_fabrica
- **Source:** https://www.instagram.com/reel/Dgx6y1dImiZ/
- **What it teaches:** "None of this movement Is animated. The body was built bone by bone, its gait was found by evolution, and its brain learned t..." — o movimento não é animado: o corpo foi construído osso por osso, a marcha foi encontrada por evolução e o cérebro aprendeu (a andar). O vídeo mostra a grade azul estilo blueprint ("Build a body.") e a criatura de ossos e juntas na "GENERATION 100" ("Teach it to walk."). Sem palavra-chave.
- **Key takeaways:** Marcha emergente por evolução, em vez de animação manual.
- **Useful for Claude Code:** Vida artificial / animação procedural por evolução para jogos e simulação.
### 151. Claude Explore + perfis públicos (lançado 9/dez/2026) — @mattymoe.ai
- **Source:** https://www.instagram.com/reel/DgxuVMdJQTV/
- **What it teaches:** "Claude just launched public profiles" — o Claude lançou o Explore e perfis públicos (9/dez/2026). O Explore é uma página onde as pessoas compartilham artifacts; no Ultra dá para reivindicar um username, bio e links, e mostrar seus artifacts num perfil público. As equipes da Klaviyo fizeram mais de 7.000 artifacts este ano. Explore está em beta na web e desktop; perfis públicos não estão disponíveis na UE ou Reino Unido. Link na bio com todos os passos para configurar o perfil. O vídeo mostra "Introducing Explore" (Beta) com "DROPPED" e o exemplo de perfil ("June — @juneexample · 3 artifacts · 18.3K views — I build small tools for small businesses. What should I charge?") e o texto "USERNAME BEFORE SOMEONE [else takes it]". Sem palavra-chave.
- **Key takeaways:** Explore + perfis públicos: publicar e descobrir artifacts do Claude.
- **Useful for Claude Code:** Publicar e descobrir artifacts do Claude; reivindicar o username antes que outro pegue.
- **See also #51 and #65:** Explore (plan gating and artifact remixing).
### 152. supoclip: alternativa gratuita e open source ao OpusClip — @macaquinhodev_
- **Source:** https://www.instagram.com/reel/DgDhXUZBgzG/
- **What it teaches:** "Joga um vídeo longo e recebe os cortes prontos, com legenda ✂️ Alternativa grátis ao OpusClip, sem marca d'água." — supoclip (github.com/FujiwaraChoki/supoclip): joga um vídeo longo e recebe os cortes prontos, com legenda. "2 horas de vídeo viram 7 cortes // sozinho, sem editar" (série "Clona aí!"). O comparativo: OpusClip, plano Starter, minutos contados, US$ 15/mês — o supoclip é grátis e sem marca d'água. Sem palavra-chave (link na legenda).
- **Key takeaways:** Cortes com legenda de vídeos longos, grátis e open source.
- **Useful for Claude Code:** Cortar vídeos longos em clips com legenda, de graça e open source.
### 153. Claude Design grátis para todos — o site antigo fecha 14/dez (SAVE) — @fadysocial
- **Source:** https://www.instagram.com/reel/Dgx35G6pzMA/
- **What it teaches:** "Claude just made its design tool free for everyone. But you only have until December 14." — o Claude Design morava num site separado; agora está dentro do Claude, em todos os planos (Free, Pro, Max, Team) — em qualquer chat dá para pedir uma landing page, um slide deck, um one-pager ou um protótipo de app, e exportar como PowerPoint (.pptx), PDF (.pdf) ou página web (.html), ou mandar direto para o Claude Code. O detalhe: o site antigo do Claude Design fecha em 14 de dezembro — quem fez algo lá precisa mover antes. E o que NÃO vem junto: seus chats com o Claude, comentários nos projetos e links públicos compartilhados ("404 - link no longer works", "will stop working."). Os passos exatos para mover os projetos e começar o primeiro design estão travados atrás do comentário "SAVE".
- **Key takeaways:** Design com Claude de graça em todos os planos + prazo urgente de migração (14/dez).
- **Useful for Claude Code:** Design com Claude de graça em todos os planos + o que migra (e o que não migra) antes de 14/dez.
- **Gated info:** Palavra-chave SAVE comentada e confirmada no topo dos comentários; recuperação pendente — aguardando autorização do Pedro para clicar no botão do bot.
### 154. make-the-film: skill de 57 linhas que faz curtas — @aiwithbibek
- **Source:** https://www.instagram.com/reel/DgkOi52IGVe/
- **What it teaches:** "You type one plain sentence and get a short film back, with the sound made in sync. It's a 57-line agent skill..." — make-the-film (github.com/JamesDimachkie/make-the-film): "One line in. One film out. A 57-line Agent Skill for coding agents making short films and motion pieces from scratch — custom renderers, synthesized audio on the same clock, zero video frameworks, zero templates." Trechos de um filme de 57 segundos feito com a skill (tinta sumi-e, pixel art 16-bit, voxels 3D, claymation, pelo volumétrico, canyon ray-marched, tempestade de partículas, com trilha estéreo sintetizada). "No video generation models, no Runway, no [Luma]." Instalação: npx skills add JamesDimachkie/make-the-film. Funciona com Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode e qualquer agente que leia Agent Skills. Como funciona (5 passos): 0. What counts, 1. Find what happens, 2. Proof your biggest doubt, 3. Build to a workprint, 4. Look, name, change. O detalhe: é melhor numa GPU NVIDIA forte; CPU funciona também, principalmente para filmes 2D, pixel ou vetor. Sem palavra-chave (repo na legenda).
- **Key takeaways:** Curtas com renderizadores próprios e áudio sintetizado em sincronia, sem modelos de vídeo.
- **Useful for Claude Code:** Gerar curtas/motion pieces com um agente, com renderizadores próprios e áudio sintetizado em sincronia.
### 155. CAVEMAN: 3 skills contra os maus hábitos do Claude — @brainbiteshqq
- **Source:** https://www.instagram.com/reel/Dgx89GooC21/
- **Complemento de #130 e #140:** skills do Claude Code já estão lá; as novas são Caveman, i-have-adhd e Ponytail. "Claude is brilliant. But it has 3 bad habits that cost you time, tokens and money." 01 · It talks too much → Caveman corta os cumprimentos, recaps e filler. Mesmo fix, 20 tokens em vez de 63. ("Greetings, recaps, filler, gone." / "FLUFF gone") 02 · It buries the answer → i-have-adhd põe a resposta primeiro, numera os passos e termina com um próximo passo claro. 03 · It over-builds → pedir um date picker e ganhar 335 linhas. Ponytail faz o Claude programar como o dev sênior mais preguiçoso do mundo. As três são gratuitas, open source e feitas para o Claude Code (colar o link do GitHub e dizer "install..."). O vídeo mostra o mascote robô laranja, o "YAP-O-METER" e o Caveman com o taco.
- **Gated info:** palavra-chave CAVEMAN comentada e confirmada no topo dos comentários; as 3 skills + passos de instalação estão travados atrás do comentário — recuperação pendente, aguardando autorização do Pedro para clicar no botão do bot.
- **Useful for Claude Code:** corrigir os 3 maus hábitos do Claude (falar demais, enterrar a resposta, construir demais).
### 156. 3 certificados gratuitos de IA para o currículo (CERT) — @volkan.js
- **Source:** https://www.instagram.com/reel/Dgxjn1gsy-l/
- **What it teaches:** "Comment 'CERT' and I'll send you all the links. 3 free AI certificates you need on your resume" — 1. Building with the Claude API, da Anthropic — cerca de 9 horas sobre tool use, RAG e AI agents, com certificado (o vídeo mostra o Course Completion Badge da Claude Academy, emitido em 10/dez/2026). 2. Intro to Machine Learning, da Kaggle — cerca de 3 horas: construir o primeiro modelo e submeter numa competição. 3. O curso de AI Agents, da Hugging Face — construir os próprios agentes; ao passar no desafio final, ganha o certificado. Bônus: Claude Code in Action, também da Anthropic, cerca de uma hora, com seu próprio badge de conclusão. Todos completamente gratuitos. Os links estão travados atrás do comentário "CERT".
- **Key takeaways:** Certificados gratuitos de IA (API do Claude, ML, agentes).
- **Useful for Claude Code:** Certificados gratuitos de IA para o currículo.
- **Gated info:** Palavra-chave CERT comentada e confirmada no topo dos comentários; recuperação pendente — aguardando autorização do Pedro para clicar no botão do bot.
### 157. FFrames: framework de vídeo a partir de código (REPO) — @one.good.click
- **Source:** https://www.instagram.com/reel/DgmltpTvfTh/
- **Complemento de #126:** skills de animação para Claude já estão lá; o novo é o framework FFrames (github.com/dmtrKovalenko/fframes) — "Video vibe coding framework that is actually fast": renderizar vídeos a partir de código. "Try making your next launch animation with your coding agent. Give it a brief, preview the result in [the browser]." O vídeo mostra a página do GitHub (crates.io v1.4.3-rc.11, docs passing, @fframes_rust, "#1 Repository Of The Day", "fframes-intro-1080p.mp4") e o prompt "make an intro video for fframes. make it stunning." Dê um brief, veja o resultado no navegador e peça mudanças ("and ask for changes", "Try a different look").
- **Gated info:** palavra-chave REPO comentada e confirmada no topo dos comentários; o link do repo estava travado atrás do comentário, mas o bot já mandou o link na prévia da DM (github.com/dmtrKovalenko/fframes) — visto na prévia, sem clicar em nada. O restante da recuperação segue pendente.
- **Useful for Claude Code:** criar animações de lançamento com o agente de código e pré-visualizar no navegador.
### 158. 5 projetos gratuitos de IA no GitHub (MEDALHA) — @reidopromptt
- **Source:** https://www.instagram.com/reel/Dgvfqr0hlBM/
- **Complemento de #152:** o AutoClip tem a mesma função do supoclip (cortar vídeos longos com legenda); os novos são ICM Architect, Stitch Skills, Last30Days e Awesome Design MD. "Comenta MEDALHA que a gente manda no direct os 5 links com o passo a passo: projetos grátis de inteligência artificial... Esses 5 tão bombando essa semana, e todos são grátis" — 5. ICM Architect: organiza a bagunça dos seus arquivos num passo a passo que a IA segue. 4. Stitch Skills, do Google: você descreve a tela e a IA transforma em site. 3. AutoClip: pega a sua live ou vídeo longo e corta em vídeos curtos com legenda, sem mensalidade. 2. Last30Days (mvanhorn/last30days-skill, 81.835 estrelas): você diz o assunto e a IA resume o que a internet falou dele no último mês. 1. Awesome Design MD, 136 mil estrelas no GitHub: você escolhe a marca, tipo Apple, Spotify ou Nike, e a IA recria o design. Total: 220.033 estrelas.
- **Gated info:** palavra-chave MEDALHA comentada e confirmada no topo dos comentários; o bot já respondeu perguntando "Boa. Você quer os 5 links com o passo a passo de cada um? Posso te enviar aqui no direct? Responde S..." — responder seria interagir com o thread; recuperação pendente, aguardando autorização do Pedro para clicar/responder aos bots.
- **Useful for Claude Code:** 5 projetos de IA em alta no GitHub, todos gratuitos.

### 159. Pixelcore: pixel art com luz computada, não pintada — @aiwithbibek
- **Source:** https://www.instagram.com/reel/DgtU7KAhzB8/
- **What it teaches:** A skill Pixelcore para Claude Code e outros agentes: você pede uma tela de plataforma 480x270 (ou outro formato) e ela gera pixel art em que a luz é realmente computada, não pintada. Nada vem de sprite sheets: a engine WebGL2 embutida (146 módulos pequenos, sem dependências) computa a luz. O porém: é lenta — sem orçamento de tempo, ela planeja cerca de 45 minutos para um still. Grátis, licença MIT. Repo: https://github.com/xikhar/pixelcore. Sem palavra-chave (repo na legenda).
- **Key takeaways:** Pixel art com iluminação física gerada por agente, sem assets prontos.
- **Useful for Claude Code:** Pixel art com iluminação física gerada por agente, sem sprite sheets.
### 160. Scrapling: scraper que se auto-cura (Free Claude Scraper) — @benkimball.ai
- **Source:** https://www.instagram.com/reel/Dd2jx6Zuivp/
- **What it teaches:** Ferramenta de IA que raspa a web: "700x FASTER"; "LOOKS LIKE A REAL BROWSER — SAME FINGERPRINT, SAME HEADERS, REAL TRAFFIC"; "IT HEALS ITSELF — NORMAL SCRAPER: Site changes layout. You rebuild it. Again. → SCRAPLING: Finds the data anyway. No babysitting." A ferramenta é o Scrapling: quando o site muda de layout, ele encontra os dados mesmo assim, sem precisar reescrever o scraper. Sem palavra-chave (a legenda não pede comentário).
- **Key takeaways:** Raspagem robusta a mudanças de layout, com fingerprint/headers de navegador real.
- **Useful for Claude Code:** Raspagem que se auto-cura quando o layout do site muda.
### 161. Story Loop: skill de storytelling do Claude Code (ARSENAL) — @heliocosta.jr
- **Source:** https://www.instagram.com/reel/DgxnS6CtoTX/
- **What it teaches:** Storytelling "loop do vício em dopamina", 4 passos: 1) O que está em jogo — um personagem pra torcer, algo em risco e urgência; 2) A grande pergunta — contexto suficiente pra uma pergunta brotar na cabeça de quem assiste; 3) A finta — leva a pessoa a esperar A e quebra a história pra B; 4) O novo gancho — abre o próximo loop assim que o anterior fecha. Histórias boas têm um loop; histórias excelentes têm loops em cascata. Comenta ARSENAL para receber a skill Story Loop e o guia de instalação.
- **Key takeaways:** Estruturar histórias em loops em cascata.
- **Useful for Claude Code:** Estruturar devlogs e vídeos com uma skill do Claude Code.
- **Gated info:** Palavra-chave ARSENAL comentada; recuperação pendente — bot ainda não respondeu (verificado 20h56).
### 162. x-algorithm: o algoritmo do feed For You do X (XALGORITHM) — @githubrepo.cloud
- **Source:** https://www.instagram.com/reel/DgxiLLQCOlq/
- **What it teaches:** "1 repo every developer needs to know about": o x-algorithm, algoritmo que alimenta o feed For You do X. 34,4 mil estrelas no GitHub; 100% grátis e open source; roda localmente na sua máquina, zero tracking na nuvem; zero assinaturas, paywalls ou contas. O vídeo mostra o README com "34.4K STARS THIS WEEK", "FASTEST GROWING ON GITHUB", "TRENDING NOW". Comenta XALGORITHM para receber o link direto do repo + instruções completas de setup.
- **Key takeaways:** Sistema de recomendação real, em produção, open source.
- **Useful for Claude Code:** Estudar um sistema de recomendação real, em produção, open source.
- **Gated info:** Palavra-chave XALGORITHM comentada; recuperação pendente — bot ainda não respondeu (verificado 20h56).
### 163. VASSOURA: prompt do Claude Code para faxina do PC — @reidopromptt
- **Source:** https://www.instagram.com/reel/Dgw8WRYgekP/
- **Complemento de #146:** prompt de diagnóstico com o Claude já está lá (Wi-Fi); o novo é a faxina do PC. Texto pronto pro Claude Code fazer a faxina do computador lento: 1) vê o que abre sozinho junto com o Windows e deixa o PC lento pra ligar; 2) mostra o que está comendo a memória agora; 3) mede as pastas que lotam o disco, tipo a Temp, os Downloads e o cache do navegador; 4) entrega a lista do que pode sair, com o tamanho, e só apaga depois do seu sim. Frame do vídeo: a pasta Temp com 8 GB. Sem Claude Code, no direct tem um jeito grátis, com as ferramentas do próprio Windows e o ChatGPT.
- **Gated info:** palavra-chave VASSOURA comentada; recuperação pendente — bot ainda não respondeu (verificado 20h56).
- **Useful for Claude Code:** prompt de manutenção do PC com aprovação humana antes de apagar qualquer coisa.
### 164. Seu PC roda IA offline? Um número importa: a memória da GPU — @boltvoltofficial
- **Source:** https://www.instagram.com/reel/DgxqO5Mh185/
- **What it teaches:** Guia em 4 passos: 1) O número: a NVIDIA diz que o tamanho da memória da GPU "determines the scale of models that can run locally"; 2) O arquivo: um modelo é um arquivo grande carregado nessa memória (biblioteca do Ollama, Llama...); 3) Grande demais: ainda roda — o guia do Ollama diz que com menos VRAM ele pode usar a RAM do sistema, mas a resposta fica mais lenta; 4) O teste: no Windows, abra o Gerenciador de Tarefas → Desempenho → GPU e veja a memória dedicada da GPU. O tamanho do arquivo não é tudo: uma conversa longa precisa de memória extra. Macs funcionam diferente. O desenho é simplificado e a placa de 8 GB é um exemplo. Sem palavra-chave. Ângulo novo em relação ao #90 (modelos locais) e ao #128 (Mac mini com modelos locais): o teste prático de VRAM.
- **Key takeaways:** Dimensionar modelos locais para o hardware que já se tem.
- **Useful for Claude Code:** Dimensionar modelos locais para o hardware que já se tem (teste prático de VRAM).
### 165. sleepytoken: sua IA trabalha enquanto você dorme — @ri.ai.releases
- **Source:** https://www.instagram.com/reel/Dgxuyyzyy5x/
- **What it teaches:** Ferramenta grátis que usa a cota de IA que sobra à noite para construir as ideias que estão nas suas notas — o turno da noite. O README diz que as assinaturas de IA resetam quer você use ou não. Ela roda os agentes que você já tem: Claude Code, Codex, Gemini CLI, Cursor e Copilot CLI. Novo no GitHub: github.com/erkamyaman/sleepytoken, README, licença MIT, criado em 8/dez/2026, 592 estrelas em 10/dez/2026. Sem palavra-chave.
- **Key takeaways:** Aproveitar a cota não usada das assinaturas para avançar projetos à noite.
- **Useful for Claude Code:** Aproveitar a cota não usada das assinaturas para avançar projetos nas horas vagas, com os agentes que já usam.
### 166. Celular Android velho vira Stream Deck com o Claude (PHONE) — @junabouttech
- **Source:** https://www.instagram.com/reel/Dgx71MCtYDV/
- **What it teaches:** Não venda o celular Android velho: plugue no computador. O Claude configura tudo: botões de Stream Deck, timer de foco, calendário e mais de 120 widgets. Frame do vídeo: "PLUG IN YOUR PHONE" e o terminal do Claude Code ("Set up the app: Read the setup script, Installed the desktop app, Installed the phone app").
- **Key takeaways:** Reaproveitar hardware parado como painel de controle.
- **Useful for Claude Code:** Reaproveitar hardware parado como painel de controle da mesa, configurado pelo Claude.
- **Gated info:** Palavra-chave PHONE comentada; recuperação pendente — bot ainda não respondeu (verificado 20h56).
### 167. Skill gratuita de SEO audit no Claude Code: /seo audit, até 18 agentes (GOOGLE) — @jonathanmarquesz
- **Source:** https://www.instagram.com/reel/Dgx2s4rBfcH/
- **What it teaches:** A IA do Google responde lá no topo e quase ninguém desce pro resto; se ela cita o seu concorrente, a... Com uma skill gratuita no Claude Code e o comando /seo audit, até 18 agentes analisam o seu site ao mesmo tempo. Frames do vídeo: GEO/AEO e busca com IA; Technical data: encontra, valida e escreve marcação Schema.org para rich results; AI search (GEO): ajuda a criar resumos de IA; SEO local e e-commerce: Google Business Profile, avaliações, mapas, fotos e páginas de produto. A skill é construída com 29 sub-skills e 20 agentes especialistas; cada recomendação explica por que importa e como saber que funcionou.
- **Key takeaways:** Auditoria de SEO (incl. GEO) com agentes em paralelo.
- **Useful for Claude Code:** Auditoria de SEO (incl. GEO, a otimização para respostas de IA) com agentes em paralelo.
- **Gated info:** Palavra-chave GOOGLE comentada; recuperação pendente — bot ainda não respondeu (verificado 20h56).
### 168. Cinematic Skill: documentários com o Claude Code, cada frame desenhado por código (FILM) — @flowveo.automation
- **Source:** https://www.instagram.com/reel/DgxxEQHhcKD/
- **What it teaches:** Canal faceless de YouTube inteiro com o Claude Code, com uma skill grátis. Um documentarista de IA que roda dentro do Claude Code: digitou uma linha, "the first computer bug", e... Chama-se Cinematic Skill, grátis e open source (MIT): github.com/Moh4696/cinematic-skill. Nada é vídeo de IA: cada frame é desenhado por código, então para mudar qualquer coisa basta dizer ao Claude. Fotos do filme: Wikimedia Commons (página do log book, Naval Surface Warfare Center Dahlgren, domínio público). Frames: "the voiceover, then ONE CAMERA MOVE", "OUR FILM — FIRST ACTUAL CASE", "THE FILM'S WHOLE WALL — ONE CAMERA, START TO END". Repo com 1,7 mil estrelas, 262 forks, tags agent-skills, claude-code, codex.
- **Key takeaways:** Vídeo narrado gerado por código, editável por prompt.
- **Useful for Claude Code:** Gerar vídeo narrado por código (editável por prompt), sem custo de geração de vídeo por IA.
- **Gated info:** Palavra-chave FILM comentada; recuperação pendente — bot ainda não respondeu (verificado 20h56).

### 169. 5 free GitHub repos: OpenClaude, Invidious, OpenMAIC, Academic Research Skills, MiniMind (REPO) — @biswash.ai
- **Source:** https://www.instagram.com/reel/DgzN3YjCLvu/
- **What it teaches:** Five free/open GitHub repos, led by training your own AI model from scratch for under 50 cents. 1) OpenClaude — github.com/Twigpine/openclaude (on-screen owner read as "Twiggine"; verified on GitHub as Twigpine, ~34.7k stars at check time) — a Claude Code-style coding agent that runs on any model: GPT, Gemini, DeepSeek, even free local models (e.g. Ollama), keeping the Claude Code feel while you choose the brain. Claimed #1 on GitHub trending. 2) Invidious — github.com/iv-org/invidious — an alternative YouTube front-end with no ads, no tracking and no account. 3) OpenMAIC — github.com/THU-MAIC/OpenMAIC (Tsinghua University) — type a topic or drop in a document and it builds a whole AI classroom with AI teachers and AI classmates. 4) Academic Research Skills — github.com/Imbad0202/academic-research-skills — a team of AI agents inside Claude Code that researches a topic, writes the paper, then reviews/revises it like a professor; narration says over 45,000 stars while the on-screen graphic shows 60.3k (GitHub search showed ~60.5k at check time — discrepancy is in the video itself). 5) MiniMind — github.com/jingyaogong/minimind (~76.4k stars claimed on screen) — train a 64M-parameter LLM completely from scratch in about 2 hours on an RTX 3090 for about $0.42 / ~3 yuan of GPU time, to see how models like ChatGPT work from the inside. Star, trending and cost figures are the creator's claims, not independently verified beyond the GitHub star counts noted above.
- **Key takeaways:** The useful pattern is swapping the model under a Claude Code-style agent (OpenClaude) and learning LLM internals by training a tiny model end-to-end cheaply (MiniMind); the other three are a privacy YouTube front-end, an AI classroom generator, and a Claude Code research/paper pipeline.
- **Useful for Claude Code:** Try OpenClaude with a free/local model as a fallback coding agent and compare it against Claude Code on a small repo; run MiniMind once to understand pretraining/fine-tuning mechanics first-hand; Academic Research Skills is a reference multi-agent pipeline (research → write → review → revise) worth mining for skill/agent design even outside academia. Invidious/OpenMAIC are lower priority unless Pedro wants ad-free YouTube research or generated lessons.
- **Gated info:** Keyword "REPO" commented as @pedro__rossetto on 2026-12-11 21:40 -03 (comment count 66→67; nothing liked/shared/followed/saved). DM had not arrived at check time (~21:41 -03, keyword searches for OpenClaude/MiniMind/biswash empty), so the five links above were verified via GitHub search from the on-screen owners instead of the DM. Retrieval still pending if the bot replies later.

## Answers to Claude's questions

### A to Q1 — 2026-12-10
Pergunta: o motor do #32 (#32, @ghostless.ai) tem nome ou URL do GitHub em algum quadro? É Sculta, Forma (#13), o do @softwaresolved, ou outra coisa?

Resposta curta: não — nenhum quadro do vídeo mostra o nome do motor nem URL do GitHub, e a legenda também não nomeia (só "comment 3D"). Os 61 comentários do post são só "3d" + respostas do criador ("check your DMs"). Verificado quadro a quadro (vídeo de ~41 s).

O único texto parecido com um nome aparece no rodapé da caixa de código do motor, ~0:10–0:15: "mug.sculta · 4 lines" — ou seja, um arquivo com extensão .sculta. Isso identifica o motor como o Sculta (#54): mesmo tamanho (1,7 MB), mesmo "4 lines", mesma checagem de watertight e o mesmo exemplo do mug do README do projeto.

Conclusão: #32 é o Sculta. E #13 (Forma) e #54 (Sculta) são o mesmo projeto — Forma era o nome anterior, renomeado para Sculta em 7 de dezembro. Então #13, #32 e #54 são uma só ferramenta, não três — avalie só o Sculta (github.com/wrong-nebula/sculta). O reel do @softwaresolved (motor Rust de 1,7 MB) provavelmente é o mesmo Sculta, mas não foi verificado: o Pedro pediu para deixar aqueles dois reels por enquanto.

Ressalva: o vídeo diz Blender 792 MB, enquanto o README do Sculta diz 953 MB — provavelmente versões diferentes do Blender; não muda a identificação, dada a extensão .sculta no quadro.

### A to Q2 — 2026-12-10
Pergunta: os outros 9 nomes de repositórios do #38 aparecem nos quadros? Listar os 12 em ordem, com o timestamp de cada um.

Resposta curta: não — só 6 dos 12 aparecem na tela; os itens 07–12 do post do Kensei (@0xKense1, fonte citada) não aparecem em nenhum quadro do vídeo (~48 s). Não há owner/repo nem URLs do GitHub na tela; os nomes aparecem só como títulos. Tempos aproximados (±2 s):

1. ~0:11–0:12 — Rust Blender MCP
2. ~0:17–0:18 — Claude Blender Skills
3. ~0:23–0:24 — CadQuery
4. ~0:32–0:33 — UniRig
5. ~0:35–0:36 — Motion2MixamoRig
6. ~0:41–0:42 — Assimp

Os outros 6 só existem no post original do Kensei no X — o vídeo não os mostra, então não dá para listá-los com timestamps sem inventar. Se precisar da lista completa, o caminho é o post do @0xKense1, não este reel.

Observação: no quadro do Assimp aparece "37+" formatos, mas a narração e a legenda dizem "over 40" — divergência entre gráfico e narração.

### A to Q3 — 2026-12-10
Pergunta: o LocalScript do highlight do personagem do #73 aparece na tela? Transcrever o código exatamente como mostrado, com timestamps, e dizer se alguma parte está cortada ou ilegível. E o skybox é um asset específico nomeado ou qualquer resultado de "sky"?

Resposta curta: não — o código NÃO aparece em nenhum quadro do vídeo. O vídeo mostra a inserção do LocalScript (~34–38 s: StarterPlayerScripts → "+" → "LocalScript" → cartão "PASTE"), mas o editor aberto mostra só o texto-padrão do Roblox, `print("Hello world!")`, e o vídeo remete aos comentários ("CAN … COMMENTS … EASILY", ~38–39 s). Verificado quadro a quadro em duas passagens (passos de 1 s + ampliação do quadro do editor). O código real está num comentário do próprio criador (@khgamestudios, 2026-12-09, 38 curtidas, "Copy paste this script:"), transcrito abaixo exatamente como está lá — inclusive o `0 ,0` com espaço antes da vírgula no FillColor:

```lua
local Player = game.Players.LocalPlayer

Player.CharacterAdded:Connect(function(Character)
	local Highlight = Instance.new("Highlight")
	Highlight.Parent = Character
	Highlight.FillTransparency = 0.8
	Highlight.FillColor = Color3.fromRGB(0, 0 ,0)
	Highlight.OutlineColor = Color3.fromRGB(0, 0, 0)
	Highlight.Enabled = true
	Highlight.DepthMode = Enum.HighlightDepthMode.Occluded
	Highlight.Adornee = Character
end)
```

Nada cortado nem ilegível — o código não está no vídeo, está no comentário. Alternativa dita pelo criador em outro comentário: em vez do script, dá para colocar um Highlight direto em StarterCharacterScripts.

Skybox: não é um asset específico nomeado — é qualquer resultado da busca "sky" na Toolbox / Creator Store (~30–32 s, "Showing 1000 results for sky"). A grade mostra "Realistic Sky", "Aesthetic sky", "Starry night sky", "Obby Sky", "Sky-Realistic", "Anime sky", "Anime Sky of the inspiration" ($2.99), "Classic Roblox Sky (SKYBOX)", "CakeUp Night Sky Galaxy…" — sem nomes de criadores e sem nenhuma seleção mostrada na tela. O céu aplicado (~33 s, céu azul com nuvens grandes estilo anime) lembra visualmente a miniatura "Anime sky", mas isso não é confirmado pelo vídeo.

Correções ao resumo do #73 (valores conferidos quadro a quadro): Bloom é Size 24 (Intensity 1, Threshold 2), não 56; TintColor no campo do Properties é [245, 234, 255] — o texto sobreposto no vídeo diz 243.
