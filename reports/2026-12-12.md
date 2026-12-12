📊 开源日报 — 2026-12-12
共发现 6 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  BaaRai/ARTEX
    ⭐ 38727 stars  |  🍴 14016 forks  |  💻 Go  |  📅 2026-10-08
    🔗 https://github.com/BaaRai/ARTEX
    📡 来源: trending-daily
    🏷️ ai, ai-agents, artex, autonomous-agents, bug-bounty, docker, golang, linux, llm, mcp
    📝 ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0.

    README 摘要:
    # ARTEX
    
    **Autonomous penetration testing that keeps its receipts.**
    
    Self-hosted multi-agent offensive security. A planner explores, workers run real tools,
    and every finding stays bound to the assets and HTTP traffic that prove it.
    
    Quick start · Install guide · Screenshots · How it works · Installation · Configuration · Security
    
     
    
    ---
    
    ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around
    a scanner: a planner splits a goal into intents, workers execute them with real tools, and the
    results are written back into **two linked graphs**: one for what you know about the target, one
    for how the test is progressing. Every finding can carry the captured request and response that
    justify it, and every autonomous action passes through scope rules, approval gates and budgets.
    
    - **It explores, it doesn't chat.** Goal decomposition, intent dispatch, worker execution and
      write-back form a closed loop that keeps advancing until the goal is proven.
    - **Two graphs, one audit trail.** The shared asset graph says *what exists*; the per-task
      exploration graph says *what was tried, what it produced, and why*. Anchors link the two.
    - **Findings with evidence.** A recording MITM proxy and a browser extension capture real traffic;
      findings, evidence quotes and retests are tied to the exact request/response.
    - **Autonomy with brakes.** Human-in-the-loop approvals, argv-prefix rules, scope/deny gates,
      token and turn budgets, a target noise governor, and prompt-injection framing on tool output.
    - **Self-hosted and model-agnostic.** One Go binary with the Next.js UI embedded, PostgreSQL,
      your own Anthropic/OpenAI-compatible endpoint, or a local Ollama.
    
    ---
    
    > **Installing ARTEX for the first time?** INSTALL.md has the three-command Docker
    > setup, the first login with the setup token, and fixes for the most common installation errors.
    
    ## Quick start
    
    ```bash
    git clone https://github.com/BaaRai/ARTEX.git
    cd ARTEX

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  ⚠️风险  twobirdsfly/Hentai-Park
    ⚠️ 命中风险词: cookie —— 默认归排除区，需人工确认
    ⭐ 9356 stars  |  🍴 981 forks  |  💻 TypeScript  |  📅 2026-10-11
    🔗 https://github.com/twobirdsfly/Hentai-Park
    📡 来源: trending-daily
    📝 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，支持聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护 | Cross-platform adult content client for images, videos, asmr, novels and game resources; unified search, rankings, reading, playback, subscriptions, offline downloads and privacy controls

    README 摘要:
    简体中文 · 繁體中文 · 日本語 · 한국어 · English · Español · Русский · العربية
    
    成人内容聚合客户端。发现、阅读、观看与收藏，一站完成。
    
    汇聚本子、里番、JAV、写真、视频、小说与游戏，跨站检索与内容管理贯穿阅读、观看和收藏。
    
      
      
      
    
    下载 · 产品演示 · 功能 · 常见问题 · 反馈
    
    > **18+** 仅限成年人在当地法律允许的范围内使用。内容来自第三方站点；HentaiPark 不托管原站内容。
    
    ## 下载与平台
    
    **下载**
    
    HentaiPark 最初只为 Android 手机开发。**目前唯一推荐日常使用的是 Android 手机版。** 只有手机版的界面布局和操作体验经过真机实测与反复微调。Android 平板和其他各端都还处于原型验证阶段。
    
    - **Android 手机、Android 平板**：均可安装 Android 7.0+ APK，多数设备选 `arm64-v8a`。平板的大屏布局与交互仍在验证中。
    - **iPhone、iPad**：iOS 或 iPadOS 15 及以上可试用，IPA 需签名后安装。
    - **Windows**：按设备选择 x64 或 ARM64 安装程序或便携 ZIP。
    - **macOS**：原生客户端仍在开发，当前发布页暂无 macOS 安装包。
    - **Web**：可自行部署供一人使用，远程访问需要 HTTPS 和实例凭据。各端之间没有自动同步。
    
    平台说明与安装方法
    
    ## 产品演示
    
    https://github.com/user-attachments/assets/165f1524-9084-4437-bebb-fa9e23ebd316
    
    ## 快速上手
    
    1. 在「发现」选择内容分类，浏览站点，或搜索作品、标签、链接与番号。
    2. 打开作品阅读或播放；将作品加入「收藏」，需要离线时选择下载。
    3. 从主页「继续看 → 全部」接着看，在「收藏 → 更新」查看新章节。
    
    需要登录或代理的站点，可在「我的 → 站点」与「我的 → 网络」中设置。
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  skuza-oss/vodka
    ⭐ 4858 stars  |  🍴 474 forks  |  💻 HLSL  |  📅 2026-12-06
    🔗 https://github.com/skuza-oss/vodka
    📡 来源: 🚀 两周800+星
    📝 VODKA — high-performance Windows D3D12 Xbox Series compatibility layer and desktop launcher by skuza. Community: https://fluxer.gg/KWtkSeP9

    README 摘要:
    # VODKA
    
    **💬 Join VODKA on Fluxer** · **☕ Support on Ko-fi**
    
    VODKA (by **skuza**) is a high-performance standalone Windows x64 fork of `larp`, an Xbox Series compatibility layer. It runs the title from a copy you supply and focuses on pushing rendered frame rates, VRAM stability, and effortless PC setup.
    
    **This repository and its release ZIP contain no original game files, game code, game assets, saves, caches, or proprietary SDK binaries.** Supply your own copy of the Xbox Series title. The project is independent of the game's developer and publisher. The layer uses replacement HLSL written by hand or adapted from the layer's own shader translation output. See `shaders/replace/README.md` in the source tree.
    
    ## Community & support
    
    - Chat, help and news: VODKA on Fluxer
    - Support development: Ko-fi
    - Mirror (code and releases, used by the launcher when GitHub is down): git.gtahub.st/skuza/vodka
    
    ## Requirements
    
    - **An NVIDIA GeForce RTX card.** VODKA is built and tested on NVIDIA only. AMD and Intel cards are not supported: AMD cards often crash in the driver's shader compiler. On AMD, use LarpCity's AMD build.
    - Windows 10 or 11 x64 and an x86-64-v3 CPU with AVX2.
    - A Direct3D 12 GPU and driver with Shader Model 6.6, Resource Binding Tier 3 for direct descriptor indexing, and support for 32-lane waves. Hardware ray tracing requires DXR. The benchmark below used an RTX 3070 and the Series S preset. Other GPUs, drivers, and the Series X preset may behave differently. Direct3D 12 descriptor indexing requirements.
    - Microsoft Direct3D 12 Agility SDK 1.620.2 beside the executable. The downloader also offers DLSS, FidelityFX, Streamline, and SDL3 for the features you use.
    
    ## Quick start
    
    For a per-user Windows installation, download `VODKA-Setup.exe` and `SHA256SUMS.txt` from the same release. Compare the installer hash using `Get-FileHash -Algorithm SHA256 .\VODKA-Setup.exe` before running it. Choose a dedicated VODKA folder.
    
    For a portable installation, download `vodka-win64.zip` and `SHA256SUMS.txt` from the same release. Compare the listed hash with the output of `Get-FileHash -Algorithm SHA256 .\vodka-win64.zip`, then extract the ZIP to a writable folder outside your game directory.
    
    To keep launcher settings beside the executable, create an empty file named `vodka-portable.txt` next to `vodka-launcher.exe` before first launch. Existing saves and settings stay where they are.
    
    New installations follow the Windows display language. Choose **Settings →

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  anomalyco/tear
    ⭐ 1606 stars  |  🍴 40 forks  |  💻 TypeScript  |  📅 2026-12-10
    🔗 https://github.com/anomalyco/tear
    📡 来源: 🚀 5天300+星
    📝 Deterministic simulation and model-based testing. Verify your code.

    README 摘要:
    Tear
    
    Paste this into your agent:
    
    ```text
    Read https://raw.githubusercontent.com/anomalyco/tear/dev/skills/tear/SKILL.md and follow it. Look for bugs in this repo by writing Tear models. Only track state in a model when necessary; focus on writing quick models to find likely bugs.
    ```
    
    **tear** is a toolkit for finding concurrency, state, and protocol bugs in real software—combining deterministic tests that drive real apps (one process, a whole system of apps, a browser component, or an app on a phone or simulator) with native multi-language property-based testing.
    
    ## What you get
    
    - **Tests that drive your real app.** You describe the actions a user or client can take, and tear runs them in thousands of orders against the real code, checking your invariants after every step. No mocks, except for outside services like an LLM or a payment API, which tear stands in for.
    - **Concurrency on purpose.** tear can run actions at the same time and choose the order of async tasks, so check-then-act races, lost updates and double claims show up in a test instead of in production.
    - **Whole systems, deterministically.** Run a client and a server, a browser and its backend, or Workers and Durable Objects together, with tear as their network, clock and scheduler. You can also let tear choose the order of statements against a real MySQL server.
    - **Property tests in TypeScript, Rust and Swift.** Generate inputs, check a rule, and run it all inside the test runner you already use (Bun, Vitest, Jest, `node:test`, `cargo test`, Swift Testing, XCTest). All three share one engine.
    - **Shrinking.** When something fails, tear cuts it down to the smallest input or the shortest sequence of steps that still fails, so you start debugging from something you can read.
    - **Exact replay.** Every failure comes with a replay token (`tpbt2_…` for property tests, `tpbt1_…` for model tests) bound to the test that produced it. Paste it back in and you get the same failure on any machine, every time, until you fix it.
    - **A replay viewer.** Record a run and step through it with `tear view`: each action, reply and snapshot along the way. `tear view --explore` shows which paths were tried and which weren't.
    - **Built for agents.** tear ships an agent skill, so a coding agent can add a first test to your project, prove it catches a planted bug, and hand you the replay command.
    
    ## Quickstart
    
    ### TypeScript
    
    **Install.** `@anomaly/tear` ships the `tear` CLI (the native binary for your OS

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  facebookresearch/universal-brain
    ⭐ 1446 stars  |  🍴 187 forks  |  💻 Jupyter Notebook  |  📅 2026-12-09
    🔗 https://github.com/facebookresearch/universal-brain
    📡 来源: 🚀 5天300+星
    📝 Universal Brain Model: a single foundation model for EEG, MEG, iEEG, fMRI and fNIRS

    README 摘要:
    # Universal Brain Model
    
    ### One foundation model for EEG, MEG, iEEG, fMRI and fNIRS
    
    One model for every device: recordings of the human brain from EEG, MEG, iEEG, fMRI and fNIRS (pretraining hours per device) are cut into tokens that one model reads, then adapted to the 74 tasks of NeuralBench, grouped by domain. Benchmark: mean over each device's tasks of each model's score relative to the best model of the task, Universal Brain Model (black) against every other model (colour), and its rank.
    
    **Demo** · **Paper** · **Weights**
    
    Tutorials · Installation · Quickstart · NeuralBench · Pretraining · Citation
    
    ## Highlights
    
    - **One model, five devices:** EEG, MEG, intracranial EEG, fMRI and fNIRS, each read through its own input layer.
    - **Pretrained on 113k hours** of recordings, by reconstructing masked brain signals and predicting the stimuli (text, speech, images, video).
    - **First on every device** of NeuralBench (74 tasks, 60 models), with a performance that scales with model size and compute.
    
    ## Model
    
    | Model | Encoder | # Parameters | # Parameters + Input Proj |
    |:--|:--|--:|--:|
    | 🤗 universal-brain-xtiny | 6 layers, width 128 | **1.6M** | 46M |
    | 🤗 universal-brain-tiny | 12 layers, width 192 | **5.3M** | 50M |
    | 🤗 universal-brain-small | 12 layers, width 384 | **21M** | 66M |
    | 🤗 universal-brain-base | 12 layers, width 768 | **85M** | 130M |
    | universal-brain-large (coming soon) | 24 layers, width 1024 | **308M** | 354M |
    
    > **Note:** the released checkpoints (v0.1) were trained on a subset of the pretraining studies. Updated checkpoints and the large model are coming soon.
    
    ## Tutorials
    
    Notebooks that run on a CPU in a few minutes, with Universal Brain Model Tiny:
    
    | Notebook | Task | Data |
    |:--|:--|:--|
    | `eeg_meg_decoding.ipynb` | which of 4 stimuli (tones, checkerboards; left, right) from 1 s of MEG, then of EEG | MNE sample (1.6 GB) |
    | `ieeg_decoding.ipynb` | the grip force of the left hand, from each second of ECoG | Merk et al., 2022, one patient (33 MB) |
    | `fnirs_decoding.ipynb` | whether each participant is a younger (18-35) or an older (69+) adult, from 30 s of fNIRS, by a model trained on other dyads | InterGenSynchrony, 31 dyads (170 MB) |
    | `fmri_decoding.ipynb` | whether each image shows an animal, from 4 s of fMRI | NOD, one participant's 6 runs (560 MB) |
    | `fmri_volumetric.ipynb` | child or adult, from the first seconds of fMRI volumes in MNI space, projected onto fs_LR with Connectome Workbench | nilearn's development datas

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  subev/libratory
    ⭐ 152 stars  |  🍴 9 forks  |  💻 TypeScript  |  📅 2026-07-05
    🔗 https://github.com/subev/libratory
    📡 来源: 📖 阅读/内容平台 | 活跃 | audiobook text-to-speech
    🏷️ audiobook, audiobooks, docker, epub, kokoro, llm, local-first, mlx, pdf, rag
    📝 Your free book and audiobook laboratory. Turn the PDFs you own into chapter-marked M4B audiobooks, read-along books and bilingual editions, on your own machine. Local TTS, AI cleanup and translations, an assistant that runs the library, chat with cited sources. Apple Silicon Mac, Linux, or one Docker container on a headless server.

    README 摘要:
    Libratory
    
      Your free book and audiobook laboratory.
      Turn the PDFs you already own into chapter-marked audiobooks — on your own machine, offline-first.
    
      
      
    
    ---
    
    Frankenstein, narrated by Kokoro — the spoken sentence lit on the book's own page, the spoken word marked inside it.
    
    The name is *library* plus *laboratory*, and that is what it is: a workbench for the PDFs you already own.
    
    Take a book apart, clean up the OCR, translate or rewrite a chapter, pick a voice, and put it back together as an M4B audiobook — the format that carries real chapter markers, so players show the chapters — as a read-along book where the narration is highlighted on the page it was printed on, or as a bilingual edition that pairs each sentence with its translation.
    
    It runs on your own machine: an Apple Silicon Mac, a Linux box (x86_64 or arm64, CPU is enough), or a single Docker container on a headless server.
    
    **Offline-first, not offline-only.** Every narrator and every AI feature has a local option — the TTS engines run on your own GPU or CPU, and translation, rewrites, cleanup, digests and chat work against Ollama or LM Studio, auto-discovered with no configuration. The cloud is strictly opt-in: add an API key and you can use DeepSeek, OpenAI, Anthropic or Gemini for the AI features, or Cartesia and ElevenLabs for their voices. Add none and, once the models have been downloaded, none of your books or audio ever leaves the machine.
    
    ## What it does
    
    - **PDF → audiobook** — it finds the chapters, narrates each one, and gives you a single M4B with chapter markers and a cover.
    - **Instant uploads** — the text is out in seconds, so you can read, search and ask questions straight away. The slow, thorough pass that can also read scanned pages is optional.
    - **Per-chapter control** — edit, re-narrate, exclude or queue a chapter, have AI tidy up the mistakes scanning left behind, redraw where chapters start and end.
    - **Translate & rewrite** — a chapter at a time, in whichever AI model you have set up, each version with its own audio. The original is never overwritten.
    - **Ask AI & notes** — answers save as notes, and any note can become a chapter of the book.
    - **Assistant** — a panel beside every page that searches the *content* of every book with citations you can click into, and runs the library for you: upload, extract, translate, narrate, export, each costly step behind a yes.
    - **Digest books** — pick a few books, get one new book with an AI summary chapter per source
