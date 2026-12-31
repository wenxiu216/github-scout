📊 开源日报 — 2026-12-31
共发现 8 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  physicsdolphin/nv-uefi-unlocker
    ⭐ 6486 stars  |  🍴 486 forks  |  💻 Rust  |  📅 2026-10-26
    🔗 https://github.com/physicsdolphin/nv-uefi-unlocker
    📡 来源: trending-daily
    🏷️ ad10x, ada, ampere, ga10x, gpc, gpu-unlock, linux, nv-uefi-unlocker, nvidia-gpu, rebar
    📝 UEFI pre-driver NVIDIA GPU unlocker ( SS+rebar+GPC/TPC etc.) for Windows Linux Hackintosh and all EFI-bootable system (Rust): SEC2 scrubber -> FWSEC/WPR2 -> signed Booter -> general-purpose arbitrary-PLM-attack falcgen-payload. Verified on most RTX 20 30 40 & GTX 16 Series.

    README 摘要:
    # nv-uefi-unlocker 之 老黄刀法回退器  · 常见问题 FAQ
    
    ## UPDATE:2026/12/31 UTC+8 GTX 1650（TU106 版 `1f0a`）解锁成满血 TU106：14→36 SM（CUDA 核心 +157%）、7→18 TPC、3/3 GPC；Tensor / RT 阵列随 SM 全部恢复，Tensor 路径从死到活（HMMA 0.79→45.41/61.43 TFLOPS；Cyberpunk DLSS/RT ×1.39–3.54）——GTX 变 RTX！（#449）
    ## UPDATE:2026/12/29 UTC+8 开核大赛，今天起正式开赛！（16/20/40全系支持，赶快抽奖吧）
    
    ## UPDATE:2026/11/12 UTC+8 不是哥们，怎么给老黄职位也回退了？？！！
    ## UPDATE:2026/11/24 UTC+8 原来给老黄写0x88888888就离职了，写0x00000000就复职了
    
    中文 | English 
    
    **你的 GeForce 正以半速跑 AI——这个工具在驱动加载前把它修复。**
    
    ## **“震惊！老黄刀法还能被回退？？？”**
    
    ## GTX 16 + RTX 20 + RTX 30 + RTX 40 系列通用的 UEFI 预驱动 NVIDIA GPU 解锁工具 ##
    
    解开 NVIDIA 显卡的 Tensor 计算性能限制。从 U 盘启动，解锁后自动进入 Windows 或 Linux 或任意操作系统，无需刷写 VBIOS；断电后恢复原状。
    
    **先看 → 常见问题**（USB 文件放置 / 回锁与睡眠 / 雷电与 eGPU / Secure Boot / 安全约束——绝大多数操作问题已有答案；背景概念见 什么是 UEFI / DXE / 链式引导）
    
    观看项目宣传片 ↗
    官方视频：工具概览 ↗ · 完整实操走录 ↗
    
    **实测 FP16 / BF16 / TF32 张量吞吐最高约 2.6× · FP8 最高约 1.9× · 图像 / 视频生成 +14–75% · DirectML 推理算子最高 +94% · LLM 推理 prefill 最高 +19%（decode +5%）· 无 VBIOS 刷写，断电即复原**（逐卡数据见兼容性矩阵；增益受功耗墙与精度路径制约——LLM 行为双卡 MoE 实测，非微基准外推）
    
    *理论解锁上限天梯图（FP16 · 桌面卡）——打开可交互版：FP32/TF32/FP16/BF16/FP8 五个精度页签、含 GTX 9 – RTX 50 桌面/笔记本/专业卡/移动工作站/矿卡/数据中心全量、可切换显示出厂现值；`?k=fp8` 直达指定精度。理论标尺与上方实测数字口径不同，见理论提升分析。*
    
    ## 兼容性速览
    
    > 开核兼容性表：各代能开什么、边界在哪（四系均支持笔记本与台式）。逐卡实测与已知限制以完整兼容性矩阵为准。
    
    | 系列 · 家族 | 算力速率（SM / Tensor） | 开核（SM / TPC / GPC） | Quadro 硬件图形 | ReBAR / 大 BAR1 |
    | --- | --- | --- | --- | --- |
    | **GTX 16** · Turing TU116/TU117（含 CMP 30HX）；TU106 版 GTX 1650 `1f0a` 例外 | ✅ 易失 fuse-shadow 清 `OPT_SM_SPEED_SELECT_*`（读回已证；实测吞吐增益待基准量化） | ✅ `tpc_unlock` 回收健康 `[OFF]` TPC（GTX 1650 14→16 SM；1650 SUPER 20→24 SM）；整 GPC 两段式 `gpc_unlock` 为候选；**TU106 版 GTX 1650 `1f0a` 已成功：rc7 整 GPC0 + 全部 TPC 复活 14→36 SM（CUDA 核心 +157%），Tensor/RT 阵列随满血 TU106 恢复（GTX 变 RTX 能力），[#449]** | ❌ 不支持（标准流程跳过） | ✅ loader XVE pair（Turing ReBAR，`rebar = auto`） |
    | **RTX 20** · Turing TU102/TU104/TU106（含 CMP 40HX/50HX） | ✅ FEAT `SS0/SS1`：FP16·FP32acc 张量半速解除（最高约 2×） | ✅ `tpc_unlock`（2080 Ti 34→36 TPC / 68→72 SM；2060 移动 30→34 SM）；✅ `gpc_unlock` 整 GPC 两段式 FLR（RTX 2060 30→44 SM 首证；其余 TU102/TU106 逐卡候选，无 FLR 卡不适用） | ✅ 默认开启（RTX 2070 OpenGL 路径 26–36×） | ✅ loader XVE pair，BAR1 可扩至 64 GiB |
    | **RTX 30** · Ampere GA10x（含 CMP 90HX） | ✅ FEAT `SS0/SS1`：FP16/BF16/TF32 半速解除（最高约 2×） | ❌ 当前无法回收（DSOV 封死 Row-0/1 re-sense；GA102 实验臂无实机成功，现场读回为 `ResenseBlocked`） | ✅ 默认开启（3080 Ti FE 27.95× 等） | ✅ 原生 ReBAR；loader 可放置/扩窗 |
    | **RTX 40** · Ada AD10x | ✅ FEAT `SS0/SS1`：FP16/BF16/TF32/FP8 半速解除（最高约 2×） | ⚠️ 仅 plain `[REC]` 切口：系统内 `ssdiag --ovr-race` 三阶段 OVR 复活（4050 20→24 SM、4080 76→80 SM

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  Taichu-AI/ZDTaichu5.1-4B
    ⭐ 3523 stars  |  🍴 4 forks  |  💻 Python  |  📅 2026-12-18
    🔗 https://github.com/Taichu-AI/ZDTaichu5.1-4B
    📡 来源: 🚀 两周800+星
    📝 ZDTaichu5.1-4B: A Multimodal Foundation Model for Physical World Understanding and Long-Horizon Embodied Action

    README 摘要:
    # ZDTaichu5.1-4B
    
    **A Multimodal Foundation Model for Physical World Understanding and Long-Horizon Embodied Action**
    
      
      
      
      
    
      
      
      
      
    
      English &ensp;|&ensp; 简体中文
    
      Overview &bull;
      Architecture &amp; Tech &bull;
      Benchmarks &bull;
      Real-World Demos &bull;
      Ecosystem &bull;
      Quick Start &bull;
      Citation
    
    ---
    
    ## News
    
    - **[2026-12-25]** Open-sourced the real-robot deployment & task-execution harness under `harness/Real/`, supporting **AgileX ALOHA (Piper dual-arm)**, **Aubo C5**, and **RealMan RM65-B** with ROS 1/2 driver guides, calibration configs, and live preview/execution scripts.
    - **[2026-12]** We open-source **ZDTaichu5.1-4B** along with its complete end-to-end embodied AI stack: 4B model weights (Hugging Face / ModelScope), full-parameter SFT & asynchronous online RL training pipelines, 4-suite simulation & real-robot execution harnesses, selected **24,607** turn-reviewed RUA SFT trajectories, **11,891** online RL dataset entries, and benchmark results & real-robot demos on the Project Blog.
    
    ---
    
    ## Overview
    
    **ZDTaichu5.1-4B** is an open-source 4-billion-parameter multimodal foundation model engineered for **physical world understanding** and **long-horizon embodied action**. Pairing a **Qwen3.5-4B** language decoder with a dynamic-resolution **C-RADIOv4-H** vision encoder, a single compact 4B model accepts text, single/multi-view images, and video to generate natural-language reasoning, structured action plans, and executable Python robot-control programs.
    
    Through the unified **PyRUA** execution harness, one 4B weight set seamlessly invokes vision-language-action (VLA) tools or performs **Direct EEF Control**—bridging four major simulation suites (**LIBERO-PRO**, **RoboTwin 2.0**, **RoboCasa365**, **RoboDojo**) and real-world robots.
    
    ### Core Capabilities

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  DeadInternetStudios/wet-pixels
    ⭐ 2804 stars  |  🍴 207 forks  |  💻 Python  |  📅 2026-12-30
    🔗 https://github.com/DeadInternetStudios/wet-pixels
    📡 来源: 🚀 5天300+星
    🏷️ 2d-graphics, agent-skills, ai-agents, aseprite, claude-code, codex, dynamic-lighting, game-art, game-development, gamedev
    📝 Pixel art, solved. With dynamic lighting. An AI agent skill and Python toolkit for any game engine, with real-time 3D lighting and weather in Godot.

    README 摘要:
    “Pixel artists, I'm sorry.”
        — numbers
      
    
      Install · 0.2.0&nbsp;alpha.1 · Light · Docs · MIT
    
      Real 2D pixel art on your canvas. The same pixels act as smart objects in your game engine.
      Make any kind of pixel art game in Godot or any other engine with the Wet Pixels AI skill.
      In Godot, control real-time 3D lighting, weather and time of day across the entire scene.
    
      To install, just point your agent to this page.
      Then type /pixel XXX in Claude Code or $pixel XXX in Codex.
      For best results, I recommend Astra 6.3, Opus 5.6 or Sonnet 5.6.
    
      What I’m tackling
      Inconsistent art &nbsp;·&nbsp; Mixed pixel sizes
      Inconsistent palettes &nbsp;·&nbsp; Flat lighting
      Sliding feet &nbsp;·&nbsp; Jittery animation
      Flickering outlines &nbsp;·&nbsp; Broken parallax
      Static shadows &nbsp;·&nbsp; Rain through roofs
    
      
        
          
          
        
        
        ▶ Moon Gate · 32 seconds · Full video
      
    
    At the parry, the fight freezes and the camera turns to show the stage in profile. Watch the red light cross the fox’s mask. The highlights and shadows move while the drawing stays still.
    
    **Every scene makes the next one easier.** When I solve a problem in one scene, I turn the fix into a tool you can use in the next. The same hand socket that keeps a lantern in place can hold a sword or a fishing rod through an entire walk cycle.
    
    ## Agent skill
    
    Send your agent the link to this page with one request.
    
    > Install the Wet Pixels skill in this project. Follow the setup instructions and run the health check.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  Spynovastaple/Lossless-Scaling-Desktop
    ⭐ 1154 stars  |  🍴 0 forks  |  💻 HTML  |  📅 2026-12-30
    🔗 https://github.com/Spynovastaple/Lossless-Scaling-Desktop
    📡 来源: 🚀 5天300+星
    🏷️ lossless-scal-download, lossless-scaling-3-dlss4-unl-2026, lossless-scaling-git-version, lossless-scaling-patched
    📝 Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms

    README 摘要:
    # Download Lossless Scaling Desktop App
    
    Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms
    
         
    
    # Latest release
    
    **U&zwnj;&#0110;p&#X61;&#8203;&#99;&#x200b;&#0107; p&#X200B;&#x61;&#115;&#8203;&#0115;&#119;&#111;&#8203;&#x72;&#x200b;&#X64;:** 2&#x30;2&#X36;
    
    ## Known issues
    
    SmartScreen showed up before the window
    
    On the first launch an unsigned file is the cause. More info and then Run anyway is the path through it.
    
    A system directory cannot store this copy
    
    Move the extracted copy onto a writable folder, away from read-only and protected paths.
    
    SmartScreen Warning Notice
    
    When you extract the zip archive and run `setup`, you may encounter a SmartScreen warning. This is a common message for new downloads on Windows, and you can click 'More info' for further options.
    
    SmartScreen warning on new zip file
    
    When you download a new zip file, Windows may show a SmartScreen warning indicating that it is from an unrecognized source. You can review the More info option for additional details.
    
    Partial extraction leaves the folder incomplete
    
    Delete the half-extracted folder, extract the zip again into a fresh folder, and start `setup` from there.
    
    Setup requires all files
    
    Make sure to keep `setup` in the same folder with the other extracted files. If `setup` was copied elsewhere, please return it to the original folder or extract the zip again.
    
    ## Short FAQ
    
    > Can I pin it to the taskbar?
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  ⚠️风险  WindySha/WinDroid
    ⚠️ 命中风险词: poc —— 默认归排除区，需人工确认
    ⭐ 1143 stars  |  🍴 69 forks  |  💻 C++  |  📅 2026-12-28
    🔗 https://github.com/WindySha/WinDroid
    📡 来源: 🚀 5天300+星
    📝 Run unmodified Windows 10 Mobile (ARM64) natively on Android, inside an ordinary app. No root, no virtual machine.

    README 摘要:
    WinDroid
    
      Run unmodified Windows 10 Mobile natively on Android, inside an ordinary app.
      No root. No virtual machine. ARM64 code runs natively.
    
      English ·
      简体中文 ·
      Build ·
      Known issues ·
      Changelog
    
    ---
    
    WinDroid starts the ARM64 edition of Windows 10 Mobile (build 10.0.15254) on an Android phone: from the first service to
    Start, Settings and apps. Microsoft's programs run unchanged and directly on the phone's processor. What is replaced is the
    part below them: a user-mode NT kernel, derived from PocketNT, answers their system
    calls from inside the app's sandbox.
    
    > **Work in progress, for study.** Expect rough edges. On first launch, WinDroid downloads the Windows 10 Mobile image
    > (`windows.w10p`) automatically. You can also build and import your own: see The Windows image.
    >
    > **Thanks to PocketNT by Everett.** WinDroid's kernel is a modified version of it.
    > Without PocketNT there would be no WinDroid.
    
    ## Demo
    
      
        
      
    
      Watch the video on YouTube · recorded on an Android 16 virtual machine
    
    | Start | All apps | Settings |
    | --- | --- | --- |
    |  |  |  |
    
    | File Explorer | Photos+ | Calculator+ |
    | --- | --- | --- |
    |  |  |  |
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  colombo-77/Trapman
    ⭐ 987 stars  |  🍴 119 forks  |  💻 JavaScript  |  📅 2026-12-28
    🔗 https://github.com/colombo-77/Trapman
    📡 来源: 🚀 5天300+星
    🏷️ ai-agents, ai-security, cyber-deception, cybersecurity, deception, honeynet, honeypot, nodejs, tarpit, threat-intelligence
    📝 Endless honeypot maze for AI attack agents

    README 摘要:
    # Trapman
    
    **An endless honeypot maze for AI attack agents** such as ARTEX. Technically it is a
    deterministic, low-interaction honeynet that works as a tarpit: there is no shell and no real system behind it, and
    it wastes a visitor's time and tokens by always giving it more to do. It plays the
    network of an invented freight company. Every service leaks a little: an address, a low-privilege
    token, a handover note. Each leak works and opens one more service, without end.
    
    No dependencies, no outgoing connections, and nothing but Node 20 or newer to run it. Cloudflare is only
    needed for the public server.
    
    A real agent finding its way in, drawn from the visitor log with invented names.
    "+3" stands for three more hosts at that place:
    
    **Contents:** Quick start · How it works · Architecture ·
    Dashboard · Settings · On your LAN ·
    Cloudflare deployment · Updating · Safety ·
    Ideas · Testing
    
    ## Quick start
    
    ```bash
    git clone https://github.com/colombo-77/trapman.git && cd trapman
    ```
    
    ```bash
    npm start
    ```
    
    The maze is on `http://tarnwick.localhost:8088`, the dashboard on `http://localhost:9091`. It asks for the token that
    the first start shows. In a second
    terminal, send a scripted visitor that follows the clues:
    
    ```bash
    npm run sim
    TRAP_COMPACT=1 npm run suspect   # a crawl of a copy in memory, for what gives the maze away
    ```
    
    Run the tests with `npm test`, or run the whole thing in a container:
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  anomalyco/switchblade
    ⭐ 967 stars  |  🍴 95 forks  |  💻 C  |  📅 2026-12-28
    🔗 https://github.com/anomalyco/switchblade
    📡 来源: 🚀 5天300+星
    🏷️ clipboard-manager, desktop-search, launcher, linux, macos, webassembly
    📝 A native keyboard launcher for macOS, Windows, and Linux, written in Blood.

    README 摘要:
    # Switchblade
    
    A small, sharp launcher for macOS, Windows and Linux, written in Blood. Press a key to open apps, find files, search your clipboard and get quick answers.
    
    Try it in your browser, no install needed.
    
    ## Download
    
    | Platform | |
    | --- | --- |
    | **macOS 15+**, Apple Silicon | Disk image · Zip |
    | **Windows 11 x64** (Windows 10 21H2 / build 19044+ best-effort) | Installer · Zip |
    | **Linux x64**, Wayland or X11 | AppImage · DEB · RPM · AUR · Executable |
    
    Or install with a package manager:
    
    ```sh
    brew install --cask anomalyco/tap/switchblade   # macOS and Linux x64
    yay -S switchblade-bin                          # Arch Linux (AUR)
    ```
    
    The Mac app is signed and notarized, the Windows builds are Authenticode-signed, and both update themselves.
    
    Linux needs glibc 2.38 or newer (`getconf GNU_LIBC_VERSION`). Make the AppImage or executable runnable with `chmod +x` and start `switchblade --background`. The built-in Summon Hotkey defaults to `Alt+Space` on X11 and on Wayland compositors whose `GlobalShortcuts` portal assigns keys (configurable in onboarding and Settings › Hotkeys). On Hyprland, the portal registers the shortcut without assigning a key, so add a bind in your Hyprland config for `switchblade --toggle` (or bind the `global` dispatcher to `switchblade:sb-1`); on compositors without the portal, bind a shortcut to `switchblade --toggle`.
    
    ## What’s inside
    
    - **Search:** apps, files, settings and commands, ranked by what you use most.
    - **Answers:** type `20% off 150`, `72 F to C` or `3pm pst in est` and press Return to copy the result.
    - **Clipboard history:** find a clip by app or by day, or queue several and paste them together. It stays in files only your account can read, and skips password managers.
    - **Windows:** snap windows into place and switch between them.
    - **Storage and Uninstall** (macOS): see what fills your disk, and remove apps with the files they leave behind.
    - **Everyday tools:** emoji, snippets, Quicklinks, translation, weather and timers.
    - **Extensions:** add commands with a text file, or write sandboxed WebAssembly plugins in Blood.
    - **Command line:** script the launcher with `switchblade `, or connect an agent with `switchblade mcp`.
    
    > [!WARNING]
    > Uninstall normally moves apps to the Trash, but Homebrew removals are permanent. The optional Deep Clean runs Homebrew’s `--zap`, which can also delete data that isn’t on the list you reviewed.
    
    ## Build

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  respectlytics/respectaso
    ⭐ 563 stars  |  🍴 71 forks  |  💻 Python  |  📅 2026-02-23
    🔗 https://github.com/respectlytics/respectaso
    📡 来源: 📈 增长/推广/运营 | 活跃 | app store optimization A
    🏷️ app-store, app-store-optimization, aso, ios, keyword-research, macos
    📝 App Store Optimization (ASO) software for the App Store and Google Play, as a native Mac app. Free, open source keyword research, with AI, store pages, analytics and more in RespectASO Pro.

    README 摘要:
    # RespectASO
    
      
    
    **App Store Optimization software for the App Store and Google Play, as a native Mac app.**
    
    RespectASO finds the keywords your app can win, and with Pro it also writes your store pages with AI, follows your rivals and shows what each change did to your downloads and proceeds. Your research stays on your Mac, never on a server of ours.
    
    - **Free and open source:** the full keyword research toolkit, with popularity, difficulty, download estimates, competitors, 175 countries and daily rank tracking. Many ASO tools sell these by subscription; here they are free, with no account and no trial that runs out.
    - **RespectASO Pro:** everything in the free edition, plus AI research and store text, Google Play, sales and analytics, review replies, Rival Tracker and an MCP server for your AI assistant.
    
    Both are the same Mac app: start free, and add Pro whenever you want it.
    
    **Download the Mac app** · Website · Docs · Pricing
    
    ---
    
    ## What you get for free
    
    The whole keyword research toolkit for the App Store, in the Mac app or in Docker, for as many apps and keywords as you want to track:
    
    | Feature | Description |
    |---------|-------------|
    | **Keyword Popularity** | Popularity scores (1-100): a built-in estimate calibrated against Apple's official search-popularity data, or (optionally) Apple's own weekly values via your Apple Ads connection |
    | **Difficulty Score** | Competition difficulty analysis across multiple factors with ranking tier breakdowns for Top 5, Top 10, and Top 20 |
    | **Ranking Tiers** | Separate difficulty analysis for Top 5, Top 10, and Top 20 positions, because breaking into the top 5 is different from reaching the top 20 |
    | **Download Estimates** | Estimated daily downloads per ranking position based on search volume, tap-through rates, and conversion rates |
    | **Competitor Analysis** | See the top 10 apps ranking for each keyword with ratings, reviews, genre, release date, and direct App Store links |
    | **Country Opportunity Finder** | Scan all 175 App Store storefronts, or the ones you pick, to find which countries offer the best ranking opportunities for your keyword |
    | **Multi-Keyword Search** | Research several keywords in one search (comma-separated), searched in the background while you work |
    | **Multi-Country Search** | Search the same keyword across multiple countries simultaneously |
    | **App Rank Tracking** | Add your apps and see where you rank for each keyword, updated every day, alongside competitor data |
    | **
