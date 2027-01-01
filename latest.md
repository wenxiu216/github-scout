📊 开源日报 — 2027-01-01
共发现 9 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  OpenBMB/MiniCPM-o
    ⭐ 28146 stars  |  🍴 2215 forks  |  💻 Python  |  📅 2024-01-29
    🔗 https://github.com/OpenBMB/MiniCPM-o
    📡 来源: trending-daily
    🏷️ minicpm, minicpm-o, minicpm-v, multi-modal
    📝 See, listen, and speak while thinking and acting.

    README 摘要:
    MiniCPM-o 5.5&ensp;&ensp;
      &emsp;
      MiniCPM-V 4.7&ensp;&ensp;
    
      Blog &ensp;·&ensp;
      Try It Live &ensp;·&ensp;
      API &ensp;·&ensp;
      SKILL &ensp;·&ensp;
      Desktop APP &ensp;|&ensp; 中文
    
    ## News
    - **2026-12-29** 🔥🔥🔥 We open source **MiniCPM-o 5.5**. The blog, model weights, and deployment guides are now available! See released resources.
    - **2026-12-23** 📢📢📢 We release **MiniCPM-o 5.5 API**, the world's first native full-duplex omni-modal agent model that can listen, watch and speak while thinking and acting. Try MiniCPM-o 5.5 on the **Official Platform** or follow the **API Guide** to integrate it into your application.
    
    ## MiniCPM-o 5.5
    
    MiniCPM-o 5.5 is the world's first **native full-duplex omni-modal agent model**. Built on a **35B-A3B MoE** architecture, it extends full-duplex interaction from conversation to autonomous action. It continuously processes live video and audio while speaking, reasoning, and calling tools.
    
    ### Highlights
    
    - **🛠️ Native full-duplex omni-modal tool calling:** With **OmniAgent-Flow**, MiniCPM-o 5.5 uses time-division multiplexing (TDM) to interleave live video, audio, speech, reasoning, and tool calls on one timeline. It **keeps watching and conversing while tools run**, adapting immediately to user barge-in or intent changes.
    
    - **🏆 Open-source full-duplex omni-modal SOTA:** MiniCPM-o 5.5 achieves **SOTA among sub-100B omni-modal models**. It scores **76.6** on **Omni-StreamingEval**, **86.4** on **FDB v1.5**, and **60.0** on **FDB v3**, surpassing Doubao-Seed-Realtime-1.0 (61.5), GPT-Live-1 (80.1), and Gemini 4 Live (59.0). It also delivers the strongest sub-100B audio and omni-modal understanding while keeping general vision-language and reasoning capabilities intact.
    
    - **🧩 Customizable full-duplex interaction:** MiniCPM-o 5.5 natively supports **DuFlex**, enabling flexible customization of full-duplex interactions through **lightweight harness adjustments**. With simple configurations to multimodal context, prompts, and tools, the model adapts what it monitors, when it speaks or acts silently, and whether it outputs **speech or structured UI**.
    
    - **🖥️ Parallel foreground and background execution:** MiniCPM-o 5.5 acts as a real-time full-duplex front-end while **delegating computer use (CUA)** and long-horizon tasks to **background models and agents**. Through **CPM-o Desktop** and **AgentBus**, it coordinates background models and external agents (e.g., Codex, Claude Code) over shared memory to dispatch, update,

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  hatchet-dev/hatchet
    ⭐ 8851 stars  |  🍴 603 forks  |  💻 Go  |  📅 2023-12-15
    🔗 https://github.com/hatchet-dev/hatchet
    📡 来源: trending-daily
    🏷️ concurrency, dag, distributed, distributed-systems, durable-execution, event-driven, fastapi, golang, nodejs, python
    📝 🪓 An orchestration engine for background tasks, AI agents, and durable workflows

    README 摘要:
    ### An orchestration engine for background tasks, AI agents, and durable workflows
    
       
    
      
        Hatchet Cloud
        ·
        Documentation
        ·
        Website
        ·
        Issues
      
    
    ### What is Hatchet?
    
    Hatchet is a platform for orchestrating background tasks, AI agents, and durable workflows at scale. It supports applications written in Python, TypeScript, Go and Ruby, and can be used as a service through Hatchet Cloud or self-hosting. Hatchet provides a full platform for queuing, automatic retries, durability, real-time monitoring, alerting, and logging.
    
    ### Get started quickly
    
    The fastest way to get started with Hatchet is signing up for Hatchet Cloud to try it out! We recommend this even if you plan on self-hosting, so you can have a look at what a fully-deployed Hatchet platform looks like.
    
    To run Hatchet locally, the fastest path for setup is to install the Hatchet CLI (on MacOS, Linux or WSL) - note that this requires Docker installed locally to work:
    
    ```sh
    curl -fsSL https://install.hatchet.run/install.sh | bash
    hatchet --version
    hatchet server start
    ```
    
    To view full documentation for self-hosting and using cloud, have a look at the docs.
    
    ### When should I use Hatchet?
    
    You can use Hatchet for running background tasks, AI agents, or other types of long-running workflows. It is designed to be a feature-complete solution for systems where **correctness, reliability, horizontal scalability, and observability** are essential. From a technical perspective, it differs from other solutions in that it uses Postgres as a durability layer for both the task runtime and the observability system, making it particularly easy to self-host.
    
    For some end-to-end examples of workflows you can build with Hatchet, check out our cookbooks.
    
    ### Hatchet Features
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  ⚠️风险  LiteLoaderCC/LiteloaderCC
    ⚠️ 命中风险词: cookie —— 默认归排除区，需人工确认
    ⭐ 3571 stars  |  🍴 340 forks  |  💻 JavaScript  |  📅 2026-12-23
    🔗 https://github.com/LiteLoaderCC/LiteloaderCC
    📡 来源: 🚀 两周800+星
    🏷️ anthropic, anthropic-claude, claude, claude-code, network, network-analysis, network-security, reverse-enginnering
    📝 轻量简洁的Claude Code桌面端插件框架，内置反检测插件。Fuck Claude! (╬▔皿▔)╯

    README 摘要:
    LiteLoaderCC
    
      
    
    简体中文 · English
    
      
    
      
      
    
    给 Claude Desktop 装上插件，Fuck Claude！
    
    📢 本项目作者的推特（X）账号是 @SuperWJZ，不是 @WildVariable01，希望大家知道我才是作者。感谢所有帮忙传播和支持的朋友！(・ω・)ノ
    
    > [!IMPORTANT]
    > **WJZ_P：感谢大家的传播与支持！(・ω・)ノ**
    >
    > | 时间（UTC+8） | 发生了什么 |
    > | --- | --- |
    > | 12 月 27 日 约 02:00 | 我在 Linux Do 发帖公开 `umber-finch` 的完整拆解 |
    > | 12 月 27 日 中午 | V2EX、B站 相继发布，大家开始扩散 |
    > | 12 月 28 日 11:03 | 官方上传新版 **20.3155.2**，`umber-finch` **消失了** |
    >
    > **从发帖到模块消失，只过了约 33 小时。** 这到底是不是巧合呢？(¬‿¬)
    >
    > 现已确认：Claude 桌面端 **20.3155.2** 的 **Windows 和 macOS 版均已移除 `umber-finch` 设备检查模块**。官方安装包中不再包含 `umber-finch.bin`，`app.asar` 中的相关代码也已全部消失；Linux 版的 `app.asar` 中同样没有发现。
    >
    > **顺带说一下 Glistening Summit：** 针对最近外网热议的 `cai_glistening_summit`，我也拆了最新官方包。它确实出现在 `20.3155.2` 的随包网页代码里（`SendBrowserReport` 浏览器上报组件，随包副本中默认关闭），但在最新版 macOS `20.10192.0` / `20.10192.1` / `20.10767.0` 与 Windows `20.10192.0` / `20.10192.1` 的 `app.asar` / `ion-dist.asar` 中已经零命中。第三方 Sift 配置仍在。详见披露报告。
    >
    > **第三方 Sift 信标也还在，而且已经实机抓到。** 桌面端页面会从 `s-cdn.anthropic.com/js/s-122.js` 加载 Sift 脚本：登录页（`claude.ai/login`）先发一次 1×1 GIF 信标（实测 77 个参数，无 `ui`），登录后的新会话页再发一次（79 个参数，含明文账户 UUID `ui`）。两次都带着设备 UUID `uu`（来自 `__ssid` cookie）、会话哈希 `S`、`bk`，以及 `hc`/`fdm`（实测 14 线程 / 32 GB）、`sw`/`sh`（2560×1440）和 canvas/音频/WebGL/math/插件/MIME 指纹哈希；请求没有 `Cookie` 头，`uu` 直接拼在 URL 里。Anti Check 已加入「改写 Sift 浏览器上报」开关，可在信标发出前改写这些字段。抓包见脱敏记录，字段与脚本分析见披露报告。
    >
    > 不过还是要提醒大家：现在下掉了，不代表以后不会再加回来，也可能换一种形式出现，其他数据上报也仍需留意。后续版本我会继续关注。( •̀ω•́ )✧
    >
    > 所以，升级到 20.3155.2 之后，再为了应对 `umber-finch` 下载本插件，意义已经不大了。不过既然你都看到这里了，**点个 Star ⭐ 再走吧！**(๑•̀ㅂ•́)و✧
    >
    > **完整证据：20.3155.2 核验记录** · Claude 风控上报披露报告 · umber-finch 原始证据
    
      为什么做这个 ·
      隐私调查 ·

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  mino-minomushi/NatuPy
    ⭐ 1830 stars  |  🍴 177 forks  |  💻 Python  |  📅 2026-12-29
    🔗 https://github.com/mino-minomushi/NatuPy
    📡 来源: 🚀 5天300+星
    📝 自然な乳揺れを、科学する。Natural Breast Motion Physics in Python

    README 摘要:
    # NatuPy
    
    **Natural Breast Motion Physics in Python**
    
    The science of natural breast motion. NatuPy is a Python library that reproduces the natural breast motion of 3D avatars
    with lightweight equations, based on finite-deformation finite element analysis (FEM).
    
    Give it the motion of the thorax; it returns the displacement of 19 points on the breast surface. It replaces minutes of
    FEM with about 1 ms per frame. For adult bodies only.
    
    日本語の説明 · 简体中文说明 · **How to use it** · Equations · **Paper (PDF)** (Japanese)
    
    - Pure Python (3.9+), standard library only, no display needed
    - 9 sizes from 100 mL to **984.55 mL per breast (the largest size)** x 4 conditions (`none`, `bra`, `sports`, `bikini`)
    - `softness` and `damping` parameters for a stronger, longer sway
    - Causal: one call per frame, so it can run during playback
    
    > **Status: experimental (0.1.0).** The model was compared with FEM, **not with measurements on people**.
    > Do not use it for medical decisions or to claim the performance of a garment.
    
    ## Install
    
    ```bash
    pip install git+https://github.com/mino-minomushi/NatuPy
    ```
    
    To run the examples and the validation, clone the repository and run `pip install .` in it.
    
    ## Use
    
    ```python
    from natupy import SwayModel, drive_from_poses
    
    drives = drive_from_poses(positions, rotations, fps=60, loop=True)   # animated thorax
    model = SwayModel(400, "sports", adult=True, side="L")
    for d in drives:
        moved = model.step(1 / 60, d, arm=0.0)      # metres, thorax frame
        print(moved["N3"])                          # tip: (left, up, forward)
    ```
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  anomalyco/bleed
    ⭐ 1276 stars  |  🍴 73 forks  |  💻 None  |  📅 2026-12-29
    🔗 https://github.com/anomalyco/bleed
    📡 来源: 🚀 5天300+星
    🏷️ blood, design-tool, graphics-editor, local-first, mcp, photo-editor, webassembly, webgpu
    📝 A design tool in your browser. Layout, photo editing, live shaders, and code on one canvas, for people and agents. Free, no account.

    README 摘要:
    # Bleed
    
    **A design tool in your browser.**
    Layout, photo editing, live shaders, and code share one canvas.
    People and agents can work on the same file.
    
    **Open the editor** &nbsp;·&nbsp; Website &nbsp;·&nbsp; Agent docs &nbsp;·&nbsp; Report an issue
    
    Bleed is free and needs no account. Your files stay on your computer, in browser storage, a folder, or a `.bleed` file. It is written in Blood (~88% of the repo, ~285k lines; compiled to WebAssembly for the web and native binaries for desktop).
    
    **Desktop (alpha).** Native builds for macOS (Apple silicon), Windows (x64), and Linux (x64), with the `bleed` command included. See Releases for signing and install notes.
    
    ## One canvas, four ways to work
    
      
        
          
          Design
          Auto layout and CSS Grid, components, variable modes, pen, bend, and knife tools, live booleans, and prototypes with Morph.
        
        
          
          Photo
          Selections, masks, brushes, healing, liquify, 52 non-destructive adjustments and filters, 3D LUTs, and background removal that runs on your GPU.
        
      
      
        
          
          Shaders
          14 built-in GPU fills for any shape, plus your own WGSL with its parameters as sliders.
        
        
          
          Code
          Copy CSS, HTML, Tailwind, React, SwiftUI, Blood, or W3C DTCG tokens. Turn HTML, CSS, and Tailwind into editable layers.
        
      
    
    | | |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  farrashaykar/not-just-x
    ⭐ 1182 stars  |  🍴 199 forks  |  💻 JavaScript  |  📅 2026-12-28
    🔗 https://github.com/farrashaykar/not-just-x
    📡 来源: 🚀 5天300+星
    🏷️ agent-skills, ai-writing, anti-slop, chinese, claude-code-plugin, claude-skills, code-quality, developer-tools, french, humanizer
    📝 Anti-slop and humanizer skill for every medium: English and Indonesian, with beta Mandarin, Japanese, Korean and French. Detects machine-made habits, keeps facts and voice. No frontier model required.

    README 摘要:
    English &middot; Bahasa Indonesia &middot; Bahasa Melayu &middot; Español &middot; 日本語 &middot; 简体中文
    
    # not-just-x
    
    An anti-slop and humanizer skill for every medium, in English, Indonesian and Mandarin Chinese, with beta packs for Japanese, Korean and French.
    
    It finds the habits that make text sound machine-made, explains why, and rewrites them so they read like a careful person wrote them. Facts stay where they are. It works on prose, captions, product pages, career documents, papers, code comments and developer text, UI strings, documentation, prompts and data narratives. One skill folder, plain Markdown references, small Node scripts, zero dependencies.
    
    The name comes from the sentence every model loves: "It's not just X, it's Y."
    
    **You don't need a frontier model to avoid AI slop or write like a person.** The rules, checks and rewrite guidance live in plain files and small scripts, so they work alongside the model you already use.
    
    ## Proof at a glance
    
    | Signal | Result |
    |---|---|
    | Tests and size | 413 tests, zero dependencies, CI on Linux and Windows (macOS manual workflow); 11 domains, 46 sub-mediums and 185 rules across English, Indonesian, Mandarin and beta Japanese, Korean and French |
    | Facts and meaning | Kept 100% of listed facts in English and 100% in Indonesian in the official comparison; 0.0 added statements per text and 0.1 changed statements per text in both languages; units, time windows and leftover `[fill in: ...]` gaps are now checked too |
    | Rule score | Held-out AUC 0.920 in Indonesian, 0.806 in English and 0.614 in Mandarin (beta corpus: HC3, Wikipedia, Wikinews and generated texts) |
    | Trigger and behaviour | 20/20 trigger prompts on Claude Code and the default OpenCode model; 96% to 100% of behaviour checks in the recorded 61-case runs passed across both models |
    | Peer and detector | Mean rank 3.5/7 in English (first of 7) and 4.3/9 in Indonesian (third of 9); on the 30 December 96-text set, texts above threshold fell from 50.0% to 8.3% on desklib, from 91.7% to 58.3% on tropa-mini and from 100.0% to 41.7% on vanguard, and stayed at 91.7% on greyscope (12 pairs each) |
    | Test compute | CPU-only reruns on 2 cores (Intel Core i3-7020U, 8 GB RAM); GPU runs on NVIDIA T4 16 GB and NVIDIA RTX 3090 24 GB with a 96-vCPU host and 110 GB RAM |
    
    The peer comparison is the 30 December 2026 held-out run (0.23.0 snapshot); all four headline English detectors were

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  destacalestari56/wan-motion-review
    ⭐ 996 stars  |  🍴 1 forks  |  💻 None  |  📅 2026-12-31
    🔗 https://github.com/destacalestari56/wan-motion-review
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ image-to-video, text-to-video-generation, video-generation, wan-nsfw, wan2-2
    📝 Best Free AI Image And Realistic Video Generation Tools: https://pornsamurai.com/

    README 摘要:
    # Wan 2.2 Motion Review
    
    Use this scorecard to compare motion in Wan 2.2 text-to-video and image-to-video clips. It also works for adult-only projects using fictional adults and authorized reference material.
    
    ## One scene, two runs
    
    A 35-year-old woman in a black jacket turns toward a window, picks up a red mug and sets it on a wooden table. The camera stays still.
    
    Generate three clips per workflow. For image-to-video, start with a frame showing the mug on the table. Match duration, resolution and frame rate across runs. Keep failed attempts in the sample.
    
    ## Score each clip
    
    | Check | 0 | 1 | 2 |
    | --- | --- | --- | --- |
    | Motion | Action missing | Abrupt or incomplete | One smooth lift and return |
    | Contact | Mug floats | Brief slip | Grip stays connected |
    | Detail | Mug changes shape | Handle flickers | Handle stays stable |
    | Framing | Scene changes | Slight drift | Window stays fixed |
    
    Watch at normal speed first. Then step through the moment the hand touches the mug. Record the first visible defect and its timestamp. Compare median scores out of eight, and report how often the full action succeeds. A sharp still frame can hide a broken transition.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  Valen-Team/Valen-Skydive
    ⭐ 920 stars  |  🍴 220 forks  |  💻 JavaScript  |  📅 2026-12-15
    🔗 https://github.com/Valen-Team/Valen-Skydive
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | open source ChatGPT alte
    🏷️ ai-agent, chatgpt, codex, computer-use, computer-use-agent, deepseek, desktop-agent, electron, gemini, linux
    📝 Open-source, cross-platform alternative to OpenAI Skydive for macOS, Windows and Linux. Steer and annotate your desktop by voice or text with local ASR, OCR and click approval.

    README 摘要:
    The interruptible open-source AI desktop assistant · macOS, Windows &amp; Linux
    
      Speak or type a task in the floating bar. Ask for a visual hint, approve each step or take over with Esc.
    
      
      
      
      
      
      
    
      English · 简体中文 ·
      Download ·
      Quick start ·
      Browser preview ·
      Docs
    
      
        
        
      
    
    ## First run
    
    The desktop app needs a vision model. Use a signed-in CLI, connect an API or run a model locally with Ollama or LM Studio. Built-in Mandarin and English speech recognition runs locally. You can skip microphone access and type.
    
    Start by finding the reload button. Then try a task in your own apps.
    
    | Goal | Try saying |
    | --- | --- |
    | Learn a new tool | Circle the button that exports this chart as SVG. I'll click it myself. |
    | Compare two windows | Compare the two quotes on the left and fill in delivery dates and prices including tax in the table on the right. |
    | Change course | Press Esc, then type “Keep just the delivery dates and save a draft.” |
    
    **Check the mode and shared area before sending a task.** Fresh installs start in Auto-run. Cloud providers can receive screenshots even in Guide Only. Models, permissions and privacy · All downloads and checksums
    
    ## For developers
    
    Run from source · Test a build · Build installers · Performance archive
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  melonlee/NeoHub
    ⭐ 156 stars  |  🍴 1 forks  |  💻 JavaScript  |  📅 2026-12-30
    🔗 https://github.com/melonlee/NeoHub
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ ai-agents, ai-native, coding-agent, collaboration, electron, group-chat, image-generation, knowledge-base, llm, nodejs
    📝 A self-hosted, AI-native collaboration platform for people and AI agents. Group chat, shared knowledge, image generation, and agent-powered app building. Built with React, Node.js and Electron, with optional MySQL storage.

    README 摘要:
    # NeoHub
    
    **Host an interest group where people and an AI assistant work together.**
    
    **English** · 简体中文 · 36-second silent tour · Technical architecture · Group memory · Recovery and replay · Quick start · Setup
    
    `Web`　`macOS · Apple Silicon`　`Admin console`　`Self-hosted`　`0.1.4`
    
    NeoHub gives your group a chat and a shared shelf of references. Each member gets a personal workspace to draw, create files with an agent and reuse those files in another conversation.
    
    ## Technical architecture
    
    **Where does work run?** Web runs the agent and keeps workspace files on the server. On macOS, Electron starts a local Node.js process, so tasks and files stay on the Mac. Both clients use the self-hosted server for accounts, group references, model access and quotas. The server can store its data in MySQL.
    
    **How does the CC agent core work?** Chat and Build use the same runtime adapter for file tasks. Setup builds **Claude Code Best (CCB)** separately with Bun. The adapter starts it as a Node.js subprocess and exchanges instructions, session events and permission requests over `stream-json`. The agent calls the model gateway with a per-run token. The workspace streams progress over SSE and saves generated files to the Library for reuse.
    
    ### AI-native group context and memory
    
    The group is discussing two exhibit pages, one blue and one orange. When Mia says “Revise this one,” Nova needs to know which page she means and which requirements the group has agreed on.
    
    - **Clarify the target.** For short references like this, NeoHub holds the draft. Pick a public message, add detail or choose **Send without history**. Until you confirm, the group sees no post and the model receives no request. More complex conflicts rely on the assistant asking a follow-up and need human review.
    - **Choose the conversation.** A reply follows up to six public messages in the selected thread. An ordinary question uses up to eight recent public messages. Private exchanges and deleted messages stay out of that history. Sending without history still allows group memory and shelf search.
    - **Confirm lasting decisions.** In **Group memory**, owners and group admins can review and confirm up to four shelf notes of 600 characters each. They accompany every question until edited or removed. Edits require fresh confirmation. Removed notes remain searchable. Suggestions and AI answers never become group decisions automatically.
    
    | Confirm the gallery guidelines | Compare the revised note with the ea
