📊 开源日报 — 2026-12-11
共发现 11 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  KKKKhazix/khazix-skills
    ⭐ 23381 stars  |  🍴 2459 forks  |  💻 Python  |  📅 2026-04-06
    🔗 https://github.com/KKKKhazix/khazix-skills
    📡 来源: trending-daily
    🏷️ agent-skills, ai-agents, claude, claude-code, codex, developer-tools, llm, skills, vibe-coding
    📝 数字生命卡兹克开源的 AI Skills 合集 | agent-cast（多模型协作）、leader、storage-analyzer、aihot、neat-freak、hv-analysis、khazix-writer — Claude Code, Codex & 40+ agents

    README 摘要:
    **中文** · English
    
    # 🧰 Khazix Skills
    
    #### 我自己每天在用的一些 AI Skill，都开源在这里
    
    都是在自己项目里跑通了一段时间，确实省事，才搬出来开源的。没什么花活，就是几个挺实用的东西。
    
    这里的每个 Skill 都是 Agent 能直接加载的结构化指令集，遵循 Agent Skills 开放标准。Claude Code、Codex、Qoder、Kimi Code、iFlow、CodeBuddy、Cursor 等 40+ 支持该标准的 Agent 都能装。
    
    ---
    
    ## 📋 目录
    
    | 名字 | 一句话 | 讲解 |
    |---|---|---|
    | 🎭 **agent-cast（多模型协作）** | 让你正在用的 AI 助手，随时叫电脑上装的其他 AI 过来一起出方案、看方案、干活、审改动 | 详细说明 |
    | 🧭 **leader（领导）** | 帮你把一句模糊的想法定义成一个清晰的**目标**，让 AI 拿着自己跑几个小时到完成 | — |
    | 💽 **storage-analyzer（清理垃圾）** | 一句话扫描 Mac / Windows / Linux 整机磁盘，三色分级给清理决策，网页上一键移废纸篓 | 公众号文章 |
    | 🔥 **aihot（AI HOT 资讯查询）** | 让 Agent 用一句话拿到 aihot.news 每天的 AI HOT 日报和全部 AI 动态，无需 API Key | aihot.news |
    | 🧹 **neat-freak（洁癖）** | 干完活跑一下 `/neat`，自动对齐项目文档、CLAUDE.md、Agent 记忆，并审计规则有没有被执行 | 公众号文章 |
    | 🔭 **hv-analysis（横纵分析法）** | 想搞懂一个产品/公司/概念是怎么回事，丢给它，给你一份万字 PDF 研究报告 | 公众号文章 |
    | ✍️ **khazix-writer（卡兹克写作）** | 装上之后，Agent 用我的口吻和节奏写公众号长文 | 公众号文章 |
    
    ---
    
    ## 📦 安装方式
    
    在 Claude Code、Codex 等支持 Agent Skills 的工具里，直接说：
    
    ```
    帮我安装这个 skill：https://github.com/KKKKhazix/khazix-skills/tree/main/
    ```
    
    把 `` 换成你想装的那个，比如 `agent-cast`、`leader`、`neat-freak`。Agent 会自己 clone 到对应目录，不用你操心路径。
    
    装的时候把整个 Skill 文件夹一起放进去，别只复制单个 `SKILL.md`——里面还带着配套脚本和参考资料，光看文字干不了活。另外，扫硬盘、联网调研、生成文件这些能力都需要 Agent 有读写文件和上网权限，纯网页聊天框用不了；具体用哪个模型或搜索工具都行，不挑厂商。
    
    手动安装就把整个目录放进 Agent 读取的 skills 目录：
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  MervinPraison/PraisonAI
    ⭐ 9980 stars  |  🍴 1725 forks  |  💻 Python  |  📅 2024-03-19
    🔗 https://github.com/MervinPraison/PraisonAI
    📡 来源: trending-daily
    🏷️ agents, ai, ai-agent-framework, ai-agent-sdk, ai-agents, ai-agents-sdk, aiagents, air-gapped, framework, llm
    📝 Private AI agents for highly regulated teams, and for anyone who wants AI on their own computer. Open-source Python agent framework that runs fully offline.

    README 摘要:
    # PraisonAI
    
    **AI agents that run on your own computers, even fully offline.**
    
    2M+ downloads · 9.3K stars · 600+ releases in the last year · 80+ contributors · MIT
    
    Private AI (early access)
    Private AI that earns trust one task at a time. Each task moves to your own AI only after it passes a test. If quality slips, it moves back automatically, and every step is recorded for regulators. For banks, insurers and hospitals.
    
    How the handover works · What's new
    
    Agents
    Python agent framework: teams, workflows, memory, tools.
    pip install praisonaiagents
    Your first agent
    
    Bot
    Your agent on Telegram, Discord, Slack and WhatsApp, 24/7.
    pip install "praisonai-bot[gateway,bot]"
    praisonai-bot onboard
    
    Code
    An agent in your terminal that reads and edits your code.
    pip install praisonai-code
    praisonai-code code
    
    MCP
    Your agents and tools inside Cursor, Claude Desktop and other MCP clients.
    pip install praisonai-mcp
    praisonai-mcp connect cursor
    
    Train
    Fine-tune an open model on your own GPUs, and train agents on past runs.
    pip install "praisonai-train[llm]"
    praisonai-train --help
    
    All of it
    CLI, bots, dashboard and integrations in one install.
    pip install "praisonai[dashboard]"
    praisonai setup

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  dmtrKovalenko/fframes
    ⭐ 6713 stars  |  🍴 223 forks  |  💻 Rust  |  📅 2021-11-22
    🔗 https://github.com/dmtrKovalenko/fframes
    📡 来源: trending-weekly
    🏷️ agentic-ai, motion-graphics, remotion, video
    📝 programmatic video rendering framework that is actually fast

    README 摘要:
    &emsp;&emsp;
    
      Video vibe coding framework that is actually fast.
    
      
      
      
    
    https://github.com/user-attachments/assets/9fdfd7b6-121b-4b49-bbf4-6f34d240f3a5
    
    ---
    
    ## What is it for 
    
    fframes is a framework for rendering videos from code. Assuming you are not going to write the thousands lines of code fora video yourself our goal is **quick and efficient** iteration speed for your AI agent, **great and useful real time preview for you**, and **fastest in industry rendering speed** (we are over 30x faster than remotion).
    
    ## Get started 
    
    Start with a skill and ask your favorite AI agent to make something you want. Then iterate.
    
    ```sh
    npx skills add https://fframes.studio
    ```
    
    ## Here is how your videos composed in the code 
    
    Every frame is an SVG tree returned by a Rust function, written with the `svgr!` macro. From
    examples/hello-world, shortened: a square moves along a timeline and a line
    of text prints the current frame.
    
    Show the code
    
    ```rust
    impl Video for HelloWorldVideo {
        const FPS: usize = 30;
        const WIDTH: usize = 1920;
        const HEIGHT: usize = 1080;
    
        fn duration(&self) -> fframes::Duration {
            fframes::Duration::Seconds(30.)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  weave-os/router
    ⭐ 5910 stars  |  🍴 301 forks  |  💻 Go  |  📅 2026-04-27
    🔗 https://github.com/weave-os/router
    📡 来源: trending-daily
    🏷️ agentic-coding, ai-gateway, anthropic, claude-code, codex, model-router, openai-compatible
    📝 Model router for agentic systems. Routes every prompt to the right model in <50ms. Cut costs 40-70% with just an endpoint change.

    README 摘要:
    # Weave Router
    
    Weave Router is a proxy that selects a model for each API request. It works with
    Anthropic, OpenAI, and Gemini APIs, so you can use it with coding tools or your
    own application. You can use the hosted router or run it yourself with your own
    provider keys. For the best experience, use the managed router hosted by Weave.
    
    > [!TIP]
    > Want to use the router to get the most out of open source models for $10/month? Try Weave Max, first month free!
    
    The router uses an HMM classifier policy to choose from enabled models.
    It supports streaming, tool calls, and vision.
    
    ## Get started
    
    For the hosted router, run the installer and follow the setup prompts:
    
    ```bash
    npx @weave-os/router
    ```
    
    You'll need Node 18 or later. The hosted setup page can help you get a router
    key; you can also create one in the Weave dashboard
    under Settings → API keys. To choose a tool directly, use one of these commands:
    
    ```bash
    npx @weave-os/router --claude
    npx @weave-os/router --codex
    npx @weave-os/router --copilot
    npx @weave-os/router --opencode
    npx @weave-os/router --pi
    ```
    
    The installer configures your selected tool to use Weave. For Copilot, it adds
    Weave Router to the model picker; you can also start it with
    `copilot --model weave/auto`.
    
    For example, to switch Codex back to its previous provider, run
    `npx @weave-os/router off --codex`. Use `on --codex` to switch back to Weave,
    or `--uninstall --codex` to remove the configuration. See the installation guide for

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  51bodila/all-uncensored-ai
    ⭐ 4024 stars  |  🍴 392 forks  |  💻 Python  |  📅 2026-12-10
    🔗 https://github.com/51bodila/all-uncensored-ai
    📡 来源: 🚀 5天300+星
    🏷️ abliterated, cli, gguf, llm, local-ai, local-llm, offline-ai, ollama, privacy, python
    📝 Your own uncensored AI on your computer or phone. One command checks your device, picks the best ranked model, installs and tunes it in Ollama. Free, offline, private.

    README 摘要:
    Your own uncensored AI on your computer or your phone. Free, offline and private: no account, no limits, no refusals.
      One command checks your device, picks the best of hundreds of ranked models (uncensored builds next to the makers' originals), installs and tunes it. On a phone you get the exact file and 4 steps, and every model is on 0xcodila.com/uncensored-ai.
    
      
      
      
      
    
    Cloud AIs refuse or hedge on plenty of harmless questions, and every chat goes to their servers. Choosing a local uncensored model yourself means comparing over 100 models and their quants against your VRAM, and then Ollama's 4K default context (on cards under 24 GB) makes long chats forget how they started. uai does the choosing and the setup:
    
    - It reads your GPU, RAM and free disk, then picks the strongest uncensored model that fits, or tells you if the one you chose fits.
    - It installs Ollama and the model, then builds `my-ai` with a context sized to your free memory (8K to 64K).
    - It tests the speed, and `uai test` asks 20 harmless questions that mainstream assistants often refuse.
    
    Measured on an RTX 3060 12 GB with Windows 11 and Ollama 0.40.21: Qwen3.5-9B-heretic-v2 Q4_K_M ran at 38.5 to 41 tokens/s with a 32K context and answered 20 of 20 in `uai test`. With the Ollama server default at 4,096, `my-ai` still loaded with 32,768 tokens. Mac, Linux and phones are not measured yet.
    
    | | uai | Ollama alone | llmfit | Locally Uncensored |
    |---|---|---|---|---|
    | Finds a model that fits your hardware | Yes: the best uncensored model and the best original, side by side | You choose | Yes, from hundreds of models | Marks what fits, you choose |
    | Ranks by how freely a model answers and how much it knows | Yes (UGI and NatInt) | No | Scores quality, speed, fit and context | Uncensored and mainstream models in one catalog |
    | Context length | 8K to 64K, sized to free memory | 4K default under 24 GB VRAM | Scores each model on context | Folds older turns into a summary |
    | Refusal test | `uai test`, 20 questions | No | Speed benchmark (`llmfit bench`) | Benchmarks speed, cost and correctness |
    | How you use it | Terminal or a coding agent | Terminal, API or app | Terminal UI, CLI or web dashboard | Desktop app for chat, images and video; Android app |
    | License | MIT | MIT | MIT | AGPL-3.0 |
    
    ## Install
    
    **macOS and Linux**
    
    ```bash
    curl -fsSL https://raw.githubusercontent.com/51bodila/all-uncensored-ai/main/install.sh | bash
    ```
    
    **Windows (PowerShell)**
    
    ```powershell
    irm https

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  QwenLM/Qwen-SVG
    ⭐ 2408 stars  |  🍴 82 forks  |  💻 None  |  📅 2026-12-08
    🔗 https://github.com/QwenLM/Qwen-SVG
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    📖 Chinese &nbsp;|&nbsp;
      🌐 English
    
      🏠 Homepage &nbsp;|&nbsp;
      📝 Blog &nbsp;|&nbsp;
      📄 Paper
    
    ## Overview
    
    **A central challenge in multimodal intelligence is semantic alignment across modalities.** Language conveys explicit meaning through symbols, vision records changes in space and time as pixels, and audio captures acoustic dynamics as waveforms. Visual and audio signals are typically mapped into latent spaces to extract meaning, but these representations often remain implicit and difficult to interpret.
    To bridge this semantic gap at its root, we need an explicit, unified, and interpretable representation. This motivates our proposal:
    
    **Qwen-SVG generates vision, language, and audio using a shared representation written entirely in code.**
    
    - **Vision | Drawing with code 🎨** — Images and videos use `` to draw shapes, `` to depict light and shadow, and `` to set objects in motion.
    - **Language | Writing with code ✍️** — `` lays out multilingual text, while `` traces letterforms and calligraphic strokes.
    - **Audio | Synthesizing sound with code 🎵** — `` stores quantized cosine coefficients, and `` represents low-level noise. A JavaScript decoder uses both to reconstruct speech, sound effects, and music.
    
    ## One code file for visuals, text, and sound
    
    The tea scene uses **CodeImage for appearance, CodeVideo for motion, CodeLanguage for subtitles, and CodeAudio for sound**.
    CodeImage draws Doraemon and his teacup. CodeVideo animates him lifting the cup, CodeLanguage displays his dialogue as subtitles, and CodeAudio encodes his voice.
    All four appear in a single SVG file. The browser renders the scene, and JavaScript decodes the audio.
    Watch the rendered video with sound (MP4) or download the source file (SVG) and open it in your browser. (If your browser blocks audio autoplay, click the scene to hear the sound.)
    
    ## Vision | Drawing with code
    
    ### CodeImage · Paths for shape and gradients for color
    
    CodeImage builds objects from `` elements and basic shapes. Gradients such as `` depict lighting and materials, while `` groups elements by object or part. This structure makes it easy to find and edit individual parts of a rendered image.
    The photograph of lilacs and a teacup shows how a photo translates into code. Paths trace the outlines, gradients capture variations in the color of the petals and the tea, and opacity gives the glass its translucent appearance.
    View the rendered image (PNG) or download the image source (SVG) and open it in your

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  PathOfBuildingCommunity/PathOfBuilding-PoE2
    ⭐ 2056 stars  |  🍴 587 forks  |  💻 Lua  |  📅 2024-12-02
    🔗 https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2
    📡 来源: trending-daily
    📝 无描述

    README 摘要:
    # Path of Building 2 Community
    ## Welcome to Path of Building 2, an offline build planner for Path of Exile 2!
    
      
      
    
    ## Download
    Head over to the Releases page to download the install wizard or portable zip.
    
    ## Features
    * Comprehensive offence + defence calculations:
      * Calculate your skill DPS, damage over time, life/mana/ES totals and much more!
      * Can factor in auras, buffs, charges, curses, monster resistances and more, to estimate your effective DPS
      * Also calculates life/mana reservations
      * Shows a summary of character stats in the side bar, as well as a detailed calculations breakdown tab which can show you how the stats were derived
      * Supports all skills and support gems, and most passives and item modifiers
        * Throughout the program, supported modifiers will show in blue and unsupported ones in red
      * Full support for minions
      * Support for party play and support builds
    * Passive skill tree planner:
      * Support for jewels including most radius/conversion and timeless jewels
      * Features alternate path tracing (mouse over a sequence of nodes while holding shift, then click to allocate them all)
      * Fully integrated with the offence/defence calculations; see exactly how each node will affect your character!
      * Can import PathOfExile.com and PoEPlanner.com passive tree links; links shortened with PoEURL.com also work
    * Skill planner:
      * Add any number of main or supporting skills to your build
      * Supporting skills (auras, curses, buffs) can be toggled on and off
      * Automatically applies Socketed Gem modifiers from the item a skill is socketed into
      * Automatically applies support gems granted by items
    * Item planner:
      * Add items from in game by copying and pasting them straight into the program!
      * Automatically adds quality to non-corrupted items
      * Search the trade site for the most impactful items
      * Fully integrated with the offence/defence calculations; see exactly how much of an upgrade a given item is!
      * Contains a searchable database of all uniques that are currently in game (and some that aren't yet!)
        * You can choose the modifier rolls when you add a unique to your build
        * Includes all league-specific items and legacy variants
      * Features an item crafting system:
        * You can select from any of the game's base item types
        * You can select prefix/suffix modifiers from lists

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  anshpay/simbox
    ⭐ 1590 stars  |  🍴 133 forks  |  💻 Python  |  📅 2026-12-08
    🔗 https://github.com/anshpay/simbox
    📡 来源: 🚀 5天300+星
    🏷️ apple, devtools, ios-simulator, kvm, linux, macos, qemu, swift, swiftui, vulkan
    📝 Run Apple's ecosystem at near-native speed on Linux, zero-VM iOS/iPadOS/watchOS/tvOS 27.2 simulators, Mac-free SwiftUI/XCTest dev, and 316ms instant-wake macOS KVM.

    README 摘要:
    # simbox
    
    **The all-in-one Linux orchestrator & performance layer for Apple’s ecosystem.**
    Built on top of `x86sim`, `reims-vgpu`, and `xtool` — unifying unmodified ARM64 **iOS, iPadOS, watchOS, tvOS & visionOS 27.2** simulators (zero macOS VM), full **Mac-free SwiftUI / XCTest / React Native / Flutter** builds, and **instant-wake macOS 26 & 27 KVM** behind one open-source CLI.
    
      Live Demos ·
      Benchmarks ·
      Quickstart ·
      Architecture ·
      Mac-Free Dev Loop ·
      Hardware Support ·
      Full Matrix
    
      
        
        
        
      
    
    ---
    
    ## Live Demos
    
    Every clip below was captured live at 1080p60 on a single `x86_64` Linux laptop (AMD Ryzen 7 5800H · Radeon Vega `RADV` · `/dev/udmabuf`):
    
      
        
          
          Foldable iPhone Duo (iOS 27.2 · 3D Hinge, Zero VM)
        
        
          
          iPhone 18 Pro Max (iOS 27.2 · Face ID, 60fps Metal)
        
      
      
        
          
          iPad Pro 13-inch M5 (iPadOS 27.2 · Landscape &amp; Trackpad)
        

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  RitOnchain/awesome-free-ai-apis
    ⭐ 1515 stars  |  🍴 191 forks  |  💻 Python  |  📅 2026-12-10
    🔗 https://github.com/RitOnchain/awesome-free-ai-apis
    📡 来源: 🚀 5天300+星
    🏷️ awesome-list, free-llm-api
    📝 Curated factory of every free AI API : 89 verified providers, 458 free models & upto 200,000 free requests a month.

    README 摘要:
    **🔑 Providers** &nbsp;·&nbsp;
    **🧠 Models** &nbsp;·&nbsp;
    **🤖 Claude Code** &nbsp;·&nbsp;
    **🚀 Quickstart** &nbsp;·&nbsp;
    **🔁 Failover** &nbsp;·&nbsp;
    **💻 Local** &nbsp;·&nbsp;
    **🪦 Graveyard**
    
    ⭐ If this saves you money, star the repo so others can find it, and follow @RitOnchain for new free AI APIs almost every day.
    
    ---
    
    ## ⚡ What is this?
    
    The most complete, **hand-verified** list of AI APIs you can use **for free**, plus everything you need to actually use them: base URLs, model IDs, real limits, copy-paste code, and setups for **Claude Code**, Cursor, Codex and every major framework.
    
    - 🔑 **89 providers**: 32 permanent free tiers, 29 with renewing credits, 28 one-time trials. **82 need no credit card.**
    - 🧠 **458 free model routes** (263 distinct models): chat, reasoning, coding, vision, embeddings, speech, image and video
    - 🤖 **10 providers speak the Anthropic API**, so they plug straight into **Claude Code**
    - 📄 **A page for every provider**: what's free, limits, sign-up friction, base URL, every model ID, curl + Python + Claude Code snippets
    - 🔁 **Failover-ready**: the same model free on up to 15 hosts, plus a runnable router that rotates when you hit a 429
    - 🪦 **Honest about change**: 259 logged changes and a graveyard of 26 free tiers that ended
    - 🚫 **No resellers of closed models.** Nothing here hands out "free GPT/Claude" from a stolen or shared key.
    
    > [!TIP]
    > **Fastest path:** grab a free key from Google AI Studio, Groq or OpenRouter (no card, 2 minutes), then run `examples/python/basic.py`. Want zero sign-up? BlockRun and Kilo AI Gateway work with **no account at all**.
    
    ---
    
    ## 🧭 Pick your path
    
    | I want… | Start with | Then |
    |---|---|---|
    | 🚀 **A free key in 2 minutes** | Quickstart | Choosing a provider |
    | 🤖 **Free models inside Claude Code** | Claude Code with free models | Anthropic-compatible providers |
    | 🛠️ **Cursor / Codex / OpenCode / Cline** | Coding tools setup | Failover & rate limits |
    | 🧱 **To build an app or agent** | Frameworks | Python examples |
    | 💳 **No card, no phone, no hassle** | No-card providers | Permanent free tiers |
    | 🔢 **Embeddings / RAG for free** | Embedding models | Privacy & commercial use |
    | 🔒 **Unlimited & private** | Local & self-hosted | Claude Code offline |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  LightningTruss/Uncensored-AI-Generation
    ⭐ 132 stars  |  🍴 0 forks  |  💻 None  |  📅 2026-12-11
    🔗 https://github.com/LightningTruss/Uncensored-AI-Generation
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ ai-roleplay, ai-roleplay-chat, gpt-uncensored, hanime1, henta, nomi-ai, nsfw-ai-generator-2026, nudity, realistic-ai-porn, rule34xxx
    📝 AI tool for generating uncensored images and videos! Get For Free - https://top-nsfw-ai.pages.dev/

    README 摘要:
    # Uncensored-AI-Generation

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#11  Cockatricecliblast/Uncensored-AI-Porn-Generation
    ⭐ 82 stars  |  🍴 0 forks  |  💻 None  |  📅 2026-12-10
    🔗 https://github.com/Cockatricecliblast/Uncensored-AI-Porn-Generation
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ ai-freedom, ai-no-restrictions, gpt-uncensored, uncensored-ai-image-video-generator
    📝 Open-source AI platform for generating adult-oriented images and videos with customizable models and local generation support.

    README 摘要:
    (README 获取失败)
