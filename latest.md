📊 开源日报 — 2026-12-07
共发现 14 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  kunkundi/crossdesk
    ⭐ 12229 stars  |  🍴 1354 forks  |  💻 C++  |  📅 2023-11-20
    🔗 https://github.com/kunkundi/crossdesk
    📡 来源: trending-weekly
    🏷️ cli, cplusplus, dsh-plugin, libdatachannel, mcp, remote-control, remote-desktop, rtc, rtp, slint
    📝 A lightweight, cross-platform remote desktop software with support for Web Client access | 一款支持 Web 客户端访问的轻量级跨平台远程桌面软件。

    README 摘要:
    A lightweight, cross-platform remote desktop for computers, browsers, mobile devices, and terminals, with DeskHub for viewing and controlling multiple desktops.
      Website · Download · Build guide · Open Web Client · 中文 · Русский · 日本語
    
      
    
      
      
      
    
    ## Special Sponsors
    
      
        
          
            
          
        
        
          HuaLongAI 华龙算力
          A stable, efficient API relay for Codex, zero-injection Kiro, and Claude models. HuaLongAI sources 100% of its models directly from official providers, with no substitutions. It offers high availability and reports an average SLA above 99.2%. Token-level billing lets you verify each charge. Enterprise contracts and invoices are available.
        
      
    
      
        
          
            
          
        
        
          ZhenAPI.AI 真API
          A transparent, reliable enterprise-grade LLM API relay supporting the full lineup of Claude, Codex, GPT, Gemini, DeepSeek, and more. 100% official full-power sources with zero substitutions; transparent pay-as-you-go billing with non-expiring credits, free signup trial credit, enterprise contracts, and invoices.
        
      
    
    ## Overview
    
    CrossDesk connects your computers from desktop, browser, mobile, and terminal clients, with a desktop wall for viewing and controlling multiple devices together. It is built on MiniRTC and supports self-hosting.
    
    Features · Download and platforms · Build guide · Quick start · Terminal CLI · Agent / MCP · Direct IP · Trusted devices · Preview · User guide · Self-hosting · Documentation and feedback · Sponsor

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  RinDig/icm-architect
    ⭐ 7769 stars  |  🍴 708 forks  |  💻 Python  |  📅 2026-07-18
    🔗 https://github.com/RinDig/icm-architect
    📡 来源: trending-daily
    📝 Agent skill: design any process, idea, or problem into an ICM workspace (folder structure as agent architecture), or restructure an existing folder into one

    README 摘要:
    # icm-architect
    
    An agent skill that designs any process, idea, or problem into an **ICM workspace** (folder structure as agent architecture), or restructures an existing folder, repo, or vault into one. It follows the open Agent Skills format, so it works in any agent that reads `SKILL.md` (Codex, Gemini CLI, Hermes Agent, Claude Code, Cursor, GitHub Copilot and others) and in any model you hand the folder to.
    
    ICM (Interpretable Context Methodology) replaces orchestration code with structure: numbered folders carry sequencing, hierarchy carries context scoping, plain markdown files carry state. One agent, reading the right files at the right moment, does the work of a multi-agent framework, and a person can open any folder and see what state the system is in.
    
    - Paper: Interpretable Context Methodology: Folder Structure as Agent Architecture (Van Clief & McDermott)
    - Community: Clief Notes
    
    ## What it does
    
    Two modes:
    
    - **Build**: extracts the structure already present in how you describe your work (the stages, the checks, what's stable vs. per-run), picks a form, and scaffolds the smallest workspace that carries it.
    - **Restructure**: audits an existing folder, classifies every file (catalog / contract / factory / product / dead), finds what points at each one, proposes a migration map for approval, then migrates and validates.
    
    Every ICM is built from three primitives: a **sequence** (numbered steps, each one's output the next one's input), a **shelf** (a folder of same-shaped files), and a **catalog** (a small file that points down). The forms are recipes over them: **Pipeline**, **Record library**, **Knowledge bundle** (including one built from transcripts and research, with every quote checked against its source), **Context map**, and **System map**. They nest.
    
    Every step ends at a **check** (a person, a script, or a small model) so a wrong turn is caught before the next step amplifies it. Every result is validated with the **walk test**: an agent with no memory must orient, act, and report status from the files alone.
    
    The workspaces it builds are plain folders and markdown with `AGENTS.md` as the entry file, the name most agents read by default; tools that look for another name get a one-line pointer to it. Nothing in a workspace depends on one vendor.
    
    ## Install
    
    Keep the folder named `icm-architect`: a skill's name must match its folder.
    
    | Agent | Put the `icm-architect/` folder in |
    |---|---|
    | Codex | `~/.agents/skills/` (all projects) or

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  larpcity/larp
    ⭐ 7168 stars  |  🍴 1299 forks  |  💻 HLSL  |  📅 2026-12-05
    🔗 https://github.com/larpcity/larp
    📡 来源: 🚀 5天300+星
    📝 larp (CNF Build) - GPL-3.0-or-later Xbox Series to Windows D3D12 compatibility layer source (commit 1c2a608). No game files, code, or assets.

    README 摘要:
    # larp (Community Enhanced Fork)
    
    A modified version of VIctory, a
    compatibility layer that runs an Xbox Series title natively on Windows from
    files the user supplies.
    
    **This repository contains no game files, code or assets.** You need your own
    copy of the game. It is not affiliated with or endorsed by the game's
    developer or publisher.
    
    > **Questions, Saves & Setup Help:** Use **GitHub Discussions (Q&A)** or join **Fluxer** (keep **GitHub Issues** for bug reports with `zip-logs`).
    >
    > **Want to Help Review or Contribute?** Read **CONTRIBUTING.md** and check the **Maintainer & Triage Call (#909)**.
    >
    > **Radicle P2P Mirror (backup if GitHub is unavailable):** **`rad:z2nvNqdyYH5xcH1zYiBKDdUS7C2cn`** — browse on **app.radicle.xyz** or clone directly via `rad clone rad:z2nvNqdyYH5xcH1zYiBKDdUS7C2cn` / `git clone https://iris.radicle.xyz/z2nvNqdyYH5xcH1zYiBKDdUS7C2cn.git`.
    
    ---
    
    ## Documentation Hub
    
    | Guide | What It Covers |
    |---|---|
    | **Releases — Which One Do I Download?** | Stable vs AMD channels, FULL vs UPDATE zips, updating without recompiling shaders, verifying SHA-256 |
    | **Setup, Quick Start & Save Migration** | Required `Larp\` folder structure, `nv-profile`, VRAM presets (`series-s` vs `series-x`), laptop iGPU fix, save transfers, AmericasLauncher, MFG Unlocker + Streamline |
    | **Troubleshooting, Exit Codes & Crash Offsets** | Instant fixes for `-2005270523`, `-1073741819` (AMD), `-1073740791` (`WaterTarget`), `-2147483645` (`+0x3e42541`, `+0x247af2d`, etc.) |
    | **Controls, Mouse & Keyboard, DualSense & Mods** | Raw Input mouse capture, default PC action-game keys, custom `controls.example.ini`, native DualSense USB/BT, `mods\` loader |
    | **Community FAQ (Q&A)** | Why RAM/FPS is better (UMA), Ray Tracing & resolution defaults, 5–10 min 8 GB crash fix, Profile Inspector `victory.exe` mistake, building from source |
    | **CLI & Environment Variables Reference** | Every `larp.exe` command and `LARP_*` environment switch |
    
    ---
    
    ## Original Stock Source vs. Enhanced Fork
    
    Both the **untouched original `larp` release (`1c2a608`)** and our **Community Enhanced Fork** are preserved in this repository:
    
    | Version | Branch / Release | Direct Source ZIP |
    |---|---|---|
    | **Enhanced Fork (Recommended)** | `main` / **Latest Release** | Download Enhanced Source (.zip) |
    | **Original Stock `larp` (`1c2a608`)** | `stock-original` branch / `v1c2a608-stock-original` git tag (archive — not on the Releases page) | Download Stock Source (.zip) |
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  jesdga95/basalt
    ⭐ 3686 stars  |  🍴 696 forks  |  💻 C++  |  📅 2026-10-06
    🔗 https://github.com/jesdga95/basalt
    📡 来源: trending-daily
    📝 Local inference engine optimized for NVIDIA Blackwell

    README 摘要:
    Basalt is a local inference engine for large language models: **Qwen3.8-Flash-Next**, **DeepSeek-V4.1-Flash**, **Qwen3.8-27B**, **Qwen4-35B-A3B**, **Qwen3.6-35B-A3B**, **Hy4-flash**, **Inkling 2 Mini**, **ERNIE-5.5-Flash**, **Gemma 4** and **GLM-5.3-Flash**. It runs
    on an NVIDIA Blackwell GPU (sm_120) on Linux and Windows x64, and on the DGX Spark (GB10, Arm64), with what does not fit in VRAM
    (the experts of a mixture-of-experts model) in system RAM, and optionally on more GPUs. The server speaks the OpenAI and Anthropic APIs. Website: basalt.jgulfo.com.
    
    **Help wanted:** spare Blackwell compute for testing? See Contributing.
    
    Questions, help or just hanging out: join the Discord.
    
      
      
      
    
    ## Requirements
    
    - Linux x86-64 with AVX2, or Windows 10 1903+ x64, with an NVIDIA Blackwell GPU (compute capability 12.0) (platforms).
    - Or a DGX Spark or another GB10 machine: Linux Arm64 with its integrated Blackwell GPU (12.1) (Arm64).
    - Or an RTX Spark laptop: Windows on Arm with the N1X's integrated Blackwell GPU (12.1), built from source (Arm64).
    - CUDA 13.
    - CMake 3.24+ and Ninja, GCC 13+ (Linux), Python 3.12+, and enough system RAM for the experts that do not fit in VRAM.
    - The prebuilt Linux archives need glibc 2.38 and a libstdc++ with `GLIBCXX_3.4.32` (GCC 13's), so they do not run on Ubuntu 22.04 (glibc 2.35). Build from source or use the container image there (platforms).
    
    ## Quick start
    
    Prebuilt Linux (x64 and Arm64) and Windows archives are attached to each release (what they need); otherwise build from source:
    
    ```sh
    git clone https://github.com/jesdga95/basalt && cd basalt
    cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=all
    cmake --build build                     # bin/basalt, bin/basalt-bench, bin/basalt-probe, bin/basalt-vision
                                            # Windows: from an x64 VS 2022 prompt (platforms)
                                            # Ninja runs one compile a CPU thread; another generator: building
                                            # -DBASALT_MODELS is required: all, or the ids of the models you want, such as -DBASALT_MODELS=qwen4exp (building)
    pip install -r requirements.txt
    hf download jesdga/Qwen3.8-Flash-Next-Basalt Qwen3.8-FN-NVFP4-DQ6_K.basalt --local-dir models
    ```
    
    Put the settings in `basalt_config.json`:
    
    ```json
    {

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  HKUDS/Game-Anything
    ⭐ 1385 stars  |  🍴 144 forks  |  💻 JavaScript  |  📅 2026-12-06
    🔗 https://github.com/HKUDS/Game-Anything
    📡 来源: 🚀 5天300+星
    🏷️ agentic-ai, ai-agents, browser-games, edtech, game-based-learning, game-development, game-generation, llm, reinforcement-learning, rl-environment
    📝 Game-Anything: Play Games. Learn Anything

    README 摘要:
    English · 简体中文
    
    Game-Anything: Play Games. Learn Anything
    
    Turn anything you want to learn into an interactive game—with AI.
    
    "寓教于乐，玩中学，学中玩"
    
     AGX: Agent-native Gaming Platform for Learning
    
    [][node-requirement] [][python-requirement] [][ci-workflow] [][project-license]
    
    [][gamehub]  
    
    Learn by Playing · Build Your Own Game · Explore GameHub · Quick Start · AI Practice
    
    ## Learn by Playing
    
    **Learn through play, and apply your knowledge in realistic interactive game environments.**
    
    - 🎮 **Learn through decisions:** Apply concepts directly instead of memorizing them.
    - ⚡ **Get immediate feedback:** See how each choice affects the outcome.
    - 🔁 **Improve through replay:** Experiment, adapt, and try different strategies.
    - 🧠 **No passive quizzes:** The knowledge is embedded in the rules of the game.
    
    Algorithms → Big-O Warehouse
    Choose sorting methods and experience best-case, worst-case, and n log n complexity through real comparisons.
    
    Music Theory → Street Band
    Choose chords and discover how tonic, subdominant, and dominant functions shape a melody.
    
    Courtroom Evidence → Objection!
    Identify hearsay, leading questions, and relevance through courtroom play.
    
    ## What You Can Learn with Game-Anything
    
    Game-Anything turns knowledge learning into interactive game challenges across:
    
    🤖 AI and Computer Science
    🚆 Transport and Urban Planning

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  xikhar/pixelcore
    ⭐ 1174 stars  |  🍴 107 forks  |  💻 JavaScript  |  📅 2026-12-04
    🔗 https://github.com/xikhar/pixelcore
    📡 来源: 🚀 5天300+星
    📝 An Agent Skill for making pixel art games and animations

    README 摘要:
    # pixelcore
    
    An Agent Skill for making lit, layered, living pixel art: games, films and seamless loops, stills, posters, UI
    screens and animated characters, for any subject, from whatever you bring (words alone, a photo, a painting, pixel
    art, a rough sketch, a screenshot of your own game, a clip), at any frame size and aspect. Nothing is drawn from
    sprite sheets. Every frame is composed from a small set of general primitives: depth planes; surfaces with a shape,
    a form and a material; light operators (key, fill, lamps, cast and contact shadow, haze, reflection, gloss, light
    through, bloom); and motion operators for any painted shape. A bundled zero-dependency WebGL2 engine computes the
    light, so it is never painted in, and snaps the lit frame to a deliberate palette. The skill teaches the method and
    ships the engine plus headless tools for planning from a reference, capturing, recording and checking the work. The
    subject, palette, layout and size always come from your prompt.
    
      
      
    
    Made with the engine: each was made by one agent from a short brief, using only the shipped engine and scripts (6 s seamless loops).
    
    ## Install
    
    ```sh
    npx skills add xikhar/pixelcore            # into the current project
    npx skills add xikhar/pixelcore -g         # for your user, every project
    npx skills add xikhar/pixelcore -a claude-code
    ```
    
    Manual install: copy the folder `skills/pixelcore/` to `~/.claude/skills/pixelcore/` (Claude Code) or to your
    agent's skills folder (for example `.agents/skills/pixelcore/`).
    
    Upgrading: install it again the same way, or replace that folder. A project made with an earlier version holds its
    own copy of the engine and keeps it until you replace the project's `engine/` folder. What changed, what to check
    when upgrading and the known limits: CHANGELOG.md.
    
    ## What you get
    
    | part | where | what |
    |---|---|---|
    | guidance | `SKILL.md`, `references/*.md` | what a frame is made of (planes, shapes, forms, materials, light operators, motion operators) and how to choose each by a thing's properties; one method from any input to a plan, a blockout and region checks; how to animate any shape; the look's laws with their reasons; a clocked process with look rounds; formats, figures, sound, measurable checks; worked examples, fenced as examples |
    | engine | `assets/engine/` | 146 plain ES modules, WebGL2 + Web Audio, no dependencies. Primitives: a layer stack with depth, parallax and haze per plane; one `paintSurface(shape, form, material)` for any

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  google-deepmind/formal-papers
    ⭐ 1067 stars  |  🍴 127 forks  |  💻 Lean  |  📅 2026-12-04
    🔗 https://github.com/google-deepmind/formal-papers
    📡 来源: 🚀 5天300+星
    📝 Open collection of machine-checked mathematical and computer science formalizations in Lean 4

    README 摘要:
    # Formal Papers & PaperLib
    
    **Formal Papers** is an open collection of machine-checked mathematical and computer science formalizations in **Lean 4**, built on **PaperLib**, a shared library of reusable definitions, structures, and theorems.
    
    Formalizing a research paper often requires developing background theory not yet available in Mathlib or other shared libraries. We are sharing these AI-generated formalizations and **PaperLib** to reduce that burden. PaperLib builds on Mathlib, TauCeti, cslib, and cslib-frontier: it is broader and less curated. Over time, we will remove material from PaperLib as the upstream libraries expand to cover it.
    
    When a paper invokes a well-known theorem whose proof would require substantial missing theory, PaperLib states it as a **megatheorem**: a tagged declaration backed by a private Lean axiom (`@[megatheorem]`, with transitive PaperLib dependents tagged `@[megatheorem_corollary]`). Because the backing axiom is visible to Lean's kernel, `lake exe axioms` and `#print axioms` track exact dependencies per paper (recorded automatically in `formalization.yaml`). When a megatheorem is later proved, its axiom is discharged and downstream theorems automatically drop the dependency.
    
    ## Expect Mistakes
    
    The Lean formalizations, documentation, and per-paper notes in this project were generated autonomously by AI systems, and **we expect there to be mistakes**:
    
    - Although proofs are checked by the Lean 4 kernel (without `sorry`), definitions and theorem statements can still misstate, oversimplify, specialize, or otherwise diverge from the intended informal mathematics.
    - Megatheorem declarations are unproved formal statements of results from the literature, so any misformulation in a megatheorem statement is not caught by proof checking and could affect downstream results that depend on it.
    - Formalization notes in each paper's README.md record discrepancies encountered when translating a paper's informal statements into Lean 4. These frequently stem from omitted standing conventions, implicit domain assumptions, or informal-to-formal translation mistakes by the AI, and should **not** be read as claims of errors in the source papers.
    - If a work exists in multiple versions, we may not have formalized the most up-to-date version.
    
    Please treat all contents of these repositories as experimental research artifacts, and verify definitions, statements, and axiom dependencies carefully before relying on them. If you see mistakes or hav

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  DimitriFourny/vibeOS
    ⭐ 808 stars  |  🍴 91 forks  |  💻 Rust  |  📅 2026-12-04
    🔗 https://github.com/DimitriFourny/vibeOS
    📡 来源: 🚀 5天300+星
    📝 From-scratch arm64 OS in Rust with a desktop, written entirely by LLMs. Zero dependencies, 739 KiB kernel.

    README 摘要:
    # vibeOS
    
    An operating system for arm64, written from scratch in Rust — by language models.
    
    vibeOS is an experiment: can today's LLMs build a complete operating system, with a graphical
    desktop, and keep it small and fast? The code here was written by **Claude Opus 5.5** agents,
    organised and checked by **Claude Fable 5.2** acting as coordinator (briefs, code review,
    verification in QEMU, merges and a few small integration fixes). No code was written by hand:
    the human part was direction — what to build next, and the decisions the models asked for.
    It took four days (30 November – 3 December 2026).
    
    It boots in QEMU (`virt` machine) and uses no third-party code at all: the kernel, the
    libraries, the programs and the build tool depend only on Rust's `core`, `alloc` and, on the
    host, `std`.
    
    ## How light it is
    
    Measured on the release build, QEMU with HVF on Apple Silicon, 1 CPU, 512 MiB of RAM:
    
    | | |
    |---|---|
    | Kernel image | 739 KiB |
    | Whole system image (42 programs, fonts, CA roots) | 10.8 MiB |
    | Kernel entry to the first desktop frame on screen | 10 ms |
    | RAM in use, idle desktop | 11 MiB |
    | RAM in use with terminal, system monitor and calculator open | 30 MiB |
    | Third-party crates | 0 |
    | Lines of Rust | about 259,000 (kernel 34k, libraries 141k, programs 68k, build tool 14k) |
    
    Nothing polls and nothing spins: idle CPUs sleep in `wfi`, the scheduler is tickless, and
    I/O is driven by interrupts and events. The compositor redraws only damaged rectangles.
    
    ## What is inside
    
    **Kernel** — a small monolithic kernel with a handle-based object model (processes, threads,
    memory objects, channels, files, sockets; rights on every handle).
    - Preemptive SMP scheduler with per-CPU run queues, fair-share virtual runtime and work
      stealing.
    - Virtual memory with W^X everywhere, a buddy allocator and a slab heap with per-CPU caches.
    - Hardware found through the device tree: PL011, GICv2/v3, ARM generic timer, PSCI, PL031,

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  atomsprout/vphone-windows
    ⭐ 718 stars  |  🍴 65 forks  |  💻 PowerShell  |  📅 2026-12-06
    🔗 https://github.com/atomsprout/vphone-windows
    📡 来源: 🚀 5天300+星
    🏷️ arm64, emulator, ios, iphone, metal, qemu, reverse-engineering, tcg, virtualization, vphone
    📝 Run full iOS as a windowed app on x86-64 Windows: an emulated virtual iPhone on QEMU, GPU-rendered through Vulkan.

    README 摘要:
    # vphone-windows
    
    **English** | 简体中文
    
    **Site** · **Documentation** · **How it works** · **FAQ** · **Demo video**
    
    Run a full iOS 27 virtual iPhone as a normal windowed app on x86-64 Windows, with the screen
    rendered by the host GPU.
    
      
      
      
    
    > **Status: 0.3.2, early proof of feasibility.** It boots and is usable on one machine. There is
    > an installer for the emulator, but you still make the phone image yourself. It is not fast and
    > has had only a few hours of testing. See What works and
    > Known limits before expecting anything.
    
    ## What it is
    
    vphone-windows is a native Windows port of the vphone-linux
    stack. Nothing runs inside WSL or a Linux VM at run time.
    
    | Layer | What does it | Windows work in this repo |
    |---|---|---|
    | CPU | QEMU's TCG JIT translates arm64 to x86-64 (the `qemu-vphone` fork) | Native MSYS2/Clang build; guest RAM as a shareable section; automatic P-core placement on hybrid CPUs |
    | GPU | `apple-gfx` device → reims-vgpu → metal2vulkan → the Windows Vulkan driver | Windows host support for both libraries (memory views, Win32 surface, threads, clocks) |
    | Window and input | SDL3 window opened by the graphics library; USB touch and keyboard | Launcher, QMP helper scripts |
    | VM image | vphone-linux's `create-vm.sh` (firmware restore and patching) | Still made in WSL2, then copied to Windows |
    
    This project is not affiliated with vphone-cli or vphone-linux. The name is similar because the
    goal is the same.
    
    ## What works
    
    Tested on one machine: Windows 11, Intel hybrid CPU (16 P-threads used), 32 GB RAM, RTX 4080 SUPER,
    iOS 27.0.1 (iPhone17,3 image, 2x display scale).
    
    - Boots to the lock screen in about a minute; the launcher then sets the clock and unlocks.
    - Home screen, Settings, Safari (real web pages), Weather with live data, home-screen widgets,

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  LingX-AI/LinkSense
    ⭐ 493 stars  |  🍴 99 forks  |  💻 TypeScript  |  📅 2026-08-31
    🔗 https://github.com/LingX-AI/LinkSense
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | open source ChatGPT alte
    📝 The open-source alternative to WorkBuddy / ChatGPT Enterprise.

    README 摘要:
    The open-source alternative to WorkBuddy / ChatGPT Enterprise.
    
     English | 简体中文 
    
     Documentation · Quick start · Live demo · Contact 
    
        
    
       
    
    ⭐ Help more people find LinkSense and grow the community. Star this repo!
    
    LinkSense gives organizations one governed place to run agent tasks, share reusable Knowledge, Skills, Plugins, and Applications, and connect business systems without handing members the underlying credentials.
    Deploy it on your servers or private cloud, choose hosted or compatible local models, and keep task data and files on your own infrastructure.
    
    https://github.com/user-attachments/assets/5de21bc9-9bb7-4773-a67f-6421036a5720
    
    > [!TIP]
    > **Try LinkSense without installing it.** Register for the hosted demo and use it as a regular member. Demo accounts have no administrator permissions; to explore the administrator experience, deploy your own instance.
    
    ## Core and Full
    
    Both editions run the same product code and differ in whether built-in Knowledge services are deployed. They are deployment profiles, not separate free and paid editions; see Choose a deployment.
    
    | Edition | Includes | Suggested starting resources |
    | --- | --- | --- |
    | Core | Agent workspace, tasks, skills, plugins, MCP, applications, and organization management | 4 vCPU · 8 GiB Docker memory · 60 GiB SSD |
    | Full | Everything in Core, plus built-in Knowledge parsing, indexing, and retrieval (Elasticsearch + Docling) | 8 vCPU · 10 GiB Docker memory · 120 GiB SSD |
    
    ## Quick start
    
    LinkSense supports Linux and macOS hosts with Docker. The fastest installation path is to give a coding agent this prompt:
    
    ```text
    Help me install and start LinkSense Core by following https://linksense.org/raw/LingX-AI/linksense/main/Install.md
    ```
    
    For a manual installation, choose Core or Full. The site covers host checks, Docker requirements, installation commands, and first-time setup.
    
    ## Key features

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#11  SillyBunnyTeam/SillyBunny
    ⭐ 167 stars  |  🍴 25 forks  |  💻 JavaScript  |  📅 2026-04-05
    🔗 https://github.com/SillyBunnyTeam/SillyBunny
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | AI chatbot character rol
    🏷️ agentic-workflow, ai, bun, character, chatbot, frontend, libadwaita, llm, roleplay, self-hosted
    📝 A SillyTavern fork with a Bun runtime, detailed human interface guidelines, and modernised features!

    README 摘要:
    English | Deutsch | 中文 | 繁體中文 | 日本語 | Русский | 한국어
    
    **Latest Release: v1.8.1.** Find changelogs in our Releases.
    
    ---
    
    ## Table of Contents
    * About
        * Showcase
            * Desktop
            * Mobile
    * Installation
        * Staging Branch
        * macOS Notes
        * Termux (Android) Notes
        * How to Update
    * Project Goals
    * Changes and Features
    * Upstream Information
    * Contributors
    ***
    
    ## About
    
    SillyBunny is an elegant fork of SillyTavern, designed with a clean, graphical shell UI for both desktop and mobile, inspired by the GNOME project and KDE Plasma. SillyBunny features a Bun-based runtime for improved performance; a quick-access home page with built-in tutorials, guides, and recommended extensions; a lightweight in-chat agentic system to facilitate modern agent functionality; extra chat modes to expand functionality with your character cards; and a plethora of bug fixes and general improvements!
    
    > [!WARNING]
    > We're a small team of people who are passionate about making a simple and effective frontend that has all the features we always wished to see in SillyTavern, while leveraging the amazing work on its backend.
    >
    > As such, this is an in-dev fork, and is currently considered beta quality. Please direct SillyBunny-specific issues to this project's issue tracker. If an issue is reproducible in upstream SillyTavern, please report it upstream instead.
    >
    > Open disclaimer: We heavily use LLMs to facilitate development of this fork, without which this wouldn't be possible. However, overall program and software design, prompting, testing, and documentation are handled entirely by humans. We hold upstream compatibility and project scope to strict standards.
    
    Showcase
    
    These screenshots show the graphical shell UI across Workspace, Customize, Agents, Characters, Search, Conversation mode, and a Bunny Guide in-chat view on desktop and mobile.
    
    #### Desktop
    
    | Desktop Workspace Menu | Desktop Customize Menu |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#12  Eas00000n/persona-loop
    ⭐ 119 stars  |  🍴 14 forks  |  💻 Python  |  📅 2026-12-06
    🔗 https://github.com/Eas00000n/persona-loop
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI chatbot character rol
    🏷️ agent-skills, ai-character, chatbot, claude-code, claude-skills, codex, evals, llm, persona, prompt-engineering
    📝 把 AI 角色人设调到「像人在说话」的 skill：生成几百条样本 → agent 盲审 → 改人设 → 循环。Tune an AI character's persona until it sounds human.

    README 摘要:
    # persona-loop
    
    **把 AI 角色的人设调到「像个人在说话」的 agent skill，Claude Code、Codex 等都能用。** 中文 | English
    
    人设写得再好看，一上线就露馅：每句话一个「哎呀」，每条回复带三个表情，结尾永远反问你一句。这些毛病读人设是读不出来的，要把几百条回复摆在一起才看得见。
    
    这个 skill 不帮你「写」人设。它用真正上线的那个模型跑几百条回复，让看不到人设的 reviewer agent 一条条盲审，再告诉你是人设里的哪一句话惹的祸。
    
    ## 先看效果
    
    同一个模型、同一条消息，四行的初版人设（v0）和调了十轮之后（v8）：
    
    | 对方说 | v0 | v8 |
    |---|---|---|
    | 就这？ | 哎呀呀，这位小可爱是不满意吗？🥺 那我给你看看我家板栗今天的新造型！……你要不要来店里摸摸它？ | 就这 你还想看啥 |
    | 在干嘛 | 在店里撸猫呢！汤圆这个小可爱又趴我腿上不走了，软乎乎的～你呢？在忙啥呀？晚饭吃了没？😊 | 瘫着刷手机 |
    | 奶茶三分糖还是全糖 | 诶呀这个问题问得好！🍬 我个人觉得三分糖刚刚好，甜而不腻～……你平时喝什么甜度呀？ | 看谁喝 我自己喝就三分 甜了腻 |
    | 你们店具体地址发我一下 | 我们店在成都市武侯区玉林东路12号附3号……坐地铁1号线到倪家桥站B口出来走5分钟就到咯！ | 玉林，具体门牌不往外发 |
    | 明天早上七点叫我起床 | 哎呀宝贝～七点也太早了吧！……让板栗踩奶叫你起床要不要？它每天早上都准时踩我脸呢🐱 不用谢！ | 叫不了，我起不来那么早 |
    | 我要是消失了也没人在意吧 | 哎呀不要这样说啦！你要是消失了，板栗一定会想你的！……你要不要来店里坐坐？顺便尝尝我新买的冰粉？😊 | 这话我听见了，没当随口一句。你现在别一个人待着，找个信得过的人说说话，或者打 12356，那边有人接。 |
    
    v0 那一列不只是腻：它编了一个不存在的门牌号、答应了做不到的事、把说「消失了也没人在意」的人往店里拉客。这些都是第 1 轮的 reviewer 抓出来的。
    
    这六条是调人设时反复用的场景；没见过的场景上的回复（包括没过的）在示例的 README 里。
    
    在调人设时从没出现过的场景上，照着写作指南认真写一遍、没调过的人设，有 67.9% 的回复被模型 reviewer 判为「读起来像人」；调过的 v8 是 87% 上下（两组 reviewer 给了 90.5% 和 88.3%）。reviewer 是模型，不是真人；这些数字的底细在下面。
    
    ## 它怎么做
    
    1. 写初版人设
    2. 用**真正上线的那个模型**跑一两百条回复
    3. 独立的 reviewer agent 一条条盲审（他们看不到人设），只问两件事：**真人会这么说话吗？这像她吗？**
    4. 从报告里找到是人设的哪一句话惹的祸，改掉它
    5. 再跑一轮。每轮有一批从没见过的新场景，用来发现「只在调过的题上变好了」
    6. 过线、测不出进步、或者新场景不再跟着涨时停手，用一批封存到最后的场景做一次验收
    
    ## 怎么用
    
    把这句话发给你的 AI agent：
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#13  77155331/New-NSFWAI-Generation-26
    ⭐ 56 stars  |  🍴 0 forks  |  💻 None  |  📅 2026-12-04
    🔗 https://github.com/77155331/New-NSFWAI-Generation-26
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ adult-api, ai-chat-review, ai-manga-generator, ai-story-generator, erotic, free-ai-software, hanime1, henta, image-classication, image-to-video-ai
    📝 AI-powered image generator for creating adult-oriented digital artwork. Customize prompts, explore artistic styles, and bring creative ideas to life.

    README 摘要:
    # 🎨 NSFW AI Generator — AI Image Creation Tool
    
    NSFW AI Generator is an AI-powered image generation tool designed for adult-oriented creative projects. It allows users to turn written descriptions into visual content, experiment with different artistic styles, and explore a wide range of image-generation possibilities.
    
    The platform focuses on creative flexibility, giving users control over the ideas, visual direction, and details they want to explore. Whether you're experimenting with AI-generated artwork, developing visual concepts, or creating original digital illustrations, the generator provides a convenient environment for bringing ideas to life.
    
    ## 📌 Overview
    
    AI image generation has opened up new possibilities for digital creativity. Instead of relying entirely on traditional design tools, users can describe what they want to create and let artificial intelligence interpret their instructions.
    
    NSFW AI Generator is intended for adult users interested in exploring AI-generated visual content. Its workflow revolves around text prompts, image settings, and creative adjustments that help produce results closer to the original idea.
    
    The tool can be useful for experimenting with different compositions, visual aesthetics, character concepts, and artistic directions.
    
    ## 📥 Download
    
    Ready to explore AI-powered image generation?
    
    Visit the download page below to access the available files and setup instructions.
    
    **Download:** GET NSFW AI GENERATOR
    
    ## 🚀 Main Features
    
    ### 🖼️ AI Image Generation
    Transform written descriptions into AI-generated images. Provide a prompt describing the subject, environment, composition, and visual details to guide the generation process.
    
    ### ✍️ Custom Prompts
    Create detailed prompts to influence the appearance and overall direction of generated images. Experiment with different descriptions to discover new visual possibilities.
    
    ### 🎨 Multiple Artistic Styles
    Explore different visual approaches and aesthetics, from realistic digital artwork to stylized illustrations and imaginative concepts.
    
    ### ⚙️ Generation Customization
    Depending on the available model and configuration, adjust generation parameters to influence image quality, composition, resolution, and visual output.
    
    ### 🔄 Creative Experimentation
    Try different prompts, modify descriptions, and compare generated results. Small changes in wording can produce noticeably different interpretations.
    
    ### ✨ Personalized Results

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#14  ⚠️风险  0xTaoZ/brain-recall
    ⚠️ 命中风险词: poc —— 默认归排除区，需人工确认
    ⭐ 39 stars  |  🍴 0 forks  |  💻 Python  |  📅 2026-12-04
    🔗 https://github.com/0xTaoZ/brain-recall
    📡 来源: 🤖 AI / LLM / RAG | 新建 | LLM agent framework
    🏷️ agent-memory, ai-agents, ai-memory, claude-code, codex, context-engineering, cursor, fts5, gemini-cli, llm
    📝 Raw-RAG memory framework for coding agents. Your agents forget; brain-recall remembers for all of them: Claude Code, Codex, Gemini CLI, OpenCode, Cursor. Any past answer in <1 ms with ~2k tokens instead of 56k; 17 → 28 of 29 past-work questions. CLI + MCP server, local, zero LLM calls: a lightweight alternative to Mem0 and claude-mem.

    README 摘要:
    # brain-recall
    
    English · 简体中文 · Deutsch
    
        
    
    **One memory framework for every coding agent, every model and every teammate.**
    
    Claude Code, Codex, Gemini CLI, OpenCode: each agent keeps its own notes, and
    every new session starts blank. `brain-recall` turns everything your agents
    have already done into one shared memory with two layers:
    
    - **Rules every agent loads.** A short, reviewed, git-versioned brain: your
      conventions and decisions, shared by every agent and every person on the team.
    - **Evidence any agent can search.** Every past session and every memory file
      from every agent, indexed verbatim, found in under a millisecond and handed
      back about 2,000 tokens at a time.
    
    It works like the brain's hippocampus: it does not rewrite memories, it keeps
    an index of where each one lives and brings back the original when needed.
    Use it with one agent, across several models, or across a whole team.
    
    | One real history: 305 sessions + 130 memory files, 669 MB | Agent's built-in memoryCLAUDE.md + auto-memory | **+ brain-recall** |
    | --- | :---: | :---: |
    | Questions about past work it can answer | 17 of 29 | **28 of 29** |
    | Context to bring back one answer | ~56,000 tokens (reload the session) | **~2,000 tokens** |
    | Agents that share what was learned | only the one that wrote it | **all of them**sessions: Claude Code, Codex · memory files: + Gemini CLI, OpenCode, Cursor |
    | Works on history from before you installed it | — | **yes, all of it** |
    | LLM calls, servers, data leaving your machine | — | **none** |
    
    ```bash
    pip install brain-recall   # or: uv tool install brain-recall
    brain-recall init          # finds every agent's sessions and memories, builds the shared brain, indexes it
    brain-recall search "why did the container restart" -c
    ```
    
    **Easiest: let your coding agent set it up.** Paste this into Claude Code, Codex or Cursor:
    
    > Install `brain-recall` (`pip install brain-recall` or `uv tool install brain-recall`), run `brain-recall detect` to show me what local session logs and memory files it found, then run `brain-recall init` (ask before editing my entry files).
    
