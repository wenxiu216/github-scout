📊 开源日报 — 2026-12-16
共发现 9 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  gofiber/fiber
    ⭐ 40468 stars  |  🍴 2290 forks  |  💻 Go  |  📅 2020-01-16
    🔗 https://github.com/gofiber/fiber
    📡 来源: trending-daily
    🏷️ express, expressjs, fast, fiber, flexible, framework, friendly, go, golang, hacktoberfest
    📝 ⚡️ Express inspired web framework written in Go

    README 摘要:
    Fiber is an Express inspired web framework built on top of Fasthttp, the fastest HTTP engine for Go. Designed to ease things up for fast development with zero memory allocation and performance in mind.
    
    ---
    
      
        
          
          
        
      
    
      
        
          
          
        
      
    
      
        
      
    
      Tool Sponsors - supporting Fiber with free IDE licenses and AI credits
    
      
      &nbsp;
      
      &nbsp;
      
    
    ---
    
    ## ⚙️ Installation
    
    Fiber requires **Go version `1.26` or higher** to run. If you need to install or upgrade Go, visit the official Go download page. To start setting up your project, create a new directory for your project and navigate into it. Then, initialize your project with Go modules by executing the following command in your terminal:
    
    ```bash
    go mod init github.com/your/repo
    ```
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  aquasecurity/trivy
    ⭐ 40304 stars  |  🍴 1050 forks  |  💻 Go  |  📅 2019-04-11
    🔗 https://github.com/aquasecurity/trivy
    📡 来源: trending-daily
    🏷️ containers, devsecops, docker, go, golang, hacktoberfest, iac, infrastructure-as-code, kubernetes, misconfiguration
    📝 Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more

    README 摘要:
    [![GitHub Release][release-img]][release]
    [![Test][test-img]][test]
    [![Go Report Card][go-report-img]][go-report]
    [![License: Apache-2.0][license-img]][license]
    [![GitHub Downloads][github-downloads-img]][release]
    ![Docker Pulls][docker-pulls]
    
    [📖 Documentation][docs]
    
    Trivy ([pronunciation][pronunciation]) is a comprehensive and versatile security scanner.
    Trivy has *scanners* that look for security issues, and *targets* where it can find those issues.
    
    Targets (what Trivy can scan):
    
    - Container Image
    - Filesystem
    - Git Repository (remote)
    - Virtual Machine Image
    - Kubernetes
    
    Scanners (what Trivy can find there):
    
    - OS packages and software dependencies in use (SBOM)
    - Known vulnerabilities (CVEs)
    - IaC issues and misconfigurations
    - Sensitive information and secrets
    - Software licenses
    
    Trivy supports most popular programming languages, operating systems, and platforms. For a complete list, see the [Scanning Coverage] page.
    
    To learn more, go to the [Trivy homepage][homepage] for feature highlights, or to the [Documentation site][docs] for detailed information.
    
    ## Quick Start
    
    ### Get Trivy
    
    Trivy is available in most common distribution channels. The full list of installation options is available in the [Installation] page. Here are a few popular examples:
    
    - `brew install trivy`
    - `docker run aquasec/trivy`

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  vllm-project/vllm-ascend
    ⭐ 3296 stars  |  🍴 3047 forks  |  💻 Python  |  📅 2025-01-29
    🔗 https://github.com/vllm-project/vllm-ascend
    📡 来源: trending-daily
    🏷️ inference, llm, llm-serving, llmops, mlops, model-serving, transformer, vllm
    📝 Community maintained hardware plugin for vLLM on Huawei Ascend

    README 摘要:
    vLLM Ascend Plugin
    
    | About Ascend | Documentation | Support Matrix | #SIG-Ascend | Users Forum | Weekly Meeting |
    
    English | 中文
    
    ---
    *Latest News* 🔥
    
    - [2026/12] We released the new post release v0.30.0.post2! Please follow the official guide to start using vLLM Ascend Plugin on Ascend.
    - [2026/10] We released the new official version v0.30.0! Please follow the official guide to start using vLLM Ascend Plugin on Ascend.
    - [2026/08] We released the new official version v0.23.0! Please follow the official guide to start using vLLM Ascend Plugin on Ascend.
    - [2026/05] We released the new official version v0.18.0! Please follow the official guide to start using vLLM Ascend Plugin on Ascend.
    - [2026/02] We released the new official version v0.13.0! Please follow the official guide to start using vLLM Ascend Plugin on Ascend.
    
    More
    
    - [2025/12] We released the new official version v0.11.0! Please follow the official guide to start using vLLM Ascend Plugin on Ascend.
    - [2025/09] We released the new official version v0.9.1! Please follow the official guide to start deploying large-scale Expert Parallelism (EP) on Ascend.
    - [2025/08] We hosted the vLLM Beijing Meetup with vLLM and Tencent! Please find the meetup slides.
    - [2025/06] User stories page is now live! It kicks off with LLaMA-Factory/verl/TRL/GPUStack to demonstrate how vLLM Ascend assists Ascend users in enhancing their experience across fine-tuning, evaluation, reinforcement learning (RL), and deployment scenarios.
    - [2025/06] Contributors page is now live! All contributions deserve to be recorded, thanks for all contributors.
    - [2025/05] We've released the first official version v0.7.3! We collaborated with the vLLM community to publish a blog post sharing our practice: Introducing vLLM Hardware Plugin, Best Practice from Ascend NPU.
    - [2025/03] We hosted the vLLM Beijing Meetup with vLLM team! Please find the meetup slides.
    - [2025/02] vLLM community officially created vllm-project/vllm-ascend repo for running vLLM seamlessly on the Ascend NPU.
    - [2024/12] We are working with the vLLM community to support [[RFC]: Hardware pluggable](https://github.com/vllm-project/vllm/issues/11162).
    
    ---
    
    ## Overview
    
    vLLM Ascend (`vllm-ascend`) is a community maintained hardware plugin for running vLLM seamlessly on the Huawei Ascend NPU.
    
    It is the recommended approach for supporting the Ascend backend within the vLLM community. It adheres to the principles outlined in the [[RFC]: Hardware plugga

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  Zaneris/passenger
    ⭐ 1666 stars  |  🍴 121 forks  |  💻 C#  |  📅 2026-10-11
    🔗 https://github.com/Zaneris/passenger
    📡 来源: trending-daily
    🏷️ avalonia, csharp, debugger, dotnet, ide, mcp, profiler, roslyn
    📝 An open-source IDE for C# and .NET, built with Avalonia, for Windows, macOS and Linux: a Roslyn-powered editor, its own debugger with Hot Reload, a CPU and memory profiler, XAML tooling for Avalonia and WPF, and an MCP server for coding agents.

    README 摘要:
    # Passenger
    
    **Debugger, profiler and Hot Reload, built in.** The free IDE for C# and .NET: step back from any stop through what led
    to it, read every line's values, change the code while it runs, see where the time and memory go, query and edit your
    databases, watch your XAML take shape as you type, and debug every service of a compose file or an Aspire app. Your
    coding agent can use all of it too. Built on .NET 11, it reads C# 15 and steps runtime async as written
    (.NET 11). Free and open source under MIT, for Windows, macOS and Linux (installing),
    in English and ten more languages (your language).
    
      Website •
      Download •
      What's new in 0.5.7 •
      What it does •
      Installing •
      Your coding agent •
      Building •
      Contributing
    
      
      
    
    Tools like these are usually found in paid IDEs or add-ons. In Passenger they are part of the IDE, free and open source
    under MIT, for work and personal projects alike, with no account, no license key and no telemetry:
    
    - **Step back debugging, on from the first session:** every program you debug records as it runs, so from any stop, an
      unhandled exception's included, you step back through the calls that led there with their values, and see which code
      ahead won't run.
    - **A debugger with Hot Reload:** your edits put in the running program, the values methods returned, Smart Step Into,
      snapshot points that don't stop the program, decompiled libraries, and several programs debugged at once.
    - **CPU and memory profiling:** call trees, flame graphs, and heap snapshots compared.
    - **DB Deck, for your databases:** SQLite, PostgreSQL, SQL Server, MySQL, MongoDB, Redis, DynamoDB, Azure's and AWS's
      and more, browsed, queried with completion from the live schema, and edited in one transaction.
    - **Designers and live trees:** a Windows Forms designer on Windows, drawn by Windows Forms itself, XAML previews for
      Avalonia, WPF and .NET MAUI as you type, the running app's Live Visual Tree, WinUI's too, and XAML Hot Reload.
    - **Coverage and continuous testing:** the lines and branches a test run reached, marked in the gutter, and the tests
      your edit reaches rerun as you save.
    - **An IDE your AI agent can drive:** Claude Code, Codex, GitHub Copilot, Antigravity or any MCP agent builds, tests,
      debugs and profiles through Passenger, and tries the app or game it builds.
    - **Live requests with their SQL,** N+1s marked, and **EF Core migrations** with what would stop `dotnet ef` fixed
      first.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  ⚠️风险  hejingzhouai/geminidock
    ⚠️ 命中风险词: cookie —— 默认归排除区，需人工确认
    ⭐ 822 stars  |  🍴 107 forks  |  💻 Python  |  📅 2026-12-12
    🔗 https://github.com/hejingzhouai/geminidock
    📡 来源: 🚀 5天300+星
    🏷️ ai-coding, antigravity, claude-code, codex, cursor, gemini, geminidock, macos, mcp, subagent
    📝 GeminiDock：把 macOS 本机 Gemini.app（任务模式）变成纯后台、零弹窗的 CLI 与 MCP 子代理，供 Antigravity / Codex / Claude Code / Cursor 直接调用 | Turn macOS Gemini.app into a zero-popup background subagent via MCP & CLI

    README 摘要:
    # GeminiDock
    
    **把 macOS 原生 Gemini.app（任务模式）封装成纯后台、零弹窗的 CLI 与标准 MCP 子代理工具。**
    
    _零反代 · 零弹窗 · 原生 Swift `AXUIElement` · 并发非阻塞 stdio MCP · 可选 Colab GPU 算力扩展_
    
      简体中文 ·
      English ·
      安装手册 ·
      宿主接入 ·
      Colab GPU ·
      CLI 与 MCP 参考 ·
      更新日志
    
      
        
      
      
        
      
      
        
      
      
        
      
      
        
      
      
        
      
    
    ---
    
    **GeminiDock（`v1.4.0`）** 是 MIT 开源的本地子代理桥接工具。它不抓包、不反代、不提取 Cookie/Token，仅通过 macOS 官方辅助功能 API（`AXUIElement`）与预建的**复用会话池**，把独立编码、写测试、文档与仓内调研任务后台投递给本机已登录的 `/Applications/Gemini.app`，自动回收 `/.gemini-task//result.md` 并支持在同一对话内追问——全程不抢前台、不盖窗口、不动鼠标键盘与剪贴板。
    
    > [!IMPORTANT]
    > **平台限制**：核心功能强依赖 Google 官方 macOS 客户端 `/Applications/Gemini.app`，因此**仅支持 Apple Silicon（M1–M4+ `arm64`）与 macOS 15 (Sequoia)+**，不支持 Intel x86 Mac，暂不支持 Windows（Windows 用户可参考基于 Gemini 网页端的方案，如 GemLatch）。可选的 Colab GPU 扩展 不依赖 `Gemini.app`，可在 Intel Mac / Linux 单独使用。
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  lovisdotio/cloud-lab
    ⭐ 742 stars  |  🍴 80 forks  |  💻 JavaScript  |  📅 2026-12-12
    🔗 https://github.com/lovisdotio/cloud-lab
    📡 来源: 🚀 5天300+星
    📝 Volumetric clouds in WebGL 2. Seeded formations, animated airflow and a real-time lighting pipeline.

    README 摘要:
    # Cloud Lab
    
    A real-time volumetric cloud renderer for WebGL 2. Fly through a seeded formation, move the light across its rim, or take a section through the density field.
    
    Open Cloud Lab · Fly through the sunset · Watch the film
    
    **Eight cloud families × seven lighting rigs.** The form is independent of the light. Change from a silver backlight to moonlight without losing the seed, camera or phase of the wind.
    
    **Clouds move even with a fixed camera.** Pass time in seconds to `renderer.draw` and tune `wind`, `shear`, `lift` and `swirl` to shape the motion.
    
    ## Use the renderer
    
    Copy engine into a static site. Serve the directory over HTTP and keep the GLSL and noise volume next to the JavaScript modules. No build step or runtime package dependencies.
    
    ```html
    
      import { createCloudRenderer, scene, frame } from './engine/index.mjs'
    
      const canvas = document.querySelector('#sky')
      const renderer = await createCloudRenderer(canvas)
      const sky = scene({ cloud: 'cumulus', lighting: 'gold', seed: 18 })
      const camera = frame(sky.cloud, canvas.width / canvas.height)
    
      function draw(ms) {
        renderer.draw(sky, camera, ms / 1000)
        requestAnimationFrame(draw)
      }
      requestAnimationFrame(draw)
    
    ```
    
    The renderer owns the canvas context. You own time and the camera. Call `renderer.dispose()` when finished. To use it as a sky in another renderer, pass a separate canvas as a texture. The output includes tone mapping.
    
    ## Explore
    
    * Renderer reference covers units, parameters, integration, resource ownership and limitations.
    * Flight example shows one way to put the camera inside the cloud. From the repository root run `python3 -m http.server 8765 --bind 127.0.0.1` and open http://127.0.0.1:8765/examples/ .
    * Motion presets pair six formations and lights with camera paths and airflow.
    * Run `node --test tests/*.test.mjs` for the deterministic geometry and camera tests. Open the WebGL stability test via HTTP to check light variation across ten frames of a moving backlit wisp.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  ⚠️风险  Exploit-Garbage/Plumb
    ⚠️ 命中风险词: exploit, 0-day, 0day, poc, vulnerability research —— 默认归排除区，需人工确认
    ⭐ 739 stars  |  🍴 257 forks  |  💻 Python  |  📅 2026-12-12
    🔗 https://github.com/Exploit-Garbage/Plumb
    📡 来源: 🚀 5天300+星
    🏷️ 0day, ai-security, appsec, autonomous-agents, codex, cybersecurity, exploit-development, llm-agents, multi-agent, offensive-security
    📝 Autonomous multi-agent 0-day vulnerability research system for closed-source, self-hosted software — real deployment, live RCE verification, and full reasoning traces.

    README 摘要:
    # Plumb
    
    English | 中文 | Official Docs (EN) | 官方中文文档 | 🤗 Reasoning Traces Dataset
    
    > [!IMPORTANT]
    > **Authorized Defensive Research & Compliance Notice**: Plumb is a dual-use security research orchestration framework intended strictly for **authorized security testing, pre-release auditing, and academic research** on software you own or have explicit written permission to evaluate, running inside **isolated private lab environments**. Never target unauthorized third-party systems or public infrastructure. See SECURITY.md for security and compliance contacts.
    
    Plumb is an open-source multi-agent security research orchestration system built on top of Codex CLI. It targets **authorized closed-source, privately deployed products**, deploying the real target service inside an isolated lab environment and driving end-to-end vulnerability research through to verified unauthenticated remote code execution (RCE).
    
    ## Disclosed Vulnerability Results
    
    Using this workflow, our team has publicly disclosed **180** vulnerability advisories across closed-source enterprise software and network/ICS appliances (full root-cause analyses and reproduction details at **https://0day-rubbish.com/blog**). Fifteen distinct findings already have confirmed CVE identifiers (4 published by vendor CNAs and 11 assigned by MITRE), with 120+ additional disclosures currently in the CVE assignment queue.
    
    ## What Plumb Is
    
    Instead of running static pattern scanners or ad-hoc black-box pentest prompts, Plumb organizes closed-source vulnerability research into a repeatable multi-agent pipeline:
    
    - **Real deployment before analysis**: Plumb deploys the target product inside an isolated lab host (via container or VM) and verifies running processes, listening ports, protocols, and baseline access before moving into extraction, auditing, and dynamic testing. Every final claim is backed by a live reproducer.
    - **51 specialized agents (1 `conductor` orchestrator + 50 domain specialists)**: The `conductor` plans work orders based on actual evidence and gaps, coordinating deployment, artifact extraction, bytecode/binary code restoration, multi-protocol API surface mapping, 20+ vulnerability-class static auditors, dynamic probing, exploit chaining, PoC authoring, independent review, and reporting.
    - **Evidence anchoring and independent falsification**: Findings bind directly to host-observed receipts and SHA-256 hashes. Key vulnerabilities and PoCs pass through independent falsification (`review_fal

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  xsser/agx
    ⭐ 680 stars  |  🍴 77 forks  |  💻 Python  |  📅 2026-12-12
    🔗 https://github.com/xsser/agx
    📡 来源: 🚀 5天300+星
    🏷️ antigravity, cli, gemini, mcp-server, subagents, tailscale, tui, vertex-ai
    📝 2x your Antigravity & Gemini quota — Bridge Gemini Web Agent (4 Carbon Deep Think) into Antigravity Subagents, Tailscale HTTPS MCP, Vertex AI SDK & Terminal TUI.

    README 摘要:
    agx · 2× Your Antigravity &amp; Gemini Quota
      Bridge your independent Gemini Web Agent pool (4 Carbon · Deep Think) into IDE/CLI /model selectors (OpenAI / Anthropic / Vertex), Antigravity Subagents, Tailscale HTTPS MCP &amp; Terminal TUI.
      
        English ·
        简体中文 ·
        繁體中文 ·
        日本語 ·
        한국어 ·
        Español ·
        Français ·
        Deutsch
      
    
    ---
    
    > [!TIP]
    > **1-Click AI Setup** — Copy and paste this prompt into **Antigravity, Claude Code, Cursor, or Codex** to install, login, mount the MCP server, and set up Tailscale HTTPS automatically:
    
    ```text
    Install and configure agx on my machine so I can 2x my Antigravity / Gemini quota. Pause only if macOS Keychain prompts for permission, if I need to paste a fallback browser cURL, or click a Tailscale link:
    
    1. Run `./install.sh` in the agx repo and verify `agx --help`.
    2. Run `agx login` — on macOS/Linux it automatically scans local Chromium browsers (Chrome / Arc / Brave / Edge / BrowserOS) for `.google.com` sessions; on Windows run `agx login --cdp-login` once for headless CDP auto-renewal (add extra Google accounts anytime via `agx account add` for mixed-tier routing & 429 auto-failover).
    3. Run `agx mcp-agent install` to install the `agx-relay` plugin (generates `/gemini-web*` dropdown model items tailored to my account's live models + `flash_lite` Subagent quota-saving forwarder) and register `"agx": {"command": "agx", "args": ["mcp-serve"]}` into `~/.gemini/config/mcp_config.json` safely.
    4. If I also need remote HTTPS MCP access via Tailscale: run `agx mcp-http start --daemon --idle-timeout 60`, run `agx mcp-http funnel on` (show me any Tailscale auth URL if prompted), mint a test token with `agx mcp-http token --ttl 30m`, and print the URL + `tailscale funnel off` teardown command.
    ```
    
    ---
    
     **How It Doubles (2×) Your Quota**
    
    Your Google account has **two separate quota pools**: your IDE/CLI quota (Antigravity / API) and your **Gemini Web Agent sandbox (`gemini.google.com/agent`)**. `agx` turns the Web Agent pool into a local & remote MCP server (`4 Carbon`, `effort=high`) so Antigravity can offload heavy architecture, deep research, and code audits to lightweight subagents without burning your primary quota.
    
     **Dropdown Model Selection + `flash_lite` Subagent Relay in Antigravity &amp; Claude Code**
    
    1. **1-Command Subagent Selector (`agx mcp-agent install`)** — Generates `/` dropdown entries directly from the real models on your Google account (Ultra / Pro / Free) and offloads all MCP poll

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  parqdb-io/parqdb
    ⭐ 201 stars  |  🍴 11 forks  |  💻 Python  |  📅 2026-08-03
    🔗 https://github.com/parqdb-io/parqdb
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | vector database embeddin
    🏷️ approximate-nearest-neighbor, datafusion, iceberg, lakehouse, parquet, python, rust, vector-index, vector-search
    📝 Billion-scale embedded vector database built entirely on Parquet and Arrow.

    README 摘要:
    English |
        中文
      
      
        Billion-scale embedded vector database built entirely on Parquet and Arrow.
      
      
        
        
        
        
        
      
      
        Website |
        Browser Demo |
        Quick Start |
        Status |
        Documentation
      
    
    ---
    
    ParqDB is an embedded vector database for larger-than-memory search and analytics
    on billion-scale multimodal data, with Parquet storage and Arrow-native execution.
    
      
        
      
      
      Try the live browser demo →
      
      IVF-LVQ8 over HTTP Range · Parquet · WebAssembly · no query server
    
      ⭐ If ParqDB is useful, star the repo to help more people find it.
    
    **Key Features**
    
    - **Billion-scale search in bounded memory.** Search one billion vectors
      (SIFT1B) at 90.3%
