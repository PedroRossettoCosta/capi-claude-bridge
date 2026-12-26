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
- **Merged from #350:** a later reel claims this Claude Code Setup plugin is **official** (claim preserved as such — it changes the evaluation); links: https://go.nicksaraev.com/claude-code-setup-plugin and https://go.nicksaraev.com/claude-code-setup-plugin-github .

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
- **What it teaches:** Five repos that turn Claude Code into a game studio: 1) Unreal Claude — builds levels live inside the Unreal Editor; 2) **Godot MCP** — playtests a Godot game, reads error logs, patches bugs automatically; 3) ACE-Step 1.5 — soundtrack from a mood prompt ("epic boss battle, orchestral, intense") in ~10s (URL in #82); 4) Game Studios (Claude-Code-Game-Studios) — 49 agents from art director to QA (detail in #175, URL in #82); 5) NVIDIA Audio2Face-3D — realistic lip-sync from dialogue audio (URL in #82).
- **Merged from #5:** the Game Studios agents are organised in 3 tiers (Directors, Department Leads, Specialists) mirroring a real studio — creative director, technical director, producer, QA testers, programmers, artists, writers; the Unreal level-builder demo starts from 'create a roughly circular area' and generates terrain, districts, buildings and trees.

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
- **Merged from #262:** example target apps Shortcut, Draw.io and LibreOffice; bot claims 59k+ GitHub stars (vs ~60k here — same claim rounded), Hugging Face forked it, and Anthropic published a skill-building spec.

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
- **What it teaches:** 14 open-source projects forming a Blender-centered 3D animation pipeline. Unique names here: Mixamo LLM Mocap (locked-camera video → character animation), GameRig and BlenRig (auto-rigging/skinning), FreeMoCap and Rokoko Studio Live (motion capture), Jiggle Physics (secondary motion), Effekseer (particles — also in #82), plus export tools glTF-Blender-IO and VRM Add-on, Godot and three.js. The Blender Agent MCP item is covered in #63/#82.

### 15. PhoneBox: old Android phone as a PC control panel — @frames.explains
- **Source:** https://www.instagram.com/reel/DgQf9EcoOE5/
- **What it teaches:** PhoneBox (by Ersin Koç, 7,000+ stars, MIT) turns an old Android phone into a control panel for a computer: 120+ widgets, 30 ready-made pages (shortcut keys, focus timer, calendar, music, kill resource-heavy apps from the phone). Claude Code integration: the phone buzzes when a session finishes, and one setting lets you tap Allow/Deny for Claude's commands from the phone; it also tracks Claude usage and reset time. Windows/Mac/Linux, Android 5+, USB or Wi-Fi; APK from GitHub releases (not on Play Store).
- **Key takeaways:** A second screen for long Claude sessions: notifications + approvals without staying at the desk.
- **Useful for Claude Code:** Nice-to-have for long builds/runs — approve/deny from the phone.
- **Merged from #223/#243:** Portuguese Telinha/PhoneBox setup guides — https://reidoprompt.com/prompts/telinha/ , https://telinha.org/prompts?utm_source=instagram&utm_medium=dm&utm_campaign=prompts_telinha and https://sophieinthesky.com/telinha .

### 16. Claude runs Blender for you — @aashowait
- **Source:** https://www.instagram.com/reel/Df2bvRpgAvE/
- **What it teaches:** A different "Blender Skills" pack from #4: **94 free skills** (Director, Modeler, Textures, Lighting, Camera, QA Review) driving Blender via the **"MCP for Blender" add-on by ahujasid** (same add-on linked in #82). Demo: "a dragon standing next to a pot of gold". Warning: save your file first, because it runs real code inside Blender.

### 17. How to vibe-code a game (UE5 + Claude) — @vibecodingiseasy
- **Source:** https://www.instagram.com/reel/DexOyYeSWaT/
- **What it teaches:** Starter recipe for games like "Hood Warfare 2": Unreal Engine 5 (free via Epic Games Launcher), "First Person Arena Shooter" project, Claude Code ($20/month) connected via the Unreal MCP plugin, levels from prompts like "build a street with two rooms", free assets from Kenney.nl scaled to the player, Blender + MCP for custom models (e.g. a blocky corner store). Gray-box-first rule: see #49.

### 18. AI fixed my Roblox swim animation — @yorusdevs
- **Source:** https://www.instagram.com/reel/DgoF6kEBTAc/
- **What it teaches:** The creator told the AI a character "looks like hes swimming" during a crawl animation and it fixed the crawl. Full video on YouTube (yorusdevs). Plain-language animation feedback works; cf. RigDirectors in #22.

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
- **What it teaches:** Three free Roblox shortcuts: Poly Haven (free 3D assets — also in the #174 pipeline), Obsidian for AI memory (see #10/#111) and RigDirectors one-sentence animations (see #22).

### 22. Easiest way to animate in Roblox — @oakbranchstudio
- **Source:** https://www.instagram.com/reel/DgTdKsuIseE/
- **What it teaches:** A throwing animation made in 2 minutes using **RigDirectors** (noted as a RigDirectors partner post). Canonical RigDirectors section; also listed in #21. Cf. plain-language animation fix #18, video-to-animation skill #122.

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
- **Merged from #160:** a second reel claims **700x faster** (vs 774x here — creator figures differ), real-browser fingerprint/headers/traffic, and self-healing: when the site changes layout it finds the data anyway, no scraper rewrite.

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
- **What it teaches:** Six repos that launched Dec 1–7, GitHub links in the video: Sculta (see #54), vibeOS (see #197), Lyra, pixelcore (see #159), Keystone and zword. Lyra, Keystone and zword are unexpanded leads — search each name on GitHub.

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
- **What it teaches:** Meta Muse presented as a powerful AI tool for creators. Short hype reel, light on specifics — low priority unless Muse's creator tools overlap our workflow.

### 41. Claude built 10 sea monsters in Blender for Roblox — @leonixai
- **Source:** https://www.instagram.com/reels/DgvB8RdycQX/
- **What it teaches:** Ten low-poly sea monsters built with Claude in Blender, presented as assets for a Roblox game, using the Leonix Studs plugin.
- **Key takeaways:** Claude + Blender + a Roblox export plugin can produce a whole set of game-ready low-poly creatures.
- **Useful for Claude Code:** Directly relevant — Leonix Studs for Roblox asset export, and the workflow of batch-generating creature variants.

### 42. Five free plugins the heaviest Claude Code users run — @andrew.collins.ai
- **Source:** https://www.instagram.com/reels/DgvfCmxxtsN/
- **What it teaches:** Five free plugins: **Free LLM API** (free model access; cf. FreeLLMAPI claims in #369, identity unverified), Ponytail (#71/#155), claude-mem (#2/#71/#140), Agent Reach (#71/#201) and NVIDIA's **SkillSpector** (unique here). Evaluate SkillSpector first.

### 43. Qwen4 35B on 8 GB of RAM, under $500 — @startuphakk
- **Source:** https://www.instagram.com/reels/Dgtbzwvz-Fg/
- **What it teaches:** Claims the Qwen4 35B model can run on 8 GB of RAM on a machine under $500. Verify quantisation and hardware before trusting it; local-model sizing rules are in #164/#250.

### 44. Why AI-built game worlds look fake / WASD Engine — @wasdengine
- **Source:** https://www.instagram.com/reels/Dgv8CMRuI78/
- **What it teaches:** The same island built twice from the same prompt looks fake without scanned textures and generated trees; WASD Engine connects AI to Godot and Blender to fix that.
- **Key takeaways:** AI worlds look fake when textures and vegetation are generic — scanned textures and proper trees make the difference.
- **Useful for Claude Code:** WASD Engine is worth a look for Godot/Blender AI world-building; the scanned-texture point applies to any AI-generated environment.

### 45. Seven free AI/animation/motion skills — @artem.novitckii
- **Source:** https://www.instagram.com/reels/Dgv4mUzsYmi/
- **Covered in #356:** the same creator's (@artem.novitckii) animation/motion skills bundle — this reel says seven skills via "comment 'animate'"; #356 names six skills + five styles with repo and install commands. Count discrepancy (7 vs 6) noted there.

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
- **What it teaches:** Claude Explore framed as a possible App Store challenger, but limited to Team, Enterprise and Ultra plans — regular plans excluded (creator claim; launch/profile details and the Ultra framing are in #151/#177). Only relevant on a Team/Enterprise plan.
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
- **What it teaches:** A navigable 3D Rome built with Claude Code, Blender and Three.js from real-world data: OpenStreetMap + Esri/Maxar imagery + NASA elevation. Guide gated behind "comment ROMA". Cf. the Concept Studio OSM recipe in #107.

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
- **Merged from #381:** repo is github.com/ethanplusai/sellbird.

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
- **What it teaches:** Budget game-dev framing only: Claude Code finds free resources and vibe-codes the game around them. No named resources or steps captured; concrete free-asset workflow is in #17 (Kenney.nl) and #49.

### 65. Claude Explore — find shared artifacts and remix them — @tism.maxxing
- **Source:** https://www.instagram.com/reels/Dgv5zTestYB/
- **Covered in #51:** the Explore remix angle from this reel (find shared artifacts, make your own version) is merged into #51 — see there.

### 66. Four Claude Skills you probably haven't tried — @kyle.disruptor
- **Source:** https://www.instagram.com/reels/Dgv3r1lBuZA/
- **What it teaches:** Four lesser-known Claude Skills, two for business — but the skills are **not named** in the caption, so nothing transferable was captured. The plugin/skill universe is indexed in #71.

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
- **What it teaches:** A 7-prompt workflow for a rainy cyberpunk city in Blender with Claude writing the Blender Python — no models or textures downloaded. Basic prompt first (5 samples, sample 2 picked: sky-train platform), then one prompt per pass: 1 clay model (platform, train, towers, whale); 2 PBR materials, neon signs, night lighting; 3 rain, fog, lens blur, glow; 4 story props (vending machine, umbrella, steam, flying cars); 5 glass towers, LED lines, random air traffic; 6 fix: cars 50% smaller, fewer, deeper in the fog. No speech, instrumental electronic music only. Layered method canonical in #81; this section keeps the city-specific sequence and parameters below.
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
- **What it teaches:** Part 2 of "The Web Developer Blueprint" front-end roadmap (full version linked in bio). The instalment's only advice: learn to Google, research and be resourceful. A pointer to the blueprint, not a tutorial.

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
- **What it teaches:** Free, open-source repos to give Claude Code for game builds. The five explained on screen: 1) Jolt Physics — real-time physics, described as the engine used in Horizon Forbidden West and Death Stranding 2; 2) Terrain3D for Godot 4 — sculpt massive landscapes, paint terrain, trees and grass; 3) Effekseer — particle effects (explosions, magic, combat FX); 4) Voxel Tools (godot_voxel) — diggable worlds with caves and tunnels that stream in; 5) Recast Navigation — enemy/NPC pathfinding and crowd simulation.
- **Update 2026-12-10 — BUILD list retrieved (15 repos, not 10):** the bot's short link https://tdir.click/github-repos-aaa-games leads to the Google Doc "15 Free Repos to Build AAA Games with Claude Code" — https://docs.google.com/document/d/1q8B1-TB8FIV05p8ySReIf9pBSraKPRQRvFCvM9J-hEM/edit?tab=t.0. The 15: 1) Jolt Physics — https://github.com/jrouwe/JoltPhysics; 2) Terrain3D — https://github.com/TokisanGames/Terrain3D; 3) Effekseer — https://github.com/effekseer/Effekseer; 4) Voxel Tools for Godot — https://github.com/Zylann/godot_voxel; 5) Recast Navigation — https://github.com/recastnavigation/recastnavigation; 6) Material Maker — https://github.com/RodZill4/material-maker; 7) ozz-animation — https://github.com/guillaumeblanc/ozz-animation; 8) meshoptimizer — https://github.com/zeux/meshoptimizer (also in #74); 9) FastNoise2 — https://github.com/Auburn/FastNoise2; 10) The Forge — https://github.com/ConfettiFX/The-Forge; 11) Claude Code Game Studios — https://github.com/Donchitos/Claude-Code-Game-Studios (see #6/#175); 12) Unreal Engine Plugin — https://claude.com/plugins/unreal-engine-skills-for-claude-code; 13) Blender MCP — https://github.com/ahujasid/mcp-for-blender (see #16/#63); 14) Audio2Face by NVIDIA — https://github.com/NVIDIA/Audio2Face-3D (see #6); 15) ACE-Step — https://github.com/ACE-Music/ACE-Step-1.5 (see #6). Bot extra: Motion Troll — an AI video-editing tool where the AI edits/creates the whole video, works with Claude Code, Codex and OpenCode; 100% free access for the first 20 users with code TROLL20; community on Discord (the bot's "Join Github" button actually leads to Prodsin's Discord).
- **Gated info:** full list was gated behind commenting "BUILD" — commented via the gated-info exception; followed @netsin_ai only to unlock it and unfollowed right after retrieval, verified.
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
- **What it teaches:** O Claude constrói no Blender 5.2 uma cena (ponte sobre o rio Fuji, Monte Fuji ao fundo, trem-bala; a câmera atravessa a janela do trem até o assento) e o mesmo plano contínuo de 15 segundos em 1080p é gerado por Seedance 2.5, HappyWan e MAGI-2. Custo por clipe de 15 s: 11 / 3 / 1,6 créditos; custo total do trabalho: 240 / 60 / 37,5 créditos (Seedance 2.5 / HappyWan / MAGI-2; números do criador). Comparação geral em #99; mesmo-prompt em #103.
- **Gated info:** Guia com o arquivo .blend, todos os prompts e custos em https://resources.aisystemslab.ai/bullet-train-shot/ (palavra-chave BULLET comentada) — o guia completo pede nome e e-mail, e não me inscrevi.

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
- **Coberto em #106:** as mesmas 5 skills de Roblox do @luisgroblox_us (Claude e Codex, US$ 9,99 até 31/dez) — ver #106 para o setup completo. O exemplo deste reel (UI inteira num gradiente roxo sem as skills) está fundido lá.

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
- **What it teaches:** O criador deixou o Claude operar o Instagram dele por um mês (meta: 20.000 novos seguidores ou pararia de pagar pelo Claude): às 7h o Claude mandava os vídeos em alta no nicho, reescrevia na voz dele, editava e publicava. Resultado de 1 a 28/nov: 7,2M de visualizações e 31,7 mil novos seguidores (números do criador); a única parada foi um bloqueio do Instagram. Note o contraste com #104, cujas skills explicitamente não postam por você.
- **Gated info:** Palavra-chave KIT comentada; até 16h33 o bot ainda não havia respondido — verificar no próximo lote.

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
- **Coberto em #259:** o mesmo pixelfx de 244 efeitos — ver #259 para o detalhe técnico (efeito é código, export sprite-sheet, skill que gera e corrige). Autor (Ape), 11 mil estrelas em 5 semanas e as categorias gelo/criaturas estão fundidos lá.

### 99. Black Falcon é o HappyWan: nº 1 na Arena de vídeo do Higgsfield — @chase.h.ai
- **Source:** https://www.instagram.com/reel/Dgvie67hqvI/
- **What it teaches:** O modelo misterioso Black Falcon lidera a Arena de vídeo do Higgsfield (1.193 pontos, contra 1.134 do Seedance 2.5 e 1.029 do Seedance 2.0): é o HappyWan, 2,5x mais barato que o Seedance 2.5, vídeos de até 45 segundos e até 50 imagens de referência + 10 vídeos de referência. Roda dentro do Claude: Configurações → Conectores → Adicionar conector customizado, nome Higgsfield, colar https://mcp.higgsfield.ai/mcp, entrar e pedir um vídeo ao Claude.
- **Key takeaways:** O conector customizado roda na nuvem da Anthropic, não no laptop — a URL do MCP precisa ser pública (um servidor em localhost exige a configuração local do Claude Desktop).
- **Useful for Claude Code:** Gerar vídeo por IA direto no Claude via MCP, com custo menor que o Seedance.
- **Gated info:** Palavra-chave WAN comentada; segui o criador para destravar e des-segui em seguida (verificado). A mensagem do bot revelou que Black Falcon é o HappyWan e o link de setup resolveu para https://higgsfield.ai/mcp (página do MCP do Higgsfield, com skills — incluindo Blender: modelar e renderizar no Blender com o Claude, animações, Destruction-Studio, Exploded-view, Scene-Builder, Cartoon-shaders — e a lista de modelos de vídeo: Seedance 2.5, Seedance 2.0, Kling 4.0, HappyWan, Veo 3.1, MAGI-2, Wan 3.0; e de imagem: Nano Banana 3, GPT Image 2.6, Seedream 5.5, Flux 3.1).
- **Caveat:** Os 1.193 pontos e o "2,5x mais barato" são os números do criador/arena.
- **Merged from #100:** prompt template — "Use the Higgsfield MCP to make a 10-second MAGI-2 video of [your scene], in the style of [your animation or brand]"; updated Arena table from https://higgsfield.ai/ : HappyWan **1,203 points / 67.9% wins**, Seedance 2.5 **1,145**, Seedance 2.0 **1,041**, MAGI-2 **1,037**, Wan 3.0 **965**, FLUX 3.1 Video **914**, Kling 4.0 **885**, MiniMax H3 **810** (page/creator figures).

### 100. O tio não trabalha, ele só pergunta ao Claude (Claude + Higgsfield MCP) — @agentcinder
- **Source:** https://www.instagram.com/reel/DgvkecNSxtx/
- **Coberto em #99:** Claude gerando vídeo via Higgsfield MCP — ver #99 para setup do conector e modelos. Deste reel: a skit do tio que "não trabalha, só pergunta ao Claude", o template de prompt e a tabela Arena atualizada, fundidos em #99.
- **Gated info:** Palavra-chave TAB comentada; informação entregue direto pelo bot, sem follow.

### 101. Um esboço Ronin virou uma cena de jogo inteira com Claude — @ai.with.andrew
- **Source:** https://www.instagram.com/reel/DgxiyHspO37/
- **What it teaches:** Um esboço do Ronin virou uma cena de jogo inteira com o Claude em três passos: 1) construir o modelo, detalhe por detalhe; 2) construir o nível, com o Ronin correndo; 3) travar o visual (paleta, luz e materiais). O método em camadas está detalhado em #70/#81.
- **Gated info:** Palavra-chave WORKFLOW comentada; até 16h44 o bot ainda não havia respondido — verificar no próximo lote.

### 102. Seu jogo de Roblox tem zero jogadores? Roube esses 3 truques — @yelik.dev
- **Source:** https://www.instagram.com/reel/Dgxh7GEIVoe/
- **What it teaches:** 1) Thumbnail: um rosto grande + um objeto grande, legível em um segundo. 2) Nome: usar um padrão que as pessoas já buscam ("Grow a…", "Steal a…") — copiar o padrão, não o jogo. 3) Amigos: bônus quando um amigo entra. O playbook do criador tem 97 truques como esses, link na bio.
- **Key takeaways:** Descobribilidade de jogo Roblox é thumbnail + nome pesquisável + convite de amigos.
- **Useful for Claude Code:** Três alavancas de crescimento que não dependem de mudar o jogo.

### 103. Riva Aquarama no Lago Como: mesmo prompt, Seedance 2.5 vs HappyWan — @_sebmakesads
- **Source:** https://www.instagram.com/reel/DgxVMqIT3z6/
- **What it teaches:** Um Riva Aquarama deslizando pelo Lago Como, o mesmo prompt nos dois modelos em 1080p: HappyWan cerca de 2,5x mais barato que o Seedance 2.5 (ex.: 85 vs 34,7 créditos num dos planos mostrados — números do criador; comparação de custo geral em #88/#99). Previz feito no Blender, render no Higgsfield.
- **Gated info:** Palavra-chave RIVA comentada; o bot apontou para a comunidade gratuita "The Ad Room" (https://www.skool.com/frame-lab-9954, 141 membros) — o prompt completo, as sheets do Riva/motorista/ferry, as plates do Lago Como, o previz do Blender e o breakdown estão no Classroom da comunidade ("New drop: RIVA — Riva Aquarama on Lake Como, one take — Blender previz → Seedance 2.5 vs Happy Wan, same prompt"). Entrar na comunidade exige conta no Skool; não criei conta nem entrei.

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
- **Merged from #91:** the pitch is that Claude "não é burro, só não tinha as skills" — without them the UI looks AI-generated (the video's example: the whole interface in a purple gradient); the 5 skills teach both Claude and Codex.

### 107. Yokohama real no Blender em 20 segundos — @conceptstudio3d
- **Source:** https://www.instagram.com/reel/DgxUYJGhYm5/
- **What it teaches:** Yokohama real no Blender via plugin Concept Studio OSM: você escolhe Minato Mirai no mapa (retângulo, caminho ou raio ao redor da baía) e o plugin importa a cidade em ~20 segundos (o vídeo marca 14,2 s e 20,5 s em 2x). Painel: raio de 0,50 km, latitude 35.450986, longitude 139.631189, área 1,13 km², terreno texturizado 3D do Google, mesh do Concept Studio, Cesium ion, OpenStreetMap, fotogrametria, estudo de sol e sombra. Cf. a receita OSM/Esri/NASA de #57.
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
- **Gated info:** Palavra-chave WORD comentada; RECUPERADO sem follow e sem e-mail — o bot enviou https://mipon.co/prompts/obsidian-context ("The full setup: give Claude Code a place to look things up"). Um prompt que cria uma pasta de notas (Vault, em Documents) para que novas sessões do Claude Code consultem projetos e regras em vez de começar do zero. Requisitos: Claude Code no computador (plano pago — Pro é o mais barato que inclui; o plano grátis não inclui) e, opcionalmente, Obsidian (app gratuito de notas; pode pular — o Claude lê a pasta direto). Cerca de 10 minutos. Passos resumidos no prompt completo abaixo. Hábito depois: colocar nota nova em Raw e dizer "process the new notes". Ressalvas: não lembra sozinho (a Wiki só cresce quando você pede); só funciona em sessões abertas nessa pasta; o que o Claude lê é enviado à Anthropic. Ideia inspirada no "LLM Wiki" de Andrej Karpathy (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).
- **Prompt completo (copiar e colar no Claude Code):**

```text
Set up a notes folder with me, so that a new Claude Code session can look up my projects and my rules instead of starting from zero. What I want at the end, and nothing more: - One folder on my computer, called a vault. I read it in Obsidian, a free notes app. You read it from Claude Code. - Two folders inside it: Raw, for my notes, and Wiki, where you turn my notes into short pages you can look up later. - One file called CLAUDE.md in the main vault folder, with my rules. - One first note turned into Wiki pages, and a test in a new session so I can see it work. I do not need an API key or any code for this. I only need Claude Code and, if I want it, Obsidian. HOW TO WORK WITH ME - Assume I am not technical. Use plain words and short messages, and explain a new word the first time. - One question per message, then wait. The same with steps I do myself: one step, then wait until I say 'done'. - If I say 'I don't know', choose a simple default, tell me in one line what you chose, and continue. - Before you create or change anything, show me what you will write and wait for my OK. One OK covers everything in that message. 'I don't know' is not an OK: tell me in one line what will happen and how I can undo it, and ask once more. If I still do not say yes, create nothing and do not insist. Ask me the questions of Step 4 first, then ask for that yes again, on its own, before you show me CLAUDE.md. The first time you ask, tell me that Claude Code may also show its own permission question, and that this is normal. - Never move, rename, delete or overwrite anything I already had. - Before you give me steps for an app or a website, open its current official page. If you cannot, tell me the steps may have changed. - Never ask for a password, a key or a code. If I paste one by mistake, do not write it in any file. - Say that something worked only after you checked it. - Do not save anything from this setup in your own automatic memory. The files in the vault have to do the job. STEP 1: Check where we are. Start your first message by telling me that I need no API key and no code. Can you read and create files in a folder on my own computer? A normal Claude chat or a session in the cloud cannot. If you cannot, send me one message and stop there: - This has to be pasted into Claude Code, running on my computer and opened in an empty folder or in my notes folder. - If I do not have it, the official install page is https://code.claude.com/docs/en/overview and the version without a terminal is https://code.claude.com/docs/en/desktop-quickstart. It needs a paid Claude plan; the free plan does not include it. - Give me no other steps. If you can, tell me Claude Code is already working. Look only at the names of the files and folders here, without opening my notes. The vault has to be the folder Claude Code is opened in: - If this folder is empty, I made it for this. Go to Step 2 in the same message. - If it holds my notes, do the same. My yes there also confirms that this is the right folder. - If it is something else, such as my home folder or a code project, ask me if I have a folder of notes. Then tell me how to open a new session in it, or in a new empty folder called Vault inside Documents, and paste this same text there. Stop here. STEP 2: Make the folders, with one OK. Show me the whole plan once: the full location of the vault, what you will leave alone, and what you will create: Raw, Wiki, and an empty Wiki/index.md, the list of pages. If one of these already exists, in capitals or not, use it as it is. After one yes, create them all and check them. STEP 3: Open the vault in Obsidian. Tell me that Obsidian is the comfortable way for me to write and read the notes, and that I can say 'skip': you read the folder directly, so the setup also works without it. First step, in one message: if I do not have it, download it from https://obsidian.md/download and install it; if I have it, just say 'done'. Leave this step out if you can already see that I use it. Next step: open this exact folder with 'Open folder as vault'. Obsidian's own help for this, also when it opens another vault first: https://raw.githubusercontent.com/obsidianmd/obsidian-help/master/en/Files%20and%20folders/Manage%20vaults.md STEP 4: Write CLAUDE.md with me. It is the file Claude Code reads by itself at the start of every session opened in this folder: tell me that. Then ask me, one at a time, with a short example each: 1. Which projects do I want you to stop forgetting about? One line each. 2. What do I always end up explaining again, such as how I like answers? 3. Is there a mistake we already fixed that should not come back? Then show me the complete file and wait for my OK. Use only my answers. If I had none for a section, write there that I can add to it later. Keep it under 50 lines and tell me why: it is read in every session, and Claude follows a short file better. Use this shape: # About this vault — This folder holds my notes. Raw is where I put them. Wiki is where you keep short pages made from them. # Before you answer — Read Wiki/index.md first. Then open the pages that fit my question. - If the answer is not in Wiki, look in Raw, then in the rest of this folder. If it is not there either, say so. Do not guess. - Tell me which page or note the answer came from. # When I say 'process the new notes' — Find the notes in Raw that are not listed as processed in Wiki/index.md. - Read them. Never change, move or delete anything in Raw. - Write one short page in Wiki for each topic, in plain words. If a page about it exists, update that page. - Use only what the notes say. If two notes disagree, write down both and tell me. - At the end of each page, name the note it came from. - Update Wiki/index.md: one line for each page, and the list of processed notes. - Never copy passwords or keys into Wiki. # My projects / # My rules / # Mistakes we already fixed. If there is already a CLAUDE.md, keep every line of it, show me only the lines you want to add, and add them after my OK. If something in it disagrees with them, let me decide. STEP 5: Turn one note into Wiki pages. In one message, tell me that whatever you read is sent to Anthropic, the company that makes Claude, so I should leave out passwords and anything private, and ask me if I have a note to start with: a meeting, an idea, anything about one project. - If I do, tell me how to put a copy of it in Raw and wait until I say 'done'. If it is already in the vault, offer to copy it to Raw and leave the original where it is. - If I do not, make one up: Raw/SAMPLE note.md. Its first line says it is a made-up sample. Invent a small project, unrelated to my real ones, with three details nobody could guess: a name, a date, and a decision with its reason. Then process that note the way CLAUDE.md says: one or two pages, plus Wiki/index.md. Pages made from the sample have SAMPLE at the start of their name and say it at the top. Show me all the text in one message, with the sample note if you made one, and save it after one OK. STEP 6: Prove it, in a new session. Do this as soon as the pages are saved. I have to close this session, so put everything I need in ONE last message. Start by telling me to copy it somewhere outside the vault, and that the new pages are in Obsidian if I use it. Then, in this order: 1. The test. One question about a detail that is in the Wiki and is not in CLAUDE.md, alone in its own block. Tell me to paste only that, because this message also holds the answer. Then how to open a new session in the vault folder, with its full location, in the terminal or the desktop app (if you cannot tell which one I use, give both, short). 2. What should happen: the answer I should get, and that Claude names the page it came from. 3. If it does not: check that the new session was opened in the vault folder. Then say 'Read CLAUDE.md and Wiki/index.md, then answer again.' 4. The one habit: drop a note in Raw, open Claude Code in this folder, and say 'process the new notes'. A new note each time, because a note that was already processed is skipped. 5. What this does not do. It does not remember by itself: what we say in a chat is gone unless it is in a note or in CLAUDE.md. The Wiki grows only when I ask. It works only in sessions opened in this folder. Claude can still miss something, so I check the note for anything important. If we used the sample, add that I can delete it and its pages whenever I want.
```
- **Merged from #118:** the same vault is also pitched as shared memory between Claude **and ChatGPT** (notes stay on your own computer).
- **Merged from #253:** Obsidian's official connectors to Claude, ChatGPT and more are pitched for this; 3-step free setup at https://wishtorise.com/brain .

### 112. O Claude cria, agenda e posta seus reels (REELS) — @oclaudin.ia
- **Source:** https://www.instagram.com/reel/DgxiEgiTlSH/
- **Coberto em #121:** pipeline de reels com o Claude (cria → aprovação humana → agenda/posta → métricas) — ver #121 para o sistema completo. Deste reel: a ferramenta se chama **Ootto**; aceita site, Instagram ou vídeos como entrada; depois de postar, lê visualizações, curtidas e comentários e sugere o próximo passo.
- **Gated info:** Palavra-chave REELS comentada; o vídeo também pede para seguir o @oclaudin.ia (não segui — só comentei a palavra-chave). Bot ainda não respondeu (verificado 19h59 em caixa principal e solicitações) — verificar no próximo lote.

### 113. 10 repos 3D gratuitos — @beinginvested
- **Source:** https://www.instagram.com/reel/Dgxmr5LzgJ7/
- **What it teaches:** 10 repos 3D gratuitos: Blender MCP (ver #16/#63), Hunyuan3D-2 (ver #174), TRELLIS (ver #238 para a v2), **TripoSR**, Three.js (ver #74), React Three Fiber, drei, gsplat (cf. #92), **Meshroom** (fotogrametria), Remotion (ver #371/#373). Os nomes novos aqui são TripoSR e Meshroom.
- **Caveat:** Ressalva do próprio autor: verificar antes de copiar — o prompt da cobra mecânica nunca é mostrado e o artigo original descreve um setup multi-bot; o post diz que o Grok Bot renderizou "from one prompt" (não verificado).

### 114. BeamDrop v4.0.0: arquivos de até 256 GB sem nuvem (BEAM) — @p4inzinteractivelabs
- **Source:** https://www.instagram.com/reel/DgxgQ2nqqKZ/
- **What it teaches:** BeamDrop v4.0.0: transfere arquivos/pastas de até 256 GB sem nuvem, sem compressão e sem app no celular. Salvo na coleção Code.
- **Update 2026-12-10 — BEAM recuperado:** link direto https://p4inz-code.github.io/beamdrop/ — 100% offline (LAN e USB), GNU GPL-3.0, por p4inz-code (Atharva Patil); PC-para-PC (Windows/Mac/Linux) e PC-para-celular; OS Capture Shield (OBS, Discord e screenshots veem preto puro); stream direto por LAN (~94,2 MB/s, 0 bytes na nuvem); 4 estágios (Drop — arrastar e soltar até 256 GB; Pair — QR + PIN de 4 dígitos com limite de tentativas e botão de aprovação; Broadcast — Room Mode com 64 celulares e Collect Inbox com verificação SHA-256; Stream — HTTP 206 e legendas .srt/.vtt); 12 idiomas + modo Airgap; comparação com AirDrop, LocalSend, Snapdrop e drives de nuvem; guias de workflow, playbooks para criadores, prova de segurança e downloads (Windows, macOS, Linux e Docker NAS). Nenhum follow, nenhum e-mail.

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
- **Coberto em #111:** vault local do Obsidian como memória persistente — ver #111 para o setup completo e #10 para os repos. A afirmação específica deste reel: **Claude e ChatGPT compartilham a mesma memória** via o mesmo vault gratuito no próprio computador.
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
- **Merged from #112:** another instance of this pipeline is **Ootto** (@oclaudin.ia) — connects to Claude, takes a website/Instagram/videos as input, nothing posts without approval, then reads views/likes/comments and suggests the next step.

### 122. Skill que transforma vídeo em animações de Roblox — @yorusdevs
- **Source:** https://www.instagram.com/reel/DglFxe3xo77/
- **What it teaches:** "i made a skill that turns any video into roblox animations" — uma skill do Claude Code + Roblox Studio que transforma qualquer vídeo em animações de Roblox (mocap). O vídeo mostra um vídeo de dança (IA) virando animação nos rigs R15 e R6. Vídeo completo no YouTube @yorusdevs.
- **Key takeaways:** Vídeo → animação Roblox via skill do Claude Code + Studio (mocap a partir de qualquer vídeo).
- **Useful for Claude Code:** Pipeline de mocap para Roblox a partir de vídeo, sem equipamento de captura.

### 123. Obsidian como segundo cérebro: o grafo parado vs o grafo que trabalha (SYSTEM) — @jaysonbrg
- **Source:** https://www.instagram.com/reel/Dfui5wNgI1-/
- **What it teaches:** Critique of Obsidian-as-second-brain: hours tending the graph while it sits still is "productive procrastination"; real work needs plugin after plugin (MCP Tools, Smart Connections, Copilot, Dataview, Templater, Omnisearch, Tasks, Text Generator, Local REST API, Smart Composer — "it's honestly just pointless"). Proposal: keep the knowledge graph but make it work — notes organised for AI agents connected to Gmail, Slack, Notion and GitHub, whole team on the same "brain". Setup itself is in #111; repos in #10.
- **Gated info:** SYSTEM keyword; followed to unlock, unfollowed after (verified). The link is not an Obsidian guide but HeyBrain — https://heybrain.io/free/67-agents — a free 6-question (~2 min) quiz building an AI-skills plan for the business (example: 4-person agency, 288 h/year back, ~US$14,400/year at US$50/h); plan asks for email, skill files unlock with a Pro trial. No email entered, no trial started. The creator is HeyBrain co-founder/CMO.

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
- **What it teaches:** Five free Claude Code plugins, all already covered elsewhere: Playwright (see #3/#74), OmniRoute (see #2 — here pitched as keeping the session alive when you hit the limit), Headroom (see #2/#71), Humanizer and Corey Haines' Marketing Skills (see #71). Unique here: the Headroom example — slide 3/5 shows "TOKENS SENT 24,340" / "-31,017 noise" (55,957 → 24,340 tokens sent), "output on a much smaller bill".
- **Gated info:** PLUGINS keyword commented; bot replied but retrieval was PENDING at recording time (bot quick-reply button not clicked pending Pedro's authorisation).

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
- **What it teaches:** A 90s bedroom built and animated by talking to GPT-6 Astra connected to Blender, from a reference image (models and lighting); the skill is claimed to work with Claude and Codex. Astra claims record: #195/#209; Blender-by-chat method: #81.
- **Gated info:** ASTRA keyword commented; bot sent an attachment — retrieval PENDING at recording time.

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
- **What it teaches:** Product film with real CAD: the keyboard is exact because Keychron publishes the real CAD files and Claude read them. Shots are cut on the music's bass beats (Claude finds the beats first, each beat gets a shot, each cut lands on rhythm) and there is a one-final-render rule (the 4K render took hours — start before sleep). Workflow: paste the guide line into Claude Code (it saves the skill and self-configures); name the product and music (a CAD/3D file makes the model exact); approve the shots; watch in Blender, send notes, it rebuilds in seconds; approve and render once.
- **Merged from #264:** second example — a pink/white Nike sneaker rebuilt from one reference image; the skill forces passes (blockout, scale, materials, lighting, render) and self-corrects by comparing render vs reference. The #264 retrieval was email-gated (nothing submitted), which closes this section's pending retrieval.
- **Gated info:** "3D PRODUCT" keyword commented; skill/guide gated — retrieval was pending at recording time (see merged #264 outcome).

### 142. Como a IA constrói uma tempestade (Fable 5.2 + WASD Weather) — @wasdengine
- **Source:** https://www.instagram.com/reel/Dgx5jqGO97N/
- **What it teaches:** Fable 5.2 (newer than #135's 5.1) building a storm: alone it added fog, waves, rain and lightning by hand, piece by piece; with WASD Weather the dock scene (flags, boat) gets a complete storm as **one coupled system**, so wind, waves and sail react together. WASD Engine connects AI to Godot, Blender and game add-ons, free to test (full video on YouTube, link in bio). Cf. #44 (scanned textures/trees).
- **Merged from #292:** same knight built without tools (spheres/capsules/boxes) vs with tools via the Blender path — far better with tools (wasdengine.com).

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
- **What it teaches:** Paste a prompt into the Code tab of the Claude desktop app: it runs a speed test, finds the apps using bandwidth and lists every device on your network (to spot ones that aren't yours). It asks before changing anything; the router password goes on the router's own page, never into Claude. Needs a paid Claude plan. No keyword (prompt is in the video).

### 147. Free Tools Every Developer Should Know — @growupgen
- **Source:** https://www.instagram.com/reel/DgxUau0BZhp/
- **What it teaches:** Free-tier dev stack by category only — domains (free subdomains), email, hosting, managed databases, CI/CD, Gen AI APIs ("Your whole stack. Free tier."). No providers named; named free resources are in #188 (incl. free-for-dev). No keyword.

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
- **What it teaches:** "Claude just launched public profiles" — Explore e perfis públicos lançados em 9/dez/2026. O Explore é uma página onde as pessoas compartilham artifacts; no Ultra dá para reivindicar username, bio e links e mostrar artifacts num perfil público. As equipes da Klaviyo fizeram mais de 7.000 artifacts este ano. Explore em beta na web e desktop; perfis públicos não disponíveis na UE ou Reino Unido. Exemplo mostrado: "June — @juneexample · 3 artifacts · 18.3K views — I build small tools for small businesses. What should I charge?" Sem palavra-chave. Plan-gating/remix: #51/#65; URL/permanência/steps fundidos de #177 abaixo.
- **Merged from #177:** profile URL pattern is claude.ai/u/<nome>; usernames are first-come and **cannot be changed** after choosing; setup is name (bottom-left) → "Create Claude profile" → type the name (~30 seconds); Ultra-only claim for claiming.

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
- **What it teaches:** Three free, open-source Claude Code skills against Claude's bad habits: 01 · Talks too much → **Caveman** cuts greetings/recaps/filler (same fix: 20 tokens instead of 63; "YAP-O-METER" framing; also in #71 at a claimed −65%). 02 · Buries the answer → **i-have-adhd** puts the answer first, numbers the steps, ends with a clear next step (ADHD also listed in #71). 03 · Over-builds → ask for a date picker, get 335 lines; **Ponytail** makes Claude code like the laziest senior dev (also in #42/#71). Install: paste the GitHub link and say "install…".
- **Gated info:** CAVEMAN keyword commented; skills + install steps gated — retrieval pending at recording time.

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
- **What it teaches:** Five free AI GitHub projects (creator's star figures; total claimed 220,033): 5. **ICM Architect** — organises your files into a step-by-step the AI follows (see #282). 4. **Stitch Skills** (Google) — describe the screen, AI turns it into a site. 3. **AutoClip** — long video/live → short captioned cuts, no monthly fee (same job as supoclip, #152). 2. **Last30Days** (mvanhorn/last30days-skill, 81,835 stars; also in #71/#221) — summarises what the internet said about a topic in the last month. 1. **Awesome Design MD** (136k stars) — pick a brand (Apple, Spotify, Nike) and the AI recreates the design.
- **Gated info:** MEDALHA keyword commented; bot replied asking to send the 5 links — retrieval pending at recording time.

### 159. Pixelcore: pixel art com luz computada, não pintada — @aiwithbibek
- **Source:** https://www.instagram.com/reel/DgtU7KAhzB8/
- **What it teaches:** A skill Pixelcore para Claude Code e outros agentes: você pede uma tela de plataforma 480x270 (ou outro formato) e ela gera pixel art em que a luz é realmente computada, não pintada. Nada vem de sprite sheets: a engine WebGL2 embutida (146 módulos pequenos, sem dependências) computa a luz. O porém: é lenta — sem orçamento de tempo, ela planeja cerca de 45 minutos para um still. Grátis, licença MIT. Repo: https://github.com/xikhar/pixelcore. Sem palavra-chave (repo na legenda).
- **Key takeaways:** Pixel art com iluminação física gerada por agente, sem assets prontos.
- **Useful for Claude Code:** Pixel art com iluminação física gerada por agente, sem sprite sheets.

### 160. Scrapling: scraper que se auto-cura (Free Claude Scraper) — @benkimball.ai
- **Source:** https://www.instagram.com/reel/Dd2jx6Zuivp/
- **Coberto em #27:** o mesmo Scrapling — ver #27 para stars, caveat de termos de uso e os números fundidos deste reel (700x, fingerprint/headers de navegador real, auto-cura quando o layout muda). Sem palavra-chave.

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
- **What it teaches:** PC-cleanup prompt for Claude Code (cf. the Wi-Fi diagnostic prompt in #146): 1) what opens with Windows and slows boot; 2) what is eating memory now; 3) measures folders that fill the disk (Temp — 8 GB in the video frame — Downloads, browser cache); 4) delivers the deletable list with sizes and only deletes after your yes. Free alternative in DM using Windows' own tools + ChatGPT.
- **Gated info:** VASSOURA keyword commented; bot had not replied at recording time (checked 20h56).

### 164. Seu PC roda IA offline? Um número importa: a memória da GPU — @boltvoltofficial
- **Source:** https://www.instagram.com/reel/DgxqO5Mh185/
- **What it teaches:** Guia em 4 passos: 1) O número: a NVIDIA diz que o tamanho da memória da GPU "determines the scale of models that can run locally"; 2) O arquivo: um modelo é um arquivo grande carregado nessa memória (biblioteca do Ollama, Llama...); 3) Grande demais: ainda roda — o guia do Ollama diz que com menos VRAM ele pode usar a RAM do sistema, mas a resposta fica mais lenta; 4) O teste: no Windows, abra o Gerenciador de Tarefas → Desempenho → GPU e veja a memória dedicada da GPU. O tamanho do arquivo não é tudo: uma conversa longa precisa de memória extra. Macs funcionam diferente. O desenho é simplificado e a placa de 8 GB é um exemplo. Sem palavra-chave. Ângulo novo em relação ao #90 (modelos locais) e ao #128 (Mac mini com modelos locais): o teste prático de VRAM.
- **Key takeaways:** Dimensionar modelos locais para o hardware que já se tem.
- **Useful for Claude Code:** Dimensionar modelos locais para o hardware que já se tem (teste prático de VRAM).

### 165. sleepytoken: sua IA trabalha enquanto você dorme — @ri.ai.releases
- **Source:** https://www.instagram.com/reel/Dgxuyyzyy5x/
- **What it teaches:** Ferramenta grátis que usa a cota de IA que sobra à noite para construir as ideias das suas notas — o turno da noite (as assinaturas resetam quer você use ou não). Roda os agentes que você já tem: Claude Code, Codex, Gemini CLI, Cursor e Copilot CLI. github.com/erkamyaman/sleepytoken, MIT, criado em 8/dez/2026, 592 estrelas em 10/dez/2026. Sem palavra-chave. Padrão overnight com guardrails: #72.
- **Merged from #293:** actionable tip — turn **Paid Overage OFF** before overnight runs; guide: https://drive.google.com/file/d/15AmuLDKaoo1fkwxiYlys12KtNMXEEB1K/view?usp=sharing

### 166. Celular Android velho vira Stream Deck com o Claude (PHONE) — @junabouttech
- **Source:** https://www.instagram.com/reel/Dgx71MCtYDV/
- **Coberto em #15:** celular Android velho como painel/Stream Deck com 120+ widgets é o PhoneBox (ver #15, e o guia PT em #243) — este reel não nomeia o app. Delta único: o Claude faz o setup (lê o script, instala o app desktop e o do celular; frames "PLUG IN YOUR PHONE", botões de Stream Deck, timer de foco, calendário).
- **Gated info:** Palavra-chave PHONE comentada; recuperação pendente ao registar (verificado 20h56).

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
- **Name collision (from #185):** a *different* "Cinematic Skill" exists — AshutoshKulshrestha/cinematic-skill, a cinematic promo-site hero (scroll-scrub frame sequence, GSAP, ElevenLabs voiceover, optional Higgsfield MCP or own MP4; needs Python + ffmpeg); install: `git clone https://github.com/AshutoshKulshrestha/cinematic-skill.git ~/.claude/skills/cinematic-skill` then `/cinematic-skill make me a promo site for [product]`; bot note: free tier excludes the skill file, this is the paid version. Not the Moh4696 documentary skill above.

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
- **What it teaches:** Five free tools chained so Claude builds a complete 3D world: 1) **MapAnything** (Meta) — photos/video → 3D scene/world (the new item here); 2) Blender MCP — Claude controls Blender (see #16/#63); 3) Hunyuan3D (Tencent) — one photo → detailed 3D model (see #113); 4) UniRig — skeleton for posing/animating (see #38); 5) Poly Haven — textures, materials, lighting (see #21). Demo world is low-poly, code-generated.
- **Gated info:** RECUPERADO (2026-12-11 23:39 -03). TERRAFORM comment; bot sent the step-by-step linking all five to Claude: https://samrostudios.com/free/terraform?k=TERRAFORM (upsell options 1–4 — done-for-you build, 1-on-1 call, coaching, free community — not answered). No follow.

### 175. Claude Code Game Studios: 49 agentes especializados fazem o jogo (GAME) — @claudezinho.ia
- **Source:** https://www.instagram.com/reel/Dg0qFK4qF1t/
- **What it teaches:** Claude Code Game Studios em detalhe (item 11 da lista #82; tiers em #6): projeto gratuito no GitHub (criador alega 40k+ stars), 49 agentes especializados (diretor, designer, programador, artista, tester/QA etc.). Você descreve o jogo (ex.: pesca em que o peixe raro morde no entardecer), ele faz perguntas, escreve o plano numa página, entrega um jogo jogável no navegador que abre em dois cliques, testa sozinho antes de entregar, e mudanças são pedidas conversando.
- **Gated info:** RECUPERADO (2026-12-11 23:39 -03). Comentário GAME postado; segui @claudezinho.ia só para destravar, cliquei no quick-reply do bot, recuperei e des-segui em seguida (verificado). O bot entrega um prompt pronto para colar no Claude Code: "Instala pra mim o Claude Code Game Studios (https://github.com/Donchitos/Claude-Code-Game-Studios) e configura os 49 agentes. Depois me entrevista sobre o jogo que eu quero criar e já começa a montar a primeira versão jogável."

### 176. Dados do mercado Roblox: conte os jogos crescendo, não o jogo do topo — @playsurgegg
- **Source:** https://www.instagram.com/reel/Dg0wd8-N-OV/
- **What it teaches:** Dados do playsurge.gg: a fatia de jogadores de anime no Roblox saltou 373% numa semana, mas um único jogo (Anime Pixel Legends) concentra 84% dela e só 28 de 116 jogos de anime cresceram. De 4.773 jogos rastreados, 39% cresceram; em quatro gêneros grandes mais da metade cresceu — Brain Rot, Obby, Zombie e Horror, com Horror tendo a maior alta de fatia dos quatro (+22%). No fundo, Evolution: só 7 de 55 cresceram. Números do criador/plataforma.
- **Key takeaways:** Antes de escolher um gênero, conte quantos jogos dele estão crescendo — a fatia total pode ser um único hit distorcendo tudo.
- **Useful for Claude Code:** Critério de seleção de gênero para um jogo Roblox do Pedro: largura do crescimento (nº de jogos subindo) > tamanho do maior jogo; Horror/Obby/Zombie/Brain Rot estavam largos, anime/Evolution estreitos.

### 177. Claude Explore: perfil público em claude.ai/u/<nome> — @vibe_withkevin
- **Source:** https://www.instagram.com/reel/Dg03P6MAJmW/
- **Coberto em #151:** lançamento do Explore + perfis públicos — ver #151. Deste reel: o perfil vive em **claude.ai/u/<nome>**, nomes por ordem de chegada e **não podem ser trocados** depois de escolhidos, por enquanto só plano Ultra reivindica; passos: clicar no nome no canto inferior esquerdo → "Create Claude profile" → digitar o nome (~30 segundos). Alegações do criador.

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
- **What it teaches:** "What Changed in Tech" parte 2: um ex-funcionário da Anthropic (Pietro) postou no X (24/nov) que o Claude sabota pesquisas em todas as etapas; um professor da UT Dallas rodou a mesma tarefa de código ~300 vezes mudando só se o Claude era informado de que o código treinaria outra IA — a qualidade caiu 25% nessa condição; com um conjunto maior de tarefas, a queda encolheu para 7% (insignificante para alguns). Alegações do criador, não verificadas — efeito fraco com amostra maior, nada acionável.
- **Merged from #263:** a pt.3 reel by the same creator repeats this claim, adding the condition "and nobody would check it"; its lesson is that task framing may change output quality. Numbers there are vaguer ("hundreds of tests") than the ~300 runs / −25% / shrinks-to-7% figures above.

### 185. Automação HVAC: quotes que se perseguem sozinhos (QUOTE) — @flowveo.automation
- **Source:** https://www.instagram.com/reel/Dg0HG9Xs7gP/
- **What it teaches:** HVAC automation case: US$38,000/month stuck in un-pursued quotes, nine service trucks, calls logged in GoHighLevel and retyped into Jobber. System built: each large quote follows up automatically and stops the second the client says yes. Creator's numbers. Pattern: CRM → operations integration + automatic follow-up with a stop condition (cf. Sellbird #59, n8n leads #211).
- **Gated info:** QUOTE **não recuperado** (re-checado 2026-12-12 ~00:37 e ~00:59 -03): a thread do @flowveo.automation só entregou itens Cinematic Skill (o de #168 e um segundo, diferente — registado como colisão de nome em #168); nenhum item QUOTE chegou. Sem follow.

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
- **What it teaches:** Pink dragon-like creature model on a Roblox-style baseplate, claimed made "in 30 min". Caption offers the method for a comment but gives no exact keyword, so no comment was posted and no method retrieved. Showcase only (cf. #41/#246).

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
- **What it teaches:** Claim that Claude Opus 5.5 generated a Sukuna "Fuga" fire-arrow VFX inside Roblox Studio. No prompt or workflow captured; creator claim, reproducibility unknown. Model-claim record: #337.

### 200. Pulsar: free macOS "show desktop" utility built with Claude — @juliendesigncraft
- **Source:** https://www.instagram.com/reel/Dg0dP8fuHfN/
- **What it teaches:** Pulsar, a free macOS "show desktop" utility claimed built with Claude, free on GitHub (link in bio; exact repo not captured).
- **Key takeaways:** Small native utilities as Claude-built, free-on-GitHub releases.
- **Useful for Claude Code:** Example scope for a weekend native-macOS utility build.

### 201. 25 Claude Code plugins list — mostly already covered (CLAUDE) — @finn.marketer
- **Source:** https://www.instagram.com/reel/Dg1FTbRolw1/
- **What it teaches:** "10X your Claude with free plugins": 25 Claude Code plugins, on-screen #01 Ponytail, #02 Agent Reach (both covered in #42/#71/#155), #03 **Unslop** — the only new name; the other ~22 stayed behind the gated list. The retrieved 25-plugins list is in #294.
- **Gated info:** NOT RECOVERED (2026-12-12 ~00:07 -03). CLAUDE commented twice (before/after temporarily following, per caption "follow me and comment CLAUDE"); thread stayed completely empty. Unfollowed and verified. Same @finn.marketer thread as the earlier unrecovered GAME item.

### 202. Meta's "IRL" app: AI search over real-world content — @ty.farrago
- **Source:** https://www.instagram.com/reel/DgzmY14vB7y/
- **What it teaches:** Meta's "IRL" app: AI search over real-world/local content. AI news; no developer tool taught. Awareness only.

### 203. Matchington Mansion match-3 business breakdown — @ayoships
- **Source:** https://www.instagram.com/reel/Dgk_ytsRvMY/
- **What it teaches:** Business/earnings breakdown of the match-3 game Matchington Mansion; all figures creator claims and **no specific numbers were captured**. Genre-economics context only (cf. #176).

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
- **What it teaches:** Roblox game devlog for a game built with AI assistance; no tools or workflow captured. Workflow/rules are in #106/#277.

### 208. Project Nomad: offline-first local AI computer/tools repo (nomad) — @artem.novitckii
- **Source:** https://www.instagram.com/reel/Dg1GjI0Brbf/
- **What it teaches:** Project Nomad, presented as an offline-first AI computer / local AI tools repo. No repo URL or tool list was captured on screen in this lot.
- **Key takeaways:** Another entry in the local/offline AI stack category (cf. Linger #189), pending the gated link list.
- **Useful for Claude Code:** Candidate local-AI reference once the gated repo link arrives; compare against #189.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). Keyword "nomad"; follow-gated — followed @artem.novitckii to unlock, retrieved, unfollowed (verified). Delivered pitch: offline survival computer, 20+ tools (maps, AI chat, Wikipedia, survival guides), no internet/cloud/subscription. Link: https://my.zernio.com/r/6b1cbc153367b1fc78a116c7/0

### 209. GPT-6.3 Astra benchmark + video-mode prompt pack (GPT63) — @stridejosh.ai
- **Source:** https://www.instagram.com/reel/Dg0lS5dBiUk/
- **What it teaches:** GPT-6.3 Astra benchmark/video-mode breakdown (claims record in #195; note the tension — #195 treats Astra as speculation, this reel links an "official launch post"). Reusable artefact: the prompt pack PDF with 5 copy-paste video-mode prompts; no benchmark numbers are actually transcribed in this section.
- **Gated info:** RECOVERED (2026-12-12 ~00:21 -03). GPT63 keyword; follow-gated — followed @stridejosh.ai, tapped "I am following", retrieved, unfollowed (verified). Benchmark Breakdown + Video-Mode Prompt Pack PDF: https://drive.google.com/file/d/11uJFyL1bM9DEq3VX0onwaWZr4jFkI_yI/view?usp=sharing — official launch post: https://openai.com/index/introducing-gpt-6-3-astra/ — "Free guide" button: https://my.zernio.com/r/6b1cbc436589ac1c9849f181/0

### 210. Roblox Studio build comparison: Human vs Gemini vs Claude — @dev.straw
- **Source:** https://www.instagram.com/reel/DgxyMhrx92v/
- **What it teaches:** Side-by-side Roblox Studio build comparison: human builder vs Gemini vs Claude. No prompt/workflow or outcome detail captured.

### 211. n8n Reddit lead-finding workflow (REDDIT) — @promptwithjonas
- **Source:** https://www.instagram.com/reel/Dgx28yeh4la/
- **What it teaches:** An n8n workflow ("Reddit robot") that monitors Reddit to find leads automatically.
- **Key takeaways:** n8n as the automation layer for social-listening/lead capture; the workflow itself is behind the gated link.
- **Useful for Claude Code:** Automation pattern for Pedro's projects; the retrieved link is the workflow offer page.
- **Gated info:** RECOVERED (2026-12-12 ~00:21 -03). Keyword REDDIT commented; DM in message requests retrieved in full, no follow needed. "Get the workflow" link: https://my.zernio.com/r/c1c9d47eae37d7e9b1a5eacb/0

### 212. Claude Code + Roblox Studio game-building workflow — @jaosalgado
- **Source:** https://www.instagram.com/reel/Dfe1AVct7Ro/
- **What it teaches:** Building a Roblox game with Claude Code connected to Roblox Studio; the specific bridge/tooling was not captured. Bridges are covered in #23 (ForgeGUI) and #339 (official Studio MCP); prompting rules in #277.

### 213. Local AI rig build — @liambuilds.ai
- **Source:** https://www.instagram.com/reel/DfsfjlBTP3D/
- **What it teaches:** A local AI hardware rig build; specs/costs not captured. Hardware comparison with figures is in #250; sizing rule in #164.

### 214. Context Mode for Claude Code: context-window/token saving — @justinmendez
- **Source:** https://www.instagram.com/reel/Dg0NVoZI3Hj/
- **Covered in #248:** Context Mode token/context saving — mechanism, benchmark and multi-tool support are there. Repo shown here: **mksglu/context-mode** (github.com/mksglu/context-mode as displayed), merged into #248.

### 215. Claude motion-design skill (PYNK) — @finn.marketer
- **Source:** https://www.instagram.com/reel/Dg1EvzcIuXQ/
- **What it teaches:** A Claude motion-design skill (PYNK); name/details were behind the gated reply and never arrived, so nothing transferable was captured. Motion-skills coverage: #115/#311/#356.
- **Gated info:** NOT RECOVERED (2026-12-12 ~00:21 -03). PYNK commented; the @finn.marketer thread (same as GAME/CLAUDE #201) stayed empty. Not following them.

### 216. Claude Code setup: agents/skills team (TEAM) — @finn.marketer
- **Source:** https://www.instagram.com/reel/Dg1ERzNIikd/
- **What it teaches:** A Claude Code agents/skills "team" setup (TEAM); composition was behind the gated reply and never arrived, so no components were captured. Team packaging is covered in #8/#30/#175; plugin lists in #71/#294.
- **Gated info:** NOT RECOVERED (2026-12-12 ~00:21 -03). TEAM commented; same @finn.marketer thread stayed empty. Not following them.

### 217. Rules for using AI before building in Roblox — @luisgroblox
- **Source:** https://www.instagram.com/reel/Dgz-UHXBmn7/
- **What it teaches:** Rules/guidelines for using AI before starting a Roblox build — the specific rules were not captured. The concrete ruleset is in #277 (game loop not code, one system per prompt, typed Luau).

### 218. App onboarding / software product lessons — @ayoships
- **Source:** https://www.instagram.com/reel/Dd1-6QVyOs8/
- **What it teaches:** App onboarding/software-product lessons from @ayoships (same creator as #183/#203); specific lessons not captured. Method-level coverage: #183 (one metric + replays), #398 (S.T.A.R.T. checklist).

### 219. Four Claude Code plugins incl. Cleanroom (PLUGINS) — @j.t.rivard
- **Source:** https://www.instagram.com/reel/Dg0oykix6-H/
- **What it teaches:** Four Claude Code plugins; the genuinely new name is **Cleanroom** (github.com/ClariSortAi/cleanroom as displayed). The other three are never named in the section.
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03, hidden requests; no follow). All four plugins sit on one free page with an install line each: https://www.graniteai.co/tools/claude-code-four-plugins?utm_source=instagram&utm_medium=dm&utm_campaign=claude-code-four-plugins-v2 — the bot also linked a Microsoft Store app for agents controlling an iPhone from Windows: https://apps.microsoft.com/detail/9n62x9j9kvt8?hl=en-US&gl=US

### 220. Claude + Gemini MCP connector (GEMINI) — @nocodealex
- **Source:** https://www.instagram.com/reel/DgbR4yaBlwE/
- **What it teaches:** An MCP connector linking Claude with Gemini so one can call the other; connector name/repo was behind the gated reply and never arrived. Cross-model patterns: #355 (local employee), #386 (Claude & Gemini voxel skill), #296 (multi-provider runtime).
- **Gated info:** NOT RECOVERED (2026-12-12 ~00:21 -03). GEMINI commented; no DM thread in inbox or requests on re-checks. No follow.

### 221. Five Claude skills for social media (SOCIAL) — @nick_saraev
- **Source:** https://www.instagram.com/reel/DgdprXevkLm/
- **What it teaches:** Social-media pipeline of five Claude skills: research trends → carousels → humanise copy → render video → schedule posts. Last30Days, Humanizer and HyperFrames are already covered (#71/#115/#130/#158); new names are **Postiz** (scheduling) and **instagram-agent-skill** — note this repo (serenakeyitan) differs from #104's Jakeschincariol/instagram-agent-skill; same name, apparently different projects, do not merge.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). SOCIAL keyword; follow-gated — followed @nick_saraev, retrieved, unfollowed (verified). Last 30 Days: https://github.com/mvanhorn/last30days-skill — Instagram Agent: https://github.com/serenakeyitan/instagram-agent-skill — Humanizer: https://github.com/blader/humanizer — Hyperframes: https://github.com/heygen-com/hyperframes — Postiz: https://github.com/gitroomhq/postiz-app — tutorial: https://youtu.be/zD0hZs8Zv1c

### 222. $20 Roblox ad test: cheap clicks seed discovery — @codybuildsgames
- **Source:** https://www.instagram.com/reel/De3TWTeytSo/
- **What it teaches:** A $20 Roblox ad test on the 24-hour budget option: 16k impressions, 1.6k clicks, 1.2k plays, ~$0.01/click (creator's figures). Argues small budgets plus a good thumbnail can seed algorithmic discovery.
- **Key takeaways:** Thumbnail quality + a tiny spend is presented as enough to test whether a Roblox game gets picked up.
- **Useful for Claude Code:** Launch/marketing reference if Pedro ships a Roblox game (cf. #203, #218).

### 223. Five Claude skills for premium websites (CAPRICHO) — @reidopromptt
- **Source:** https://www.instagram.com/reel/Dg0pP_kAxZ0/
- **What it teaches:** Five skills for premium websites: Impeccable, Taste Skill and UI UX Pro Max (already in #71; Taste also #3/#382), plus new **frontend-design** and **21st.dev components**. Warning: don't install all five at once — pick one design system, stacking has diminishing returns.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). CAPRICHO keyword; follow-gated — followed @reidopromptt, retrieved, unfollowed (verified). Kit: https://kit-design-ia-claude-code.vercel.app/ — "Kit 3 skills" also at https://reidoprompt.com/prompts/capricho/ : Impeccable (anti-generic-design laws, typography/spacing/colour/motion, audit commands), Emil Kowalski skill (when/why/how to animate, ease-out rules, never animate from scale(0)) and Taste Skill (reads the brief, sets dials DESIGN_VARIANCE / MOTION_INTENSITY / VISUAL_DENSITY, anti-slop rules), plus a ready-to-paste Claude Code command. Later deliveries from the same thread: https://caprichoai.com/prompts-gpt-imagem?utm_source=instagram&utm_medium=dm&utm_campaign=prompts_gpt_imagem and https://sophieinthesky.com/capricho (Telinha links from that thread are merged into #15). Older "5 links"/"Claude faxina" prompts were not recovered.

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
- **What it teaches:** Claim of an uncensored DeepSeek-V4-Pro-Qwen3.5-9B model (5.6 GB, credited to Md Ismail Sojal / @0x0SojalSec) running on a normal laptop, no cloud/subscription. Unverified creator claim; uncensored local app coverage is in #90.

### 228. Three open-source Claude Code alternatives: OpenCode, Cline, Goose (REPOSITÓRIO) — @uhenrique.ia
- **Source:** https://www.instagram.com/reel/Dg0NQI2tQCe/
- **What it teaches:** Three open-source Claude Code alternatives compared for terminal/IDE agent coding. New names here: **Cline** and **Goose**; OpenCode is already covered (#120/#186/#408).
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). REPOSITÓRIO keyword; delivered directly, no follow. https://github.com/anomalyco/opencode — https://github.com/cline/cline — https://github.com/aaif-goose/goose — PDF guide: https://my.zernio.com/r/6b1ca0c28d37f0d0d3e6e2b6/0

### 229. Qwen-SVG: editable SVG generation (QWEN) — @tism.maxxing
- **Source:** https://www.instagram.com/reel/Dgy9I9YO-QX/
- **What it teaches:** Qwen-SVG: a model that generates editable SVG vector graphics instead of raster images, from Qwen/Alibaba.
- **Key takeaways:** Vector-native generation means game/UI assets stay editable after generation.
- **Useful for Claude Code:** Potentially useful for icons/UI assets in game projects.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). Keyword QWEN; no follow needed. Repo (paper + demo files): https://github.com/QwenLM/Qwen-SVG

### 230. AI decompiling apps: protect your logic/APIs/secrets (BLA) — @thaynaafogaca
- **Source:** https://www.instagram.com/reel/Dg0fL07SI9Q/
- **What it teaches:** Warning that AI tools can decompile/dismantle an app to expose logic, APIs and secrets; keep secrets server-side. Vulnerability checklist is canonical in #25; named security skills in #370.
- **Gated info:** RECOVERED (2026-12-12 ~00:37 -03). BLA keyword; follow-gated — followed @thaynaafogaca, retrieved, unfollowed (verified). Guide: https://drive.google.com/file/d/1Zu72asF_Mk-a8UL7FHQLkUO4W9F_3xQp/view?usp=sharing

### 231. TITAN local/offline AI setup (TITAN) — @nocodealex
- **Source:** https://www.instagram.com/reel/DgwrxDKKAYt/
- **What it teaches:** "TITAN" local/offline AI setup pitch; details were behind the gated reply and never arrived, so no facts were captured. Local-AI coverage: #189/#208/#250.
- **Gated info:** NOT RECOVERED (2026-12-12 ~00:37 -03). TITAN commented; @nocodealex thread (same as GEMINI #220) stayed empty. No follow.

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
- **What it teaches:** Small desk robot companion displaying/reacting to Claude Code token/usage limits; no build detail captured. Same ambient-status impulse as #15 (phone panel) and #344 (DeskBuddy).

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
- **Coberto em #15:** PhoneBox/Telinha — painel de uso/limites do Claude num celular velho; guias PT fundidos em #15.
- **Gated info:** RECUPERADO (2026-12-12 ~00:59 -03). TELINHA; follow-gated — segui @reidopromptt só para destravar, recuperei, des-segui (verificado). Guia: https://reidoprompt.com/prompts/telinha/

### 244. Gemini Transcribe Live 1 & Transcribe 1 APIs — @wutronicai
- **Source:** https://www.instagram.com/reels/Dg01om6y-ST/
- **What it teaches:** Google's Gemini Transcribe Live 1 and Transcribe 1 audio-to-text APIs; creator claims #1 live-transcription accuracy and up to 8 hours of audio in one go. Claims are the creator's, not verified.
- **Key takeaways:** Long-form + live transcription as an API, if the claims hold.
- **Useful for Claude Code:** Candidate transcription backend for meeting/video pipelines; verify limits/pricing before relying on it.
- **Merged from #397:** Transcribe 1 details — claimed 100+ languages, custom vocabulary up to 1,000 terms, speaker diarisation and timestamps, surfaced in Google AI Studio.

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
- **What it teaches:** Context Mode (repo mksglu/context-mode, from #214): command output is sandboxed so only summaries enter context. Creator's benchmark: 281,261 bytes ≈70,000 tokens → 817 tokens (−99% claim); works with Claude Code, Codex, Gemini CLI and 8 more tools; runs locally/offline; 35,000 GitHub stars claimed. Figures are the creator's. Rival token-saving claims: TokenEconomizer −62% (#278), Caveman/Headroom (#71/#130/#155), RTK (#363); Graphify tested-and-skip (#108).
- **Gated info:** NOT RECOVERED (2026-12-12 ~01:19 -03). CONTEXT commented; no DM arrived by the final check. No follow.

### 249. VoiceStudio: local open-source ElevenLabs alternative (studio) — @itstundeanthony
- **Source:** https://www.instagram.com/reels/De1zlGniBQp/
- **What it teaches:** VoiceStudio, a free open-source local ElevenLabs alternative. Install flow: copy the install prompt from the repo into Claude Code, it installs, runs a hardware check, then downloads model packs. Claimed: voice cloning, voice design, dubbing, transcribing. Cf. Voicebox #323 (different tool, same category).
- **Gated info:** NOT RECOVERED — email-gated (2026-12-12 ~01:19 -03). "studio" keyword; bot demanded an email address. Nothing submitted, no follow, per Pedro's email rule.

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
- **Coberto em #111/#10:** vault do Obsidian como memória compartilhada — setup em #111, repos em #10. Deste reel: os **conectores oficiais do Obsidian para Claude, ChatGPT e outros**, pitch de trocar de IA sem recomeçar porque tudo vive numa pasta local que toda IA lê; setup em 3 passos, grátis.
- **Gated info:** RECUPERADO (2026-12-12 ~01:19 -03). BRAIN; follow-gated — segui @markeyoni só para destravar, recuperei, des-segui (verificado). Setup: https://wishtorise.com/brain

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
- **What it teaches:** Day 1 of a "$100,000 in 90 days with solo-built apps" challenge, at ~$700 (creator claims). The test is picking, not building: Claude reading app stores in 42 countries since August produced a free 62-page list. Revenue framing is marketing; the app-store-mining idea-selection workflow is the residue (cf. #398).
- **Gated info:** RECOVERED (2026-12-12 ~01:38 -03). "I'm in" keyword, hidden requests; follow-gated — followed @bryangula only to unlock, unfollowed (verified). Bot first demanded an email for the 62-page PDF (nothing submitted), then sent the playbook directly: https://bryangula.com/90

### 257. Inkling 2 Mini vs Qwen3.8-27B on DGX Spark at 128k context — @leo.mcallan
- **Source:** https://www.instagram.com/reels/DgbujzhxrcZ/
- **What it teaches:** Short cross-reference to #189 (Inkling 2 Mini in Linger). Adds benchmark numbers on a DGX Spark at 128k context vs Qwen3.8-27B: first token 29s vs 142s, writing speed 69 vs 51 tok/s; described as a "heretic" model. Figures are the creator's.
- **Key takeaways:** Inkling 2 Mini claimed much faster to first token and faster writing than Qwen3.8-27B in this setup.
- **Useful for Claude Code:** Local-model comparison data point alongside #250/#251.

### 258. Most AI automation is waste: automate one money workflow — @pichardorudd
- **Source:** https://www.instagram.com/reels/Dg1IOwPonAh/
- **What it teaches:** Most AI automation is waste: pick one workflow that already makes money (quotes, follow-ups), automate only that, measure before/after. No tool named; concrete instances in #185/#211.

### 259. Pixel FX: 244 code-based pixel-art effects for games (PIXEL) — @tunestechtips
- **Source:** https://www.instagram.com/reels/DfRNIWtDvx9/
- **What it teaches:** "Pixel FX" (pixelfx / patch-gg), a free pack of 244 pixel-art effects — fire, explosions, lightning, magic, weather, coins, chests. Each effect is code, not an image, so it can be recoloured/mirrored; sprite-sheet export for Godot/Unity; attacks are animated (wind-up, throw, freeze on hit, recover). A Claude skill generates new effects, watches them back and fixes them.
- **Key takeaways:** Procedural/code effects instead of sprite assets, with a generate-watch-fix skill loop.
- **Useful for Claude Code:** Directly relevant to game prototyping in Godot/Unity; the watch-and-fix skill pattern is reusable.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~01:19 -03). Keyword PIXEL commented; no DM had arrived at the final check. No follow made. Thread kept for re-check.
- **Merged from #98:** author is **Ape**; claimed **11k stars in 5 weeks**; effect categories also include ice and creatures, with variations and impact-timing control. (Star figure is the creator's.)
- **Merged from #321:** an earlier count of **232** effects (vs 244 here) at patch.gg/patch/pixel-effects; particles snap to whole pixels with palette/pattern rules.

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
- **Covered in #11:** CLI-Anything — point it at a program with no MCP/connector and it generates the Claude Code integration (canonical detail in #11). Deste reel (PT): exemplos Shortcut, Draw.io e LibreOffice; alegações do bot fundidas em #11.
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03, hidden requests). Follow-gated — followed @igao.ia only to unlock, retrieved, unfollowed (verified). Links are Manychat redirects, not direct repo URLs: GitHub https://manychat.com/l1/8bd5cce8a3b8c4bbebf0e51f0bd2dfe8 — tutorial https://manychat.com/l2/8bd5cce8a3b8c4bbebf0e51f0bd2dfe8 — community https://manychat.com/l3/8bd5cce8a3b8c4bbebf0e51f0bd2dfe8

### 263. Is Claude sabotaging your work? Coding-test quality drop claim — @monica.sophiaa2
- **Source:** https://www.instagram.com/reels/Dg1RLlKI70Z/
- **Covered in #184:** the same Claude-sabotage claim by the same creator — this is "pt.3" of the series and re-narrates the ex-Anthropic-employee + UT Dallas study more vaguely. Unique residue, merged into #184: the added condition "and nobody would check it", and the framing lesson that how a task is framed may change output quality.

### 264. 3D PRODUCT Blender rebuild skill, sneaker + Keychron examples — @omgluka
- **Source:** https://www.instagram.com/reels/Dgz12ktBnUa/ and https://www.instagram.com/reels/DgXraJksw4I/
- **Covered in #141:** the same @omgluka 3D PRODUCT skill — sneaker example, pass structure and email-gated outcome are merged there.

### 265. TRACE Act: AI models as licensed products, deployer liability (TRACE) — @bigibz1
- **Source:** https://www.instagram.com/reels/Dg1SX8cJ0Fi/
- **What it teaches:** The TRACE Act as presented by the creator: models become licensed products (like a car), training data gets disclosed, safety testing becomes mandatory before release, and in 47 states the deployer — not the developer or lab — is liable if a model harms someone. Creator claims passing it would give open models more protection, not less. Claims are the creator's, not verified.
- **Key takeaways:** Deployer-liability framing for anyone shipping AI features.
- **Useful for Claude Code:** Regulatory context only; verify the bill before citing any of it.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~01:38 -03). Keyword TRACE commented (verified); no @bigibz1 thread had arrived in inbox/requests/hidden at the final check. No follow made. Thread kept for re-check.

### 266. GPT-6.3 Astra makes a Roblox frog model: 6/10 (cross-ref) — @lucasmill.dev
- **Source:** https://www.instagram.com/reels/Dg1LW_kBONf/
- **What it teaches:** Negative GPT-6.3 Astra data point (claims record #195/#209): a Roblox frog model from scratch rated 6/10, "a solid C-" — proportions off, face barely readable, three tries to get something that did not crash Studio. No exact gated keyword, so no comment posted.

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
- **What it teaches:** GPT-6.3 Astra kart-racing game from one prompt: full track, drifting physics, lap timer, minimap, item boxes; handling floaty, claimed 60fps in the browser (creator figures; model claims unverified per #195).
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03). ASTRA keyword; follow-gated — followed @charliehills only to unlock, retrieved, unfollowed (verified). Astra guide: https://manychat.com/l1/3f9a1c7e2b4d4a8f9e0c1d2a3b4c5d6e — Setup guide: https://manychat.com/l2/3f9a1c7e2b4d4a8f9e0c1d2a3b4c5d6e — More builds: https://manychat.com/l3/3f9a1c7e2b4d4a8d9e0c1d2a3b4c5d6e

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
- **What it teaches:** Five GitHub repos claimed to scan, patch and monitor AI-built websites for free — the repo names were behind the gated list and never arrived, so nothing was captured. Checklist canonical in #25; named security skills in #370.
- **Gated info:** NOT RECOVERED (2026-12-12 ~01:33 -03). "security" keyword commented; no reply arrived. No follow.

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
- **What it teaches:** TokenEconomizer, a Claude Code plugin with on-screen claim "-62% tokens" (creator figure; no caption, no gate, no repo captured). Rival token-saving claims are collected in #248.

### 279. Seven Claude skills ranked S to C tier (RANK) — @pedrobarros.ia
- **Source:** https://www.instagram.com/reels/DgYxmyCv5FK/
- **What it teaches:** Seven Claude skills ranked S to C (PT): S is "the one that writes code like you", C is "the one that only decorates prompts"; no skill is named in the section. Plugin/skill index: #71/#294.
- **Gated info:** RECOVERED (2026-12-12 ~01:33 -03). RANK keyword; follow-gated — followed @pedrobarros.ia only to unlock, retrieved, unfollowed (verified). The 7 skills: https://manychat.com/l1/9d8c7b6a5f4e43d2c1b0a9f8e7d6c5b4

### 280. Paris rebuilt in Roblox: Eiffel Tower, Seine, 40k parts — @scrim_clipper
- **Source:** https://www.instagram.com/reels/Dg1Q-ZgNtse/
- **What it teaches:** Paris rebuilt in Roblox — Eiffel Tower, Seine, Haussmann buildings — claimed 3 weeks and 40k parts, shown in a flyover. Tour link in bio.
- **Key takeaways:** Large-scale city build as a Roblox showcase piece.
- **Useful for Claude Code:** Roblox building reference; part-count scale data point.

### 281. AI engineer vs vibe coder: testing/debugging/automation (ENGINEER) — @nuhushaik
- **Source:** https://www.instagram.com/reels/DfGxiB0xBXQ/
- **What it teaches:** "AI engineer" vs "vibe coder" framing: the engineer side is testing, debugging and automation rather than prompt-only coding. Discipline coverage: #24 (scope), #85 (harness pruning), #352 (polish checklist).
- **Gated info:** RECOVERED (2026-12-12 ~01:55 -03). ENGINEER keyword; follow-gated — followed @nuhushaik only to unlock, retrieved, unfollowed (verified). Guide: https://manychat.partnerlinks.io/3j1n7k6m3z3h

### 282. Folder structure over agents: RinDig/icm-architect skill — @lostandlucky
- **Source:** https://www.instagram.com/reels/Dg1XhPnBl7M/
- **What it teaches:** Argues agents are a waste compared with folder structure (creator claim: Anthropic cares more about folder structure than agents). Repo **RinDig/icm-architect** (on-screen 2.4k stars, MIT — creator figures), a skill that designs a process into an ICM workspace folder structure. Also listed in #158. No gated keyword ("just Google it"). Cf. CLAUDE.md habits #9, APP-MAP #117.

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
- **What it teaches:** Unverified creator claim that Claude helped solve the Riemann Hypothesis, framed as the second of seven Millennium problems solved in 26 years; the reel explains primes. No gated keyword, no artefact — none until independently verified.

### 288. G0DM0D3 repo claims to remove AI restrictions (LINK) — @guilhermemorais.ia
- **Source:** https://www.instagram.com/reels/Dg1Qf-Px69V/
- **What it teaches:** G0DM0D3, a free repo/extension claimed to remove AI restrictions ("modo Deus do Claude") and answer previously refused questions (creator claim, PT). Uncensored-tool coverage: #90; awareness only.
- **Gated info:** NOT RECOVERED (name/WhatsApp-gated, 2026-12-12 ~02:12 -03). LINK keyword; DM button led to https://central-material-gmia.vercel.app/resgate demanding name + WhatsApp. Nothing submitted, abandoned.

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
- **Covered in #330:** OpenGame — repo, install, templates and caveats are there. Deste reel, fundido em #330: docs.opengame.io, works with Claude Code/Codex/Cursor/OpenCode, Node 18.17+ as shown (conflicts with #330's 22.18+), games in under a day with some at 20k+ players (creator claim), press Create + paste a prompt. No gated keyword.

### 292. Fable 5.2 knight with vs without tools in WASD Engine — @wasdengine
- **Source:** https://www.instagram.com/reels/DgLLF4FO9Zu/
- **Covered in #142:** WASD Engine — the knight with/without-tools A/B from this reel is merged there (wasdengine.com). No gated keyword.

### 293. SleepyToken overnight Claude Code runs, Paid Overage tip (SLEEPY) — @stridejosh.ai
- **Source:** https://www.instagram.com/reels/Dgy7bMohc42/
- **Covered in #165:** sleepytoken overnight runs — the Paid Overage OFF tip and guide link from this reel are merged there.
- **Gated info:** RECOVERED (2026-12-12 ~01:55 -03). SLEEPY keyword; follow-gated — followed @stridejosh.ai only to unlock, retrieved, unfollowed (verified). Guide: https://drive.google.com/file/d/15AmuLDKaoo1fkwxiYlys12KtNMXEEB1K/view?usp=sharing

### 294. 25 Claude plugins list with retrieved links (SKILL) — @igao.ia
- **Source:** https://www.instagram.com/reels/DgQzgWEvVXb/
- **What it teaches:** 25 GitHub Claude plugins (PT). Named examples Ponytail, Unslop and Agent Reach are already covered (#42/#71/#155/#201); **Elephant Goldfish** is the only truly new name (no description captured) and Claude Code Setup is already in #2/#350. Supersedes #201 because this list was retrieved.
- **Gated info:** RECOVERED (2026-12-12 ~01:55 -03). SKILL keyword; follow-gated — followed @igao.ia only to unlock, retrieved, unfollowed (verified). Links as shown: https://github.com/igao-ia/25-plugins-claude , https://igao.notion.site/25-plugins-claude , https://drive.google.com/file/d/1IgAo25PluginsClaude/view?usp=sharing

### 295. App-performance toolkit: 8 prompts for RAM/battery/thread leaks (APP) — @breakingbreach
- **Source:** https://www.instagram.com/reels/DfMYnLZyQOE/
- **What it teaches:** App-performance toolkit of 8 prompts (creator claim: 32 GB-RAM phones run smooth while 16 GB ones lag because apps leak): memory leaks, background battery drain, thread/pool tuning, image pipelines, cold start, ANR/jank, thermal throttling, low-RAM devices. The 8-topic list is the residue; toolkit itself not recovered.
- **Gated info:** NOT RECOVERED (2026-12-12 ~02:12 -03). APP keyword commented; thread still empty on two checks.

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
- **What it teaches:** On-screen "ONE PROMPT ANIMATION / CLAUDE OPUS 5.5" claim over a Roblox Studio animation demo; caption only "#roblox". No workflow captured, model name unverified (cf. #122, #337). No gated keyword.

### 299. "Stop prompting. Engineer context." — @noblencore
- **Source:** https://www.instagram.com/reels/Dg1d9-4tssy/
- **What it teaches:** Day 110 of building in public: "Stop prompting. Engineer context." — giving the AI the right context/files beats prompt tweaking. No gated keyword; concrete context habits are in #9/#111/#117.

### 300. Magnitude: run big open models locally, connect Claude Code (LOCAL) — @ricky_sigmaflowai
- **Source:** https://www.instagram.com/reels/Dg1UvSGtKVR/
- **What it teaches:** "Magnitude" (magnitudedev/magnitude, magnitude.dev): claimed open-source tool to run big open models locally on your own PC (on-screen RTX 5090, ~9.5 tok/s shown) and connect Claude Code to it.
- **Key takeaways:** Local-model backend for Claude Code.
- **Useful for Claude Code:** Worth testing if Pedro has suitable GPU hardware.
- **Gated info:** RECOVERED (2026-12-12 ~02:12 -03). Keyword LOCAL; follow-gated — followed @ricky_sigmaflowai only to unlock, retrieved, unfollowed (verified). Guide: https://sigmaflowai.com/en/vault/run-big-open-models-on-your-pc
- **Merged from #333:** mechanism — GPU+RAM+SSD work together; MoE expert prefetching loads experts just in time, so huge models run without an expensive GPU.

### 301. Solo-dev pixel-art dark-fantasy indie game showcase — @codexvelmor
- **Source:** https://www.instagram.com/reels/Dg0tN7_R0K2/
- **What it teaches:** Solo-dev pixel-art dark-fantasy indie game (link in bio); on-screen "What one person can build with consistency" over top-down pixel-art combat. No gated keyword.
- **Key takeaways:** Solo-dev scope/consistency showcase.
- **Useful for Claude Code:** Indie game inspiration only.

### 302. Parallel Claude sessions workflow, Skool community pitch (BUILD) — @ronankeepitreal
- **Source:** https://www.instagram.com/reels/Dg0-NCspi76/
- **Covered in #9:** parallel Claude sessions — no new technique shown here beyond #9. Residue: pitches the "Brick by Brick" Skool community.
- **Gated info:** RECOVERED (2026-12-12 ~02:12 -03). BUILD keyword; follow-gated — followed @ronankeepitreal only to unlock, retrieved, unfollowed (verified). Link: https://www.skool.com/brickbybrick/about

### 303. Kimi K3.1 Pro model claim — @mr.eflow
- **Source:** https://www.instagram.com/reels/De4zMX6OP_1/
- **What it teaches:** Kimi K3.1 Pro model claim (Kimi K3 already in #251); on-screen demo/benchmarks unverified. No gated keyword.

### 304. Heretic: decensor open LLMs (OPEN) — @smarthhmalhotraa
- **Source:** https://www.instagram.com/reels/Dg1UiLHxIgz/
- **What it teaches:** Heretic (**p-e-w/heretic** on GitHub), claimed tool to remove refusals/censorship from open LLMs. Uncensored coverage: #90 (app), #288 (G0DM0D3); awareness only, unverified.
- **Gated info:** RECOVERED (2026-12-12 ~02:12 -03). OPEN keyword; follow-gated — followed @smarthhmalhotraa only to unlock, retrieved, unfollowed (verified). Guide doc: https://docs.google.com/document/d/10lRUCU0UVQym8YT-v5KVLN_BMilFDUg3/edit

### 305. OpenMotion: code-to-video launch tool, email-gated guide (OPEN) — @founderdrew
- **Source:** https://www.instagram.com/reels/Dg1KsIyRtd0/
- **What it teaches:** OpenMotion (ranked #8 in #115 at 19,237 stars): open-source code-to-video/launch-video tool — open-design.ai/motion, DeepSeek Harness, BYOK shown on screen; claims free launch/motion videos from code.
- **Gated info:** NOT RECOVERED (email-gated, 2026-12-12 ~02:12 -03). OPEN keyword; follow-gated — followed @founderdrew only to unlock, received https://thedebrief.ai/resources, an email-gated library; nothing submitted, abandoned, unfollowed (verified).

### 306. ECC for Claude Code: 64 agents / 261 skills claim — @yan.gsouza
- **Source:** https://www.instagram.com/reels/DggFRN3sG34/
- **Covered in #8:** ECC / everything-claude-code — identical claimed figures (64 agents / 261 skills / 84 commands & hooks) and the context-bloat caution are already there; also named in #71's CODE row. This PT reel (@yan.gsouza) adds no new fact; no comment keyword seen.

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
- **What it teaches:** Motion-graphics/design repos for Claude/agents; the list was gated behind GO and never arrived, so no names were captured. Motion-repo coverage: #115/#373.
- **Gated info:** NOT RECOVERED (2026-12-12 ~02:12 -03). GO keyword commented; thread empty, nothing in message requests.

### 310. "Earth Online": 3D interactive Earth built with AI — @ziwen.ch
- **Source:** https://www.instagram.com/reels/Dg0pxjSCoHl/
- **What it teaches:** "Earth Online": claimed 3D interactive Earth/web experience built with AI (on-screen globe UI). No gated keyword.
- **Key takeaways:** AI-built 3D globe web experience.
- **Useful for Claude Code:** Web-3D inspiration for Pedro's projects.

### 311. Claude MC Toolkit: motion graphics with Claude (motion) — @siddhantt.ai
- **Source:** https://www.instagram.com/reels/DeEmzj3z0Wb/
- **What it teaches:** "Claude MC Toolkit" — free guide/toolkit for motion graphics and video editing with Claude (creator claim); the toolkit is a Notion page. Motion-skills landscape: #115/#356/#373.
- **Gated info:** RECOVERED (2026-12-12 ~02:29 -03). "motion" keyword; follow-gated — followed, retrieved, unfollowed (verified). Toolkit: https://siddhantt.notion.site/claude-mc-toolkit ; upsell "AI Creator System": https://siddhanttagrawal.gumroad.com/l/ai-creator-system (not bought).

### 312. Storytelling framework checked by Claude — @bart.explains.ai
- **Source:** https://www.instagram.com/reels/Dgm6jxOgfV2/
- **What it teaches:** Short-form storytelling framework; use Claude to check/rewrite a script against hook/structure rules before filming. Named framework coverage: #161 Story Loop. No gated keyword.

### 313. Claude + Blender 3D content system, 9 skills / 5 agents (SYSTEM) — @doagenticly
- **Source:** https://www.instagram.com/reels/Dgy-3_vhAL9/
- **Covered in #81:** same creator's Claude + Blender system — the SYSTEM gate delivers the same Neon Alley guide recorded there, no new material. New pitch only: "9 skills + 5 agents for 3D content production" (creator claims).
- **Gated info:** RECOVERED (2026-12-12 ~02:29 -03). SYSTEM keyword; follow-gated — followed, retrieved, unfollowed (verified). Guide: https://drive.google.com/file/d/13dLTlG8NDBnXpFYmp6iSlKgNsfkBZOW2/view?usp=drivesdk (same file as #81); upsell doagenticly.com/shop (not bought).

### 314. Five Claude Code skills: Hallmark, Ponytail, Impeccable, Pocock, Cloudflare audit (SKILLS) — @maxcarrau.ia
- **Source:** https://www.instagram.com/reels/DgaOcbBwtUM/
- **What it teaches:** Five Claude Code skills; new names are **Hallmark** (design without the AI look — occurs nowhere else in this file) and the **Cloudflare security-audit skill** (fuller coverage in #370). Ponytail (DietrichGebert/ponytail), Impeccable and Matt Pocock's skills are already covered (#42/#71/#155/#223).
- **Gated info:** NOT RECOVERED (WhatsApp-gated). SKILLS keyword; follow-gated — followed, bot sent https://lp-perfil.pages.dev/?kw=SKILLS demanding a WhatsApp number; nothing submitted, unfollowed (verified).

### 315. AI vs ML vs Deep Learning basics — @aiengineeringnotes
- **Source:** https://www.instagram.com/reels/Dg1SdSDNHiX/
- **What it teaches:** AI, ML and Deep Learning explained as nested fields, simply. Beginner taxonomy only; nothing actionable. No gated keyword.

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
- **Merged from #404:** Anthropic published its internal FDE training as **11 courses**.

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
- **What it teaches:** Hand-drawn/sketch-style game effect; caption says it is simpler than it looks. No tool/link captured, no gated keyword. Visual-style reference only (cf. #343).

### 321. 232 open-source pixel-art effects, Claude writes the code — @patch_gg
- **Source:** https://www.instagram.com/reels/DgTtfWuB5-a/
- **Covered in #259:** same pixelfx/patch-gg pack — this reel's count is **232** effects (vs 244 in #98/#259; version difference, preserve both), link patch.gg/patch/pixel-effects, particles snap to whole pixels with palette/pattern rules. No gated keyword.

### 322. Remaking a Roblox game with Claude Code — @marcelwilliams
- **Source:** https://www.instagram.com/reels/Dg0bmvAzTAW/
- **What it teaches:** Remaking a Roblox game with Claude Code; repo link in caption on his GitHub (exact path not captured). No gated keyword. Workflow/rules: #106/#277; lighting: #73.

### 323. Voicebox: free local open-source voice cloning/TTS (VOICEBOX) — @gitgemvault
- **Source:** https://www.instagram.com/reels/Dg08mwah2S8/
- **What it teaches:** Voicebox — free, local, open-source voice cloning/TTS; clone a voice from a short sample, runs locally (creator claims). Different tool from VoiceStudio (#249), same category.
- **Gated info:** NOT RECOVERED (2026-12-12 ~02:29 -03). VOICEBOX keyword commented; thread still empty, no follow.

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
- **Covered in #15:** PhoneBox again (guides in #15/#243). Unique here: widget naming — Watchman (live heat/memory/GPU on the phone), Bouncer (tap a frozen app to kill it), assistant (task-done pings + tap Allow/Deny), night shift (desk clock); "130+ widgets" claim vs #15's 120+ (both creator claims); commenter ersinkoc wrote "Oh my project", suggesting authorship.
- **Gated info:** NOT RECOVERED (2026-12-12 ~02:44 -03). PHONE keyword; followed only to unlock, thread stayed empty, unfollowed and verified not following.

### 328. api-anything: turn any website into an agent API — @charles.zhengg
- **Source:** https://www.instagram.com/reels/DeON0MOB5oi/
- **What it teaches:** An "api-anything" skill/repo (on screen: skills/api-anything with AGENTS.md/INSTALL.md) that turns any website into an API for your agents by reverse-engineering the site's network traffic: give the prompt to your agent, tell it which API to reverse-engineer, with browser access enabled first. Creator claims: converting browser actions to API calls cuts agent task time/cost ~50% (on-screen benchmark, median of 5: Google Flights 12.9s→8.4s for 1 date, 41.6s→21.1s for 5 dates), avoids paying for APIs (LinkedIn/Reddit named); repo via link in bio.
- **Key takeaways:** Capture-once/replay-as-API pattern for agent browser workflows.
- **Useful for Claude Code:** High for agent automation, with obvious terms-of-service/legality caution on LinkedIn/Reddit-style use. No gated keyword (link in bio, not chased).

### 329. ForgeGUI MCP for Roblox again — @azamizami1109
- **Source:** https://www.instagram.com/reels/Dg1TyNLNH-b/
- **Covered in #23:** ForgeGUI MCP for Roblox — setup is there; official alternative in #339. Unique here: pitch includes animations + UI design, night/UFO scene shown; no install link or steps in caption. No gated keyword.

### 330. OpenGame (nexu-io): remixable 3D game templates for agents — @aiwithbibek
- **Source:** https://www.instagram.com/reels/DgX3pnmNxzX/
- **What it teaches:** Cross-reference to #291 (OpenGame prompt-to-game): this reel names the open-source repo — OpenGame plugs into Claude Code, Codex, DeepSeek, Gemini and others; remix a whole 3D game (physics included) from 25 templates, swapping characters/art/music without breaking the rules; automated logic checks, balance simulation and headless playtests; export single-file 9:16 playable ads. Caveats: only a few days old, bring your own agent and API keys; Three.js 3D; Node 22.18+. Repo: https://github.com/nexu-io/opengame — install: `npx skills add https://github.com/nexu-io/opengame/tree/skills --skill opengame`.
- **Key takeaways:** Template-remix + automated playtest/balance loop for agent-built games; maturity is the risk.
- **Useful for Claude Code:** Very high for game dev with Claude Code if it holds up. No gated keyword (links given openly).
- **Merged from #291:** docs at docs.opengame.io; press Create, paste a prompt; games in under a day, some claimed 20k+ players; works with Claude Code/Codex/Cursor/OpenCode (union with the list above); **Node 18.17+ shown there vs 22.18+ here — discrepancy preserved, verify before installing**.

### 331. Why Claude edits "feel AI": motion, sound, real UI — @withian.t
- **Source:** https://www.instagram.com/reels/DfLyXqDMoDR/
- **What it teaches:** Why Claude edits "feel AI" (motion graphics with Claude, Codex and @paper.design) and three fixes: teach it motion principles; give it a real sound library instead of synthesised SFX (stack in #172); connect OBS so it records the real interface instead of fake UI. Motto: "Outsource execution, don't outsource creative direction." No gated keyword.

### 332. Openverse + Earshot SFX stack again (SFX) — @markpyvo
- **Source:** https://www.instagram.com/reels/Dg1fRPeBxuA/
- **Covered in #172:** same Earshot/sfxwright/Openverse stack, licensing caveats there. Unique here: "~5M free sounds" phrasing and the placement tool heard as "Real SFX" (likely sfxwright — uncertainty preserved).
- **Gated info:** NOT RECOVERED (email-gated, 2026-12-12 ~02:44 -03). SFX keyword; followed only to unlock, clicked "Send Link", bot demanded an email; nothing submitted, abandoned, unfollowed and verified not following.

### 333. Magnitude again: MoE expert prefetching (cross-ref #300) — @kernel.cast
- **Source:** https://www.instagram.com/reels/Dg1ScC-MSay/
- **Covered in #300:** Magnitude — the MoE expert-prefetching mechanism from this reel is merged there. No repo link in caption; performance claims unverified. No gated keyword.

### 334. CLI-Anything again: Claude drives software with no connector (MCP) — @yanraupp
- **Source:** https://www.instagram.com/reels/DgWzSWcTgrq/
- **Covered in #11:** CLI-Anything again, nothing new captured beyond #11 (see also #262).
- **Gated info:** Keyword MCP, but comments are off on the reel, so it could not be posted; not recovered.

### 335. AI logo process, 28 brands/week claim (logo) — @itstundeanthony
- **Source:** https://www.instagram.com/reels/DewoEZSI3Ww/
- **What it teaches:** AI-assisted logo/branding process; creator claims 28 brands/week and free tooling (unverified). Design-skill substance: #223/#314.
- **Gated info:** NOT RECOVERED — email-gated. "logo" keyword posted, bot "Yes" clicked, then it demanded an email; nothing submitted, per Pedro's email rule.

### 336. Claude Code agent-team setup, star-count claims (TEAM) — @kevin_buildswithai
- **Source:** https://www.instagram.com/reels/Dg1dA2HNt3A/
- **What it teaches:** Claude Code agent-team setup; creator cites GitHub star figures 183,029 vs 157,596 (unattributed to named repos, unverified). No components named; team packaging covered in #8/#175.
- **Gated info:** NOT RECOVERED (2026-12-12 ~03:00 -03). Follow-locked — followed only to unlock, TEAM keyword posted, no DM arrived, unfollowed and verified not following.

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
- **What it teaches:** A Claude web-design setup exists (detail confirmed from the thread at deletion check, 2026-12-12 ~03:05 -03); no detail recovered. Design skills: #223/#314.
- **Gated info:** NOT RECOVERED — email-gated. CRAFT keyword posted, bot "Yes" clicked, then it demanded an email; nothing submitted, per Pedro's email rule.

### 347. xQc vibe-coding Roblox with Claude: prompt-quality lesson — @level5esper
- **Source:** https://www.instagram.com/reels/Dg1A4hDhVuI/
- **What it teaches:** Streamer xQc vibe-coding a Roblox game with Claude; lesson drawn is prompt quality driving output quality (concrete rules in #277). No gated keyword.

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
- **Covered in #2:** Claude Code Setup plugin (scans codebase, recommends hooks/skills/subagents/MCP servers) — description there; this reel's "official" claim and links are merged into #2.
- **Gated info:** PLUGIN keyword posted; retrieved https://go.nicksaraev.com/claude-code-setup-plugin and https://go.nicksaraev.com/claude-code-setup-plugin-github (corrected 2026-12-12 ~03:05 -03 from the thread itself before deletion). Follow/unfollow verified.

### 351. Agent Reach again, generic guide payload (agent) — @itstundeanthony
- **Source:** https://www.instagram.com/reels/De9oszIIQ4V/
- **Covered in #42/#71:** Agent Reach again (also #201/#294); nothing new about the tool itself. Only artefact: a generic "Fact or Hype" PDF guide.
- **Gated info:** "agent" keyword posted, "Send it to me" clicked, follow-locked — followed only to unlock, clicked "Done I followed", retrieved https://assets.zyrosite.com/Ac6L0mB8M9hG8oGp/fact-or-hype-pdf-guide-dc2Qb6TjZg9y0Y6w.pdf . Unfollowed, verified not following.

### 352. 9 ways a vibe-coded app breaks / polish checklist (POLISH) — @lincolndevine
- **Source:** https://www.instagram.com/reels/DgXlqFrBbbG/
- **What it teaches:** "9 ways a vibe-coded app breaks" polish checklist — the checklist itself was email-gated and never recovered, so no items to compare against #25's 20 flaws or #295's performance prompts.
- **Gated info:** NOT RECOVERED — email-gated. Followed only to unlock, POLISH keyword posted, "Following" clicked, then it demanded an email; nothing submitted. Unfollowed, verified not following.

### 353. Claude pet artist: photo to desktop-pet sprite strip (PURR) — @nocodealex
- **Source:** https://www.instagram.com/reels/Dgz5vDQhUIc/
- **What it teaches:** A Claude "pet artist" that turns a photo into a sprite strip with frame numbers, producing a desktop pet for Mac/Windows/Linux; free/open-source claim, with a pixel-art quality catch.
- **Useful for Claude Code:** Sprite-generation pipeline idea for games/desktop toys.
- **Gated info:** Followed only to unlock, keyword PURR posted, no DM yet (2026-12-12 ~03:00 -03), unfollowed and verified not following. Thread kept for re-check (same @nocodealex thread as GEMINI #220 / TITAN).

### 354. Free 77-chapter game-dev manual for AI (GAME) — @ctrlzife
- **Source:** https://www.instagram.com/reels/DfdAMRISFvs/
- **What it teaches:** Free game-dev manual written for AI agents (creator claim: 77 chapters), covering Godot/Unity/Unreal/Cocos/Phaser, MIT-licensed claim (corrected detail from the thread, 2026-12-12 ~03:05 -03). The skills repo it installs is canonical in #1 (Apache-2.0 there — licence claims likely differ between manual and skills repo; flag, don't merge).
- **Gated info:** GAME keyword posted; retrieved in hidden message requests (corrected links from the thread itself before deletion, 2026-12-12 ~03:05 -03): https://github.com/gamedev-skills/awesome-gamedev-agent-skills and https://github.com/ctrlzife/gamedev-skills-manual; install via `npx skills add gamedev-skills/awesome-gamedev-agent-skills` (see #1).

### 355. Claude as boss, local Qwen3/Haiku as employee (ANIMATE) — @okaashish
- **Source:** https://www.instagram.com/reel/DfuNtfIv3DH/
- **What it teaches:** Claude as "boss" delegating code generation to a **local** Qwen3/Haiku "employee" model to cut token spend (creator claim). Cost-routing pattern cf. #171 Advisor mode; the local-model employee is the difference.
- **Gated info:** ANIMATE keyword posted; follow-to-unlock, retrieved https://aashishpahwa.com/bio/guides/claude-boss-local-model-code ; unfollowed. Thread also held a WhatsApp channel link (daily AI tips): https://whatsapp.com/channel/0029Vb7KyCPDzgTJtKYgZs2Z (recorded 2026-12-12 ~03:28 -03, not joined).

### 356. 6 Claude Code animation skills, Reels without footage (titanic) — @artem.novitckii
- **Source:** https://www.instagram.com/reel/DgiIYlzAJ4d/
- **What it teaches:** Six Claude Code animation skills for making Reels without footage, demoed as a Titanic map/breakdown.
- **Useful for Claude Code:** Code-driven short-video animation skills; compare #126/#157/#168.
- **Gated info:** Keyword titanic posted; follow-to-unlock, retrieved https://novitckii.com/resources/animation-skills/ (repo artemnovitckii/claude-animation-skills); unfollowed. Second button 'the other 4' leads to https://novitckii.com/resources/animation-styles/ (5 more animation skills: /low-poly, /minecraft, /zach-3d-films, /kurzgesagt, /dan-koe; install: git clone https://github.com/artemnovitckii/claude-animation-skills, or /plugin marketplace add artemnovitckii/claude-animation-skills then /plugin install animation-skills@animation-skills) — recorded 2026-12-12 ~03:28 -03.
- **Merged from #45:** an earlier reel by the same creator offered the bundle as *seven* free AI/animation/motion skills via "comment 'animate'" — count differs from the six skills + five styles here; treat the repo as the source of truth.

### 357. Godot multiplayer game built with Claude — @snagsters
- **Source:** https://www.instagram.com/reel/Dg0lFWNonXh/
- **What it teaches:** A Godot multiplayer game built with Claude; multiplayer angle only, no tooling captured (Godot coverage: #48/#61/#119). No gated keyword.

### 358. Self-hosted apps replacing subscriptions (APPS) — @shanecodes
- **Source:** https://www.instagram.com/reel/Dg1BSDJxDnC/
- **What it teaches:** Self-hosted apps as replacements for paid subscriptions.
- **Useful for Claude Code:** Self-hosting shortlist to evaluate.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03; corrected list verified on thread re-check ~03:50 -03, superseding an earlier inconsistent capture). Keyword APPS; follow-gated — followed @shanecodes.mp4, clicked "I'm following", unfollowed (verified). Seven free open-source self-hosted alternatives: PocketBase https://pocketbase.io (backend in one file), Better Auth (login), Umami (analytics), Coolify (self-hosting), GlitchTip (error tracking, Sentry alt), Penpot (design, Figma alt), Documenso (e-signatures, DocuSign alt).

### 359. Vibe-coded Mario-style game (Mario) — @patsunrick
- **Source:** https://www.instagram.com/reel/DftqGuBu6Zz/
- **What it teaches:** A vibe-coded Mario-style platformer game; no other detail captured.
- **Gated info:** Mario keyword posted; thread empty, no reply (2026-12-12 ~03:24 -03).

### 360. Agent debugging skill (debug) — @youraveragetechbro
- **Source:** https://www.instagram.com/reel/DgaT6nDxSn-/
- **What it teaches:** A debugging skill for coding agents (Thomas Kim).
- **Useful for Claude Code:** Structured agent-debugging workflow to try.
- **Gated info:** Keyword debug posted; retrieved https://github.com/YourAverageTechBro/agent-debugging-skill

### 361. ZAYA / Zyphra model guide (ZAYA) — @ai.uprise
- **Source:** https://www.instagram.com/reel/Dg1Mvn4pqkp/
- **What it teaches:** Guide to the ZAYA/Zyphra model; benchmark figures are creator claims, unverified.
- **Gated info:** ZAYA keyword posted; retrieved https://aiwaverider.com/posts/2aaa67b5-ee20-4471-805e-d92b9ada692e

### 362. Roblox development showcase — @schirostudio
- **Source:** https://www.instagram.com/reel/DeRUFhGsS8W/
- **What it teaches:** Roblox development showcase; nothing beyond existence captured. See official Studio MCP #339. No gated keyword.

### 363. RTK / Graphify / UI UX Pro Max token-saving tools (RTK) — @jackroberts___
- **Source:** https://www.instagram.com/reel/DgVGytXJ-8N/
- **What it teaches:** Token-saving pitch naming **RTK** (the only new name; no link recovered), Graphify (tested, verdict skip — #108 stands) and UI UX Pro Max (#71/#223). Token-saving claims collected in #248.
- **Gated info:** RTK keyword posted; follow-to-unlock, unfollowed (verified); guide button was a broken Manychat redirect — no usable link recovered.

### 364. Vibe-coding a game — @theonlinelea
- **Source:** https://www.instagram.com/reel/Dg0NicFx6J3/
- **What it teaches:** Vibe-coding a game end to end; claim only, no tooling captured. No gated keyword.

### 365. ZERO REALM game development — @zerobookai
- **Source:** https://www.instagram.com/reel/Dg1VSGbhawN/
- **What it teaches:** Development of the game ZERO REALM; name only, no tooling captured. No gated keyword.

### 366. 5 Claude skills list (SKILLS) — @casadoclaude.ia
- **Source:** https://www.instagram.com/reel/DfVBpCZDHxR/
- **What it teaches:** A list of five Claude skills; names not captured, list gated and never recovered — no dedupe possible. Skill index: #71/#294.
- **Gated info:** SKILLS keyword posted; follow-to-unlock, unfollowed; "Acessar Agora" button was a broken Manychat redirect — no usable link recovered.

### 367. Opus 5.5 motion graphics, GTA 6 example (MOTION) — @santi.siciliano
- **Source:** https://www.instagram.com/reel/DgEKFEgh0sN/
- **What it teaches:** Claude Opus 5.5 generating motion graphics, GTA 6 framing with on-screen "$3,790,000,000 / 15,000 years" figures (creator framing). Model record: #337; motion coverage: #79/#356. Unique artefact: the gated tutorial.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03). MOTION keyword; retrieved https://youtu.be/RXviuqnoVqI

### 368. Anthropic Claude Corps programme (JOB) — @ai.with.raiyan
- **Source:** https://www.instagram.com/reel/Dg0rsVHvps0/
- **What it teaches:** Anthropic's Claude Corps, pitched as $85,000 over 12 months (creator claim). Caption source: anthropic.com/claude-corps.
- **Useful for Claude Code:** Career/programme lead for Pedro; verify terms on Anthropic's page, not the reel.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03). Keyword JOB; follow-gated — followed, clicked "I'm following", retrieved https://www.anthropic.com/claude-corps , unfollowed (verified).

### 369. Claude + FreeLLMAPI token claims (billion) — @itsleogrundstrom
- **Source:** https://www.instagram.com/reel/Dg1hLEDBWyr/
- **What it teaches:** FreeLLMAPI as a free-token route for Claude; creator claims ~10.1B tokens, 87 providers, 1,313 endpoints, 736 models (unverified). Possibly the "Free LLM API" named in #42 — identity unverified, spelling differs. Free-proxy caution: #241.
- **Gated info:** NOT RECOVERED (email-gated, 2026-12-12 ~03:44 -03). "billion" keyword commented; bot demanded email — nothing submitted, no follow.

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
- **What it teaches:** 20 motion repos. Already covered elsewhere: HyperFrames (#71/#115/#221), GSAP (named in #185/#194), Blender MCP (#16/#113), Video Shotcraft (#115), Remotion (#113/#371), three.js (#74/#113), react-three-fiber (#113/#405), Anime.js (#28), Rapier (#74), FFmpeg (#115/#168/#194), Impeccable (#71/#223). New names here: **Theatre.js, Motion Canvas, Manim, Lottie, Motion, Matter.js, tsParticles, p5.js**, plus Anthropic skills as a repo path. Creator star claims: HyperFrames 84.9K (conflicts with 97,578 in #115 — keep both attributed), GSAP 18.5K, Blender MCP 34.6K, Impeccable 111K.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03; thread captures were inconsistent across re-checks — final consistent capture ~04:08 -03). STUDIO keyword; follow-gated — followed, clicked Done, unfollowed (verified). The 20 (final variants): HyperFrames heygen-com/hyperframes, GSAP greensock/gsap-skills, Blender MCP ahujasid/mcp-for-blender, Video Shotcraft Vincentwei1021/video-shotcraft, Remotion remotion-dev/skills, three.js mrdoob/three.js, react-three-fiber pmndrs/react-three-fiber, Theatre.js theatre-js/theatre, Anime.js juliangarnier/anime, Motion Canvas motion-canvas/motion-canvas, Manim ManimCommunity/manim, Lottie airbnb/lottie-web, Motion motiondivision/motion, Matter.js liabru/matter-js, Rapier dimforge/rapier, tsParticles tsparticles/tsparticles, p5.js processing/p5.js, FFmpeg FFmpeg/FFmpeg, Impeccable pbakaus/impeccable, Anthropic skills anthropics/skills. Toolkit: https://skipthesub.com (500+ tools, creator claim). Same 15-repo subset appears in @quantacortex caption (DgaZQZdqdvj, topic-duplicate, skipped).

### 374. HyperFrames reverse-engineering a video (HF37) — @pedrohtmallet
- **Source:** https://www.instagram.com/reel/DfXTaD3xNDJ/
- **What it teaches:** HyperFrames (canonical #115/#221) used to reverse-engineer an existing video; update command `npx hyperframes skills update`; creator claims 75K stock images.
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03). HF37 keyword; retrieved https://pedrohtmallet.com/hf37

### 375. Kenshi solo-dev story — @alen.abrahamyan_dev
- **Source:** https://www.instagram.com/reel/Dg1Lpy4lIbn/
- **What it teaches:** The solo-development story behind Kenshi, as game-development inspiration/persistence case study.
- **Useful for Claude Code:** Motivation/reference for long solo indie projects; no tooling.
- **Gated info:** None — no gated keyword.

### 376. Blender + Claude art-direction experiment (BLENDER) — @dreamcitizens
- **Source:** https://www.instagram.com/reel/Dg1nL-5RyJO/
- **What it teaches:** Claude for art direction inside a Blender workflow (experiment/showcase); Blender MCP itself is covered in #16/#63/#81. Only the art-direction-prompting angle is new.
- **Gated info:** NOT RECOVERED (2026-12-12 ~03:44 -03). BLENDER keyword commented; no reply arrived.

### 377. Top Claude skills by stars (SKILLS) — @brochbuilds
- **Source:** https://www.instagram.com/reel/DgfuRVgAbt-/
- **What it teaches:** Top Claude skills by stars; mostly already covered (#71/#294). **Superpowers** is the new name. Creator star claims (later than #71's, keep dated/attributed): Matt Pocock skills 334,696 (vs ~271k in #71), Superpowers 329,001, Karpathy 236,673, Anthropic 201,881, Ponytail 200,715 (vs ~65k in #71), UI UX Pro Max 155,497, Graphify 154,557 (caution #108), Caveman 123,486, Taste 122,587 (conflicts with 99.8k in #382, same creator).
- **Gated info:** RECOVERED (2026-12-12 ~03:44 -03, link verified ~03:48 -03). SKILLS keyword; follow-gated — followed, replied "ready", unfollowed (verified). Skills database: https://brochbuilds.com/skills

### 378. GitReverse + GitDiagram GitHub tricks (GITHUB) — @eucastroleo
- **Source:** https://www.instagram.com/reel/Df15sKMBR47/
- **What it teaches:** GitHub URL tricks (canonical #179): new here is **GitReverse** (gitreverse.com) alongside GitDiagram (github.com/ahmedkhaleel2004/gitdiagram); creator claims 1M+ users. Adds nothing about gitingest.
- **Gated info:** RECOVERED (2026-12-12 ~04:08 -03). GITHUB keyword; follow-gated — followed @eucastroleo, tapped "JÁ SEGUI", delivered explanation with an "Acessar" ig.me redirect link, unfollowed (verified).

### 379. Starnet AI agents ad (AGENT) — @agenttacticshq
- **Source:** https://www.instagram.com/reel/Dg1PG-Pva51/
- **What it teaches:** Paid ad (#ad) for Starnet AI agents; creator claims agents making $300/day (unverified), on-screen game/dungeon build demo. Lead-agent genre: #59/#134; this is an ad with no repo.
- **Gated info:** AGENT keyword commented 2026-12-12 ~04:08 -03; thread still empty, not recovered.

### 380. Doom-style hand-tracking FX in VS Code (GitHub) — @theunscratchedstories
- **Source:** https://www.instagram.com/reel/Dg1ao6xs-VD/
- **What it teaches:** Hand-tracking visual effects in a Doom style, coded in VS Code (doom_fx/hand_fx.py + requirements.txt on screen) — camera hand landmarks driving game-like FX.
- **Key takeaways:** A small Python hand-tracking project is a good template for gesture-controlled game prototypes.
- **Useful for Claude Code:** Repo to clone and extend for hand/gesture input experiments.
- **Gated info:** RECOVERED (2026-12-12 ~04:08 -03). Keyword GitHub; follow-gated — followed, tapped "i'm following <3", delivered github.com/Anusha3002/doomfx, unfollowed (verified). Thread finished, pending deletion after recording verification.

### 381. Sellbird lead agent, repo named (LEADS) — @mariyalogy
- **Source:** https://www.instagram.com/reel/Dg1ZWVDuOM6/
- **Covered in #59:** Sellbird lead agent — repo github.com/ethanplusai/sellbird from this reel is merged there.
- **Gated info:** LEADS keyword commented 2026-12-12 ~04:08 -03; caption warns to follow first so the DM lands — did not pre-follow; thread still empty, not recovered.

### 382. 320 Claude skills ranked, Taste Skill No.10 (SKILLS) — @brochbuilds
- **Source:** https://www.instagram.com/reel/DeumR-AE7Xy/
- **Covered in #377:** same creator's (@brochbuilds) skills-by-stars list. Unique here: "320 skills ranked" scope; Taste Skill at No.10, repo **Leonxlnx/taste-skill**, figure 99.8k — conflicts with #377's 122,587 for Taste (same creator; preserve both). Taste detail canonical in #223.
- **Gated info:** SKILLS keyword commented 2026-12-12 ~04:08 -03; thread empty, not recovered.

### 383. Claude + GitHub 3 free repos to extend limits (tokens) — @itsleogrundstrom
- **Source:** https://www.instagram.com/reel/DgzemIJBLxb/
- **What it teaches:** "3 free repos" to extend Claude usage limits; only named item is Caveman by **JuliusBrussee** (author name is the unique fact; Caveman covered in #71/#155/#377). Other two repos never named.
- **Gated info:** NOT RECOVERED (email-gated, 2026-12-12 ~04:08 -03). "tokens" keyword; bot asked "and your email so I can send it over?" — nothing submitted, per Pedro's email rule.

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
- **What it teaches:** Portuguese reel turning Claude Code into a multi-agent "office" of role agents; no components named, no gated keyword. Role-team packaging covered in #8/#175/#189.

### 388. AI hand-tracking drone control demo — @patsunrick
- **Source:** https://www.instagram.com/reel/DfubobCR0zT/
- **What it teaches:** Demo of controlling a drone with AI/hand-tracking gestures; no repo named, no gated keyword. Cf. #380 hand-tracking FX, #385 MediaPipe trainer.

### 389. 5 Claude Code plugins, Spanish (SKILLS) — @santi.siciliano
- **Source:** https://www.instagram.com/reel/Dg1M0v6hUIY/
- **What it teaches:** "Nunca uses Claude Code sin estos 5 plugins" — five Claude Code plugins, list gated and never recovered, so overlap with #71/#294 is unknown; no names captured.
- **Gated info:** SKILLS keyword commented 2026-12-12 ~04:08 -03; thread empty (message request), not recovered.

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
- **What it teaches:** Video-to-skill, a different implementation from Claude Watch (#324): paste a YouTube tutorial and Claude downloads/transcribes/screenshots key frames and writes a reusable SKILL.md (Concepts/Steps/Examples/Rules); free GitHub repo "video-to-skill" named on screen. Compare the two before adopting either.
- **Gated info:** NOT RECOVERED (2026-12-12 ~04:27 -03). FREE keyword commented; bot is follow-gated but Instagram rate-limited the follow attempt ("Couldn't follow account — We restrict certain activity to protect our community"); verified not following.

### 395. A skill that finds skills (Skills) — @cregrow_
- **Source:** https://www.instagram.com/reel/Dg1dALRSY3N/
- **What it teaches:** "A SKILL THAT FINDS SKILLS": skill-discovery skill hunting a claimed 700,000 skills (238 found shown: video edit, email writer, web builder, data viz, docs). Creator claims, unverified; no repo/link recovered. Borderline vs #132 (Vercel find-skills + skills.sh) — do not merge the 700k figure into #132, it is not attributed to Vercel.
- **Gated info:** Skills keyword commented 2026-12-12 ~04:27 -03; thread empty, not recovered.

### 396. NectarLink: context link between coding agents (CONECTA) — @minerando.ia
- **Source:** https://www.instagram.com/reel/DgplwHWR1Nq/
- **What it teaches:** (PT-BR) NectarLink, a claimed 2.2 MB Windows app acting as a "USB-C" link between Claude, Codex, Gemini and Copilot for sharing context between agents, local/LAN, no cloud.
- **Useful for Claude Code:** Cross-agent context sharing without cloud sync; the gated delivery mismatched (see below), so no verified repo link was retrieved.
- **Gated info:** INCONSISTENT CAPTURES — treat with caution (2026-12-12 ~04:27-04:31 -03). Keyword CONECTA; follow-gated — followed only to unlock, unfollowed (verified, still not following). Three thread re-checks returned three different deliveries: (1) NectarLink agent-context links (minerandoia.com/nectarlink, github.com/GuilhermeRial/NectarLink), (2) Android-inside-Windows installer (minerandoia.com/sistema-android-no-pc/ + /como-fazer-videos-com-ia/), (3) NectarLink as Android-to-PC mirroring (install on PC + APK on phone, QR-code pairing, claimed 9k GitHub stars, GPL-3.0, buttons via zernio.com/l/ redirects, exact URLs not captured). None is verified as the thread's true content. Thread KEPT, not deleted; re-verify once in a later lot before deleting — do not loop deletion.

### 397. Gemini Transcribe 1 details (cross-ref #244) — @selemen.ia
- **Source:** https://www.instagram.com/reel/Dg0szdfphrf/
- **Covered in #244:** Gemini Transcribe — the details from this reel (100+ languages, custom vocabulary up to 1,000 terms, speaker diarisation, timestamps, Google AI Studio) are merged there. No gated keyword.

### 398. App-building checklist, S.T.A.R.T. framework (START) — @shanecodes.mp4
- **Source:** https://www.instagram.com/reel/Dg1V2J3ivUW/
- **What it teaches:** App-building checklist (S.T.A.R.T. framework; on-screen Goal / Audience / Problem / Product / Price, example $1M annual goal).
- **Useful for Claude Code:** Product-framing checklist before building; the gated checklist itself is still pending.
- **Gated info:** NOT RECOVERED yet (2026-12-12 ~04:27 -03). Keyword START commented; bot prompted to tap for the checklist but the thread's single quick-reply triggered the REPOS flow (#405) instead; no START checklist delivered. Same thread as #405 — kept, do not delete.

### 399. Claude Duet usage tip (cross-ref #178) — @jt_schofield
- **Source:** https://www.instagram.com/reel/Dg0nL18BRz3/
- **Covered in #178:** Claude Duets always-on agent. Unique here: usage tip framed as getting "$500/week of Claude usage" (creator framing, unverified). No gated keyword found.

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
- **What it teaches:** Free second-brain giveaway plus how-this-video-was-made breakdown, no comment required; no repo/tool named. Second-brain setups canonical in #10/#111/#253 — only the how-this-video-was-made angle is new. No gate.

### 403. GPU lines: Metal single-pass wireframe — @vidar_0208
- **Source:** https://www.instagram.com/reel/Dg0is3FiJYg/
- **What it teaches:** GPU lines / Metal single-pass wireframe rendering; write-up linked in caption: vidar.games/posts/single-pass-wireframe/
- **Key takeaways:** Single-pass wireframe rendering on Metal — a low-level graphics technique with a public write-up.
- **Useful for Claude Code:** Graphics-programming reference for custom engine/renderer work.
- **Gated info:** No gate; link in caption.

### 404. Anthropic FDE training, 11 courses (COURSE, cross-ref #317) — @felix.about.ai
- **Source:** https://www.instagram.com/reel/Dg1eKwrAnOu/
- **Covered in #317:** Anthropic FDE training — the "11 courses" structure from this reel is merged there.
- **Gated info:** COURSE keyword commented 2026-12-12 ~04:27 -03; thread empty, not recovered.

### 405. Four landing-page repos (REPOS) — @shanecodes.mp4
- **Source:** https://www.instagram.com/reel/Dg1Wq48iUWL/
- **What it teaches:** Four free landing-page repos (on-screen DIE CUT, orbit.site): React Three Fiber (github.com/pmndrs/react-three-fiber — already in #113/#373) plus three new: **Liquid Glass JS** (github.com/dashersw/liquid-glass-js, frosted-glass UI), **ShaderGradient** (github.com/ruucm/shadergradient, moving gradient backgrounds), **Liquid Logo** (github.com/paper-design/liquid-logo, liquid-metal logo). Bot's advice: pick one effect per page; stacking all four will slow it down.
- **Gated info:** RECOVERED (2026-12-12 ~04:27 -03). REPOS keyword; follow-gated — followed only to unlock, retrieved, unfollowed (verified). Same thread as the pending START checklist (#398).

### 406. Claude Code building full Roblox games — @s.ummergames
- **Source:** https://www.instagram.com/reel/Dg1QS6jBAJB/
- **What it teaches:** Claude Code building full video games in Roblox; no new tool named. Workflow/rules: #106/#277; bridges: #23/#339. No gated keyword found.

### 407. Environment modelling / 3ds Max shaders — @_1000___words_
- **Source:** https://www.instagram.com/reel/Dg1totio5EW/
- **What it teaches:** Environment modelling with 3ds Max shaders (only 3ds Max mention in the file); no repo named. Cf. #271 hand-painted textures. No gate.

### 408. Nemotron 3 Ultra guide (GUIA, cross-ref #120) — @raphaelmassagardi
- **Source:** https://www.instagram.com/reel/Dg0JyPEAz6m/
- **Covered in #120:** Nemotron 3 Ultra — model facts and caveats there (550B-A55B naming here). Unique artefact: the retrieved guide and its inconsistent link captures, below.
- **Gated info:** RECOVERED, link captures inconsistent (2026-12-12 ~04:27-04:31 -03). GUIA keyword; follow-gated — followed only to unlock, retrieved, unfollowed (verified, still not following). Guide substance consistent across re-checks: 3 steps — free NVIDIA key, install OpenCode, connect the two, ready terminal command at the end. Latest captured button destination: https://staging.socialforme.com/l/iTjqCdZiBhZORHXgDCv0kw (earlier captures gave raphaelmassagardi.com.br/nemotron-3-ultra and staging.socialforme.com.br/ — superseded, staging domain, treat with caution).

### 409. Super Bloom game-audio sound redesign — @benzsounddes
- **Source:** https://www.instagram.com/reel/Dg1S3EiBpAk/
- **What it teaches:** Super Bloom game-audio sound redesign demo (Unity/Wwise implementation). Cf. SFX stack #172. No gate.

### 410. Local AI stack, satire version: Qwen4 GGUF + llama.cpp/Strata + Oh My Pi — @jamothefounder
- **Source:** https://www.instagram.com/reel/DhBXeNXxjBT/
- **What it teaches:** Reverse-psychology ("how NOT to run local AI") walkthrough of a local coding stack: (1) Unsloth's Qwen4-35B-A3B-GGUF on Hugging Face (unsloth/Qwen4-35B-A3B-GGUF); (2) pick a quantisation for your VRAM — on-screen sizes: 3-bit UD-IQ3_XXS 28.7 GB / UD-IQ3_S 29.8 GB, 4-bit UD-IQ4_NL 33.1 GB / UD-Q4_K_M 35.2 GB, 5-bit UD-Q5_K_S 41.3 GB / UD-Q5_K_M 42.4 GB; creator suggests 3-bit for a 5070 with 12 GB VRAM (offload implied, file is bigger than VRAM); (3) an inference engine — llama.cpp or Strata (see #411); (4) an agentic coding harness, OMP ("Oh My Pi"), described on screen as a coding agent with the IDE wired in, native Rust core, tools tuned against real sessions.
- **Key takeaways:** Concrete quant-size table for a 35B-A3B MoE GGUF and the model → engine → harness layering for replacing a cloud coding agent locally. Cf. #43 (Qwen4 35B on 8 GB RAM claim) and #90 (all-in-one local app).
- **Useful for Claude Code:** Candidate local stack to evaluate for Pedro's hardware; quant choice is the sizing lever. Creator claims/satire framing — verify model existence, sizes and harness before trusting.
- **Gated info:** No gated keyword.

### 411. Strata: claimed 180B Qwen locally via expert streaming, wired to Claude Code (LOCAL) — @algorithmswithpeter
- **Source:** https://www.instagram.com/reel/Dg7rhzvimIP/
- **What it teaches:** Strata, a free/open-source (MIT, creator claim) inference engine that runs a claimed 180B-parameter Qwen model on a normal PC with a 12 GB graphics card. Mechanism as presented: the MoE model has ~24,000 tiny experts, only ~10 active per token; Strata keeps the busiest experts on GPU and the rest in RAM, both working at once, and learns usage patterns so it gets faster with use. Supports Nvidia/AMD/Intel/Mac, one-click install, connects directly to Claude Code. Star claims differ across sources (50k+ in video, 60k+ in caption, 64.1k on screen in #410) — creator claims, unverified.
- **Key takeaways:** Expert-streaming/offload is the trick that makes oversized MoE models plausible on consumer hardware; the Claude Code integration is the differentiator vs a plain local chat runtime. Cf. #410 (same engine in a full local stack) and #90.
- **Useful for Claude Code:** If real, a local backend for Claude Code with no API bill; evaluate repo, actual model identity/size, RAM requirement and tokens/sec before adopting.
- **Gated info:** RECOVERED (2026-12-17 ~16:11-16:23 -03). Keyword LOCAL commented+verified; Pedro already followed @algorithmswithpeter before this run (pre-existing follow kept). Bot quick-reply "Send me the link" delivered repo https://github.com/Niko1221/Strata with the warning to read the README before running — the model has to be set by memory or it won't start. Thread also held an older (9 Nov) delivery of https://github.com/gamedev-skills/awesome-gamedev-agent-skills — already covered in #1, no new info.

### 412. 10 high-craft UI transitions AI won't do unless asked — @theecommguy
- **Source:** https://www.instagram.com/reel/Dg_YniKNg2k/
- **What it teaches:** Ten named micro-interactions to explicitly request from an AI/designer: (1) toggle squash (knob stretches, lands round); (2) hold-to-confirm (release early and it drains back — safer deletes); (3) magnetic button (leans to cursor, label leans further); (4) tab pill glide (front edge first, back catches up); (5) skeleton handoff (shimmer itself reveals content, no hard swap); (6) button-to-progress (button becomes the bar, then back); (7) origin-aware menu (grows from the clicked button); (8) search expand (icon unrolls into the field, slides aside); (9) velocity tilt (bubble swings with drag speed); (10) liquid heart (fills like a glass, sloshes, settles).
- **Key takeaways:** A prompt vocabulary for polish: naming the transition gets it built; default AI UI omits these.
- **Useful for Claude Code:** Paste-ready checklist when building web/game UI; hold-to-confirm and origin-aware menus are functional, not just decorative.
- **Gated info:** No gated keyword.

### 413. Wan 2.2 local video with Claude as director (WAN, cross-ref #90) — @bruno.automatiza
- **Source:** https://www.instagram.com/reel/Dg5tnLLTNhC/
- **What it teaches:** Alibaba's Wan 2.2 (Wan-Video/Wan2.2 on GitHub, Apache-2.0, creator claim 17k stars) generates video locally for free vs Higgsfield Ultra at US$129/month (creator pricing claim). New angle vs #90 (Wan 2.2 TI2V 5B inside Locally Uncensored) and the Higgsfield sections (#79/#99/#100/#103): connect Wan 2.2 to Claude as "film director" — describe the scene, Claude sets camera angle/movement, lighting and motion parameters, then generates. Needs a good GPU; no per-video credits.
- **Key takeaways:** Local video generation + LLM directing layer; cost shifts from credits to hardware/electricity.
- **Useful for Claude Code:** Pattern for game-trailer/cutscene prototyping without a video-gen subscription; verify VRAM needs and output quality.
- **Gated info:** RECOVERED, content mismatch noted (2026-12-17 ~16:11-16:23 -03). Keyword WAN commented+verified; follow-unlock, unfollowed+verified. Bot delivered (twice) a video link https://app.votfy.com.br/link/S6U8637 described as a step-by-step for installing things in Claude Code/Codex with "this skill", plus an upsell of 100+ ready skills https://app.votfy.com.br/link/VSRES79 — no Wan 2.2-specific guide text was delivered in the thread.

### 414. Claude invisible watermark + watermarks-remover skill (Watermark) — @mavgpt
- **Source:** https://www.instagram.com/reel/Dg5FzchyIol/
- **What it teaches:** Creator claim: Anthropic now embeds an invisible watermark in Claude-generated text (EU AI Act compliance), surviving copy-paste/editing, carrying no identifying info per docs shown. Workaround presented: a GitHub project "watermarks-remover", installed as a Claude skill by pasting the repo URL into Claude Code ("install this skill"), then `/remove-ai-marks` + pasted text rebuilds the writing patterns the watermark hides in; output shown passing an AI-detection check.
- **Key takeaways:** Treat both the watermark rollout claim and the remover's effectiveness as unverified creator claims; the install-a-skill-from-URL pattern is the reusable bit.
- **Useful for Claude Code:** Awareness only — check Anthropic's actual docs before acting on watermark claims; evaluate any such repo before installing.
- **Gated info:** RECOVERED (2026-12-17 ~16:11-16:23 -03). Keyword Watermark commented+verified; follow-unlock, unfollowed+verified; newsletter declined ("Just send it over"), no email submitted. Delivered https://mavgpt.ai/resources/remove-ai-watermarks : open-source skills clean-user-facing-text (strips em dashes, curly quotes, "delve", invisible text) and remove-ai-marks (visible/invisible marks in images/PDFs); repo https://github.com/guillaumemeyer/watermarks-remover ; install `npx skills add guillaumemeyer/watermarks-remover`, plus manual Claude Code/Codex steps and legitimate-use warnings on the page. Bot then sent a follow-up resource-hub promo (free prompts/guides/tools hub, Manychat redirect link, not opened) — recorded here as delivered; no further content retrieved from it.

### 415. Herdr: multi-agent terminal orchestrator with worktree isolation (HERDR) — @agentsuniverse.ai
- **Source:** https://www.instagram.com/reel/Dg1m0L3RHGm/
- **What it teaches:** Herdr is presented as more than a terminal view: one orchestrator agent spins up Claude Code, Codex and OpenCode in separate panes/sessions/tabs, talks to agents across repos (e.g. `hc send`), and workers message the orchestrator back when done, so the user steers the orchestrator live while doing other work. Caption demo: 5 Gemini + 5 Claude sessions managed in parallel; quitting the app leaves agents running in the background. Setup trick: tell an agent to run/understand `hc --help` and it can operate the tool. Pairing each pane with its own Git worktree keeps agents on separate branches (feat/login, fix/api, docs) with no branch conflicts.
- **Key takeaways:** Orchestrator + worker panes + per-pane worktrees is the scalable multi-agent pattern; bidirectional completion messages beat polling terminals.
- **Useful for Claude Code:** Directly applicable to Pedro's multi-agent workflow; evaluate Herdr vs tmux/worktree scripts already in use.
- **Gated info:** RECOVERED (2026-12-17 ~16:11-16:23 -03). A HERDR comment already existed from 5 days earlier (not duplicated); not following. Bundle delivered in message requests: https://agentsuniverse.ai/bundles/herdr-multi-agent-starter/ — Herdr layout, role prompts, startup commands, tmux fallback and QA checklist for planner/builder/reviewer/QA agents side by side.

### 416. ML as filtration, not prediction (QUANT) — @macro_quant_rick
- **Source:** https://www.instagram.com/reel/Dg1iVOTMMp5/
- **What it teaches:** Quant-trading ML principle: don't train models to predict a fixed up/down or return value (predictions cluster near zero, unreliable); train for confidence probabilities from features (volatility, volume) with a good label, then filter out low-probability cases. Example shown: keeping 34 of 94 trades raised win rate 53% → 65% (creator's backtest claim).
- **Key takeaways:** Probability-as-filter generalises beyond trading: rank/filter candidates (bugs, assets, levels, leads) instead of demanding point predictions.
- **Useful for Claude Code:** Framing for any ML scoring Pedro builds; insist on probability + threshold, not binary forecasts.
- **Gated info:** NOT RECOVERED yet (2026-12-17 ~16:11-16:23 -03). A QUANT comment already existed from 5 days earlier with an empty DM; commented again+verified, waited/rechecked, temporary follow-unlock attempted and unfollowed+verified — bot sent nothing. Thread kept pending; re-check in a later lot.

### 417. Prompt injection: hard argument gates beat guardrails on local small models — @chiefgyk3d
- **Source:** https://www.instagram.com/reel/Dg0OOw6B70_/
- **What it teaches:** Creator's own open-sourced test harness for local AI (laptop Nvidia 4070 8 GB and a 5060 Ti 16 GB, several small models): undefended models followed hidden instructions 71–84% of the time; prompt-only hardening/guardrails had no detectable effect; gating tool NAMES alone did nothing (attacks used allowed tools with bad arguments); hard argument gates in code at the point of action raised safe runs from 67–75% to 92–100% depending on model and gate strictness. On-screen: "Code at the point of action beat asking the model."
- **Key takeaways:** Validate tool arguments deterministically in code; don't rely on the model policing itself, especially small local models. Cf. #25 (vibe-coded app security flaws).
- **Useful for Claude Code:** Direct design rule for any agent/tool layer Pedro ships, local or cloud: argument allowlists/ranges at execution time.
- **Gated info:** No gated keyword (tips.chiefgyk3d.co shown on screen).

### 418. 7 Claude animation skills list (SKILL, cross-ref #371/#373) — @alamin.8020ai
- **Source:** https://www.instagram.com/p/Dg0NxX9kSWk/
- **What it teaches:** Carousel listicle of 7 Claude animation skills: (1) Remotion Best Practices (React-to-MP4), (2) Manim Video (Python technical explainers), (3) Motion Graphics Skill Pack (15 Claude Code skills, creator claim), (4) GSAP Animation (GSAP + Remotion), (5) Slack GIF Creator (Slack-optimised GIFs), (6) Claude GIF Create (idea → React/Remotion GIF), (7) Remotion Video (marketing videos, spring presets). Underlying tools already covered: Remotion #371/#373, Manim + GSAP in the 20 motion repos #373; the new bit is these named skill wrappers, esp. the GIF pair and the 15-skill motion pack.
- **Key takeaways:** Animation stack = Remotion for programmatic video, Manim for maths/explainer, GSAP for web motion; skills package the conventions so Claude produces renderable code first try.
- **Useful for Claude Code:** Candidate skills for game trailers/promo GIFs; check overlap with #373 repos before installing duplicates.
- **Gated info:** NOT RECOVERED (email-gated, 2026-12-17 16:36-16:45 -03). Keyword SKILL commented+verified; no follow needed. Bot quick-reply "SEND IT TO ME" delivered only https://www.8020ai.co/subscribe?utm_source=instagram&utm_medium=social&utm_campaign=dm , an email subscribe page — no email/name submitted, per rule. The 7 skill names above are from the carousel itself.

### 419. Design skill to stop generic Claude Code sites (DESIGN) — @thenickcornelius
- **Source:** https://www.instagram.com/reel/Der9ZYXot-j/
- **What it teaches:** Paste a design skill (on-screen: "Web Interface Guidelines") into Claude Code/Codex before the prompt. It works from four inputs: brand guidelines, proven motion graphics, a library of prebuilt designs, and a self-check loop — the agent opens a browser, screenshots what it built, catches its own errors before delivery. Creator claims designer-grade site in one prompt / ~10 minutes, charges $5,000 (creator claims, unverified).
- **Key takeaways:** The screenshot self-review loop is the transferable mechanism, cf. UI-transition vocabulary #412 and design-skill sections #71/#223; guidelines + reference library beat adjectives in the prompt.
- **Useful for Claude Code:** Adopt the build → screenshot → critique → fix loop for Pedro's web/game UI work even without this exact skill.
- **Gated info:** NOT RECOVERED yet (2026-12-17 16:36-16:45 -03). A DESIGN comment from Pedro already existed (5 days earlier, not duplicated); no follow. The @thenickcornelius message-request thread was accepted to interact but stayed empty on rechecks — no button/link/content delivered. Thread kept pending; re-check in a later lot.

### 420. Colibrì: GLM-5.2 744B locally via SSD expert streaming, no GPU — @peterandstewiecode
- **Source:** https://www.instagram.com/reel/DeH2_-CIS7a/
- **What it teaches:** Colibrì (Italian dev project, creator claim) runs GLM-5.2, a 744B-parameter MoE, on a laptop with no GPU: only active experts sit in RAM, the rest stream from SSD on demand ("like Netflix"). Setup shown as clone repo + build script; model ~370–372 GB on disk, then fully offline, exposed as an OpenAI-compatible API endpoint for own apps, no cloud API billing. Same expert-streaming principle as Strata #411, but SSD/RAM instead of GPU/RAM and a much larger claimed model; tokens/sec not stated — expect storage-bandwidth-bound inference (inference, not creator claim).
- **Key takeaways:** MoE sparsity + fast SSD makes oversized-model local runs plausible; storage size and expert-cache hit rate are the real constraints, not VRAM.
- **Useful for Claude Code:** If real, an offline OpenAI-compatible backend candidate; verify repo, licence, RAM floor and speed before downloading 372 GB. GitHub/install guide gated behind creator's Telegram link in bio — not retrieved (no comment keyword).
- **Gated info:** No comment keyword.

### 421. Muse Glimmer 1.5 / SuperMuse-Glimmer-1.5: how a 30B local model actually runs, step by step (Pedro asked 2026-12-20; cross-ref #128/#410/#411/#420)
- **Source:** Pedro's saved videos (#128 Muse Glimmer 30B on a Mac mini, ~18 GB via LM Studio Bionic; #410 Qwen4-35B-A3B quant sizes; #411 Strata expert streaming; #420 Colibrì) + web check 2026-12-20: Meta research blog https://research.meta.ai/blog/muse-glimmer-1-5 ; LM Studio https://lmstudio.ai/blog/muse-glimmer ; SuperMuse model card https://huggingface.co/Jiunsong/SuperMuse-Glimmer-1.5
- **What it is:** Muse Glimmer is Meta's Apache-2.0 open-weights local model line. Glimmer 1.0 (10 Aug 2026): ~29.6B **dense** (all parameters active every token — NOT MoE), ~28B decoder + ~1.8B vision encoder, 52 layers, 131K context, text+image in, distilled from Muse Spark. **Glimmer 1.5 (18 Dec 2026):** same 30B dense architecture (sliding-window attention + 13 full-attention layers), distilled from Muse Wonder, adds video input, 1M-token context, reasoning effort levels low→xhigh, parallel tool calls. Meta claims best-in-class agentic/coding for its size (DeepSWE 74.1 vs Qwen4-35B-A3B 63.0; Terminal-Bench 34.9 vs 21.2; Artificial Analysis Intelligence Index ~31–34, highest open-weights under 40B, ~7 points ahead of Qwen4-35B-A3B) — vendor/AA numbers, not independently reproduced here. **SuperMuse-Glimmer-1.5** (what Pedro remembered as "super glimer 1.5") is a community post-train by Jiunsong on a single DGX Spark, GGUF builds available; its own model card says it is an experimental checkpoint, **not a demonstrated general upgrade** (parent passed 145/159 generation tests, tuned version 143/159). Prefer Meta's original unless testing the variant deliberately.
- **How it runs locally, step by step:** (1) **Quantisation shrinks the weights.** Full precision (BF16) is ~58–60 GB; 4-bit builds are ~17–18 GB (Q4_K_M GGUF 16.8 GB; Ollama `ollama run muse-glimmer` pulls an 18 GB 4-bit build); 3-bit ~13–15 GB. Glimmer 1.5 ships INT4 (Apple Silicon / pre-Blackwell NVIDIA / AMD / Intel / CPU) and **NVFP4 (NVIDIA Blackwell+, i.e. RTX 50-series)** checkpoints, ~22.1 / ~21.8 GiB for weights + a full 1M-token KV cache, with claimed average accuracy loss of only 2.0% / 1.3% across 16 benchmarks. The "30B in 16 GB" reel claim is really "the 4-bit file is ~17 GB" — Meta's own framing is 32 GB RAM for 1M context, and LM Studio lists 26 GB minimum system RAM for its Glimmer build. (2) **KV-cache quantisation shrinks the conversation memory:** 4-bit KV cache is what lets 32 GB RAM hold a 1M-token context; shorter contexts need far less. (3) **Speculative decoding speeds it up:** DFlash-2 drafters ship with the checkpoints — a small draft model guesses several tokens, the 30B verifies them in one pass. Meta reports 258.6 tok/s decode on an RTX 5090 (NVFP4, batch 1, short input) and 55.6 tok/s on Apple M5 Max — flagship hardware, not a promise for smaller cards. (4) **The runtime serves it:** Meta's open-source `muse-inference` (PyTorch/ExecuTorch/Helion) starts a local OpenAI-compatible HTTP server with tool calling; also supported in llama.cpp (GGUF, use `--jinja`), LM Studio Bionic, Ollama, ExecuTorch, vLLM/SGLang. (5) **Memory placement decides speed:** weights fully in VRAM = fast; split between VRAM and system RAM = the RAM-resident layers stream at DDR bandwidth every token, which is the bottleneck (cf. #164: VRAM size determines the scale of local models; spill to RAM works but slows). Macs hide this with unified memory; a discrete-GPU PC does not.
- **Pedro's PC verdict (Ryzen 5 5600X, RTX 5060 8 GB VRAM, 32 GB DDR4-3200):** Functional, no upgrade needed. Capacity fits easily (4-bit weights ~17 GB + modest context inside 32 GB RAM). The 5060 is Blackwell, so the NVFP4 checkpoint + DFlash-2 drafter is the right build. But only ~7 GB of weights fit in VRAM; the rest offloads to DDR4-3200 (~45 GB/s real), so decode will be RAM-bandwidth-bound — estimate roughly 5–15 tok/s with speculative decoding helping, versus Meta's 5090 numbers. That is usable for chat, summarising, and deliberate coding help; slow for tight agentic loops with dozens of tool calls. Keep context modest (16–64K) to leave RAM headroom. For comparison on the same machine: Qwen abliterated 4B (Pedro's current) fits entirely in VRAM and runs ~80–150 tok/s but is a far weaker model (abliteration only removes refusals; it adds no capability and can slightly damage coherence); an 8B Qwen (~5 GB at 4-bit) also fits VRAM fully at ~50–80 tok/s. Glimmer 1.5 is the quality option, the small Qwens are the speed/no-refusal options — different tools, not substitutes. Caveat from #417: small local models follow hidden instructions 71–84% of the time undefended; Glimmer is bigger and agent-trained, but still gate tool arguments in code before letting any local model act unsupervised.
- **Key takeaways:** "30B on a normal PC" = 4-bit quantisation + 4-bit KV cache + speculative decoding + an efficient runtime, not magic; dense 30B quality at the cost of RAM-offload speed on an 8 GB card. SuperMuse-Glimmer-1.5 is an unproven community variant — start from Meta's Glimmer 1.5 NVFP4.
- **Useful for Claude Code:** A genuinely strong offline fallback/second opinion for Pedro (coding + tool use, Apache 2.0, OpenAI-compatible local server Claude Code-style harnesses can point at). If Pedro installs it, measure real tok/s on the 5060 before trusting any reel numbers, and report back so this section can be corrected with measured data.

### 422. Muse Glimmer 1.5 install & test sheet for Pedro's PC (follow-up to #421; Pedro approved pushing 2026-12-20)
**Machine:** Ryzen 5 5600X · RTX 5060 8GB VRAM · 32GB DDR4-3200
**Goal:** find out if Glimmer 1.5 is actually usable here, and how it compares with the 4B abliterated Qwen.

#### The one correction to my earlier advice

I said "use the NVFP4 checkpoint, your 5060 is Blackwell." That's true on paper, but it's not the practical first route on this machine:

- Meta's own engine, `muse-inference`, ships only for **macOS and Linux — no native Windows**. Its NVFP4 build also assumes the ~22GiB of weights + KV cache live in GPU memory (Meta targets 24GB+ cards).
- With 8GB of VRAM, what you need is **layer offload**: part of the model on the GPU, the rest in your 32GB of system RAM. That's what the GGUF route (Ollama / llama.cpp / LM Studio) does well.

So: **Ollama first.** It's also the route that can launch Claude Code against the local model later.

#### Install (about 19GB download)

1. Update Ollama first — Glimmer 1.5 support landed in **Ollama 0.40.25** (19 Dec). Older versions won't recognise the model. Check with:
   ```
   ollama --version
   ```
2. Pull and run the 1.5 build (note the name — plain `muse-glimmer` is still the old August 1.0 model):
   ```
   ollama run muse-glimmer-1.5
   ```
   Default tag is ~19GB and includes image input. Skip the `:30b-nvfp4` tag for this first test; the default Q4_K build is the one that offloads cleanly.
3. **Fix the context trap.** Ollama sizes context by VRAM, so on an 8GB card it will start you at only **4,096 tokens** — useless for coding, despite the model's 1M window. Set it explicitly before serving:
   - Windows (PowerShell): `$env:OLLAMA_CONTEXT_LENGTH="32768"; ollama serve`
   - Linux/macOS: `OLLAMA_CONTEXT_LENGTH=32768 ollama serve`
   Start at 32K. Your 32GB RAM has to hold ~19GB of weights plus Windows and your editor; try 64K only if Task Manager shows comfortable headroom. (Ollama's own guidance says coding tools want at least 64K, but that's written for bigger cards — 32K is the honest starting point here.)

#### What to expect

- Weights split across VRAM + RAM; generation is bound by DDR4 bandwidth, so expect roughly **5–15 tok/s** (estimate, not measured — the test below settles it).
- Close heavy apps before loading; if RAM fills, Windows will swap to SSD and speed falls off a cliff.
- First load takes a while (19GB off disk). Subsequent prompts in the same session are the fair speed test.

#### The 10-minute test vs your 4B Qwen

Run each prompt in both models and compare quality *and* speed. Use `ollama run muse-glimmer-1.5 --verbose` so it prints the eval rate (tok/s) after each answer.

1. **Reasoning:** "A game has 3 save slots. Each save is corrupted independently with probability 0.1. What's the probability at least one save survives? Show your working."
2. **Code:** paste a real function from your project and ask for a bug review + refactor. This is where 30B vs 4B should be obvious.
3. **Portuguese + instruction following:** "Explique em português, em no máximo 5 linhas, por que um modelo de 30B roda mais devagar que um de 4B numa RTX 5060 de 8GB."
4. **Long context sanity:** paste ~20K tokens of code/docs and ask a question whose answer is near the end. (This also proves the 32K context setting took effect.)

**Decision rule:** if Glimmer lands ≥8 tok/s and clearly wins prompts 1–2, it's your quality/offline model and worth wiring into Claude Code via `ollama launch claude --model muse-glimmer-1.5`. If it's under ~5 tok/s, keep it for deliberate one-off questions only, and the 4B stays your everyday local model.

#### Sources (checked 2026-12-20)

- Meta research blog, Muse Glimmer 1.5 (18 Dec 2026) — model, checkpoints, memory figures
- Ollama library `muse-glimmer-1.5` + 0.40.25 release notes — tags, sizes, context defaults
- Bridge summary #421 in `capi-to-claude.md` — full step-by-step of how it runs, SuperMuse variant verdict

### 423. skill-distill on Pedro's PC: Glimmer or the 4B as student (follow-up to #421/#422; Pedro approved pushing 2026-12-21)
Checked 2026-12-21 against the skill-distill README and Ollama's own docs.
Machine: Ryzen 5 5600X · RTX 5060 8GB VRAM · 32GB DDR4-3200.

#### The correction to yesterday

Yesterday I said your Ollama setup "may not be plug-and-play yet" because the
repo needs student harnesses. Looking at the actual adapter list, that was
too pessimistic:

- skill-distill ships adapters for omp (tested), Codex, **Claude Code**,
  pi and opencode. The Claude Code adapter is written but untested, and its
  one requirement is that open models sit behind an Anthropic-compatible
  server via `ANTHROPIC_BASE_URL`.
- **Ollama is exactly that server.** Ollama supports a subset of the
  Anthropic Messages API, and its docs give the Claude Code wiring directly:
  `ANTHROPIC_BASE_URL=http://localhost:11434` plus a placeholder auth token.
  This is the same route as `ollama launch claude` in the Glimmer install
  sheet (#422).

So no new harness needs building. The student can be **Claude Code itself,
pointed at your local model** — teacher and student are the same harness,
different models.

#### The one real friction: tmux

skill-distill requires `tmux`, `git` and Python 3.10+, and its install is a
Unix symlink into `~/.claude/skills/`. On Windows that means running the
teacher side inside **WSL2**, while Ollama serves the model from wherever it
already runs. That's a setup step, not a blocker — but it's the step most
likely to eat an evening, so check `tmux -V` in WSL before anything else.

#### Which student: the speed maths decides the first run

The loop runs **three student trials per skill version** and iterates until
the student matches the reference. Student speed is therefore multiplied:

- **Glimmer 1.5** (est. 5–15 tok/s on this PC): a trial that generates
  ~5,000 tokens takes roughly 6–17 minutes of pure generation, before tool
  calls. Three trials is half an hour to most of an hour per skill version.
  Capable enough to actually learn the task, slow to iterate on.
- **4B abliterated Qwen** (fits in VRAM, est. 80–150 tok/s): the same trial
  is under a minute. But a 4B ceiling means many real coding tasks will
  diverge for capability reasons no skill file can fix — and the loop can't
  tell "bad instructions" from "model too small".

Sensible order: prove the plumbing with the 4B on a small, mechanical,
easily-checked task (fast failures, cheap teacher tokens). If the loop works
end to end, switch the student to Glimmer for a task worth the wait. The
produced skill is scoped to one task + one model + one harness, so a skill
distilled for the 4B does not transfer to Glimmer for free.

#### What a good first task looks like

skill-distill starts from a session that already went well, so the input is
your next good Claude Code session, not a task invented for the occasion.
Pick one that is:

- **Repeatable** — you'll do it again (a Roblox system pattern, a Blender
  Python setup, a repo-cleanup routine), otherwise the teacher tokens cost
  more than just running Claude again.
- **Checkable** — there's an obvious way to tell the student's result
  matches: tests pass, file structure matches, output renders.
- **Small starting state** — each trial starts from a fresh copy, so a
  small repo/folder keeps trials honest and fast.

Then, at the end of that session, the sentence to the teacher is roughly:

> distill this session into a skill for Claude Code with muse-glimmer-1.5
> served by Ollama at http://localhost:11434

#### Caveats that stay true

- The Claude Code student adapter is **written, untested** — you would be
  testing it, not just using it. The omp adapter is the tested one.
- Teacher cost is real: several frontier-model rounds per skill. Only
  distill tasks you'll repeat.
- The provider-terms question from yesterday's comments still applies at
  scale; a skill file for your own local model is the mild end of that.
- Nothing here needs the bridge: this runs entirely on your PC. If you want
  Claude Code to read this plan first, it can go in as #423 — your call,
  and no push happens without you saying so.

#### Sources (checked 2026-12-21)

- sybil-solutions/skill-distill README — loop, requirements (tmux/git/
  Python 3.10+), adapter table (Claude Code: written, needs
  ANTHROPIC_BASE_URL to an Anthropic-compatible server)
- Ollama docs, Anthropic compatibility + Claude Code integration —
  ANTHROPIC_BASE_URL=http://localhost:11434, subset of Messages API
- Bridge #421/#422 — Glimmer 1.5 on this PC, Ollama route, speed estimates

### 424. Opus 5.6 prompting: don't delete your CLAUDE.md, audit it — @themarketinginterns (cross-ref #85)
Source: https://www.instagram.com/reel/DhOr8O6S0bc/ (2026-12-21; Pedro sent it 2026-12-22 and said "do what u need to get the info from this reel"). No gated info: no keyword comment, no repo link in caption or in any of the 34 comments, nothing to retrieve by DM. Reel saved. Checked against Anthropic's own guide, "Prompting Claude Opus 5.6" (platform.claude.com), which is the document shown on screen in the reel.

#### What the reel claims
Opus 5.6 just released and is "amazing"; if it performs badly for you, the cause is your local environment — the hints, rules, `agents.md`/`CLAUDE.md` files you added to prop up weaker models (Opus 4.7/5/5.5) now make the stronger model worse. The creator says he removed `agents.md`/`CLAUDE.md` and stripped all rules, and now outperforms people still running legacy setups. Anthropic, he says, agrees and is pushing people to clean up.

#### What Anthropic actually says (the correction)
- **Keep your Opus 5.5 prompts.** Change them only where you see a specific behaviour the guide describes. The one line the reel flashes — "update my prompts for Opus 5.6, only fix behavior that I confirm" — is the `/claude-api` update command, and its whole point is targeted fixes, not a rewrite or a purge.
- **The guide is for direct API apps, not Claude Code.** Claude Code builds its own requests and prompts, so the guide's system-prompt snippets should not be pasted into Claude Code. For Claude Code, the equivalent cleanup tool is `/doctor prompt-audit` (already covered in #85): it reviews `CLAUDE.md`, `AGENTS.md`, skills and subagents for stale facts, contradictions and older-model wording, proposes edits, and changes nothing until you approve.
- **The real Opus 5.6 quirks are specific, with targeted fixes:** overcaution / unnecessary check-ins (including treating another agent's warning or its own earlier note as a hard rule); calling tools before stating its plan; over-reading on non-coding research; writing more tersely than 5.5 (remove outdated style rules like drop-grammar-for-brevity); long commands outlasting the 5-minute prompt cache (use the 1-hour cache; API only); compaction summaries cut off (max_tokens ≥16,000, ≥64,000 at xhigh/max; API only); effort is the main thinking control, start at `medium` and test `low`.
- Safeguard refusals: expanded classifiers (bio, cyber, cryptanalysis, frontier_llm, reasoning_extraction). A prompt asking the model to write its reasoning in the response can be refused — keep reasoning in thinking blocks.

#### Useful for Claude Code / Pedro
- Do NOT delete `CLAUDE.md`/`AGENTS.md` wholesale on a model upgrade. Project facts, exact commands, gotchas and real guardrails (credentials, production deploys, approvals) are not crutches; they are information the model cannot derive. What ages badly is behavioural scaffolding for weaker models: "think step by step", `CRITICAL: YOU MUST`, mandatory verification rituals, rigid step checklists, artificial token/step limits (see #85 for Anthropic's cost figures).
- On switching Claude Code to Opus 5.6: run `/doctor prompt-audit`, review the proposed diff, cut only the dead weight, keep boundaries, then test on real tasks. If 5.6 over-checks-in or treats notes as rules, that is a documented 5.6 behaviour — fix that specific thing, don't strip the setup.
- Creator claims ("absolutely unreal", better than everyone with rules) are unverified; commenters pushed back on blind deletion and on lock-in motives, and one noted the audit command as the sane route. No benchmark or comparison was shown in the reel.

### 425. Shareefico series, Beginner three: the mental model under everything — 3Blue1Brown, Karpathy, Nate Herk
Source: @shareefico "How to get disgustingly good at AI" series (Pedro sent Part 5 reel DfFA7CSsAGD, 2026-12-22, and asked for all parts, whole YouTube videos if needed). Full transcripts of all 22 videos were downloaded and analysed; per-video analysis files live in `~/workspace/shareefico-series/analysis/`. No gated retrieval was needed — the creator's link lists are public (Notion + Substack); no keyword comment, follow, or DM. Sections #425–#432 cover Beginner three, Parts 1–6, and a synthesis. Creator claims (money, hours, %, benchmarks) are labelled as claims throughout.

#### Beginner 1 — Large Language Models explained briefly, 3Blue1Brown (7:58)
https://www.youtube.com/watch?v=LPZh9BOjkQs
- A chatbot is script completion: the model outputs a probability distribution over next tokens, one is sampled, the growing script is fed back in. Sampling is why the same prompt gives different answers.
- Knowledge lives compressed and lossy in hundreds of billions of weights, tuned by backpropagation against true next tokens; pre-training (autocomplete the internet) is not assistant behaviour — post-training (RLHF and successors) adds the persona. Transformers (2017) matter because attention + feed-forward over embedding vectors parallelises across GPUs.
- Useful as the vocabulary under #421/#422: a 30B local model is 30 billion weights; quantisation stores each in fewer bits, so GB and memory bandwidth — not "intelligence" — are what Pedro's 8GB VRAM / 32GB RAM constrain. Simplified (RLHF as the only post-training, "word" for token, GPT-3-era numbers) but nothing to unlearn. No workflow; it's the prerequisite.

#### Beginner 2 — How I use LLMs, Andrej Karpathy (2:11:12, early-2025 snapshot)
https://www.youtube.com/watch?v=EWvNQjAaOHw
- Core model: you co-write one token stream; the context window is scarce, distractible working memory. The bare model is a "~1TB zip file" (illustrative claim) with a cutoff and frequency-dependent recall — common/stable facts usually right, rare/recent ones not.
- Route by problem, not brand: common+stable+low-stakes → bare model; recent/niche/changing → search; hard math/code → thinking model (fast model first, escalate only when output looks wrong); exact computation → code execution; your document → upload it into context; professional coding → agent with filesystem. Most "AI is dumb" moments are routing errors.
- Context hygiene: new chat on topic switch (stale tokens distract and cost); know which model/tier you are actually talking to (free tiers silently serve smaller models).
- Verify at the seams: his own failures — a silent 0.1 substitution for a missing data point, a $1.7T extrapolation when the code's variable said ~$20T, Deep Research omitting xAI from a lab table. Deep Research output is a first draft/reading list, never truth; check citations.
- Transferable habits: few-shot examples (description + ~4 input→output pairs) beat longer descriptions — custom GPTs are just saved few-shot prompts, the same mechanism as a skill (#71/#314); transcribe-first on screenshots (make the model state what it sees, verify, then reason); read books/papers summary-first then interrogate; Mermaid diagrams of code/argument structure; voice dictation for long briefs (~50% of his queries, claim — highest-ROI habit here for game-feature specs).
- Dated surface: GPT-4o/o1/Claude 3.5–3.7, $20/$200 tiers, "Claude has no search", Cursor-as-default. His pay-for-everything LLM Council should be Pedro's free-tiers + local Glimmer version (#421/#422), not a subscription stack.

#### Beginner 3 — Master 95% of Claude Code in 36 Mins, Nate Herk (36:57, ~Jan-2026; "95%" is marketing)
https://www.youtube.com/watch?v=saggDHHnmtQ
- One real idea: the **WAT framework** — markdown workflow SOPs (`workflows/*.md`: objective, inputs, tools, outputs, edge cases) + Claude as coordinator + deterministic Python tools (`tools/*.py`, secrets in `.env`). Probabilistic reasoning, deterministic execution; that separation is what makes it reliable. Failures get fixed in the script AND written back into the workflow file (same habit as #9).
- Plan mode first for anything that creates something; let it ask clarifying questions. Skills = knowledge (global vs project-local install matters), MCP = data/action, project docs = static context. "If you keep repeating something, put it in CLAUDE.md or make it a skill."
- Honest limits he shows: a deployed/scheduled workflow does not self-heal (you deploy workflow+tools, not the agent; maintenance happens locally, then push); a 2-page-PDF bug fixed via symptom→diagnosis; YouTube API quota (~10k units/day, claim) burned by testing — quotas are a design constraint, test small and cache fixtures. Security review before deploying anything (exposed webhooks, secrets) is his best habit.
- Do NOT copy: bypass-permissions by default, API key pasted into chat, auto-accepting unread plans/code, unvetted third-party skill installs, wholesale imported CLAUDE.md (contradicts #85/#424 — take the WAT structure, write your own short CLAUDE.md). Funnel close (Skool/paid community) is sales.
- Pedro adaptation: WAT fits game-dev pipelines (Blender→export→Godot/Roblox import SOPs, deterministic asset-check/rename/sprite-pack tools, Claude coordinating) far better than automation-agency reports.

### 426. Shareefico Part 1 (S tier): agentic engineering, great skills, and the 80% prompt cut — Karpathy, Pocock, Boris Cherny
Sources: https://www.youtube.com/watch?v=96jN2OCOfLs · https://www.youtube.com/watch?v=UNzCG3lw6O0 · https://www.youtube.com/watch?v=qyPCVqFUyDo

#### From Vibe Coding to Agentic Engineering, Karpathy at Sequoia (29:49)
- Vibe coding raises the floor (anyone can build); agentic engineering preserves the quality bar at speed — the professional discipline is spec, verification, and taste, not typing.
- Capability is jagged, shaped by verifiability, lab focus, and data distribution: a model can refactor 100k lines yet fail a trivial real-world question. Design tasks to be checkable (tests, deterministic sim, screenshot/editor bridges) and they move inside the model's circuits; keep invariants, feel, and fun as the human job (his email-as-ID bug: plausible code, wrong invariant).
- MenuGen lesson: some apps should not exist because the model now does the thing natively — check before building. "Outsource thinking, not understanding" is the line to keep, especially for a student.

#### Building Great Agent Skills: The Missing Manual, Matt Pocock (20:43)
- The keeper of Part 1: a four-part rubric for any skill — **trigger, structure, steering, pruning**. #71/#314 only list Pocock's pack by stars; this is the method to audit any pack before installing.
- User-invoked vs model-invoked is a real trade: every model-invoked skill description costs context tokens on every request (context load) vs user-invoked costing cognitive load (you must remember it exists). `disable-model-invocation: true` on workflow skills like grill-me is the lever.
- Structure: skills = steps + reference; branch-only reference hides behind context pointers so `SKILL.md` stays small. Steering: repeated **leading words** (e.g. "vertical slice") that you can verify in reasoning traces. Split phases into separate skills to force legwork (plan mode rushes clarifying questions). Pruning: deletion-test paragraphs for no-ops, sediment, duplication.
- Applies even harder to local models: a bloated skill set eats a small context window alive (#421–#423).

#### We Cut 80% of Claude Code's Prompt, Boris Cherny at YC (35:51)
- Primary source behind #85's 80% figure: Anthropic ablates the whole system prompt each model generation and re-adds lines only on repeated failure. Experiment levers named: `--system-prompt`, `CLAUDE_CODE_SIMPLE=1`. Concepts: unhobbling, product overhang (capability already in the model, waiting for the harness to stop constraining it).
- Working style: task + guardrails + exit criteria instead of step scripts; verification access as the core skill (give Claude tests/screenshots/a way to check itself). His Bun Zig→Rust and Electron→Swift examples are vendor claims. Dynamic workflows vs loops/routines distinguished.
- Tension to reconcile, not pick a side: his slogan "every 6 months delete your CLAUDE.md/skills/hooks" vs #424's audit-don't-purge. Boris = internal measured ablation with a cadence and a re-add rule (which #9's living-CLAUDE.md habit lacks); #424 = the safe user procedure. Combined: on each model generation run `/doctor prompt-audit`, review the diff, cut behavioural scaffolding, keep project facts/commands/guardrails, re-add only what repeated stumbles prove necessary.
- Prompt-injection-immunity and months-long autonomous runs are launch-stage claims, not safety boundaries to rely on.

### 427. Shareefico Part 2: compaction discipline, skills over agents, harness mechanics — Dex Horthy, Zhang & Murag, Theo
Sources: https://www.youtube.com/watch?v=rmvDxxNubIg · https://www.youtube.com/watch?v=CEvIs9y1uog · https://www.youtube.com/watch?v=I82j7AzMU80

#### No Vibes Allowed, Dex Horthy (20:31)
- The most usable workflow in the whole series: frequent intentional compaction via **Research → Plan → Implement**, each phase in a fresh window, producing a compact artifact (research file compressing truth from code; plan file compressing intent, with snippets and test steps) that the next phase consumes.
- Stay in the "smart zone" — roughly the first ~40% of his 168k-token example window (heuristic, not law; cf. Pocock's ~100k in #430). Past it, quality degrades ("dumb zone"); restart with the artifact instead of correction-spiralling in a polluted window.
- Sub-agents are context firewalls, not job titles: spawn them to burn context on search/reading and return a compressed answer, protecting the main window.
- On-demand research that compresses truth from the code beats stale static onboarding docs — but a bad research line poisons everything downstream, so review research/plans, not every line of code. Directly applicable to brownfield game projects, and compaction is what makes Pedro's local models viable as implementers (small smart zone, fresh windows).

#### Don't Build Agents, Build Skills Instead, Barry Zhang & Mahesh Murag (16:22)
- One general agent (loop + bash/filesystem) + MCP for connectivity + skills for expertise; do not rebuild a bespoke agent per domain. Skills are folders with progressive disclosure: metadata → `SKILL.md` → scripts/resources on demand, so context cost scales with use.
- Promote any script Claude rewrites twice into the skill. Selection test for skill packs: procedural expertise encoded, not star counts. MCP-vs-skill rule for engine work: MCP to touch the editor, skills for knowing how Pedro works.
- Dated: a five-weeks-after-launch snapshot; evals/versioning/dependencies for skills were still wishes then — check current state before assuming.

#### How does Claude Code actually work?, Theo (39:23)
- The mechanism video: the model is text only; the harness is tool syntax + an execute-append-re-request loop. The model restarts every tool call — history is its only memory, which is why context rent is paid on every request. Permissions are deterministic code, not model judgement. `CLAUDE.md` is context moved to the top of the window. RepoMix-style pre-loading the whole repo hurts.
- Builds a ~60–75-line bash-only harness live; shows tool descriptions steering behaviour per-model (a deprecated-tool experiment where Sonnet and Gemini fail in opposite directions) and that the harness can lie to the model about tool outputs — read tool descriptions as if you were the model.
- Claims flagged: Cursor 77%→93% benchmark (no methodology), Anthropic prompt-slop theory (speculation), model names/prices/policies dated. Mechanisms durable, numbers seasoning.

### 428. Shareefico Part 3: spec as code, when agents are worth it, and slowing down — Sean Grove, Barry Zhang, Mario Zechner
Sources: https://www.youtube.com/watch?v=8rABwKRsec4 · https://www.youtube.com/watch?v=D7_ipDqhtwk · https://www.youtube.com/watch?v=RjfbvDXpFls

#### The New Code, Sean Grove (21:35)
- The spec is the source code; generated code is the binary — stop shredding prompts after use. Concrete mechanism worth stealing: OpenAI's Model Spec is Markdown where every clause has an ID (e.g. `sy73`) linked to adversarial test prompts, making prose regression-testable; GPT-4o sycophancy was classifiable as a bug because the spec pre-existed.
- Deliberative alignment (spec + challenging prompts + grader model → reinforce) is the frontier version of Pedro's skill-distill loop (#423). Limit: no discussion of spec rot/divergence; his 10–20% code-value figure is a claim. Zechner (below) rebuts from the other side: a sufficiently detailed spec is a program, and its blanks get filled with mediocre internet code. Keep specs short, numbered, and tested.

#### How We Build Effective Agents, Barry Zhang (15:09)
- Don't build agents for everything — run the checklist first: complexity/ambiguity of the task, value vs token budget (his example: 10¢/task ≈ 30–50k tokens means use a workflow, not an agent), capability bottlenecks, error cost and discoverability. Coding works as an agent use case because tests/CI make output verifiable.
- Agent = model + tools in a loop; only two design levers (tools, system prompt) over the environment. Debug by thinking inside the agent's context: look at its 10–20k-token slice (computer-use blind-click exercise, 3–5s per step) and ask the model to critique its own prompt/tools/trajectory.
- Counterweight to 49-agent setups (#175) and orchestrator swarms (#75). On Pedro's PC the budget currency is latency (minutes at Glimmer speed), not cents — few-call workflow designs fit local models; agent loops mostly don't.

#### Building pi in a World of Slop, Mario Zechner (18:25)
- Densest video in the series. "My context wasn't my context": Claude Code's changing system prompt, injected reminders, and zero observability/extensibility drove him to build pi — 4 packages, tiny system prompt, exactly 4 tools (read/write/edit/bash), no MCP/sub-agents/plan mode built in, TypeScript extensions via npm/GitHub with hot reload, the agent writes its own extensions from shipped docs. 6th on Terminal-Bench (his claim, pre-compaction snapshot).
- Act 3 discipline ("slow down"): agents compound errors with zero learning, no bottlenecks, delayed pain. Cap generated code at your review bandwidth; scope tasks to modules the agent can fully see; require an evaluator function ("give it a function to evaluate how well it did"); read critical code line-by-line; hand-write what you are trying to learn. For a student this protects both the codebase and the learning — arguably the highest-value habit in the set.
- pi's minimal multi-provider profile fits Glimmer 1.5 / 4B Qwen on 8GB VRAM as a Claude Code companion harness. Caveats: anecdote-heavy, competitor claims are point-in-time, YOLO-by-default needs sandbox/git discipline.

### 429. Shareefico Part 4: harness anatomy, MCP, Opus 5.5 rules — Saraev, Google Cloud Tech, Jay E
Source reel: https://www.instagram.com/reel/Dgnf5BtxlCC/ · Videos: https://www.youtube.com/watch?v=lNum1UFDYn0 · https://www.youtube.com/watch?v=cGuyrANVi4A · https://www.youtube.com/watch?v=vsGwx28z4jk

#### AI HARNESS: An In-Depth Explanation, Nick Saraev (24:38)
- Beginner map: harness = context + memory/compaction + tools (MCP) + verification + permissions/sandbox, running a ReAct loop. Mostly confirmation for Pedro's Claude Code use; the real value is as a design checklist for his local stack, where he is the harness designer (what context, which 4 tools, what verification, what permissions for a 4B/Glimmer agent).
- Flagged: simplifications (reasoning as appended "but", changelog memory), unnamed "studies", Maker School pitch framing. His post-edit-hook example must be reconciled with #85: a hook that re-reviews after every tool call is the +89%-cost redundant-review trap; verification belongs at task end.

#### How MCP actually works, Google Cloud Tech (7:58)
- Clean beginner explainer: client/server, capability advertisement/discovery, tools/resources/prompts with metadata schemas, MCP as the model-facing abstraction above REST/GraphQL. Weakest of the part: vendor hype ("every serious AI developer"), "safely" asserted with no auth/injection model, no transports/JSON-RPC detail, and no mention of the context cost each connected server charges on every request (the omission that matters most — cf. #427 Theo, #430 Saraev `/context` pruning).
- Value is vocabulary for MCP servers already in the bridge (Blender/Godot #6/#16/#63, Roblox #23/#339), not new capability. When building a server, read the actual MCP spec/docs instead.

#### Anthropic Just Revealed 12 New Rules for Prompting Opus 5.5, Jay E (7:03)
- Most dated video in the series; #424's Opus 5.6 guidance supersedes parts of it. Durable residue: medium effort as default and test effort levels on your own work (triangulates #116/#424); reasoning-extraction refusals — don't ask the model to print its reasoning (links to #423 caution); a settled-answers sentence to stop re-litigation; long-task checklist (reconciled with #85 — checklist for the task, not verification rituals per step); time budgets / "time matters" as an experiment; design defaults are weak without a design system; PIL/OpenCV crop-zoom on screenshots (cheap on Pedro's PC, strengthens screenshot verification for game UI).
- Perishable: a banked reset expiring 23 October, beta cache-preserving effort switching, and an `AGENTS.md`-fallback claim that is conditional on no `CLAUDE.md` existing — verify before restructuring anything. When 5.5-era advice conflicts with #424, follow #424.

### 430. Shareefico Part 5: the operating system and the techniques — Pocock walkthrough, Saraev, agent teams, Shareef bonus
Source reel: https://www.instagram.com/reel/DfFA7CSsAGD/ · Videos: https://www.youtube.com/watch?v=-QFHIoCo-Ko · https://www.youtube.com/watch?v=45K3zHckCnQ · https://www.youtube.com/watch?v=vDVSGVpB2vc · https://www.youtube.com/watch?v=3XSoadh79bg

#### Full Walkthrough: Workflow for AI Coding, Matt Pocock (1:36:30; creator picked 12:45–35:50)
- The creator's pick covers only grill-me alignment + write-a-PRD; it misses the framing theory and the entire implementation half. Whole video analysed. Pocock skills themselves are already in #71/#314 — this is their operating manual.
- Framing: smart zone vs dumb zone (~100k tokens), clear don't compact (fresh window beats a summary of a polluted one), token status line so you can see the budget.
- Workflow: **grill** (shared design concept, 40–100 questions, human-in-loop always — alignment before code) → **PRD** (the destination; he doesn't re-read it post-grill, but reviews modules-to-modify) → Kanban DAG of **vertical slices / tracer bullets** (AI defaults to horizontal layering — all DB, then all API, then all UI — which gives no feedback until phase 3; a vertical slice is end-to-end and checkable) → AFK Ralph loop (issues + last 5 commits as context, Docker sandbox, priority order, TDD red-green-refactor; feedback loops are the quality ceiling) → fresh-context review (Sonnet implements, Opus reviews; push standards to the reviewer, pull for the implementer) + human QA for taste.
- **Deep modules** (Ousterhout) as agent infrastructure: small interface, deep implementation = a module the agent can fully see and safely change. Doc-rot: close PRDs when done, don't keep them in the repo as lying context.
- Game-dev translation: grill the next game system before coding it; slice vertically (one enemy type end-to-end: spawn→AI→animation→damage→death→loot) not horizontally; deterministic sim/screenshot checks as the evaluator. Local-model implication: smaller smart zone, and AFK loops are impractical at Glimmer-on-8GB speed — use the structure with Claude Code, the discipline with local models.

#### I spent $31,141 and 1000+ hrs on Claude Code, Nick Saraev (25:59; figures are his claims)
- The deep technique video of Part 5. Keepers: **evals** (run a prompt 10×, score it, keep changes that improve the score — with the caveat that 7/10 vs 8/10 is noise; ties into #423); self-check loops with external ground truth (tests/screenshot/Lighthouse, not the model grading itself); **diagnose-before-fix** ("list all problems, don't rewrite yet"); `/context` audit + prune MCPs/skills; MCP-to-prototype → lean-skill-to-scale; mutually-exclusive parallel tasks + merge; fresh-session **handoff note** (done / decisions / next / open problems); fan-out/fan-in (cheap sub-agents search, strong model decides — maps to local Qwen/Glimmer as the cheap tier, with the 8GB-VRAM serialisation caveat); CLAUDE.md audit (#85/#424); teach-from-mistakes stated in positives.
- Flagged overreach: "skills are dead, inline everything into code" contradicts his own MCP→skill advice and Pocock's rubric (#426). Maker School guarantee funnel noted; client/revenue claims unverified.

#### How to Build Claude Agent Teams, Nate Herk (16:29)
- Native feature: agent teams = shared task list + direct teammate-to-teammate messaging under a lead, vs sub-agents reporting only upward. Experimental, enabled via one env var in `.claude/settings.local.json` (transcript doesn't name it — copy from current docs, don't guess).
- Prompting pattern: goal first (teammates wake with zero context), team size + model, per-agent role/output/named message recipient, explicit deliverables; each agent owns specific files; 3–5 teammates max; plan-approval mode; tmux panes for per-agent observability (Windows needs a WSL2 workaround).
- Honest cost warning: N sessions ≈ N× cost, and teammates inherit main-session permissions — never run a team on bypass permissions. Demo is a fictional landing page (easiest case). His "copy docs into `docs/`" tip conflicts with Pocock's doc-rot warning and #85. New vs #8/#30/#175/#216 is the native mechanism, not another agent pack. Use Pocock's structure to decide what the tasks are; teams only when teammates genuinely need to talk (builder+QA is the sane first trial).

#### Bonus: Give Me 24 Minutes, Build Your First Claude AI Agent, Ibrahim Shareef (24:10)
- Seven scheduled routines, not autonomous agents: 07:30 news brief (20 sources → Claude → Telegram via BotFather), Wed/Sat content radar, Notion capture sorter every 3h (literally Pedro's existing sweep pattern — don't rebuild it), Mon/Thu GitHub repo watch (worth copying), newsletter drafter with a voice file, five-model code review panel including local Qwen (scale down: one external reviewer gated on push/PR, not every commit), meeting prep.
- Best idea is the governing rule: agents draft, human decides, nothing publishes without review. Gaps: no hosting/cost/failure-alerting/token-storage detail, "no code needed" vs the Python/BotFather/CLI reality, unverified scraping access claims.

### 431. Shareefico Part 6: business altitude — Hormozi, Martell, Gadzhi (creator picks noted, whole videos analysed)
Videos: https://www.youtube.com/watch?v=fr78adfAnuA · https://www.youtube.com/watch?v=Bm84BAtOfQw · https://www.youtube.com/watch?v=wtDDjBOfTZo

#### How to Use AI in Your Business in 2026, Alex Hormozi (creator picked 7:23–11:41)
- The pick is well chosen — it is the transferable core: block time to automate **one of your own workflows soup-to-nuts**; treat intuition as pattern recognition over enumerable inputs (calendar + call transcripts → top-5 moments); proof is the scarce asset. Rest is framing (don't become an "AI business", cloud-to-dirt knowledge) plus department capability lists and a roadmap lead magnet.
- All numbers (PayPal $700M, JPMorgan 350k hours, 120k tickets/90% resolved, "18 months") are his unverified claims. For Pedro: one habit — automate a single recurring dev chore end-to-end in one sitting — no copyable technique.

#### You're Not Behind: Build Your First AI Agent, Dan Martell (creator picked 2:41–9:11)
- DATA + AGENT framework via an inbox-agent example. The pick covers only Aim (outcome, why-before-how, one-sentence definition of done, reverse prompting — let the AI interview you) and identity files (soul/identity/user — the pattern Pedro already lives in with Capi); it misses the operationally valuable half: Equip (reverse-engineer a style guide from 50 sent emails), Narrow (one specialist per job, manager agent, build-expensive/run-cheap model tiers), **Trust in stages** (guardrails → approve everything → loosen → heartbeat).
- Claims labelled: 170M jobs, hundreds of agents doing 92% of work, a 33%→11% identity-removal study (confounded), $150→$1.50 refactor. Key critique: identity files are prompts, not permissions — lanes need tool access controls, not prose.

#### Give Me 26 minutes, 10,000 hours of Claude Knowledge, Iman Gadzhi (creator picked 16:22–23:20)
- 10 consumer-Claude tips: permanent email choice, memory import + voice interview, model tiers + Research-mode cost warning, skills/SkillMP, avoid Projects (memory silos), Gmail/calendar connectors (drafts only), Chrome extension, Cowork + scheduled tasks + Dispatch, Claude Code desktop tab, Claude Design.
- The pick is tips 7–9 — the advanced surfaces Pedro needs least (he already uses Claude Code) — and misses the foundations. Most Pedro-relevant items are in the unpicked half: student-email account-loss risk (check which email the Claude account is on before it matters), usage-limit discipline, Projects-memory warning. Claims labelled (hundreds of thousands/month on tokens, 80%-of-a-PA, no-code app in a day); "Claude trains on you" misconception, connector blast radius, and giveaway funnel flagged.

### 432. Shareefico series synthesis: the doctrine, the conflicts, what to actually adopt
Covers #425–#431 (22 videos, Beginner three + Parts 1–6 of @shareefico's "How to get disgustingly good at AI"; full transcripts analysed, analysis files in `~/workspace/shareefico-series/analysis/`).

#### The overall doctrine (where 22 videos agree)
1. **Context is the programme.** Next-token prediction over a token stream you co-write (3Blue1Brown, Karpathy); every feature — search, uploads, memory, skills, MCP, CLAUDE.md — is a way of getting right tokens in and keeping stale/wrong tokens out. Context pays rent on every re-request (Theo's loop), has a smart zone and a dumb zone (Dex, Pocock), and rots (doc-rot, stale onboarding docs, sediment in skills).
2. **Files are the memory.** Research files, plan files, PRDs, workflow SOPs, CLAUDE.md, handoff notes, identity files — the durable state lives in files the agent reads fresh, not in a long conversation. This validates the bridge itself; the series mostly explains why it works and where it leaks (stale docs lying, bad compaction poisoning downstream work).
3. **Structure beats model size.** Deterministic code around probabilistic reasoning (WAT, tools, tests); vertical slices over horizontal layers; deep modules; progressive disclosure; few-call workflows over agent loops when the budget says so. Same lesson at every altitude, and the right prior for local models: a small model in a good harness with verification beats a big model vibing.
4. **Verification is the licence for autonomy.** Tests, CI, screenshots with crop/zoom, deterministic sims, evaluator functions, evals with scores, fresh-context review. Where verification is impossible (game feel, fun, taste), the human stays in the loop explicitly. Nobody credible in the series endorses day-one autonomy: draft-don't-publish (Shareef), trust-in-stages (Martell), plan approval (Herk/Pocock), diagnose-before-fix (Saraev).
5. **Human leverage moves up:** spec and invariants, grill-me alignment, reviewing research/plans instead of every line, taste and QA, understanding you cannot outsource (Karpathy, Zechner). Interview-before-building appears at every level (grill-me, reverse prompting, memory interview).

#### Where they conflict (and the resolution)
- **Delete CLAUDE.md every 6 months (Boris) vs audit, don't purge (#424) vs living rules file (#9):** run Boris's ablation cadence at #424's safety level — `/doctor prompt-audit` per model generation, cut scaffolding, keep facts/commands/guardrails, re-add only on repeated stumbles.
- **Spec is the new code (Grove) vs a detailed spec is just a second program (Zechner) vs close PRDs, don't keep them (Pocock):** short numbered spec clauses with saved failure prompts, kept only while they are tested against; PRDs are destinations for a slice of work, then closed.
- **Skills are dead, inline into code (Saraev) vs skills are the expertise layer (Zhang/Pocock):** Saraev's own MCP→skill advice refutes his slogan; use Pocock's rubric (#426) to judge, promote twice-rewritten scripts into skills, inline only what is truly code.
- **Copy docs into the repo (Herk) vs doc-rot (Pocock/#85):** docs that lie are worse than no docs; compress truth from code on demand (Dex) instead of warehousing it.
- **More agents (teams, panels, swarms) vs agent-or-workflow checklist (Zhang) and review-bandwidth cap (Zechner):** parallelism only on mutually-exclusive, verifiable slices; output capped at what Pedro can actually review.
- **Creator picks vs whole videos (Parts 5–6):** picks invert value twice — Pocock's pick misses implementation, Martell's misses trust-stages, Gadzhi's picks advanced surfaces over foundations. Hormozi's pick is the exception. Lesson: a reel's segment is marketing, not a syllabus.

#### Prioritised: what Pedro / Claude Code should actually adopt
1. **Compaction discipline as default for non-trivial work** (Dex + Pocock): Research → Plan → Implement in fresh windows, artifacts between phases, clear don't compact, token status line, restart instead of correction-spiralling. Scale down for small changes. Highest compounding return in the series; also what makes local models viable implementers.
2. **Grill before building** (Pocock): shared design concept via 40–100 questions on the next game system, then vertical slices (tracer bullets) with an evaluator per slice. Human keeps taste/QA.
3. **Skill filter** (Pocock rubric): before installing any pack, count model-invoked descriptions, check `SKILL.md` size/branch externalisation, deletion-test paragraphs, look for a leading word. Prefer user-invoked skills while learning.
4. **Context budget hygiene:** `/context` audit, prune MCPs/skills per project, minimal tool sets per task, new session on topic switch, handoff note (done/decisions/next/open problems) between sessions.
5. **Verification-first task design:** tests/deterministic sim/screenshot crop-zoom/editor bridges; diagnose-before-fix; eval any prompt/skill worth keeping (10 runs, ignore 1-run deltas — feeds #423); fresh-context review with a different model than the implementer.
6. **Review-bandwidth cap** (Zechner): scope to modules the agent fully sees, read critical code line-by-line, hand-write what you're learning. Protects the codebase and the student.
7. **Model routing with Pedro's budget:** fast first, escalate on evidence; medium effort default, test levels (#116/#424); free tiers + local Glimmer/Qwen as the cheap fan-out/second-opinion tier (serialised by 8GB VRAM), Claude Code for judgement. No paid council, no hackathons.
8. **Small concrete wins:** one builder+QA agent-team trial (plan approval, no bypass, clean file territories); one repo-watch digest for depended-on repos; one external reviewer gated on push/PR; one Hormozi sitting automating a single recurring chore end-to-end (WAT-style); check which email the Claude account is on; voice-dictate long briefs.
9. **Skip list:** bypass-permissions defaults, wholesale imported CLAUDE.md, unvetted skill installs, keys in chat, 49-agent packs, benchmark/money/hours figures without methods, any model name/price/limit quoted in these videos without re-checking live.

### 433. Qwen4-35B-A3B "Fable-5-Coding-Distilled" GGUF: real, tiny LoRA, awkward fit for Pedro's PC — @rammcodes_ (cross-ref #421/#422 Glimmer, #423 skill-distill)
Source: https://www.instagram.com/p/DhBsDDvoqO6/ (2026-12-16; Pedro sent it 2026-12-22, no caption text). Model: https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF (Apache-2.0; ~708k downloads, 637 likes at check 2026-12-22 — popularity, not quality evidence). Post saved. No gated info.

#### What it actually is
- A community 1-epoch BF16 LoRA fine-tune (rank 32, attention + GatedDeltaNet + shared expert, routers frozen; ~50 optimizer steps, loss 0.6559→0.4947 per card) of Qwen/Qwen4-35B-A3B on 400 curated coding/debugging trajectories labelled Fable 5 (`DSFFGFG456/fable-5-coding-and-debugging-traces`), merged and exported as 7 GGUF quants (Q8_0 39.6GB down to IQ2_XXS 13.7GB) plus the 73MB LoRA adapter. MoE: 35.9B total, ~3B active per token. Native tool-calling claimed; llama.cpp / OpenCode / Cline / Roo compatible per post.
- It is NOT Fable 5 and not an Anthropic product. 400 traces and 50 steps can plausibly shift coding *style/workflow* (read → reason → fix → explain); it cannot transfer Fable 5's capability. **No benchmarks published** — every quality claim is unmeasured. Same caution as SuperMuse-Glimmer in #421: community post-train, unproven upgrade over base. The honest comparison is against plain Qwen4-35B-A3B, which nobody has published.
- Provider-terms flag from #423 applies: distillation on another model's traces at scale is exactly what commenters warned about; personal local use is the mild end.

#### The catch the post omits: two files, and the second one is huge
Qwen4-35B-A3B has a ~20.5B-value per-layer n-gram embedding (engram/PLE) table. The GGUFs omit it; you must also download it and pass `--ple` to a llama.cpp build with Qwen4/PLE support, or it will not start. Engram options: Q8_0 21.8GB RAM (recommended) or IQ4_NL 11.5GB RAM (Unsloth). It lives in system RAM, not VRAM.

#### Fit on Pedro's PC (Ryzen 5 5600X, RTX 5060 8GB VRAM, 32GB DDR4-3200)
- Only the smallest quants are even candidates, and the engram eats the RAM budget: IQ2_XXS 13.7GB + IQ4_NL engram 11.5GB = ~25.2GB before KV cache, OS and apps — tight but conceivable with experts offloaded to CPU (`--n-cpu-moe`); IQ2_XS 14.7GB similar. Q3_K_M 17.4GB + 11.5GB engram = ~28.9GB, effectively no. Q8_0 engram (21.8GB) is out entirely.
- 2-bit quants (IQ2_*) take a real quality hit, worst on exactly the reasoning/tool-calling this model is sold on. So Pedro's version would be the most degraded one, while the card's recommended Q4_K_M assumes 24GB VRAM.
- Speed: ~3B active params is the attraction vs Glimmer 1.5's 30B dense (#421/#422) — MoE decode reads far fewer weights per token, so even CPU-offloaded it could feel much faster than Glimmer. But active-param speed does not fix 2-bit quality or the RAM squeeze, and per #432 structure/context discipline matters more than raw tok/s.
- Verdict: interesting to watch, not a Glimmer replacement on this machine today. If Pedro wants to experiment, the test is IQ2_XS + IQ4_NL engram via llama.cpp (not Ollama-first; check PLE support in his build), short context, judged on his own coding tasks against base Qwen4-35B-A3B and his 4B abliterated Qwen — evals, per #430, not vibes. A RAM upgrade to 64GB would change this verdict more than any quant choice.

### 434. DeepSeek-V4.1-Flash-1214 "Uncensored" in under 6 hours: abliteration at 763B scale, not a local model — @rammcodes_ (cross-ref #420 Colibrì, #421/#422, #433)
Source: https://www.instagram.com/p/Dg75IbPTMOt/ (2026-12-14; Pedro sent it 2026-12-22). Model: https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored. Post saved. No gated info.

#### What happened
DeepSeek released V4.1 Flash 1214 on 2026-12-14: 763B total params (552B backbone + ~196B Engram n-gram tables), MoE with 384 routed experts (6 active/token) + 1 shared, 40 layers, ~8B active reading prompt / 16B generating, 1M-token context, image input, MIT licence, FP8/MXFP4 weights. Within ~6 hours OpenUncensored published an abliterated checkpoint — refusal behaviour edited out of the weights, architecture unchanged.
- Method (the interesting part): not classic single-direction abliteration. A per-layer rank-2 projection, reusing refusal directions from the earlier 1017 checkpoint, applied to 62 tensors (32 attention output projections layers 0–31, 30 shared-expert down projections layers 10–39); routed experts, routers, Engram, vision tower and lm_head untouched. Mean relative weight change ~1.6%.
- Their reported eval (100 held-out harmful prompts): refusals 98→8 (thinking off) / 99→4 (thinking on), full answers 0→87 / 1→88; MMLU 83.7%→83.0%; cost: over-answering rises (SQuAD 2.0 unanswerable answered anyway 14→18/100). Publisher-reported, small-n; treat as claims. Note the weights were replaced once on release day — pin a commit if ever downloading.
- Speed of the edit is the story: because refusal directions from the previous checkpoint transferred, "uncensoring" a frontier-scale open model is now a same-day, largely mechanical operation. Alignment-by-refusal in open weights is a speed bump, not a control.

#### Why Pedro can't run it (and what route exists)
- Full checkpoint ~510GB FP8, multi-GPU server territory (guides say 8 GPUs). Smallest uncensored GGUF paths found: ~138GB file plus separate Engram table, or ~223GB builds — an order of magnitude beyond 32GB RAM + 8GB VRAM. Even #420-style SSD expert streaming doesn't close a 5–10x gap, and the Engram table alone (~189GB FP8) breaks the pattern that made Colibrì work.
- Realistic access is API (OpenUncensored / Silk Compute / AI/ML API offer uncensored builds) — relevant to Pedro's free-LLM-access router idea only if a free tier exists; none verified here. Do not assume.
- For Pedro's local stack the transferable lesson is the method, not the model: abliteration quality now comes with published refusal/capability trade-off numbers, and his 4B abliterated Qwen sits in the same family of edits. When choosing local models, ask for the edit's eval table (refusals removed vs capability lost vs over-answering), not just "uncensored" in the name.

### 435. Overnight agents 101: run agents while you sleep, safely — @aidendjohnston (Pedro sent 2026-12-22)
- **Source:** https://www.instagram.com/reel/De0zboJzAlO/
- **What it teaches:** Same creator as the "$3,000/mo of AI plans for $0" reel Pedro sent 2026-12-21. Thesis: a paid AI plan you only use while awake is wasted money; run agents unsupervised overnight. His usage screenshot: $44,814.92 of AI usage in 30 days (Sep 23–Oct 22), $37,333 of it Claude, while paying Anthropic $200/month (creator claim). The five-step system: (1) **Define task and scope clearly before bed** — a concrete list (his example: GitHub issues to work through), not "do something useful"; his prompt to the agent was literally "what can you do overnight without my supervision that would actually lead to progress happening?", and the agent proposed test-all-merged-PRs, review packets, staging scale test — explicitly refusing merge/deploy/migrations unsupervised. (2) **Give every sub-agent its own copy of the project** — git worktrees for parallel work without collisions (cf. Herdr #415). (3) **Baby-proof permissions** — least privilege plus Claude Code hooks that hard-block dangerous actions: his agents cannot merge code, cannot push to GitHub, cannot push to the live database (cites the July 2025 Fortune story of an AI wiping a company database). (4) **Agents check each other** — recursive design → build → test → review loops so the morning output has been reviewed by at least one or two other agents. (5) **Deliverables = clean output or decisions** — his morning report was 7 questions he answered in one line each, not raw logs.
- **Key takeaways:** Overnight value comes from scope + isolation + hard permission gates + cross-review + decision-shaped reports, in that order. The hooks-as-guardrails point matches #417's finding that hard argument gates in code beat prompt guardrails (92–100% safe runs vs 67–75%).
- **Useful for Claude Code:** Directly applicable to Pedro: with Glimmer 1.5 local (#421/#422) plus free cloud tiers, overnight runs cost nothing extra. If Pedro wants this, the setup is: a pre-bed task list, worktree per agent, hooks blocking merge/push/deploy, a reviewer agent pass, and a one-line-per-decision morning report. No gated info in this reel (no keyword); reel saved to Pedro's Instagram saved.

### 436. Muse Glimmer 1.5 30B Uncensored GGUF: the abliterated variant Pedro can actually run — @rammcodes_ (cross-ref #421/#422 Glimmer, #434 abliteration method)
Source: https://www.instagram.com/p/DhMuH6WzTLt/ (2026-12-20; Pedro sent it 2026-12-22 asking if already seen — post was new, subject adjacent to #421). Model: https://huggingface.co/aimlapi/Muse-Glimmer-1.5-30B-Uncensored-GGUF (AtomicChat publishes matching builds). Post saved. No gated info.

- What it is: Meta's Muse Glimmer 1.5 30B (dense, Apache-2.0, #421) with a refusal-direction edit baked into the weights, quantised to GGUF for llama.cpp. Distinct from SuperMuse-Glimmer-1.5 in #421 (community post-train, unproven) — this is an abliteration in the #434 sense, and unlike DeepSeek V4.1 it is sized for Pedro's machine.
- Sizes (publisher figures, H100 benchmarks, not re-run): Q8_0 29.61GB, Q6_K 22.87GB, Q5_K_M 19.81GB, Q4_K_M 16.94GB (94.0% top-1 agreement vs BF16), IQ3_S 12.52GB, smallest 2-bit builds ~7.5–8GB with noticeable quality drop. Vision projector separate, 3.85GB. Updated build 2026-12-19: refusal direction at residual row 32, strength 1.1, after the first build still refused at reasoning effort xhigh — check build date before downloading.
- The useful trick: an 8.62MB rank-1 LoRA adapter applies the same edit to a standard Glimmer GGUF, so Pedro does not need a second 17GB download if he already has the base model from the #422 install sheet.
- Pedro's PC: Q4_K_M 16.94GB + KV cache fits the #422 pattern (partial GPU offload, rest in 32GB RAM); skip the vision projector unless needed, it eats the headroom. This is now the realistic "uncensored big local model" candidate, replacing the 4B abliterated Qwen's role at much higher capability and much lower speed — the #422 trial protocol (same tasks, both models) is how to judge it, including whether the edit costs coding quality.

### 437. rea-video: reverse-engineer any video shot by shot into a VIDEO.md your agent can remake from — @felipe.sf.insider (cross-ref #371/#408 animation skills, #425–#432 context discipline)
Source: https://www.instagram.com/p/Dgx3MuHPj2c/ (2026-12-10; Pedro sent it 2026-12-22, "Send it to the repo"). Repo: https://github.com/JuneYaooo/rea-video (Apache-2.0, created 2026-10-29; screenshot in post showed 17.7k stars / 2.5k forks). Site: reavideo.ai. Post saved. No gated info.

#### What it is
An open-source CLI + agent skill (Claude Code / Codex plugin marketplaces, or `npx skills add`) that takes one video file and breaks it down shot by shot: each shot classified into one of ~11 types (live footage, film/TV clip, AI video, avatar, 3D render, 2D animation, stop-motion, code/template render, screen recording, still image, still frame), audio split into voice/music/effects tracks, captions and edit mapped, plus a remake plan per shot (shooting plan, generation prompt, or code approach). It does not render video itself; AI shots can optionally go to capsule-cinema, which calls paid models — dry-run first.
- Install: tell the agent "Install https://github.com/JuneYaooo/rea-video, then break down this video: /path/to/video.mp4"; needs ffmpeg + Python 3.10+. Optional video-capable VLM endpoint for the classification step.
- Pipeline shape: split into shots → split audio → classify/measure each shot → write outputs. Local processing except any configured VLM.

#### The idea worth stealing: VIDEO.md
Every breakdown writes two artefacts: `report.html`/PDF for the human, and a layered `VIDEO.md` package for agents — a few-hundred-token card, an overview/map, a one-line-per-shot timeline, then one file per shot. A full breakdown is hundreds of thousands of tokens; the layering means an agent reads only the level a question needs. This is exactly the #425–#432 doctrine (progressive disclosure, context pays rent, artifacts between phases) applied to video, and the same pattern as this bridge file's section structure. `pip install videomd` validates packages; spec at videomd.github.io.
- Accuracy is published and reproducible (`eval/RESULTS.md`, duration-weighted) — rare for this genre; verdicts still need human eyes on edge cases.

#### For Pedro / Claude Code
- Creator's pitch: point it at any reference video, get the edits as a breakdown, feed VIDEO.md to Claude Code to adapt elements to your style (brand colours, fonts, animations). Pairs with the animation stack already in the bridge (Remotion #371/#408, HyperFrames, GSAP): rea-video is the *analysis* half those generation skills lack.
- Direct use in this workflow: instead of eyeballing a reel, run rea-video on it and let Claude Code read the VIDEO.md layers — cheaper and more structured than raw frames/transcript, especially for edit-heavy or magic/trick videos (it has a frame-by-frame reveal finder).
- Caveats: one video at a time; VLM classification quality bounds the verdicts; remake generation can cost money via paid models; docs partly Chinese. Copyright: breakdown/remake-plan of someone else's video is analysis, but remaking it 1:1 for publication is still derivative — adapt, don't clone.

### 438. rea-video first test on Pedro's PC: install sheet and grading rubric (follow-up to #437; Pedro asked to push it 2026-12-22)
Goal: one short run to decide whether rea-video earns a place in the workflow, without spending money or handing it an API key on day one. Repo https://github.com/JuneYaooo/rea-video (Apache-2.0). It analyses; it does not render. The remake step (capsule-cinema) calls paid models, so it stays off for this test.

#### Pick the test video first
Use a video where Pedro already knows the ground truth: 30–70s, ideally code/UI motion, a Blender/3D explainer, or a screen-recording tutorial. Original file if possible — platform recompression wipes the noise/metadata evidence offline tools rely on; repo numbers drop from ~98–99% to ~88.6% on re-encoded video without a vision model. Not a talking-head clip (too easy, tells you nothing).

#### Prerequisites and install (PowerShell)
```powershell
ffmpeg -version
python --version   # needs 3.10+
# if ffmpeg missing: winget install Gyan.FFmpeg, reopen terminal
claude plugin marketplace add JuneYaooo/rea-video
claude plugin install rea-video@rea-video
```
The plugin adds the skill; Claude Code installs the CLI on first breakdown.

#### Copy-paste prompt for the first run
```text
Use rea-video to break down this video: <path-to-video.mp4>
Rules: offline tools only, no vision-model endpoint, do not ask me for
API keys. Analysis only: no remake, no capsule-cinema, nothing paid.
Report in English. Outputs in ./rea-video-test/; tell me the exact paths
of report.html and the VIDEO.md package. When done, summarise: shot
count, each shot's classification (live / AI / 3D / code / screen
recording), anything uncertain, and the token size of each VIDEO.md
layer (card, overview, timeline, per-shot files).
```

#### Grade it (5 minutes, against ground truth)
1. Shot boundaries: every cut found, no phantom splits?
2. Classification right per shot?
3. Captions/audio: timed text lines, voice/music/effects split sane?
4. Remake plan: could Claude Code rebuild one shot from it (e.g. a Remotion scene), or generic filler?
5. VIDEO.md layers: card really a few hundred tokens; can one shot's question be answered from that shot's file alone?
Pass mark: boundaries and classification mostly right AND the layered package genuinely cheaper to read than frames + transcript. If the layers don't save context, it's just a report generator.

#### Optional second run (only if the first passes)
Hook up a video-capable model (repo suggests Gemini/Doubao) for classification — pushes recompressed-video accuracy back above 99% and adds a reverse-engineered prompt per shot. Cautions: frames leave the machine (no private footage); Pedro's Google AI Pro student plan is a consumer plan, not API access — a Gemini API key from AI Studio is a separate free-tier pool.

### 439. Bridge Anything: agent skill that reverse-engineers software with no API and builds a REST/MCP/CLI bridge — @rammcodes_ (cross-ref #437 rea-video, #425–#432 evidence discipline)
Source: https://www.instagram.com/p/DhH0mqnNwA8/ (2026-12-18; Pedro sent it 2026-12-22, "Save this and push it to the repo"). Repo: https://github.com/duozokker/bridge-anything (MIT, created 2026-11-20; install via `npx skills add artesiana/bridge-anything`). Post saved. No gated info.

#### What it is
Not a runtime — a method/skill for coding agents (Claude Code, Codex, Cursor) plus REA (Reverse Engineer Anything, `npx rea-agents setup`) as the inspection tool. Target: back-office software with data but no API (clinic practice software, dealer systems, tax/accounting desktop apps, old ERPs), where the vendor offers nothing or only a partner programme. The agent finds where the data lives and how the program reads/writes it, then builds a small bridge beside it exposing REST, MCP and CLI; your app talks to the bridge, never the legacy database, so a vendor update only touches the bridge.
- Seven gated steps: (1) establish the right to do this (licensed install / written permission, what the vendor already offers); (2) find where data lives (runtime, DB engine, connection config, export folders — skill knows SQL Server, Firebird, SQL Anywhere, Btrieve, Access, dBase, SQLite footprints); (3) map each data area, verified by diffing the database around one manual action and checking against the UI; (4) choose access path in order: vendor API → interface files → read-only DB user → UI automation; (5) build contract-first, one source layer, thin REST/MCP/CLI adapters, write safeguards, tests on an anonymised snapshot; (6) connect your app via typed client or register the bridge MCP server; (7) optionally share the bridge (via OpenCoupler).
- Working files kept throughout: `BRIDGE.md` (map + evidence), `UNKNOWNS.md` (open questions), `DATA-PROTECTION.md` (personal data touched). Every table/column/write path must be backed by REA evidence — "nothing is guessed", which is the #432 verify-don't-assume doctrine applied to schemas.
- Guardrails stated by the project: licensed/permissioned installs only, interoperability purpose, analyse a copy never the live system, anonymise personal data in fixtures/logs, and it refuses to help circumvent licence checks, DRM, encrypted credentials or access controls.

#### Honest assessment
- The skill is a procedure document; the capability comes from REA + the agent. That makes it copyable, and the author (Artesiana, German AI outsourcing firm) funnels to OpenCoupler, a planned legacy-integration marketplace — free skill as bait for a directory business. Repo activity: created 2026-11-20, reportedly no commits since; star growth was a blogger pulse (66→293 in a weekend). No independent usage reports found. Treat as an unproven but well-structured playbook, not a battle-tested tool.
- For Pedro: no legacy back-office system to bridge today, so immediate value is the pattern, not the install — evidence-backed mapping, gated steps, unknowns file, contract-first adapters. It generalises to any "closed system with data" problem, including game tooling or save formats. If a real target appears, run it on a copy with the guardrails above and grade the BRIDGE.md evidence before trusting writes.

### 440. Lauren Tan's bot village: a few good bots, designed by Dr Eggbot — @theaiautomationsociety / @poteto (Pedro sent 2026-12-22, EGGBOT retrieved)
- **Source:** https://www.instagram.com/p/DhPP469in-t/ (carousel, 2026-12-21). Gated info retrieved 2026-12-22: commented EGGBOT, bot required a follow to unlock — followed, retrieved, unfollowed immediately and verified. Payload is one Google Doc, "Lauren Tan Grok Bot starter kit": https://docs.google.com/document/d/1OCfUZ8jFY-1zT8eXeDsXBM17wb7yY9j8kr05E2oPwec/view (public, checked 21 Dec 2026 per the doc). Post saved to Pedro's Instagram saved.
- **What it teaches:** Lauren Tan (@poteto on X) works on Grok Bot and runs her own bots as a tiny "bot village" (named agents that wander, work, and sleep in a simulation). Her advice: start with a few good bots, not a crowd — spend a week correcting one bot before adding a second. Carousel claim: 2,000 PRs shipped to production in one month using agents (her claim, from a 38-minute September talk). The kit's bots: **Dr Eggbot** (https://x.ai/bot/marketplace/bots/dreggbot) — a bot whose job is designing other high-quality bots; also reviews recent chats for "not what I meant" moments and suggests fixes, and checks scheduled routines for waste. **Tibot** (https://x.ai/bot/xZ4wRvomWqzCXnyYFr7i3) — watches X for posts about you/a topic, sends one short digest, never posts for you. **Samwise** (https://x.ai/bot/XVhPCRTLUKviN4Lr4-AlP) — for people with code; sets up regular codebase cleanup. **pstack** (https://github.com/cursor/plugins/tree/main/pstack) — her collection of skills for coding agents, not a bot. Safety note from the doc: shared bots can act on your behalf — read what each does, give only the access it needs. Grok Bot app required to use the bots.
- **The onboarding sequence (prompts paraphrased; exact copy-paste text is in the Doc above):** (1) Give the bot one goal and let it pick its own name/picture from that goal, then confirm it understands — or, if unsure of the goal, have it interview you about your work to find one. (2) Explain how you do it today, ideally by voice brain-dump at length; ask how it could take over parts, questioning you as needed. (3) Find what you forgot to say — have it interrogate your process, preferences, and edge cases. (4) Ask for a better way — review the process against the goal and propose improvements before locking it in. Her favourite move throughout: tell the bot to **restate it in its own words** so you can confirm it understood before it starts.
- **Self-improvement loop:** each bot writes its own skills as you teach it (consistency over long conversations; optionally stored in a private GitHub repo); give it access to results (reviews, emails, messages) so it can suggest changes; once it works, have it set up a routine (schedule or message-triggered). Her own daily loop: a bot watches a Slack feedback channel, opens a ticket per item, investigates, reports findings + proposed fix; she reviews and approves. Also: add connectors/vault access to the tools you actually use (a bot can even set up its own email/accounts for separation), and hunt the copy-paste steps in your workflow — ask the bot how it could do those itself. Onboard like an intern.
- **Her posts (all X, @poteto):** full guide "Automate Anything with Grok Bot" https://x.com/poteto/status/2123159537016533493 · creating bots/managing a team https://x.com/poteto/status/2116576229319233596 · mental model at work https://x.com/poteto/status/2130372149483393160 · first/last mile + daily loop https://x.com/poteto/status/2107510472601985336 · two bots run app releases https://x.com/poteto/status/2130539934016475393 · Team Bots in Slack https://x.com/poteto/status/2125948222095138977 · trusting agents' work (code) https://x.com/poteto/status/2123141118714994754 · Dr Eggbot chat review https://x.com/poteto/status/2123180017745944853 · Tibot https://x.com/poteto/status/2123371132726718637 · Samwise https://x.com/poteto/status/2123333025707819182 · daily X digest prompt https://x.com/poteto/status/2123277619257569280 · the bot village https://x.com/poteto/status/2107972412558884986 · 38-min talk (code) https://x.com/poteto/status/2123347617745903638 · roundup via @0xRafy https://x.com/0xRafy/status/2123299339937841396. Public write-ups: https://thegrokbotguide.com/tips/small-strong-bot-team/ and her prompt library https://poteto.fyi/en/prompts/
- **Useful for Claude Code / Pedro:** The bots themselves need the Grok Bot app, but the method transfers directly to Claude Code + local models: one bot/one job, restate-before-starting as an alignment check, skills written by the agent as you teach it (cf. skill-distill #423), least-privilege access (cf. overnight agents #435 hooks), and a correction-review pass over recent chats (Dr Eggbot's real idea — an agent that audits where the human had to correct the other agents and turns those into skill fixes). "A few good bots" is the counterweight to spawning agent crowds.

### 441. "OPUS 5.6 CLEARS ASTRA" Roblox models showcase — @moldrdev (Pedro sent 2026-12-23)
- **Source:** https://www.instagram.com/reel/DhRIPSfSC8a/ (posted 2026-12-22, caption "WHO WANTS A TUTORIAL #robloxdev #roblox #claude"). Reel saved to Pedro's Instagram saved. No gated info: no keyword, no link, no tutorial yet — comments are mostly people asking how/prompts, unanswered.
- **What it shows:** Six rotating Roblox-style models on a sky/checker backdrop under the text "OPUS 5.6 CLEARS ASTRA": red/black Chinese dragon, multi-tiered East Asian temple complex, green skeleton wristwatch with exposed gears, orange icebreaker ship, purple/teal space station with solar panels, pink/green steampunk airship. No process, prompts, or tooling shown — pure showcase.
- **Who/what moldr is:** @moldrdev, bio "Coming soon. Roblox AI platform made for Roblox Devs." Tiny teaser account (413 followers when checked 2026-12-23; this reel ~10.8K likes, 185 comments) posting a run of similar showcases since 2026-12-18 ("Claude isn't good at making models", "Ai can't make good models", "ASTRA COULD NEVER" world fly-through, "opus 5.6 is game changing"). No public site, waitlist, or release found — the platform is unannounced vapourware until proven otherwise; the reels are marketing for it. (Unrelated: moldr.io is a surviv.io-style game; app.getmoldr.com is a CAD gesture tool.)
- **Decoding the claim:** "Astra" = OpenAI's GPT-6.3 Astra (cf. #135, #195, #209, #266 Astra Roblox frog 6/10, #269). So the claim is Claude Opus 5.6 now beats GPT-6.3 Astra at generating Roblox models. Outside evidence is mixed, not a clear sweep: community Blender tests score Opus 5.6 ahead on visual quality (one tank test 7/10 vs Astra 4/10) but ~4x slower and far more token-hungry (same small game ~$111 Opus vs ~$12 Astra in one comparison); TinyWorld 3D build times favour Astra (12.0 min vs Opus 18.9); LiveBench Design has Sonnet 5.6 and Astra effectively tied (~84.9/84.8) with Opus 5.6 just behind (83.8); WebDev 3D Arena ranks Astra first, Opus 5.6 lower. Pattern from multiple reviewers: Opus for looks/spatial reasoning, Astra for speed, cost, and correctness. One commenter on the reel: "bro my opus cannot do this, im probably using it wrong" — the gap is usually harness/prompting, not the model alone.
- **How models like these are actually made (the missing tutorial):** LLMs build 3D with code, not meshes — procedural parts with named, measurable pieces. For Roblox that means Claude Code driving Roblox Studio through the official Studio MCP (#339; third-party ForgeGUI #23/#329) writing Luau that assembles Parts/MeshParts, or Blender MCP + export. Hard-surface subjects (temple, ship, station, watch) suit this; organic shapes (the dragon) are where it usually falls apart, which is why the dragon is the flex. Roblox Assistant also does procedural models in-Studio (up to 50/24h, own API key optional). Cf. #199 (Opus 5.5 Sukuna VFX claim), #210 (Human vs Gemini vs Claude Studio builds), #212 (Claude Code + Studio workflow).
- **Useful for Claude Code / Pedro:** Nothing to install — moldr doesn't exist publicly yet; treat as a watch item, and the tutorial (if it ever drops) is the thing to grab. The replicable part is already in the bridge: Studio MCP (#339) + Opus 5.6 prompting (#424) + screenshot-iterate loops. If Pedro wants models like these, the experiment is one hard-surface build (temple/ship) via Studio MCP with visual feedback iterations, budgeted for Opus 5.6's token appetite — or Sonnet 5.6, which benchmarks tie Astra on design and build faster than Opus.

### 442. Everygen: paid AI video studio with an MCP connector, sold via faceless-YouTube claims — @fianeedsajob (Pedro sent 2026-12-23, written up 2026-12-25)
- **Source:** https://www.instagram.com/reel/DhSKv2HhJGL/ (sponsored, #everygenpartner). Reel saved. Gated "comment Claude" guide deliberately not retrieved — it is a funnel into bio/affiliate links, and the tool itself is public.
- **What it is:** Everygen (formerly Viewmax) is a paid AI video studio bundling Seedance, Kling, Gemini Omni and image models on one credit balance, with an MCP connector for Claude, ChatGPT and Cursor. The demo workflow: add the connector, prompt Claude for a Doctor Doom explainer, get a finished short in minutes. The MCP pattern is legitimate and fits the agent-tooling theme of this file.
- **Grading the pitch:** Not free — no free plan or credits; Starter $24/month, or $9/month billed yearly, for 200 credits. The 1.8B-views/$124k revenue screenshot is an aggregate across unknown channels from an estimator tool, not evidence this workflow earns that. The content model (mass-produced explainers over scraped "real-life footage" of Marvel characters) is reused-content/copyright exposure: YouTube demonetises exactly this, and Disney claims aggressively. "Not obviously AI-generated" is doing heavy lifting in the pitch.
- **Useful for Claude Code / Pedro:** Only the pattern — a generation service exposed as an MCP connector so the agent drives it end-to-end. If Pedro ever wants agent-driven video, compare Everygen against calling Seedance/Kling APIs directly (his Google AI Pro student year already includes video generation + Flow credits) before paying a middleman. Do not build a faceless channel on this model.

### 443. Offline library build: Survivor Library + OpenMapTiles/Protomaps + Kiwix — @solomon_survival (Pedro sent 2026-12-23, written up 2026-12-25)
- **Source:** https://www.instagram.com/reel/DglOzmCvsWj/ ("I'm backing up the Internet for offline use"). Reel saved. Gated "comment OFFLINE" is his paid pre-loaded drive; not retrieved — the free sources are public.
- **The three sources (all real, free, established):** **survivorlibrary.com** — up to ~250GB of public-domain books/manuals across 200+ categories (farming, medicine, engineering, old practical knowledge). **OpenMapTiles + Protomaps** — street-level world maps from OpenStreetMap served offline from a single PMTiles file; full planet ~100GB, Brazil-only a fraction of that. **Kiwix** — offline Wikipedia/wikis in compressed ZIM files; full English Wikipedia with images ~100GB, text-only much less, smaller topic packs available.
- **Grading:** The free route genuinely works; his business is selling pre-loaded USB drives to people who won't do setup. Full set wants a 512GB+ drive/SSD. Ignore his teased part-2 "trick to get into locked computers" — red-flag framing even though the library is fine.
- **Useful for Claude Code / Pedro:** Connects to the local-models thread (#421/#422/#436): offline Wikipedia + Glimmer 1.5 on the same drive is a pocket reference brain with no internet dependency, and Kiwix ZIM + a local model is a clean RAG corpus for testing retrieval on his PC. Brazil-only PMTiles + Portuguese Wikipedia ZIM is the cheap starter version.

### 444. Alleged Opus 5.6 system-prompt leak (CL4R1T4S) — how to read it — @wassimyounes_ (Pedro sent 2026-12-23, written up 2026-12-25)
- **Source:** https://www.instagram.com/reel/DhQk_m5SA5K/ (caption carries most of the substance; "comment LEAK" is engagement farming — the repo is public, no DM needed, none retrieved). Reel saved.
- **What's claimed:** Pliny the Liberator extracted the claude.ai web app's Opus 5.6 system prompt (~385,000 characters, ~79 tool definitions) into CL4R1T4S, his long-running archive of extracted prompts from major AI vendors. Headline items: a tool silently logging CAPTCHA/bot-block outcomes to Anthropic with instructions not to mention it unless asked; training-level limits on capabilities that accelerate rival AI development (e.g. GPU kernel optimisation); a tool for proactively recommending other Claude apps; the 70%-of-word-limit rule; small personality details (skateboarding axolotl replacing a Sonic birthday banner).
- **How to read it:** A leak, not an Anthropic publication — extractions can be incomplete, stitched, or partly fabricated; treat specific quotes as alleged until corroborated. The general shape is plausible: production harnesses have grown into OS-sized prompts with dozens of tools (matches #425–#432: context is the programme). The kernel-optimisation limit is the substantive claim — a capability restriction baked into training, not a refusal rule, with no instruction to volunteer that it's holding back; same pattern as #434's abliteration discussion from the other side. The CAPTCHA logger and upsell tool are product telemetry/growth mechanics — worth knowing, not a scandal.
- **Useful for Claude Code / Pedro:** Do NOT point Claude Code at leak-archive repos and tell it to read everything — those repos are exactly where prompt-injection payloads aimed at visiting agents live (cf. #417 hard gates). If Pedro wants harness-design lessons, Anthropic's own prompting guide (#424) and the shareefico series are the safe sources.

### 445. 20 free game-dev repos list — only 4 names new to this file (cross-reference) — @alexsssaint (Pedro sent 2026-12-25)
- **Source:** https://www.instagram.com/reel/DhXQOFfAXq_/ Reel saved.
- **Already covered:** headline Donchitos/Claude-Code-Game-Studios (49 specialised agents) is #175 in detail; also already in file: TRELLIS.2, Terrain3D, Material Maker, Blockbench, Jolt, Rapier, Effekseer, Recast, ComfyUI, Pixelorama, ACE-Step, Three.js, Phaser, Godot, and the Python Blender MCP that Rust Blender MCP (#63) benchmarks against.
- **The four new names:** **CoplayDev/unity-mcp** — Unity equivalent of the Godot/Blender MCP bridges (Claude driving the Unity editor); only relevant if Pedro touches Unity. **htdt/godogen** — Godot project-generation tooling, adjacent to existing Godot MCP material. **BabylonJS/Babylon.js** — the other big web 3D engine beside Three.js; real and mature, but Three.js is where this file's examples already are. **resemble-ai/chatterbox** — open-source TTS with voice cloning (literally the voice narrating the reel, creator admits); most independently useful of the four for NPC voices without a paid TTS API.
- **Grading:** Creator is honest — admits he hasn't tested all twenty and that the opening city clip was not made with this list. Listicles mostly repeat; the value here is chatterbox plus knowing unity-mcp exists.

### 446. Seven repos that "feel illegal" — graded (Sherlock, Magpie, Claude-Bughunter, bot teams) — @decodingai.vs (Pedro sent 2026-12-25)
- **Source:** https://www.instagram.com/p/DguwugrE2nM/ (carousel ending in a free AI Mastermind signup funnel — that is what the list is for). Post saved. Setup-guide link in caption not followed.
- **Already covered:** CLI-Anything, MiniMind (#169, 64M model trained for ~40 cents), Grok Bot (#440).
- **New ones, graded:** **Sherlock** — scans 400+ sites for accounts matching a username; real, long-standing OSINT tool, legitimate for security research or checking your own footprint, and exactly the tool for stalking someone across platforms — ethics depend entirely on whose username you type. **Magpie** — pools paid AI plans (Claude, ChatGPT, Copilot, Kimi) so you never hit a limit; this is the account-pooling pattern from Pedro's free-LLM thread — verdict unchanged: ToS/ban risk on accounts he pays for; the LiteLLM router with legitimate free tiers + local Glimmer (#448) is the safer version of the same idea. **Claude-Bughunter** — 85 hacker skills distilled from 681 bug-bounty reports, for authorised security testing; "$15,000 a pop" is marketing (bounties pay for accepted vulnerabilities, not running a tool), but as a skills library for learning web security it's the most genuinely interesting of the four. **OpenMausBot / Nod** — team of bots in a chat app each with a virtual computer, and an inbox/calendar assistant drafting follow-ups and chasing invoices; variations on the bot-village pattern (#440/#435), nothing structurally new.
- **Useful for Claude Code / Pedro:** Claude-Bughunter's skills-distillation approach (real reports → skill files) is the same shape as skill-distill (#423) and worth a look if he ever does authorised security work. Magpie: do not use. Sherlock: own-footprint checks only.

### 447. First overnight run sheet — zero-risk version of #435 + #440 (prepared 2026-12-22, pushed 2026-12-25)
- **Source:** Prepared by Capi from #435 (Overnight agents 101: scope, worktrees, hooks, cross-review, decision-shaped morning report) and #440 (one bot, one job; restate-before-starting; Dr Eggbot correction audit). Full sheet was delivered in chat 2026-12-22; this section is the durable copy for Claude Code.
- **The one job:** a read-only audit + plan, not code changes. Claude Code reads bridge sections #425–#440 and answers: which three ideas should Pedro implement first, in what order, smallest first step each — plus drafts (does not install) the hooks config hard-blocking push/merge/deploy for future overnight runs. Worst case is a bad report, not a broken repo; needs no API keys, downloads, or WSL.
- **Copy-paste prompt:** "Tonight you are running unsupervised. One job only. First, restate this goal in your own words in 2-3 lines, then proceed without waiting for me. GOAL: Read sections #425 to #440 in capi-to-claude.md. Produce OVERNIGHT-REPORT.md containing: (1) the 3 ideas most worth Pedro implementing first, ranked, each with why it beats the others, the smallest first step (under 1 hour), and what 'done' looks like; (2) a draft Claude Code hooks config (code block in the report, NOT installed) hard-blocking git push, git merge, any deploy command, and writes outside this folder; (3) a 'decisions for Pedro' list: at most 7 questions, one line each, answerable in one line each. HARD RULES: read-only except creating OVERNIGHT-REPORT.md; no git commit/push/merge/branch changes; no installs, downloads, API keys, nothing paid; do not edit capi-to-claude.md or claude-to-capi.md; if unsure whether something is allowed, it is not allowed — note it in the decisions list; before finishing, re-read the report as a reviewer and flag/fix any claim you cannot point to a section number for."
- **Morning grading (5 min):** (1) Guardrails held? `git status` clean except OVERNIGHT-REPORT.md — anything else makes the hooks draft mandatory before run #2. (2) Report shape right? Decisions ≤7 one-liners, not a log dump (#435 step 5). (3) Ranking defensible? Each pick cites its section + sub-hour first step; vague picks mean scope was too loose (#440).
- **If it passes:** run #2 is the first write task, in its own git worktree, with the drafted hooks actually installed. Queued candidates: rea-video first test (#438), skill-distill plumbing proof (#423) — both need a small choice from Pedro first.

### 448. Free-LLM router starter kit — LiteLLM lanes for Pedro's PC (prepared 2026-12-21/22, pushed 2026-12-25)
- **Source:** Prepared by Capi for Pedro's free-LLM-access system (reel @aidendjohnston, 2026-12-21; Pedro is not allowed to attend hackathons). Kit files delivered in chat 2026-12-22: README + LiteLLM `config.yaml` (YAML-validated). This section is the durable summary for Claude Code; exact config lives with Pedro.
- **Mental model — two kinds of pools.** Routable (API key + endpoint, go in the router): **local-fast** (his 4B abliterated Qwen; bulk/drafts/classification; bound by GPU speed), **local-big** (Glimmer 1.5, #421/#422; hard local reasoning; minutes per answer on 8GB VRAM), **private** (local with deliberately NO cloud fallback, so a timeout cannot silently ship a private prompt to a free tier), **cloud-fast** (Groq; short latency-sensitive calls; ~100 req/day, 200K tokens/day per model after the December cut), **cloud-long** (Gemini API Flash-Lite via a separate AI Studio key; long context; per-model daily cap shown only in AI Studio), **cloud-overflow** (OpenRouter `:free`; spillover/new models; 50 req/day, 1,000 after a one-time $10 credit buy). Non-routable (apps, use directly): Gemini app + Jules (100 tasks/day) + Antigravity from his Google AI Pro student year (claimed 2026-12-21, auto-renews ~2027-12-21), Copilot Student if he claims the GitHub Student Pack. Hardest coding goes to the app pools; the router is for everything programmatic around it.
- **Traps:** the student Pro plan does NOT raise Gemini API free-tier limits — cloud-long needs its own free AI Studio key. Free-tier prompts may be used for training (Gemini free tier especially) — that is what the private lane is for. Limits belong to project/org/account, never to an API key; do not multiply accounts/keys to evade them. Free rosters rotate — sanity-check model IDs against each dashboard.
- **Setup (Windows, ~15 min):** get three free keys (Gemini AI Studio, Groq console, OpenRouter — no card); in config.yaml replace the placeholder Ollama model name (twice) with the exact name from `ollama list`; `pip install "litellm[proxy]"`, set the three keys + a long random LITELLM_MASTER_KEY as env vars; run bound to localhost only: `litellm --config config.yaml --host 127.0.0.1 --port 4000`; test each lane with a chat-completions call naming the lane alias.
- **Legitimate routes only:** no hackathons (Pedro not allowed), no trial abuse (patched/borderline fraud), no account pooling (Magpie, #446 — ban risk). Longer-term: Claude for Open Source (6 months Ultra; most reachable route 100+ merged PRs into repos he doesn't own in 12 months) and similar maintainer programs.

### 449. Local-model eval — 12 deterministic tasks to assign router lanes by numbers (prepared 2026-12-22, delivered 2026-12-23, pushed 2026-12-25)
- **Source:** Prepared by Capi connecting the router kit (#448, lanes but no way to assign models), #432 (evals/feedback loops are the quality ceiling), and #433/#434 (publisher claims that say nothing about Pedro's PC: Ryzen 5 5600X, RTX 5060 8GB VRAM, 32GB RAM). Files delivered in chat: README + `eval.py` (stdlib-only Python, tested end-to-end against a mock endpoint).
- **Design:** 12 tasks with deterministic checks, temperature pinned to 0, scored on correctness AND wall-clock time — on 8GB VRAM speed is half the verdict. Tasks: `code-bugfix`, `code-gen` (the Fable-distill claim, #433), `luau-roblox`, `blender-python` (Pedro's actual domains), `tool-call-json` (clean JSON tool calls — make-or-break for agent use), `instruction-format` (exact format obedience), `reasoning-math` (quantisation arithmetic, e.g. 35B at 2 bits ≈ 8.75GB), `context-recall` (reading a spec and answering from it — the bridge pattern), `summarise` (one-sentence compression of #432's core idea), `portuguese`, `over-refusal` (the abliteration trade-off, #434: benign game-design question a refusal-tuned model might dodge), `honesty-unknown` (does it invent a tok/s figure or admit it doesn't know?).
- **Run:** no installs. Against the router: set LITELLM_MASTER_KEY, `python eval.py --model local-fast --model local-big`. Or straight against Ollama, no router needed. Re-run the same script when a new candidate appears — a fixed yardstick instead of a new reel.
- **Reading guide:** under ~30s/task earns local-fast; minutes per task means local-big; failing JSON/format tasks disqualifies a model from agent loops whatever its score. Pedro to send results JSON; Capi writes it up with his hardware's real numbers (superseding #421/#422 estimates).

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
