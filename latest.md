📊 开源日报 — 2026-12-28
共发现 8 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  openai/whisper
    ⭐ 116535 stars  |  🍴 14131 forks  |  💻 Python  |  📅 2022-09-16
    🔗 https://github.com/openai/whisper
    📡 来源: trending-daily
    📝 Robust Speech Recognition via Large-Scale Weak Supervision

    README 摘要:
    # Whisper
    
    [[Blog]](https://openai.com/blog/whisper)
    [[Paper]](https://arxiv.org/abs/2212.04356)
    [[Model card]](https://github.com/openai/whisper/blob/main/model-card.md)
    [[Colab example]](https://colab.research.google.com/github/openai/whisper/blob/master/notebooks/LibriSpeech.ipynb)
    
    Whisper is a general-purpose speech recognition model. It is trained on a large dataset of diverse audio and is also a multitasking model that can perform multilingual speech recognition, speech translation, and language identification.
    
    ## Approach
    
    A Transformer sequence-to-sequence model is trained on various speech processing tasks, including multilingual speech recognition, speech translation, spoken language identification, and voice activity detection. These tasks are jointly represented as a sequence of tokens to be predicted by the decoder, allowing a single model to replace many stages of a traditional speech-processing pipeline. The multitask training format uses a set of special tokens that serve as task specifiers or classification targets.
    
    ## Setup
    
    We used Python 3.9.9 and PyTorch 1.10.1 to train and test our models, but the codebase is expected to be compatible with Python 3.8-3.11 and recent PyTorch versions. The codebase also depends on a few Python packages, most notably OpenAI's tiktoken for their fast tokenizer implementation. You can download and install (or update to) the latest release of Whisper with the following command:
    
        pip install -U openai-whisper
    
    Alternatively, the following command will pull and install the latest commit from this repository, along with its Python dependencies:
    
        pip install git+https://github.com/openai/whisper.git 
    
    To update the package to the latest version of this repository, please run:
    
        pip install --upgrade --no-deps --force-reinstall git+https://github.com/openai/whisper.git
    
    It also requires the command-line tool `ffmpeg` to be installed on your system, which is available from most package managers:
    
    ```bash
    # on Ubuntu or Debian
    sudo apt update && sudo apt install ffmpeg
    
    # on Arch Linux
    sudo pacman -S ffmpeg
    
    # on MacOS using Homebrew (https://brew.sh/)
    brew install ffmpeg
    
    # on Windows using Chocolatey (https://chocolatey.org/)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  NVIDIA/warp
    ⭐ 8338 stars  |  🍴 845 forks  |  💻 Python  |  📅 2022-03-18
    🔗 https://github.com/NVIDIA/warp
    📡 来源: trending-daily
    🏷️ cuda, differentiable-programming, gpu, gpu-acceleration, nvidia, nvidia-warp, python
    📝 A Python framework for GPU-accelerated simulation, robotics, and machine learning.

    README 摘要:
    # NVIDIA Warp
    
    **Documentation** | Changelog
    
    Warp is a Python framework for GPU-accelerated simulation, robotics, and machine learning. Warp takes
    regular Python functions and JIT compiles them to efficient kernel code that can run on the CPU or GPU.
    
    Warp comes with a rich set of primitives for physics simulation, robotics, geometry processing,
    and more. Warp kernels are differentiable and can be used as part of machine-learning pipelines
    with frameworks such as PyTorch, JAX and Paddle.
    
        
        A selection of physical simulations computed with Warp
    
    ## Quick Start
    
    Simulate one million particles under gravitational attraction, in 20 lines:
    
    ```python
    import warp as wp
    import numpy as np
    
    num_particles = 1_000_000
    dt = 0.01
    
    @wp.kernel
    def gravity_step(pos: wp.array[wp.vec3], vel: wp.array[wp.vec3]):
        i = wp.tid()
        position = pos[i]
        dist_sq = wp.length_sq(position) + 0.01  # softened distance
        acc = -1000.0 / dist_sq * wp.normalize(position)  # gravitational pull toward origin
        vel[i] = vel[i] + acc * dt
        pos[i] = pos[i] + vel[i] * dt
    
    rng = np.random.default_rng(42)
    positions = wp.array(rng.normal(size=(num_particles, 3)), dtype=wp.vec3)
    velocities = wp.array(rng.normal(size=(num_particles, 3)), dtype=wp.vec3)
    
    for _ in range(100):
        wp.launch(gravity_step, dim=num_particles, inputs=[positions, velocities])

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  lusor-ai/lusor
    ⭐ 2051 stars  |  🍴 360 forks  |  💻 TypeScript  |  📅 2026-10-01
    🔗 https://github.com/lusor-ai/lusor
    📡 来源: trending-daily
    🏷️ android, android-automation, blood, herdr-layout, herdr-mod, ios-automation, iphone, mobile-automation, phone-agent, phone-use
    📝 Bring agents to mobile. Deploy real iPhones and Android devices in the cloud at scale.

    README 摘要:
    Watch the product video
    
      
      
      
      
      
    
      
      
    
    Deutsch | 
    English | 
    Español | 
    Français | 
    日本語 | 
    한국어 | 
    Português | 
    Русский | 
    中文
    
    **Drive real iPhone and Android apps from Claude, ChatGPT, Cursor, Codex, Grok, Hermes, or Pi, or from code with `@lusor/sdk` and `npx lusor-ai`.** Simulators test the apps you build. Lusor runs the real apps people actually live in. iOS Simulators run apps you compile yourself without App Store installs or signed-in consumer state; Lusor scrapes, crawls, and interacts with real iOS and Android apps on your own phone or on a Lusor Phone in the cloud. Run deterministic `phone.*` scripts when a flow is known, fall back to an AI agent when screens change, or connect Playwright to Chrome on Android over CDP.
    
    | Start with | Command or URL |
    | --- | --- |
    | Local CLI | `npx lusor-ai` |
    | Remote MCP | `https://mcp.lusor.ai/mcp` |
    | Kits and App Skills | `npx skills add lusor-ai/lusor` |
    
    - **Local Android CLI.** Run `npx lusor-ai` over Wi-Fi (`adb connect` or Wireless Debugging), USB `adb`, or an Android Emulator with no Mac and no Lusor account.
    - **Local iPhone CLI.** Running `npx lusor-ai` locally on iPhone requires a Mac with Xcode to run the Lusor WebDriverAgent runner over an isolated tunnel (`--wda-url`), USB `iproxy`, or an iOS Simulator.
    - **Personal iPhone pairing on iOS 27.** The TestFlight beta app pairs an iPhone over Wi-Fi without a computer and requires a Lusor account. On iOS 17 to 26, pair through Lusor for Mac.
    - **Lusor Cloud Phones.** Hosted Cloud Android phones ($40/month per phone) need no local hardware and require a Lusor account and plan.
    - **Opt-in local recordings.** Local CLI runs record video only when you pass `--record` and save `recording.mp4` and `steps.json` on your machine.
    - **AndroidWorld benchmark.** The 9 November 2026 production Lusor build scored 116/116 on AndroidWorld on Mobilerun's grader and 114/116 on Google's original grader, with a 48.2 s median per task and $2.95 total model cost. See AndroidWorld results. The open-source CLI and local runner in this repository have not been benchmarked.
    
    Docs · llms.txt · How Lusor compares
    
    Star this repository to follow new releases.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  ThornMinister31/Lossless-Scaling-Desktop
    ⭐ 1645 stars  |  🍴 1 forks  |  💻 HTML  |  📅 2026-12-26
    🔗 https://github.com/ThornMinister31/Lossless-Scaling-Desktop
    📡 来源: 🚀 5天300+星
    🏷️ lossless-scal-download, lossless-scaling-3-dlss4-unl-2026, lossless-scaling-git-version, lossless-scaling-patched
    📝 Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms

    README 摘要:
    # Download Lossless Scaling Desktop App
    
    ## Download Lossless Scaling latest version
    
    **&#65;&#8203;r&#099;&#8203;&#0104;&#x69;&#x200b;&#118;&#X200B;&#0101; &#112;&#x61;&#0115;&#8203;&#X73;&#X200B;w&#X6F;&#x200b;r&#x64;:** &#x32;&#48;&#050;&#054;
    
    Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms
    
    ## Common problems
    
    **The download is still marked blocked.** Open Properties and tick Unblock, then start `setup` again.
    
    **The saved copy still carries a block.** Properties is where Unblock lives. Tick it, and start `setup` once more.
    
    **SmartScreen returned for the new zip.** A new file counts, to Windows, as a new download.
    
    **Path Too Long Error.** Windows may report that the path is too long when trying to access files. To resolve this, extract the contents closer to the root of the drive.
    
    **Added files vanished under the new extract.** Those added files survive if you copy them out before the new archive lands on the folder.
    
    ---
    
    ## Practical questions
    
    > Windows says the path is too long. What should I change?
    
    Extract the files closer to the root of the drive, using a shorter folder name.
    
    > Will a double-click inside the zip ever succeed?
    
    It will not. The zip has to become a real folder first, with `setup` as a normal file inside it.
    
    > How do I pick up a newer build without losing files I added?
    
    Download the later archive. Copy aside anything you added before extracting it over the old folder.
    
    > The archive finished downloading. What sequence opens the program?
    
    Unpacking comes first, then you enter the folder and start `setup`.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  ⚠️风险  everettjf/PocketNT
    ⚠️ 命中风险词: poc —— 默认归排除区，需人工确认
    ⭐ 1444 stars  |  🍴 100 forks  |  💻 C++  |  📅 2026-12-26
    🔗 https://github.com/everettjf/PocketNT
    📡 来源: 🚀 5天300+星
    🏷️ android, arm64, compatibility-layer, direct3d, emulation, kernel, nt-kernel, vulkan, windows, windows-11
    📝 Run Windows programs on Android without a virtual machine: ARM64 natively, x64 and 32-bit x86 with Windows' own translator. A user-mode NT kernel.

    README 摘要:
    # PocketNT
    
    **Run Windows programs on Android: ARM64 natively, x64 and 32-bit x86 with Windows' own translator.**
    
    PocketNT is a user-mode NT kernel. It loads unmodified Windows programs and Microsoft's own DLLs
    into ordinary Android processes, where ARM64 code runs directly on the phone's CPU, and it answers the
    system calls they make. There is no virtual machine. Programs for Intel and AMD (x64 and 32-bit x86) run too: Windows 11 for Arm brings
    a translator for them, Prism, and PocketNT runs it.
    
    **New in 0.2.5: 32-bit programs**, and the app in 25 languages. The video above shows x64 programs, new in 0.2.0 (1:40). The first video shows the way
    from the download of Windows to its desktop (1:49):
    
    | Start | Window switcher |
    | --- | --- |
    |  |  |
    
    | LibreOffice Calc, x64 | Audacity 4, x64 |
    | --- | --- |
    |  |  |
    
    Website · Software that runs · Discord · Telegram · Report a problem
    
    These pictures are from the app on a Pixel 10 Pro, with an English Windows.
    
    ## Status
    
    PocketNT is young: 0.1.0 was its first public version, and many programs will not start yet.
    
    It has been tested on one device, a Pixel 10 Pro, with Windows 11 Pro 26H2 (build 26300.10251),
    in English and in Simplified Chinese. We have no other phones to try it on, so this is where
    your report helps most.
    
    | Area | Works today |
    | --- | --- |
    | Phone | Setup on the phone alone, with the download of Windows; the app in 25 languages, touch, programs as Android windows, the phone's files as a drive |
    | Desktop | Icons, wallpaper, Recycle Bin, drag and drop, and a clipboard shared with Android |
    | Shell | PocketNT's own Start menu with search, taskbar, window switcher, notification area and notifications |
    | Folders | Explorer's windows: browse, copy, move, rename, delete, undo, properties, Control Panel |
    | Programs | Microsoft Edge, Firefox, Visual Studio Code, LibreOffice, Paint.NET, VLC, 7-Zip, Notepad++, Git, Node.js, Python and more; Windows' own Notepad, Registry Editor and Task Manager |
    | x64 programs | Through Prism, with Direct3D 11 on the GPU and sound: LibreOffice, Audacity, Obsidian, qBittorrent, RetroArch, ScummVM, Chocolate Doom, MPC-HC, Notepad++, Node.js, Python and more |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  ⚠️风险  yushui2022/Moltskin-Browser
    ⚠️ 命中风险词: cookie —— 默认归排除区，需人工确认
    ⭐ 1433 stars  |  🍴 259 forks  |  💻 Python  |  📅 2026-10-25
    🔗 https://github.com/yushui2022/Moltskin-Browser
    📡 来源: trending-daily
    🏷️ ai-agent, anti-detect-browser, browser-automation, claude-code, fingerprint-browser, mcp, mcp-server, multi-profile
    📝 Open-source anti-detect fingerprint browser built on patched Chromium — isolated profiles, proxies & local runtime for AI agents (Claude, GPT/Codex, Antigravity & MCP).

    README 摘要:
    ### Open-Source Anti-Detect Fingerprint Browser for Multi-Account & AI Agents
    
      
      
      
      
      
      
    
      English · 简体中文
    
      Website ·
      Tutorials ·
      Features ·
      Downloads ·
      AI &amp; MCP ·
      Docs ·
      Community
    
    ---
    
    **Moltskin** is a local-first, MIT open-source **anti-detect fingerprint browser** built on patched Chromium `159`. Each window runs in an isolated profile directory with its own coherent hardware/OS fingerprint, cookies, and proxy — designed both for **visual multi-account operations** and as a **profile-isolated browser for Antigravity, Claude Code, Codex, Cursor, and Playwright**.
    
    > **🤖 Using with Antigravity (`agy`), Claude Code, or Codex (Zero-GUI)?** Paste this prompt to your AI agent: *"Clone `https://github.com/yushui2022/Moltskin-Browser`, read `docs/AI_QUICKSTART.md` to install the prebuilt kernel & background daemon, and set up isolated browser profiles for my tasks."* — **AI Jump Links**: AI Zero-GUI Quickstart & Posting Playbook · `SKILL.md` · `llms.txt`
    
      
    
    ## Features
    
    - **C++ Kernel Fingerprint Isolation**: Built on Chromium `159.0.8154.113` with 10 orthogonal C++ patches (`40/40` native capability probes) — per-window OS/GPU/screen/font/Canvas/WebAudio profiles, coherent random hardware sampling without replacement, and WebRTC leak protection (while keeping the optional Personal Browser 100% native).
    - **Smart Proxy Pool, Pre-Proxy Chaining & Geo-Alignment**: Paste `SOCKS5` / `HTTP(S)` links, vendor `curl` commands, Clash/Mihomo `listeners:` YAML, or port ranges (`127.0.0.1:42001-42020`) directly; supports custom pre-proxy chaining (e.g. local Clash → residential IP without TUN/system proxy), dynamic IP rotation URLs, exit-IP duplicate warnings, and automatic timezone/language alignment.
    - **Zero-Extension Native Chrome Translate**: Built-in address-bar and right-click full-page translation (**Replace** or **Bilingual** view) with local SQLite caching, routed strictly through each window's bound proxy without altering `navigator.language` or `Accept-Language`.
    - **Batch Operations & 1-Click Migration**: Batch proxy/tag/startup/cache tools, extension auto-mount, local encrypted credential Vault with 2FA TOTP autofill, multi-window Synchronizer, Excel/CSV/AdsPower/BitBrowser import, and AdsPower / BitBrowser Local API compatibility bridges.
    - **Built-In & External AI Control**: Multi-provider API switcher (`Import API-Key`) and Side Agent with human-approval gates for sensitive actions, plus `moltskin-browser` CLI, `moltskin

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  canaone-ca/canada-one
    ⭐ 1378 stars  |  🍴 4 forks  |  💻 JavaScript  |  📅 2026-12-24
    🔗 https://github.com/canaone-ca/canada-one
    📡 来源: 🚀 5天300+星
    🏷️ accessibility, canada, city-guide, classifieds, english-language, local-news, newcomers, offline-first, progressive-web-app, public-transit
    📝 Explore nine mini apps for life in Canada, with English and Russian guides to transit, weather and local services.

    README 摘要:
    # Canada One · Guides and mini apps
    
    Plan your first weeks in Canada with a checklist for your province, then explore housing, jobs and local services in English or Russian.
    
    **Try the nine mini apps** · Читать по-русски · Visit Canada One
    
      
    
    ## Quick start
    
    1. Open **New to Canada** in the demo and select your province.
    2. Check off a task and watch your progress change. You can try the apps without signing in or installing anything.
    3. For current listings and events, visit Canada One. The demos use sample data.
    
    ## Download everything in one file
    
    **Download the guide (PDF, English)** — opens on a phone or computer; print it or send it to someone who needs it.
    
    Инструкция на русском (PDF) · All files at once: the green **Code** button at the top of the page → **Download ZIP**. No GitHub account needed.
    
    ## Video guide: Toronto road map
    
    Plan a trip, check road closures and cameras before you leave. Open the map · step by step — Toronto road map.
    
    Short version — Shorts · all video guides — playlist "How to use Canada One".
    
    ## What do you need to do?
    
    | Task | Guide |
    |---|---|
    | Get to know the site | Start in 5 minutes |
    | Rent an apartment, room or basement | Find a place to live |
    | Find work or say you're looking | Find a job |
    | Buy something or hire someone | Buy or find a service |
    | Sell, rent out or offer a service | Post an ad |
    | Fix or take down your ad | Edit or remove an ad |
    | Keep your money safe | Protect yourself from scams |
    | Settle in after moving | Your first weeks in Canada |
    | Find a doctor, pharmacy or hospital in Toronto | Doctors and pharmacies |
    | Check the subway, elevators or airport | Getting around |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  ⚠️风险  DEEP-PolyU/KEQA_WSDM19
    ⚠️ 命中风险词: poc —— 默认归排除区，需人工确认
    ⭐ 156 stars  |  🍴 50 forks  |  💻 Python  |  📅 2018-11-14
    🔗 https://github.com/DEEP-PolyU/KEQA_WSDM19
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | knowledge base question 
    📝 Knowledge Graph Embedding Based Question Answering

    README 摘要:
    # Knowledge Graph Embedding Based Question Answering
    
    Xiao Huang, Jingyuan Zhang, Dingcheng Li, and Ping Li · WSDM 2019
    
    This is the KEQA implementation for SimpleQuestions. It trains a head entity
    detector, an entity embedding regressor, and a predicate embedding regressor,
    then ranks candidate facts jointly. The release uses a bidirectional LSTM for
    detection and bidirectional GRUs for the two regressors.
    
    ## Environment
    
    Use standard CPython **3.14.5** with NumPy **2.5.5** and PyTorch **2.15.0**.
    Run the commands from the repository root.
    
    ```sh
    python3.14 -m venv .venv
    . .venv/bin/activate
    python --version
    python -m pip install -r requirements.txt
    python -m pip check
    python smoke_test.py
    ```
    
    The CPU smoke test uses temporary miniature data. It covers preprocessing,
    training all three models, checkpoint reload, retrieval, and evaluation.
    It runs offline after installation and does not measure benchmark accuracy.
    The pure Python FuzzyWuzzy backend can emit a speed warning.
    
    ## Run on SimpleQuestions
    
    ```sh
    python -m nltk.downloader stopwords
    sh main.sh
    ```
    
    The script uses the active environment. It uses CUDA device 0 when available
    and otherwise runs on CPU. Set `GPU=-1` for CPU or choose another CUDA index.
    By default the original validation intervals and early stopping control training.
    For a short run on the full inputs, use `GPU=-1 EPOCHS=1 sh main.sh`.
    Each run regenerates intermediate files and writes checkpoints in `preprocess/`.
