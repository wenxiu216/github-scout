📊 开源日报 — 2026-12-22
共发现 10 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  anomalyco/rune
    ⭐ 13708 stars  |  🍴 614 forks  |  💻 Rust  |  📅 2026-10-22
    🔗 https://github.com/anomalyco/rune
    📡 来源: trending-daily
    📝 Rune: Native UI framework

    README 摘要:
    # Rune
    
    A native GPU-rendered Rust UI framework for macOS, Windows, Linux, iOS, Android and the web, with its own renderer, text, layout and springs.
    
    Every app can run headless, so an agent can render to PNG, dump the element tree and drive it with scripted input.
    
      
        
      
    
      
    
      
      
    
      
      
    
    ```rust
    fn view(s: &State, _: &mut Cx) -> El {
        let t = tok::theme(true);
        let label = text(if s.on { "Lights on" } else { "Lights off" })
            .font(type_::TITLE).color(t.text);
        let knob = el().key("knob").size(18.0, 18.0).radius(9.0).fill(t.knob)
            .absolute(if s.on { 18.0 } else { 2.0 }, 2.0);
        let switch = el().key("switch").role("switch").label("Lights").checked(s.on)
            .focusable(true).size(38.0, 22.0).radius(11.0)
            .fill(if s.on { tok::accent(0, true) } else { t.control_off })
            .motion(motion::SNAPPY)
            .on_press(|s: &mut State| s.on = !s.on)
            .child(knob);
        col().w_full().h_full().center().gap(16.0).fill(t.bg).child(label).child(switch)
    }
    ```
    
    ## Use it with your agent
    
    Give your coding agent this repo. Have it start from `examples/hello`, the examples index, and `crates/rune/README.md`, then check its own work headlessly by rendering PNGs and inspecting the element tree.
    
    > Build me a  with Rune (github.com/anomalyco/rune). Start from examples/hello and check your work headlessly.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  MengTo/Skills
    ⭐ 12705 stars  |  🍴 1368 forks  |  💻 HTML  |  📅 2026-02-03
    🔗 https://github.com/MengTo/Skills
    📡 来源: trending-daily
    📝 Agent skills for designers and builders using Codex, Claude, Cursor, and other AI coding agents. At DesignCode, I teach courses on using AI tools to build apps and games.

    README 摘要:
    # Agent Skills
    
    These are the skills I open sourced from my landing pages, games and films. Give a linked `SKILL.md` to Codex, Claude Code or Cursor with the page or scene you want to build.
    
    At DesignCode, I teach courses on using AI tools to build apps and games.
    
    ## Skills from the cover
    
    | Try the page | How I made it | Open-source skills |
    | --- | --- | --- |
    | Exuvia | I used GPT-6.2 Astra on Extra High to code a 3D robot that follows the cursor and scans the interface. Rain collects on the glass buttons and drips off. | Project Scan UI · Rain on Controls |
    | Folvra | I designed the ledger with Seedream 5.0 Pro, then used Seedream 5.5 for transparent PNG layers. The layers let me animate the drawings and reveal their ink on hover. | Animate Ink Landscapes · Reveal Ink on Hover |
    | Saltmere | A coastal field station with 3D instruments, a crane that dissolves into particles and interactive terrain maps. I had a working prototype in 30 minutes. The finished page took about 20 hours of agent time over four days. | Hover Particle Dissolve · Interactive Topography |
    | Cloud Pass | I built an endless Three.js motorcycle ride over a few days. Short stretches of road repeat while the distant hills move slowly. A scroll-controlled fisheye widens the view around the rider. | Endless Riding Parallax · Scroll Fisheye Dolly Zoom |
    
    ## Rain Hollow
    
    I built *Rain Hollow*, an old-school Diablo-inspired game with procedural dungeons, using Astra 6.3. I used Muse Video 2 to study how the bosses move, then rebuilt the attacks in Three.js.
    
    1. Game Bosses — Give the Keywarden a chain you can dodge, block or stop with a gate. Build four fights with different ways to win.
    2. Video to Animations — Turn a five-second clip into a playable throw. Keep the grip on the chain and stagger the Rogue’s seven knives.
    3. Procedural Dungeons — Generate five kinds of floors and test every path, including the second bridge across a flooded cave.
    
    How I built Rain Hollow · Install all three and replay the fight
    
    ## Room 07 · Five Three.js skills
    
    Explore Room 07 or install all five skills together. Each skill includes a scene from the room and a working code example.
    
    1. Build a cyberpunk room — Light the desk with a warm lamp and the cool glow of a passing train.
    2. Build readable 3D books — Pick up a book and turn its pages without stretching the print.
    3. Inspect a game cartridge — Lift a cartridge from the shelf, rotate it 360° and put it back in its slot.
    4. Model retro consoles — R

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  NVIDIA/garak
    ⭐ 12111 stars  |  🍴 1846 forks  |  💻 Python  |  📅 2023-05-10
    🔗 https://github.com/NVIDIA/garak
    📡 来源: trending-daily
    🏷️ ai, llm-evaluation, llm-security, security-scanners, vulnerability-assessment
    📝 the LLM vulnerability scanner

    README 摘要:
    # garak, LLM vulnerability scanner
    
    *Generative AI Red-teaming & Assessment Kit*
    
    `garak` checks if an LLM-backed application can be made to fail in a way we don't want. It has more than 190 probes and growing, covering hallucination, data leakage, prompt injection, misinformation, toxicity generation, jailbreaks, and many other weaknesses. If you know `nmap` or `msf` / Metasploit Framework, garak does somewhat similar things.
    
    `garak` works with anything from a bare model to a full application with guardrails and tools around it. It combines static, dynamic, and adaptive probes.
    
    `garak`'s a free tool. We love developing it and are always interested in adding functionality to support applications. 
    
    ## Get started
    ### > User guide: reference.garak.ai
    ### > Discord: discord.gg/uVch4puUCs
    ### > Project links & home: garak.ai
    ### > Twitter: @garak_llm
    ### > DEF CON talk: slides
    
    ## How garak works
    
    `garak` is built from a few kinds of plugins:
    * generators connect `garak` to the system you're testing
    * probes send prompts designed to make it fail
    * detectors check each response for the failure a probe is looking for
    * buffs change prompts before they're sent, for example by encoding, paraphrasing or translating them
    * harnesses run probes and detectors together, and evaluators score the results
    
    ## LLM support
    
    currently supports:
    * **local models:** Hugging Face, Ollama, gguf via llama.cpp
    * **model APIs:** OpenAI and OpenAI-compatible APIs, Anthropic, Azure OpenAI, AWS Bedrock, Cohere, Groq, Mistral, NVIDIA NIM, IBM watsonx, Replicate
    * **frameworks:** LiteLLM, LangChain, NeMo Guardrails, Rasa, `llm`
    * **agents and apps:** REST and WebSocket endpoints, LangChain Serve, Python functions
    
    ## Install:
    
    `garak` is a command-line tool. It runs on Linux, macOS and Windows.
    
    ### Standard install with `pip`
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  deepseek-ai/3FS
    ⭐ 11806 stars  |  🍴 1273 forks  |  💻 C++  |  📅 2025-02-27
    🔗 https://github.com/deepseek-ai/3FS
    📡 来源: trending-daily
    🏷️ ai-infra, distributed-file-system, erasure-coding, kvcache, rdma
    📝  A high-performance distributed file system designed to address the challenges of AI training and inference workloads. 

    README 摘要:
    # Fire-Flyer File System (3FS)
    
    > [!NOTE]
    > Compared with `main`, this `vnext` branch adds **erasure coding (EC)** support and a dedicated **KVCache client**. Whereas KVCache was previously stored as regular files, the new client accesses the storage service directly via its chunk API.
    
    The Fire-Flyer File System (3FS) is a high-performance distributed file system designed to address the challenges of AI training and inference workloads. It leverages modern SSDs and RDMA networks to provide a shared storage layer that simplifies development of distributed applications. Key features and benefits of 3FS include:
    
    - Performance and Usability
      - **Disaggregated Architecture**: Combines the throughput of thousands of SSDs and the network bandwidth of hundreds of storage nodes, enabling applications to access storage resources in a locality-oblivious manner.
      - **Strong Consistency**: Implements Chain Replication with Apportioned Queries (CRAQ) for strong consistency, making application code simple and easy to reason about.
      - **File Interfaces**: Develops stateless metadata services backed by a transactional key-value store (e.g., FoundationDB). The file interface is well known and used everywhere. There is no need to learn a new storage API.
      - **High-Performance I/O Interfaces**: Provides FUSE and USRBIO (user-space ring-based I/O) interfaces, as well as native filesystem and blob clients for applications that need direct access without a FUSE mount.
    
    - Diverse Workloads
      - **Data Preparation**: Organizes outputs of data analytics pipelines into hierarchical directory structures and manages a large volume of intermediate outputs efficiently.
      - **Dataloaders**: Eliminates the need for prefetching or shuffling datasets by enabling random access to training samples across compute nodes.
      - **Checkpointing**: Supports high-throughput parallel checkpointing for large-scale training.
      - **KVCache for Inference**: Provides a cost-effective alternative to DRAM-based caching, offering high throughput and significantly larger capacity.
    
      
    
    ## Documentation
    
    * 3FS Paper (PDF)
    * Native Filesystem Client
    * Python USRBIO and FUSE I/O Bindings
    * KVCache Client SDK
    * Blob KV Client
    * Chunk Engine
    * WebUI
    * Trash CLI and hf3fs_cli Utilities
    * Data Placement
    * Running 3FS Containers
    
    Additional component documentation can be found under `src/`.
    
    ## Performance
    
    ### 1. Cluster-scale bandwidth
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  HuskerMinion/techo5
    ⭐ 1834 stars  |  🍴 229 forks  |  💻 Go  |  📅 2026-09-14
    🔗 https://github.com/HuskerMinion/techo5
    📡 来源: trending-daily
    🏷️ alexa-alternative, alpine-linux, checkers, cronos, echo-show, echo-show-5, esphome, firmware, home-assistant, linux
    📝 Open firmware for the Echo Show 5, 1st and 2nd gen: Alpine Linux instead of Android, no Alexa. A local Home Assistant voice satellite with its own touch screen, on-device wake word, SSH and A/B over-the-air updates.

    README 摘要:
    Your Echo, rebuilt. Linux inside, Home Assistant in charge, no Amazon cloud.
    
      
      
      
      
      
      
      
    
      What it does ·
      Devices ·
      Install ·
      What's new ·
      Screenshots ·
      Stock vs TECHO5 ·
      Credits
    
    ---
    
    **TECHO5** turns Amazon Echos and a few other smart displays into fast, private Home Assistant devices.
    It replaces Fire OS and Alexa with a small Alpine Linux system and one program that runs the whole
    device. Your voice goes to your own Home Assistant, not to Amazon.
    
    It started on the Echo Show 5, which is where the name comes from (Tech Echo 5). It now runs on Echo
    Shows, Dots, the Spot and more. See Supported devices.
    
    **No unlock needed:** TECHO5 Panel is an Android app
    with the same software inside, for the Meta Portal and Android tablets.
    
    It's a hobby project, not a product. Keep your backups and expect a few rough edges. :-)
    
      
    
    ## What it does
    
    - **A Home Assistant voice satellite.** Two wake words at once, each with its own assistant. Eleven
      words come with it, including Alexa, Okay Nabu and Hey Jarvis, or train your own. Say "stop" with no
      wake word to stop an alarm or the music. (Voice)
    - **No Amazon.** No Alexa, no Amazon account, no Amazon cloud. Voice and control keep working with the

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  RitOnchain/opentick
    ⭐ 1285 stars  |  🍴 183 forks  |  💻 HTML  |  📅 2026-12-19
    🔗 https://github.com/RitOnchain/opentick
    📡 来源: 🚀 5天300+星
    🏷️ anthropic, rattle, self-hosted, tradingview-alternative
    📝 Open-source TradingView alternative in one native binary, written in Anthropic's Rattle. 130 KB UI, ~8 MB RAM, 0 dependencies. No signup, no API keys.

    README 摘要:
    # ◢ OpenTick
    
    **A lightweight, self-hosted, open-source alternative to TradingView, written in Anthropic's Rattle.**
    
    The whole terminal UI is **130 KB**, 30 days of live data for 4 markets takes **about 8 MB of RAM**, and it has **0 dependencies**.
    8 timeframes · 8 indicators · 11 drawing tools · price alerts · bar replay · depth of market · paper trading.
    One native binary. No signup, no API keys.
    
    **▶ Live demo** · Run it natively · API · How it's built · **Follow the creator**
    
    ## OpenTick in numbers
    
    | | |
    |---|---|
    | Terminal UI, chart engine included | **130 KB**, one HTML file compiled into the binary |
    | Market data in memory | **about 8 MB** for 4 markets: 30 days of 1-minute candles plus 2 years of daily |
    | Runtime dependencies | **0**: no npm, no CDN, no framework, no database |
    | Install steps for users of the binary | **1**: copy one file and run it |
    | Docker image | **`FROM scratch`**: the binary and nothing else |
    | Rattle source | **about 3,600 lines** in 9 crates and their tests |
    | Live demo | runs in your browser tab with **no server at all** |
    
    ## Why OpenTick
    
    - **Tiny.** The whole terminal UI, chart engine included, is a single ~130 KB HTML file compiled into the binary. Live market state for four symbols is about 8 MB of RAM (30 days of one-minute candles plus two years of daily candles).
    - **No dependencies.** No npm, no CDN, no framework, no database. Rattle has no package manager, so the server uses only Rattle's own standard library.
    - **Fast.** On the author's own 32 GB x86-64 Linux machine, the Rattle build ran about 10× faster than Rust.
    - **Checked by a machine.** Rattle proves the code memory-safe down to the x86-64 executable, and the core domain types carry `requires` / `ensures` contracts checked by the AnTT proof assistant.
    - **Yours.** It runs on your machine. Your drawings and settings stay in your browser.
    
    ## Features
    
    | | |
    |---|---|
    | **Charts** | Candlesticks with volume, 8 timeframes (1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w), pan, zoom, pinch-zoom on touch, crosshair with OHLC readout, last-price, bid and ask tags |
    | **Indicators** | SMA, EMA, Bollinger Bands, VWAP (daily session), RSI, MACD (12, 26, 9), Stochastic, ATR, each with adjustable periods |
    | **Drawing tools** | Trend line, ray, extended line, horizontal line, vertical line, rectangle, Fibonacci retracement, long position, short position (risk:reward), measure, text note, magnet snapping to OHLC. Drawings are stored in time and price, so they stay on th

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  soci-art/3uFPSync-iOS
    ⭐ 912 stars  |  🍴 107 forks  |  💻 Swift  |  📅 2026-12-19
    🔗 https://github.com/soci-art/3uFPSync-iOS
    📡 来源: 🚀 5天300+星
    📝 移植上游 3uFPSync，支持 aid 原生加密 IPA 与 3uTools c1f2 双通道安装，内置无线配对与回环。

    README 摘要:
    3uFPSync-iOS
    
      
    
    简体中文 | English
    
    ## 这个 App 能做什么
    
    - **无线配对**：iOS 27 上可以直接在手机里和自己配对，配对码会显示在 App 和灵动岛；也可以导入电脑生成的远程配对文件。
    - **内置回环**：App 自带一个回环隧道，不装 LocalDevVPN、StikDebug 这些外部 App 也能连上本机服务（想用外部回环也仍然可以）。
    - **3u 授权**：点一下安装或「重新授权」，App 会自动和 3u 服务器完成授权同步，把 3u 的 FairPlay 授权写进这台手机，让手机认得下面说的 3u 加密 App。设备已经授权过时，安装其它 3u 加密 IPA 会自动跳过在线授权，直接用本机已授权安装；如果设备授权失效，会自动重新授权并重试。
    - **一键安装 LocalDevVPN**：App 里已经带了一个处理好的 LocalDevVPN 安装包；手机上已经有 LocalDevVPN 时会自动跳过，不会重复装。
    - **安装 3uTools 下载的加密 IPA**：在「安装」页选择从 3uTools 下载的加密 IPA，App 会自动处理并安装（前提是包的 SINF 能用 3u/c1f2 凭证解开且格式兼容；上游只实测过 LocalDevVPN 样本，其它 App 未逐个验证）。支持一次选多个、记住已导入的 IPA、勾选多个一起批量安装。
    - **从其它 App 打开 IPA**：使用系统「打开方式 / 分享到 3uFPSync-iOS」文档类型（IPA 的 UTI 是 `com.apple.itunes.ipa`，`LSSupportsOpeningDocumentsInPlace=false`）；在文件 App、QQ 等里面点 3uFPSync-iOS 会直接打开主 App 并自动导入、选中 IPA，不需要分享扩展或 App Group。
    - **隧道状态检测**：安装页顶部显示当前隧道是否可用，内置回环和 LocalDevVPN 等外部回环都算，不限定只能用内置回环。
    - **多语言**：默认跟随系统语言，也可以在「设置 → 语言」手动选择 简体中文 / 繁體中文 / English / 日本語 / 한국어 / Español。
    
    ## 哪些 IPA 能装，哪些不能
    
    **能装：**
    - 从 **3uTools 下载的加密 IPA**（包里有 `SC_Info/*.sinf`，且 `priv` 能用 3u 的 c1f2 凭证解开、SINF 格式兼容标准布局）。选了之后 App 会自动处理并安装。
    - **其他账号凭证加密的 App Store 原包**：在「设置 → 源凭证」填入原账号的 32 位十六进制 FairPlay 凭证后，App 会先尝试 c1f2 解密，失败再用源凭证解开 `priv`，然后统一用 c1f2 重包；原包仍需未改动且 SINF 格式兼容。
    - App 内置的 LocalDevVPN（已经提前处理好了，也是上游验证过的样本）。
    
    > 说明：上游 3uFPSync 只发布并实测了 LocalDevVPN 这一个重新个性化样本，没有通用重打包工具；我们按同样的方法实现了自动处理。不同 App 的 SINF 版本、扩展结构可能不同，遇到不兼容会直接提示并拒绝安装，因此不能保证“所有 3uTools 的包都一定成功”。
    
    **不能装：**
    - 自己用 Apple ID 从 App Store 下载的原始加密 IPA —— 没有在「设置 → 源凭证」填入该账号的凭证时解不开，会提示「该 IPA 的 SINF 不是 c1f2 凭证加密」。
    - 已经解密、没有 `SC_Info/*.sinf` 的 IPA。
    - 太老或和这台手机不兼容的 App（可能装得上但打不开）。
    
    **为什么？** 3u 授权写进手机的钥匙（keybag 条目）对应的是 c1f2 凭证。只有用 c1f2 加密的包，App 才能把它改成和这把钥匙匹配的格式；别的账号加密的包没有原始钥匙，改不了。
    
    ## 关于源凭证
    
    - 源凭证是 **Apple ID 级别的 FairPlay 账号凭证**（16 字节，32 位十六进制），不是设备 UDID、设备密钥，也不是 Apple ID 密码。
    - 只要另一台越狱设备登录的是**下载这个 IPA 的同一个 Apple ID**，从它导出的原始凭证也可以用；App 只认这 32 位十六进制，不关心从哪台设备导出。
    - 不同 Apple ID 设备导出的凭证解不开这个 IPA，会提示「该 IPA 的 SINF 无法用提供的原始凭证解密（凭证错误或不是对应账号的包）」。
    - 必须是工具导出的**原始 16 字节凭证**（32 位 hex，或 `credential.bin` 转 hex）；设备绑定的加密 blob、Apple ID 密码或其它 key 都不行。
    - 凭证只保存在本机 Keychain，不上传服务器。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  LEXUGE/robotic
    ⭐ 849 stars  |  🍴 272 forks  |  💻 None  |  📅 2026-12-20
    🔗 https://github.com/LEXUGE/robotic
    📡 来源: 🚀 5天300+星
    📝 Block known Anthropic source networks

    README 摘要:
    Removed

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  TestingSpecialist999/Global-AI-API-Gateway-Rankings
    ⭐ 844 stars  |  🍴 31 forks  |  💻 None  |  📅 2026-12-18
    🔗 https://github.com/TestingSpecialist999/Global-AI-API-Gateway-Rankings
    📡 来源: 🚀 5天300+星
    📝 关键词：AI 中转 · API 中转 · GPT 中转 · 大模型 API 排行 · 中转站排行榜 · AI中转站排行榜 · 最好用的AI中转站 · 国内AI中转站排行榜 · 全网最全AI中转站 · AI中转站推荐 · 真实AI中转站 · AI中转站 · AI中转站攻略 · 满血AI中转站 · 国内用户使用GPT · 国内AI中转站 · OpenAI API Proxy 排行 · Claude API 中转 · Claude Code 中转 · Codex 中转 · Codex API 中转 · 国内无法支付 OpenAI API 怎么办 · 找 ChatGPT API 优惠 · GPT API 便宜用法 · 全球AI中转站排行榜 · 海外AI中转站推荐 · 国内好用的AI中转站 · 

    README 摘要:
    全球AI中转站排行榜
    对比全球中转站的价格与综合性价比
    价格单位：美元／百万Token
    
      
      
      
    
    关键词：AI 中转 · API 中转 · GPT 中转 · 大模型 API 排行 · 中转站排行榜 · AI中转站排行榜 · 最好用的AI中转站 · 国内AI中转站排行榜 · 全网最全AI中转站 · AI中转站推荐 · 真实AI中转站 · AI中转站 · AI中转站攻略 · 满血AI中转站 · 国内用户使用GPT · 国内AI中转站 · OpenAI API Proxy 排行 · Claude API 中转 · Claude Code 中转 · Codex 中转 · Codex API 中转 · 国内无法支付 OpenAI API 怎么办 · 找 ChatGPT API 优惠 · GPT API 便宜用法 · 全球AI中转站排行榜 · 海外AI中转站推荐 · 国内好用的AI中转站 · AI API中转平台推荐 · AI中转站哪家好 · AI中转站怎么选 · AI中转站性价比排行 · AI中转站价格对比 · AI中转站倍率对比 · AI中转站折扣对比 · AI中转站实测 · AI中转站口碑对比 · AI中转站模型真实性对比 · AI中转站缓存命中率对比 · 低价AI API推荐 · 多模型API聚合平台 · 大模型API价格对比 · OpenAI兼容API中转 · OpenAI API国内接入 · ChatGPT API中转站推荐 · GPT API中转站排行榜 · GPT API价格对比 · GPT API每百万Token价格 · GPT 6.2 Sol API价格 · GPT 6.3 Astra API价格 · GPT和Claude API价格对比 · Claude中转站排行榜 · Claude API国内接入 · Claude API价格对比 · Claude API折扣 · Claude Opus 5.5 API价格 · Claude Code API中转站推荐 · Claude Code API价格对比 · Codex API中转站推荐 · Codex API价格对比 · AI编程API推荐 · API输入输出Token价格 · 中转站与官方API价格对比
    排行概览 · 分级概览 · 排名规则 · 数据与声明
    
    ## ✨ 排行概览
    
    本榜收录 **84 个中转站**，对比 **GPT 6.2 Sol**、**GPT 6.3 Astra** 和 **Claude Opus 5.5** 的按量计费价格。
    
    价格按**每百万Token的美元金额**列出，斜线左侧为输入价，右侧为输出价。
    
    | 项目 | 说明 |
    |:---|:---|
    | GPT 6.2 Sol  官方原价 | 每百万Token输入 **2 美元**，输出 **10 美元**。 |
    | GPT 6.3 Astra  官方原价 | 每百万Token输入 **8 美元**，输出 **40 美元**。 |
    | Claude Opus 5.5  官方原价 | 每百万Token输入 **4 美元**，输出 **20 美元**。 |
    
    收录免费，排名不接受付费调整。
    
    ## 分级概览
    
    | 档位 | 分级标准 | 名次 | 站点数 |
    |:---|:---|:---:|---:|
    | 🏆 性价比最佳 | ✅ 模型核验 **真实** · 🏅 用户评分 **9-10分** · 🚀 缓存命中率 **95%–99%** | 01–13 | 13 |
    | 🥇 性价比很高 | ✅ 模型核验 **真实** · 🏅 用户评分 **9-10分** · ⚡ 缓存命中率 **90%–95%** | 14–26 | 13 |
    | 🥈 表现稳健 | ✅ 模型核验 **真实** · 👍 用户评分 **8-9分** · ⚡ 缓存命中率 **85%–90%** | 27–42 | 16 |
    | 🥉 待定 | ⏳ 模型核验 **待定** · 👍 用户评分 **8-9分** · ⚡ 缓存命中率 **85%–90%** | 43–48 | 6 |
    | ⚠️ 重点观察 | ⏳ 模型核验 **待定** · 👍 用户评分 **7-8分** · 📊 缓存命中率 **80%–85%** | 49 | 1 |
    | 🚨 谨慎使用 | ⏳ 模型核验 **待定** · ⚖️ 用户评分 **6-7分** · 📊 缓存命中率 **80%–85%** | 50–84 | 35 |
    
    **快速导航：** 🏆 性价比最佳 · 🥇 性价比很高 · 🥈 表现稳健 · 🥉 待定 · ⚠️ 重点观察 · 🚨 谨慎使用
    
    ---
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  whstudio123/ChipCell
    ⭐ 751 stars  |  🍴 147 forks  |  💻 C  |  📅 2026-12-21
    🔗 https://github.com/whstudio123/ChipCell
    📡 来源: 🚀 5天300+星
    📝 A single-chip LTE base station on ESP32-S31. One microcontroller authenticates a test SIM and serves a web page to a phone over 4G. Tested on iPhone 16 and vivo S17t in a shielded lab.

    README 摘要:
    #  ChipCell
    
    **English** · 简体中文
    
    **How small can an LTE base station be if all you want is for one phone to load one web page?**
    
    **We fit it on a single ESP32-S31.** The same chip transmits the LTE signal, authenticates the test SIM and serves the page.
    
    > [!WARNING]
    > **RF transmission · Authorized, shielded labs only**
    >
    > Flashing, power-up or reset can start transmission even without a test subscriber. **A responding phone can keep the board transmitting indefinitely.** Close the RF enclosure and isolate the reference feed before connecting USB. Power off before opening it.
    >
    > We tested in a controlled, RF-shielded environment. Follow local spectrum regulations, obtain any required authorization and prevent interference with other users.
    
    Quick start · Test SIM · Settings · Architecture · Results · Speed Up and Stability · RC filter · Roadmap
    
    **Tested on iPhone 16 and vivo S17t · LTE Band 41 · 2500 MHz · 5 MHz TDD**
    
    In separate shielded tests with Wi-Fi off, both phones registered with ChipCell over LTE and loaded `http://172.16.0.1/` from the ESP32-S31. The default demo serves only this local page. The iPhone 16 pictured above shows the current 660-byte page with the logo in Safari. The vivo S17t loaded the original 166-byte text-only page in its built-in browser.
    
    vivo S17t photo · vivo screenshot · Results for both phones
    
    ## Key contributions
    
    1. **A single-chip LTE base station.** One ESP32-S31 handles radio timing, baseband processing, subscriber authentication and IP traffic for a commercial phone. The demo needs no external SDR or separate core network. Architecture · Phone tests
    2. **Reverse engineering the ESP32-S31 TX RC filter.** We identified the register pair and mode bit that govern transmit bandwidth, then measured 17 settings in each of two modes. Register map, analyzer traces and data
    
    ## How does LTE fit on a microcontroller?
    
    At 16 million complex samples per second, a 5 ms half-frame spans **80,000 IQ samples**. How many actually change when the phone asks for a page?
    
    ChipCell fixes the cell layout and serves one subscriber, so it can prepare most of the waveform in advance. **Downloads got faster when both ends spent less time waiting.** The board uses more subframes to send data, and the phone gets an earlier chance to return TCP acknowledgments. Lookup tables and parallel processing leave more time to meet feedback deadlines.
    
    1. **Replay the predictable parts.** Sync signals, pilots and system information live in reusable
