📊 开源日报 — 2026-12-02
共发现 11 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  Nwflower/Reims-Go
    ⭐ 1756 stars  |  🍴 160 forks  |  💻 Go  |  📅 2026-11-28
    🔗 https://github.com/Nwflower/Reims-Go
    📡 来源: 🚀 5天300+星
    🏷️ golang, gpu-acceleration, macos, qemu, reims-vgpu, virtual-machine, vulkan, wails, whpx, windows
    📝 Portable GPU-accelerated macOS VM launcher for Windows. 在X86 Windows 平台上运行带图形加速的 macOS 虚拟机

    README 摘要:
    English · 简体中文
    
      
        
          
          
        
      
    
      A macOS virtual machine for Windows. GPU-accelerated, ready out of the box.
    
      
      
      
      
      
      
    
      
    
      Download ·
      Website ·
      Docs ·
      Quick Start ·
      FAQ ·
      Changelog ·
      Community
    
      
    
    Reims-Go is a community-built Windows desktop app for reims-vgpu. Installing the runtime, downloading macOS, creating VMs and using them day to day all happen in one window.
    
    > [!NOTE]
    > Early development. Testing so far has focused on NVIDIA RTX GPUs and macOS Tahoe 26; please report other setups to the community.
    
      
    
    ## Features
    
    ### GPU acceleration

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  lobomfz/VIctory-xmem
    ⭐ 1510 stars  |  🍴 336 forks  |  💻 Rust  |  📅 2026-11-28
    🔗 https://github.com/lobomfz/VIctory-xmem
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    # VIctory xmem
    
    VIctory on Linux with an AMD card.
    A patched RADV maps the title's memory straight into the GPU, the way the
    console shares it, so nothing is copied back and forth every frame.
    
    No game files in here. Bring your own dump.
    
    ## Status
    
    Project owner is currently working on a rewrite in a new repo (private ATM). xmem is still maintained and will continue to improve.  
    
    ## Run
    
    ```sh
    ./setup.sh
    # The first run asks for your game folder and writes run.conf (or write GAME=/path/to/your/dump in it)
    ./run.sh shaders
    ./run.sh play
    ```
    
    `setup.sh` fetches and builds Mesa, vkd3d-proton, a wineserver for your Wine,
    the Windows SDK and VIctory itself. It names any tool it misses.
    Saves, caches and logs stay in `local/`.
    
    The first `play` prepares every pipeline from your dump before the game opens:
    several minutes and about 6 GiB of cache. If you interrupt it, run `play` again
    and it resumes. With `VICTORY_WARM=0` the game opens at once
    instead and each pipeline is made the first time it is drawn: missing
    geometry and stutter at first, less each run as the cache fills.
    
    Settings go after the mode, or in `run.conf`:
    
    | Setting | Effect |
    |---------|--------|
    | `CONSOLE=series-s` | Series S profile |
    | `VICTORY_OUTPUT=2560x1440` | Output size: 1280x720, 1664x936, 1920x1080, 2560x1440 or 3840x2160. 2560x1440 by default; with FSR 4, 3840x2160 unless set |
    | `VICTORY_FULLSCREEN=1` | Borderless full screen |
    | `VICTORY_FULLSCREEN_RES=2560x1440` | Its size, if not the screen's |
    | `VICTORY_PILLARBOX=1` | With `VICTORY_FULLSCREEN=1`, black bars on a screen that is not 16:9 (ultrawide); uses a little more VRAM |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  Wangdev0/ebti
    ⭐ 1160 stars  |  🍴 132 forks  |  💻 TypeScript  |  📅 2026-11-30
    🔗 https://github.com/Wangdev0/ebti
    📡 来源: 🚀 5天300+星
    🏷️ blockchain, cli, cryptocurrency, defi, ethereum, market-data, open-source, solana, trading, typescript
    📝 Open-source market event engine. Solana, Robinhood Chain, and file imports become one record: who, action, asset, time, and a proof you can recompute.

    README 摘要:
    Ebti
    
      One story for every market.
      Solana, Robinhood Chain, and a spreadsheet become the same kind of sentence.
    
      
      
      
    
    A trade on Solana, a mint on Robinhood Chain, and a buy in a brokerage file do not look alike. Ebti reads all three and writes one line you can read:
    
    > 2026-11-30 00:00 UTC — 7EqQ…F6nL on Solana swapped 2 SOL for 250 USDC.
    
    Each line still has a proof. Change the record, and the proof no longer matches.
    
    ## Try it
    
    Node 22 or newer.
    
    ```bash
    npm install
    npm test
    npm run demo
    ```
    
    The demo builds one log from the three samples and checks it. You will see who did what, then: `All 8 records match their proof.`
    
    Your own files:
    
    ```bash
    npx ebti build --out out/events.jsonl \
      --solana fixtures/solana.json \
      --robinhood fixtures/robinhood.json \
      --file fixtures/trades.csv
    
    npx ebti show --events out/events.jsonl
    npx ebti report --events out/events.jsonl
    npx ebti verify --events out/events.jsonl
    ```
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  EchoStretch/kstuff-ng
    ⭐ 964 stars  |  🍴 39 forks  |  💻 C  |  📅 2026-11-30
    🔗 https://github.com/EchoStretch/kstuff-ng
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    (README 获取失败)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  paipiange/uncensored-nsfw-ai-zh
    ⭐ 796 stars  |  🍴 174 forks  |  💻 HTML  |  📅 2026-12-01
    🔗 https://github.com/paipiange/uncensored-nsfw-ai-zh
    📡 来源: 🚀 5天300+星
    📝 无审查 NSFW AI 图像与视频工具导航（简体中文汉化版，含 54 款工具与 8 款精选模型教程，18+）

    README 摘要:
    # 无审查 NSFW AI 工具导航（八语完整开源版）
    
    > **18+ 提示与底线说明**：本项目面向成年开发者与 AI 创作者，收录 **54 款**无审查 AI 图像、视频与大语言模型工具，以及 **8 款**主流开源模型的本地部署参数与示例教程。**不收录**任何涉及未成年人、未经同意的真实人物换脸/深度伪造（Deepfake）、脱衣（Undress / Nudify）应用及盗版内容。
    
    - **在线体验（GitHub Pages）**：https://paipiange.github.io/uncensored-nsfw-ai-zh/
    - **开源仓库**：https://github.com/paipiange/uncensored-nsfw-ai-zh（**全部代码、语言包与静态资源 100% 完整开源，无任何未开源后端或付费限制**）
    - **特别致谢社区**：感谢 **LINUX DO** 社区与各位佬友的支持与反馈，本项目遵循社区开源精神完整开放，欢迎 Fork、魔改与二开。
    - **英文原站致谢**：原始内容清单与原始视觉设计来自 @alannnfx 的 uncensored-nsfw-ai.pages.dev，本项目在其基础上完成了离线镜像化与八语工程改造。
    
    ---
    
    ## 相比原站做了哪些二次增强
    
    | 对比维度 | 英文原站 | 本开源版 |
    | :--- | :--- | :--- |
    | **多语言支持** | 仅英文单页 | **8 国语言实时无缝切换**（中/英/西/日/韩/法/越/阿），含**阿拉伯语完整 RTL 布局** |
    | **搜索检索** | 仅英文关键词 | **本土语言 + 英文双语混合检索**（切到任意语言都能用本地词或英文原名搜） |
    | **静态资源** | 仅在线站点 | **60 个媒体文件全量离线镜像**（56 WebP + 1 PNG + 3 MP4，总计仅 `2.29 MB`） |
    | **开源与自部署** | 无公开仓库 | **零依赖纯静态完整开源**，无需打包构建，Fork 后 30 秒即可上线 GitHub / Cloudflare Pages |
    | **中文与多语细节** | 无 | 年龄弹窗按语言自动重排年月日/日月年；提示词代码块保留英文原词方便直接复制进 ComfyUI / Forge |
    
    ---
    
    ## 核心数据一览
    
    - **54 款工具全收录**：`32` 款可在本地 PC 离线运行 · `36` 款完全免费 · `26` 款支持视频生成
    - **8 款主流模型保姆级教程**：覆盖 SDXL、Pony、Illustrious、Chroma、Wan 2.2，附显存门槛、采样器/CFG 参数和一键复制 Prompt
    - **12 张快速上手卡片**：8 款免安装在线平台 3 步指引 + 4 款本地一键/进阶方案
    
    ### 多语言直达（支持 `?lang=` 参数与自动记忆）
    
    | 中文（默认） | English | Español | 日本語 | 한국어 | Français | Tiếng Việt | العربية (RTL) |
    | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
    | 打开 | Open | Abrir | 開く | 열기 | Ouvrir | Mở | فتح |
    
    ---
    
    ## 8 款精选开源模型显存速查
    
    | # | 模型 | 类型 | 建议显存（VRAM） | 推荐前端 | 核心特点 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  wespreadjam/openaeo
    ⭐ 757 stars  |  🍴 82 forks  |  💻 Python  |  📅 2026-11-29
    🔗 https://github.com/wespreadjam/openaeo
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    # OpenAEO
    
    Free, open-source AEO: how to get your product recommended when buyers ask ChatGPT, Claude, Gemini, Perplexity, Copilot and Google AI what to use.
    
    Two things live here:
    
    1. **A skill** your coding agent runs: a full AEO audit of your product, done by hand with free tools ending in a ranked fix list.
    2. **A knowledge base**: the method, case studies and playbooks behind it, written up from the audits we have run for founders at Jam. If you work with us further, book a call on the main website! 
    
    No API keys, no paid tools, no dashboard. MIT licensed.
    
    ## The skill
    
    | Step                | What happens                                                                                                                                                                                                                                  |
    | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Prompts             | Builds 20 to 30 questions your buyers ask AI, in their words and in your category's words, split by persona, budget, country, use case, "best X", "alternatives to", "X vs Y" and price. Branded questions stay out of the score.             |
    | Answers             | Runs every question through Claude from a clean folder and gives you a paste pack for ChatGPT, Gemini, Perplexity, Google AI Mode, and Copilot. Three samples for the top questions so you can see the noise.                                 |
    | Score               | Separates mentions, citations and actual recommendations. Records your position in each answer, share of voice against each competitor, competitors you weren't tracking, and questions where nobody gets recommended.                        |
    | Accuracy            | Checks what AI says about your prices, plans and features against your live site, catches answers that confuse you with another company, and traces each wrong claim to the page it came from.                                                |
    | Why competitors win | Compares the competitor pages AI cites with yours, checks what ranks on Google for the same questions, finds the lists, Reddit threads and YouTube videos that name competitors and not you, and lines up your profiles across the web.       |
    | Site                | Checks robots.txt per host and key path for e

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  antfu/img-auto-parallax
    ⭐ 747 stars  |  🍴 25 forks  |  💻 TypeScript  |  📅 2026-11-30
    🔗 https://github.com/antfu/img-auto-parallax
    📡 来源: 🚀 5天300+星
    🏷️ depth-estimation, photo-gallery, vgpu, webcomponents, webgl, webgpu
    📝 An <img> drop-in WebComponent that brings any photo to life with depth and parallax effects, right on the device.

    README 摘要:
    # img-auto-parallax
    
    An `` drop-in WebComponent that brings any photo to life with depth and parallax effects, right on the device.
    
    **🌈 Playground & Documentation →**
    
    ```sh
    pnpm add img-auto-parallax
    ```
    
    ```ts
    // register WebComponent 
    import 'img-auto-parallax/define'
    ```
    
    ```html
    
    ```
    
    Powered by vgpu by Vercel.
    
    ## Requirements
    
    - **HTTPS.** WebGPU and device motion events require a secure context. Serve the page over `https://`, or use `localhost` during development. Over plain `http://`, every element renders as a normal ``.
    - **Gyro permission.** iOS Safari requires a user gesture before sharing device motion. Tapping an image prompts automatically. To prompt from your own UI, call `getGyroPermission()` and `requestGyroPermission()` inside a click handler.
    
    ## Development
    
    ```sh
    pnpm install
    pnpm dev        # docs + playground, using the library source
    pnpm run ci     # lint, typecheck, knip, build, test
    ```
    
    ## Sponsors
    
      
        
      
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  mxhm11cr/WSM
    ⭐ 672 stars  |  🍴 52 forks  |  💻 C++  |  📅 2026-12-02
    🔗 https://github.com/mxhm11cr/WSM
    📡 来源: 🚀 5天300+星
    📝 Run macOS applications on your Windows desktop, with a background runtime and integrated app windows.

    README 摘要:
    WSM
    Windows Subsystem for macOSLike WSL — but for macOS apps.
      
    
    WSM brings macOS applications to your Windows desktop. Inspired by the convenience of WSL, it manages a virtualized macOS runtime in the background and presents supported apps in their own windows alongside your Windows applications.
    
    After setup, add an app through the WSM library or open a supported Mac installer from File Explorer. WSM integrates app windows with the Windows taskbar, offers Start menu and desktop shortcuts, and provides shared clipboard and Windows drive access. The runtime can pause when idle and resume when needed.
    
    > **Compatibility:** Application support and functionality vary; some integrations are still being improved.
    
    Download · Getting started · Features · Screenshots · Performance · How it works · FAQ
    
    ## See it running
    
    ### Safari on Windows
    
    https://github.com/user-attachments/assets/e5e10dcc-f928-4ec8-910c-68377bc18349
    
    Watch the full Safari video
    
    ### WSM App Library
    
    https://github.com/user-attachments/assets/dc418428-faef-4d71-acfd-998a7267f0c0
    
    Watch the full library video
    
    ## Features
    
    - **Individual app windows** — macOS applications appear alongside Windows applications, with their own taskbar icons.
    - **App library and installation** — manage apps from WSM or open supported `.dmg`, `.pkg`, and `.app` files.
    - **GPU acceleration** — a virtual GPU exposes Metal support to the macOS runtime.
    - **Desktop integration** — shortcuts, keyboard mapping, clipboard sharing, and access to Windows drives.
    - **Background runtime** — WSM manages the runtime and can pause it when inactive.
    
    ## Getting started
    
    ### Requirements
    
    - Windows 10 (21H2 or newer) or Windows 11 on x64.
    - Hardware virtualization enabled and Windows Hypervisor Platform available.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  stonemillkeystone33/nsp-box-emulator-x64
    ⭐ 653 stars  |  🍴 11 forks  |  💻 Python  |  📅 2026-11-30
    🔗 https://github.com/stonemillkeystone33/nsp-box-emulator-x64
    📡 来源: 🚀 5天300+星
    🏷️ box, download, emulator, free, nsp, nsp-box, nsp-box-download, nsp-box-emulator, nsp-box-free, nsp-box-portable
    📝 NSP Box, NSP Box Download Free Windows x64, NSP Box Pro Portable Studio Setup, Nsp Box Emulator

    README 摘要:
    # NSP Box (v3.7.2)
    
    **NSP Box — Standalone Windows 10/11 (x64) Setup & Portable Workspace**
    
    ### **Access NSP Box v3.7.2 Standalone x64 Release Page**
    
    ---
    
    ## Project Summary: NSP Box
    
    **NSP Box** is a standalone 64-bit desktop utility and portable workspace distribution for Windows 10 and Windows 11. It is pre-configured for fast deployment, clean local profile storage, and reliable operation without background bloatware.
    
    ## Module Breakdown
    
    - **Portable Profile Management**: Keeps all **NSP Box** settings, presets, and cache files organized in a local directory.
    - **Bundled Runtime Dependencies**: Includes required Visual C++ runtime libraries for out-of-the-box startup.
    - **Clean Offline Operation**: Zero intrusive background services or forced telemetry tasks.
    - **High-DPI Multi-Monitor UI**: Crisp interface scaling across standard `1080p` and `4K` displays.
    - **Native 64-Bit Windows Build**: Optimized for Windows 10 (22H2) and Windows 11 (23H2 / 24H2) `x86_64` systems.
    
    ---
    
    ## Platform & Environment
    
    | Field | Value |
    | :--- | :--- |
    | **Package** | NSP Box |
    | **Version** | `v3.7.2` (Build `47bbd0fe`) |
    | **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
    | **Target** | `x86_64` |
    | **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
    | **Distribution** | **Access NSP Box v3.7.2 Standalone x64 Release Page** |
    
    ---
    
    ## Usage & Setup
    
    1. **Open Release Page**: Follow **Access NSP Box v3.7.2 Standalone x64 Release Page** above.
    2. **Select Installation Mode**:
       - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  oatraven/pro-tools-audio-x64
    ⭐ 647 stars  |  🍴 17 forks  |  💻 Python  |  📅 2026-11-30
    🔗 https://github.com/oatraven/pro-tools-audio-x64
    📡 来源: 🚀 5天300+星
    🏷️ pro, pro-tools, pro-tools-2026, pro-tools-audio, pro-tools-audio-suite, pro-tools-audio-x64, pro-tools-full, pro-tools-portable, pro-tools-setup, pro-tools-vst3
    📝 Pro Tools Audio, Pro Tools Audio Windows, Pro Tools Audio, Pro Tools

    README 摘要:
    # Pro Tools (v2.8.6)
    
    **Pro Tools — Standalone Windows 10/11 (x64) Setup & Portable Workspace**
    
    ### **Open Pro Tools v2.8.6 Release & Package Page (Windows x64)**
    
    ---
    
    ## Overview — Pro Tools
    
    **Pro Tools** is a standalone 64-bit desktop utility and portable workspace distribution for Windows 10 and Windows 11. It is pre-configured for fast deployment, clean local profile storage, and reliable operation without background bloatware.
    
    ## Included Capabilities
    
    - **Portable Profile Management**: Keeps all **Pro Tools** settings, presets, and cache files organized in a local directory.
    - **Clean Offline Operation**: Zero intrusive background services or forced telemetry tasks.
    - **Bundled Runtime Dependencies**: Includes required Visual C++ runtime libraries for out-of-the-box startup.
    - **Native 64-Bit Windows Build**: Optimized for Windows 10 (22H2) and Windows 11 (23H2 / 24H2) `x86_64` systems.
    - **High-DPI Multi-Monitor UI**: Crisp interface scaling across standard `1080p` and `4K` displays.
    
    ---
    
    ## Platform & Environment
    
    | Field | Value |
    | :--- | :--- |
    | **Package** | Pro Tools |
    | **Version** | `v2.8.6` (Build `5ed09eb5`) |
    | **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
    | **Target** | `x86_64` |
    | **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
    | **Distribution** | **Open Pro Tools v2.8.6 Release & Package Page (Windows x64)** |
    
    ---
    
    ## Usage & Setup
    
    1. **Open Release Page**: Follow **Open Pro Tools v2.8.6 Release & Package Page (Windows x64)** above.
    2. **Select Installation Mode**:
       - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#11  armenak/DataDefender
    ⭐ 161 stars  |  🍴 55 forks  |  💻 Java  |  📅 2014-05-11
    🔗 https://github.com/armenak/DataDefender
    📡 来源: 🌍 本地化/多语言 | 活跃 | GDPR privacy compliance
    🏷️ anonymization, compliance, gdpr, obfuscation, privacy, sensitive-data, sensitive-data-discovery, sensitive-data-security, sensitive-personal-data
    📝 Sensitive Data Management: Data Discovery and Anonymization toolkit

    README 摘要:
    Data Discovery and Anonymization toolkit
    ========================================
    
    Table of content
    ----------------
    - Purpose
    - Features
    - Prerequisites
    - Installation
    - Build from source
    - Including JDBC Drivers
    - Extensions
    - Contributing
    - How to run
    - Using argument files
    - File Discovery
    - Column Discovery
    - Data Discovery
    - Data Extractor
    - Anonymizer
    - Requirement Tester
    - Logging (and database logging)
    - Requirement format 3.0
    - Features and issues
    - Code quality
    
    Purpose
    -------
    While performing application development, testing, or maintenance, it is important to operate in an environment that is as close to the production environment as possible when it comes to the amount of data and close-to-real content. At the same time it is important to ensure that data privacy policies are not violated.
    
    Database, column, and file discovery identify and analyze data risks and report on potentially identifiable and personal information stored. And the database anonymization process anonymizes sensitive data and transfer information between organizations, while reducing the risk of unintended disclosure.
    
    The complete source code is available, so you can inspect it and perform security audits if necessary.
    
    This implementation of Data Discovery program is using Apache OpenNLP
    
    Features
    --------
    1. Identifies sensitive personal data.
    2. Creates plan (XML document) to define what columns should be anonymized and how.
