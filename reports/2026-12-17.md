📊 开源日报 — 2026-12-17
共发现 9 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  lymvista/DeskDive
    ⭐ 1499 stars  |  🍴 160 forks  |  💻 Rust  |  📅 2026-12-15
    🔗 https://github.com/lymvista/DeskDive
    📡 来源: 🚀 5天300+星
    🏷️ codex, computer-use, computer-use-agent, deepseek, desktop-agent, desktop-automation, gemini-live, gui-agent, linux, macos
    📝 Open-source 16 MB Rust alternative to OpenAI Skydive for Linux, Windows & macOS. <6 ms capture, DeepSeek / Gemini Live / Ollama / any model + stdio MCP.

    README 摘要:
    # DeskDive
    
    **16.3 MB native Rust open-source alternative to OpenAI Skydive. Millisecond local clicks with any model.**
    
      English | 简体中文
    
      Download ·
      Quick start ·
      Models &amp; Cost ·
      MCP ·
      Safety ·
      Benchmarks ·
      FAQ
    
      Discussions ·
      Contributing ·
      Governance ·
      Security ·
      Website
    
      
      
      
      
      
    
    Live X11 capture driving Google Chrome + Excalidraw: click-through HUD excluded from capture frames, explicit `Confirm action?` gate on canvas reset, `10.74 ms` Stop ack, and `15.89 ms` Cancel ack.
    
    DeskDive compiles to a single **16.3 MB** native Rust binary with no Electron or Chromium shell. Local desktop operations run in milliseconds: **under 6 ms** 1080p capture (`5.74 ms` p50), **10–15 ms** real-desktop clicks and emergency stop (`10.74 ms`), **49 ms/step (~20 actions/sec)** full desktop control loops, and **under 25 ms/step (~40 steps/sec)** local GPU pointer control with `Dexter-1-0.8B` on an RTX 4090.
    
    Bring **any model** (`DeepSeek`, `Gemini 4 Live`, `Ollama`, local GPU workers, or any OpenAI-compatible API), or attach `deskdive mcp` straight to Claude Code, Codex, Cursor, or OpenCode. Common everyday tasks:
    
    - Ask by voice or text to inspect an open window, summarize a UI error, or fill out a form across desktop apps.
    - Point a coding agent at your live browser via MCP to reproduce a layout bug, apply a fix, and verify the rendered result.
    - Run fully offline with local `Ollama` + local Whisper STT (`openai-transcribe`) so screen frames and audio never leave your machine.
    - Step in physically with your mouse or keyboard at any time to pause, or lock destructive clicks behind a local `Confirm` button.
    
    ---
    
    ## Download

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  azakhary/humanoit
    ⭐ 991 stars  |  🍴 144 forks  |  💻 JavaScript  |  📅 2026-12-15
    🔗 https://github.com/azakhary/humanoit
    📡 来源: 🚀 5天300+星
    📝 Open-source 3D character editor for body and face sculpting, strand-based hair grooming, garment design and animation.

    README 摘要:
    Run locally · First character · Editor guide · Export · Contribute
    
    ## Three creative workflows. One browser tab.
    
    Think of the body and face controls in **MetaHuman Creator**, the strand grooming tools in **Ornatrix** and the pattern-based clothing design in **Marvelous Designer**. Humanoit brings these workflows together in one open-source 3D editor.
    
    Sculpt a smile. Comb and trim individual locks of hair. Draw a 2D pattern, sew the panels together and simulate how the fabric drapes. Then change the character’s proportions and check the fit again without moving files between apps.
    
    **One character. One project. One editor.**
    
    The editor runs in desktop Chrome or Edge. **Humanoit Companion is required**, even for the first character. It prepares the character files on your computer and runs optional tools such as cloth simulation. You choose where to save your projects.
    
    ## Run locally
    
    Use **Node.js 22.12 or newer**. From the repository root, run
    
    ```sh
    npm ci
    npm run dev
    ```
    
    Open localhost:5848/editor. The first setup downloads up to about **440 MB** of editor files, plus the installer and any missing tools. No AI account is required.
    
    1. **Start Companion.** Review **Show command**, copy the Terminal or PowerShell command and run it in a second terminal. Leave it open. If Companion is already running, go straight to **Connect**.
    2. **Connect and download.** Verify the editor address in the approval window, choose **Allow connection**, review the listed packages and terms, then choose **Download**.
    3. Choose your Projects folder from **Open** or **Save As**. With **Remember this connection** enabled, Humanoit reconnects until you choose **Disconnect** in **Settings → Integrations → Companion**. If Companion stops, use the same command to start the installed copy.
    
    First launch and troubleshooting · System requirements · What runs locally
    
    ## Your first character
    
    Start a new **Petite** project. In **Body → Params**, pin **Height** and adjust another measurement. Press F to frame the body, then hold Alt and drag to orbit. Each image below opens at full size.
    
    01 · Sculpt the face
    In Face → Sculpt, turn on Markers. Drag the nose tip, then hold Shift and drag to change its depth. Try Expression → Smile to check the result.
    
    02 · Groom the hair
    Choose Bob Straight in Hair → Hairstyle. Open Edit hairstyle → Edit, select Strands → Tint and choose an accent color. Click a lock to add a streak.
    
    03 · Edit a garment pattern

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  vanwayplus/open_solved_jepa
    ⭐ 719 stars  |  🍴 139 forks  |  💻 Python  |  📅 2026-12-14
    🔗 https://github.com/vanwayplus/open_solved_jepa
    📡 来源: 🚀 5天300+星
    📝 Open 'Solved JEPA'

    README 摘要:
    # open_solved_jepa
    
    **Unofficial Reproduction & Empirical Audit of *"I Have Solved JEPA / Platonic INTACT"* (Zero-Template Centered `CKA + Δz`)**
    
      
      
      
      
    
      
      
      
    
    > [!IMPORTANT]
    > **Unofficial Reproduction Disclaimer (非官方复现声明)**:
    > - **EN**: This repository is **NOT the original author's official code release** and is unaffiliated with Junhan Sun (@DavidSunok47 on X). Following the viral Dec 13, 2026 X post (*"I have completely solved JEPA. A new era—the multimodal era—is coming. I will open-source it."* — see @DavidSunok47 and quote thread @HaoZhang623), for which official code/paper have not yet been published, **this repository is strictly an independent community reproduction and stress-test version** built with **zero hand-written antonym templates** on top of the author's prior open-source SADL / INTACT-JEPA primitives.
    > - **中文**：本仓库**不是原作者官方开源版本**，仅为**第三方独立复现与压力测试版本**。针对 X 热帖（@DavidSunok47 与转述帖 @HaoZhang623），因官方尚未发布论文与代码，本项目基于作者过往开源的 `SADL` / `INTACT-JEPA` 组件与**零手写模板的纯居中 `CKA + Cosine` 物理位移 $`\Delta z`$ 对齐**进行端到端重建与实测审计。
    
    ---
    
    ## Contents / 目录
    
    1. Spec-by-Spec Replication Table (`Leaked Original` vs. `Our V0 Reproduction`)
    2. Standalone Benchmark Suite (`benchmarks/`): Official 40-Task `LIBERO` & 3D Bidirectional Reversal
    3. Core Mechanism & Alignment Architecture (De-Hyped)
    4. Live 3D MuJoCo Demonstrations
    5. Internal Ablations & Three Hard Structural Limitations
    6. Repository Structure & Quick Start
    7. Citation & License
    
    ---
    
    ## 1. Spec-by-Spec Replication Table (`Leaked Original` vs. `Our V0 Reproduction`)
    
    | Spec / Module | Leaked Original *(unpublished ref)* | **Our `V0` Reproduction** (`src/`) |
    | --- | --- | --- |
    | **Parameters** | `~18M` | **`15.16M`** active training / **`10.16M`** inference (`16.22M` full class; `src/bench_v0_latency.py`) |
    | **Closed-Loop Latency (H200)** | `~2 ms` (`~500 Hz`) | **`1.62 ms`** eager (`616 Hz`) / **`0.44 ms`** CUDA Graph *(isolated `act_direct`)* |
    | **Visual Backbone** | Small pure-VA visual encoder | ImageNet-pretrained `ResNet-18 + SpatialSoftmax` *(no robot/VLA pretraining)* |
    | **Language Alignment** | `siglip_cka_delta_hybrid` (`val_cos ≈ 0.73`) | **Zero-Template Centered `SigLIP` + Bilinear $`\Delta z`$** (`val_cos = 0.739`, `CKA = 0.742`, `Goal R@1 = 100%`) |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  SirilLM/siri-llm
    ⭐ 693 stars  |  🍴 91 forks  |  💻 JavaScript  |  📅 2026-12-16
    🔗 https://github.com/SirilLM/siri-llm
    📡 来源: 🚀 5天300+星
    📝 Siri 大模型：把 Siri 的通用问答和画图改成你自己的大模型

    README 摘要:
    Siri 大模型
    
      
      
      
      
      
      
    
    简体中文 · English
    
    > 作者：baby。当前由 SirilLM/siri-llm 仓库维护。
    
    Surge、Loon、Quantumult X、Stash、Shadowrocket 通用：把 Siri 的通用问答和画图改成用你自己的大模型，不需要服务器。
    
    写作工具的「撰写」和视觉智能也一并接管，每一项都能单独开关，关掉的原样交给千问。
    支持 Grok、Claude、GPT、Gemini、DeepSeek，以及 OpenAI 兼容和 Claude 格式的中转，还能添加自己的服务商。
    Responses、Claude 格式和 DeepSeek 可以打开联网搜索，回答附来源卡片。
    Gemini、ChatGPT 和 Grok 可以基于你发来的照片改图。
    
    ## 打开方法
    
    装好并开启 MITM 后，打开 iOS 设置 → 千问 → 反馈与申诉，浏览器会直接打开设置面板。
    模型、密钥、提示词和每一项开关都在里面改，Surge、Loon、Stash 也可以在模块 / 插件 / 覆写参数里填。
    
    ## 安装
    
    先开启 MITM 并信任证书，再按你用的工具安装。
    
    ### Surge/Egern 模块
    
    https://raw.githubusercontent.com/SirilLM/siri-llm/main/Siri.LLM.sgmodule
    
    ### Loon 插件
    
    https://raw.githubusercontent.com/SirilLM/siri-llm/main/Siri.LLM.lpx
    
    ### Quantumult X 远程重写
    
    https://raw.githubusercontent.com/SirilLM/siri-llm/main/Siri.LLM.quanx.conf

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  nexu-io/opentv
    ⭐ 667 stars  |  🍴 141 forks  |  💻 TypeScript  |  📅 2026-12-14
    🔗 https://github.com/nexu-io/opentv
    📡 来源: 🚀 5天300+星
    🏷️ agent-skills, ai-agents, ai-video, claude-code, codex, deepseek, deepseek-harness, dramabox, dsh, dsh-plugin
    📝 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

    README 摘要:
    🎬 Open-Source Alternative to Higgsfield &amp; LibTV — 💸 Cut AI Video Cost 10×, 🚀 Ship 1M-View Viral Hits &amp; $100K Dramas
    
      
    
      
      
      
    
      
      
      
      
      
    
    Workspace · Quick Start · Agents · Showcase · Why OpenTV · Platforms &amp; Roadmap · Setup &amp; MCP · Community
    
    **English** · 简体中文 · 日本語 · 한국어
    
    # 📺 Introducing OpenTV
    
    ✨ OpenTV is the **open-source, local-first alternative to Higgsfield & LibTV** — and the **best open-source tool to both make and watch hit short dramas & motion comics** for **ReelShort, DramaBox, PineDrama, and Hongguo** at **💸 1/10 the production cost**.
    
    - 🤖 **Native BYOA — Direct Full Short Dramas with Your Coding Agent.** Drive script breakdown, infinite-canvas DAGs, keyframes, video, lip-sync, and FFmpeg mastering straight from **GPT-6.3 Astra** (frame reading / 3D / subtitles), **Codex**, **Claude Code**, **DeepSeek (DSH)**, **Antigravity**, or **WorkBuddy** over **41 Headless MCP tools**.
    - 🎬 **210+ One-Click Remixable Short Drama Workflows.** Start from 210+ built-in short drama, motion comic, lip-sync ad, and A/B templates — swap cast, art style, voices, and languages in minutes.
    - 🌍 **Make One Short Drama, Monetize Globally:** 🎨 Create → 🗣️ Localize → 💰 Distribute. Produce at 1/10 cost with **MiniMax H3**, **HappyWan**, **MAGI-2**, and **Nano Banana 3**, then spin one master storyboard into EN/JA/KO/ES dubs, lip-sync & SRT — monetizing simultaneously across **ReelShort, DramaBox, PineDrama, BUMP, Vigloo, Hongguo, TikTok & Instagram Reels**.
    - 💻 **Local-First & Uncapped Concurrency.** Plain local folders + native Electron desktop app. Run **100% login-free with BYOK** (`631+` models), or sign in with **OpenDesign Go** for unified access to frontier LLMs and multimodal models.
    
    ## 🎛️ Inside OpenTV
    
    Product screenshots (7)
    
    Canvas (from Zeno’s UnTouchable music video template)
    
    3D Director Desk
    
    Video editor
    
    Home
    
    Drama adaptation

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  ds-kimi/keytremor
    ⭐ 638 stars  |  🍴 58 forks  |  💻 Python  |  📅 2026-12-14
    🔗 https://github.com/ds-kimi/keytremor
    📡 来源: 🚀 5天300+星
    🏷️ accelerometer, apple-silicon, gyroscope, keystroke-inference, macbook, machine-learning, macos, privacy, pytorch, security-research
    📝 Your MacBook can feel what you type: reads keystrokes from the built-in motion sensor (accelerometer + gyroscope). A browser game, the full evaluation, and defenses.

    README 摘要:
    # keytremor
    
    keytremor reads what you type on a MacBook from the laptop's built-in motion sensor.
    
    The red line is the motion sensor, live. Each spike is one keystroke, and the tag above it is the letter the model read from that spike's 130 ms of vibration. The clip replays a real typing session the model never trained on. It read the Declaration of Independence back as *"that they are endowed by their creator with"*.
    
    Apple Silicon MacBooks have an accelerometer and a gyroscope inside. On macOS 26 and macOS 27 any app can read them 800 times a second, with no permission prompt and no indicator. Every keystroke shakes the laptop a tiny bit, and each key shakes it a little differently because it sits at a different spot on the chassis. I trained a small neural network on those vibrations. It needs no microphone, no camera and no keylogger.
    
    On typing sessions it never saw, it recovers 87.9% of the characters when it knows *when* each key went down. An app can get that timing with no permission either: macOS's `HIDIdleTime` counter, the trick BRUTUS uses, caught 99.7% of key presses within 3 ms of the keyboard (details below). Its first guess is the right key 68% of the time. With 31 keys, guessing blindly gets 3%.
    
    **Update, 2026-12-15:** on the same recordings, with no new data, a better language model and a test-time adaptation step raise this from 87.9% to 91.5% of characters, and the first guess from 68% to 70%. The 87.9% figure is the one published at release and stays below for reference. What changed.
    
    **Update, 2026-12-16:** a larger word list for the language model, still from public-domain books and never from the typing prompts, takes this to 93.0% of characters and 81.8% of whole words. The first guess does not change. Details.
    
    **About "trained on your own typing":** this is a proof of concept, one person on one laptop. Today the model learns from a few minutes of the target's own typing, because I only had my own typing to train on. That is a limit of this demo, not a protection. Much of the signal comes from where each key sits on the chassis, and that is the same on every MacBook of a given model, whoever types. Someone with more data could record many people, typing styles and machines of the same model, and train one general model that reads a new person with no training on them at all. I have not built or measured that model. It is the obvious next step for anyone with the resources, so do not count on the per-person training as a defense

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  IdentityCop/car-negotiation-skill
    ⭐ 626 stars  |  🍴 114 forks  |  💻 None  |  📅 2026-12-15
    🔗 https://github.com/IdentityCop/car-negotiation-skill
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    # Car Purchase Negotiation Skill
    
    A Claude skill that runs a vehicle purchase as a research and email operation instead of a showroom negotiation.
    
    The dealership's advantage comes from two things: it knows the factory incentives, floorplan costs, and fee margins that the buyer doesn't, and it gets you in a chair for four hours. Move the whole negotiation to email across a dozen dealers at once and both advantages disappear. You don't have to be good at negotiating. You have to be better informed and visibly willing to buy somewhere else.
    
    Built from an actual purchase, then generalized so it works for any make, model, or trim.
    
    ## What it does
    
    Once loaded, Claude will:
    
    - Pull the factory incentives dealers typically present as their own discount, including subvention cash and regional programs
    - Map matching inventory across a wide radius and flag aged units, which the dealer is paying floorplan interest on every month
    - Decode VINs to catch trim and option mismatches against the listing
    - Draft and send individual outreach to 8 to 15 internet sales managers simultaneously
    - Run a competitive round-robin on the written quotes until the numbers stop moving
    - Track every itemized out-the-door quote on a running scorecard
    - Name dealer tactics as they appear, from payment packing to the F&I round
    - Re-verify the entire deal against the emailed quote before you sign anything
    
    ## Core rules it enforces
    
    1. Email only. No phone calls, no personal number.
    2. Out-the-door price only. Never a monthly payment.
    3. Vehicle price, trade-in, and financing are three separate negotiations, settled in that order.
    4. Nothing is real until it's in writing.
    5. No emotional attachment to a car before the price is set.
    
    ## Installation
    
    **Claude.ai / Claude Desktop**
    
    Download `car-negotiation-skill.skill` from the Releases page and upload it under Settings → Capabilities → Skills.
    
    **Claude Code**
    
    ```bash
    git clone https://github.com/IdentityCop/car-negotiation-skill.git ~/.claude/skills/car-negotiation-skill
    ```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  anaskhichi470-cmyk/Anime-Hent-Generation-AI-PC
    ⭐ 75 stars  |  🍴 0 forks  |  💻 None  |  📅 2026-12-15
    🔗 https://github.com/anaskhichi470-cmyk/Anime-Hent-Generation-AI-PC
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ 2d-animation, ai-animation, ai-animation-generator, ai-art-generator, ai-comic-creator, ai-drama-generator, anime-characters, anime-image-generation, animegan, cosplay
    📝 Anime/Hentai AI Generator is an AI-powered tool for creating anime-style images and artwork from text prompts. It allows users to generate unique characters, scenes, and illustrations with customizable styles, details, and visual elements.

    README 摘要:
    # 🎨 Anime & Hentai AI Generator
    
      Turn Your Ideas Into Anime-Style Artwork.
      
      An AI-powered creative environment for exploring anime-inspired image generation.
    
      📥 Latest Release •
      💬 Feedback •
      📦 All Versions
    
    ---
    
    ## 🌸 Explore AI-Powered Creativity
    
    Anime & Hentai AI Generator is a creative application built around AI-assisted image generation. It allows users to explore different anime-inspired visual styles and turn text descriptions into original artwork.
    
    From character concepts to imaginative scenes, the application provides a convenient environment for experimenting with visual ideas and discovering different artistic possibilities.
    
    ## 🚀 Getting Started
    
      **Ready to explore your creativity?**
      
      Get the latest version and start creating.
      
      
        ⬇ GET THE LATEST VERSION
      
    
    ## 🧩 Creative Possibilities
    
    The application is designed to make AI-assisted artwork creation more approachable, whether you are experimenting with different concepts or developing a particular visual idea.
    
    Depending on the supported generation features, users can explore:
    
    - 🖌️ **Anime and Hent(ai) Art Generation** — Create uncensored artwork inspired by anime aesthetics.
    - ✍️ **Text-Based Prompts** — Describe a visual concept using your own words.
    - 🎭 **Character Concepts** — Experiment with different character appearances and styles.
    - 🌈 **Visual Styles** — Explore different artistic directions and aesthetics.
    - ⚙️ **Generation Settings** — Adjust available parameters to influence the output.
    - 🖼️ **Creative Exploration** — Generate and experiment with original visual concepts.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  medicencalavera-debug/Creamui
    ⭐ 39 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-15
    🔗 https://github.com/medicencalavera-debug/Creamui
    📡 来源: 🔧 开发/工具链 | 新建 | cross-platform mobile fr
    🏷️ cross-platform, desktop-app, native, native-ap, rust
    📝 A native, reactive UI framework for Rust desktop, web & mobile applications

    README 摘要:
    # CreamUI
    
    A native, reactive UI framework for Rust desktop, web & mobile applications
    
    ## Table of contents
    
    - Why CreamUI?
    - Components
    - Quick start
    - Explore the examples
    - Web showcase demo
    - Android
    - Documentation
    - Workspace crates
    
    ---
    
    **A native, reactive UI framework for Rust desktop applications.**
    
    CreamUI pairs a familiar component model with native windows, CSS-like flex and grid layout, JSX syntax, and a configurable application theme. It is built for apps that want a small Rust-native UI stack without embedding a web view.
    
    > **Project status:** early MVP. The public API is evolving; Linux is the currently supported desktop target.
    
    ## Why CreamUI?
    
    - Native desktop windows through `winit`, with GPU or CPU presentation.
    - Reactive state with small, straightforward `Signal` values.
    - Headless raw widgets and polished themed widgets in the same toolkit.
    - JSX syntax that compiles to ordinary Rust widget builders.
    - Flex and grid layouts powered by Taffy.
    - Accessible keyboard interactions for the standard controls.
    - Built-in date, time, color, and native file pickers.
    - PNG by default, with opt-in JPEG and WebP image decoding.
    - An optional C ABI for shared runtimes and non-Rust hosts.
    
    ## Components
    
    CreamUI includes text, buttons, text inputs, text areas, checkboxes, switches, sliders, select/list/radio controls, tabs, sidebars, scroll views, trees, tables, popovers, dialogs, progress indicators, pickers, and images.
    
    Core controls have lower-level `Raw*` counterparts for manual styling. Composite themed widgets can also be customized with `Styled` or assembled from raw controls and layout primitives. See the component catalog for the available foundations.
