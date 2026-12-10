📊 开源日报 — 2026-12-10
共发现 8 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  tiann/iDroid
    ⭐ 3899 stars  |  🍴 507 forks  |  💻 C++  |  📅 2026-12-09
    🔗 https://github.com/tiann/iDroid
    📡 来源: 🚀 5天300+星
    🏷️ android, ios, virtual-machine
    📝 Open an app. You're in iOS.

    README 摘要:
    iDroid
    
      Run unmodified iOS natively on Android, inside an ordinary app.
      No flashing. No root. No CPU emulation.
    
      Website ·
      Download APK ·
      Demo Video ·
      Known Issues ·
      Discussions
    
    ---
    
    iDroid runs an unmodified iOS system on Android — up to the Home Screen and apps — natively
    on your phone's arm64 CPU, inside an ordinary app, without root or flashing. There is no CPU
    emulation and no hypervisor: a small program, `ikernel`, stands in for Apple's XNU kernel.
    
    > **Work in progress.** Expect rough edges and missing features. iDroid contains no Apple
    > software: the app downloads the firmware directly from Apple's servers onto your device.
    
    ## Demo
    
      
        
      
    
      Watch on YouTube Shorts: iOS 27.2 running on Android in an ordinary app
      · Interactive preview at idroid.run
    
    ## What it can do
    
    - **Ordinary app, no flashing or root.** Your Android system and data stay untouched.
      Switching away keeps iOS running in the background; force-stopping or uninstalling the app
      shuts it down cleanly.
    - **Native speed.** iOS code runs directly on your phone's CPU with no instruction
      translation. After initial setup, iOS boots to the Home Screen in under a minute.
    - **Hardware-accelerated graphics (up to 120 FPS).** On supported GPUs, Metal runs on your
      phone's GPU via Vulkan at up to your screen's refresh rate; otherwise iOS falls back to
      CPU rendering.
    - **Full-screen touch, gestures, keys, and sound.** Displays edge-to-edge around camera

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  laravel/rust
    ⭐ 3083 stars  |  🍴 163 forks  |  💻 TypeScript  |  📅 2026-10-05
    🔗 https://github.com/laravel/rust
    📡 来源: trending-weekly
    📝 Laravel Rust is a full-stack web framework for ambitious applications.

    README 摘要:
    ## About Laravel
    
    Laravel for Rust is a full-stack web framework built for ambitious applications. We believe building software should be a productive, rewarding experience from day one. Laravel gives you everything you need out of the box by handling the foundational pieces of modern web development, such as:
    
    - Simple, fast routing engine.
    - Modern frontends in React or Vue with Inertia.
    - Expressive request validation.
    - Multiple back-ends for session and cache storage.
    - Expressive, intuitive database ORM.
    - Database agnostic schema migrations.
    - Robust background job processing.
    - Concurrent task management.
    - Durable, fault-tolerant workflows.
    - Real-time event broadcasting.
    
    Laravel is accessible, powerful, and provides tools required for large, robust applications.
    
    ## Learning Laravel
    
    Laravel for Rust has extensive and thorough documentation, making it a breeze to get started with the framework. If you're new to Laravel for Rust, start with the installation guide.
    
    ## Code of Conduct
    
    In order to ensure that the Laravel community is welcoming to all, please review and abide by the Code of Conduct.
    
    ## Security Vulnerabilities
    
    Please review our security policy on how to report security vulnerabilities.
    
    ## License
    
    Laravel for Rust is open-sourced software licensed under the MIT license.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  MiniMax-AI/minimax-code
    ⭐ 2854 stars  |  🍴 355 forks  |  💻 TypeScript  |  📅 2026-06-01
    🔗 https://github.com/MiniMax-AI/minimax-code
    📡 来源: trending-daily
    🏷️ coding-agents, harness, minimax
    📝 MiniMax Code: Delivering Intelligence Under Cost and Attention Constraints

    README 摘要:
    MiniMax Code
    Open-source agentic coding harness and local runtime — terminal TUI, headless CLI, TypeScript &amp; Python SDKs, ACP server, and the Bunny multi-workline coordinator.
    
      Download MCode ·
      Install CLI ·
      Technical Report ·
      Capabilities ·
      SDKs &amp; ACP ·
      Bunny (Preview) ·
      Documentation ·
      Contributing
    
    English · 简体中文
    
      
      
      
      
      
    
    **MiniMax Code (`mcode`, v0.8.5)** pairs an interactive terminal coding agent with an in-process agentic runtime. Use it with a MiniMax account / Token Plan or bring your own API key across OpenAI, Anthropic, and Google Gemini protocols—from an interactive terminal, CI pipelines, Node.js and Python applications, or Agent Client Protocol (ACP) editors.
    
    | Pillar | What ships in this repository |
    | --- | --- |
    | **Bunny Coordinator (Preview)** | Long-lived "AI Chief" main conversation backed by a SQLite working-state ledger, segment compaction, parallel **Spaces** (`/space`), delegated **Assignments**, and a deliverable browser (`/library`). |
    | **PTC & Context Engineering** | Default-on QuickJS WebAssembly tool orchestration (`run_code`), session `store` / `load`, reusable scripts, and cache-friendly auto-compaction that preserves working commands and dead ends. |
    | **Multi-Surface Runtime** | Interactive terminal TUI (`mcode`), headless CI runner (`mcode exec` & `exec review`), official TypeScript & Python SDKs, and ACP editor server. |
    | **Open Models, MCP & Sandbox** | MiniMax Token Plan or 4-protocol BYOK (OpenAI, Anthropic, Gemini), multimodal media budgeting, remote MCP OAuth + `tool_search`, Plugin V1 + Hooks, headless Chrome `run_script`, and OS sandboxing. |
    
    Read the Technical Report on arXiv → · Explore the runtime architecture → · What's new in 0.8.5 → · Watch recorded demos →
    
    ## Technical Report
    
    **MiniMax Code: Harness Engineering for Agent Efficiency** — arXiv:2612.13801 · arXiv PDF · GitHub PDF · 简体中文 PDF
    
    Agent harnesses are often dismissed as thin wrappers around a model, yet running the same M4 checkpoint across eight mainstream coding harnesses on 230 tasks shows that while top-tier scores converge, per-task token cost varies nearly threefold. Because an agent that saves compute by exhausting its user merely shifts the bill into a human attention tax, we formulate whole-system efficiency—accepted work per unit of scarce resource under a non-inferiority quality gate—across three human-centered layers: *Token Efficiency* (eliminating quadratic context re-reading),

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  ⚠️风险  51bodila/quant-trading-math
    ⚠️ 命中风险词: trading bot —— 默认归排除区，需人工确认
    ⭐ 2253 stars  |  🍴 525 forks  |  💻 Python  |  📅 2026-12-09
    🔗 https://github.com/51bodila/quant-trading-math
    📡 来源: 🚀 5天300+星
    🏷️ algorithmic-trading, black-scholes, python, quant, quant-interview, quantitative-finance
    📝 The math behind quant trading bots: 10 levels, 50 formulas, 148 tested Python functions for any trading system. Interview questions included.

    README 摘要:
    ---
    
    ## ⚡ What is this?
    
    **The entire math behind quant trading bots, in one repo.** 10 levels, 50 formulas. For every formula you get:
    
    - 🧠 **What it means**, in one plain sentence
    - 💰 **Where it makes money**, with the arithmetic worked step by step
    - 🎯 **How interviews test it**, with the answer hidden until you click
    - 🐍 **A tested Python function** you can import into any trading system, backtester or bot
    
    Every number on the sheet is reproduced by a unit test. **205 tests, 148 functions, numpy + scipy only.**
    
    ## 🚀 Install
    
    ```bash
    pip install git+https://github.com/51bodila/quant-trading-math
    ```
    
    ```python
    import qtmath as qm
    
    qm.kelly_fraction(p=0.55, b=1.0)                              # 0.10   bet 10% at even odds with a 55% edge
    qm.black_scholes_call(S=100, K=100, r=0.05, sigma=0.2, T=1)  # 10.45  the classic call price
    qm.sharpe_t_stat(0.2, 36)                                     # 1.2    monthly Sharpe 0.2 over 3 years is NOT significant
    qm.prob_at_least_one_false_win(20)                            # 0.64   20 backtests at 5%: 64% chance of a fake winner
    qm.parametric_var(sigma=0.02, value=1_000_000)                # 32897  one-day 95% VaR on $1M with 2% daily vol
    qm.research.expected_max_sharpe(50, 0.5)                      # 1.14   the best of 50 random strategies "looks" this good
    ```
    
    Every level is also a submodule: `qm.probability`, `qm.statistics`, `qm.linear_algebra`, `qm.optimization`, `qm.time_series`, `qm.stochastic`, `qm.derivatives`, `qm.risk`, `qm.microstructure`, `qm.research`.
    
    ---
    
    ## 🗺️ The 10 levels
    
      
    
    | Level | What it answers | The 5 formulas | Code |
    |:-:|---|---|---|

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  Misakago/langcore-live2d-studio
    ⭐ 1286 stars  |  🍴 122 forks  |  💻 TypeScript  |  📅 2026-12-09
    🔗 https://github.com/Misakago/langcore-live2d-studio
    📡 来源: 🚀 5天300+星
    🏷️ 2d-animation, agent-skills, ai-agent, anime, arkit, avatar, cloudflare-workers, face-tracking, gemini, live2d
    📝 Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Banana 3 rig, Physics3, local ARKit 52 privacy face tracking, 5-language desktop & mobile UI + Agent Skill)

    README 摘要:
    English ·
      简体中文 ·
      日本語 ·
      한국어
    
    # LangCore Live2D Studio
    
      
        
      
    
    **1 Character Sheet → 47-Part Live2D Rig with Nano Banana 3 🍌 · Zero-SDK WebGL2 · Local ARKit 52 Face Tracking**
    
      
      
      
      
      
      
      
      
      
      
      
      
      
      
    
      
        
      
    
    A zero-SDK, browser-native WebGL2 Live2D Studio featuring **LangCore (语核酱)** — decomposed from a single character sheet into **47 pixel-aligned RGBA layers** with **Nano Banana 3**, driven by custom 4×4 Cubic Bézier FFD, WebGL2 Hardware Stencil masking, Physics3 coupled pendulums, and 100% local MediaPipe ARKit 52 face tracking.
    
    - **Live Demo (Desktop & Mobile)**: https://langcore-live2d-studio.togetherconsider.workers.dev
    - **Demo on Bilibili**: https://www.bilibili.com/video/BV1vgCez2Ekv/
    - **Showcase on X (Twitter)**: https://x.com/misakagogogo/status/2130546112713179347
    - **QQ group**: Join langcore-live2d-studio交流群 (1137322972).
    - **Discord**: https://discord.gg/8xuhXXWG8
    - **Technical walkthrough by zwil Pan**: https://x.com/myzwilpan/status/2130981360412291566

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  forcedotcom/sf-skills
    ⭐ 1272 stars  |  🍴 426 forks  |  💻 Python  |  📅 2025-11-07
    🔗 https://github.com/forcedotcom/sf-skills
    📡 来源: trending-daily
    📝 Salesforce's curated collection of agent skills for building applications. Optimized for Agentforce Vibes, compatible with all AI tools.

    README 摘要:
    # Salesforce Skills and Plugins Library
    
    This repository provides Salesforce agent skills, plugins, and sample apps for building applications. It includes skills for Agentforce agents, Lightning apps, Flow, Apex, SOQL, Lightning Web Components (LWC), UI bundles, objects and fields, permission sets, and related areas. The builder plugins package skills with additional capabilities such as agents, hooks, commands, and Model Context Protocol (MCP) servers. Each client loads the components supported by that plugin's manifest.
    
    The skills are contributed by Salesforce and the broader community. The skills library is optimized for Agentforce Vibes and can be used with any AI tool that supports skills. For guided Salesforce development, start with the Salesforce Development plugin README and the Salesforce Development plugin documentation.
    
    ## See the development workflow
    
    Go from a natural-language request to an app deployed in Salesforce. These short demos
    were recorded with Salesforce Development 2.5.0 and show a terminal workflow followed by the finished app.
    
    | Demo | Length | Watch or download |
    |---|---:|---|
    | Claude Code: Lightning app | 35 seconds | GIF · MP4 |
    | Codex CLI: Lightning app | 30 seconds | GIF · MP4 |
    | Claude Code: internal React app | 32 seconds | GIF · MP4 |
    
    The Codex Lightning demo also uses Experience LWC 0.3.0; the React demo uses
    Experience React 0.2.1. The clips combine real terminal excerpts with captured views
    of the deployed apps. Accelerated terminal sections are labeled. All Account data
    shown is fictional. See the recording notes.
    
    Preview Codex CLI and React
    
    ### Codex CLI: Lightning app
    
    ### Claude Code: internal React app
    
    > ⚠️ **Expect frequent changes.** The Salesforce skills and plugins library is evolving rapidly as we refine patterns and incorporate feedback. Skills and plugins may be renamed, restructured, or removed between releases — they do not follow the same stability guarantees as GA platform APIs. If you’ve forked or synced the repository, be prepared for upstream changes that may conflict with local modifications. This repository is always the source of truth.
    
    ## 🗂️ Structure
    
    ```
    sf-skills/
    ├── .claude-plugin/
    │   └── marketplace.json  # Salesforce plugin marketplace catalog
    ├── plugins/
    │   └── builder/          # Plugins for Salesforce development
    │       ├── salesforce-development/
    │       └── ...

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  laravel/rust-framework
    ⭐ 1190 stars  |  🍴 274 forks  |  💻 Rust  |  📅 2026-10-05
    🔗 https://github.com/laravel/rust-framework
    📡 来源: trending-weekly
    📝 Laravel is a web application framework for building ambitious applications. This is the framework implementation in Rust.

    README 摘要:
    ## About Laravel
    
    > **Note:** This repository contains the core code of the Laravel for Rust framework. If you want to build an application using Laravel for Rust, visit the main Laravel for Rust repository.
    
    Laravel for Rust is a full-stack web framework built for ambitious applications. We believe building software should be a productive, rewarding experience from day one. Laravel gives you everything you need out of the box by handling the foundational pieces of modern web development, such as:
    
    - Simple, fast routing engine.
    - Expressive request validation.
    - Multiple back-ends for session and cache storage.
    - Expressive, intuitive database ORM.
    - Database agnostic schema migrations.
    - Robust background job processing.
    - Concurrent task management.
    - Durable, fault-tolerant workflows.
    - Real-time event broadcasting.
    - Modern full-stack frontend integration with Inertia.
    
    Laravel is accessible, yet powerful, providing tools needed for large, robust applications. A superb combination of simplicity, elegance, and innovation gives you a complete toolset required to build any application with which you are tasked.
    
    ## Learning Laravel
    
    Laravel for Rust has extensive and thorough documentation, making it a breeze to get started with the framework. If you're new to Laravel for Rust, start with the installation guide.
    
    ## Code of Conduct
    
    In order to ensure that the Laravel community is welcoming to all, please review and abide by the Code of Conduct.
    
    ## Security Vulnerabilities
    
    Please review our security policy on how to report security vulnerabilities.
    
    ## License
    
    The Laravel for Rust framework is open-sourced software licensed under the MIT license.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  rajucs/shiporix-ai-engineering-toolkit
    ⭐ 755 stars  |  🍴 204 forks  |  💻 JavaScript  |  📅 2018-10-16
    🔗 https://github.com/rajucs/shiporix-ai-engineering-toolkit
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | prompt engineering tool
    🏷️ agentic-engineering, agents-md, ai-assisted-development, ai-coding-tools, ai-engineering, claude-code, developer-resources, developer-tools, mcp, openai-codex
    📝 Shiporix: an open-source AI engineering toolkit with verified AI coding tool data, reusable prompts, agentic workflows, AGENTS.md and CLAUDE.md templates, MCP config examples, and production-readiness checklists.

    README 摘要:
    # Shiporix — Open-Source AI Engineering Toolkit
    
    **From vibe coding to production-ready software.** Shiporix helps you build with AI coding tools (Claude Code, OpenAI Codex, Cursor, Copilot and others) and then do the engineering that makes the result trustworthy. It is not another list of links: it combines verified AI coding tool data, reusable prompts, agentic development workflows with human approval points, `AGENTS.md` and `CLAUDE.md` templates, MCP configuration examples, and production-readiness checklists.
    
    > **Status: pre-release.** Phase 1 (foundation) is in progress. What exists today is listed honestly below; what is planned is in the roadmap. Prompts and workflows are labelled **Untested** until proven otherwise.
    
    ## Why this exists
    
    AI can produce a working prototype in an afternoon. Turning it into software you can trust takes engineering: requirements, tests, review, security, deployment and rollback. This project helps you do that part: **AI accelerates engineering, it does not replace engineering knowledge.**
    
    ## Quick start
    
    1. **Pick a tool** in the AI tools directory. Read the caveats: tools change status quickly.
    2. **Give your agent instructions.** Copy `templates/AGENTS.md` (and `CLAUDE.md` if you use Claude Code) into your project.
    3. **Follow a workflow**, for example Idea to MVP or Feature implementation.
    4. **Use a prompt** from the prompt library for the task at hand, and validate the output yourself.
    5. **Check before you ship** with the production readiness checklist.
    
    ## What is inside
    
    | Section | What you get | Count |
    |---|---|---|
    | AI tools directory | Coding agents, IDEs, local models, MCP, agent frameworks, browser automation, testing and security tools, each with licence, cost *link*, status and a `last verified` date | 30 entries |
    | Learning resources | Official docs and free, reputable material for AI apps and engineering fundamentals | 22 entries |
    | Prompt library | Original prompts with objective, inputs, constraints, deliverables, validation and safety | 10 prompts |
    | Workflows | Step-by-step processes with approval checkpoints, failure modes and rollback | 5 workflows |
    | Templates | AGENTS.md, CLAUDE.md, MCP config, env example, PRD, ADR, PR and review checklists | 9 templates |
    | AI application guides | Building software that *uses* models: structured outputs, tools and agents, prompt injection and data safety, evaluation | 5 guides |
    | Learning paths | Prerequisites, stages, exercises, mini-projects, se
