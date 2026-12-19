📊 开源日报 — 2026-12-19
共发现 13 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  Ray-lea/Argus
    ⭐ 26448 stars  |  🍴 900 forks  |  💻 Rust  |  📅 2026-10-12
    🔗 https://github.com/Ray-lea/Argus
    📡 来源: trending-weekly
    🏷️ gpui, process-manager, rust, system-monitor, task-manager, windows, windows-11
    📝 现代 Windows 任务管理器 · A modern task manager for Windows, built with Rust and GPUI Kit.

    README 摘要:
    # Argus
    
    **快速、现代、信息丰富的 Windows 任务管理器**
    
      
      
      
      
      
      
      
      
      
      
      
      
      
      
    
    -0078D4)
    
      赞助商 · 成为赞助商
      
      
    
    特性 · 对比 · 下载 · 文档 · 交流与反馈
    
      
      
    
    Argus 采用 Rust 直接调用 Windows 原生接口，基于 GPUI Kit 原生组件构建界面，图表曲线随屏幕刷新率连续流动。项目名称取自希腊神话中的百眼巨人阿尔戈斯（Argus Panoptes）。
    
    ## ⚡ 与系统任务管理器对比
    
    | | Argus | 系统任务管理器 |
    | --- | --- | --- |
    | 页面切换与排序 | 28–52 ms | 127–871 ms |
    | 冷启动 | 739 ms | 2970 ms |
    | 资源占用的历史 | 默认保留 30 天，可回看任一时刻最忙的进程 | 性能页曲线显示最近 60 秒 |
    | 硬件读数 | CPU 温度（需开启内核传感器）与功耗、磁盘健康与 SMART 属性 | 不显示 CPU 温度与磁盘健康 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  anthropics/rattle
    ⭐ 11830 stars  |  🍴 658 forks  |  💻 Rust  |  📅 2026-12-17
    🔗 https://github.com/anthropics/rattle
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    # Rattle
    
    Research preview. Not maintained and not accepting contributions.
    
    > [!WARNING]
    > Rattle is not security audited, so it should not be used for deployment or verification of untrusted or malicious code.
    
    Rattle is a Rust-like, dependently-typed language with the following goals:
    
    - **Correctness**: Rattle enables end-to-end verification of general-purpose programs, all the way down to their executable's bytes running on the target processor. It includes memory safety by default but scales up to functional correctness proofs of large systems, and it clearly states its assumptions on its environment.
    - **Fast compilation**: Rattle aims for 10x faster debug builds than Rust and fast incremental builds, with less than 100ms from an edit to a binary in incremental mode.
    - **Fast binaries**: Rattle is as expressive as Rust and is suitable for low-level systems programming, from OS kernels and drivers to language runtimes to distributed systems. It has a fully verified, self-hosted O3 backend that is competitive with LLVM O3.
    
    We built Rattle to enable the development of high-performance, general-purpose programs with strong correctness guarantees and a relatively small trusted codebase. Our design of Rattle is intended to scale to large codebases and with increasing model intelligence, where smarter models can assist with mechanizing the proofs for increasingly complex implementations. We believe formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code.
    
    This repository contains several major artifacts:
    
    | Folder | Contents |
    |---|---|
    | `rattle/` | The Rattle language: its compiler, program logic, standard library and examples |
    | `antt/` | AnTT, the dependent type theory and proof assistant in which contracts and proofs are written |
    | `x86-model/` | A formal model of x86 processors and Linux processes, in both Lean and AnTT |
    
    ## Overview
    
    Rattle functions are annotated with `requires` and `ensures` contracts, which are expressed in AnTT. For example, this accessor of a `Vec` has no bounds check, since each caller proves that the index is in bounds.
    
    ```rattle
    #[total]
    pub fn at(&self, index: usize) -> &T
        requires { index < length self.now }
        ensures { specs.IsAt self.now index result.now }
    {
        unsafe { &*self.buffer.as_ptr().add(index) }
    }
    ```
    
    Rattle has fully defined formal semantics on its MIR, the compiler's intermediate representation, and a function'

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  fastrepl/anarlog
    ⭐ 10675 stars  |  🍴 889 forks  |  💻 Rust  |  📅 2024-12-09
    🔗 https://github.com/fastrepl/anarlog
    📡 来源: trending-daily
    🏷️ ai-notetaker, byok, gpui, local-first, mcp, meeting-notes, notetaking, open-source, privacy, rust
    📝 Open-source, local-first AI notepad for private meetings. Bot-free, local SQLite, BYOK & native Rust/GPUI alternative to Granola.

    README 摘要:
    anarlog
    
    The local-first, open-source AI notepad for meetings.
    
        Website
        &nbsp;•&nbsp;
        Download
        &nbsp;•&nbsp;
        Docs
        &nbsp;•&nbsp;
        EU &amp; GDPR
        &nbsp;•&nbsp;
        Security
        &nbsp;•&nbsp;
        Discord
        &nbsp;•&nbsp;
        r/anarlog
        &nbsp;•&nbsp;
        @anarlogapp
      
    
        
        
        
        
      
    
    anarlog is an open-source alternative to Granola. It takes notes in your meetings without sending a bot to join the call: it listens to your device audio, can transcribe on your machine, and keeps your notes in a local SQLite database.
    
    On macOS 15 or later:
    
    ```bash
    brew install --cask anarlog
    ```
    
    Windows and Linux builds (beta) and the macOS DMG are on anarlog.so/download. Every option is under Install.
    
    ## Install
    
    | Platform                                     | How to install                                                                                                                       | Status |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  Leonxlnx/cinetic
    ⭐ 4257 stars  |  🍴 287 forks  |  💻 TypeScript  |  📅 2026-09-28
    🔗 https://github.com/Leonxlnx/cinetic
    📡 来源: trending-daily
    🏷️ agent-skills, claude-code, claude-skills, launch-video, motion-design, remotion
    📝 Cinematic launch films and motion design from code, directed by your coding agent.

    README 摘要:
    Watch with sound · 60 seconds · 1080p60 ·
      Captions ·
      Credits
    
    **Cinetic v3** is a motion design skill for coding agents. Give your agent a brief for a launch, a feature demo, a product update or an explainer. Cinetic Studio helps it write the script, animate the artwork, cut to music and check the export. You get the film **and the code to change it**.
    
    This one-minute showcase was made with Studio. The clips are examples of films you can make.
    
      Install Studio ·
      Try the edit ·
      Study the cut ·
      Field guide
    
    ## Install Studio
    
    Choose one installation method. For the standalone skill, run this in your terminal.
    
    ```sh
    npx skills add Leonxlnx/cinetic --skill cinetic-studio
    ```
    
    Or copy `skills/cinetic-studio` into your agent’s skills directory. The v3 download contains the same folder as a ZIP and a `.skill` file. Pick one. Keep the folder name and contents intact.
    
    ### Codex and Claude Code plugins
    
    Both plugins include Studio and the Cinetic 2 Remotion kit. For new films, ask your agent to use Cinetic Studio. Existing projects can continue using `cinetic`.
    
    **Codex CLI** · Run these commands in your terminal.
    
    ```sh
    codex plugin marketplace add Leonxlnx/cinetic
    codex plugin add cinetic@cinetic
    ```
    
    **Claude Code** · Run these commands one at a time inside Claude Code.
    
    ```text
    /plugin marketplace add Leonxlnx/cinetic
    /plugin install cinetic@cinetic
    ```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  unitycatalog/unitycatalog
    ⭐ 4097 stars  |  🍴 761 forks  |  💻 Java  |  📅 2024-06-13
    🔗 https://github.com/unitycatalog/unitycatalog
    📡 来源: trending-daily
    🏷️ apache-iceberg, apache-spark, catalog-managed-tables, delta-lake, iceberg-rest-catalog, unity-catalog
    📝 Open, Multi-modal Catalog for Data & AI

    README 摘要:
    # Unity Catalog: Open, Multimodal Catalog for Data, AI & Context
    
    Unity Catalog is the industry’s only universal governance and ontology platform for data, AI, and agents.
    
    - **Unified catalog** for data and AI - Govern, audit and secure tabular data, unstructured assets, agents, MCPs and AI assets with a single interface.
    - **Unity Ontology (prototype, coming in 1.0)** - An open, governed context layer for AI agents and people—combining curated business definitions (Pages), synced external knowledge (Snippets), Domains, RDF/OWL interchange, and a built-in MCP endpoint.
    - **Open source API and implementation** - OpenAPI spec and OSS implementation (Apache 2.0 license). It is also compatible with Apache Hive's metastore API and Apache Iceberg's REST catalog API. Unity Catalog is currently a sandbox project with LF AI and Data Foundation (part of the Linux Foundation).
    - **Multimodal interface supports any format, engine, and asset**
      - Multi-format support: It is extensible and supports Delta Lake, Apache Iceberg and Apache Hudi via UniForm, Apache Parquet, JSON, CSV, and many others.
      - Multi-engine support: With its open APIs, data cataloged in Unity can be read by many leading compute engines.
      - Multimodal: It supports all your data and AI assets, including tables, files, functions, AI models.
    
    The current roadmap is available at Unity Catalog Roadmap.
    
    ### Vibrant ecosystem
    
    This is a community effort. Unity Catalog is supported by
    
    - Amazon Web Services
    - Confluent
    - Daft (Eventual)
    - dbt Labs
    - DuckDB
    - Fivetran
    - Google Cloud
    - Granica
    - Immuta
    - Informatica
    - Kuzu
    - LanceDB
    - LangChain
    - LlamaIndex
    - Microsoft Azure
    - NVIDIA
    - Onehouse
    - PuppyGraph
    - RisingWave
    - Salesforce
    - Starburst
    - StarRocks (CelerData)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  NVIDIA/physicsnemo
    ⭐ 3870 stars  |  🍴 894 forks  |  💻 Python  |  📅 2023-01-26
    🔗 https://github.com/NVIDIA/physicsnemo
    📡 来源: trending-daily
    🏷️ cfd, deep-learning, machine-learning, nvidia-gpu, nvidia-warp, pde, physics, physics-ai, pytorch, scientific-machine-learning
    📝 PhysicsNeMo is an open-source framework for researching, implementing, training, and deploying state-of-the-art Physics-AI models

    README 摘要:
    NVIDIA PhysicsNeMo
    
      Build, train, and scale physics AI models with PyTorch.
    
      
      
      
      
      
      
    
      Documentation ·
      Examples ·
      Models ·
      Blog ·
      Discussions ·
      Contributing
    
    NVIDIA PhysicsNeMo is an open-source PyTorch framework for physics machine learning
    (physics ML), scientific machine learning (SciML), and AI for science and engineering.
    It provides reusable library components and end-to-end training recipes.
    
    ```bash
    pip install "nvidia-physicsnemo[cu13]"
    ```
    
    For CUDA 12, a basic install, optional features, or source setup, refer to
    installation options.
    
    ## PhysicsNeMo in Action
    
      
        Aerodynamics
        Weather Forecasting
      
      
        
        
      
      

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  jonathanmuller/NoModem
    ⭐ 2902 stars  |  🍴 273 forks  |  💻 C  |  📅 2026-12-17
    🔗 https://github.com/jonathanmuller/NoModem
    📡 来源: 🚀 5天300+星
    📝 LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi radio becomes a software-defined LTE phone with a SoftSIM, real IP, UDP and TCP sockets. Includes a receive-only cell scanner.

    README 摘要:
    # NoModem: LTE on a $5 ESP32-S3
    
    **No modem chip. No SIM card. A real mobile network and real data.**
    
    &nbsp;&nbsp;&nbsp;
    
    Any ESP32-S3 should do. Left: a plain dev kit (photo: Espressif). Right: our own board, built around an
    ESP32-S3-WROOM-1U;its extra parts only helped debugging. Tried another board? Tell us.
    
    ## In one minute
    
    An ESP32-S3 normally does Wi-Fi and Bluetooth. This project turns its radio into a **4G LTE phone**:
    
    1. **The radio:** the S3's Wi-Fi radio is used as a software-defined radio (SDR), based on
       esp-sdr: it reads the **raw I/Q samples** (the radio wave itself, as
       numbers) and, added by this project, plays computed I/Q samples out of the transmitter.
    2. **The phone stack:** LTE signal processing and protocols written for the S3, using parts of
       srsRAN, the open-source LTE software.
    3. **The SIM:** a **SoftSIM**, a profile file instead of a SIM card, run with
       onomondo-uicc.
    4. **The result:** a normal ESP-IDF network interface. The board signs in to the mobile network, gets an IP
       address and you use plain UDP and TCP sockets, like on Wi-Fi.
    
    ### All you need: an ESP32-S3 and a SoftSIM
    
    The chip itself does everything, so no special board is needed (a dev kit with a USB port is the easiest).
    A SoftSIM is a SIM profile as a file, for example from Monogoto (the
    one we test with) or Onomondo. No modem, no SIM card, no extra hardware.
    The board alone already runs the **cell scanner**, which only listens. Connecting transmits on licensed
    frequencies: test lab only (see below).
    
    ```
    lte> scan 1
       MHz   band  PCI  type  width   ports  signal (dB, relative)  SNR (dB)  details
      2140.0    1   37  FDD   10 MHz      2                  -47.8       9.6  PLMN 001/01 TAC 4321 cell 26113
      2145.0    1  211  FDD   10 MHz      2                  -55.2       4.1  no SIB1 (weak?)
    crystal: 9617 ppb (cell at 2140.0 MHz, PCI 37), stored
    ```
    The cell scanner (example values).
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  openqodex/openqodex
    ⭐ 1659 stars  |  🍴 110 forks  |  💻 TypeScript  |  📅 2026-10-02
    🔗 https://github.com/openqodex/openqodex
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | open source ChatGPT alte
    🏷️ agent-skills, ai-code-review, claude-code, claude-code-plugin, cline, code-graph, code-review, coderabbit-alternative, codex, coding-agents
    📝 Open source AI code review (Apache 2.0), an alternative to CodeRabbit and Greptile. Choose your review model or use your ChatGPT subscription through Codex before pushing to GitHub, GitLab, Bitbucket or any Git host. Also reviews pull requests in GitHub Actions.

    README 摘要:
    # OpenQodex
    
    OpenQodex is open source AI code review, an alternative to CodeRabbit and Greptile under Apache 2.0. Choose your review model or use your existing ChatGPT subscription through Codex, or Claude Code. A separate reviewer checks every change your agent writes, before you push to GitHub, GitLab, Bitbucket or any other Git host. It also reviews pull requests in your own CI, through the GitHub Action. `~/.openqodex/bin/openqodex review '#42'` reviews one from your laptop. It has no server of its own. It runs on your machine, your CI runners or your own server. A code graph gives your agent a map of your codebase. Works in Claude Code, Codex, Cursor, Cline and Goose.
    
    ## Install
    
    ```
    npx openqodex init
    ```
    
    `init` sets up this repository and asks once to write its files. It writes the team reviewer list at medium effort and runs the first review. Run `npx openqodex init` in any other repository to add it there. In your terminal, run `~/.openqodex/bin/openqodex review`. An `npx` install puts no `openqodex` on your `PATH`.
    
    For agents, the same install with no question:
    
    ```
    npx -y openqodex@latest init --yes --agent 
    ```
    
    `` is `claude-code`, `codex`, `cursor`, `cline` or `goose`. In its default sandbox, Codex gives commands no network, so run this line in your own terminal. The quickstart has a prompt to paste into your agent. AI agents: read the agent guide.
    
      
      
    
    A review of the demo repository with openqodex 0.22.0, on 2026-11-21. The reviewer was Claude Code 2.1.330 with claude-opus-5-5.
    
    Website · Docs · FAQ · Pricing · Benchmark · Changelog · Discussions
    
    Looking for a hosted version? Get the pricing here, or sign up for Qodex.
    
    ## What you get: a review before every push
    
    - `openqodex review` reviews your change in one command. Your change is the commits you have not pushed plus everything uncommitted.
    - It runs the scanners that fit the files you changed, and keeps their findings on the lines you changed. A scanner is a program that checks code without a model, such as gitleaks or semgrep.
    - Every supported lockfile in the repository is checked against osv.dev at every review and scan of a change. Advisories outside the changed lines are shown, never counted.
    - Fresh reviewers check the change: separate Claude Code or Codex processes on your own login, with no memory of your session. A model on your own API key, or Antigravity on macOS, can review too (reviewer options).
    - A script checks every line a reviewer quotes as evidence aga

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  51bodila/101-percent-of-astra-6.3
    ⭐ 1078 stars  |  🍴 40 forks  |  💻 PowerShell  |  📅 2026-12-17
    🔗 https://github.com/51bodila/101-percent-of-astra-6.3
    📡 来源: 🚀 5天300+星
    📝 unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engineers recommend. full AGENTS.md, one install

    README 摘要:
    **🚀&nbsp;Install** &nbsp;·&nbsp;
    **🧭&nbsp;Pick a skill** &nbsp;·&nbsp;
    **🧰&nbsp;The 16 skills** &nbsp;·&nbsp;
    **📜&nbsp;Rules** &nbsp;·&nbsp;
    **🔍&nbsp;Sources** &nbsp;·&nbsp;
    **🧹&nbsp;Uninstall**
    
    ⭐ If this helps you, star the repo so others can find it, and follow @0xCodila for more Codex setups.
    
    ---
    
    ## ⚡ What is this?
    
    GPT-6.3 Astra, set up the way OpenAI's own docs and engineers recommend: **16 Agent Skills, one block of AGENTS.md rules and one Codex profile**, in one install.
    
    - 🧰 **16 skills that stay out of the way.** On a small task Codex opens none of them. On big work, AGENTS.md points Codex to the matching skill: a UI, motion, a big refactor, a PR review, a security check, a big new build, or a split across subagents when you ask for one. Codex doesn't list or open the other 9 until you call them by name. Trim old prompts, brief a task, plan a big build, run a long task in Persistent mode, push one number overnight, pick the effort, check the result, stop repeat mistakes, keep a project wiki, split work across agents, build a UI, check motion, refactor safely, review with your own rules, test your rules and skills, and find security holes.
    - 📜 **10 short rules for AGENTS.md**, added as one marked block. Short on purpose, because Codex reads AGENTS.md on every request. Your own lines stay.
    - 🧩 **A Codex profile**: `codex -p astra` runs `gpt-6.3-astra` at medium effort, which OpenAI's launch page says "achieves the highest scores and the lowest cost per task across key benchmarks". Your `config.toml` is never touched.
    - 🔍 **Every rule has a source** in SOURCES.md, with a link. The few rules that are our own are marked OURS there.
    - 🧪 **Tested** on Ubuntu and Windows on every push, and on macOS 15 (Intel) by hand. Running the installer twice changes nothing, and the uninstaller removes what it added.
    
    > [!TIP]
    > **Fastest way in:** paste the prompt from Install into Codex. It reads the installer before it runs it, then shows you what changed.
    
    ---
    
    ## 🧭 Pick a skill
    
    | You want to… | Type this in Codex |
    | --- | --- |
    | Clean up an AGENTS.md or prompts written for older models | `$astra-tune-instructions` |
    | Turn a rough request into a clear brief before a real task | `$astra-task-brief fix the failing login test` |
    | Build something new or big without a mess | `$astra-spec-first` |
    | Run a long, hard task that checks its own progress | `$astra-persistent-mode` |
    | Leave Codex working overnight to push one number: speed, size or a score | `$astr

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  stefaniaeth2/uncensored-ai-photo-video-generator
    ⭐ 960 stars  |  🍴 1 forks  |  💻 None  |  📅 2026-12-18
    🔗 https://github.com/stefaniaeth2/uncensored-ai-photo-video-generator
    📡 来源: 🚀 5天300+星
    🏷️ adult-api, ai-image-generator-free, chatbot, chatbot-development, chatbots, nudity, uncensored-ai-image-video-generator
    📝 Best AI For Generating Images And Videos For Free. Realistic results, fast generation, and millions already using it daily here: https://aicompaniondesk.com

    README 摘要:
    # Check about for full reviews >

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#11  MURAD135/AgeBloom
    ⭐ 956 stars  |  🍴 0 forks  |  💻 HTML  |  📅 2026-12-15
    🔗 https://github.com/MURAD135/AgeBloom
    📡 来源: 🚀 5天300+星
    📝 A multilingual age calculator with a live counter, birthday countdown and four calendars. Runs locally in your browser.

    README 摘要:
    # AgeBloom · عُمري
    
    A browser-based age calculator by **Murad Adnan Khayoon · مراد عدنان خيون**.
    
    ## التشغيل بالعربية
    
    نزّل المشروع من **Code → Download ZIP** وفك الضغط، ثم افتح ملف **index.html** في متصفح حديث يدعم JavaScript. قد لا يعمل التطبيق في معاينة الملفات على الهاتف.
    
    أدخل تاريخ الميلاد الميلادي والوقت إن كان معلومًا، أو اختر «جرّب مثالًا». تظهر النتيجة تلقائيًا وينقلك زر الحساب إليها. يمكنك تبديل اللغة من أعلى الصفحة ومقارنة تاريخ الميلاد واليوم وعيد الميلاد القادم بأربعة تقويمات.
    
    يُفترض منتصف الليل عند ترك الوقت فارغًا. يعتمد الحساب على توقيت الجهاز، وقد يختلف تقويم أم القرى عن الرؤية المحلية. يعمل الملف محليًا ولا يرسل تاريخ الميلاد أو يخزّنه.
    
    ## Run locally
    
    Download and extract the ZIP, then open index.html in a modern browser with JavaScript enabled. No build, account or runtime dependencies are required. File previews may disable scripts.
    
    - Arabic, Sorani Kurdish, English, Turkish and French.
    - Calendar age, live elapsed seconds, birthday countdown, thousand-day milestones and age on a chosen date.
    - Gregorian, Umm al-Qura, Chinese and Solar Hijri date displays using browser calendar data. Availability and historical conversions depend on the browser.
    
    Age and birthdays use local Gregorian dates. Short months clamp to their last day. February 29 birthdays fall on February 28 in ordinary years. The time defaults to local midnight. Elapsed days are complete 24-hour periods, so they can differ from calendar days across daylight saving changes. The standalone app does not persist or transmit birth dates.
    
    ## Browser tests
    
    With Python and a virtual environment, run the following from the project directory.
    
    ```sh
    python -m pip install playwright
    python -m playwright install chromium
    python test_agebloom.py
    ```
    
    The checks cover language switching, layout, scrolling, date arithmetic, calendar conversions, invalid input, live updates, reset and unexpected network requests.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#12  TiElixir/blender-anything
    ⭐ 924 stars  |  🍴 71 forks  |  💻 Python  |  📅 2026-12-16
    🔗 https://github.com/TiElixir/blender-anything
    📡 来源: 🚀 5天300+星
    🏷️ 3d-reconstruction, agent-skills, blender, camera-tracking, claude-code, python
    📝 Film a place on your phone, get it back in Blender at real size. An agent skill that measures first and labels its guesses.

    README 摘要:
    Join the Discord
    
      
      
      
      
      
    
      Quick start ·
      What to give it ·
      How it works ·
      Accuracy ·
      Docs
    
    **Give your coding agent a video of a real place. It works out where the camera was, measures the scene, rebuilds it in Blender, matches the light, and tells you what it measured and what it guessed.**
    
      
      Four views of the same moment: the phone video, the Blender scene rebuilt from it, its wireframe, and the model in Workbench.It is ordinary geometry that you can select, edit and light again. This room was made with Claude Opus 5.5 at xhigh effort.
    
    ## What you get
    
    | | |
    |---|---|
    | **A solved camera** | The phone's position for each marked frame, worked out together with the walls, ground, roofs and objects. |
    | **Real sizes** | Everything in metres, scaled from floor tiles, bricks or one known door height. |
    | **Matched light** | The phone's changing exposure and lens glow are fitted, then colours are corrected against the footage. |
    | **The same shot** | A camera in the scene follows your phone's path. |
    | **The evidence** | Every object is listed as measured, estimated or guessed, with an error in centimetres where there is one. |
    
    It is an agent skill plus ordinary Python scripts, and the scripts run on your computer. Your agent does see the frames it looks at, so its provider's privacy terms apply to them.
    
    ## Quick start
    
    You need Blender 5, ffmpeg and Python 3.10 or newer.
    
    **1. Install the plugin** in Claude Code:
    
    ```
    /plugin marketplace add TiElixir/blender-anything
    /plugin install blender-anything@blender-anything

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#13  shaikhussam/LGBTQ-NSFWAI-Generation-PC
    ⭐ 73 stars  |  🍴 0 forks  |  💻 None  |  📅 2026-12-16
    🔗 https://github.com/shaikhussam/LGBTQ-NSFWAI-Generation-PC
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ erotic, femboy, gay, gay-adult-scenes, gay-pride, gaybot, gaytalk, humansexuality, lgbt, lgbtq
    📝 LGBT NSFW AI is an AI-powered image generation tool designed to create LGBTQ+-themed artwork and adult-oriented illustrations from text prompts. It allows users to customize characters, styles, and visual details to generate unique AI artwork.

    README 摘要:
    # 🌈 Gay NSFW AI
    
      Explore Your Imagination. Create Without Limits.
      
      An AI-powered creative space for generating adult-themed artwork featuring male characters and LGBTQ+ inspired aesthetics.
    
    ## 📥 DOWNLOAD
    
      Get the Latest Available Version
      
      Find the latest release, review the included files, and follow the installation instructions.
      
      
        
      
      
      Check the release details before downloading.
    
    ---
    
    ## 🎨 A Creative AI Experience
    
    **Gay NSFW AI** is a creative AI project focused on generating adult-oriented artwork with gay themes, male characters, and diverse visual concepts.
    
    The project brings together AI-assisted image creation and customizable creative direction, offering a space to explore different artistic ideas and visual styles.
    
    ## 🖼️ Explore Different Creative Directions
    
    The generator can be organized around several creative categories, depending on the models and options included in the actual release:
    
    - 🌈 **LGBTQ+ Inspired Art** — Explore themes centered around identity and representation.
    - 👨 **Character Concepts** — Develop original male character ideas.
    - 🎭 **Artistic Styles** — Experiment with different visual aesthetics.
    - ✍️ **Prompt-Based Creation** — Describe an idea using text prompts.
    - 🔞 **Adult-Oriented Artwork** — Create content intended for consenting adults and featuring fictional adult characters.
    
    ## ⚙️ How the Creative Process Works
    
    The general workflow is simple:
    
