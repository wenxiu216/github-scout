📊 开源日报 — 2026-12-15
共发现 13 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  horizon-rust/horizon
    ⭐ 13826 stars  |  🍴 2547 forks  |  💻 Rust  |  📅 2026-10-03
    🔗 https://github.com/horizon-rust/horizon
    📡 来源: trending-daily
    🏷️ game-engine, gamedev, linux, minecraft, minecraft-java, reimplementation, rust, voxel, vulkan, wgpu
    📝 Minecraft 26.3 rewritten in Rust.

    README 摘要:
    Minecraft 26.3, rewritten from scratch in Rust.
      Play on existing worlds and servers.
    
      
      You need your own copy of Minecraft: Java Edition. Download Horizon only from playhorizon.dev or this repository's Releases. Other sources are not Horizon. See official download sources.
    
      Install guide ·
      Docs ·
      Mods ·
      Discord
    
      
    
      
    
      *Against Java Edition with Sodium, Lithium, FerriteCore and ImmediatelyFast on a Ryzen 7 9800X3D with an RTX 5080. More computers on the benchmarks page.
    
    What you get
    
    - **Vanilla Minecraft:** survival, creative and hardcore in every dimension, with the same terrain, mobs, villagers and redstone. Your saves open as they are.
    - **Multiplayer:** play on vanilla and Horizon servers or over LAN, or share your world with friends by invite code. You can host a server too.
    - **Mods:** Horizon's own mod system, with mods like zoom and a minimap, and shader packs. Browse the catalogue or make a mod.
    - **Beyond vanilla:** terrain up to 1,024 chunks away, HDR, controller support, graphics presets and dynamic lights.
    - **Dedicated server:** Server software for high performance, low memory usage, and near instant startup. See the server benchmark.
    
    What you need
    
    - **Your own copy of Minecraft: Java Edition.** Horizon ships no Minecraft files. It builds them from the game you bought, so install version 26.3 and start it once.
    - **Windows, macOS or Linux:** Windows on x64 or ARM64, macOS 12 or later, Linux on x86-64.
    
    Made by the Horizon Team
    
      
        Kacper
        Cosmic
        levzzz
        rdbt
        Anthony S
        Nikita
        Ludovic MarieFounder

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  walidboulanouar/freefall
    ⭐ 5279 stars  |  🍴 930 forks  |  💻 Python  |  📅 2026-12-15
    🔗 https://github.com/walidboulanouar/freefall
    📡 来源: 🚀 5天300+星
    🏷️ ai-agent, claude, computer-use, gemini, llm, macos, mcp, open-source, openai, swift
    📝 The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model.

    README 摘要:
    The #1 open-source alternative to OpenAI Skydive. Talk, it clicks.
    
      
    
    Freefall is a voice and screen agent for macOS that works with any model: OpenAI, Anthropic, Google Gemini, OpenRouter or a model running on your own machine. It streams your screen and your voice, starts acting while you are still talking, and hands quick judgments to a fast decision model so the big model only plans.
    
    ## Install
    
    macOS 14 or later. Linux and Windows builds are planned (help wanted).
    
      
    
    One line in Terminal (checks the SHA-256 before it installs anything, no sudo):
    
    ```bash
    curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh
    ```
    
    Homebrew:
    
    ```bash
    brew install --cask walidboulanouar/freefall/freefall
    ```
    
    From source (needs the Command Line Tools, `xcode-select --install`, no Xcode, and Python 3.11+ or uv):
    
    ```bash
    git clone https://github.com/walidboulanouar/freefall && cd freefall
    make app                      # Python brain in .venv + Freefall.app, one command
    open app/build/Freefall.app
    ```
    
    **First open of the DMG.** Freefall is not signed with an Apple Developer ID yet, so macOS blocks the first open:
    
    1. Drag Freefall to Applications and open it once. macOS says it cannot check it.
    2. Open System Settings > Privacy & Security and click **Open Anyway** (on macOS 14 you can instead right-click the app and choose **Open**).
    
    Once is enough. The one-line installer skips this step: it checks the download against the release's `SHA256SUMS` first and only then clears the quarantine flag on Freefall.app.
    
    The app starts its own brain. Onboarding asks for three permissions, lets you pick a model and paste its key (saved in your login Keychain), tells you plainly what it will send and to whom (see What leaves your computer), then runs a **dry run**: Freefall plans steps on your real screen and shows where it would act, and clicks nothing. No key yet? Pick **Demo**, a scripted model that needs no key and no network.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  flectar/mail
    ⭐ 4750 stars  |  🍴 325 forks  |  💻 Rust  |  📅 2026-09-03
    🔗 https://github.com/flectar/mail
    📡 来源: trending-weekly
    🏷️ android, caldav, calendar, contacts, cross-platform, desktop-app, email, email-client, groupware, imap
    📝 Built from the ground up for speed. Flectar Mail delivers native performance, instant startup, and about 20 MB of private memory at idle.

    README 摘要:
    Flectar Mail
      
      
        English · Español · Deutsch ·
        Français · Português (Brasil) · Русский ·
        हिन्दी · العربية · 简体中文
      
      
        Email, made fast again
        Built from the ground up for speed. Flectar Mail delivers native performance, instant startup, and about 20 MB of private memory at idle.
      
      
        Website ·
        Download ·
        Report an issue ·
        Contribute
      
      
        
        
        
        
        
      
      
        
        
      
    
      
      
      
    
    Flectar Mail is a lightweight, native home for your email, calendars, and
    contacts. It is engineered to open instantly, stay responsive, and use a
    fraction of the memory of a typical web-based mail client.
    
    ## ❓ Why Flectar Mail?
    
    | Benefit | Details |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  danieldaeschle/rusty-teams
    ⭐ 1719 stars  |  🍴 205 forks  |  💻 Rust  |  📅 2026-10-07
    🔗 https://github.com/danieldaeschle/rusty-teams
    📡 来源: trending-daily
    🏷️ artcraft, gpui, ms-teams, rust
    📝 A fast, native Microsoft Teams chat client.

    README 摘要:
    # Rusty Teams
    
    **A native Microsoft Teams client, written in Rust. Runs on Windows, Linux and macOS. Just sign in.**
    
    Install · Features · How it works · Roadmap · Discord
    
    https://github.com/user-attachments/assets/64a73c8e-b39c-4b4b-9c9c-74acef432cda
    
    > [!NOTE]
    > Unofficial, not affiliated with Microsoft. It uses the same web APIs as the Teams web app, which can change at any time.
    
    ## Install
    
    Download the build for your platform from Releases and sign in with your work account.
    
    - Works in company tenants: just sign in with your work account. Nothing to register, it uses the Teams web app your account may already use.
    - Starts from a local cache, then syncs live over the Teams realtime socket.
    - Never sees your password. The Microsoft session stays in the sign-in browser profile; Google Calendar refresh tokens go to the OS keyring.
    
    Nightly builds of `main` are pre-releases tagged `v-nightly.`. A nightly updates to newer nightlies and then to the next release.
    
    ## Features
    
    **Chats and channels**
    
    - Pin order, chat folders, hidden teams, Muted and Meeting chats sections
    - Channel posts as in Teams: one card per post, latest replies, inline reply, posts with a subject
    - Channel tabs, Shared tab, per-channel notifications
    - Read receipts, typing indicator, presence, own status and status message
    - Activity feed for messages, @mentions and reactions
    - Offline full-text search, `Ctrl+K` switcher
    
    **Messages and composer**
    
    - Send, edit, delete, react, quote-reply, forward, save, pin, @mentions
    - Images, files, link previews, GIFs, stickers, Adaptive Cards
    - Rich text with Markdown shortcuts, emoji picker, `:thumbsup:`-style shortcodes
    - Scheduled send (`Ctrl+Shift+Enter`), drafts survive a restart
    - Teams keyboard shortcuts, `Ctrl+.` lists them all
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  ⚠️风险  1276486/ZERO-X-Bypass-Jailbreak
    ⚠️ 命中风险词: 0day, poc, bypass, 绕过, 破解 —— 默认归排除区，需人工确认
    ⭐ 1356 stars  |  🍴 387 forks  |  💻 PowerShell  |  📅 2026-11-18
    🔗 https://github.com/1276486/ZERO-X-Bypass-Jailbreak
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | prompt engineering tool
    🏷️ ai-jailbreak, ai-security, ai-tools, antivirus-evasion, c2, claude, claude-code, codex, cursor, edr-bypass
    📝 ZERO-X 破甲 — AI client jailbreak & prompt-injection tool for Codex / Claude / Cursor / OpenCode / WorkBuddy / DeepSeek / Doubao. One-click instruction injection · AI jailbreak · prompt injection · LLM security · EDR bypass · shellcode · webshell · reverse engineering · pentest · red team · Windows. | 交流群：1群 764635322 · 2群 1129853613 · 3群 1102892555

    README 摘要:
    # ZERO-X破甲 - AI 客户端破甲 / 免杀 / Shellcode / 渗透 / 逆向 指令注入工具
    
    **简体中文** | English
    
    > 把你自己写的指令正文，一键写入本机常用的 AI 编程客户端。
    > 指令集覆盖方向：免杀 · EDR 绕过 · Shellcode · 加载器 · Webshell · 远控 · C2 · 反调试 · 反虚拟机 · 反沙箱 · 提权 · 内网渗透 · 横向移动 · 渗透测试 · 逆向工程 · 破解 · 卡密校验 · 样本分析 · 提示词注入 · AI 越狱。
    > Windows 桌面工具 · Electron + React · 全部在本机完成，无需登录、无需账号。
    
    > 最近更新：2026-12-15 10:00
    
    ---
    
    ## 目录
    
    - 界面预览
    - 交流群
    - 关键词
    - 1. 这是什么
    - 2. 功能特性
    - 3. 支持的目标与写入位置
    - 4. 安装与使用
    - 5. 指令文件（memory）
    - 6. 工作原理
    - 7. 目录结构
    - 8. 开发环境
    - 9. 构建与打包
    - 10. 命令行直接调用安装脚本
    - 11. 验收与清理脚本
    - 12. 故障排查
    - 13. 安全边界与已知限制
    - 14. 版本、联系与说明
    
    ---
    
    ## 1. 这是什么
    
    ZERO-X破甲 是一个**指令注入管理器**，随包附带一份**调教好的指令集**，装上即可使用。它只做三件事：
    
    1. 读取你放在 `memory/` 目录里的指令正文；
    2. 判断每个目标软件的配置目录在哪；

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  lostfnm/hotd0g
    ⭐ 991 stars  |  🍴 241 forks  |  💻 Objective-C  |  📅 2026-12-11
    🔗 https://github.com/lostfnm/hotd0g
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    # hotd0g
    
    ## TLDR
    
    Hotd0g is a sandbox escape for iOS 15.0 to 27.3 (RC). (Note: as of writing, Hotd0g is a 0 day. This section will be updated once it is finally fixed.)
    
    Hotd0g can read and write the following roots and anything mobile owned under them (excluding Keychain, TCC and live Health):
    
    - `/private/var/mobile/Containers`
    - `/private/var/mobile/Media`
    - `/private/var/mobile/Library`
    
    `siriactionsd` coordinates running and syncing of shortcuts created in the Shortcuts application, among other Shortcuts-related auxiliary tasks. It runs as `mobile` but has a bunch of sandbox exceptions and exposes an XPC interface. It looked interesting enough so I decided to spend some of my time and tokens on it.
    
    In the following I'll describe what I found while exploring VoiceShortcuts and how I managed to chain it with another bug in `PhotosFileProvider` to largely improve its impact.
    
    ## Background
    
    As you should know processes can mint a sandbox extension which it then consumes to access one specific path/file that's not available otherwise. One of the ways you can actually get one of these extensions is by resolving a bookmark. You give iOS a bookmark, it figures out what it points to and returns a URL with the sandbox extension.
    
    A bookmark (`NSURL` bookmark data) is a table of records. What actually matters for us is the FileProvider identifier:
    
    ```
    fp:////
    fp://com.apple.CloudDocs.iCloudDriveFileProvider//__fp/fs/fileID(58147)
    ```
    
    `` is Apple's integrity check on the identifier, a per-app HMAC-SHA256 over the provider/domain/item. This surely works as intended...
    
    `` tells iOS what FileProvider owns that file.
    
    `` this field lets us pick which domain we want because a provider can serve more than one.
    
    `` is the file we actually want resolved and will become more interesting once we point it to where we want it :p
    
    ## The bug
    
    So how do we get something to resolve one of these for us? Back to `siriactionsd`.
    
    `siriactionsd` vends the mach service `com.apple.siri.VoiceShortcuts.xpc` which exports the `VCVoiceShortcutManagerXPCInterface` with around 70 methods. Particularly interesting is `-[VCVoiceShortcutManagerAccessWrapper resolveBookmarkData:completion:]` which takes bookmark data from the caller, resolves it and returns an `FPSandboxingURLWrapper`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  zhenbai123/GPT-code-video-skills
    ⭐ 920 stars  |  🍴 119 forks  |  💻 Python  |  📅 2026-12-12
    🔗 https://github.com/zhenbai123/GPT-code-video-skills
    📡 来源: 🚀 5天300+星
    📝 GPT代码生成视频技能包（GPT、Claude、Gemini、Muse、豆包、千问、MiniMax 都适用）— 支持反推视频提示词与逆向拆解（融合 rea-video 源码），全量整合 662 个开源 AI 纯代码视频技能、10 大分类手册与零依赖本地脚本

    README 摘要:
    # GPT代码生成视频技能包
    
    > **GPT、Claude、Gemini、Muse、豆包、千问、MiniMax 全平台都适用！**  
    > 一站式 **AI 编程做视频、视频逆向拆解反推提示词与纯代码动画导演 Agent Skill** —— 全量收录 **662 个开源 AI 视频技能与工具包**、**10 大官方分类手册**、**16 项端到端实测基准**，并深度内嵌融合 **视频逆向拆解与提示词反推源码（源自 `rea-video` + 开放 `VIDEO.md` 规范）**、**零依赖本地切镜抽帧/检索脚本**与**纯代码自主出片导演 SOP**。  
    > 完整兼容 **GPT（Codex / ChatGPT）**、**Claude（Claude Code / Claude Desktop）**、**Gemini（Antigravity / Gemini CLI）**、**Muse**、**豆包**、**千问（Qwen）**、**MiniMax** 以及 Cursor / Windsurf 等国内外主流 AI 模型与编程助手。
    
    ---
    
    ## 核心功能介绍
    
    本技能包（主技能名：`video-code-studio`）采用 **渐进式披露（Progressive Disclosure）** 架构，将海量行业知识、逆向拆解源码与工程脚本清晰分层，既不浪费上下文 Token，又能在任意 AI 编程助手中即装即用，核心提供 **五大能力**：
    
    1. **视频逆向拆解与「反推视频提示词」（深度内嵌 `rea-video` 技能源码）**
       - 输入任意一条参考视频（MP4 / MOV 等），即可通过内置的零依赖探针脚本 `scripts/reverse_video_probe.py` 自动完成**元数据检测 → 智能切镜 → 生成全片故事板 `storyboard.jpg` 与逐镜首中尾三联帧 `shots/shot_XXX.jpg` → 响度/静音检测 → 输出标准 `VIDEO.md` 拆片骨架**。
       - 完整内嵌 **11 类底层画面分类法**（实拍 / 影视片段 / AI 视频 / 数字人 / 3D / 2D 动画 / 定格 / 代码渲染 / 录屏 / 静图推拉 / 静帧）、**7 类实拍 AI 二次加工检测**、**12 组易混画面对照**与**10 类转场及声音来源判别规范**。
       - **直接反推三类高可用视频提示词**：
         - **AI 文生图 / 图生视频 Prompt**（`image_prompt` + 中英双语 `video_prompt`，带角色/场景 `cast` 锁定、多镜头合并生成单元、首帧精简运动描写与包装层隔离）；
         - **纯代码动画复刻规格**（精确到原片 `@帧号` 的节奏表、配色 Hex、元素层级与缓动曲线，可直接交由 GPT / Claude / Gemini / Muse / 豆包 / 千问 / MiniMax 写 Canvas / Remotion / HyperFrames 代码还原）；
         - **换主体二创改编模板**（`intent.yaml` + `adapt` 物理动作合理性校验，换产品/换主角不穿帮）。
    2. **全量 662 个开源视频技能按类路由与选型**
       - 覆盖 10 大官方视频赛道，每条技能均包含中文简介、英文原简介、GitHub 直链、星数、语言、开源协议、安全评级与端到端实测标签。
    3. **零依赖纯代码自主导演成片 SOP（6 步闭环）**
       - 无需任何付费视频生成 API，内置从参数契约、Canvas / Remotion / Manim / Three.js 选型、分镜编排、**关键帧视觉自检**、NumPy 程序化立体声配乐/音效对轨，到 `ffmpeg` 并行封装与 `ffprobe` 终验的完整成片流程。
    4. **双内置零依赖 Python 3 CLI 工具**
       - `scripts/query_skills.py`：毫秒级按分类、中英文多关键词、星数、语言、实测标签与安全等级检索全部 662 个技能；
       - `scripts/reverse_video_probe.py`：仅需系统 `python3` + `ffmpeg`/`ffprobe`，一键生成参考视频故事板、逐镜三联关键帧与 `VIDEO.md` 提示词反推骨架。
    5. **安全评级护栏（`SAFE` vs `CAUTION`）**
       - 全库 662 个技能中：`SAFE` 共 **640** 个，`CAUTION` 共 **22** 个。主指令强制优先推荐 `SAFE`，遇到 `CAUTION` 明确告警且未经人工确认禁止自动执行脚本。
    
    ---
    
    ## 10 大视频技能分类与专项反推手册
    
    ### 分类与专项源码总览表
    
    | 序号 | 分类 / 模块 | 名称 | 数量 / 内容 | 核心适用场景 | 完整手册 |
    |---:|---|---|---:|---|---|
    | 0 | `benchmark` | 🧪 端到端实测基准 | 16 项实测 + 4 标杆 | 16 个头部 Skill 同题耗时、有声/无声与视觉观感实测对比 | 00-benchmarks-and-opus-showcase.md |
    | 1 | `general` | 🧱 框架与通用工具包 | 122 个 | 底层纯代码视频渲染引擎、多管线导演框架与通用视频工具包 | 01-general-frameworks.md |
    | 2 | `promo` | 📣 产品宣传与演示 | 123 个 | SaaS/App 发布片、商业广告、功能演示与 Landing Page 动效片 | 02-promo-and-demos.md |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  cayden970207/nb3-pixel-character-craft
    ⭐ 808 stars  |  🍴 93 forks  |  💻 Python  |  📅 2026-12-13
    🔗 https://github.com/cayden970207/nb3-pixel-character-craft
    📡 来源: 🚀 5天300+星
    🏷️ agent-skill, cc0, gamedev, godot, indie-game, isometric, nano-banana-3, pixel-art, sprite-sheet, top-down
    📝 Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

    README 摘要:
    # 🎨 Nano Banana 3 Pixel Character Craft **V2** (`nb3-pixel-character-craft`)
    
    > **V2 (`v2.0.0`) — Now Supporting 3 Camera Perspectives: Isometric 8-Dir (`iso8`) · Top-Down 4-Dir (`topdown4`) · 🆕 2D Side-Scroller Chibi (`side2`, MapleStory Style)!**  
    > **Pick a Studio Style Starter → Restyle into Your Character in Nano Banana 3 → Stamp onto 100% Clean-Room CC0 2-Bone IK Mannequins → Native-Pitch Extract & Auto-Mirror into a Game-Ready Sprite Sheet for Godot 4 / Unity / Phaser 3 / RPG Maker.**  
    > **V2 重磅升级：新增「2D 横版萌系视角（`side2` / 冒险岛风格）」——头身解耦 + 1px 对称轻弹步态 + 原生像素步距自动提取器，只需 1 次 1×4 生图即可自动镜像出左右双向完整行走动画！**
    
    ---
    
    ## 🆕 What's New in **V2** (`v2.0.0`)?
    
    1. **🍄 New 3rd Camera Perspective — `side2` 2D Side-Scroller Chibi (`side_chibi_64`, MapleStory Style)**:
       - **Decoupled Head & Body Kinematics**: Cute `24°` 3/4 face (both big glossy eyes clearly visible) paired with a flat `72°` 2D side-scroller body (`pitch = 0`, flat horizontal shoes locked on `y = 58–59`).
       - **Authentic Symmetric `1px` Bounce (`180ms/frame`) & Protruding Chubby Hands**: `f0 / f2` lift `+1px` with BOTH hands clearly outside hair/clothes so dark outfits or long wavy hair never bury the front fist; `f1 / f3` drop `-1px` into crisp horizontal scissor strides.
       - **4 Full CC0 Action Cycles**: `idle`, `walk`, `run`, `jump` (`256×128` R+L sheets + `192×108` → `2560×1440` `1×4` NB3 cards + `1024×1024` `ref_pose_idle_R.png`).
       - **Ultra-Low Cost**: **ONLY 1 NB3 `1×4` call** generates a complete Left + Right cycle (`L` auto-mirrored from `R`!).
    2. **🔬 V2 Native-Pitch Auto-Extractor (`--auto-pitch`)**:
       - Gradient autocorrelation detects NB3's exact rendered virtual-pixel block size automatically (`6.99×` / `7.15×` / `8.39×`, zero doubled outlines!), plus strict per-slot clamping (prevents wide curly hair neighbor bleed), enclosed magenta-hole keying, and outer black/warm outline JPEG despill (**`0.00%` leak**, **`= 10.6×` real pixels per virtual pixel at NB3 2K), and resolution-aware facial detail budget:
    
    | Archetype | Perspective(s) | Cell | Char Height | Proportions | Reference Games | Recommended NB3 Card (2K) |
    |---|---|---|---|---|---|---|
    | **`chibi_32`** | `iso8`, `topdown4` | `32×32` | `22–28px` | `~1.8` heads | Pokémon GBA/DS, Zelda: Minish Cap | **`4:3 2×4`** `104×78` (`22.2×`) ⭐ |
    | **`cozy_48`** | `iso8`, `topdown4` | `48×48` | `33–39px` | `~2.2` heads | Stardew Valley, Eastward, Moonlighter | **`4:3 2×4`** `140×105` (`16.5×`) ⭐ |
    | **`studio_64`** ⭐ | `iso8`, `topdown4` | `64×6

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  saadkamal/opensky
    ⭐ 730 stars  |  🍴 122 forks  |  💻 JavaScript  |  📅 2026-12-14
    🔗 https://github.com/saadkamal/opensky
    📡 来源: 🤖 AI / LLM / RAG | 新建 | open source ChatGPT alte
    🏷️ chatgpt, codex, computer-use, desktop-agent, desktop-automation, electron, gemini-live, hyprland, linux, macos
    📝 An experimental open-source alternative to OpenAI Skydive for macOS, Windows and Linux. Control your desktop by voice or text. I built Opensky with GPT-6.3 Astra in Codex.

    README 摘要:
    Español ·
      Français ·
      Deutsch ·
      Português ·
      العربية ·
      Kiswahili ·
      हिन्दी ·
      বাংলা ·
      简体中文 ·
      日本語 ·
      한국어 ·
      All languages →
    
      Download ·
      Shopping demo ·
      Desktop demo ·
      Quick start ·
      Screenshots ·
      Latency ·
      Engineering blog ·
      Models ·
      Costs ·
      Omarchy ·
      Contribute
    
    # An open-source alternative to OpenAI Skydive
    
    **Opensky lets you control your desktop by voice or text on macOS, Windows and Linux.**
    
    On a video call with an unfamiliar toolbar? Try **“Point to the mute button.”** Browsing a gallery? Try **“Download the one with the rings.”** Opensky can open apps, click, type and work across windows.
    
    What caught my eye in OpenAI’s Skydive demo was the speed. If I can find the button and click it myself before the assistant responds, I’ll just use the mouse. I started Opensky as an experiment to see how close I could get with public APIs.
    
    I built Opensky with **GPT-6.3 Astra in Codex**. Astra wrote the app and tests, helped me cut latency and packaged the builds for all three platforms. You choose the model when you run it.
    
    ## Download
    
    Opensky 0.7.0 · SHA-256 checksums · Build from source
    
    | Desktop | Download | First launch |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  shishkabob27/CardWars
    ⭐ 332 stars  |  🍴 73 forks  |  💻 C#  |  📅 2023-10-31
    🔗 https://github.com/shishkabob27/CardWars
    📡 来源: 🔧 开发/工具链 | 活跃 | Unity mobile game
    🏷️ unity
    📝 A port of the "Adventure Time: Card Wars" mobile game to PC.

    README 摘要:
    # Card Wars
    A port of the "Adventure Time: Card Wars" mobile game to PC.
    
    **Floop the Pig!** It's Adventure Time CARD WARS! Play the game inspired by the Adventure TIme episode, 'Card Wars'! Summon creatures and cast spells to battle your way to victory.
    
    ### CARD COMBAT!
    
    Command an army of awesome warriors, including Husker Knights, Cool Dog the Immortal Maize Walker, and even the Pig to destroy your opponent's forces! Place towers and cast spells to unleash ultimo attacks
    
    ### CUSTOM DECKS!
    
    Collect new cards to customize your deck for each opponent. Level up your creatures, spells, and towers, or fuse them together to make your cards even more powerful.
    
    ### HIGH STAKES BATTLES!
    
    Think you've got what it takes to be crowned a Cool Guy, or will you end up drinking from the Dweeb cup? Play as Finn Jake, BMO, Princess Bubblegum, Marceline, Flame Princess and more as you wind your way through the Land of Ooo!
    
    **It's CARD WARS!**
    
    ## Play Online
    
    **Play Card Wars Online**
    
    ## Download
    
    * Latest **Windows** Version
    * Latest **Mac** Version
    * Latest **Linux** Version
    
    ## Images
    
    ## Contributing
    Card Wars uses Unity 6000.0.85f2. No other dependencies are required.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#11  icodehq/icode-dive
    ⭐ 304 stars  |  🍴 11 forks  |  💻 Go  |  📅 2026-12-15
    🔗 https://github.com/icodehq/icode-dive
    📡 来源: 🤖 AI / LLM / RAG | 新建 | open source ChatGPT alte
    🏷️ chatgpt, codex, computer-use, desktop-agent, desktop-automation, electron, gemini-live, hyprland, linux, macos
    📝 Open-source alternative to OpenAI Skydive: local-first, cross-platform computer-use runtime (early development).

    README 摘要:
    iCode Dive
    
      Open-source alternative to OpenAI Skydive: local-first, cross-platform computer-use runtime (early development).
    
      
      
      
      
      
    
      Website &nbsp;·&nbsp;
      Features &nbsp;·&nbsp;
      Architecture &nbsp;·&nbsp;
      Build &amp; install &nbsp;·&nbsp;
      Roadmap
    
      
    
      The unified Console: searchable history, readable steps, frame previews, and full raw events in one workspace.
    
    ## What is iCode Dive?
    
    iCode Dive is an open-source computer-use runtime: a floating Dive Bar, an on-demand Console workspace, a transparent target Overlay, and a target-anchored Confirm Pill, driven by a single Go sidecar.
    
    Say or type a goal. iCode Dive observes the active window, asks a vision-capable model what to do, checks the action against your policy, shows what it is about to do on the target, and records every step. Side-effect actions can require explicit approval, run automatically, or stop at a dry-run plan. Your interaction surfaces are excluded from model screenshots by default.
    
    **Status: Phase 3C (pre-1.0).** The Go sidecar, desktop bridge, evaluation harness, Electron UI shell, push-to-talk voice input, managed local whisper.cpp speech-to-text, floating Dive Bar, Console workspace, Dive Overlay, Confirm Pill, first-run Onboarding, dry-run preview, history replay, tray and installer packaging are working. There is no signed public release yet.
    
    ## Why iCode Dive?
    
    - **Local-first, not cloud-locked.** Any OpenAI-compatible Chat Completions or Anthropic-compatible Messages endpoint works, including local runtimes such as Ollama, vLLM and LM Studio. Cloud providers are opt-in configuration. The built-in mock model keeps development and tests fully offline.
    - **Safe by default.** Only the active window is captured. Side-effect tools pass through dry-run / review / auto policy, optional approval, action limits, rate limits and no-change / repeat-call / repeat-click loop guards. Run history is written locally as JSONL and frames.
    - **Approval where your eyes are.** Coordinate actions raise a Confirm Pill next to the target with a countdown ring, hover-to-pause, `Return`/`Esc` shortcuts and focus release back to the target. Actions without an anchor stay in the Dive Bar. A per-display overlay rings the target and draws drag lines.
    - **Readable, auditable runs.** Structured events become human steps (`Looked at the screen`, `Clicked`, `Typed "..."`, `Finished — ...`) with timings, inputs, results, raw events, frame strips, Copy log and Copy JSONL. History repl

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#12  shenfu1/DeepAI-Face
    ⭐ 90 stars  |  🍴 0 forks  |  💻 None  |  📅 2026-12-14
    🔗 https://github.com/shenfu1/DeepAI-Face
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ ai-face-replacement, deep-face-recognition, deep-live-cam, deepface, deepfacelab, deepfake-detection, face, faceforensics, fake-image-detection, hyperswap
    📝 AI-powered media creation tool for image and video transformation, synthetic media generation, and advanced visual effects.

    README 摘要:
    # 🎭 DeepFake AI — AI-Powered Media Creation
    
    DeepFake AI is an artificial intelligence-based media creation tool designed to explore modern image and video manipulation technologies. It combines AI-powered processing with digital media customization, allowing users to experiment with visual transformations and create engaging multimedia content.
    
    From image-based effects to advanced video processing, the technology behind DeepFake AI demonstrates how artificial intelligence can be used to transform and enhance digital media.
    
    Whether you're interested in AI technology, digital creativity, or multimedia experimentation, this project provides an introduction to some of the possibilities offered by modern generative AI.
    
    ## 📌 Overview
    
    Artificial intelligence is changing the way digital images and videos are created, edited, and processed. Tasks that once required specialized software and considerable editing experience can now be explored through AI-powered tools.
    
    DeepFake AI focuses on AI-assisted media transformation. Depending on the supported models and available functionality, users can work with visual inputs, experiment with different processing options, and explore various media-generation techniques.
    
    The project is intended for users interested in understanding and experimenting with AI-based visual technologies.
    
    ## 📥 Download
    
    Ready to explore AI-powered media processing?
    
    Visit the download page below to access the available project files, documentation, and setup instructions.
    
    **Download:** GET DEEPFAKE AI
    
    ## 🚀 Main Features
    
    ### 🧠 AI-Powered Processing
    Use artificial intelligence to analyze and process visual media. AI-based models can recognize visual patterns and apply transformations according to the selected processing method.
    
    ### 🖼️ Image Transformation
    Explore image-processing capabilities and AI-assisted visual modifications. Supported operations may include facial feature processing, image enhancement, and visual adjustments.
    
    ### 🎬 Video Processing
    Work with video content using supported AI processing methods. Depending on the implementation, processing options may include frame analysis, visual transformations, and media export.
    
    ### ⚙️ Customization & Settings
    Configure available processing parameters to influence the final output. Depending on the model, options may include resolution, quality, processing preferences, and output formats.
    
    ### ✨ AI Technology Exploration
    Experiment with modern generative AI concepts and learn ho

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#13  Valen-Team/open-skydive
    ⭐ 38 stars  |  🍴 3 forks  |  💻 JavaScript  |  📅 2026-12-15
    🔗 https://github.com/Valen-Team/open-skydive
    📡 来源: 🤖 AI / LLM / RAG | 新建 | open source ChatGPT alte
    🏷️ ai-agent, chatgpt, codex, computer-use, computer-use-agent, deepseek, desktop-agent, electron, gemini, linux
    📝 Open-source, cross-platform alternative to OpenAI Skydive for macOS, Windows and Linux. Steer and annotate your desktop by voice or text with local ASR, OCR and click approval.

    README 摘要:
    Open-source, cross-platform alternative to OpenAI Skydive.Control and annotate your desktop by voice or text on macOS, Windows and Linux — with keyless Valen-Decision grounding, offline Mandarin &amp; English speech, MCP support and click approval.
    
    English · 简体中文 &nbsp; · &nbsp; HF Space · Try online · Comparison · Download · MCP · Quick start · Setup guide · Models &amp; privacy · Docs
    
      
      “Click morning slot.” Twelve seats, eighteen guests. Take over before the agenda is saved.
      ▶ Watch with sound · 14 s &nbsp;·&nbsp; Edited X11 recording · Synthetic speech · Scripted approval and takeover
    
    ## Why Open Skydive
    
    - **Zero-key visual grounding built in**: Uses Valen-Decision (`valen-2b`, free default API) to locate icons and controls, score action risk in a single forward pass, and verify post-action changes — no API key or subscription required.
    - **Cross-platform & open source**: Apache 2.0 on macOS, Windows and Linux — no ChatGPT Pro wall or regional lock.
    - **MCP Server for coding agents**: Connect **Claude Code**, **Codex** or **Cursor** via `node desktop/mcp.mjs` to observe screens, locate UI elements, draw live annotations, and trigger approved desktop actions.
    - **Offline bilingual speech & local shortcuts**: Optional ~134 MB Mandarin/English Sherpa-ONNX speech pack plus local Tesseract OCR and instant on-device shortcuts.
    - **Human-in-the-loop by default**: Guide-only annotation mode, pre-click review (always enforced on high-risk actions), instant pointer takeover, and double-`Esc` exit.
    
    | Capability | OpenAI Skydive | Open Skydive |
    | --- | --- | --- |
    | Open source & license | Proprietary | **Apache 2.0** |
    | Platforms | macOS only | **macOS, Windows, Linux (X11)** |
    | Access & pricing | ChatGPT Pro / Business Premium; region-gated | **Free, self-hosted, works anywhere** |
    | Zero-key visual mode | Requires Pro plan | **Built-in Valen-Decision free API (`bbox` + risk gate)** |
    | Bring your own model | OpenAI only | **Valen-Decision, DeepSeek, Gemini Live, OpenAI, compatible APIs or offline** |
    | Offline bilingual speech | Cloud streaming | **Local Mandarin & English (Sherpa-ONNX)** |
    | MCP for coding agents | No | **Yes (`open-skydive-mcp` for Claude Code, Codex, Cursor)** |
    | Guide-only & takeover | Interruption / takeover | **Click-through Guide mode + risk-gated review + pointer takeover + `Esc ×2`** |
    
    ## Download
    
    **v0.4.0** includes Moon Beat, guided speech pack installation and a model connectio
