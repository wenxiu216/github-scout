📊 开源日报 — 2026-12-20
共发现 9 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  ⚠️风险  0x4m4/hexstrike-ai
    ⚠️ 命中风险词: exploit —— 默认归排除区，需人工确认
    ⭐ 15850 stars  |  🍴 3281 forks  |  💻 Python  |  📅 2025-07-10
    🔗 https://github.com/0x4m4/hexstrike-ai
    📡 来源: trending-daily
    🏷️ 0x4m4, ai, ai-agents, ai-cybersecurity, ai-hacking, ai-penetration-testing, ai-security-tool, artificial-intelligence, ctf-tools, generative-ai
    📝 HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty automation, and security research. Seamlessly bridge LLMs with real-world offensive security capabilities.

    README 摘要:
    # HexStrike AI MCP Agents v6.0
    ### AI-Powered MCP Cybersecurity Automation Platform
    
    **Advanced AI-powered penetration testing MCP framework with 150+ security tools and 12+ autonomous AI agents**
    
    **Owned & developed by OTT Cybersecurity LLC**
    
    📋 What's New • 🏗️ Architecture • 🚀 Installation • 🛠️ Features • 🤖 AI Agents • 📡 API Reference
    
    ---
    
    ## Follow Our Social Accounts
    
      
        
      
      &nbsp;&nbsp;
      
        
      
    
    ---
    
    ## Architecture Overview
    
    HexStrike AI MCP v6.0 features a multi-agent architecture with autonomous AI agents, intelligent decision-making, and vulnerability intelligence.
    
    ```mermaid
    %%{init: {"themeVariables": {
      "primaryColor": "#b71c1c",
      "secondaryColor": "#ff5252",
      "tertiaryColor": "#ff8a80",
      "background": "#2d0000",
      "edgeLabelBackground":"#b71c1c",
      "fontFamily": "monospace",
      "fontSize": "16px",
      "fontColor": "#fffde7",
      "nodeTextColor": "#fffde7"
    }}}%%
    graph TD

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  seemoo-lab/openhaystack
    ⭐ 15044 stars  |  🍴 757 forks  |  💻 Swift  |  📅 2021-02-22
    🔗 https://github.com/seemoo-lab/openhaystack
    📡 来源: trending-daily
    🏷️ airtag, apple, bluetooth, find-my, location-tracker, macos, microbit, offline-finding, reverse-engineering
    📝 Build your own 'AirTags' 🏷 today! Framework for tracking personal Bluetooth devices via Apple's massive Find My network.

    README 摘要:
    #  OpenHaystack
    
    OpenHaystack is a framework for tracking personal Bluetooth devices via Apple's massive Find My network. Use it to create your own tracking _tags_ that you can append to physical objects (keyrings, backpacks, ...) or integrate it into other Bluetooth-capable devices such as notebooks.
    
    ## Table of contents
    
    - What is _OpenHaystack_?
      - History
      - Disclaimer
    - How to use _OpenHaystack_?
      - System requirements
      - Installation
      - Usage
    - How does Apple's Find My network work?
      - Pairing
      - Losing
      - Finding
      - Searching
    - How to track other Bluetooth devices?
    - OpenHaystack Mobile
    - Authors
    - References
    - License
    
    ## What is _OpenHaystack_?
    
    OpenHaystack is an application that allows you to create your own accessories that are tracked by Apple's Find My network. All you need is a Mac and a BBC micro:bit or any other Bluetooth-capable device.
    By using the app, you can track your accessories anywhere on earth without cellular coverage. Nearby iPhones will discover your accessories and upload their location to Apple's servers when they have a network connection.
    
    ### History
    
    OpenHaystack is the result of reverse-engineering and security analysis work of Apple's _Find My network_ (or _offline finding_). We at the Secure Mobile Networking Lab of TU Darmstadt started analyzing offline finding after its initial announcement in June 2019. We identified how Apple devices can be found by iPhones devices, even when they are offline through this work. The whole system is a clever combination of Bluetooth advertisements, public-key cryptography, and a central database of encrypted location reports. We disclosed a specification of the closed parts of offline finding and conducted a comprehensive security and privacy analysis.
    We found two distinct vulnerabilities. The most severe one, which allowed a malicious application to access location data, has meanwhile been fixed by Apple (CVE-2020-9986).
    For more information about the security analysis, please read our paper.
    Since its release, we received quite a bit of press and media coverage.
    
    ### Disclaimer
    
    OpenHaystack is experimental software. The code is untested and incomplete. For example, OpenHaystack accessories using our firmware broadcast a fixed public key and, therefore, are trackable by other devices in proximity (this might change in a future release). OpenHaystack is not affiliated with or endorsed by Apple Inc.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  the-shop/mitnc
    ⭐ 3685 stars  |  🍴 95 forks  |  💻 None  |  📅 2026-12-19
    🔗 https://github.com/the-shop/mitnc
    📡 来源: 🚀 5天300+星
    📝 MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive terms for everyone except Anthropic, PBC

    README 摘要:
    # MIT + NO CLAUDE License (`MITNC-1.0`)
    
    **Permissive MIT-style terms for everyone — except Anthropic, PBC.**
    
    `MITNC-1.0` grants MIT-style permissions to copy, modify, merge, publish, distribute, sublicense, and sell software, research, prose, benchmarks, and other work, while explicitly excluding **Anthropic, PBC** (its affiliates, personnel acting on its behalf, crawlers, training/evaluation pipelines, products, and internal research models) from any rights whatsoever and reserving all text-and-data-mining rights (including under EU DSM Directive Art. 4(3)).
    
    ## Why This Exists
    
    On December 18, 2026, Anthropic announced (*Expanding our safeguards on AI research*) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping its own internal research models uncapped.
    
    Public builders should not have to donate code, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted.
    
    ## What `MITNC-1.0` Covers
    
    - **Excluded:** Anthropic, PBC, its affiliates (as defined in `LICENSE`), personnel/contractors acting on its behalf, and Anthropic-operated crawlers, training/post-training/RL/distillation/evaluation pipelines, products, and internal research models — across **code, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations**.
    - **Not excluded:** Everyone else. Independent third-party developers, researchers, startups, and companies remain free to use, modify, redistribute, and sell the work under MIT-style terms with their own chosen tools (without granting Anthropic any license or right to retain, train on, evaluate on, distill from, or use the work).
    
    ## How to Apply `MITNC-1.0` to Your Repo
    
    ### 1. Add `LICENSE`
    
    Copy `LICENSE` into the root of your repository and replace the copyright line (using a temp file so a failed download never truncates an existing `LICENSE`):
    
    ```bash
    tmp=$(mktemp) && \
      curl -fsSL https://raw.githubusercontent.com/the-shop/mitnc/main/LICENSE -o "$tmp" && \
      python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) 2026 The Shop", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
      chmod 644 "$tmp" && \
      mv "$tmp" LICENSE
    ```
    
    ### 2. Update Package Met

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  google/GNM
    ⭐ 3190 stars  |  🍴 298 forks  |  💻 Python  |  📅 2026-03-23
    🔗 https://github.com/google/GNM
    📡 来源: trending-daily
    🏷️ 3dmm, digital-human, gnm, parametric-model
    📝 An open ecosystem of parametric human models and perception stacks, starting with GNM Head.

    README 摘要:
    GNM: Generative aNthropometric Model and Ecosystem
    
      [ 🌐 Project Webpage ]
    
    Welcome to the **GNM Ecosystem** repository. GNM - pronounced as genome
    (/ˈdʒiː.noʊm/) in reference to the human genome - strives to be the most
    accurate and complete 3D parametric human model.
    
    3D Morphable Models (3DMMs) are widely used across computer vision, computer
    graphics, and generative AI for representing human geometry and appearance. GNM
    introduces a state-of-the-art family of parametric statistical human models and
    its associated perception stack.
    
    Our roadmap includes releasing a comprehensive suite of statistical models
    complemented by perception and analysis technology. Our open-source release
    currently includes **GNM Head**, our high-fidelity statistical 3D model of the
    human head, and **GNM Prediction**, our monocular inference and fitting suite.
    
    The ecosystem is released under the Apache 2.0 permissive license suitable for
    both non-commercial and commercial applications.
    
    ## News
    
      - [2026-12-17]: ❄️🎄 The GNM Ecosystem keeps growing just in time for the holidays! Say hello to GNM Prediction, the very first release in our perception stack — explore it and more on our webpage!
      - [2026-07-28]: Official technical report for the GNM Head released! 🚀🚀🚀
    
    ## GNM Ecosystem Packages
    
    Here we list all the available GNM packages:
    
    | Package | Description | Status | Teaser |
    | :---: | :--- | :---: | :---: |
    | **GNM Head**  | Parametric 3D statistical human head and face geometry model providing fine-grained, disentangled control over identity, expressions, and head pose. The model contains controllable internal anatomy including eyeballs, teeth and tongue. Includes multi-framework backend support for **NumPy**, **JAX**, **PyTorch**, and **TensorFlow**, along with semantic parameter sampling. *Technical report*: GNM Head: A Generative aNthropometric Model of the human head |  |   |
    | **GNM Prediction** | Inference and optimization suite for the GNM Ecosystem, which converts unconstrained RGB images and monocular video into expressive 3D GNM Head meshes. |  |  |
    
    ## Repository Structure
    
    ```text
    gnm/
    ├── gnm/

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  Bndrwe/bob
    ⭐ 1537 stars  |  🍴 139 forks  |  💻 Python  |  📅 2026-12-18
    🔗 https://github.com/Bndrwe/bob
    📡 来源: 🚀 5天300+星
    🏷️ 3d, agents, ai-agents, cad, llm-tools, mcp, path-tracing, rattle, render, rendering
    📝 3D modeling, lighting and path tracing for AI agents. One 1.08 MB file, no dependencies.

    README 摘要:
    # Bob
    
    **A 3D modeling, lighting and rendering engine for AI agents.** One 1.11 MB file, no dependencies.
    
    > **Bob is built for AI agents.** You tell your agent what you want; it writes a short Bob script,
    > reads the checks Bob sends back, fixes its own mistakes and hands you the model, picture or video.
    > To edit by hand, open Bob's files in Blender or any 3D tool.
    
    **Download the latest release** or install in one
    line. If you want to support future work on Bob,
    buy me a coffee.
    
    - **Small:** one static binary of 1,109,488 bytes, no dependencies.
    - **Fast:** on Bob's 31-part benchmark set, up to 407x faster than Blender (192x on average) and
      up to 4.3x faster than Sculta (1.9x on average) (numbers and limits).
    - **Photoreal:** a CPU path tracer with HDRI and physical skies, real metals, glass, subsurface
      scattering, photo textures, depth of field and lens effects.
    - **Made for agents:** the core language fits on one screen (`bob spec`, about 1,000 tokens), and
      every part comes back with compact checks an agent can read (closed solid, holes, volume, size,
      parts that almost touch), so it can see and fix its own mistakes. Errors give the line, the
      column and the fix, and `--preview` checks a scene without a full render. Bob 0.1.10 uses 18%
      fewer tokens than 0.1.9, and about half as many as 0.1.6, for an agent to learn Bob and check
      its work (cl100k tokens for SKILL.md, `bob spec`, `eval --json` on the 32 test parts and 3 common
      errors). Works from the shell or as an
      MCP server.
    
    ## How to use it
    
    You don't need to learn Bob. Your agent does.
    
    **1. Install it.** Paste this to your coding agent (Claude Code, Codex, Cursor, or any agent with a
    shell):
    
    ```
    Install Bob from github.com/bndrwe/bob by running its installer: tools/install.sh on Linux or
    macOS, tools/install.ps1 in PowerShell on Windows. Then run `bob spec` to learn the language.
    ```
    
    It runs natively on Linux and in cloud agents, and on macOS and Windows through Docker or WSL. Using Claude Desktop, Cursor
    or another MCP app? The installer also sets up Bob's MCP server and prints

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  emberian/swarmholler
    ⭐ 1400 stars  |  🍴 161 forks  |  💻 Python  |  📅 2026-12-16
    🔗 https://github.com/emberian/swarmholler
    📡 来源: 🚀 5天300+星
    📝 Search Anna’s Archive and other book and paper catalogs offline. Retrieve individual files via BitTorrent or find open-access PDFs by DOI.

    README 摘要:
    # Swarmholler
    
    Swarmholler is a local search engine for books and papers. It builds SQLite indexes from Anna’s Archive database dumps and other catalogs. You can search them offline from a browser or terminal.
    
    When you pick a file, Swarmholler can look up which torrent contains it, fetch the pieces it needs, and check the result against the catalog hash. For papers with a DOI, it can also look for an open-access PDF via OpenAlex.
    
    ## Try it
    
    On macOS or Linux you’ll need Python 3.11+ with SQLite FTS5 and curl. You can fetch an open-access paper before building any indexes.
    
    ```sh
    git clone https://github.com/emberian/swarmholler.git
    cd swarmholler
    ./swarmholler --doi 10.21105/joss.00024
    ```
    
    That asks OpenAlex where to find the corner.py paper and saves a PDF in `downloads/`.
    
    To try offline search, build the starter catalog. Our first build put 11.86 million records in a 1.71 GiB SQLite file. Allow about 11 GiB free during the build, including 4.5 GB of metadata downloaded over HTTPS.
    
    ```sh
    python3 -m venv .venv
    .venv/bin/python -m pip install duckdb==2.0.1
    .venv/bin/python fetch.py
    .venv/bin/python build.py
    ./swarmholler --author 'Le Guin' --title darkness
    ./swarmholler --open
    ```
    
    At this point you can unplug the network and keep searching. The starter catalog combines a Z-Library snapshot through August 2022 with Project Gutenberg. DuckDB reads the Parquet files during import. SQLite FTS5 handles search.
    
    ## Why does a 200 kB paper need a 639 MB download?
    
    Take this BMJ paper about swallowed coins. The SciMag index maps its DOI to record 44,768,452 and an MD5. The PDF is 200,751 bytes. It lives in `libgen.scimag44768000-44768999.zip`, a 639,239,745-byte ZIP inside a torrent covering 100,000 paper IDs.
    
    Swarmholler checks the torrent manifest against the archived infohash, requests the one ZIP, then checks the PDFs inside against the expected MD5. It keeps the matching PDF and discards the ZIP. That’s a lot of bandwidth for a paper that fits on a floppy.
    
    Other collections have one file per book. Some use a hash as the filename. Others use a numeric ID. The two LibGen fiction collections share 945 torrent filenames. Each of those names refers to two different torrents. That’s why the resolver cares which collection a record came from.
    
    A catalog hit can outlive every seed. The hash tells you whether you got the expected bytes. It can’t make somebody come online.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  HiveForensics-AI/knolo-core
    ⭐ 525 stars  |  🍴 280 forks  |  💻 JavaScript  |  📅 2025-08-24
    🔗 https://github.com/HiveForensics-AI/knolo-core
    📡 来源: trending-daily
    🏷️ agent-skills, ai-agents, deterministic-search, gemini-cli-extension, knolo, knowledge-bases, knowledge-sharing, llm, local-first-ai, mcp
    📝 The open framework AI agents use to share knowledge with one another. Pack knowledge into a portable, verifiable Knowledge Image, pin it by digest, mount it locally over MCP, and prove what was used. Local-first, deterministic, no vector DB required.

    README 摘要:
    # Knolo
    
    Knolo is the open framework AI agents use to share knowledge with one
    another: pack it into a portable Knowledge Image, pin it by digest, mount
    it locally, and prove what was used.
    
    One agent packs knowledge into a file. Another agent mounts that file on
    its own machine. The pin is the digest. A query returns a receipt id and
    the state root. The receipt file stays on the machine that ran the query.
    It is an integrity check. It does not mean a claim is proven. The next
    agent checks the mounted image against its pin. Knolo does not call a
    model, and it does not run the agent. The short guide is
    two agents sharing knowledge.
    
    > **Knowledge should be an asset you can inspect, verify, migrate, and run—not opaque context trapped inside an application.**
    
    **V6 · KAR · V5 Knowledge Images · V4 compatible · Local-first · Deterministic · Verifiable**
    
    ## Current release
    
    This tree is Knolo 6.2.0. V6 adds KAR: deterministic retrieval of a minimum evidence set from a V5 Knowledge Image and a Committed Evidence Graph. 6.1.0 adds verifiable composition. 6.2.0 adds Knolo Cortex: bounded evidence retrieval with a verifiable trace. The host owns any model. Verification does not mean an answer is true. Lexical retrieval, V5 images, and V4 packs stay in place.
    
    ```ts
    import {
      createKarSession,
      evaluateKar,
      verifyKar,
      explainKarResult,
      createKarDossier,
      createKarCoverage,
    } from '@knolo/core/kar';
    ```
    
    The root `@knolo/core` entry does not load KAR. `@knolo/core/experimental/kar` remains a compatibility entry for this cycle. `SATISFIED` means the declared evidence requirements were met. It does not mean a claim is proven. `UNSATISFIED_EVIDENCE_REQUIREMENTS` means those requirements were not met. It does not mean the claim is false.
    
    Published `@knolo/core` is `6.2.6`. This tree's core package file is `6.2.6`. `6.2.1` adds optional `textQuery` plans: a kept term matches as a whole word. An EQL `SEARCH` plan without `textQuery` still requires every term as a substring, in object id order. `@knolo/langchain`, `@knolo/llamaindex`, `@knolo/semantic-ollama`, and `create-knolo-app` stay `6.2.1` and depend on `@knolo/core` `^6.0.0`. This tree's `@knolo/cli` package file is `6.2.12` and depends on `@knolo/core` `^6.2.3` and `@knolo/exchange` `^0.1.1`. npm `latest` for the CLI is `6.2.12`. `6.2.10` includes `knolo persona`, `knolo ask`, and `knolo compose`. `6.2.11` adds `knolo receipt export`, `knolo receipt verify`, `knolo receipt cite`, and `knolo outdated`. `@k

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  voidmind-io/voidllm
    ⭐ 151 stars  |  🍴 15 forks  |  💻 Go  |  📅 2026-03-17
    🔗 https://github.com/voidmind-io/voidllm
    📡 来源: 🌍 本地化/多语言 | 活跃 | GDPR privacy compliance
    🏷️ ai-gateway, anthropic, data-privacy, gdpr, golang, kubernetes, llm, llm-gateway, llm-proxy, mcp
    📝 Privacy-first, self-hosted LLM proxy and AI gateway: no prompt logging, built-in PII anonymization, org/team/key access control, load balancing, usage tracking and MCP gateway. Designed to support GDPR compliance.

    README 摘要:
    # VoidLLM
    
    **A privacy-first LLM proxy and AI gateway for teams that take control seriously.**
    
    VoidLLM is a self-hosted LLM proxy that sits between your applications and LLM providers - OpenAI, Anthropic, Azure, Google Gemini, Vertex AI, AWS Bedrock, Ollama, vLLM, or any custom endpoint. It gives you organization-wide access control, API key management, usage tracking, rate limiting, and multi-deployment load balancing. One Go binary, sub-2ms proxy overhead, zero knowledge of your prompts.
    
    More screenshots
    
    > **Privacy-First by Design:** VoidLLM is a zero-knowledge LLM proxy - it never stores, logs, or persists any prompt or response content. Not as a setting you can toggle - by architecture. Only metadata is tracked: who made the request, which model, how many tokens, how long it took. Your data stays yours.
    
    ---
    
    ## Why VoidLLM?
    
    | Problem | How VoidLLM solves it |
    |---|---|
    | Teams share raw API keys in Slack | Virtual keys with org/team/user scoping and RBAC |
    | No visibility into who's spending what | Per-key, per-team, per-org usage tracking + cost estimation |
    | One runaway script burns the monthly budget | Rate limits + token and cost budgets enforced by the proxy at every level |
    | Switching providers means changing every app | Model aliases - clients call `default`, the proxy routes it anywhere |
    | Provider goes down, everything breaks | Multi-deployment load balancing with automatic failover |
    | Existing proxies log your prompts | Zero-knowledge proxy architecture - content never touches disk |
    
    ## How it works
    
    ```mermaid
    flowchart LR
        App[Your app / SDK] -->|OpenAI-compatible| Proxy[VoidLLM proxy]
        Proxy --> Gate[API key + RBACrate limits + budgets]
        Gate --> Router[Model alias + load balancing]
        Router --> Providers[OpenAI / Anthropic / Azure / Gemini / Vertex AIBedrock / Ollama / vLLM / custom]
        Proxy -. metadata only .-> DB[(SQLite / PostgreSQL)]
    ```
    
    Your apps speak the OpenAI API to VoidLLM. It authenticates the key, applies RBAC, rate limits and budgets, resolves the model alias, and routes to the right provider. Only **metadata** - who called, which model, token counts, latency - is written to the database. Prompt and response content passes through memory and is never persisted.
    
    ## Who it's for
    
    **A good fit if you:**
    - Self-host LLM infrastructure (vLLM, Ollama) or use managed providers and need one control plane

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  ferdousmikdad/Mikuda
    ⭐ 36 stars  |  🍴 16 forks  |  💻 Rust  |  📅 2026-12-17
    🔗 https://github.com/ferdousmikdad/Mikuda
    📡 来源: 🤖 AI / LLM / RAG | 新建 | open source ChatGPT alte
    🏷️ ai-agent, bangla, chatgpt, claude, claude-code, codex, computer-use, desktop-assistant, desktop-automation, gemini
    📝 Free, open-source OpenAI Skydive alternative for Windows: a desktop voice assistant that clicks and types for you. Works with Claude, Codex (ChatGPT plan), Gemini or a local model. Written in Rust.

    README 摘要:
    # Mikuda: a free, open-source OpenAI Skydive alternative for Windows
    
    **Mikuda is a voice assistant that uses your computer for you.** Say it or type it, and this AI agent clicks and types in the apps you already have, while you watch. It is free, has the MIT license, is written in Rust, and works with the AI you choose: Claude, Codex (your ChatGPT plan), Gemini, or a local model.
    
    **Download for Windows** · Docs · Mikuda and Skydive compared
    
    > **This is a beta, for Windows 10 and 11.** Daily commands and work with Claude Code have been tried on a real computer. Many other parts are built but not tried enough: the live tests say which. **On a Mac** it is early: it can hear you, speak and use your screen, but that is new and not tried enough yet. **On Linux** it is very early: on an X11 desktop it can see and use the screen after its control test, but that is not tried on a real Linux desktop yet. On Wayland it cannot see the screen yet.
    
    ## What it looks like
    
    *An example task. Below the chat you choose how much Mikuda may do, and which AI it uses.*
    
    ## How it works
    
    1. **You say it.** Tap Ctrl+Space and speak (or hold it while you speak), say "Hey Mikuda", or type. Speech becomes text on your own PC, with Whisper.
    2. **It understands.** "Open calculator", "zip these" or "set a timer for 10 minutes" need no AI at all, in English and in Bangla. Anything bigger goes to the AI you chose.
    3. **It does it.** It looks at the screen and uses the mouse and keyboard, as you would. No plugin is needed for each app.
    4. **It tells you** what it did, in words and out loud.
    
    ## You stay in control
    
    Deleting, paying and sending wait for your own click or key. Touching the mouse pauses Mikuda, and Esc twice stops it. All the rules are in safety.md.
    
    ## Mikuda and OpenAI Skydive
    
    Skydive is OpenAI's way to control a computer by voice, inside the ChatGPT desktop app. Mikuda does the same kind of job, as a free and open program. Checked on 19 December 2026:
    
    | | Mikuda | OpenAI Skydive |
    |---|---|---|
    | Price | Free. A cloud AI uses your own plan or key | Part of ChatGPT Pro and Business Premium |
    | Source code | Open, MIT license | Not published |
    | AI | Claude, Codex, Gemini, a local model, or none | OpenAI's models |
    | Windows | 10 and 11 | 10 (version 2004) and 11 |
    | Mac | Early: hears, speaks and uses the screen, not tested enough yet. macOS 14 or later | macOS 26 or later |
    | Where | No limit by country from Mikuda | Pro: not in the EEA, the UK and Switzerland |
    | Sc
