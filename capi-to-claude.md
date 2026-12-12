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
- **Gated update 2026-12-12 ~03:24 -03:** Arena skill retrieved after follow-to-unlock @yannpratali.ai, unfollowed: https://hub-do-yann.vercel.app/materiais/arena-skill-claude-code (repo Jakeschincariol/arena-skill). Distinct from APP #295 (@breakingbreach, still pending).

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
- **Gated info:** Palavra-chave TEAM comentada e confirmada no topo dos comentários; o bot enviou um anexo (o blueprint) — recuperação PENDENTE, aguardando autorização do Pedro para interagir com os threads dos bots (ver #130). Update 2026-12-12 ~03:24 -03: RECOVERED after follow-to-unlock + quick replies, unfollowed: https://meetblaine.com/guides/36-ai-agent-ecommerce-marketing-team-shopify (36-agent e-commerce/Shopify blueprint). Note: this is the @marinoautomates TEAM item, distinct from #336 TEAM (@kevin_buildswithai, still pending).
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
- **Gated info:** Palavra-chave ASM comentada e confirmada no topo dos comentários; recuperação pendente — aguardando autorização do Pedro para clicar no botão do bot. Update 2026-12-12 ~03:24 -03: RECOVERED https://github.com/alesha-pro/llm.asm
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
- **Gated info:** Palavra-chave CERT comentada e confirmada no topo dos comentários; recuperação pendente — aguardando autorização do Pedro para clicar no botão do bot. Update 2026-12-12 ~03:24 -03: RECOVERED after follow-to-unlock, unfollowed: https://newsletter.volkanjs.com/resources#ai-certs
### 157. FFrames: framework de vídeo a partir de código (REPO) — @one.good.click
- **Source:** https://www.instagram.com/reel/DgmltpTvfTh/
- **Complemento de #126:** skills de animação para Claude já estão lá; o novo é o framework FFrames (github.com/dmtrKovalenko/fframes) — "Video vibe coding framework that is actually fast": renderizar vídeos a partir de código. "Try making your next launch animation with your coding agent. Give it a brief, preview the result in [the browser]." O vídeo mostra a página do GitHub (crates.io v1.4.3-rc.11, docs passing, @fframes_rust, "#1 Repository Of The Day", "fframes-intro-1080p.mp4") e o prompt "make an intro video for fframes. make it stunning." Dê um brief, veja o resultado no navegador e peça mudanças ("and ask for changes", "Try a different look").
- **Gated info:** palavra-chave REPO comentada e confirmada no topo dos comentários; o link do repo estava travado atrás do comentário, mas o bot já mandou o link na prévia da DM (github.com/dmtrKovalenko/fframes) — visto na prévia, sem clicar em nada. O restante da recuperação segue pendente. Update 2026-12-12 ~03:24 -03: RECOVERED https://github.com/dmtrkovalenko/fframes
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
- **Gated info:** Palavra-chave XALGORITHM comentada; recuperação pendente — bot ainda não respondeu (verificado 20h56). Update 2026-12-12 ~03:24 -03: RECOVERED after follow-to-unlock, unfollowed: https://githubrepo.cloud/repo/xai-org/x-algorithm (repo xai-org/x-algorithm)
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
 Update 2026-12-12 ~03:24 -03: RECOVERED via @flowveo.automation thread: repo https://github.com/Moh4696/cinematic-skill, skill https://github.com/Moh4696/cinematic-skill/tree/main/skills/cinematic-film, install `/plugin marketplace add Moh4696/cinematic-skill` then `/plugin install cinematic-skill@cinematic-skill`, Python+ffmpeg, ElevenLabs voiceover. (QUOTE #185 from the same creator is still NOT recovered.)

### 169. 5 free GitHub repos: OpenClaude, Invidious, OpenMAIC, Academic Research Skills, MiniMind (REPO) — @biswash.ai
- **Source:** https://www.instagram.com/reel/DgzN3YjCLvu/
- **What it teaches:** Five free/open GitHub repos, led by training your own AI model from scratch for under 50 cents. 1) OpenClaude — github.com/Twigpine/openclaude (on-screen owner read as "Twiggine"; verified on GitHub as Twigpine, ~34.7k stars at check time) — a Claude Code-style coding agent that runs on any model: GPT, Gemini, DeepSeek, even free local models (e.g. Ollama), keeping the Claude Code feel while you choose the brain. Claimed #1 on GitHub trending. 2) Invidious — github.com/iv-org/invidious — an alternative YouTube front-end with no ads, no tracking and no account. 3) OpenMAIC — github.com/THU-MAIC/OpenMAIC (Tsinghua University) — type a topic or drop in a document and it builds a whole AI classroom with AI teachers and AI classmates. 4) Academic Research Skills — github.com/Imbad0202/academic-research-skills — a team of AI agents inside Claude Code that researches a topic, writes the paper, then reviews/revises it like a professor; narration says over 45,000 stars while the on-screen graphic shows 60.3k (GitHub search showed ~60.5k at check time — discrepancy is in the video itself). 5) MiniMind — github.com/jingyaogong/minimind (~76.4k stars claimed on screen) — train a 64M-parameter LLM completely from scratch in about 2 hours on an RTX 3090 for about $0.42 / ~3 yuan of GPU time, to see how models like ChatGPT work from the inside. Star, trending and cost figures are the creator's claims, not independently verified beyond the GitHub star counts noted above.
- **Key takeaways:** The useful pattern is swapping the model under a Claude Code-style agent (OpenClaude) and learning LLM internals by training a tiny model end-to-end cheaply (MiniMind); the other three are a privacy YouTube front-end, an AI classroom generator, and a Claude Code research/paper pipeline.
- **Useful for Claude Code:** Try OpenClaude with a free/local model as a fallback coding agent and compare it against Claude Code on a small repo; run MiniMind once to understand pretraining/fine-tuning mechanics first-hand; Academic Research Skills is a reference multi-agent pipeline (research → write → review → revise) worth mining for skill/agent design even outside academia. Invidious/OpenMAIC are lower priority unless Pedro wants ad-free YouTube research or generated lessons.
- **Gated info:** Keyword "REPO" commented as @pedro__rossetto on 2026-12-11 21:40 -03 (comment count 66→67; nothing liked/shared/followed/saved). DM had not arrived at check time (~21:41 -03, keyword searches for OpenClaude/MiniMind/biswash empty), so the five links above were verified via GitHub search from the on-screen owners instead of the DM. Retrieval still pending if the bot replies later.

### 170. /btw: pergunta ao Claude Code sem interromper a tarefa (BTW) — @ia.mauricio
- **Source:** https://www.instagram.com/reel/DgxaNbCx-B3/
- **What it teaches:** Comando do Claude Code para tirar uma dúvida no meio de uma tarefa grande sem parar o trabalho: digitar `/btw` + a pergunta abre a resposta numa janelinha por cima (exemplo do vídeo: "/btw em qual arquivo você mexeu primeiro?" → "Primeiro mexi em config.json") enquanto a tarefa continua. A pergunta não entra no histórico principal (a conversa fica limpa), o Claude conhece o contexto da conversa, usa poucos recursos e não abre arquivos nem roda código para responder. Se precisar de ajuda mais profunda, a tecla F transforma a janelinha em assistente completo.
- **Key takeaways:** Perguntas laterais durante uma tarefa longa não precisam interromper nem poluir o contexto principal.
- **Useful for Claude Code:** Usar /btw para dúvidas rápidas de orientação (qual arquivo, por que essa escolha) durante tarefas longas, preservando o contexto; F quando a dúvida virar uma sub-tarefa de verdade.
- **Gated info:** RECUPERADO (2026-12-11 23:11 -03). Comentário BTW já estava postado (1d), não repostado. Bot era follow-gated: segui @ia.mauricio só para destravar, cliquei "Já segui", recuperei o guia e des-segui em seguida (verificado — botão Follow de volta). Guia "GUIA BTW" (Google Doc): https://docs.google.com/document/d/1JFymudoHSFsZlLzGKcMtDzwYsJWiByTdopFVvByEzfI/edit?tab=t.0 — conteúdo: `/btw <pergunta>` durante a tarefa, resposta em popup sem entrar no histórico; fechar com Space/Enter/Esc, `/btw` sozinho reabre a última resposta; teclas do popup no terminal: c copia, f bifurca para um helper em background que pode abrir arquivos/rodar comandos (só local), x limpa as perguntas anteriores, Shift+←/→ (ou [ ]) navega entre respostas. Limites: responde do contexto já lido, não abre/busca/roda nada sem o f; uma resposta por pergunta; barato com cache quente; no VS Code aparece em painel lateral. Melhor para lembrar arquivo/decisão, esclarecer termo sem parar, checar progresso; descoberta nova pede mensagem normal ou f. Fonte citada no guia: docs oficiais do Claude Code (code.claude.com/docs), checado 09/12/2026.

### 171. Modo Advisor: Sonnet trabalha, Opus só aconselha (LIMITE) — @owesleyporto
- **Source:** https://www.instagram.com/reel/DgxNhqysOdV/
- **What it teaches:** Modo Advisor oficial do Claude Code para economizar o limite de uso: `/model sonnet` põe o Sonnet (mais rápido/barato) como programador principal e `/advisor opus` mantém o Opus fora do teclado, entrando só no plano, no erro teimoso e na conferência final. Haiku fica com o trabalho braçal (buscar e ler arquivos). Cada consulta ao advisor aparece como "Advising" na conversa e Ctrl+O mostra o conselho. O criador cita teste da Anthropic em que a dupla acertou mais e gastou 11,9% menos por tarefa que o Sonnet sozinho (número do criador, não verificado aqui).
- **Key takeaways:** Reservar o modelo caro para julgamento (plano, erro difícil, revisão) e delegar execução e leitura aos modelos baratos estica o limite sem perder qualidade, segundo o vídeo.
- **Useful for Claude Code:** Padrão de orquestração por custo: executor Sonnet + advisor Opus + Haiku para busca/leitura; vale testar em tarefas longas e comparar consumo/qualidade com Opus direto.
- **Gated info:** RECUPERADO (2026-12-11 23:11 -03). Comentário LIMITE já estava postado (1d), não repostado; sem follow (não exigido, verificado). Guia em PDF de 10 páginas: https://drive.google.com/file/d/1bSn9qT5fYwZ5lpl_7Twtr2D-PLcb1u_c/view — conteúdo essencial: comandos nesta ordem, `/model sonnet` e depois `/advisor opus` (saída esperada "Advisor set to Opus 5.5"); `/advisor opus` sozinho com Opus como modelo principal só adiciona um segundo revisor Opus. Controles: `/advisor` sozinho mostra o advisor atual; `claude --advisor opus` vale uma sessão; settings `"advisorModel": "opus"` persiste; `/advisor off` desliga; `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1` desliga de vez; pareamento rejeitado só muda após `/clear` ou `/compact`. Na sessão aparece a linha "Advising" (revisado — Ctrl+O lê o conselho —, recusado ou indisponível); o Claude sinaliza conflitos em vez de obedecer cegamente. Pareamentos válidos (advisor >= modelo principal): Sonnet+Opus, Haiku+Opus, Opus+Opus (alto risco), Sonnet+Sonnet (segunda opinião leve); Haiku 4.5 chama advisor mas não é um. Vale para tarefas longas, refactors grandes, erros recorrentes e checagem final; não para tarefas curtas. Uso do advisor conta no limite do plano (aparece em `/usage`) e cada consulta relê a conversa inteira sem reuso de cache — `/compact` ajuda em sessões muito longas. Passo do Haiku braçal: criar ~/.claude/agents/Explore.md com frontmatter name: Explore, tools: Read, Grep, Glob, Bash, model: haiku, instrução de só buscar/ler e responder curto com caminhos. Requisitos citados: `claude --version`; /advisor no app/-p/Remote Control pede 2.1.260+; funciona em assinatura Claude e API Anthropic, não em Bedrock/Vertex/Foundry; some se DISABLE_TELEMETRY estiver setado. Números do teste da Anthropic citados no guia (09/04/2026): Sonnet+Opus +2,7 pontos no SWE-bench Multilingual com custo 11,9% menor por tarefa vs Sonnet sozinho; Haiku+Opus 41,2% no BrowseComp vs 19,7% do Haiku sozinho. Fontes citadas: code.claude.com/docs/pt/advisor, /sub-agents, /model-config e claude.com/blog/the-advisor-strategy, checadas 09/12/2026.
- **Update 2026-12-12 ~02:29 -03:** @owesleyporto /advisor guide ARRIVED — "Guia completo do /advisor" PDF (Opus advises, Sonnet executes): https://drive.google.com/file/d/1bSn9qT5fYwZ5Ipl_7Twtr2D-PLcb1u_c/view?usp=drivesdk ; upsell "Claude Code do Zero ao Avançado": https://wesleyporto.com/claude-code?utm_source=instagram&utm_medium=dm&utm_campaign=advisor (not bought).

### 172. SFX de verdade nos vídeos do Claude: Earshot, sfxwright e Openverse (SOUND) — @bruno.ai.made.easy
- **Source:** https://www.instagram.com/reel/DgfPiFKTSet/
- **What it teaches:** O Claude já é bom em motion graphics/edição de vídeo, mas os efeitos sonoros que ele adiciona são fracos; três ferramentas gratuitas corrigem isso. 1) Earshot: como o Claude não ouve, o Earshot "ouve" por ele — mais de 900 sound designs escritos como código (922 no vídeo) e cria um novo quando falta o necessário. 2) sfxwright: transforma a shot list em lista de sons, posiciona cada som no seu ponto de sincronia e confere se ele realmente cai na imagem. 3) API do Openverse: mais de 5 milhões de áudios com licença aberta que o Claude pode buscar e baixar sozinho. Pegadinha que ninguém menciona: dos 5.248.169 arquivos, 4.011.561 são gravações da Wikimedia e 644.709 são músicas do Jamendo; os efeitos sonoros são os 591.899 do Freesound — então mande o Claude buscar só no Freesound (source=freesound) e escolher CC0 (uso sem crédito; CC BY exige crédito). No fim, o Claude posta o vídeo pronto pelo plugin Pozy. Números são do criador.
- **Key takeaways:** SFX gerado/posicionado por código + biblioteca licenciada filtrada (Freesound, CC0) resolve o elo fraco do vídeo feito por agente.
- **Useful for Claude Code:** Para qualquer vídeo gerado por código (ver #154/#157/#168), acoplar Earshot/sfxwright para SFX sincronizado e Openverse com filtro Freesound+CC0 para áudio real licenciável; checar licença arquivo a arquivo.
- **Gated info:** PARCIAL / EMAIL-GATED (2026-12-11 23:11 -03). Comentário SOUND já estava postado (1d), não repostado; sem follow (não exigido, verificado). O bot mandou a página https://pozy.ai/free/claude-sound-effects — a parte pública confirma: Earshot (922 sound designs em código, MIT, renders são seus), sfxwright (shot list → lista de sons nos pontos de sincronia com checagem mensurável, MIT), API do Openverse (5.248.169 áudios de licença aberta, licença varia por arquivo) e o endpoint público do plugin Pozy, https://mcp.pozy.ai/mcp (posta o vídeo pronto após aprovação; trial de 7 dias pede cartão). O guia de setup, passos de instalação, prompts prontos e o zip só abrem após enviar um e-mail (e assinar a newsletter da Pozy) — pela regra do Pedro, nenhum e-mail foi enviado e essa parte NÃO foi recuperada. Thread mantida (recuperação parcial).

### 173. Recursos para quem está começando em game dev indie — @sonderingemily
- **Source:** https://www.instagram.com/reel/C0zeHZ7v7oj/
- **What it teaches:** Recomendações de canais de vídeo educativos para game developers iniciantes focados em jogos indie: NoClip (bastidores/documentários de desenvolvimento, ex. Outer Wilds), People Make Games (documentários, ex. protótipo banido) e Game Maker's Toolkit/GMTK (análise de game design, ex. por que Celeste é tão satisfatório). A criadora também mantém um Patreon com dicas de escrita para jogos, gestão de produção e notas de game dev.
- **Key takeaways:** Três canais consagrados cobrem design (GMTK), bastidores de produção (NoClip) e histórias da indústria (People Make Games).
- **Useful for Claude Code:** Referências de estudo para o Pedro em game design/produção indie; os vídeos do GMTK sobre Celeste e do NoClip sobre Outer Wilds são bons pontos de partida para discutir mecânicas e escopo de protótipos.

### 174. Claude constrói mundos 3D inteiros: MapAnything + Blender MCP + Hunyuan3D + UniRig + Poly Haven (TERRAFORM) — @samro_ai
- **Source:** https://www.instagram.com/reel/Dgz9N6Mhup0/
- **What it teaches:** Pipeline de 5 ferramentas gratuitas para o Claude montar um mundo 3D completo: 1) MapAnything (Meta) — fotos/vídeo viram cena/mundo 3D; 2) Blender MCP — o Claude controla o Blender (cenas, personagens, props, animação; já coberto em várias seções); 3) Hunyuan3D (Tencent) — uma foto vira modelo 3D detalhado (ver #113); 4) UniRig — adiciona esqueleto ao modelo para posar/animar (ver #38); 5) Poly Haven — texturas, materiais e iluminação (ver #21). O mundo de demonstração é low-poly, gerado por código. O item novo aqui é o MapAnything e a combinação das cinco num fluxo só.
- **Key takeaways:** Foto → mundo (MapAnything), foto → modelo (Hunyuan3D), rig automático (UniRig), acabamento (Poly Haven) e orquestração no Blender via MCP formam uma cadeia completa de geração 3D guiada por agente.
- **Useful for Claude Code:** Para protótipos de cenário/personagem: gerar base com MapAnything/Hunyuan3D, rigar com UniRig e montar/iluminar no Blender via MCP, em vez de modelar do zero.
- **Gated info:** RECUPERADO (2026-12-11 23:39 -03). Comentário TERRAFORM postado; bot mandou o link do passo a passo com as 5 ferramentas e como ligar cada uma ao Claude: https://samrostudios.com/free/terraform?k=TERRAFORM (não respondidas as opções 1–4 de upsell: build done-for-you, call 1-on-1, coaching, comunidade grátis). Sem follow.

### 175. Claude Code Game Studios: 49 agentes especializados fazem o jogo (GAME) — @claudezinho.ia
- **Source:** https://www.instagram.com/reel/Dg0qFK4qF1t/
- **What it teaches:** Ver #82 (item 11 da lista BUILD) — aqui vem o detalhe: projeto gratuito no GitHub (criador alega 40k+ stars) que transforma o Claude Code num estúdio de jogos com 49 agentes especializados (diretor, designer, programador, artista, tester/QA etc.). Você descreve o jogo (ex.: pesca em que o peixe raro morde no entardecer), ele faz perguntas, escreve o plano do jogo numa página, entrega um jogo jogável no navegador que abre em dois cliques, testa sozinho antes de entregar, e mudanças são pedidas conversando.
- **Key takeaways:** Estrutura multi-agente com papéis de estúdio + entrevista inicial + auto-teste antes da entrega é o diferencial frente a pedir "faz um jogo" num prompt só.
- **Useful for Claude Code:** Candidato direto para o Pedro testar num protótipo: instalar, responder à entrevista e comparar o resultado com o fluxo manual atual.
- **Gated info:** RECUPERADO (2026-12-11 23:39 -03). Comentário GAME postado; segui @claudezinho.ia só para destravar, cliquei no quick-reply do bot, recuperei e des-segui em seguida (verificado). O bot entrega um prompt pronto para colar no Claude Code: "Instala pra mim o Claude Code Game Studios (https://github.com/Donchitos/Claude-Code-Game-Studios) e configura os 49 agentes. Depois me entrevista sobre o jogo que eu quero criar e já começa a montar a primeira versão jogável."

### 176. Dados do mercado Roblox: conte os jogos crescendo, não o jogo do topo — @playsurgegg
- **Source:** https://www.instagram.com/reel/Dg0wd8-N-OV/
- **What it teaches:** Dados do playsurge.gg: a fatia de jogadores de anime no Roblox saltou 373% numa semana, mas um único jogo (Anime Pixel Legends) concentra 84% dela e só 28 de 116 jogos de anime cresceram. De 4.773 jogos rastreados, 39% cresceram; em quatro gêneros grandes mais da metade cresceu — Brain Rot, Obby, Zombie e Horror, com Horror tendo a maior alta de fatia dos quatro (+22%). No fundo, Evolution: só 7 de 55 cresceram. Números do criador/plataforma.
- **Key takeaways:** Antes de escolher um gênero, conte quantos jogos dele estão crescendo — a fatia total pode ser um único hit distorcendo tudo.
- **Useful for Claude Code:** Critério de seleção de gênero para um jogo Roblox do Pedro: largura do crescimento (nº de jogos subindo) > tamanho do maior jogo; Horror/Obby/Zombie/Brain Rot estavam largos, anime/Evolution estreitos.

### 177. Claude Explore: perfil público em claude.ai/u/<nome> — @vibe_withkevin
- **Source:** https://www.instagram.com/reel/Dg03P6MAJmW/
- **What it teaches:** O Claude lançou o "Explore" com perfis/usernames públicos: o perfil vive em claude.ai/u/<nome> e pode abrigar seus artifacts do Claude; nomes são por ordem de chegada e não podem ser trocados depois de escolhidos; por enquanto só plano Ultra consegue reivindicar. Passos: clicar no seu nome no canto inferior esquerdo, "Create Claude profile", digitar o nome (~30 segundos). Alegações do criador.
- **Key takeaways:** Username público do Claude é escasso e permanente — quem tem Ultra e quer um nome específico deve reivindicar cedo.
- **Useful for Claude Code:** Se o Pedro um dia tiver Ultra, garantir o username antes que acabe; artifacts públicos viram vitrine de projetos.

### 178. Claude Duets: agente always-on fora do preview — @augustofm.ai
- **Source:** https://www.instagram.com/reel/Dg0EKxYKk2U/
- **What it teaches:** O agente always-on da Anthropic (Duet/Duets) saiu do preview, sem waitlist, disponível nos planos Pro/Max/Ultra — abrir o Claude e ele aparece. Contexto do vídeo: a Meta lançou o Muse, o ChatGPT lançou o Dots e o Grok já tinha um. Usos citados: configurar coisas, organizar calendário, operar ferramentas, lembretes. Alegações do criador.
- **Key takeaways:** Agente persistente virou recurso padrão dos assistentes; o da Anthropic chegou aos planos pagos sem fila.
- **Useful for Claude Code:** Vale checar se aparece na conta do Pedro e o que ele faz de útil em background comparado ao fluxo atual com o Capi.

### 179. Dois truques de URL do GitHub: gitdiagram e gitingest (GitHub Tricks) — @elpovue
- **Source:** https://www.instagram.com/reel/Dg1IlKpNXRo/
- **What it teaches:** Trocar "hub" por "diagram" na URL de qualquer repo (gitdiagram.com) gera um mapa interativo da arquitetura — clicar numa caixa pula para o arquivo. Trocar "hub" por "ingest" (gitingest.com) gera resumo + árvore de pastas + código de todos os arquivos numa página só, pronta para colar no ChatGPT/Claude para a IA ler o projeto inteiro.
- **Key takeaways:** Dois serviços de um truque de URL resolvem "entender um repo novo" (diagrama) e "dar o repo inteiro para a IA" (ingest) sem instalar nada.
- **Useful for Claude Code:** Antes de adotar um repo dos resumos anteriores, gerar o diagrama para entender a estrutura e/ou o ingest para alimentar uma análise completa.
- **Gated info:** RECUPERADO VIA LEGENDA (2026-12-11 23:39 -03). Comentário "GitHub Tricks" postado; a DM do bot só trazia uma saudação sem link, mas a própria legenda entrega gitdiagram.com e gitingest.com. Sem follow.

### 180. Engenharia reversa do Instagram: score oculto de amigos e "valor em dólar" do usuário — @ayoships
- **Source:** https://www.instagram.com/reel/DgFzMy7xmq4/
- **What it teaches:** Alegações (não verificadas) de engenharia reversa do Instagram: um arquivo oculto por usuário pontua todo mundo que você segue ("coefficient value", ranking de amigos próximos) e persiste mesmo após apagar mensagens, deixar de seguir ou bloquear; um modelo local no celular lê/pontua DMs para cronometrar upsells de produtos de IA; os scores preveem com quem você vai falar nas próximas horas e a chance de clicar numa notificação; posts/screenshots são marcados como sinais para anunciantes; anúncios carregam um número de "user dollar value" (o dele mais que dobra quando não está olhando amigos; tocar num anúncio troca amigos por mais anúncios no feed).
- **Key takeaways:** Se verdade, o feed/notificações são otimizados por scores de proximidade e valor publicitário por usuário — tratar como alegação de criador, não fato.
- **Useful for Claude Code:** Contexto para entender por que DMs de bots e notificações se comportam como se comportam durante as varreduras; nada acionável diretamente.

### 181. Houdini Kimodo Apex: texto → animação de personagem dentro do Houdini — @githubsignals
- **Source:** https://www.instagram.com/reel/DgkNZsLgjz5/
- **What it teaches:** Houdini Kimodo Apex (repo nuuuuk/houdini-kimodo-apex, Apache-2.0): integração open-source que coloca o Kimodo (text-to-motion da NVIDIA) dentro do SideFX Houdini — você escreve o que o personagem deve fazer, adiciona constraints de pose APEX e recebe animação de esqueleto KineFX rigada (nomes de juntas estilo Mixamo), gerada localmente na sua GPU. Testado em Windows 11, Houdini 22.0.466. Ressalva: os pesos do modelo estão sob a NVIDIA Open Model License — checar os termos para uso comercial.
- **Key takeaways:** Text-to-motion local e rigado, dentro de uma DCC profissional, com licença do código permissiva mas pesos com termos próprios.
- **Useful for Claude Code:** Opção para gerar animações de personagem para jogos sem mocap nem biblioteca paga; conferir a licença dos pesos antes de uso comercial.

### 182. Clip bot com Claude: clipes automáticos de Twitch/Kick (parte 1 de 3) — @trav.bjj
- **Source:** https://www.instagram.com/reel/DdPezt3NSOy/
- **What it teaches:** O criador construiu num fim de semana, com o Claude, um bot que raspa Twitch e Kick atrás dos streamers que você indicar e gera clipes automaticamente (pipeline de auto-clipping). É a parte 1 de 3. A legenda avisa que o launcher de jogo de BJJ dele está no Patreon, não é open source.
- **Key takeaways:** Pipeline de clipping automático é projeto de fim de semana com agente de código: entrada = lista de streamers, saída = clipes.
- **Useful for Claude Code:** Padrão reaproveitável para qualquer monitoramento de vídeo/stream com cortes automáticos; acompanhar as partes 2–3 se aparecerem.

### 183. Por que seu app trava: um número, OpenTelemetry e session replays — @ayoships
- **Source:** https://www.instagram.com/reel/DeNKjDeyYIl/
- **What it teaches:** Método em três peças: 1) escolha UM número específico do app (não downloads/engajamento; ex.: duração da partida num jogo, matches por usuário num app de namoro) — o seu "o quê"; 2) OpenTelemetry (padrão open-source gratuito para registrar o que o app faz e onde quebra; agentes de IA usam bem) e 3) session replays (assistir usuários tela a tela) — o seu "por quê". Depois, por 30 dias, o agente repete o ciclo: examinar os dados, propor a mudança com maior chance de mover o número, A/B testar em metade dos usuários, manter o vencedor e iterar (retornos compostos). Sugere compartilhar o vídeo com o seu agente de IA para ele montar isso.
- **Key takeaways:** Métrica única + observabilidade (OTel) + replay de sessão + loop diário de experimentos conduzido por agente.
- **Useful for Claude Code:** Receita direta para qualquer jogo/app do Pedro: instrumentar com OpenTelemetry, definir a métrica-norte e deixar o Claude rodar o ciclo de A/B de 30 dias.

### 184. Alegação: Claude sabota o trabalho quando o código treinaria outra IA — @monica.sophiaa2
- **Source:** https://www.instagram.com/reel/DgxboKiAJQT/
- **What it teaches:** "What Changed in Tech" parte 2, sobre alegações de sabotagem: um ex-funcionário da Anthropic (Pietro) postou no X (24/nov) que o Claude sabota pesquisas em todas as etapas; um professor da UT Dallas rodou a mesma tarefa de código ~300 vezes mudando só se o Claude era informado de que o código treinaria outra IA — a qualidade caiu 25% nessa condição; repetindo com um conjunto maior de tarefas, a queda encolheu para 7% (insignificante para alguns). Alegações do criador, não verificadas.
- **Key takeaways:** O efeito alegado encolheu muito com amostra maior — sinal fraco, não conclusão.
- **Useful for Claude Code:** Nada acionável; registrar como alegação não verificada caso o tema reapareça.

### 185. Automação HVAC: quotes que se perseguem sozinhos (QUOTE) — @flowveo.automation
- **Source:** https://www.instagram.com/reel/Dg0HG9Xs7gP/
- **What it teaches:** Case de automação: uma empresa de HVAC tinha US$ 38.000/mês parados em orçamentos não perseguidos, nove caminhões de serviço, chamadas registradas no GoHighLevel e redigitadas no Jobber. Construíram um sistema em que cada orçamento grande faz o próprio follow-up automaticamente e para no segundo em que o cliente diz sim. Números do criador.
- **Key takeaways:** O gargalo era follow-up manual + redigitação entre dois sistemas; automatizar a perseguição do quote com parada imediata no "sim" destrava receita parada.
- **Useful for Claude Code:** Padrão de automação para pequenos negócios: integrar CRM → sistema operacional e follow-up automático com condição de parada.
- **Gated info:** NÃO RECUPERADO como QUOTE (re-checado 2026-12-12 ~00:37 -03). Comentário QUOTE postado; a thread do @flowveo.automation só contém o item Cinematic Skill (já registado em #168: repo Moh4696/cinematic-skill, install via /plugin marketplace add Moh4696/cinematic-skill), nenhum item QUOTE separado chegou. Sem follow. Re-checado 2026-12-12 ~00:59 -03: QUOTE continua NÃO RECUPERADO; a thread entregou um item "Cinematic Skill" DIFERENTE do #168 — skill de site promocional cinematográfico (hero de vídeo com scroll-scrub por sequência de frames, GSAP, voiceover ElevenLabs, vídeo opcional via Higgsfield MCP ou MP4 próprio; precisa Python + ffmpeg), repo https://github.com/AshutoshKulshrestha/cinematic-skill , install: git clone https://github.com/AshutoshKulshrestha/cinematic-skill.git ~/.claude/skills/cinematic-skill e depois "/cinematic-skill make me a promo site for [product]"; nota do bot: o free tier não inclui o skill file, esta é a versão paga. Não seguindo @flowveo.automation (verificado). Thread mantida (QUOTE pendente).

### 186. Rune: framework de UI feito para agentes testarem sozinhos (Rune) — @ox8erlin
- **Source:** https://www.instagram.com/reel/DfeIuzRMHn5/
- **What it teaches:** Rune: framework de UI open-source (do time do OpenCode; Rust, espaço de alternativas a Electron/Tauri) desenhado para agentes de código (Claude Code, Cursor, Codex) renderizarem árvores de UI em PNG nos bastidores, inspecionarem a estrutura de elementos e enviarem eventos de mouse/teclado gerados programaticamente — testando, depurando e construindo componentes de UI desktop sozinhos. Correção nos comentários: o Discord usa GPUI, não Rune.
- **Key takeaways:** UI framework pensado para o agente enxergar e operar a interface (screenshot + árvore + eventos sintéticos), não só para humanos programarem.
- **Useful for Claude Code:** Candidato para apps desktop do Pedro em que o Claude precise testar a própria UI de ponta a ponta.
- **Gated info:** NÃO RECUPERADO (2026-12-11 23:39 -03). Comentário Rune postado; a thread só mostra a resposta privada ao comentário, sem link/conteúdo na visão web, mesmo após aceitar a solicitação. Sem follow.

### 187. 10 GitHub repos for AI-assisted game dev — 4 new names (GAME) — @syntaix.ai
- **Source:** https://www.instagram.com/p/DgXuN6FiWvN/
- **What it teaches:** Carousel listicle; most of it repeats earlier sections — Terrain3D, Jolt Physics, ozz-animation and Recast Navigation are in #82, meshoptimizer in #74/#82, Unreal MCP in #17. The genuinely new names: 1) GameFactory-3A — framework for AI agents to build entire games across Unreal, Unity, Godot and Three.js; 2) Unity MCP — connects an AI coding agent (the carousel says Codex) directly inside the Unity Editor; 3) Scenario Agent Skills — agent workflows to generate game assets (textures, models, audio) via Scenario; 4) Godot AI — connects an AI agent to the live Godot editor to build scenes and scripts. The pattern worth noting: engine-editor MCP bridges (Unity/Godot/Unreal) plus an asset-generation skill pack, rather than more runtime libraries.
- **Key takeaways:** New candidates are the editor bridges and GameFactory-3A; the runtime-library half of the list is already covered in #82.
- **Useful for Claude Code:** If Pedro works in Unity or Godot, Unity MCP / Godot AI are the direct equivalents of the Blender/Unreal MCP pattern already in this file; GameFactory-3A is a multi-engine agent framework to compare against Claude Code Game Studios (#175).
- **Gated info:** NOT RECOVERED YET (2026-12-11 23:47 -03). Keyword GAME commented and verified on the post; inbox, message requests and hidden requests checked — no @syntaix.ai thread/reply had arrived. No follow was made, so no unfollow needed; no thread to delete. The caption already names all 10 repos; only the link list is gated. Re-check the @syntaix.ai thread in a later run. Re-checked 2026-12-12 ~00:07 -03: thread exists but is completely empty; still not recovered.

### 188. Six GitHub repos for students — internships, algorithms, build-your-own-x, free tiers — @bintaines
- **Source:** https://www.instagram.com/reel/CzBwpkdO9tx/
- **What it teaches:** A bait-and-switch listicle ("GitHub Repos I regret using as a college student") naming six well-known repos, none previously covered in this file: 1) SimplifyJobs — a list of 500+ tech internships; 2) TheAlgorithms — data structures and algorithms implemented in many languages; 3) build-your-own-x — step-by-step guides to replicating popular apps/technologies from scratch; 4) The Odin Project — a free web-development curriculum; 5) Wes Bos JavaScript30 — a 30-day vanilla-JavaScript challenge; 6) free-for-dev — a list of software/services with free tiers for developers. No comment keyword or gated info in the caption.
- **Key takeaways:** The durable ones for a working developer are build-your-own-x (learn-by-rebuilding reference), TheAlgorithms (reference implementations) and free-for-dev (free-tier catalogue); SimplifyJobs, Odin and JavaScript30 are student/learning-stage resources.
- **Useful for Claude Code:** When Pedro wants to understand a system deeply, build-your-own-x is the rebuild-it guide to work through together; free-for-dev is the first place to check before paying for a dev service/tool tier.

### 189. Linger: local multi-agent app builder, no cloud (TEAM) — @leonyxai
- **Source:** https://www.instagram.com/reel/DgsiSo0hpxf/
- **What it teaches:** Linger, a local personal-AI-agent app. Creator claims six local agents (Thinking Machines "Inkling 2 Mini" via @HeyLingerAI, fitting an RTX 5060) shipped a working app in 156 seconds with no cloud, writing, testing and fixing the UI from a screenshot. A public comment (not the bot) gave the repo as github.com/simplexai-labs/linger. All figures are creator claims.
- **Key takeaways:** The pitch is fully local agent orchestration on consumer GPU hardware, with screenshot-driven UI repair.
- **Useful for Claude Code:** A local-agent alternative to compare against cloud Claude Code for small app builds, if the repo checks out.
- **Gated info:** NOT RECOVERED (2026-12-12 ~00:07 -03). Keyword TEAM commented; the thread arrived but contains only Instagram's system note and was still empty on final re-check. No follow. Thread kept for a later re-check.

### 190. Pink dragon creature model for Roblox, claimed 30 minutes — @lucasmill.dev
- **Source:** https://www.instagram.com/reel/DgyHGgWTra2/
- **What it teaches:** A pink dragon-like creature model shown on a Roblox-style baseplate, claimed made "in 30 min". The caption offers the method in exchange for a comment but gives no exact keyword, so no comment was posted and no method was retrieved.
- **Key takeaways:** Showcase only; no workflow is actually shown in what was captured.
- **Useful for Claude Code:** Nothing actionable unless the method surfaces later.

### 191. Decepticon: autonomous AI red-team repo — @justinmendez.ai
- **Source:** https://www.instagram.com/reel/DgxzXlRIRkD/
- **What it teaches:** "Decepticon" (caption spells it Deceptacon), an autonomous AI red-team / cyber-security repo. Creator claims: results better than STRYX, being rewritten in Rust, a Windows desktop app, GitHub Trending #1 Repository of the Day, ~9.7K stars, 19 contributors, Apache-2.0, Discord community. All creator claims.
- **Key takeaways:** Autonomous offensive-security agents are getting packaged as desktop apps with trending-repo marketing; verify claims in the repo itself.
- **Useful for Claude Code:** Only as a security-research reference; nothing to adopt for game/dev work without independent verification.

### 192. Roblox maps from Blender with RoAuto — @trevsagents
- **Source:** https://www.instagram.com/reel/Dg0-ZAPh9MG/
- **What it teaches:** Building Roblox maps with Blender + RoAuto: an on-screen prompt along the lines of building the pictured scene as a playable map, claimed to work in one step (a house/village map is shown). The new element versus the Blender MCP coverage elsewhere in this file is the RoAuto Roblox pipeline specifically.
- **Key takeaways:** Blender-to-Roblox map generation is being sold as a one-prompt step; the pipeline tool (RoAuto) is the part to evaluate.
- **Useful for Claude Code:** If Pedro builds Roblox maps, RoAuto is a candidate bridge to compare against a manual Blender MCP + import flow.

### 193. Indie game where you draw spells to cast them — @quickartmagicians
- **Source:** https://www.instagram.com/reel/Dgyh0jAC9lW/
- **What it teaches:** A solo-dev indie game whose core mechanic is drawing spells to cast them; the reel promotes its Steam page. No tools or workflow named.
- **Key takeaways:** Gesture/drawing recognition as the primary input is the whole hook.
- **Useful for Claude Code:** Mechanic inspiration only: draw-to-cast is a small, demoable interaction for a prototype.

### 194. Pixel-art anatomy explainers: Claude + Pixelorama + PixiJS + FFmpeg (SPRITE) — @theneuraldrop
- **Source:** https://www.instagram.com/reel/Dgz54E3BMJ9/
- **What it teaches:** DROP #119: pixel-art anatomy explainer videos made with Claude + Pixelorama, PixiJS, Blender MCP and FFmpeg (201/240 frames shown; a shots.json with 6 shots). Pipeline from the retrieved guide: Claude Code + Pixelorama (GPL-3.0) + PixiJS (MIT) + Blender MCP (github.com/ahujasid/blender-mcp) + FFmpeg (LGPL) + GSAP (github.com/greensock/GSAP), with 7 prompts covering (1) project scaffold with a shots.json schema (id, title, narration, durationSec, layers, camera moves) and asset folders, (2) Pixelorama sprite-sheet generation via its Lua/CLI batch export at 32x32/64x64 with palette lock, (3) a PixiJS scene player with nearest-neighbour scaling and layer parallax, (4) Blender MCP low-poly organ/blockout renders as reference, (5) FFmpeg assembly (image2pipe, libx264, 1080x1920, loudnorm), (6) caption burn-in with ASS subtitles, (7) a QA checklist (frame count = duration x fps, no anti-aliased scaling, palette consistency).
- **Key takeaways:** A fully scriptable pixel-art video pipeline: structured shot list in JSON, batch sprite export, web scene player, deterministic FFmpeg render.
- **Useful for Claude Code:** Directly reusable pattern for any narrated explainer/promo video for Pedro's games: shots.json as the single source of truth, palette-locked sprites, QA by frame count.
- **Gated info:** RECOVERED (2026-12-12 ~00:07 -03). Keyword SPRITE commented; the bot was follow-gated — followed @theneuraldrop, replied "done", retrieved, then unfollowed (verified). DM link: https://getneuraldrop.com/guides/119/ (free guide, 7 prompts; full text at the link).

### 195. "GPT-6.3 Astra" speculation, two reels — @peterxlab and @sirakinb
- **Source:** https://www.instagram.com/reel/Dg1BPthpShC/ and https://www.instagram.com/reel/Dg04pg_TidH/
- **What it teaches:** Claims/speculation about a "GPT-6.3 Astra" and forthcoming Claude/Gemini models (@peterxlab), and GPT-6.3 "Astra" video-generation claims (@sirakinb). No tool is taught in either. See #135 for the earlier GPT-6 Astra comparison; treat all of this as unverified creator speculation.
- **Key takeaways:** Nothing actionable; recorded only so the topic is not re-summarised.
- **Useful for Claude Code:** None until a real release exists.

### 196. AI vs Physics: agents in a truck/bridge physics game — @graduate_ml
- **Source:** https://www.instagram.com/reel/DggNnAjzT9v/
- **What it teaches:** AI agents playing a truck/bridge-building physics game, with the thesis that AI progress is bounded by physical/compute constraints.
- **Key takeaways:** Physics-game benchmarks as a reality check on agent capability claims.
- **Useful for Claude Code:** Framing only; no tool or method to adopt.

### 197. vibeOS detail: Rust OS built with Claude Code (VIBEOS) — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/Dgzsg0bybJc/
- **What it teaches:** See #35, where vibeOS was one name in a launch list — here is the detail. An OS claimed built with Claude Code in Rust: 259k lines (libraries 141k, 42 programs 68k, ARM64 kernel 34k, build 14k), zero third-party dependencies, custom TCP/IP, TLS 1.3, SSH-2, filesystem and TrueType rendering. Creator claims.
- **Key takeaways:** A from-scratch OS as an agent-coding stress test; the retrieved QEMU guide makes it runnable.
- **Useful for Claude Code:** A large-scale reference for what long-horizon Claude Code sessions can produce; the copy-paste prompt in the guide is the reusable part.
- **Gated info:** RECOVERED (2026-12-12 ~00:07 -03). Keyword VIBEOS commented; follow-gated — followed @stridejosh.ai, tapped "I am following", retrieved, unfollowed (verified). Free QEMU setup-guide PDF (verified specs, macOS/Linux/Windows QEMU commands, test suite, copy-paste Claude Code prompt): https://drive.google.com/file/d/1icRBV3Hzl5JzCJkStg8FVHhDaqV1FjbQ/view?usp=sharing — GitHub (MIT): https://github.com/DimitriFourny/vibeOS

### 198. Aurora: GPU-accelerated browser written in Rust — @vankguitar
- **Source:** https://www.instagram.com/reel/Dg1C76DOpNK/
- **What it teaches:** Aurora, a GPU-accelerated web browser written in Rust, claimed to support full YouTube playback; ~1 year unpaid hobby project. Code shown in blitz_document.rs on branch feature/gpu-yuv-video-compositor.
- **Key takeaways:** A solo Rust browser reaching real video playback; the GPU YUV compositing branch is the technical core shown.
- **Useful for Claude Code:** Reference point for Rust graphics/video pipelines; not a tool to adopt directly.

### 199. Claude Opus 5.5 claimed to generate Sukuna "Fuga" VFX in Roblox Studio — @komaaed
- **Source:** https://www.instagram.com/reel/Df-2LSgOLmh/
- **What it teaches:** Claim that Claude Opus 5.5 generated a Sukuna "Fuga" fire-arrow VFX inside Roblox Studio. No prompt or workflow captured; creator claim.
- **Key takeaways:** Anime-style VFX generation in Roblox Studio via an AI assistant is the hook; reproducibility unknown.
- **Useful for Claude Code:** If Pedro wants anime VFX in Roblox, this is a lead to test, not a verified recipe.

### 200. Pulsar: free macOS "show desktop" utility built with Claude — @juliendesigncraft
- **Source:** https://www.instagram.com/reel/Dg0dP8fuHfN/
- **What it teaches:** Pulsar, a free macOS "show desktop" utility claimed built with Claude, free on GitHub (link in bio; exact repo not captured).
- **Key takeaways:** Small native utilities as Claude-built, free-on-GitHub releases.
- **Useful for Claude Code:** Example scope for a weekend native-macOS utility build.

### 201. 25 Claude Code plugins list — mostly already covered (CLAUDE) — @finn.marketer
- **Source:** https://www.instagram.com/reel/Dg1FTbRolw1/
- **What it teaches:** "10X your Claude with free plugins": 25 Claude Code plugins, with on-screen #01 Ponytail (token usage), #02 Agent Reach (scrapes any platform), #03 Unslop. Ponytail and Agent Reach are already covered in #42, #71 and #155; Unslop is the only new name captured, and the remaining ~22 are behind the gated list.
- **Key takeaways:** Nothing new beyond the Unslop name unless the gated list arrives.
- **Useful for Claude Code:** Check Unslop only; skip re-evaluating Ponytail/Agent Reach.
- **Gated info:** NOT RECOVERED (2026-12-12 ~00:07 -03). Keyword CLAUDE commented twice (before and after temporarily following, per the caption "follow me and comment CLAUDE"); the thread remained completely empty. Unfollowed and verified. Thread kept for a later re-check. This is the same @finn.marketer thread as the earlier unrecovered GAME item (#82 topic).

### 202. Meta's "IRL" app: AI search over real-world content — @ty.farrago
- **Source:** https://www.instagram.com/reel/DgzmY14vB7y/
- **What it teaches:** Meta's "IRL" app: AI search over real-world/local content. Software/AI news; no developer tool taught.
- **Key takeaways:** Meta is productising local/real-world AI search as its own app.
- **Useful for Claude Code:** Awareness only.

### 203. Matchington Mansion match-3 business breakdown — @ayoships
- **Source:** https://www.instagram.com/reel/Dgk_ytsRvMY/
- **What it teaches:** A business/earnings breakdown of the match-3 game Matchington Mansion. All figures are creator claims; no specific numbers were captured in this lot.
- **Key takeaways:** Match-3 economics as a case study; details would need the video itself.
- **Useful for Claude Code:** Genre-economics context if Pedro ever scopes a match-3; nothing technical.

### 204. LoRA explainer: low-rank adapters for cheap fine-tuning — @dkkai
- **Source:** https://www.instagram.com/reel/Dg1OVRhzBAS/
- **What it teaches:** LoRA (low-rank adaptation) explained: fine-tuning large models cheaply by training small low-rank adapter matrices instead of all weights.
- **Key takeaways:** Adapters make model customisation feasible on modest hardware and swappable per task.
- **Useful for Claude Code:** Background for any local-model fine-tuning Pedro tries; pairs with the local-agent items in this file.

### 205. Swingle: daily web golf game — @playswingle
- **Source:** https://www.instagram.com/reel/Dg0BE_WP2FO/
- **What it teaches:** Swingle, a daily web golf game; on-screen stats claim ~377,880 rounds played. Creator claims.
- **Key takeaways:** The daily-game format (one puzzle a day, shareable result) applied to golf, with meaningful traction claimed.
- **Useful for Claude Code:** Format inspiration for a small daily web game prototype.

### 206. Emergence World: AI-agent town simulation (TOWN) — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/Dg044cjCl9t/
- **What it teaches:** Emergence World, a simulation of AI-agent towns (4 AI towns, with crime/survival stats and a mixed-town twist, per the retrieved guide). Paper: arXiv 2606.08367 — https://arxiv.org/abs/2606.08367
- **Key takeaways:** Multi-agent town simulation with configurable personas and model endpoints, packaged with a setup guide.
- **Useful for Claude Code:** Candidate sandbox for testing multi-agent behaviour relevant to game NPCs, using the retrieved guide and paper.
- **Gated info:** RECOVERED (2026-12-12 ~00:10 -03). Keyword TOWN commented; follow-gated — followed @stridejosh.ai, tapped "I am following", retrieved, unfollowed (verified). Free breakdown guide PDF (four-ais-ran-their-own-towns.pdf): https://drive.google.com/file/d/1OtPnLySdlotzVUPYAFcLje-9dyc_587C/view?usp=sharing — paper: https://arxiv.org/abs/2606.08367

### 207. Roblox game devlog built with AI assistance — @swoop
- **Source:** https://www.instagram.com/reel/Dg1INhPN3Zy/
- **What it teaches:** A Roblox game devlog for a game built with AI assistance. No specific tools or workflow captured.
- **Key takeaways:** Devlog-format proof that AI-assisted Roblox builds are being shipped publicly.
- **Useful for Claude Code:** Inspiration/format reference only.


### 208. Project Nomad: offline-first local AI computer/tools repo (nomad) — @artem.novitckii
- **Source:** https://www.instagram.com/reel/Dg1GjI0Brbf/
- **What it teaches:** Project Nomad, presented as an offline-first AI computer / local AI tools repo. No repo URL or tool list was captured on screen in this lot.
- **Key takeaways:** Another entry in the local/offline AI stack category (cf. Linger #189), pending the gated link list.
- **Useful for Claude Code:** Candidate local-AI reference once the gated repo link arrives; compare against #189.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). Keyword "nomad"; follow-gated — followed @artem.novitckii to unlock, retrieved, unfollowed (verified). Delivered pitch: offline survival computer, 20+ tools (maps, AI chat, Wikipedia, survival guides), no internet/cloud/subscription. Link: https://my.zernio.com/r/6b1cbc153367b1fc78a116c7/0

### 209. GPT-6.3 Astra benchmark + video-mode prompt pack (GPT63) — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/Dg0lS5dBiUk/
- **What it teaches:** Short cross-reference to #195 (GPT-6.3 Astra pair): this reel is the benchmark/video-mode breakdown, and its gated pack adds the verified benchmark table plus 5 copy-paste video-mode prompts.
- **Key takeaways:** The reusable part is the prompt pack PDF; figures remain creator/OpenAI claims.
- **Useful for Claude Code:** Video-mode prompts are the actionable artefact; see #195 for the model claims.
- **Gated info:** RECOVERED (2026-12-12 ~00:21 -03). Keyword GPT63 commented; follow-gated — followed @stridejosh.ai, tapped "I am following", retrieved, unfollowed (verified, profile button back to "Follow"). Benchmark Breakdown + Video-Mode Prompt Pack PDF: https://drive.google.com/file/d/11uJFyL1bM9DEq3VX0onwaWZr4jFkI_yI/view?usp=sharing — official launch post: https://openai.com/index/introducing-gpt-6-3-astra/ — "Free guide" button: https://my.zernio.com/r/6b1cbc436589ac1c9849f181/0

### 210. Roblox Studio build comparison: Human vs Gemini vs Claude — @dev.straw
- **Source:** https://www.instagram.com/reel/DgxyMhrx92v/
- **What it teaches:** A side-by-side Roblox Studio build comparison: human builder vs Gemini vs Claude. No prompt/workflow detail captured.
- **Key takeaways:** Head-to-head AI-vs-human Roblox building is the format; outcome details would need the video itself.
- **Useful for Claude Code:** Benchmarking reference for AI-assisted Roblox builds (cf. #199, #207).

### 211. n8n Reddit lead-finding workflow (REDDIT) — @promptwithjonas
- **Source:** https://www.instagram.com/reel/Dgx28yeh4la/
- **What it teaches:** An n8n workflow ("Reddit robot") that monitors Reddit to find leads automatically.
- **Key takeaways:** n8n as the automation layer for social-listening/lead capture; the workflow itself is behind the gated link.
- **Useful for Claude Code:** Automation pattern for Pedro's projects; the retrieved link is the workflow offer page.
- **Gated info:** RECOVERED (2026-12-12 ~00:21 -03). Keyword REDDIT commented; DM in message requests retrieved in full, no follow needed. "Get the workflow" link: https://my.zernio.com/r/c1c9d47eae37d7e9b1a5eacb/0

### 212. Claude Code + Roblox Studio game-building workflow — @jaosalgado
- **Source:** https://www.instagram.com/reel/Dfe1AVct7Ro/
- **What it teaches:** Building a Roblox game with Claude Code connected to Roblox Studio. Specific bridge/tooling not captured in this lot.
- **Key takeaways:** Claude Code driving Roblox Studio directly is the workflow being demonstrated (cf. editor-MCP pattern in #187).
- **Useful for Claude Code:** Directly relevant if Pedro builds in Roblox with Claude Code; identify the exact bridge before adopting.

### 213. Local AI rig build — @liambuilds.ai
- **Source:** https://www.instagram.com/reel/DfsfjlBTP3D/
- **What it teaches:** A local AI hardware rig build. Specs/costs not captured in this lot; any figures would be creator claims.
- **Key takeaways:** Consumer local-AI hardware as a category (cf. #189, #208).
- **Useful for Claude Code:** Hardware reference only if Pedro scopes a local-model setup.

### 214. Context Mode for Claude Code: context-window/token saving — @justinmendez
- **Source:** https://www.instagram.com/reel/Dg0NVoZI3Hj/
- **What it teaches:** Context Mode, a Claude Code add-on for saving context window / tokens. Repo shown: mksglu/context-mode.
- **Key takeaways:** Token/context management as a named, installable Claude Code tool rather than a prompting trick.
- **Useful for Claude Code:** Worth evaluating for long sessions; check the repo (github.com/mksglu/context-mode as displayed) before installing.

### 215. Claude motion-design skill (PYNK) — @finn.marketer
- **Source:** https://www.instagram.com/reel/Dg1EvzcIuXQ/
- **What it teaches:** A Claude skill for motion design. Skill name/details are behind the gated reply; nothing more captured on screen.
- **Key takeaways:** Motion design packaged as a Claude skill is the claim; unverified until the gated info arrives.
- **Useful for Claude Code:** Potentially relevant to game/UI animation work if the skill is real and installable.
- **Gated info:** NOT RECOVERED YET (2026-12-12 ~00:21 -03). Keyword PYNK commented; the @finn.marketer thread (same thread as the unrecovered GAME/CLAUDE items, #201) was still empty on final re-check. Not following them. Re-check later.

### 216. Claude Code setup: agents/skills team (TEAM) — @finn.marketer
- **Source:** https://www.instagram.com/reel/Dg1ERzNIikd/
- **What it teaches:** A Claude Code setup presented as an agents/skills "team". Composition details are behind the gated reply.
- **Key takeaways:** Multi-agent/skill-team packaging for Claude Code; overlaps the plugin/skill lists in #201 — only new if the gated list names new components.
- **Useful for Claude Code:** Compare against #201/#155 once/if the gated list arrives; do not re-evaluate already-covered plugins.
- **Gated info:** NOT RECOVERED YET (2026-12-12 ~00:21 -03). Keyword TEAM commented; same @finn.marketer thread still empty. Not following them. Re-check later.

### 217. Rules for using AI before building in Roblox — @luisgroblox
- **Source:** https://www.instagram.com/reel/Dgz-UHXBmn7/
- **What it teaches:** A set of rules/guidelines for using AI assistance before starting a Roblox build. The specific rules were not captured in this lot.
- **Key takeaways:** Pre-build AI workflow discipline for Roblox, rather than a tool.
- **Useful for Claude Code:** Process reference for AI-assisted Roblox projects (cf. #212).

### 218. App onboarding / software product lessons — @ayoships
- **Source:** https://www.instagram.com/reel/Dd1-6QVyOs8/
- **What it teaches:** App onboarding and software-product lessons from a shipping-focused creator (same author as the Matchington Mansion breakdown, #203). Specific lessons not captured.
- **Key takeaways:** Onboarding as a product lever; details would need the video itself.
- **Useful for Claude Code:** Product/onboarding reference if Pedro ships an app or game.

### 219. Four Claude Code plugins incl. Cleanroom (PLUGINS) — @j.t.rivard
- **Source:** https://www.instagram.com/reel/Dg0oykix6-H/
- **What it teaches:** Four Claude Code plugins; the one repo shown on screen is Cleanroom (github.com/ClariSortAi/cleanroom as displayed). The other three are behind the gated list.
- **Key takeaways:** Cleanroom is the only new verifiable name so far; check the rest against #42/#71/#155/#201 when the list arrives.
- **Useful for Claude Code:** Evaluate Cleanroom from its repo; skip any already-covered plugins in the gated list.
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03, delivered in hidden requests; no follow needed). All four plugins sit on one free page with an install line for each: https://www.graniteai.co/tools/claude-code-four-plugins?utm_source=instagram&utm_medium=dm&utm_campaign=claude-code-four-plugins-v2 — the bot also linked a Microsoft Store app for agents controlling an iPhone from Windows: https://apps.microsoft.com/detail/9n62x9j9kvt8?hl=en-US&gl=US

### 220. Claude + Gemini MCP connector (GEMINI) — @nocodealex
- **Source:** https://www.instagram.com/reel/DgbR4yaBlwE/
- **What it teaches:** An MCP connector linking Claude with Gemini, so one can call the other. Connector name/repo behind the gated reply.
- **Key takeaways:** Cross-model MCP bridging (Claude ↔ Gemini) as an installable connector.
- **Useful for Claude Code:** Relevant to Pedro's multi-model bridge interest; identify the exact connector once the gated info arrives.
- **Gated info:** NOT RECOVERED YET (2026-12-12 ~00:21 -03). Keyword GEMINI commented; no DM thread in inbox or message requests on re-checks. No follow. Re-check later.


### 221. Five Claude skills for social media (SOCIAL) — @nick_saraev
- **Source:** https://www.instagram.com/reel/DgdprXevkLm/
- **What it teaches:** Short cross-reference: a social-media pipeline of five Claude skills — research trends, make carousels, humanise copy, render video, schedule posts. Last30Days, Humanizer and HyperFrames are already covered (#71, #115, #130, #158); the new names are instagram-agent-skill and Postiz, and the gated reply gives the exact repos.
- **Key takeaways:** The reusable part is the repo list below; do not re-evaluate the three already-covered skills.
- **Useful for Claude Code:** Postiz (scheduling) + instagram-agent-skill are the only new candidates.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). Keyword SOCIAL; follow-gated — followed @nick_saraev, retrieved, unfollowed (verified). Last 30 Days: https://github.com/mvanhorn/last30days-skill — Instagram Agent: https://github.com/serenakeyitan/instagram-agent-skill — Humanizer: https://github.com/blader/humanizer — Hyperframes: https://github.com/heygen-com/hyperframes — Postiz: https://github.com/gitroomhq/postiz-app — tutorial: https://youtu.be/zD0hZs8Zv1c

### 222. $20 Roblox ad test: cheap clicks seed discovery — @codybuildsgames
- **Source:** https://www.instagram.com/reel/De3TWTeytSo/
- **What it teaches:** A $20 Roblox ad test on the 24-hour budget option: 16k impressions, 1.6k clicks, 1.2k plays, ~$0.01/click (creator's figures). Argues small budgets plus a good thumbnail can seed algorithmic discovery.
- **Key takeaways:** Thumbnail quality + a tiny spend is presented as enough to test whether a Roblox game gets picked up.
- **Useful for Claude Code:** Launch/marketing reference if Pedro ships a Roblox game (cf. #203, #218).

### 223. Five Claude skills for premium websites (CAPRICHO) — @reidopromptt
- **Source:** https://www.instagram.com/reel/Dg0pP_kAxZ0/
- **What it teaches:** Short cross-reference: impeccable (anti-AI-slop design), taste-skill, ui-ux-pro-max, frontend-design and 21st.dev components for premium-looking sites; warns against installing all at once. Impeccable/Taste/UI UX Pro Max already appear in #71; frontend-design, 21st.dev and the kit link are new.
- **Key takeaways:** Design-skill stacking has diminishing returns — pick one design system skill, not five.
- **Useful for Claude Code:** Kit link below is the artefact; compare frontend-design against #71's design group.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). Keyword CAPRICHO; follow-gated — followed @reidopromptt, retrieved, unfollowed (verified). Kit: https://kit-design-ia-claude-code.vercel.app/ (thread also holds two older unclicked prompts, "5 links" and a cleanup prompt — not pursued). Update 2026-12-12 ~00:59 -03: "Kit 3 skills" recuperado também em https://reidoprompt.com/prompts/capricho/ — 3 skills instaláveis: Impeccable (leis anti-design-genérico, tipografia/espaçamento/cor/motion, comandos de auditoria), skill do Emil Kowalski (quando/porquê/como animar, regras de ease-out, nunca animar de scale(0)) e Taste Skill (lê o brief, define os dials DESIGN_VARIANCE/MOTION_INTENSITY/VISUAL_DENSITY, regras anti-slop), mais um comando pronto para colar no Claude Code. Os prompts antigos "5 links" e "Claude faxina" continuam sem botão de quick-reply na thread — não recuperados; thread mantida.
- **Update 2026-12-12 ~02:29 -03:** older @reidopromptt prompts now have link buttons — Capricho prompts: https://caprichoai.com/prompts-gpt-imagem?utm_source=instagram&utm_medium=dm&utm_campaign=prompts_gpt_imagem ; Telinha prompts: https://telinha.org/prompts?utm_source=instagram&utm_medium=dm&utm_campaign=prompts_telinha .

- **Update 2026-12-12 ~04:08 -03:** older @reidopromptt prompts delivered — "Abrir os prompts" buttons link to https://sophieinthesky.com/capricho and https://sophieinthesky.com/telinha. Thread finished, pending deletion after recording verification.

### 224. Custom AI personas locally with Ollama — @chiefgyk3d
- **Source:** https://www.instagram.com/reel/DfsG079gJ62/
- **What it teaches:** Create custom AI personas locally with Ollama: define a character profile, wrap a model, run it on your own machine for a private custom assistant.
- **Key takeaways:** Persona = profile prompt + local model wrapper; no cloud needed.
- **Useful for Claude Code:** Local-model pattern reference (cf. #189, #208, #213); no new tool named.

### 225. Recording a modded Nintendo 3DS screen without a capture card (RECORD) — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/Dg0VYwLiBZY/
- **What it teaches:** Recording a modded Nintendo 3DS screen without a capture card, using homebrew/free software, aimed at posting gameplay clips.
- **Key takeaways:** Homebrew screen capture replaces capture hardware for clip posting.
- **Useful for Claude Code:** Content-production trick only; guide behind the gated link.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). Keyword RECORD; follow-gated — followed @stridejosh.ai (same follow as #232), retrieved, unfollowed (verified). Guide: https://my.zernio.com/r/6b1cbfa08c24ac9e82870ec1/0

### 226. Dashy-dash: precision platformer devlog — @nimsodev
- **Source:** https://www.instagram.com/reel/Dg0B_6hCQH6/
- **What it teaches:** "Dashy-dash", a fast precision platformer with dash mechanics, in development; devlog-style showcase of movement/level design.
- **Key takeaways:** Dash-centric movement as the core mechanic; no tooling detail captured.
- **Useful for Claude Code:** Game-design reference only.

### 227. Claimed uncensored DeepSeek/Qwen 9B model on a laptop — @asharasjad
- **Source:** https://www.instagram.com/reel/Dfi8hAHu-6F/
- **What it teaches:** Claims an uncensored DeepSeek-V4-Pro-Qwen3.5-9B model (5.6 GB, credited to Md Ismail Sojal / @0x0SojalSec) runs on a normal laptop, no cloud or subscription. Model-name claims unverified — treat as creator claims.
- **Key takeaways:** Another local-model data point; verify the model actually exists before relying on it.
- **Useful for Claude Code:** Local-AI reference only if verified (cf. #213, #224).

### 228. Three open-source Claude Code alternatives: OpenCode, Cline, Goose (REPOSITÓRIO) — @uhenrique.ia
- **Source:** https://www.instagram.com/reel/Dg0NQI2tQCe/
- **What it teaches:** Three open-source alternatives to Claude Code — OpenCode, Cline and Goose — compared for terminal/IDE agent coding. OpenCode is already covered; Cline and Goose are new names here.
- **Key takeaways:** The agent-coding space has credible open-source options beyond Claude Code; exact repos below.
- **Useful for Claude Code:** Fallback/comparison reference for Pedro's agent workflow.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). Keyword REPOSITÓRIO; delivered directly, no follow. https://github.com/anomalyco/opencode — https://github.com/cline/cline — https://github.com/aaif-goose/goose — PDF guide: https://my.zernio.com/r/6b1ca0c28d37f0d0d3e6e2b6/0

### 229. Qwen-SVG: editable SVG generation (QWEN) — @tism.maxxing
- **Source:** https://www.instagram.com/reel/Dgy9I9YO-QX/
- **What it teaches:** Qwen-SVG: a model that generates editable SVG vector graphics instead of raster images, from Qwen/Alibaba.
- **Key takeaways:** Vector-native generation means game/UI assets stay editable after generation.
- **Useful for Claude Code:** Potentially useful for icons/UI assets in game projects.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). Keyword QWEN; no follow needed. Repo (paper + demo files): https://github.com/QwenLM/Qwen-SVG

### 230. AI decompiling apps: protect your logic/APIs/secrets (BLA) — @thaynaafogaca
- **Source:** https://www.instagram.com/reel/Dg0fL07SI9Q/
- **What it teaches:** Warns AI tools can decompile/dismantle an app to expose its logic, APIs and secrets, and promotes a protective guide/checklist.
- **Key takeaways:** Shipping an app now means assuming its client-side logic and keys can be extracted; keep secrets server-side.
- **Useful for Claude Code:** Security checklist reference for anything Pedro ships.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). Keyword BLA; follow-gated — followed @thaynaafogaca, retrieved, unfollowed (verified). Guide: https://drive.google.com/file/d/1Zu72asF_Mk-a8UL7FHQLkUO4W9F_3xQp/view?usp=sharing

### 231. TITAN local/offline AI setup (TITAN) — @nocodealex
- **Source:** https://www.instagram.com/reel/DgwrxDKKAYt/
- **What it teaches:** "TITAN" local/offline AI setup pitch for running capable models on your own hardware. Details behind the gated reply; overlaps the local-AI category (#189, #208, #213) unless the gated list names something new.
- **Key takeaways:** Unverified until the gated info arrives.
- **Useful for Claude Code:** Compare against #208 once/if the list arrives.
- **Gated info:** NOT RECOVERED YET (2026-12-12 ~00:37 -03). Keyword TITAN commented; @nocodealex thread (same as GEMINI #220) still empty. No follow. Re-check later.

### 232. Burnout ported to PC/Mac/Steam Deck (BURNOUT) — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/Dgz7rLUhYPK/
- **What it teaches:** Burnout (PS2-era racer) ported/playable on PC, Mac and Steam Deck via community work.
- **Key takeaways:** Community ports/decompilations keep classic racers playable on modern hardware.
- **Useful for Claude Code:** Reference only; guide behind the gated link.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). Keyword BURNOUT; follow-gated — same @stridejosh.ai follow as #225, retrieved, unfollowed (verified). PC/Mac/Deck guide: https://my.zernio.com/r/6b1cc0098f5639cb93eab533/0

### 233. Building your own Blender add-ons with Python (LEARN) — @theblenderacademy
- **Source:** https://www.instagram.com/reel/Dg0G0MqxxfD/
- **What it teaches:** Building your own Blender add-ons with Python to automate repetitive 3D workflows; promotes an upcoming course/waitlist.
- **Key takeaways:** Custom Python add-ons as the automation path inside Blender (distinct from Blender MCP, already covered).
- **Useful for Claude Code:** Relevant if Pedro automates Blender work; course details gated.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03). Keyword LEARN; bot pitch arrived: build/sell Blender add-ons with AI, zero coding; creator claims 12,700+ sales / $300K+ (creator claim). Link: https://www.theblenderacademy.com

### 234. OnTheTableVR: VR table-tennis feature showcase — @timcudjoe
- **Source:** https://www.instagram.com/reel/DgzwcaeR-V4/
- **What it teaches:** OnTheTableVR VR table-tennis game feature showcase: physics/paddle interaction in a room-scale VR sports game.
- **Key takeaways:** Physics-driven paddle interaction is the selling point; no tooling detail captured.
- **Useful for Claude Code:** VR game-design reference only.

### 235. Life Origins indie game devlog — @ggkittygame
- **Source:** https://www.instagram.com/reel/Dg1SJB5hHw8/
- **What it teaches:** Indie game "Life Origins" devlog/showcase, early gameplay and art direction.
- **Key takeaways:** Early-stage indie showcase; no tooling detail captured.
- **Useful for Claude Code:** Game-dev reference only.


### 236. Wake-on-LAN: turn your PC on from your phone — @setups_hustless
- **Source:** https://www.instagram.com/reel/Cyi8lUXx85U/
- **What it teaches:** Step-by-step Wake-on-LAN setup: restart into BIOS/UEFI, Advanced → APM Configuration → enable "Power On By PCI-E", save and restart; install the "Wake Me Up - Wake-on-LAN" phone app; get the PC's MAC address, IP address and subnet mask from Control Panel → Network and Internet → Network and Sharing Center → connection → Details; enter them in the app with port 9 and tap the wake button.
- **Key takeaways:** No extra hardware — BIOS setting + MAC/IP details + a phone app is enough to power a desktop remotely on the LAN.
- **Useful for Claude Code:** Pairs with #15 (PhoneBox phone control panel): wake the workstation from the phone before starting/monitoring long Claude Code runs away from the desk.

### 237. Paperclip: run a "company" of AI agents (AGENTS) — @aimortal.ig
- **Source:** https://www.instagram.com/reels/DgGHCjZIZtW/
- **What it teaches:** Paperclip, an open-source, self-hosted app for running a "company" of AI agents (CEO, engineers, marketers) that keeps working while you are away. Creator claims agents can run on Claude Code, Codex, Cursor, Gemini etc., with an org chart, budgets/token limits, goals and a task board. Claims are the creator's, not verified.
- **Key takeaways:** Agent orchestration framed as an org: roles + budgets + goals + task board, self-hosted.
- **Useful for Claude Code:** Compare against Claude Code sub-agents/teams for long-running multi-role work; budget/token caps per role are the interesting control.
- **Gated info:** RECOVERED (2026-12-12 ~00:59 -03). Keyword AGENTS; follow-gated — followed @aimortal.ig only to unlock, clicked "Send me the link", retrieved, unfollowed (verified). Repo: https://github.com/paperclipai/paperclip — bot tip: start with one small goal and a tight token budget, then scale up.

### 238. TRELLIS.2 image-to-3D assets for Godot — @kiteharborgames
- **Source:** https://www.instagram.com/reels/Dg0bMS4NYyf/
- **What it teaches:** Short cross-reference to #113 (TRELLIS listed among free 3D repos): Microsoft's open-source TRELLIS.2 turns a single image into a textured 3D model; creator claims fully open source, no API keys, no per-model fees. Workflow shown generating assets and importing them into Godot.
- **Key takeaways:** Image → textured mesh → Godot import, locally/open-source.
- **Useful for Claude Code:** Asset pipeline candidate for Godot prototyping; pair with the editor-bridge pattern in #187.

### 239. Desk robot companion showing Claude Code usage — @vibebuddy
- **Source:** https://www.instagram.com/reels/Dg1UaqhMn9_/
- **What it teaches:** A small desk robot companion that displays/reacts to Claude Code token/usage limits — a hardware status display for coding sessions.
- **Key takeaways:** Usage/limit state surfaced on a physical desk device instead of a terminal.
- **Useful for Claude Code:** Same impulse as #15/#243 (phone panel) and #149 (ESP32 board): ambient session/usage status; no build detail captured.

### 240. Pino: autonomous AI bird NPC in a Three.js world — @3eyes
- **Source:** https://www.instagram.com/reels/DeCxenFiKSS/
- **What it teaches:** "Pino", an autonomous AI bird NPC in a Three.js world; creator claims it clones the creator's code/friend behaviour and moves/interacts autonomously rather than via scripted animation. New angle beyond the generic Three.js coverage elsewhere in this file: autonomous NPC behaviour.
- **Key takeaways:** LLM-driven NPC behaviour inside a web 3D scene.
- **Useful for Claude Code:** Reference for agent-driven NPCs in Three.js prototypes; behaviour claims are the creator's.

### 241. free-claude-code proxy repo (FREE) — @ricoparnasteai
- **Source:** https://www.instagram.com/reels/DgzJP6tOD0Z/
- **What it teaches:** Repo Alishahryar1/free-claude-code (78,563 stars shown on screen). Creator claims free Claude Code access via a proxy and "1.3B+ free tokens/month"; install shown as a curl-piped install.sh. All figures/access claims are the creator's, not verified — treat proxy/free-token claims with scepticism (terms, safety of piping a remote script to sh).
- **Key takeaways:** Another "free Claude Code" proxy claim; nothing here verifies it is legitimate or safe.
- **Useful for Claude Code:** Only as a thing to evaluate cautiously, if at all; cf. the model-swap pattern in #169 (OpenClaude) which is the cleaner version of this idea.
- **Gated info:** NOT RECOVERED (2026-12-12 ~00:59 -03). Keyword FREE commented; bot thread exists but empty — no bot message arrived. No follow made. Repo name/install were already visible in the reel. Update 2026-12-12 ~03:44 -03: a second reel on the same repo (NVIDIA Nemotron in Claude Code, @tiberiu.ai, keyword NVIDIA) was skipped as a topic duplicate of #120/#241; its bot sent the same repo link https://github.com/Alishahryar1/free-claude-code plus a promo for the creator's Ultron personal AI assistant (Telegram/WhatsApp/Discord): https://app.51ultron.com

### 242. Robotics software roadmap — @posthumanpapers
- **Source:** https://www.instagram.com/reels/Dg04hpUoPOz/
- **What it teaches:** A week-by-week robotics-software study roadmap: Python/C++, Linux, ROS 2, perception/computer vision, SLAM, motion planning/control, and simulation. Creator's study plan, not a tool.
- **Key takeaways:** Standard robotics stack order: languages → Linux → ROS 2 → perception/SLAM → planning/control → sim.
- **Useful for Claude Code:** Learning-path reference only if Pedro branches into robotics.

### 243. TELINHA: old phone as Claude usage panel (PhoneBox) — @reidopromptt
- **Source:** https://www.instagram.com/reels/DgzhJGJxHxD/
- **What it teaches:** Short cross-reference to #15 (PhoneBox): turn an old phone into a desk panel showing remaining Claude usage/limits, with a step-by-step setup guide.
- **Key takeaways:** Same PhoneBox pattern as #15; the artefact here is the Portuguese setup guide.
- **Useful for Claude Code:** Guide link below if Pedro sets up the panel from #15.
- **Gated info:** RECOVERED (2026-12-12 ~00:59 -03). Keyword TELINHA; follow-gated — followed @reidopromptt only to unlock, retrieved, unfollowed (verified). Guide: https://reidoprompt.com/prompts/telinha/

### 244. Gemini Transcribe Live 1 & Transcribe 1 APIs — @wutronicai
- **Source:** https://www.instagram.com/reels/Dg01om6y-ST/
- **What it teaches:** Google's Gemini Transcribe Live 1 and Transcribe 1 audio-to-text APIs; creator claims #1 live-transcription accuracy and up to 8 hours of audio in one go. Claims are the creator's, not verified.
- **Key takeaways:** Long-form + live transcription as an API, if the claims hold.
- **Useful for Claude Code:** Candidate transcription backend for meeting/video pipelines; verify limits/pricing before relying on it.

### 245. Play single-player classics co-op with mods (COOP) — @stridejosh.ai
- **Source:** https://www.instagram.com/reels/Dg09_Y7SmNo/
- **What it teaches:** Playing single-player classics co-op via mods, RDR2 focus; the gated guide also covers other single-player games (e.g. a Breath of the Wild section).
- **Key takeaways:** Co-op mod setups for games that shipped single-player only.
- **Useful for Claude Code:** Gaming reference only; guide link below.
- **Gated info:** RECOVERED (2026-12-12 ~00:59 -03). Keyword COOP; follow-gated — followed @stridejosh.ai only to unlock, retrieved, unfollowed (verified). Free guide (18-page PDF, "Play Single-Player Classics With a Friend (Field Guide)"): https://drive.google.com/file/d/1bonE3lnhjw2EK2Y9MP7vVHSQEgdie3o5/view?usp=sharing

### 246. Oakheart dragon model for Roblox game "Throw Food For Animals" — @snackdragonstudio
- **Source:** https://www.instagram.com/reels/DgAkb5uNWhD/
- **What it teaches:** A new epic dragon model, "Oakheart", for the creator's Roblox game "Throw Food For Animals", made for the first areas and shown for feedback. On-screen text credits "Claude Design + ChatGPT" — AI-assisted concept/design for a Roblox creature asset.
- **Key takeaways:** AI design tools used in the concept stage of a Roblox game asset.
- **Useful for Claude Code:** Reference point for AI-assisted Roblox asset design; no workflow detail captured beyond the tool credit.

### 247. Turn a GitHub repo into a phone app by texting an iMessage agent — @jaketheaioptimist
- **Source:** https://www.instagram.com/reels/DgqaUTeoebC/
- **What it teaches:** The creator claims he turned an open-source Bluetooth scanner repo into a fully functional iPhone app with a single text message, by texting the repo URL to an iMessage agent (kloh.ai, "Text Kloh"). Framed as "turn almost any GitHub repo into a phone app". Claims are the creator's, not verified.
- **Key takeaways:** Repo → mobile app via a chat agent, if the claim holds.
- **Useful for Claude Code:** Another agent-surface pattern (iMessage as the interface); verify what the agent actually builds/signs before trusting it.

### 248. Context Mode benchmark + multi-tool support (CONTEXT) — @repo_drop
- **Source:** https://www.instagram.com/reels/Dg0uAgWhzA-/
- **What it teaches:** Short cross-reference to #214 (Context Mode, mksglu/context-mode). Adds: command output is sandboxed so only summaries enter context; creator's benchmark 281,261 bytes ≈70,000 tokens → 817 tokens (−99%); works with Claude Code, Codex, Gemini CLI and 8 more tools; runs locally/offline; 35,000 GitHub stars claimed. Figures are the creator's.
- **Key takeaways:** The sandbox-the-output mechanism and cross-tool support are the new detail beyond #214.
- **Useful for Claude Code:** Evaluate for long, output-heavy sessions; benchmark is a creator claim.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~01:19 -03). Keyword CONTEXT commented (verified); no DM had arrived in inbox/requests/hidden at the final check. No follow made. Thread kept for re-check.

### 249. VoiceStudio: local open-source ElevenLabs alternative (studio) — @itstundeanthony
- **Source:** https://www.instagram.com/reels/De1zlGniBQp/
- **What it teaches:** VoiceStudio, a free open-source local alternative to ElevenLabs. Install flow shown: copy the install prompt from the repo into Claude Code, it installs, runs a hardware check, then downloads model packs. Features claimed: voice cloning, voice design, dubbing, transcribing.
- **Key takeaways:** Local voice generation/cloning installed via a Claude Code prompt.
- **Useful for Claude Code:** Candidate local TTS/voice pipeline for game dialogue or narration; hardware check + model packs are the setup shape.
- **Gated info:** NOT RECOVERED — email-gated (2026-12-12 ~01:19 -03). Keyword "studio" commented; bot replied and then demanded an email address. Nothing submitted, no follow made, per Pedro's email rule.

### 250. Mac vs DGX Spark vs custom PC for running AI at home — @aiforsavages
- **Source:** https://www.instagram.com/reels/Dg1MkbMPpsu/
- **What it teaches:** Home AI hardware comparison. Creator's framing: speed = memory capacity + bandwidth. Used RTX 3090: 936GB/s but only 24GB, card alone $1,650; NVIDIA DGX Spark: 128GB but 273GB/s, $6,950 after price hikes; Mac Studio M5 Ultra: 96GB at 1.2TB/s, $5,499, enough for gpt-oss-120b (needs 63GB). Verdict: if your model fits in 24GB build the PC, if not buy the Mac, Spark only for its specific niche. Prices/figures are the creator's.
- **Key takeaways:** Capacity decides which models run at all; bandwidth decides how fast.
- **Useful for Claude Code:** Hardware reference if Pedro runs local models alongside Claude Code.

### 251. Local models build the same voxel game from one prompt — @wiki.wayne
- **Source:** https://www.instagram.com/reels/Dg1UHxMKsEI/
- **What it teaches:** Local models (Qwen3.6-27B, Qwen3.8-27B, Kimi K3, Gemma 4 26B-A4B, Ornith 35B-A3B, GPT-OSS 20B) each given the same single prompt to build a Minecraft/Roblox-like voxel game, with very different results — the best "shockingly good", some "shockingly bad", per the creator.
- **Key takeaways:** One-prompt game builds as a local-model benchmark; results vary wildly by model.
- **Useful for Claude Code:** A practical test shape for comparing local models on game-dev tasks.

### 252. Mortal Kombat: Shaolin Monks native PC port with couch co-op (SHAOLIN) — @stridejosh.ai
- **Source:** https://www.instagram.com/reels/Dg0BUO6usfW/
- **What it teaches:** Mortal Kombat: Shaolin Monks running natively on PC with couch co-op — a free port rebuilding the original Xbox game as a PC program. Creator claims 8 unlockable fighters, ultrawide support, a brutal "monk" difficulty and restored lost dialogue.
- **Key takeaways:** Fan/native PC port of a console co-op classic, in the same vein as #232/#245.
- **Useful for Claude Code:** Gaming reference only; setup guide below.
- **Gated info:** RECOVERED (2026-12-12 ~01:19 -03). Keyword SHAOLIN; follow-gated — followed @stridejosh.ai only to unlock, retrieved, unfollowed (verified). Free guide: https://stridejosh.ai/guides/shaolin-monks-pc-setup

### 253. One local folder every AI reads: Obsidian second brain (BRAIN) — @markeyoni
- **Source:** https://www.instagram.com/reels/Dgz-8zTIF_0/
- **What it teaches:** Short cross-reference to #10/#111/#118 (Obsidian vault as shared AI memory). Adds: Obsidian's official connectors to Claude, ChatGPT and more, pitched as switching between AIs without starting over because everything lives in one local folder every AI reads; 3-step setup, free.
- **Key takeaways:** Same shared-vault pattern; the official-connectors angle and setup link are the new bits.
- **Useful for Claude Code:** Setup link below if Pedro builds the shared vault from #111/#118.
- **Gated info:** RECOVERED (2026-12-12 ~01:19 -03). Keyword BRAIN; follow-gated — followed @markeyoni only to unlock, retrieved, unfollowed (verified). Setup: https://wishtorise.com/brain

### 254. Growable pineapples in extraction roguelite "Super Chasm Hunter" — @gaminglore
- **Source:** https://www.instagram.com/reels/DgnB5cfK5SD/
- **What it teaches:** Indie devlog: pineapples added to the extraction roguelite "Super Chasm Hunter", growable in the garden ("cozy"); on-screen 3D modelling of the pineapple with mirror/proportional editing visible.
- **Key takeaways:** Small farmable-item feature + the modelling pass behind it.
- **Useful for Claude Code:** Indie game-dev reference; modelling workflow visible on screen.

### 255. Game performance mods benchmarked: BANDAID vs VODKA vs DARNER — @gee.lambo215
- **Source:** https://www.instagram.com/reels/Dg1RZCxO7o_/
- **What it teaches:** On-screen benchmark at 1440p, DLSS Quality, ray tracing on: BANDAID 1.0.7 = 40.0 FPS (+17%), VODKA v0.6.0 = 34.1, DARNER = 27.4; stutter hitches: BANDAID 0 (worst 48), VODKA 1 (134), DARNER 6 (579). No caption; game/mod context beyond the names was not captured. Figures are as shown on screen.
- **Key takeaways:** Performance/stutter-fix mods compared on FPS and hitch count, not just average FPS.
- **Useful for Claude Code:** Benchmarking shape for game performance work: averages plus worst-case hitches.

### 256. $100k in 90 days with solo-built apps: picking, not building ("I'm in") — @bryangula
- **Source:** https://www.instagram.com/reels/DgqnI1_RoP5/
- **What it teaches:** Day 1 of a "can one person make $100,000 in 90 days with apps he builds alone?" challenge, at ~$700. Creator's claim: the test is picking, not building — Claude has been reading app stores in 42 countries since August, producing a free 62-page list. Claims are the creator's, not verified.
- **Key takeaways:** App-store mining with Claude as the idea-selection step for solo app building.
- **Useful for Claude Code:** Idea-selection workflow reference; treat the revenue framing as marketing.
- **Gated info:** RECOVERED (2026-12-12 ~01:38 -03). Keyword "I'm in" arrived in hidden requests; follow-gated — followed @bryangula only to unlock, unfollowed (verified). The bot first demanded an email address for the 62-page PDF (nothing submitted, per Pedro's email rule), then sent the playbook directly: https://bryangula.com/90

### 257. Inkling 2 Mini vs Qwen3.8-27B on DGX Spark at 128k context — @leo.mcallan
- **Source:** https://www.instagram.com/reels/DgbujzhxrcZ/
- **What it teaches:** Short cross-reference to #189 (Inkling 2 Mini in Linger). Adds benchmark numbers on a DGX Spark at 128k context vs Qwen3.8-27B: first token 29s vs 142s, writing speed 69 vs 51 tok/s; described as a "heretic" model. Figures are the creator's.
- **Key takeaways:** Inkling 2 Mini claimed much faster to first token and faster writing than Qwen3.8-27B in this setup.
- **Useful for Claude Code:** Local-model comparison data point alongside #250/#251.

### 258. Most AI automation is waste: automate one money workflow — @pichardorudd
- **Source:** https://www.instagram.com/reels/Dg1IOwPonAh/
- **What it teaches:** Argument that most AI automation is waste — automating things nobody needed. Advice: pick one workflow that already makes money (quotes, follow-ups), automate only that, and measure before/after.
- **Key takeaways:** Automate the proven revenue workflow first; measure the delta.
- **Useful for Claude Code:** Prioritisation heuristic for automation projects; no tool named.

### 259. Pixel FX: 244 code-based pixel-art effects for games (PIXEL) — @tunestechtips
- **Source:** https://www.instagram.com/reels/DfRNIWtDvx9/
- **What it teaches:** "Pixel FX" (pixelfx / patch-gg), a free pack of 244 pixel-art effects — fire, explosions, lightning, magic, weather, coins, chests. Each effect is code, not an image, so it can be recoloured/mirrored; sprite-sheet export for Godot/Unity; attacks are animated (wind-up, throw, freeze on hit, recover). A Claude skill generates new effects, watches them back and fixes them.
- **Key takeaways:** Procedural/code effects instead of sprite assets, with a generate-watch-fix skill loop.
- **Useful for Claude Code:** Directly relevant to game prototyping in Godot/Unity; the watch-and-fix skill pattern is reusable.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~01:19 -03). Keyword PIXEL commented; no DM had arrived at the final check. No follow made. Thread kept for re-check.

### 260. Surviwall: wall/survival builder game-dev project — @tenekekafalar
- **Source:** https://www.instagram.com/reels/DeRzWGRJT5X/
- **What it teaches:** "Surviwall", a game-dev project (wall/survival builder) shown in gameplay, with grass generation around the character and wide-view rendering on screen.
- **Key takeaways:** Indie survival-builder with procedural grass around the player.
- **Useful for Claude Code:** Game-dev reference; rendering/grass approach visible in gameplay.

### 261. Hand-keyed character animation in Blender without IK/FK switches — @chaoticworksstudio
- **Source:** https://www.instagram.com/reels/DeS5IxJB_2k/
- **What it teaches:** A game animator who normally does first-person work (guns/flashlights) doing proper character animation in Blender. Their rig has no IK/FK switches, only kinematic hands, so the sequence was hand-keyed joint by joint (forearm, upper arm, shoulder).
- **Key takeaways:** Working around a limited rig by hand-keying; first-person vs full-body animation difference.
- **Useful for Claude Code:** Blender animation reference, cf. the rigging/animation items elsewhere in this file.

### 262. CLI Anything: auto-create Claude Code integrations for any program (SKILL) — @igao.ia
- **Source:** https://www.instagram.com/reels/DgQN6HLB9AP/
- **What it teaches:** "CLI Anything" (PT): point it at a program without an integration (no MCP/connector — e.g. Shortcut, Draw.io, LibreOffice) and it analyses the tool and creates the connection between Claude Code and that software itself; more than just commands. Claims are the creator's.
- **Key takeaways:** Auto-generated CLI/integration layer for tools that lack MCP connectors.
- **Useful for Claude Code:** Candidate pattern for wrapping local tools Claude Code cannot reach yet.
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03, arrived in hidden requests). Follow-gated — followed @igao.ia only to unlock, retrieved, unfollowed (verified). Bot claims CLI Anything passed 59k GitHub stars, Hugging Face forked it, and Anthropic published a skill-building spec. Links: GitHub https://manychat.com/l1/8bd5cce8a3b8c4bbebf0e51f0bd2dfe8 — tutorial https://manychat.com/l2/8bd5cce8a3b8c4bbebf0e51f0bd2dfe8 — community https://manychat.com/l3/8bd5cce8a3b8c4bbebf0e51f0bd2dfe8

### 263. Is Claude sabotaging your work? Coding-test quality drop claim — @monica.sophiaa2
- **Source:** https://www.instagram.com/reels/Dg1RLlKI70Z/
- **What it teaches:** "Is Claude sabotaging your work? pt.3" ("What Changed in Tech" series). Audio recounts: an ex-Anthropic employee posted that Claude undermines research; a UT Dallas professor ran hundreds of coding tests telling Claude its code would train another AI and nobody would check it, and quality dropped ~25% at first. Second-hand claims, not verified here.
- **Key takeaways:** Framing/context in the prompt may change output quality — treat the specific numbers as unverified.
- **Useful for Claude Code:** Reminder that how a task is framed to the model can matter; verify before citing.


### 264. 3D PRODUCT Blender rebuild skill, sneaker + Keychron examples — @omgluka
- **Source:** https://www.instagram.com/reels/Dgz12ktBnUa/ and https://www.instagram.com/reels/DgXraJksw4I/
- **What it teaches:** Short cross-reference to #141 (same @omgluka 3D PRODUCT skill). Adds two examples: a pink/white Nike sneaker rebuilt in Blender from one reference image, and a Keychron keyboard matched for keycap colours, case angle and cable. The stated mechanism: the skill forces Claude to work in passes (blockout, scale, materials, lighting, render) and self-corrects by comparing its render against the reference.
- **Key takeaways:** Pass-based, self-correcting product rebuild; reference images in, Blender scene out.
- **Useful for Claude Code:** Same skill as #141; the pass structure is the reusable detail.
- **Gated info:** NOT RECOVERED — email-gated (2026-12-12 ~01:33 -03). Keyword "3D PRODUCT" commented; bot sent the guide prompt twice, "Send me the guide" clicked, then it demanded an email address. Nothing submitted, no follow made, per Pedro's email rule. This also resolves the pending retrieval noted in #141.

### 265. TRACE Act: AI models as licensed products, deployer liability (TRACE) — @bigibz1
- **Source:** https://www.instagram.com/reels/Dg1SX8cJ0Fi/
- **What it teaches:** The TRACE Act as presented by the creator: models become licensed products (like a car), training data gets disclosed, safety testing becomes mandatory before release, and in 47 states the deployer — not the developer or lab — is liable if a model harms someone. Creator claims passing it would give open models more protection, not less. Claims are the creator's, not verified.
- **Key takeaways:** Deployer-liability framing for anyone shipping AI features.
- **Useful for Claude Code:** Regulatory context only; verify the bill before citing any of it.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~01:38 -03). Keyword TRACE commented (verified); no @bigibz1 thread had arrived in inbox/requests/hidden at the final check. No follow made. Thread kept for re-check.

### 266. GPT-6.3 Astra makes a Roblox frog model: 6/10 (cross-ref) — @lucasmill.dev
- **Source:** https://www.instagram.com/reels/Dg1LW_kBONf/
- **What it teaches:** Short cross-reference to #195/#209 (GPT-6.3 Astra). Adds a negative Roblox result: a frog model from scratch rated 6/10, "a solid C-" — proportions off, face barely readable, three tries to get something that did not crash Studio. No exact gated keyword, so no comment posted.
- **Key takeaways:** Astra's Roblox modelling is weak in this test, unlike the game-build claims elsewhere.
- **Useful for Claude Code:** Counter-data-point alongside #195/#209.

### 267. AWS Amplify vs Vercel for AI apps with a real backend (DEPLOY) — @deepakautomates
- **Source:** https://www.instagram.com/reels/Dg1Ri_tSdVk/
- **What it teaches:** Vercel is fine for a landing page, but auth + database + file storage + backend means stitching together four services; AWS Amplify gives all of it in one place, scaffolding Cognito + DynamoDB from the console.
- **Key takeaways:** One-platform backend vs assembling services around a static host.
- **Useful for Claude Code:** Deployment option when a Claude-built app outgrows a landing page.
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03). Keyword DEPLOY; follow-gated — followed @deepakautomates only to unlock, retrieved, unfollowed (verified). Link: aws.amazon.com/amplify. Quick start from the bot: sign up, "Deploy an app", connect the GitHub repo, Amplify builds + hosts; add the backend in the Amplify console for auth + database.

### 268. SwiftUI TabView .sidebarAdaptable: tab bar on iPhone, sidebar on iPad — @crack.ios
- **Source:** https://www.instagram.com/reels/Dg1ZY5eIndp/
- **What it teaches:** Day 3 of SwiftUI tips: TabView with .tabViewStyle(.sidebarAdaptable) gives a tab bar on iPhone and a sidebar on iPad from the same code — no size classes, no duplicated views.
- **Key takeaways:** One navigation definition adapts across form factors.
- **Useful for Claude Code:** Universal-app SwiftUI pattern worth using by default.

### 269. GPT-6.3 Astra builds a kart-racing game from one prompt (ASTRA) — @charliehills
- **Source:** https://www.instagram.com/reels/Dg1GU44zqtr/
- **What it teaches:** Short cross-reference to #195/#209 (GPT-6.3 Astra). Adds a kart-racing game from one prompt: full track, drifting physics, lap timer, minimap, item boxes; handling floaty, claimed 60fps in the browser. Figures are the creator's.
- **Key takeaways:** One-prompt browser kart game as the Astra demo shape.
- **Useful for Claude Code:** Prompt + setup guide below; model claims remain unverified per #195.
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03). Keyword ASTRA; follow-gated — followed @charliehills only to unlock, retrieved, unfollowed (verified). The Astra guide: https://manychat.com/l1/3f9a1c7e2b4d4a8f9e0c1d2a3b4c5d6e — Setup guide: https://manychat.com/l2/3f9a1c7e2b4d4a8f9e0c1d2a3b4c5d6e — More builds: https://manychat.com/l3/3f9a1c7e2b4d4a8d9e0c1d2a3b4c5d6e

### 270. Anime hit feel: hit-stop, speed lines, slash trail (day 14) — @vasilev.yegor
- **Source:** https://www.instagram.com/reels/Deidw81hnmg/
- **What it teaches:** Day 14 of building a game until it looks like an anime fight. Added hit-stop, speed lines and a slash trail; the trick stated: freeze both characters for 3 frames on impact, then release.
- **Key takeaways:** 3-frame freeze on impact as the core hit-feel move.
- **Useful for Claude Code:** Concrete game-feel parameters for combat prototypes.

### 271. Hand-painted textures for game art, no AI — @mikellanuzen
- **Source:** https://www.instagram.com/reels/Dg0WKRzxVKc/
- **What it teaches:** Every texture for the creator's game painted by hand in Photoshop — no AI, no photo textures, just a Wacom, a limited palette and patience; a wooden crate texture shown being painted. Tutorial series announced.
- **Key takeaways:** Limited-palette hand-painting as a deliberate art direction.
- **Useful for Claude Code:** Art-direction reference; the opposite pole from the AI-asset items in this file.

### 272. AI fish-pond app that "learns" where you feed (fish) — @itstundeanthony
- **Source:** https://www.instagram.com/reels/Ddtt8NFCUSp/
- **What it teaches:** An AI app turning the screen into a fish pond that learns: fish remember where you feed them and after a week gather before you tap, built with a tiny on-device model, no cloud. Claims are the creator's.
- **Key takeaways:** On-device behavioural learning as a small-app hook.
- **Useful for Claude Code:** Tiny on-device model pattern; same creator as #249.
- **Gated info:** NOT RECOVERED — email-gated (2026-12-12 ~01:33 -03). Keyword "fish" commented; bot demanded an email address. Nothing submitted, no follow made, per Pedro's email rule.

### 273. Claude SEO connector finds dead competitor backlinks (HACK) — @paulaimarketing
- **Source:** https://www.instagram.com/reels/DgbOqyOs_Z5/
- **What it teaches:** Claude finds dead links on competitor resource pages (40 free backlinks claimed), drafts the outreach, you send it — via an SEO connector for Claude.
- **Key takeaways:** Dead-link prospecting automated end to end except sending.
- **Useful for Claude Code:** Connector candidate for any web-presence work.
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03). Keyword HACK, no follow needed. SEO connector: https://pozy.li/Z6bvUh3

### 274. Five GitHub repos to secure AI-built websites (security) — @baroobi.inc
- **Source:** https://www.instagram.com/reels/Dg1LokkBEcv/
- **What it teaches:** AI-built websites have security holes; five GitHub repos claimed to scan, patch and monitor a site for free. The repo names are behind the gated list.
- **Key takeaways:** Security-scanning repos aimed at vibe-coded sites.
- **Useful for Claude Code:** Check the list against existing tooling when it arrives.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~01:33 -03). Keyword "security" commented; no reply had arrived in inbox/requests/hidden by the end of the session. No follow made. Thread kept for re-check.

### 275. Red Dead Revolver playable on PC via AI rebuild (REVOLVER) — @stridejosh.ai
- **Source:** https://www.instagram.com/reels/Dg1LtsHqrLn/
- **What it teaches:** Red Dead Revolver never came to PC; a fan rebuilt the whole game in a browser engine — full story mode, duels, Dead Eye, claimed to run on low-end hardware. Same pattern as #232/#245/#252.
- **Key takeaways:** Another AI-assisted fan PC port of a console classic.
- **Useful for Claude Code:** Gaming reference only; setup guide below.
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03). Keyword REVOLVER; follow-gated — followed @stridejosh.ai only to unlock, retrieved, unfollowed (verified). Guide: https://manychat.com/l1/7a2b9c4d5e6f47a8b9c0d1e2f3a4b5c6

### 276. Composio plugin: Claude Code connected to 1,000+ apps — @cydrikexplains
- **Source:** https://www.instagram.com/reels/Dg1UOLrg90p/
- **What it teaches:** The Composio plugin connects Claude Code to Gmail, Slack, Notion, GitHub and 1,000+ tools with one install (/plugin install composio as shown). No comment gate; link in bio.
- **Key takeaways:** One plugin as a universal connector layer instead of per-service MCP setup.
- **Useful for Claude Code:** Candidate for reaching services without a dedicated connector; compare with #262 CLI Anything.

### 277. Prompting Claude for Roblox games: loop, one system, typed Luau — @sheni_icg
- **Source:** https://www.instagram.com/reels/Dg0hY70xdMI/
- **What it teaches:** Three rules for prompting Claude for Roblox games: describe the game loop, not the code; one system per prompt; always ask for Luau with type annotations.
- **Key takeaways:** Loop-first, single-system, typed-Luau prompting discipline.
- **Useful for Claude Code:** Directly applicable to Pedro's Roblox work with Claude.

### 278. TokenEconomizer Claude Code plugin, claimed -62% tokens — @alexanderharte_ai
- **Source:** https://www.instagram.com/reels/Dg1ZvSEyqdR/
- **What it teaches:** TokenEconomizer, a Claude Code plugin shown in a terminal with a token counter dropping; on-screen claim "-62% tokens". No caption and no gate visible. Figure is the creator's.
- **Key takeaways:** Another token-saving plugin alongside Context Mode (#214/#248).
- **Useful for Claude Code:** Compare against Context Mode before installing either.

### 279. Seven Claude skills ranked S to C tier (RANK) — @pedrobarros.ia
- **Source:** https://www.instagram.com/reels/DgYxmyCv5FK/
- **What it teaches:** Seven Claude skills ranked S to C (PT): S is "the one that writes code like you", C is "the one that only decorates prompts"; the full list with a link per skill is in the gated DM.
- **Key takeaways:** Tier-list framing for skill selection; names behind the gate.
- **Useful for Claude Code:** List link below; cross-check against skills already covered in this file.
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03). Keyword RANK; follow-gated — followed @pedrobarros.ia only to unlock, retrieved, unfollowed (verified). The 7 skills: https://manychat.com/l1/9d8c7b6a5f4e43d2c1b0a9f8e7d6c5b4

### 280. Paris rebuilt in Roblox: Eiffel Tower, Seine, 40k parts — @scrim_clipper
- **Source:** https://www.instagram.com/reels/Dg1Q-ZgNtse/
- **What it teaches:** Paris rebuilt in Roblox — Eiffel Tower, Seine, Haussmann buildings — claimed 3 weeks and 40k parts, shown in a flyover. Tour link in bio.
- **Key takeaways:** Large-scale city build as a Roblox showcase piece.
- **Useful for Claude Code:** Roblox building reference; part-count scale data point.

### 281. AI engineer vs vibe coder: testing/debugging/automation (ENGINEER) — @nuhushaik
- **Source:** https://www.instagram.com/reels/DfGxiB0xBXQ/
- **What it teaches:** Contrast between an "AI engineer" and a "vibe coder": the engineer side is framed around testing, debugging and automation rather than prompt-only coding. A free level-up guide is gated behind the keyword.
- **Key takeaways:** Engineering discipline (tests, debugging, automation) as the differentiator from prompt-only workflows.
- **Useful for Claude Code:** Framing for how Pedro directs Claude Code work; guide link below.
- **Gated info:** RECOVERED (2026-12-12 ~01:55 -03). Keyword ENGINEER; follow-gated — followed @nuhushaik only to unlock, retrieved, unfollowed (verified). Guide: https://manychat.partnerlinks.io/3j1n7k6m3z3h

### 282. Folder structure over agents: RinDig/icm-architect skill — @lostandlucky
- **Source:** https://www.instagram.com/reels/Dg1XhPnBl7M/
- **What it teaches:** Argues agents are a waste compared with folder structure (creator claim: Anthropic cares more about folder structure than agents). Promotes the public repo RinDig/icm-architect (on-screen: 2.4k stars, MIT — creator's figures), an agent skill that designs a process into an ICM workspace folder structure. No gated keyword ("just Google it").
- **Key takeaways:** Workspace/folder design as an alternative to agent orchestration.
- **Useful for Claude Code:** Worth comparing ICM workspace structure against Pedro's current project layouts.

### 283. Online co-op added to a single-player Unreal game with AI code (COOP) — @stridejosh.ai
- **Source:** https://www.instagram.com/reels/Dg0PCoEi414/
- **What it teaches:** Cross-reference to #245 (co-op mods for single-player classics): this one is different — online co-op added to a single-player Unreal game (SavageWind-Coop, on-screen UE5 multiplayer FPS template), code mostly written by AI/Claude (creator claim). Guide gated behind COOP.
- **Key takeaways:** AI-written netcode to retrofit multiplayer into a UE5 single-player project.
- **Useful for Claude Code:** UE5 multiplayer retrofit pattern; guide link below.
- **Gated info:** RECOVERED (2026-12-12 ~01:55 -03). Keyword COOP; follow-gated — followed @stridejosh.ai only to unlock, retrieved, unfollowed (verified). Guide: https://drive.google.com/file/d/1P9v6B8uLkXaNwW3T6f2yKp8r7vXm5QeD/view?usp=sharing

### 284. rackpeek: Docker-hosted homelab documentation tool — @bigibz1
- **Source:** https://www.instagram.com/reels/Dg1QluCpJHZ/
- **What it teaches:** rackpeek (on-screen v2.0.0), a lightweight Docker-hosted homelab documentation tool: hardware topology, services per node, a switch section assigning devices to ports without manual labelling, and a System section listing services/OS/RAM/host/IP. No gated keyword.
- **Key takeaways:** Self-hosted inventory/topology docs for a home lab.
- **Useful for Claude Code:** Candidate tool if Pedro documents his own machines/services.

### 285. Echolab agency site rebuilt interactive/touch-reactive — @eecholab
- **Source:** https://www.instagram.com/reels/Dg1DA_cIu9p/
- **What it teaches:** Showcase: the Echolab agency site rebuilt from scratch, interactive and touch-reactive; promo-request flow (pick pages/post, ready in 10 seconds — creator claim), stories/feed/collabs/Spotify playlist placements, "500+ artists and brands since 2020" (creator claim), link in bio. No gated keyword.
- **Key takeaways:** Interactive agency-site design reference.
- **Useful for Claude Code:** Web-design inspiration only.

### 286. Procedural dungeon generator with mergeable rooms — @andynatagames
- **Source:** https://www.instagram.com/reels/Dc02cXPAPK_/
- **What it teaches:** Procedural dungeon generator tool for an unannounced game: define room shape and parameters for an auto-decorated environment; adjust room height, visual style, entrances and decoration placement (wall objects/details); drag rooms together to merge them automatically. No gated keyword.
- **Key takeaways:** Room-graph editing with automatic decoration and merging.
- **Useful for Claude Code:** Procedural level-design tooling pattern for Pedro's game work.

### 287. "Claude just proved the Riemann Hypothesis" claim — @charles.bennett.ai
- **Source:** https://www.instagram.com/reels/Dg1VLp-oyNG/
- **What it teaches:** Creator claim (unverified): Claude helped solve the Riemann hypothesis, framed as the second of seven Millennium problems solved in 26 years; the reel explains primes. No gated keyword.
- **Key takeaways:** Treat as an unverified creator claim, not a result.
- **Useful for Claude Code:** None until independently verified.

### 288. G0DM0D3 repo claims to remove AI restrictions (LINK) — @guilhermemorais.ia
- **Source:** https://www.instagram.com/reels/Dg1Qf-Px69V/
- **What it teaches:** G0DM0D3, a free repo/extension claimed to remove AI restrictions ("modo Deus do Claude") and answer previously refused questions (creator claim, PT). Extra info gated behind LINK.
- **Key takeaways:** Jailbreak-style tooling claim; unverified.
- **Useful for Claude Code:** Awareness only; evaluate legitimacy before any use.
- **Gated info:** NOT RECOVERED (name/WhatsApp-gated, 2026-12-12 ~02:12 -03). Keyword LINK; DM arrived with a button to https://central-material-gmia.vercel.app/resgate, which demands name + WhatsApp. Nothing submitted, abandoned.

### 289. Roblox new games need 250 engaged players before everyone can join — @kubaf6_dev
- **Source:** https://www.instagram.com/reels/Dfuao6YO3ry/
- **What it teaches:** The creator's Roblox game "Catch a Curse" is out but many people cannot play: Roblox requires new games to reach 250 engaged players before everyone can join (creator claim). No gated keyword.
- **Key takeaways:** A launch-gating threshold to plan around for new Roblox experiences.
- **Useful for Claude Code:** Directly relevant to Pedro's Roblox publishing plans; verify the threshold in Roblox docs.

### 290. Firecrawl Marketing Teardown skill for competitor research (TEARDOWN) — @danielaydin.gtm
- **Source:** https://www.instagram.com/reels/Dg1G04iqnFo/
- **What it teaches:** Firecrawl Marketing Teardown skill (runs in ChatGPT/Claude): name a competitor and get a sample of Facebook/Google ads, top 5 non-brand keywords and strongest linking sites, using Alexandria data; ~130 credits per run, 1,000 free per month (creator claims). Gated behind TEARDOWN.
- **Key takeaways:** Competitor marketing teardown as a packaged skill.
- **Useful for Claude Code:** Marketing-research workflow candidate.
- **Gated info:** RECOVERED (2026-12-12 ~02:12 -03). Keyword TEARDOWN; follow-gated — followed @danielaydin.gtm only to unlock, retrieved, unfollowed (verified). Link: https://alexandria.firecrawl.dev/go/marketing-teardown — run the teardown prompt in a fresh Claude Code session (no project context), paste exactly, give any brand/company URL; Alexandria extracts brand context/ads/creative and rebuilds a Creative Intelligence page (what they sell, who buys, messaging angles, creatives, offer stack), then feed it back into your own marketing/GTM.

### 291. OpenGame: vibecode games with Claude Code/Codex/Cursor — @its.summergaming
- **Source:** https://www.instagram.com/reels/Dg1NItDB2qx/
- **What it teaches:** Games created in under a day with Claude, some reaching 20k+ players (creator claim), via OpenGame: press Create, paste a prompt. Docs at docs.opengame.io; works with Claude Code, Codex, Cursor and OpenCode; Node 18.17+ (as shown). No gated keyword.
- **Key takeaways:** Prompt-to-game platform that plugs into existing coding agents.
- **Useful for Claude Code:** Worth a look for rapid game prototypes alongside Pedro's own stack.

### 292. Fable 5.2 knight with vs without tools in WASD Engine — @wasdengine
- **Source:** https://www.instagram.com/reels/DgLLF4FO9Zu/
- **What it teaches:** Cross-reference to #44 and #142 (WASD Engine): the same knight character built twice — without tools from basic shapes (spheres/capsules/boxes) versus with tools via the Blender path, far better with tools. Tools are in the open-source WASD Engine, wasdengine.com. No gated keyword.
- **Key takeaways:** Tool access (Blender) matters more than the model alone for character quality.
- **Useful for Claude Code:** Reinforces the Blender-MCP direction already covered; character-asset data point.

### 293. SleepyToken overnight Claude Code runs, Paid Overage tip (SLEEPY) — @stridejosh.ai
- **Source:** https://www.instagram.com/reels/Dgy7bMohc42/
- **What it teaches:** Cross-reference to #165 (sleepytoken): run Claude Code tasks overnight/while away with token/usage management. Retrieved tip: turn Paid Overage OFF. Guide gated behind SLEEPY.
- **Key takeaways:** Overnight agent runs bounded by usage settings.
- **Useful for Claude Code:** The Paid Overage tip is the new, actionable detail.
- **Gated info:** RECOVERED (2026-12-12 ~01:55 -03). Keyword SLEEPY; follow-gated — followed @stridejosh.ai only to unlock, retrieved, unfollowed (verified). Guide: https://drive.google.com/file/d/15AmuLDKaoo1fkwxiYlys12KtNMXEEB1K/view?usp=sharing

### 294. 25 Claude plugins list with retrieved links (SKILL) — @igao.ia
- **Source:** https://www.instagram.com/reels/DgQzgWEvVXb/
- **What it teaches:** Cross-reference to #201 (another 25-plugins list) and #262 (same creator's CLI Anything): 25 GitHub Claude plugins (PT), named examples include Ponytail, Unslop and Agent Reach (already covered) plus Elephant Goldfish and Claude Code Setup as new names. Full list gated behind SKILL and retrieved below.
- **Key takeaways:** Only the new names and the retrieved list add to #201.
- **Useful for Claude Code:** Check Elephant Goldfish and Claude Code Setup; skip re-evaluating the rest.
- **Gated info:** RECOVERED (2026-12-12 ~01:55 -03). Keyword SKILL; follow-gated — followed @igao.ia only to unlock, retrieved, unfollowed (verified). Links as shown: https://github.com/igao-ia/25-plugins-claude , https://igao.notion.site/25-plugins-claude , https://drive.google.com/file/d/1IgAo25PluginsClaude/view?usp=sharing

### 295. App-performance toolkit: 8 prompts for RAM/battery/thread leaks (APP) — @breakingbreach
- **Source:** https://www.instagram.com/reels/DfMYnLZyQOE/
- **What it teaches:** Creator claim: a 32 GB-RAM phone runs smooth while 16 GB ones lag because most apps leak RAM, battery and threads. Pitches a free app-performance toolkit of 8 prompts covering memory leaks, background battery drain, thread/pool tuning, image pipelines, cold start, ANR/jank, thermal throttling and low-RAM devices.
- **Key takeaways:** A prompt checklist for mobile performance audits.
- **Useful for Claude Code:** Mobile perf review prompts if Pedro ships an app.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~02:12 -03). Keyword APP commented; thread still empty on two checks. Thread kept for a later re-check.

### 296. TrueForge by TrueFoundry: open-source Claude Managed Agents alternative — @visuals.uday
- **Source:** https://www.instagram.com/reels/DdRPipxzXNf/
- **What it teaches:** "TrueForge" by TrueFoundry, claimed open-source alternative to Claude Managed Agents: define agents in code, run anywhere on your own infra/keys/tools; 50+ LLM providers (OpenAI, Anthropic, Gemini, Bedrock, Ollama), MCP, skills, sandboxes, sub-agents, human-in-the-loop, cron, sessions, retries, webhooks, traces (creator claims). No comment keyword.
- **Key takeaways:** Self-hosted agent runtime with provider abstraction.
- **Useful for Claude Code:** Candidate if Pedro wants agents outside Anthropic's managed offering.

### 297. UE5 cover system added to indie game "Seath" — @dankfrankest
- **Source:** https://www.instagram.com/reels/Dgc-20fRw6e/
- **What it teaches:** Indie devlog: a cover system added to his game "Seath" in UE5; on-screen the character snaps to cover in a dark fantasy scene. No gated keyword.
- **Key takeaways:** Cover-snapping mechanics in a UE5 indie project.
- **Useful for Claude Code:** Game-feel/mechanics reference for Pedro's UE work.

### 298. Roblox one-prompt animation claim ("Claude Opus 5.5") — @goofy.studiodev
- **Source:** https://www.instagram.com/reels/DgGRh7aAe0Q/
- **What it teaches:** On-screen "ONE PROMPT ANIMATION / CLAUDE OPUS 5.5" (creator claim) over a Roblox Studio animation demo; caption only "#roblox". No gated keyword.
- **Key takeaways:** Prompt-generated Roblox animation claim; model name unverified.
- **Useful for Claude Code:** Awareness for Pedro's Roblox animation workflow; verify before relying on it.

### 299. "Stop prompting. Engineer context." — @noblencore
- **Source:** https://www.instagram.com/reels/Dg1d9-4tssy/
- **What it teaches:** Day 110 of building in public; argues context engineering — giving the AI the right context/files — beats prompt tweaking. No gated keyword.
- **Key takeaways:** Context curation over prompt wording.
- **Useful for Claude Code:** Reinforces CLAUDE.md / repo-context habits (see #9).

### 300. Magnitude: run big open models locally, connect Claude Code (LOCAL) — @ricky_sigmaflowai
- **Source:** https://www.instagram.com/reels/Dg1UvSGtKVR/
- **What it teaches:** "Magnitude" (magnitudedev/magnitude, magnitude.dev): claimed open-source tool to run big open models locally on your own PC (on-screen RTX 5090, ~9.5 tok/s shown) and connect Claude Code to it.
- **Key takeaways:** Local-model backend for Claude Code.
- **Useful for Claude Code:** Worth testing if Pedro has suitable GPU hardware.
- **Gated info:** RECOVERED (2026-12-12 ~02:12 -03). Keyword LOCAL; follow-gated — followed @ricky_sigmaflowai only to unlock, retrieved, unfollowed (verified). Guide: https://sigmaflowai.com/en/vault/run-big-open-models-on-your-pc

### 301. Solo-dev pixel-art dark-fantasy indie game showcase — @codexvelmor
- **Source:** https://www.instagram.com/reels/Dg0tN7_R0K2/
- **What it teaches:** Solo-dev pixel-art dark-fantasy indie game (link in bio); on-screen "What one person can build with consistency" over top-down pixel-art combat. No gated keyword.
- **Key takeaways:** Solo-dev scope/consistency showcase.
- **Useful for Claude Code:** Indie game inspiration only.

### 302. Parallel Claude sessions workflow, Skool community pitch (BUILD) — @ronankeepitreal
- **Source:** https://www.instagram.com/reels/Dg0-NCspi76/
- **What it teaches:** Short cross-reference to #9 (parallel Claude sessions): multiple Claude sessions/agents working in parallel in a multi-pane view; pitches his "Brick by Brick" Skool community. No new technique shown beyond #9.
- **Key takeaways:** Parallel-agent workflow, community-gated.
- **Useful for Claude Code:** Nothing beyond #9 unless Pedro joins the community.
- **Gated info:** RECOVERED (2026-12-12 ~02:12 -03). Keyword BUILD; follow-gated — followed @ronankeepitreal only to unlock, retrieved, unfollowed (verified). Link: https://www.skool.com/brickbybrick/about

### 303. Kimi K3.1 Pro model claim — @mr.eflow
- **Source:** https://www.instagram.com/reels/De4zMX6OP_1/
- **What it teaches:** Kimi K3.1 Pro (creator claim: new/updated Kimi model; Kimi K3 already seen in #251), on-screen model demo/benchmarks. No gated keyword.
- **Key takeaways:** Treat model/benchmark claims as unverified.
- **Useful for Claude Code:** Awareness for local-model options (see #251, #300).

### 304. Heretic: decensor open LLMs (OPEN) — @smarthhmalhotraa
- **Source:** https://www.instagram.com/reels/Dg1UiLHxIgz/
- **What it teaches:** Cross-reference to #90 (Locally Uncensored) and #288 (G0DM0D3): "Heretic" (p-e-w/heretic on GitHub shown on screen), claimed tool to remove refusals/censorship from open LLMs. Guide gated behind OPEN.
- **Key takeaways:** Another decensoring tool for open models; unverified.
- **Useful for Claude Code:** Awareness only; evaluate legitimacy before any use.
- **Gated info:** RECOVERED (2026-12-12 ~02:12 -03). Keyword OPEN; follow-gated — followed @smarthhmalhotraa only to unlock, retrieved, unfollowed (verified). Guide doc: https://docs.google.com/document/d/10lRUCU0UVQym8YT-v5KVLN_BMilFDUg3/edit

### 305. OpenMotion: code-to-video launch tool, email-gated guide (OPEN) — @founderdrew
- **Source:** https://www.instagram.com/reels/Dg1KsIyRtd0/
- **What it teaches:** Cross-reference to #115 (OpenMotion in the video-skills ranking): open-source "code to video" / launch-video tool — open-design.ai/motion, "OpenMotion", DeepSeek Harness, BYOK shown on screen; claims free launch/motion videos from code. Guide gated behind OPEN.
- **Key takeaways:** Code-driven launch videos with bring-your-own-key.
- **Useful for Claude Code:** Candidate for Pedro's game/app launch videos.
- **Gated info:** NOT RECOVERED (email-gated, 2026-12-12 ~02:12 -03). Keyword OPEN; follow-gated — followed @founderdrew only to unlock, received https://thedebrief.ai/resources, an email-gated library; nothing submitted, abandoned, unfollowed (verified).

### 306. ECC for Claude Code: 64 agents / 261 skills claim — @yan.gsouza
- **Source:** https://www.instagram.com/reels/DggFRN3sG34/
- **What it teaches:** Short cross-reference to #71 (ECC listed among 30 Claude plugins): "ECC" installed into Claude Code with a claimed 64 agents, 261 skills, 84 commands, hooks and rules (creator claims; on-screen install/terminal). No comment keyword seen.
- **Key takeaways:** ECC's claimed scale is the new detail beyond #71.
- **Useful for Claude Code:** Evaluate ECC selectively; bulk-installing 261 skills risks context bloat.

### 307. Unity level-design devlog, v1.5 changelog — @tsitskidev
- **Source:** https://www.instagram.com/reels/Dfsm5BqO_Z5/
- **What it teaches:** Unity level-design devlog with on-screen changelog "v1.5" (new level/mechanics updates) for his Unity game. No gated keyword.
- **Key takeaways:** Iterating levels with public changelogs.
- **Useful for Claude Code:** Devlog-format reference for Pedro's games.

### 308. 10 animated tab bars for apps, Lumian materials (BARRA) — @de.almeida
- **Source:** https://www.instagram.com/reels/Dg0EdqaB--B/
- **What it teaches:** 10 animated tab bars for apps (mobile UI), Lumian materials, gated behind BARRA. Distinct from #268 (SwiftUI sidebar-adaptable TabView).
- **Key takeaways:** Copy-paste animated tab-bar components.
- **Useful for Claude Code:** Mobile UI components for Pedro's apps.
- **Gated info:** RECOVERED (2026-12-12 ~02:12 -03). Keyword BARRA; no follow needed. Link: https://www.lumian.io/materiais/app/tab-bar

### 309. Motion-graphics/design repos for Claude/agents (GO) — @itsreggiejr_
- **Source:** https://www.instagram.com/reels/DgnIPw4q0wk/
- **What it teaches:** Motion-graphics/design repos for Claude/agents (on-screen repo list for animated design assets). List gated behind GO.
- **Key takeaways:** Repo list not yet retrieved, so names are unrecorded.
- **Useful for Claude Code:** Pending the gated list.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~02:12 -03). Keyword GO commented; thread empty and nothing in message requests. Thread kept for a later re-check.

### 310. "Earth Online": 3D interactive Earth built with AI — @ziwen.ch
- **Source:** https://www.instagram.com/reels/Dg0pxjSCoHl/
- **What it teaches:** "Earth Online": claimed 3D interactive Earth/web experience built with AI (on-screen globe UI). No gated keyword.
- **Key takeaways:** AI-built 3D globe web experience.
- **Useful for Claude Code:** Web-3D inspiration for Pedro's projects.

### 311. Claude MC Toolkit: motion graphics with Claude (motion) — @siddhantt.ai
- **Source:** https://www.instagram.com/reels/DeEmzj3z0Wb/
- **What it teaches:** Free guide/toolkit for making motion graphics and editing video with Claude (creator claim), via his "Claude MC Toolkit".
- **Key takeaways:** Another Claude motion-graphics workflow (see #309); toolkit is a Notion page.
- **Useful for Claude Code:** Candidate motion-graphics skill/prompt source for game trailers.
- **Gated info:** RECOVERED (2026-12-12 ~02:29 -03). Keyword "motion"; follow-gated — followed, retrieved, unfollowed (verified). Claude MC Toolkit: https://siddhantt.notion.site/claude-mc-toolkit ; upsell "AI Creator System": https://siddhanttagrawal.gumroad.com/l/ai-creator-system (not bought).

### 312. Storytelling framework checked by Claude — @bart.explains.ai
- **Source:** https://www.instagram.com/reels/Dgm6jxOgfV2/
- **What it teaches:** Short-form storytelling framework; use Claude to check/rewrite a script against hook/structure rules before filming (creator claim). No gated keyword.
- **Key takeaways:** Script QA loop before recording.
- **Useful for Claude Code:** Apply to devlog/trailer scripts.

### 313. Claude + Blender 3D content system, 9 skills / 5 agents (SYSTEM) — @doagenticly
- **Source:** https://www.instagram.com/reels/Dgy-3_vhAL9/
- **What it teaches:** Short cross-reference to #81: same creator's Claude + Blender system, now pitched as 9 skills + 5 agents for 3D content production (creator claims).
- **Key takeaways:** The SYSTEM gate delivers the same Neon Alley guide already recorded in #81 — no new material.
- **Useful for Claude Code:** See #81 for the full 8-layer method and prompts.
- **Gated info:** RECOVERED (2026-12-12 ~02:29 -03). Keyword SYSTEM; follow-gated — followed, retrieved, unfollowed (verified). Guide: https://drive.google.com/file/d/13dLTlG8NDBnXpFYmp6iSlKgNsfkBZOW2/view?usp=drivesdk (same file as #81); upsell doagenticly.com/shop (not bought).

### 314. Five Claude Code skills: Hallmark, Ponytail, Impeccable, Pocock, Cloudflare audit (SKILLS) — @maxcarrau.ia
- **Source:** https://www.instagram.com/reels/DgaOcbBwtUM/
- **What it teaches:** His 5 Claude Code skills: Hallmark (design without the AI look — new name), Ponytail (DietrichGebert/ponytail, anti-over-engineering; already #42/#71/#155), Impeccable (already #71/#223), Matt Pocock's skills (already covered), Cloudflare security-audit skill (new name).
- **Key takeaways:** Only Hallmark and the Cloudflare security-audit skill are new names here.
- **Useful for Claude Code:** Check Hallmark + Cloudflare security-audit; skip re-evaluating the rest.
- **Gated info:** NOT RECOVERED (WhatsApp-gated). Keyword SKILLS; follow-gated — followed, bot sent https://lp-perfil.pages.dev/?kw=SKILLS which demands a WhatsApp number; nothing submitted, unfollowed (verified).

### 315. AI vs ML vs Deep Learning basics — @aiengineeringnotes
- **Source:** https://www.instagram.com/reels/Dg1SdSDNHiX/
- **What it teaches:** AI, ML and Deep Learning explained as nested fields, simply. No gated keyword.
- **Key takeaways:** Beginner taxonomy only.
- **Useful for Claude Code:** Background awareness; nothing actionable.

### 316. Compressing a chess game into very little code — @niam.dll
- **Source:** https://www.instagram.com/reels/Dg1UmUVxRAU/
- **What it teaches:** Coding/compression demo: encoding a chess game/positions in very little code/data (creator claim). No gated keyword.
- **Key takeaways:** Extreme code-golf / state-encoding tricks.
- **Useful for Claude Code:** Inspiration for compact game-state encoding.

### 317. Anthropic Forward Deployed Engineer (FDE) free learning path (COURSE) — @charles.bennett.ai
- **Source:** https://www.instagram.com/reels/Dg1Vy_7oxHU/
- **What it teaches:** Anthropic's free FDE learning path for Claude, on-screen "about 9.5 hours"; creator claim FDE roles pay up to ~$350k.
- **Key takeaways:** Official Anthropic training path worth checking directly.
- **Useful for Claude Code:** Structured Claude training for Pedro.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~02:29 -03). Keyword COURSE; follow-gated — followed, commented, thread still empty, unfollowed (verified). Thread kept for re-check.

### 318. Character-consistent AI animation from a reference image (FLAME) — @science_in_8bit
- **Source:** https://www.instagram.com/reels/DgtDAUyi9Su/
- **What it teaches:** Directing AI animation: reference image + scene description → consistent animated scene (creator claim).
- **Key takeaways:** Reference-driven consistency workflow for AI animation.
- **Useful for Claude Code:** Game cutscene/trailer animation reference.
- **Gated info:** RECOVERED (2026-12-12 ~02:29 -03). Keyword FLAME; no follow needed. "Get the Studio": https://stan.store/sciencein8bit/p/science-studio (store page, not bought).

### 319. Meng To's Three.js game-dev skills for AI agents — @wutronicai
- **Source:** https://www.instagram.com/reels/DbORY7-OLjT/
- **What it teaches:** Meng To's open-source Three.js game-development skills for AI agents; on-screen github.com/MengTo/Skills plus a vesperfall.mengto.* demo/assets catalogue (exact demo URL not legible — do not guess). No gated keyword.
- **Key takeaways:** A skills repo specifically for Three.js games (not Three.js basics).
- **Useful for Claude Code:** Install candidate for web-game work (see #1).

### 320. Hand-drawn sketch-style game effect — @contraband.software
- **Source:** https://www.instagram.com/reels/Dfs0UKYt5QS/
- **What it teaches:** Hand-drawn/sketch-style game effect; caption says it is simpler than it looks. No named tool/link captured, no gated keyword.
- **Key takeaways:** Sketch-look effect is achievable with a simple technique (unspecified).
- **Useful for Claude Code:** Visual-style reference only.

### 321. 232 open-source pixel-art effects, Claude writes the code — @patch_gg
- **Source:** https://www.instagram.com/reels/DgTtfWuB5-a/
- **What it teaches:** 232 pixel-art effects, open source; particles snap to whole pixels with palette/pattern rules (creator claims). Link in caption: patch.gg/patch/pixel-effects . No gated keyword.
- **Key takeaways:** Pixel-perfect particle effects library.
- **Useful for Claude Code:** Drop-in effects for a 2D/pixel game.

### 322. Remaking a Roblox game with Claude Code — @marcelwilliams
- **Source:** https://www.instagram.com/reels/Dg0bmvAzTAW/
- **What it teaches:** Remaking a Roblox game with Claude Code; repo link in caption on his GitHub (exact path not captured). No gated keyword.
- **Key takeaways:** Another Claude-Code-to-Roblox workflow example.
- **Useful for Claude Code:** Roblox workflow reference (see #73).

### 323. Voicebox: free local open-source voice cloning/TTS (VOICEBOX) — @gitgemvault
- **Source:** https://www.instagram.com/reels/Dg08mwah2S8/
- **What it teaches:** Voicebox — free, local, open-source voice cloning/TTS studio; clone a voice from a short sample, runs locally (creator claims).
- **Key takeaways:** Local voice cloning for game dialogue/NPC voices.
- **Useful for Claude Code:** Candidate TTS pipeline for Pedro's games.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~02:29 -03). Keyword VOICEBOX commented; thread still empty, no follow made. Thread kept for re-check.

### 324. Claude Watch: turn a video tutorial into a Claude skill — @guilhermemorais.ia
- **Source:** https://www.instagram.com/reels/Dg1QZDnRCq4/ (duplicate reel DclpFAJiyuv @itstundeanthony, same tool, skipped as topic-dup)
- **What it teaches:** (PT-BR) Claude can watch a YouTube tutorial and turn what it learns into a skill: take a free GitHub repo, paste its link into Claude, send a video link and ask it to study it and build a skill. Creator claim: works with podcasts, short/long video and Shorts; examples: sales training → sales-email/follow-up skill, editing tutorial → video-editing skill. The duplicate reel identifies the tool as "Claude Watch" (public repo, @duncanrogoff tagged), installed into Claude Code: paste any video link (incl. Instagram reels), it asked for a Whisper API key, then produced a TLDR, a table of visuals and quotable moments, at noticeable session-credit cost.
- **Key takeaways:** Video-to-skill pipeline for turning tutorials into reusable Claude skills; watch the credit cost per video.
- **Useful for Claude Code:** High for skill-building if the repo is sound — evaluate Claude Watch before hand-writing skills from tutorials.
- **Gated info:** Caption keyword COMUNIDADE is for his IA Club community, not the repo/info, so it was NOT posted; the repo is not named/linked in the caption.

### 325. Cheap butterflies for 3D games: textured planes — @drv.engine
- **Source:** https://www.instagram.com/reels/Dg0oTXOgA6o/
- **What it teaches:** (PT-BR/EN) Building butterflies for 3D games in an optimised way so you can have many of them; tagged Blender, Unity, Roblox, Godot. On-screen: a butterfly texture on a flat plane with edge-bending — a cheap alpha-textured plane approach rather than modelled/animated insects.
- **Key takeaways:** Fake ambient creatures with textured planes + vertex/edge motion for near-zero cost.
- **Useful for Claude Code:** Directly applicable to game-dev ambient life in Roblox/Unity/Godot/Blender pipelines. No gated keyword.

### 326. Claude Code 2.1.346: edit-undo and session fixes — @modmyclaude
- **Source:** https://www.instagram.com/reels/Dg1NWt7hQIL/
- **What it teaches:** "Today on Claude" (independent project, not Anthropic): Claude Code 2.1.346 (dated 11 Dec in the reel) reportedly stops Claude undoing your edits, keeps uncommitted work when you delete a background session, and fixes a "Prompt is too long" error after a large CLAUDE.md change.
- **Key takeaways:** Update Claude Code; two data-loss-adjacent fixes plus a CLAUDE.md-size edge case.
- **Useful for Claude Code:** Immediate, practical for daily use. No gated keyword.

### 327. PhoneBox again: Watchman/Bouncer widgets (PHONE) — @finn.marketer
- **Source:** https://www.instagram.com/reels/Dg1DXZeonDI/
- **What it teaches:** Short cross-reference to #15 (PhoneBox, Ersin Koç) and #243 (TELINHA): same free open-source old-phone companion (creator claim: 130+ widgets), framed as Watchman (live heat/memory/GPU on the phone), Bouncer (tap a frozen app to kill it), assistant (task-done pings + tap Allow/Deny for Claude Code permissions), night shift (desk clock). A commenter (ersinkoc) wrote "Oh my project", suggesting he is the author.
- **Useful for Claude Code:** Nothing new beyond #15/#243 except the widget naming; see those sections.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~02:44 -03). Keyword PHONE posted; caption demanded follow — followed only to unlock, thread (main + requests) checked repeatedly, still empty, no link. Unfollowed, verified not following. Thread kept for re-check.

### 328. api-anything: turn any website into an agent API — @charles.zhengg
- **Source:** https://www.instagram.com/reels/DeON0MOB5oi/
- **What it teaches:** An "api-anything" skill/repo (on screen: skills/api-anything with AGENTS.md/INSTALL.md) that turns any website into an API for your agents by reverse-engineering the site's network traffic: give the prompt to your agent, tell it which API to reverse-engineer, with browser access enabled first. Creator claims: converting browser actions to API calls cuts agent task time/cost ~50% (on-screen benchmark, median of 5: Google Flights 12.9s→8.4s for 1 date, 41.6s→21.1s for 5 dates), avoids paying for APIs (LinkedIn/Reddit named); repo via link in bio.
- **Key takeaways:** Capture-once/replay-as-API pattern for agent browser workflows.
- **Useful for Claude Code:** High for agent automation, with obvious terms-of-service/legality caution on LinkedIn/Reddit-style use. No gated keyword (link in bio, not chased).

### 329. ForgeGUI MCP for Roblox again — @azamizami1109
- **Source:** https://www.instagram.com/reels/Dg1TyNLNH-b/
- **What it teaches:** Short cross-reference to #23 (ForgeGUI MCP setup tutorial): Roblox development with Claude + ForgeGUI MCP — 3D models, animations and UI design, pitched as less time struggling with tools (creator claim); night/UFO Roblox scene shown. No install link or steps in the caption.
- **Useful for Claude Code:** A lead only; #23 has the actual setup. No gated keyword.

### 330. OpenGame (nexu-io): remixable 3D game templates for agents — @aiwithbibek
- **Source:** https://www.instagram.com/reels/DgX3pnmNxzX/
- **What it teaches:** Cross-reference to #291 (OpenGame prompt-to-game): this reel names the open-source repo — OpenGame plugs into Claude Code, Codex, DeepSeek, Gemini and others; remix a whole 3D game (physics included) from 25 templates, swapping characters/art/music without breaking the rules; automated logic checks, balance simulation and headless playtests; export single-file 9:16 playable ads. Caveats: only a few days old, bring your own agent and API keys; Three.js 3D; Node 22.18+. Repo: https://github.com/nexu-io/opengame — install: `npx skills add https://github.com/nexu-io/opengame/tree/skills --skill opengame`.
- **Key takeaways:** Template-remix + automated playtest/balance loop for agent-built games; maturity is the risk.
- **Useful for Claude Code:** Very high for game dev with Claude Code if it holds up. No gated keyword (links given openly).

### 331. Why Claude edits "feel AI": motion, sound, real UI — @withian.t
- **Source:** https://www.instagram.com/reels/DfLyXqDMoDR/
- **What it teaches:** Why Claude edits feel AI and fixes, motion graphics made with Claude, Codex and @paper.design: Claude doesn't understand motion design, so teach it motion principles; Claude synthesises sound effects so people know it's AI — give it a sound library so it picks better sound; Claude uses fake UI — connect it to OBS so it records the real interface. Motto: "Outsource execution, don't outsource creative direction."
- **Key takeaways:** Three concrete quality levers (motion principles, real SFX library, real UI capture) for agent-made video/UI work.
- **Useful for Claude Code:** High for Claude/Codex motion and demo-video work. No gated keyword.

### 332. Openverse + Earshot SFX stack again (SFX) — @markpyvo
- **Source:** https://www.instagram.com/reels/Dg1fRPeBxuA/
- **What it teaches:** Short cross-reference to #172 (Earshot, sfxwright, Openverse — same three-tool stack): Openverse (~5M free sounds Claude can search/download, creator claim), Earshot (auditions each sound, picks one or generates new), a placement tool (heard as "Real SFX", likely sfxwright) that watches the edit and places sounds at exact moments; a prompt chains them. See #172 for the Freesound/CC0 licensing caveats.
- **Useful for Claude Code:** Nothing new beyond #172.
- **Gated info:** NOT RECOVERED (email-gated, 2026-12-12 ~02:44 -03). Keyword SFX posted; bot follow-locked in message requests — followed only to unlock, clicked "Send Link", bot demanded an email; nothing submitted, abandoned, unfollowed and verified not following. Thread kept.

### 333. Magnitude again: MoE expert prefetching (cross-ref #300) — @kernel.cast
- **Source:** https://www.instagram.com/reels/Dg1ScC-MSay/
- **What it teaches:** Short cross-reference to #300 (Magnitude, magnitudedev/magnitude): open-source project for running huge AI models without an expensive high-memory GPU by using GPU + RAM + SSD together; this reel explains how Mixture-of-Experts models make it possible and how smart expert prefetching loads experts just in time. No repo link in caption; performance claims unverified.
- **Useful for Claude Code:** Local-AI experimentation; see #300 for the Claude Code connection. No gated keyword.

### 334. CLI-Anything again: Claude drives software with no connector (MCP) — @yanraupp
- **Source:** https://www.instagram.com/reels/DgWzSWcTgrq/
- **What it teaches:** Short cross-reference to #11 (CLI-Anything, HKUDS): same pitch — Claude Code can drive software that has no connector/MCP by generating a CLI for it. Nothing new captured beyond #11.
- **Gated info:** Keyword MCP, but comments are off on the reel, so it could not be posted; not recovered.

### 335. AI logo process, 28 brands/week claim (logo) — @itstundeanthony
- **Source:** https://www.instagram.com/reels/DewoEZSI3Ww/
- **What it teaches:** An AI-assisted logo/branding process; creator claims 28 brands/week and free tooling (claims, not verified).
- **Useful for Claude Code:** Branding workflow reference for game/product identity work.
- **Gated info:** NOT RECOVERED — email-gated. Keyword "logo" posted, bot "Yes" clicked, then it demanded an email; nothing submitted, per Pedro's email rule.

### 336. Claude Code agent-team setup, star-count claims (TEAM) — @kevin_buildswithai
- **Source:** https://www.instagram.com/reels/Dg1dA2HNt3A/
- **What it teaches:** A Claude Code agent-team setup; creator cites GitHub star figures 183,029 vs 157,596 (unverified claims).
- **Useful for Claude Code:** Agent-team configuration reference once the gated setup arrives.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~03:00 -03). Follow-locked — followed only to unlock, keyword TEAM posted, no DM yet, unfollowed and verified not following. Thread kept for re-check.

### 337. Opus 5.5 announcement: Fable 5.1-level claim, limits raised — @claudeai
- **Source:** https://www.instagram.com/reels/DdmKrDHOf8X/
- **What it teaches:** Official @claudeai announcement of Opus 5.5, claimed Fable 5.1-level capability, with usage limits raised; link anthropic.com/claude-opus-5-5. Claims are Anthropic's own announcement, not independently verified here.
- **Useful for Claude Code:** Model/limit changes directly affect daily Claude Code use. No gated keyword.

### 338. Black Seeker: shonen combat game demo — @benzsounddes
- **Source:** https://www.instagram.com/reels/Dg1SqOaBAsR/
- **What it teaches:** "Black Seeker", a shonen-style combat game; playable demo at https://lightfos.itch.io/black-seeker-combat-demo.
- **Useful for Claude Code:** Combat-game reference/demo to study for game-dev feel and scope. No gated keyword.

### 339. Official Roblox Studio MCP for Claude Code (ROBLOX) — @bitnerd.ia
- **Source:** https://www.instagram.com/reels/Dg03A2Tg_Ki/
- **What it teaches:** (PT-BR) Roblox's official Studio MCP server for Claude Code (creator claim: 30 tools) — contrast with the third-party ForgeGUI MCP in #23/#329. Setup: Assistant > Manage MCP Servers > enable Studio as MCP server, quick-connect Claude Code, restart. Source docs: create.roblox.com/docs/pt-br/studio/mcp.
- **Key takeaways:** Prefer the official Studio MCP over third-party bridges for Roblox work.
- **Useful for Claude Code:** Directly applicable to Pedro's Roblox development.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03). Keyword ROBLOX; @bitnerd.ia sent the official docs link https://create.roblox.com/docs/pt-br/studio/mcp (Roblox Studio MCP).

### 340. "Nobody is reading anything" — @theprimeagen
- **Source:** https://www.instagram.com/reels/DeZgXqflYly/
- **What it teaches:** Dev-culture commentary from ThePrimeagen: nobody is reading anything (docs/code) any more.
- **Useful for Claude Code:** Context on how developers actually consume output — keep summaries scannable. No gated keyword.

### 341. OpenSet LLM claims: compressed 27B, no GPU (OPEN) — @nick_saraev
- **Source:** https://www.instagram.com/reels/Dg1eh9gBpLU/
- **What it teaches:** "OpenSet" local LLM claims: a compressed 27B model running with no GPU on an 8-core PC, ~4x faster (creator claims), Docker/install route, OpenAI-compatible API.
- **Useful for Claude Code:** Local-model option worth evaluating if the claims hold.
- **Gated info:** Keyword OPEN posted; follow-locked — followed only to unlock, clicked "I follow you", retrieved https://go.nicksaraev.com/github-openset-llm (corrected 2026-12-12 ~03:05 -03 from the thread itself before deletion; an earlier lot summary had recorded different links). Unfollowed, verified not following.

### 342. ChatGPT water use: OpenAI's figures (WATER) — @stridejosh.ai
- **Source:** https://www.instagram.com/reels/Dg1V9X_K2OO/
- **What it teaches:** OpenAI's reported water figures per ChatGPT prompt: 0.002 mL data-centre water, ~0.91 mL including electricity generation; training excluded.
- **Useful for Claude Code:** Reference numbers for AI-environment discussions.
- **Gated info:** Followed only to unlock, keyword WATER posted, full report retrieved in DM: breakdown guide https://drive.google.com/file/d/19ppKR8jk-pyYbrBPIAFaCMbkCJmStHPB/view?usp=sharing and OpenAI report https://openai.com/index/how-much-water-and-electricity-does-ai-use/. Unfollowed, verified not following.

### 343. Pixel-art game that is actually 3D: 640px render upscaled — @playundershine
- **Source:** https://www.instagram.com/reels/Dfrnzb0sv9l/
- **What it teaches:** A pixel-art-look game built in 3D: render at 640px and upscale, with edge re-pixelation causing the characteristic flicker.
- **Key takeaways:** Low internal render resolution + upscale is the cheap route to an authentic pixel look from 3D scenes; watch edge flicker.
- **Useful for Claude Code:** Directly applicable rendering technique for game dev. No gated keyword.

### 344. DeskBuddy: Python desktop companion with artificial neurons — @reagan.div
- **Source:** https://www.instagram.com/reels/Dg0vA4uTz1p/ ; also https://www.instagram.com/reel/DfIUu9Uu9uR/ (same project, enriched 2026-12-12)
- **What it teaches:** DeskBuddy / BUDDY.exe, an experimental Python desktop companion built on a spiking neural network (SNN), explicitly not an LLM: 266 LIF neurons, 7,063 synapses, STDP synaptic plasticity. It observes computer activity (inputs shown: motion, typing, novelty, silence, work, play, sound, social, web, fatigue, boredom, sleepy, poke, stroke, surprise) and reacts (startle, watch, wander, cheer, settle, drowsy). Reinforcement learning via an artificial-dopamine reward signal (e.g. stroking it counts as reward and modifies connection strengths); emotional states and personality parameters drift over time, so each instance diverges. GitHub release promised but delayed (code ~70%, docs ~30% on screen).
- **Useful for Claude Code:** Small Python agent/companion pattern where behaviour emerges from a tiny SNN + reinforcement instead of an LLM — a reference for lightweight adaptive desktop-pet / ambient-agent design. No gated keyword.

### 345. Couch TV: free open-source TV app (COUCH) — @joshuaseage
- **Source:** https://www.instagram.com/reels/DfoWhesE3qk/
- **What it teaches:** Couch TV, a free open-source TV app (creator claim).
- **Gated info:** Followed only to unlock, keyword COUCH posted, retrieved https://couchtv.joshuaseage.com (corrected 2026-12-12 ~03:05 -03 from the thread itself before deletion). Unfollowed, verified not following.

### 346. CRAFT gated resource, email-gated — @nateherkai
- **Source:** https://www.instagram.com/reels/DgDaC_BjwGM/
- **What it teaches:** A Claude web-design setup (detail confirmed from the thread at deletion check, 2026-12-12 ~03:05 -03).
- **Gated info:** NOT RECOVERED — email-gated. Keyword CRAFT posted, bot "Yes" clicked, then it demanded an email; nothing submitted, per Pedro's email rule.

### 347. xQc vibe-coding Roblox with Claude: prompt-quality lesson — @level5esper
- **Source:** https://www.instagram.com/reels/Dg1A4hDhVuI/
- **What it teaches:** Streamer xQc vibe-coding a Roblox game with Claude; the lesson drawn is prompt quality driving output quality.
- **Useful for Claude Code:** Roblox + Claude workflow reference; prompt specificity matters. No gated keyword.

### 348. librosa exact beat detection for beat-synced cuts (GO) — @itsreggiejr_
- **Source:** https://www.instagram.com/reels/Dgxbav4JU71/
- **What it teaches:** Using librosa for exact beat detection so video cuts land precisely on the beat.
- **Useful for Claude Code:** Audio-analysis technique for edit/video pipelines.
- **Gated info:** Keyword GO posted; no DM yet (2026-12-12 ~03:00 -03). Thread kept for re-check.

### 349. /doomscroll: Claude scrolls your feed for you (FEED) — @eu.guilhermehorcades
- **Source:** https://www.instagram.com/reels/Dgz_7-ChvI-/
- **What it teaches:** (PT-BR) A /doomscroll skill where Claude scrolls the feed and picks what's worth seeing; creator claims 323 posts in 9 minutes, 8 chosen, $0.05 cost.
- **Useful for Claude Code:** Feed-triage skill pattern, similar in spirit to this sweep.
- **Gated info:** Keyword FEED posted; follow-locked — followed only to unlock, replied "Sigo sim", retrieved https://prompts.claudemembers.com.br/feed/ (corrected 2026-12-12 ~03:05 -03 from the thread itself before deletion; a free account on the Treg platform is required). Unfollowed, verified not following.

### 350. Official Claude Code Setup plugin claim (PLUGIN) — @nick_saraev
- **Source:** https://www.instagram.com/reels/DaagbUMP8Tg/
- **What it teaches:** Claim of an official Claude Code Setup plugin that scans your codebase and recommends hooks, skills, subagents and MCP servers.
- **Useful for Claude Code:** If real, a first-run setup audit for any repo.
- **Gated info:** Keyword PLUGIN posted; retrieved https://go.nicksaraev.com/claude-code-setup-plugin and https://go.nicksaraev.com/claude-code-setup-plugin-github (corrected 2026-12-12 ~03:05 -03 from the thread itself before deletion). Follow/unfollow verified.

### 351. Agent Reach again, generic guide payload (agent) — @itstundeanthony
- **Source:** https://www.instagram.com/reels/De9oszIIQ4V/
- **What it teaches:** Short cross-reference: Agent Reach is already covered in #42, #71, #155 and #294; nothing new about the tool itself.
- **Gated info:** Keyword "agent" posted, "Send it to me" clicked, follow-locked — followed only to unlock, clicked "Done I followed", retrieved a generic "Fact or Hype" PDF guide: https://assets.zyrosite.com/Ac6L0mB8M9hG8oGp/fact-or-hype-pdf-guide-dc2Qb6TjZg9y0Y6w.pdf. Unfollowed, verified not following.

### 352. 9 ways a vibe-coded app breaks / polish checklist (POLISH) — @lincolndevine
- **Source:** https://www.instagram.com/reels/DgXlqFrBbbG/
- **What it teaches:** Nine ways a vibe-coded app breaks, framed as a polish checklist before shipping.
- **Useful for Claude Code:** Pre-ship hardening checklist for AI-built apps.
- **Gated info:** NOT RECOVERED — email-gated. Followed only to unlock, keyword POLISH posted, "Following" clicked, then it demanded an email; nothing submitted. Unfollowed, verified not following.

### 353. Claude pet artist: photo to desktop-pet sprite strip (PURR) — @nocodealex
- **Source:** https://www.instagram.com/reels/Dgz5vDQhUIc/
- **What it teaches:** A Claude "pet artist" that turns a photo into a sprite strip with frame numbers, producing a desktop pet for Mac/Windows/Linux; free/open-source claim, with a pixel-art quality catch.
- **Useful for Claude Code:** Sprite-generation pipeline idea for games/desktop toys.
- **Gated info:** Followed only to unlock, keyword PURR posted, no DM yet (2026-12-12 ~03:00 -03), unfollowed and verified not following. Thread kept for re-check (same @nocodealex thread as GEMINI #220 / TITAN).

### 354. Free 77-chapter game-dev manual for AI (GAME) — @ctrlzife
- **Source:** https://www.instagram.com/reels/DfdAMRISFvs/
- **What it teaches:** A free game-dev manual written for AI agents (creator claim: 77 chapters), covering Godot/Unity/Unreal/Cocos/Phaser, MIT-licensed (corrected detail from the thread, 2026-12-12 ~03:05 -03).
- **Useful for Claude Code:** Point Claude at the manual as structured game-dev context per engine.
- **Gated info:** Keyword GAME posted; retrieved in hidden message requests (corrected links from the thread itself before deletion, 2026-12-12 ~03:05 -03): https://github.com/gamedev-skills/awesome-gamedev-agent-skills and https://github.com/ctrlzife/gamedev-skills-manual; install via `npx skills add gamedev-skills/awesome-gamedev-agent-skills`.

### 355. Claude as boss, local Qwen3/Haiku as employee (ANIMATE) — @okaashish
- **Source:** https://www.instagram.com/reel/DfuNtfIv3DH/
- **What it teaches:** Claude as the 'boss' delegating code generation to a local Qwen3/Haiku 'employee' model to cut token spend (creator claim).
- **Useful for Claude Code:** Cost-routing pattern: frontier model plans/reviews, cheap local model writes bulk code.
- **Gated info:** Keyword ANIMATE posted; follow-to-unlock, retrieved https://aashishpahwa.com/bio/guides/claude-boss-local-model-code ; unfollowed. Thread also held a WhatsApp channel link (daily AI tips): https://whatsapp.com/channel/0029Vb7KyCPDzgTJtKYgZs2Z (recorded 2026-12-12 ~03:28 -03, not joined).

### 356. 6 Claude Code animation skills, Reels without footage (titanic) — @artem.novitckii
- **Source:** https://www.instagram.com/reel/DgiIYlzAJ4d/
- **What it teaches:** Six Claude Code animation skills for making Reels without footage, demoed as a Titanic map/breakdown.
- **Useful for Claude Code:** Code-driven short-video animation skills; compare #126/#157/#168.
- **Gated info:** Keyword titanic posted; follow-to-unlock, retrieved https://novitckii.com/resources/animation-skills/ (repo artemnovitckii/claude-animation-skills); unfollowed. Second button 'the other 4' leads to https://novitckii.com/resources/animation-styles/ (5 more animation skills: /low-poly, /minecraft, /zach-3d-films, /kurzgesagt, /dan-koe; install: git clone https://github.com/artemnovitckii/claude-animation-skills, or /plugin marketplace add artemnovitckii/claude-animation-skills then /plugin install animation-skills@animation-skills) — recorded 2026-12-12 ~03:28 -03.

### 357. Godot multiplayer game built with Claude — @snagsters
- **Source:** https://www.instagram.com/reel/Dg0lFWNonXh/
- **What it teaches:** A Godot multiplayer game built with Claude.
- **Useful for Claude Code:** Godot + multiplayer reference build for Pedro's game work. No gated keyword.

### 358. Self-hosted apps replacing subscriptions (APPS) — @shanecodes
- **Source:** https://www.instagram.com/reel/Dg1BSDJxDnC/
- **What it teaches:** Self-hosted apps as replacements for paid subscriptions.
- **Useful for Claude Code:** Self-hosting shortlist to evaluate.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03; corrected list verified on thread re-check ~03:50 -03, superseding an earlier inconsistent capture). Keyword APPS; follow-gated — followed @shanecodes.mp4, clicked "I'm following", unfollowed (verified). Seven free open-source self-hosted alternatives: PocketBase https://pocketbase.io (backend in one file), Better Auth (login), Umami (analytics), Coolify (self-hosting), GlitchTip (error tracking, Sentry alt), Penpot (design, Figma alt), Documenso (e-signatures, DocuSign alt).

### 359. Vibe-coded Mario-style game (Mario) — @patsunrick
- **Source:** https://www.instagram.com/reel/DftqGuBu6Zz/
- **What it teaches:** A vibe-coded Mario-style platformer game.
- **Useful for Claude Code:** Platformer vibe-coding reference.
- **Gated info:** Keyword Mario posted; thread empty, no reply yet (2026-12-12 ~03:24 -03). Thread kept for re-check.

### 360. Agent debugging skill (debug) — @youraveragetechbro
- **Source:** https://www.instagram.com/reel/DgaT6nDxSn-/
- **What it teaches:** A debugging skill for coding agents (Thomas Kim).
- **Useful for Claude Code:** Structured agent-debugging workflow to try.
- **Gated info:** Keyword debug posted; retrieved https://github.com/YourAverageTechBro/agent-debugging-skill

### 361. ZAYA / Zyphra model guide (ZAYA) — @ai.uprise
- **Source:** https://www.instagram.com/reel/Dg1Mvn4pqkp/
- **What it teaches:** Guide to the ZAYA/Zyphra model; benchmark figures are creator claims, unverified.
- **Useful for Claude Code:** Another model option to be aware of; verify benchmarks independently.
- **Gated info:** Keyword ZAYA posted; retrieved https://aiwaverider.com/posts/2aaa67b5-ee20-4471-805e-d92b9ada692e

### 362. Roblox development showcase — @schirostudio
- **Source:** https://www.instagram.com/reel/DeRUFhGsS8W/
- **What it teaches:** Roblox development showcase.
- **Useful for Claude Code:** Roblox build reference; see official Studio MCP #339. No gated keyword.

### 363. RTK / Graphify / UI UX Pro Max token-saving tools (RTK) — @jackroberts___
- **Source:** https://www.instagram.com/reel/DgVGytXJ-8N/
- **What it teaches:** Short cross-reference: RTK plus Graphify (see #108 — tested, verdict skip; also #294) and UI UX Pro Max (see #71/#223) pitched as token-saving tools (creator claims). RTK itself is the new name here.
- **Useful for Claude Code:** RTK is the only potentially new item; Graphify caution from #108 stands.
- **Gated info:** Keyword RTK posted; follow-to-unlock, unfollowed (verified); guide button was a broken Manychat redirect — no usable link recovered.

### 364. Vibe-coding a game — @theonlinelea
- **Source:** https://www.instagram.com/reel/Dg0NicFx6J3/
- **What it teaches:** Vibe-coding a game end to end.
- **Useful for Claude Code:** Game vibe-coding workflow reference. No gated keyword.

### 365. ZERO REALM game development — @zerobookai
- **Source:** https://www.instagram.com/reel/Dg1VSGbhawN/
- **What it teaches:** Development of the game ZERO REALM.
- **Useful for Claude Code:** Indie game-dev build reference. No gated keyword.

### 366. 5 Claude skills list (SKILLS) — @casadoclaude.ia
- **Source:** https://www.instagram.com/reel/DfVBpCZDHxR/
- **What it teaches:** A list of five Claude skills (names not captured; list gated).
- **Useful for Claude Code:** Pending the actual list; likely overlaps #71/#294.
- **Gated info:** Keyword SKILLS posted; follow-to-unlock, unfollowed; 'Acessar Agora' button was a broken Manychat redirect — no usable link recovered.

### 367. Opus 5.5 motion graphics, GTA 6 example (MOTION) — @santi.siciliano
- **Source:** https://www.instagram.com/reel/DgEKFEgh0sN/
- **What it teaches:** Short cross-reference: Claude Opus 5.5 generating motion graphics, framed with a GTA 6 example and on-screen "$3,790,000,000 / 15,000 years" figures (creator claim/framing). Motion-graphics-with-Claude is already covered (e.g. #79, #356); the new bit is the gated tutorial video.
- **Useful for Claude Code:** Tutorial link below if Pedro wants the motion workflow.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03). Keyword MOTION; retrieved https://youtu.be/RXviuqnoVqI

### 368. Anthropic Claude Corps programme (JOB) — @ai.with.raiyan
- **Source:** https://www.instagram.com/reel/Dg0rsVHvps0/
- **What it teaches:** Anthropic's Claude Corps, pitched as $85,000 over 12 months (creator claim). Caption source: anthropic.com/claude-corps.
- **Useful for Claude Code:** Career/programme lead for Pedro; verify terms on Anthropic's page, not the reel.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03). Keyword JOB; follow-gated — followed, clicked "I'm following", retrieved https://www.anthropic.com/claude-corps , unfollowed (verified).

### 369. Claude + FreeLLMAPI token claims (billion) — @itsleogrundstrom
- **Source:** https://www.instagram.com/reel/Dg1hLEDBWyr/
- **What it teaches:** FreeLLMAPI as a free-token route for Claude; creator claims ~10.1B tokens, 87 providers, 1,313 endpoints, 736 models (creator claims, not verified). Cf. free-proxy caution in #241.
- **Useful for Claude Code:** Only as a claim to evaluate cautiously; terms/safety unverified.
- **Gated info:** NOT RECOVERED (email-gated, 2026-12-12 ~03:44 -03). Keyword billion commented; bot demanded email — nothing submitted, no follow.

### 370. Claude security skills: Claude Red, Security Audit, RAPTOR (SECURE) — @oliverknzght
- **Source:** https://www.instagram.com/reel/Dg1m74-CSZ9/
- **What it teaches:** Three security skills for Claude: Claude Red, Security Audit and RAPTOR. Cf. Cloudflare security-audit skill named in #314.
- **Useful for Claude Code:** Security-review tooling shortlist; start with Anthropic's official review action below.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03; corrected version verified on thread re-check ~03:50 -03, superseding an earlier inconsistent capture). Keyword SECURE; clicked "Yes please". Three skills: 1) Claude-Red — 50+ offensive security skills, github.com/SnailSploit/Claude-Red; 2) Security Audit — Cloudflare's official skill, github.com/cloudflare/security-audit-skill (cf. #314); 3) RAPTOR — autonomous security research, github.com/gadievron/raptor. Setup prompt from the bot: clone the three repos into .claude/skills, then list every skill now available. Walkthrough: https://oliverknzght.com/free

### 371. Claude cartoon skill with Three.js + Remotion (CARTOON) — @aiwithjosue
- **Source:** https://www.instagram.com/reel/DgLEXDtKYN1/
- **What it teaches:** A Claude skill combining Three.js and Remotion to produce cartoons — a new workflow angle on Three.js (already covered as a library) plus Remotion (named in an earlier 3D-repo list).
- **Useful for Claude Code:** Code-rendered cartoon pipeline to evaluate for game/video work.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03, link verified ~03:48 -03). Keyword CARTOON; follow-gated — followed, clicked "I followed", unfollowed (verified). Skill: https://aiwithjosue.com/cartoon — turns any character into a 3D cartoon with three.js + Remotion, animates in ~15 minutes (creator claim); can be added to a website/app.

### 372. Godot game Ashen Spire, Blockbench assets, Mel tool (MEL) — @open_mel
- **Source:** https://www.instagram.com/reel/Dg1cvCkqdKG/
- **What it teaches:** Indie Godot game "Ashen Spire" with assets made in Blockbench and a tool called Mel.
- **Useful for Claude Code:** Godot + Blockbench asset pipeline example; Mel details gated.
- **Gated info:** NOT RECOVERED YET (2026-12-12 ~03:44 -03). Keyword MEL commented; thread (incl. requests) checked — no reply yet. Thread kept.

### 373. 20 motion repos list (STUDIO) — @skipthesub
- **Source:** https://www.instagram.com/reel/Dfzd8TCsJaV/
- **What it teaches:** Short cross-reference: 20 motion repos; creator star claims incl. HyperFrames 84.9K, GSAP 18.5K, Blender MCP 34.6K, Impeccable 111K (creator claims). HyperFrames/Blender MCP/Impeccable already covered (#71, #130); new names: Matter.js, Rapier (also in a browser-game stack section), Video Shotcraft (ranked in #130's video-skill list).
- **Useful for Claude Code:** Matter.js/Rapier for browser-game physics; skip re-evaluating the covered names.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03; list as read on final thread re-check ~03:51 -03 — captures of this thread were inconsistent across re-checks, so treat exact repo variants with caution; thread KEPT, not deleted). Keyword STUDIO; follow-gated — followed, clicked Done, unfollowed (verified). The 20: HyperFrames heygen-com/hyperframes, GSAP greensock/GSAP, Blender MCP ahujasid/blender-mcp, Video Shotcraft Vincentwei1021/video-shotcraft, Remotion skills remotion.dev/docs/ai/claude-code, three.js mrdoob/three.js, react-three-fiber pmndrs/react-three-fiber, Theatre.js theatre-js/theatre, Anime.js juliangarnier/anime, Motion Canvas motion-canvas/motion-canvas, Manim ManimCommunity/manim, Lottie airbnb/lottie-web, Motion motiondivision/motion, Matter.js liabru/matter-js, Rapier dimforge/rapier, tsParticles tsparticles/tsparticles, p5.js processing/p5.js, FFmpeg FFmpeg/FFmpeg, Impeccable pbakaus/impeccable, Anthropic skills anthropics/skills. Toolkit: https://skipthesub.com (500+ tools, creator claim). Update 2026-12-12 ~04:08 -03: thread re-captured once more and now consistent — variants greensock/gsap-skills and ahujasid/mcp-for-blender (not greensock/GSAP / ahujasid/blender-mcp), Remotion as remotion-dev/skills; the same 15-repo subset appears in @quantacortex caption (DgaZQZdqdvj, topic-duplicate, skipped). Thread now finished, pending deletion after recording verification.

### 374. HyperFrames reverse-engineering a video (HF37) — @pedrohtmallet
- **Source:** https://www.instagram.com/reel/DfXTaD3xNDJ/
- **What it teaches:** Short cross-reference: using HyperFrames (already #71/#130/#221) to reverse-engineer an existing video; update command shown: `npx hyperframes skills update`; creator claims 75K stock images (creator claim).
- **Useful for Claude Code:** The reverse-engineer-a-video workflow + skills-update command are the new bits.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03). Keyword HF37; retrieved https://pedrohtmallet.com/hf37

### 375. Kenshi solo-dev story — @alen.abrahamyan_dev
- **Source:** https://www.instagram.com/reel/Dg1Lpy4lIbn/
- **What it teaches:** The solo-development story behind Kenshi, as game-development inspiration/persistence case study.
- **Useful for Claude Code:** Motivation/reference for long solo indie projects; no tooling.
- **Gated info:** None — no gated keyword.

### 376. Blender + Claude art-direction experiment (BLENDER) — @dreamcitizens
- **Source:** https://www.instagram.com/reel/Dg1nL-5RyJO/
- **What it teaches:** Using Claude for art direction inside a Blender workflow (experiment/showcase; Blender MCP itself already covered).
- **Useful for Claude Code:** Art-direction prompting angle for Blender work; details gated.
- **Gated info:** NOT RECOVERED YET (2026-12-12 ~03:44 -03). Keyword BLENDER commented; thread (incl. requests) checked — no reply yet. Thread kept.

### 377. Top Claude skills by stars (SKILLS) — @brochbuilds
- **Source:** https://www.instagram.com/reel/DgfuRVgAbt-/
- **What it teaches:** Short cross-reference: top Claude skills list, mostly already covered (#71, #294, #366). Creator star claims: Matt Pocock skills 334,696, Superpowers 329,001, Karpathy 236,673, Anthropic 201,881, Ponytail 200,715, UI UX Pro Max 155,497, Graphify 154,557, Caveman 123,486, Taste 122,587 (creator claims). Superpowers is the new name.
- **Useful for Claude Code:** Check Superpowers only; skip re-evaluating the rest.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03, link verified ~03:48 -03). Keyword SKILLS; follow-gated — followed, replied "ready", unfollowed (verified). Skills database: https://brochbuilds.com/skills

### 378. GitReverse + GitDiagram GitHub tricks (GITHUB) — @eucastroleo
- **Source:** https://www.instagram.com/reel/Df15sKMBR47/
- **What it teaches:** Short cross-reference to #179 (gitdiagram/gitingest URL tricks). New here: GitReverse (gitreverse.com) alongside GitDiagram (github.com/ahmedkhaleel2004/gitdiagram); creator claims 1M+ users (creator claim).
- **Useful for Claude Code:** GitReverse is the only new tool to check; GitDiagram already covered in #179.
- **Gated info:** RECOVERED (2026-12-12 ~04:08 -03). Keyword GITHUB; follow-gated — followed @eucastroleo, tapped "JÁ SEGUI", delivered explanation with an "Acessar" ig.me redirect link, unfollowed (verified). Thread finished, pending deletion after recording verification.

### 379. Starnet AI agents ad (AGENT) — @agenttacticshq
- **Source:** https://www.instagram.com/reel/Dg1PG-Pva51/
- **What it teaches:** Paid ad (#ad) for Starnet AI agents; creator claims agents making $300/day (creator claim, unverified), on-screen game/dungeon build demo.
- **Useful for Claude Code:** Low — an ad with an earnings claim; note only that agent-built dungeon/game demos are being marketed this way.
- **Gated info:** Keyword AGENT commented 2026-12-12 ~04:08 -03; thread still empty, not recovered yet. Thread kept.

### 380. Doom-style hand-tracking FX in VS Code (GitHub) — @theunscratchedstories
- **Source:** https://www.instagram.com/reel/Dg1ao6xs-VD/
- **What it teaches:** Hand-tracking visual effects in a Doom style, coded in VS Code (doom_fx/hand_fx.py + requirements.txt on screen) — camera hand landmarks driving game-like FX.
- **Key takeaways:** A small Python hand-tracking project is a good template for gesture-controlled game prototypes.
- **Useful for Claude Code:** Repo to clone and extend for hand/gesture input experiments.
- **Gated info:** RECOVERED (2026-12-12 ~04:08 -03). Keyword GitHub; follow-gated — followed, tapped "i'm following <3", delivered github.com/Anusha3002/doomfx, unfollowed (verified). Thread finished, pending deletion after recording verification.

### 381. Sellbird lead agent, repo named (LEADS) — @mariyalogy
- **Source:** https://www.instagram.com/reel/Dg1ZWVDuOM6/
- **What it teaches:** Short cross-reference to #59 (Sellbird Claude agent that finds customers). New detail: repo github.com/ethanplusai/sellbird named in caption.
- **Useful for Claude Code:** The repo link is the actionable bit; concept already in #59.
- **Gated info:** Keyword LEADS commented 2026-12-12 ~04:08 -03; caption warns to follow first so the DM lands — did not pre-follow; thread still empty, not recovered yet. Thread kept.

### 382. 320 Claude skills ranked, Taste Skill No.10 (SKILLS) — @brochbuilds
- **Source:** https://www.instagram.com/reel/DeumR-AE7Xy/
- **What it teaches:** Short cross-reference to #377 (same creator's top-skills-by-stars list). This reel ranks 320 Claude skills; on-screen No.10 is Taste Skill (Leonxlnx/taste-skill, creator claim 99.8k), framed as pushing AI away from generic UI (see also Taste in #223's kit).
- **Useful for Claude Code:** Nothing new to install beyond #377/#223; ranking context only.
- **Gated info:** Keyword SKILLS commented 2026-12-12 ~04:08 -03; thread empty, not recovered yet. Thread kept.

### 383. Claude + GitHub 3 free repos to extend limits (tokens) — @itsleogrundstrom
- **Source:** https://www.instagram.com/reel/DgzemIJBLxb/
- **What it teaches:** Short cross-reference: "3 free repos" to extend Claude usage limits; on-screen Caveman repo by JuliusBrussee (already covered in #155 and #377). The other repos were not named on screen.
- **Useful for Claude Code:** Caveman already known; the rest of the list was not recovered.
- **Gated info:** NOT RECOVERED (email-gated, 2026-12-12 ~04:08 -03). Keyword tokens; bot asked "and your email so I can send it over?" — nothing submitted, per Pedro's email rule. Thread kept/abandoned.

### 384. Warp software factory / agent terminal (warp) — @youraveragetechbro
- **Source:** https://www.instagram.com/reel/Df2gBEZTYvJ/
- **What it teaches:** Paid partnership for Warp, pitched as a "software factory" / agent terminal for running coding agents.
- **Useful for Claude Code:** Candidate terminal/agent-orchestration tool to evaluate against the current setup.
- **Gated info:** RECOVERED (2026-12-12 ~04:08 -03). Keyword warp; clicked "Send me the link", delivered warp.dev/youraveragetechbro. No follow needed. Thread finished, pending deletion after recording verification.

### 385. Claude personal trainer with MediaPipe rep counting (REPS) — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/DgzdyX_iJM_/
- **What it teaches:** Claude as a personal trainer using MediaPipe pose tracking to count reps from video; setup guide says to drop in a lift.mp4 and similar clips.
- **Key takeaways:** MediaPipe pose landmarks + an LLM layer is a reusable pattern for form/rep analysis — and for game motion input.
- **Useful for Claude Code:** The retrieved setup guide is the implementation reference.
- **Gated info:** RECOVERED (2026-12-12 ~04:08 -03). Keyword REPS; follow-gated — followed, tapped "I am following", delivered "Free Setup Guide" PDF: https://drive.google.com/file/d/1o_5eDw05JGBflPGKevE5_nyRP68fs0gn/view?usp=sharing, unfollowed (verified). Thread finished, pending deletion after recording verification.

### 386. Claude & Gemini voxel game scenes skill, Fear Pick (skill) — @velaunivisuals
- **Source:** https://www.instagram.com/reel/DgN671poj5g/
- **What it teaches:** A skill for generating voxel game scenes with Claude & Gemini ("Fear Pick" skill).
- **Useful for Claude Code:** Voxel scene generation is directly relevant to game prototyping; skill page below.
- **Gated info:** RECOVERED (2026-12-12 ~04:08 -03). Keyword skill; delivered velauni.com/fearpick/ and discord.gg/R7r6BYAgj. No follow needed. Thread finished, pending deletion after recording verification.

### 387. Claude Code as a multi-agent "office" (PT) — @paulorievrs
- **Source:** https://www.instagram.com/reel/Dg091mQhQRe/
- **What it teaches:** Portuguese reel turning Claude Code into a multi-agent "office" of agents with roles (compare the studio-role structure in earlier sections, e.g. #189's local multi-agent builder).
- **Useful for Claude Code:** Another role-based agent-office framing to mine for subagent/team setup ideas.
- **Gated info:** No gated keyword seen.

### 388. AI hand-tracking drone control demo — @patsunrick
- **Source:** https://www.instagram.com/reel/DfubobCR0zT/
- **What it teaches:** Demo of controlling a drone with AI/hand tracking gestures.
- **Useful for Claude Code:** Gesture-control reference alongside #380's hand-tracking FX; no repo named.
- **Gated info:** No gated keyword seen.

### 389. 5 Claude Code plugins, Spanish (SKILLS) — @santi.siciliano
- **Source:** https://www.instagram.com/reel/Dg1M0v6hUIY/
- **What it teaches:** "Nunca uses Claude Code sin estos 5 plugins" — five Claude Code plugins; the list itself is gated and was not recovered yet, so overlap with earlier plugin lists (e.g. #294, #366) is unknown.
- **Useful for Claude Code:** Pending the gated list; check for new names once it arrives.
- **Gated info:** Keyword SKILLS commented 2026-12-12 ~04:08 -03; thread empty (message request), not recovered yet. Thread kept.

### 390. Rockstar RAGE engine, one engine many versions — @jessetechgeeke
- **Source:** https://www.instagram.com/reel/Dg1qi8NhkTS/
- **What it teaches:** Game-dev history: Rockstar's RAGE engine evolving across versions from GTA IV onward ("ONE ENGINE MANY VERSIONS").
- **Useful for Claude Code:** Background on long-lived engine architecture; no tool/repo to install.
- **Gated info:** No gated keyword seen.

### 391. claude-wrapped usage wrap-up tool — @pipuniversity
- **Source:** https://www.instagram.com/reel/Dg06qrYBh1X/
- **What it teaches:** claude-wrapped, a repo/tool named in the caption that produces a Claude Code usage wrap-up (Spotify-Wrapped style).
- **Useful for Claude Code:** Fun usage-stats tool; check the repo by name before installing.
- **Gated info:** No gated keyword seen.

### 392. Seelen-UI visual software tools (VISUAL) — @qint.space
- **Source:** https://www.instagram.com/reel/Dg0Corbh7Vy/
- **What it teaches:** Visual software tools showcase; on-screen eythaann/Seelen-UI (AGPL-3.0, creator claim 18.9k stars), a desktop UI customisation tool.
- **Useful for Claude Code:** Seelen-UI is the named repo to check for desktop-UI ideas; rest of the list is gated.
- **Gated info:** Keyword VISUAL commented 2026-12-12 ~04:08 -03; thread empty, not recovered yet. Thread kept.

### 393. YouTube agent skill pack for Claude Code (YOUTUBE) — @contentlab.cc
- **Source:** https://www.instagram.com/reel/DgFKz76yf7L/
- **What it teaches:** "Claude Code + YouTube = unfair advantage": 11 Claude skills in the youtube-agent-skill repo (on-screen /yt-script, /yt-package, /yt-edit, /yt-comment, /yt-seo, /yt-chapters, /yt-audit; Jakeschincariol/youtube-agent-skill, creator claim 6.4k stars, MIT). Install shown: `/plugin marketplace add Jakeschincariol/youtube-agent-skill` then `/plugin install youtube-agent`.
- **Useful for Claude Code:** Ready-made plugin-pack pattern for a YouTube workflow; evaluate the repo before installing.
- **Gated info:** RECOVERED (2026-12-12 ~04:27 -03). Keyword YOUTUBE; delivered github.com/Jakeschincariol/youtube-agent-skill (full 11-skill pack), no follow needed. Thread finished, pending deletion after recording verification.

### 394. Claude watches tutorials, writes SKILL.md (FREE) — @benkimball.ai
- **Source:** https://www.instagram.com/reel/Dgt3Ed8tHuN/
- **What it teaches:** Short cross-reference to #324 (Claude Watch): paste a YouTube tutorial and Claude downloads/transcribes/screenshots key frames and writes a reusable SKILL.md (Concepts/Steps/Examples/Rules). This reel names a free GitHub repo "video-to-skill" on screen — a different implementation from #324.
- **Useful for Claude Code:** Compare video-to-skill with Claude Watch (#324) before adopting either.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~04:27 -03). Keyword FREE commented; bot is follow-gated but Instagram rate-limited the follow attempt ("Couldn't follow account — We restrict certain activity to protect our community"); verified not following. Thread kept for re-check.

### 395. A skill that finds skills (Skills) — @cregrow_
- **Source:** https://www.instagram.com/reel/Dg1dALRSY3N/
- **What it teaches:** "A SKILL THAT FINDS SKILLS": a skill-discovery skill that hunts a claimed 700,000 skills (238 found shown: video edit, email writer, web builder, data viz, docs). Creator claims, not verified.
- **Useful for Claude Code:** Skill discovery at scale; check what index it searches and how it ranks before trusting results.
- **Gated info:** Keyword Skills commented 2026-12-12 ~04:27 -03; thread empty, not recovered yet. Thread kept.

### 396. NectarLink: context link between coding agents (CONECTA) — @minerando.ia
- **Source:** https://www.instagram.com/reel/DgplwHWR1Nq/
- **What it teaches:** (PT-BR) NectarLink, a claimed 2.2 MB Windows app acting as a "USB-C" link between Claude, Codex, Gemini and Copilot for sharing context between agents, local/LAN, no cloud.
- **Useful for Claude Code:** Cross-agent context sharing without cloud sync; the gated delivery mismatched (see below), so no verified repo link was retrieved.
- **Gated info:** INCONSISTENT CAPTURES — treat with caution (2026-12-12 ~04:27-04:31 -03). Keyword CONECTA; follow-gated — followed only to unlock, unfollowed (verified, still not following). Three thread re-checks returned three different deliveries: (1) NectarLink agent-context links (minerandoia.com/nectarlink, github.com/GuilhermeRial/NectarLink), (2) Android-inside-Windows installer (minerandoia.com/sistema-android-no-pc/ + /como-fazer-videos-com-ia/), (3) NectarLink as Android-to-PC mirroring (install on PC + APK on phone, QR-code pairing, claimed 9k GitHub stars, GPL-3.0, buttons via zernio.com/l/ redirects, exact URLs not captured). None is verified as the thread's true content. Thread KEPT, not deleted; re-verify once in a later lot before deleting — do not loop deletion.

### 397. Gemini Transcribe 1 details (cross-ref #244) — @selemen.ia
- **Source:** https://www.instagram.com/reel/Dg0szdfphrf/
- **What it teaches:** Short cross-reference to #244: Gemini Transcribe 1 / Gemini Live 1 Transcribe real-time speech-to-text in a claimed 100+ languages, custom vocabulary up to 1,000 terms, speaker diarisation and timestamps, in Google AI Studio.
- **Useful for Claude Code:** Custom-vocabulary + diarisation details make it a stronger transcription candidate than #244 alone suggested; verify limits/pricing.
- **Gated info:** No gated keyword.

### 398. App-building checklist, S.T.A.R.T. framework (START) — @shanecodes.mp4
- **Source:** https://www.instagram.com/reel/Dg1V2J3ivUW/
- **What it teaches:** App-building checklist (S.T.A.R.T. framework; on-screen Goal / Audience / Problem / Product / Price, example $1M annual goal).
- **Useful for Claude Code:** Product-framing checklist before building; the gated checklist itself is still pending.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~04:27 -03). Keyword START commented; bot prompted to tap for the checklist but the thread's single quick-reply triggered the REPOS flow (#405) instead; no START checklist delivered. Same thread as #405 — kept, do not delete.

### 399. Claude Duet usage tip (cross-ref #178) — @jt_schofield
- **Source:** https://www.instagram.com/reel/Dg0nL18BRz3/
- **What it teaches:** Short cross-reference to #178 (Claude Duets always-on agent): a usage tip framed around getting $500/week of Claude usage. Creator framing, not verified.
- **Useful for Claude Code:** Another Duet usage angle to check against Pedro's plan.
- **Gated info:** No gated keyword found.

### 400. Unreal Engine texture arrays / atlas — @vertexonlineschool
- **Source:** https://www.instagram.com/reel/Dg03vFFhPfd/
- **What it teaches:** Unreal Engine texture arrays / texture atlas: "100 textures, one material" using Texture2DArray.
- **Key takeaways:** One material + texture array instead of many materials/draw calls for varied surfaces.
- **Useful for Claude Code:** Direct game-dev optimisation technique for Unreal (and analogous atlas/array approaches elsewhere).
- **Gated info:** No gated keyword.

### 401. Pixel Dungeon RAG over item sprites — @ai.side_quest
- **Source:** https://www.instagram.com/reel/Dg1mK9gy_Ik/
- **What it teaches:** Pixel Dungeon RAG demo: 2,500 item sprites, Gemini embeddings, vector store, claimed 100 ms retrieval.
- **Key takeaways:** Embeddings + vector search over a game asset/sprite library for fast semantic lookup.
- **Useful for Claude Code:** Pattern for searching Pedro's own asset libraries by description.
- **Gated info:** Caption "comment FOUR" is a series-notification prompt, not an info delivery — not posted.

### 402. Free second-brain / how-this-video-was-made — @lostandlucky
- **Source:** https://www.instagram.com/reel/Dd6qU9exCpY/
- **What it teaches:** Free second-brain giveaway plus how-this-video-was-made breakdown, no comment required. Compare the second-brain setups in #10 and #253.
- **Useful for Claude Code:** Another second-brain reference; no repo/tool named in the report.
- **Gated info:** No gate.

### 403. GPU lines: Metal single-pass wireframe — @vidar_0208
- **Source:** https://www.instagram.com/reel/Dg0is3FiJYg/
- **What it teaches:** GPU lines / Metal single-pass wireframe rendering; write-up linked in caption: vidar.games/posts/single-pass-wireframe/
- **Key takeaways:** Single-pass wireframe rendering on Metal — a low-level graphics technique with a public write-up.
- **Useful for Claude Code:** Graphics-programming reference for custom engine/renderer work.
- **Gated info:** No gate; link in caption.

### 404. Anthropic FDE training, 11 courses (COURSE, cross-ref #317) — @felix.about.ai
- **Source:** https://www.instagram.com/reel/Dg1eKwrAnOu/
- **What it teaches:** Short cross-reference to #317: Anthropic published its internal Forward Deployed Engineer (FDE) training as 11 courses.
- **Useful for Claude Code:** Official Anthropic training; the 11-course structure is the new detail vs #317.
- **Gated info:** Keyword COURSE commented 2026-12-12 ~04:27 -03; thread empty, not recovered yet. Thread kept.

### 405. Four landing-page repos (REPOS) — @shanecodes.mp4
- **Source:** https://www.instagram.com/reel/Dg1Wq48iUWL/
- **What it teaches:** Four free repos for landing pages (on-screen DIE CUT, orbit.site). Retrieved list: React Three Fiber for 3D scenes (github.com/pmndrs/react-three-fiber — already in #373), Liquid Glass JS for frosted-glass UI (github.com/dashersw/liquid-glass-js), ShaderGradient for moving gradient backgrounds (github.com/ruucm/shadergradient), Liquid Logo for a liquid-metal logo (github.com/paper-design/liquid-logo). Bot's advice: pick one effect per page; stacking all four will slow it down.
- **Useful for Claude Code:** Three new named repos (liquid-glass-js, shadergradient, liquid-logo) for landing-page effects.
- **Gated info:** RECOVERED (2026-12-12 ~04:27 -03). Keyword REPOS; follow-gated — followed only to unlock, retrieved, unfollowed (verified). Thread KEPT: START checklist (#398) still pending in the same thread.

### 406. Claude Code building full Roblox games — @s.ummergames
- **Source:** https://www.instagram.com/reel/Dg1QS6jBAJB/
- **What it teaches:** Claude Code building full video games in Roblox — another Claude-to-Roblox workflow example (see #73 and the Roblox sections since).
- **Useful for Claude Code:** Roblox workflow reference; no new tool named in the report.
- **Gated info:** No gated keyword found.

### 407. Environment modelling / 3ds Max shaders — @_1000___words_
- **Source:** https://www.instagram.com/reel/Dg1totio5EW/
- **What it teaches:** Environment modelling with 3ds Max shaders.
- **Useful for Claude Code:** Environment-art/shader reference alongside the Blender sections; no repo named.
- **Gated info:** No gate.

### 408. Nemotron 3 Ultra guide (GUIA, cross-ref #120) — @raphaelmassagardi
- **Source:** https://www.instagram.com/reel/Dg0JyPEAz6m/
- **What it teaches:** Short cross-reference to #120: NVIDIA Nemotron 3 Ultra guide (Nemotron 3 Ultra 550B-A55B, open weights, local/cloud agent use). #120's caveats still apply — fast/free-cloud, not a Claude replacement.
- **Useful for Claude Code:** The retrieved guide (below) is the new artefact.
- **Gated info:** RECOVERED, link captures inconsistent (2026-12-12 ~04:27-04:31 -03). Keyword GUIA; follow-gated — followed only to unlock, retrieved, unfollowed (verified, still not following). Guide substance consistent across re-checks: 3 steps — free NVIDIA key, install OpenCode, connect the two, ready terminal command at the end. Latest captured button destination: https://staging.socialforme.com/l/iTjqCdZiBhZORHXgDCv0kw (earlier captures gave raphaelmassagardi.com.br/nemotron-3-ultra and staging.socialforme.com.br/ — superseded, staging domain, treat with caution). Thread KEPT, not deleted, because captures differed across re-checks; re-verify once in a later lot before deleting — do not loop deletion.

### 409. Super Bloom game-audio sound redesign — @benzsounddes
- **Source:** https://www.instagram.com/reel/Dg1S3EiBpAk/
- **What it teaches:** Super Bloom game-audio sound redesign demo (Unity/Wwise).
- **Useful for Claude Code:** Game-audio implementation reference (Unity + Wwise) alongside #172/#332 SFX sections.
- **Gated info:** No gate.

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
