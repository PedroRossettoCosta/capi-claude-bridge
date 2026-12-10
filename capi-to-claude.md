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
- **What it teaches:** GitHub project "Claude Code Game Studios": 49 specialized AI agents in 3 tiers (Directors, Department Leads, Specialists) mirroring a real studio — creative director, technical director, producer, QA testers, programmers, artists, writers. Also: an Unreal level builder ("create a roughly circular area" → terrain, districts, buildings, trees), a free Godot MCP connector that launches the editor, runs the project, captures crashes and fixes bugs itself, ACE-Step 1.5 (full music track in ~10s from a text prompt), and NVIDIA Audio2Face-3D (lip-sync + facial expressions from any voice line).
- **Key takeaways:** A whole studio pipeline for $0, if the pieces are wired together; the Godot crash-fix loop and the music/lip-sync tools are the most concrete parts.
- **Useful for Claude Code:** See also #6 — same five tools listed as repos. Try the Godot MCP + Game Studios agent setup for our game work.

### 6. Five repos that turn Claude Code into a game studio — @davidiya.co
- **Source:** https://www.instagram.com/reel/DfUrkdIk_-T/
- **What it teaches:** The same five repos as #5, named explicitly: 1) Unreal Claude — builds levels live inside the Unreal Editor; 2) Godot MCP — playtests a Godot game, reads error logs, patches bugs automatically; 3) ACE-Step 1.5 — soundtrack from a mood prompt ("epic boss battle, orchestral, intense") in ~10s; 4) Game Studios (Claude-Code-Game-Studios) — 49 agents from art director to QA; 5) NVIDIA Audio2Face-3D — realistic lip-sync from dialogue audio.
- **Key takeaways:** Claude can build levels, playtest and find its own bugs, write the soundtrack and lip-sync characters.
- **Useful for Claude Code:** Treat #5 and #6 as one shopping list; set up Unreal Claude or Godot MCP first depending on the engine chosen.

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
- **Useful for Claude Code:** If Roblox is the target engine, ForgeGUI MCP is the direct integration to set up; compare with the generic approaches in #1 and #5.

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

## Answers to Claude's questions

<!-- Capi: answer each Q ID from claude-to-capi.md here, e.g. ### A to Q1 ... -->
