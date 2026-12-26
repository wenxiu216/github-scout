📊 开源日报 — 2026-12-26
共发现 13 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  0x0funky/agent-sprite-forge
    ⭐ 7556 stars  |  🍴 745 forks  |  💻 Python  |  📅 2026-04-23
    🔗 https://github.com/0x0funky/agent-sprite-forge
    📡 来源: trending-daily
    🏷️ agent-skills, antigravity, claude-code, codex, gemini, grok, grok-build, pixel-art, sprite-generator
    📝 Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.

    README 摘要:
    # Agent Sprite Forge
    
    Languages: English | 繁體中文 | 简体中文 | 日本語 | 한국어
    
      
    
      
    
      Agent skills that turn a request into 2D game art: characters, moves, maps, and now whole games you can play in the browser.
      
      For Claude Code, Codex, Grok and Antigravity.
    
      Want it without the setup? We're thinking about a browser version: describe a character, get it back with all its moves. Would you use it? 3 questions →
      
      Using ASF in your product? We can adapt and maintain it for you. Talk to us on X →
    
      
      
      
      
      
      
      New in v1.0: from one hero to a playable game. Three kinds of games, made from paintings and played in the browser: an HD-2D boss battle, a side-scroller with real depth, a living map to walk through. See how · ▶ Watch the film
    
      Quickstart ·
      Playable games ·
      Real pixels ·
      Pixel looks ·
      Hibit style ·
      Prompts ·
      Routes and providers ·
      Pipeline ·
      Maps ·
      Showcase ·
      Tools ·
      Changelog
    
    ## One still → a whole game-ready sprite set
    
      Approve one generated still. Get every action of the character, keyed, looped, timed and exported for your engine.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  Gamer92000/echo-dot-assist
    ⭐ 3849 stars  |  🍴 348 forks  |  💻 C  |  📅 2026-09-21
    🔗 https://github.com/Gamer92000/echo-dot-assist
    📡 来源: trending-daily
    🏷️ assist, echo-dot, esphome-api, home-assistant, music-assistant, sendspin, voice-assistant
    📝 Turn Amazon Echos (Echo Dot 3, Echo Dot 2, Echo 2) into local Home Assistant voice satellites. Keeps Amazon's mic processing and wake word engine, replaces Alexa with a small C daemon speaking ESPHome or Wyoming. Multiroom music via Music Assistant, Bluetooth speaker and proxy, no cloud.

    README 摘要:
    # echo-dot-assist
    
    **Turn an old Amazon Echo into a Home Assistant voice satellite that never talks to Amazon.**
    
    The Echo keeps what it is good at: Amazon's microphone processing and wake word engine, so it still hears you across
    the room and over its own music. Only Alexa goes. In its place runs `hassmic`, a small daemon that Home Assistant finds
    as an ESPHome device, with no YAML and no add-on.
    
      
      
    
    > [!CAUTION]
    > **Vibecoded, unaudited, your risk.** Code, notes and docs were written by an AI (Claude) in conversation with the
    > author, and tried on one Echo of each model. The install unlocks the bootloader and writes the system partition: it
    > can brick the Echo. A mistake in the firewall or the updates could leave it online or open on your network. Read
    > what you run. No warranty, no support.
    
    ## Supported Echos
    
    |    | Echo                         | Model  | Codename                                 | Way in                                           |
    |----|------------------------------|--------|------------------------------------------|--------------------------------------------------|
    | ✅ | Echo Dot 3rd gen (2018)      | D9N29T | `donut`       | open the case, wires on test pads                |
    | ✅ | Echo Dot 2nd gen (2016)      | RS03QR | `biscuit`   | micro-USB, no soldering                          |
    | ✅ | Echo 2nd gen (2017)          | XC56PY | `radar`       | open the case, solder USB to the amplifier board |
    | ✅ | Echo Show 5 1st gen (2019)   | H23K37 | `checkers` | micro-USB, no soldering; the ring as a band on screen |
    | ✅ | Echo Show 8 1st gen (2019)   | C7H6N3 | `crown`       | micro-USB, no soldering; as checkers |
    | ✅ | Echo Show 5 2nd gen (2021)   | C76N8S | `cronos`     | micro-USB, no soldering; as checkers |
    | ✅ | Echo Show 8 2nd gen (2021)   | A8H3N2 | `athena`     | micro-USB, no soldering (a serial-port unlock); the ring as a band on screen |
    | ✅ | Echo Input (2018)            | C1125P | `cupcake`   | micro-USB, no soldering; no speaker (jack or Bluetooth), one LED |
    | 🚧 | Echo Dot 5th gen (2022)      | C2N6L4 | `cannoli`   | open the case, solder USB to test pads; `firebreak unlock --device cannoli --overlay` roots it with this port on it, nothing to build — not yet run on a Dot in that shape |
    | 🚧 | Echo Dot 4th gen (2020)      | B7W64E | `brownie`   | as the Echo Dot 5: test pads, `firebreak unlock --device brownie --overlay`; the port runs on one Echo Dot 4, put there by that command from stock and set up from a phone i

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  fursonek/smooth
    ⭐ 3597 stars  |  🍴 310 forks  |  💻 Rust  |  📅 2026-12-24
    🔗 https://github.com/fursonek/smooth
    📡 来源: 🚀 5天300+星
    📝 A bar, home panel, Start and window switcher for Windows 11, written in Rust

    README 摘要:
    Smooth
    A shell for Windows 11: a floating bar of glass islands, and one pill that grows into whatever you need.
    
    Smooth takes the place of the taskbar, the Start menu, Alt+Tab and the quick settings. It is one native program
    written in Rust, drawn by the compositor that Windows itself uses. No browser engine, no background service, no account.
    
    > **State: 0.5, early.** It runs, and it is careful with your taskbar, but it is young, so expect
    > rough edges. `smooth --try` starts it next to the normal taskbar and changes nothing.
    
    ## What it does
    
    **The bar** has one island per thing: apps, date and weather, memory, processor, disks, network, AI plan limits, GitHub
    activity, screen time, wallpaper. Drag islands and apps to reorder them. Icons grow under the pointer, windows show live
    previews that can be dragged to where the window should go, a program that wants you turns amber. It appears on every
    screen, at the bottom or at the top, and always in the middle, whatever is on it. It can hide by itself, always or only
    while a window reaches it: touch the edge of the screen and it comes out from under the pointer, spreading to both
    sides.
    
    Hover over a player on the bar to play, pause or skip tracks from its window preview. Smooth shows the controls the
    player offers to Windows when it can match the app to a single media session. Turn off *Settings → Home panel → Music*
    to hide these controls.
    
    **It answers to the touch.** Icons give way when pressed and hop when they open something, until its window is there. Buttons
    light up from the point of the click, islands rise to meet the pointer. There is a calm style without the bounces, and
    three speeds.
    
    **The pill** in the middle shows what matters now: the music with a live sound wave, a running timer, the next event, a
    notification, a volume change, a microphone or camera in use, a login code to copy. Click it and it becomes the home panel:
    
    - player with seeking, timer and focus mode;
    - stash: the last things you copied, and files you dropped on the pill, ready to be dragged out again into any program;
    - to-do list, notifications, calendar. “Dentist at 3 pm tomorrow” is enough to add an event.
    
    **What you copied** opens with Win+V: texts, links, colours, files, and pictures you can actually see.
    Type to search, arrows to choose, and Enter puts it right where you were typing. What you use often can be kept for good.
    
    **A screenshot** flies into the pill and waits there for a few seconds. Drag it straight into a

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  armanlife/arman-vpn-client
    ⭐ 2604 stars  |  🍴 166 forks  |  💻 Go  |  📅 2026-10-18
    🔗 https://github.com/armanlife/arman-vpn-client
    📡 来源: trending-daily
    🏷️ android-vpn, fastly, firefox-vpn, free-to-use, masque, unofficial, vpn, vpn-client
    📝 Unofficial Firefox VPN client for Android, Windows, macOS, and Linux. Works with your Mozilla account.

    README 摘要:
    **🇺🇸 English** &nbsp;/&nbsp; 🇨🇳 简体中文 &nbsp;/&nbsp; 🇷🇺 Русский &nbsp;/&nbsp; 🇮🇷 فارسی
    
    Arman VPN
    
    Unofficial project. Arman VPN is an independent project. It is not made, owned, sponsored, or endorsed by Mozilla, and is not affiliated with Mozilla in any way. See the disclaimer.
    
    ## What is Arman VPN?
    
    **Arman VPN** is a free, open-source VPN that works with a Firefox Account. It carries your internet traffic through Mozilla's servers, on **Fastly**'s infrastructure, over secure **HTTP/1.1, HTTP/2, and HTTP/3** tunnels.
    
    For **Android, Windows, macOS, and Linux**; completely free, with no ads.
    
    ## 🚀 Main features
    
    ✈️ Cross-platform: Android, Windows, macOS, and Linux
    
    📺 Android TV: works with the remote control
    
    ⭐ Very easy to use, with a simple interface
    
    🆓 Free: 50 GB a month for every Firefox Account
    
    🌐 Mozilla's servers: choose a country with a ping test, or let the app pick the best server
    
    ⚡ Fast, stable connections over HTTP/1.1, HTTP/2, and HTTP/3
    
    🦊 Looks like Firefox: connections to Mozilla start with Firefox's own TLS fingerprint (uTLS)
    
    🔀 Smart routing (split tunneling): choose the sites and apps that skip the VPN
    
    🧱 If your network blocks the connection: TLS fragmentation, upstream SOCKS5 proxy, and a relay server
    
    💾 Backup and import: your accounts and settings in one file, for another device or a server
    
    ⚙️ Advanced connection options: IPv4, IPv6, or dual-stack, and a custom MTU
    
    🔒 Encrypted DNS (DNS over HTTPS)
    
    🌍 15 languages, including English, Persian, Chinese, and Russian
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  ⚠️风险  Symbolia-Assurance/hybrid-cls-v2
    ⚠️ 命中风险词: poc —— 默认归排除区，需人工确认
    ⭐ 959 stars  |  🍴 91 forks  |  💻 Python  |  📅 2026-12-25
    🔗 https://github.com/Symbolia-Assurance/hybrid-cls-v2
    📡 来源: 🚀 5天300+星
    📝 Efficient KV-Cache & Fast-Weight Prefill for coding and language

    README 摘要:
    # Hybrid CLS-v2: Fixed-Size Context Memory for Long-Context LLMs
    
    -DEA584.svg)
    
    > **Paper & Figures:** PDF (`paper.pdf`) · Markdown (`paper/PAPER.md`) · LaTeX (`paper/paper.tex`) · Figures (`assets/`)
    
    `hybrid_cls_v2` is a standalone PyTorch (+ optional pure-`std` Rust) library that compresses long LLM contexts into a **fixed-size `27.19 MiB` cold state (`~142 MiB` active on GPU)** instead of keeping a growing $O(L)$ KV cache.
    
    It is **not** magic lossless compression past Shannon's limit. It targets real-world contexts with sparse important facts (codebases, contracts, logs, docs, multi-session agents) and returns an explicit **overflow signal** whenever dense recall exceeds capacity, so callers can fall back to full context instead of silently hallucinating.
    
    ---
    
    ## How It Works
    
    Module names follow McClelland et al.'s (1995) *Complementary Learning Systems* terminology (`neocortex.py` / `hippocampus.py`), but the actual implementation is four simple components:
    
    1. **Fixed `27.19 MiB` INT8 LoRA (`neocortex.py`):** Runs a 1-step online gradient update per chunk during `prefill()` over a frozen base model, using length-scaled LR, duplicate-chunk skipping, and a per-module Frobenius norm clamp (`||ΔW||_F  bool:\n    return score >= 80\n"
    token_ids = torch.tensor(list(source.encode("utf-8")), dtype=torch.long).unsqueeze(0)
    
    # 1. Compress context -> fixed-size cold state (with per-repo HMAC-SHA256 isolation)
    register = engine.prefill(
        model, token_ids, source_text=source, site_table=extractor.extract(source), repo_id="org/repo"
    )
    
    # 2. Materialize active GPU session once
    session = engine.materialize_session(model, register)
    
    # 3. Query with fail-closed overflow check
    query_ids = torch.tensor(list(b"verify_access(80)"), dtype=torch.long).unsqueeze(0)
    result = engine.query(model, session, query_ids, query_symbols=["verify_access"])
    assert not result.should_escalate_to_ol
    
    # 4. Incremental edit update (stays fixed-size)
    diff = 'API_SIGNING_KEY = "9a7e4c1b8f20d635e1a4b9c7d2f08351"\n'
    diff_ids = torch.tensor(list(diff.encode("utf-8")), dtype=torch.long).unsqueeze(0)
    register = engine.update_diff(model, register, diff_ids, diff_text=diff)
    ```
    
    For mixed workloads, `HybridServingRouter` routes short single-turn prompts (`L < 8192`, `queries == 1`) straight to native KV (zero TTT prefill cost) and routes long or multi-query sessions to CLS-v2:
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  anomalyco/bloodshot
    ⭐ 864 stars  |  🍴 27 forks  |  💻 C  |  📅 2026-12-25
    🔗 https://github.com/anomalyco/bloodshot
    📡 来源: 🚀 5天300+星
    📝 A code-first film studio written in Blood

    README 摘要:
    **A code-first film studio written in Blood.**
    
    Install · Example films · Make a film · Docs
    
    > [!WARNING]
    > **Bloodshot is early (`0.1.0`) and will change a lot, with no backward compatibility before `1.0`.**
    > It targets Blood `0.0.23`.
    
    Write a film in code instead of clicking through five different apps. Bloodshot
    combines 3D modeling, path tracing, simulation, 2D motion graphics, compositing,
    editing, and sound mixing in one codebase. Each film compiles to a single ~5 MB
    native binary with no third-party runtime libraries, and every frame renders
    independently with deterministic output — so you can preview, verify, or split
    any frame across machines in any order and get the same pixels and audio.
    
    - **3D modeling & textures.** Build meshes in code with lathes, sweeps, lofts, splines,
      subdivision, and parallel sparse SDF sculpting and booleans (up to `1024³`). Bake 16-bit
      procedural PBR textures and HDR environments directly in Blood, or import and export glTF/GLB.
    - **Path tracing & shading.** Hardware-accelerated MetalRT on Apple Silicon (plus headless
      Linux CPU/WGSL) with OpenPBR materials, dispersion, subsurface scattering, wetness, hair
      fibers, physical cameras (depth of field and shutter motion blur), AgX/OCIO film-stock
      grading, and optional Open Image Denoise.
    - **Simulation & FX.** Fluids, splashes, shallow water and wet films, fire and smoke plumes,
      fracture, hair grooming, procedural trees and foliage, particles, electrical arcs, and
      character rigging with lip-sync visemes.
    - **2D motion & compositing.** Kinetic typography, isolated layers, masks, mattes,
      planar and point tracking, custom GPU shaders, and linear EXR plates.
    - **Editing & delivery.** Multi-track timeline and `project` CLI with cuts, speed ramps,
      LUTs, and H.264, HEVC, ProRes, and EXR export.
    - **Sound & mastering.** Keep picture and sound on one beat grid. Synthesize foley and music,
      trigger sample kits, duck music under dialogue, and master to a BS.1770-4 loudness target.
    - **Built for fast iteration and agents.** Check every frame on the CPU in milliseconds for
      clipping, overlaps, and pops before rendering. Inspect any pixel with `--pick`, search the
      API with `catalog`, measure renders with `measure` and `qa`, and adjust typed parameters
      with `--set` without recompiling.
    
    ## Install
    
    Bloodshot ships standalone CLI builds for **macOS arm64** and **Linux x86_64** from
    Anomaly Releases. Pick whichever

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  erfanzar/inferrax
    ⭐ 806 stars  |  🍴 61 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/erfanzar/inferrax
    📡 来源: 🚀 5天300+星
    🏷️ anthropic-api, apple-silicon, inference, llm, metal, mlx, moe, openai-api, rust, safetensors
    📝 Independent Rust + Metal 4.1 LLM inference and serving engine for Apple Silicon — runs 95B MoE models in ~23 GiB RAM

    README 摘要:
    # Inferrax
    
    Native Rust and Metal inference engine and OpenAI/Anthropic server for Apple Silicon. Reads MLX SafeTensors, pre-packed `.rax` checkpoints, and Hugging Face repos directly with no Python, MLX runtime, or `llama.cpp` dependency, and runs 95B-A7B MoE checkpoints in ~23 GiB of unified memory with zero macOS swap.
    
      
        
        
      
      Apple M5 Max (40-core GPU, 64 GiB, macOS 27.3, Metal 4.1). Short-prompt greedy decoding (128 output tokens), Mach phys_footprint peak memory. Full methodology, long-context sweeps (4K to 120K), and reproduction scripts are in BENCHMARKS.md.
    
    > [!NOTE]
    > Apple Silicon macOS only, inference-only. Developed and benchmarked on Apple M5 Max/Pro (Metal 4.1 NAX `tensor_ops::matmul2d`). Metal 4.0 and Metal 3.2 fallback paths (`simdgroup_matrix` batched prefill and resident GPU MoE) are tested locally via `EMLX_METAL_VERSION` and community M2 Pro reports (Issue #5); M1-M4 hardware coverage is still being hardened.
    
    ## Quick start
    
    ```bash
    cargo build --release --locked
    
    # Direct Hugging Face pull + unified serve + Ollama-style agent launcher
    ./target/release/inferrax --model erfanzar/Qwen4-rax --harness xerxes --cc 4 --max-model-len 131k --quant mxfp4
    ./target/release/inferrax launch claude   --model lmstudio-community/Qwen4-35B-A3B-MLX-4bit --max-model-len 131k --kv-cache int8
    ./target/release/inferrax launch codex    --model lmstudio-community/Qwen4-35B-A3B-MLX-4bit --max-model-len 131k --kv-cache int8
    ./target/release/inferrax launch hermes   --model lmstudio-community/Inkling-2-Mini-MLX-4bit --max-model-len 131k
    ./target/release/inferrax launch opencode --model ./local-model -- --continue
    
    # Pack any local dir or HF repo into a zero-requant .rax checkpoint (single file or sharded) and push to HF Hub
    ./target/release/inferrax pack  /path/to/model --out ./model-mxfp4.rax --quant mxfp4
    ./target/release/inferrax inspect ./model-mxfp4.rax --verify
    ./target/release/inferrax push  ./model-mxfp4.rax your-org/model-rax --private
    
    # Run a 95B-A7B MoE (46.55 GiB on disk) in ~23 GiB RAM on a 32-36 GiB Mac
    ./target/release/inferrax serve --model /path/to/Mistral-Large-5-95B-A7B \
      --quant mxfp4 --expert-cap 19g --max-model-len 131k --cc 4 --port 8085
    
    # Serve Qwen4-35B-A3B with MXFP4 DFlash2 speculative decoding + INT8 KV cache (up to 321 tok/s)
    ./target/release/inferrax serve --model /path/to/lmstudio-community/Qwen4-35B-A3B-MLX-4bit \
      --draft /path/to/RadixArk/Qwen4-35B-A3B-Dflash2 --draft-format mxfp4 --kv-cache i

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  ConnorAILaurent/PawMuse
    ⭐ 801 stars  |  🍴 37 forks  |  💻 None  |  📅 2026-12-22
    🔗 https://github.com/ConnorAILaurent/PawMuse
    📡 来源: 🚀 5天300+星
    🏷️ 3d-pet, ai-agent, ai-desktop-pet, desktop-companion, indie-app, macos, productivity, tauri, threejs, windows
    📝 🐾 PawMuse (爪语) — 3D/2D 活体键鼠同步 AI 伴宠（Yamaha C5 四手联弹 · AI 晨晚报 · 4席云端合租 · 实宠照 0.1s 变 3D）| Live 3D Desktop AI Pet for macOS, Windows & Web

    README 摘要:
    🐾 PawMuse · 爪语
    
    把一只会看鼠标、陪你弹钢琴、送 AI 晨晚报、还能拉室友合租的 3D 活体小宠，养在你的桌面右下角。
    
      简体中文 · English ·
      📖 使用指南 ·
      🪟 Windows 安装指南 ·
      🔒 隐私承诺 ·
      📝 更新日志
    
      
      
      
      
    
      
      
      
      
    
      🎬 观看 / 下载官方有声宣传片（1080p MP4）
      &nbsp;·&nbsp;
      ✨ 如果你也喜欢这只陪你码字的 3D 小柴犬，欢迎点亮右上角 ⭐ Star 支持！
    
    ---
    
    ## 📦 立即下载与体验（v2.2.0）
    
    无需折腾复杂配置，支持**网页免装直玩（v2.2.0）**与 **macOS / Windows 原生桌面端**（全新 **灵笺轻记深度融合**：桌宠第 3 栏「📋 今日任务」多任务口语拆解 + 对话减负 + 2 分钟破冰 + 浓缩黑磨砂临期提醒卡与轻声语音 · 最左侧 **「📚 使用手册 · 智能查」** 22 条全功能指南与一键直达 · **2–4 人活体同居小屋**：全员自主动作 + 成员今日亲密等级/字数名片 + 跨宠互动主人即时通知 + 指定收件人私密火漆邮件 · **桌面真·原地覆盖自更新**与左侧 **「💬 意见反馈」**）：
    
    | 平台 | 推荐安装包 / 入口 | 大小 | 适用环境与说明 |
    | :--- | :--- | :---: | :--- |
    | 🌐 **Web 网页版** | **pawmuse.feixucoffee.xyz** | `0 MB` | 浏览器打开即玩，免安装免费领养 25 款经典+网红 3D/2D 宠物 |
    | 🍎 **macOS 桌面端** | **PawMuse-macOS-arm64.dmg** | `24.3 MB` | Apple Silicon（M1–M4，macOS 12+）常驻桌面挂件 + 原地覆盖自更新 + 顶栏「爪语」快捷切换 |
    | 🪟 **Windows 桌面端** | **PawMuse-Windows-x64-setup.exe** | `24.0 MB` | Windows 10 / 11 (x64) 常驻桌面挂件 + 自动/手动更新 + 系统托盘一键切换 |
    | 🎬 **官方有声宣传片** | **PawMuse-Official-Launch-16x9.mp4** | `1080p MP4` | 1920×1080 高清官方有声宣传片 |
    | 🔐 **完整性校验** | **SHA256SUMS.txt** | `SHA-256` | 全部 Release 资产的官方 SHA-256 校验值 |
    
    > **💡 首次安装与常驻提示**：
    > - **macOS** 首次打开如遇系统安全提醒，请前往 **「系统设置 → 隐私与安全性」** 下滑到底部点击 **「仍要打开」** 完成官方信任授权；按需开启「辅助功能」与「输入监控」即可体验全系统跨窗口键鼠同步（正文 0 字节采集）；

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  calmrocks/ai-engineer-notebooks
    ⭐ 801 stars  |  🍴 89 forks  |  💻 Jupyter Notebook  |  📅 2026-08-11
    🔗 https://github.com/calmrocks/ai-engineer-notebooks
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | prompt engineering tool
    🏷️ ai-agents, ai-engineer, ai-engineering, fine-tuning, forward-deployed-engineer, generative-ai, google-colab, groq, jupyter-notebook, llm
    📝 Free, hands-on AI Engineering course in Python notebooks. Build RAG, AI agents, and LLM evals from scratch with raw APIs, without LangChain or agent frameworks. Covers tool calling, hybrid search, MCP, prompt injection, LLMOps, and model serving. Runs in Google Colab on a free API key.

    README 摘要:
    # AI Engineer Notebooks
    
    **English** | 简体中文
    
    **A free, hands-on AI Engineering course in Python notebooks. Build RAG, AI agents,
    and evals from scratch with raw LLM APIs, without LangChain or any agent framework.**
    
    Every notebook opens in Google Colab, and the core course runs on a free API key with
    no credit card. You write the retrieval, the agent loop, and the evals yourself, so you
    know what a framework does before you decide to use one.
    
    **Start now:** run the setup notebook
    · quick start · pick a path by goal · see the roadmap
    
    **Featured in** KDnuggets, 5 Free Courses to Learn AI Engineering,
    and AlphaSignal.
    
    ## What you'll build
    
    - **RAG from scratch:** embeddings and vector search in NumPy, BM25 hybrid search,
      reranking, chunking, and a way to diagnose wrong answers.
    - **AI agents from scratch:** the tool-calling loop, tool design, budgets, human
      approval, and an agent that issues refunds under a policy.
    - **Evals you can trust:** golden sets, an LLM judge checked against human labels, and
      regression tests that block a bad change.
    - **The production side:** prompt-injection defenses, tracing, retries and fallbacks,
      and the arithmetic for serving a model on GPUs.
    - **Five case studies** that combine these, then a
      capstone you build and deploy yourself.
    
    ## Who this is for
    
    - **Software and backend engineers** moving into AI engineering.
    - **Developers who want to understand RAG and agents** without depending on a framework.
    - **Anyone preparing for interviews** for AI Engineer, Forward Deployed Engineer (FDE),
      Applied AI, or Solutions Engineer roles.
    
    **Prerequisites:** you can read and write Python, and you've called a web API before.
    You don't need a machine learning background or a GPU.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  cihataykas/talktofit-3d-exercises
    ⭐ 782 stars  |  🍴 107 forks  |  💻 Python  |  📅 2026-12-23
    🔗 https://github.com/cihataykas/talktofit-3d-exercises
    📡 来源: 🚀 5天300+星
    📝 680 exercises in 3D on a male and a female body, with players for the web, iPhone and Android.

    README 摘要:
    # TalktoFit 3D Exercises
    
    680 exercises in 3D, on a male and a female body, with players for the web, iPhone and Android.
    
    **Try it in your browser**
    
    Turn the body, slow it down, look at one muscle, or switch between the correct form and two or three common mistakes while it moves. There are no videos: every exercise is a small motion file, about 160 KB, drawn live.
    
    Every movement is written as code, without videos or motion capture. PROVENANCE.md says where each part comes from. Made for TalktoFit, a workout app for iPhone.
    
    **Türkçe:** Erkek ve kadın modelde 680 egzersiz, web, iPhone ve Android oynatıcılarıyla. Modeli döndürebilir, yavaşlatabilir, tek bir kası gösterebilir, doğru form ile sık yapılan hata arasında geçebilirsin. Video yoktur, her hareket canlı çizilir.
    
    ## Run it
    
    You need Node.js 22 or newer.
    
    ```bash
    npm install
    npm run dev
    ```
    
    The files take about 300 MB.
    
    ## Use it on the web
    
    Copy `web/src/player` into your project, install `three`, and put the `data` folder on your server.
    
    ```ts
    import { ExercisePlayer } from './player'
    
    const player = new ExercisePlayer(canvas, { data: '/data' })
    await player.load('barbell-bench-press', 'female', [1, 0.4, 0.4])
    
    player.speed = 0.5
    player.select(1)                                      // only the first muscle
    player.compare({ id: 'flare', region: 'elbows' })        // show a mistake
    player.compare({ id: 'flare', region: 'elbows' }, false) // the same view with good form
    player.compare(null)                                   // back to the whole body
    ```
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#11  LHRLAB/ChatKBQA
    ⭐ 341 stars  |  🍴 32 forks  |  💻 Python  |  📅 2023-08-29
    🔗 https://github.com/LHRLAB/ChatKBQA
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | knowledge base question 
    🏷️ finetuning, graph-database, knowledge-graph, large-language-models, semantic-parsing, sparql-query
    📝 [ACL 2024] Official resources of "ChatKBQA: A Generate-then-Retrieve Framework for Knowledge Base Question Answering with Fine-tuned Large Language Models".

    README 摘要:
    # ChatKBQA
    
    Official resources of **"ChatKBQA: A Generate-then-Retrieve Framework for Knowledge Base Question Answering with Fine-tuned Large Language Models"**. Haoran Luo, Haihong E, Zichen Tang, Shiyao Peng, Yikai Guo, Wentai Zhang, Chenghao Ma, Guanting Dong, Meina Song, Wei Lin, Yifan Zhu, Luu Anh Tuan. **Findings of ACL 2024** \[paper\]. 
    
    ##  Overview 
    
    ##  General Setup 
    
    ### Environment Setup
    ```
    conda create -n chatkbqa python=3.8
    conda activate chatkbqa
    pip install torch==1.13.1+cu117 torchvision==0.14.1+cu117 torchaudio==0.13.1 --extra-index-url https://download.pytorch.org/whl/cu117
    pip install -r requirement.txt
    ```
    
    ###  Freebase KG Setup
    
    Below steps are according to Freebase Virtuoso Setup. 
    #### How to install virtuoso backend for Freebase KG.
    
    1. Clone from `dki-lab/Freebase-Setup`:
    ```
    cd Freebase-Setup
    ```
    
    2. Processed Freebase Virtuoso DB file can be downloaded from Dropbox or Baidu Netdisk (WARNING: 53G+ disk space is needed):
    ```
    tar -zxvf virtuoso_db.zip
    ```
    
    3. Managing the Virtuoso service:
    
    To start service at `localhost:3001/sparql`:
    ```
    python3 virtuoso.py start 3001 -d virtuoso_db
    ```
    
    and to stop a currently running service at the same port:
    ```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#12  manurueda/dardo
    ⭐ 176 stars  |  🍴 12 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/manurueda/dardo
    📡 来源: 🤖 AI / LLM / RAG | 新建 | open source ChatGPT alte
    🏷️ ai-agent, chatgpt, claude, claude-code, codex, computer-use, computer-use-agent, desktop-agent, desktop-automation, macos
    📝 Control your Mac by voice. An open-source alternative to OpenAI Skydive that runs on the Claude plan you already have, through your own Claude Code. Also with a ChatGPT plan or a model of your own. Your voice stays on your Mac. Written in Rust.

    README 摘要:
    English &nbsp; Español &nbsp; Français &nbsp; Deutsch &nbsp; Italiano &nbsp; Português &nbsp; 日本語 &nbsp; 한국어 &nbsp; 简体中文
    
    How to run your Macwith both hands around a cup of coffee
    
    Tell your Mac what to do. It looks at the screen, clicks, types, and checks that it worked.
    
      
      
      
      
      
      
      
    
      
        
        
        
        
      
      This is a drawing. The film, in one take and with a clock, comes next.
    
    Dardo is an open-source agent for your computer that you talk to. It hears you with a speech model on your own Mac, and it thinks with the Claude or ChatGPT plan you already have, or with a model of your own.
    
    Dardo began as Freefall by Walid Boulanouar, and is an independent rewrite of it in Rust: one program of 44 MB in place of a Swift app with a Python program beside it. What is different.
    
    Download for Mac, or let Claude install it for you.
    
    ## What you can say
    
    You sayDardo
    ⚡ At once“Open Notes”Opens Notes
    “Scroll down”Moves the page
    “Two”Goes to the second tab of your terminal
    “Press Save”Presses the button with that name
    ✍️ Write“Type I'll be late and send it”Types it where you are, and sends it
    “Tell Ana that Thursday at two works”Finds her mail and answers it
    🔎 Find“When is lunch with Marta?”Looks in your calendar and tells you
    “Show me where the clock is”Points at it, and clicks nothing
    📋 Long jobs“Find a train, put it in my calendar and tell Marta”Does one after the other, and crosses them off a list

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#13  xiaozealer/kakapo
    ⭐ 56 stars  |  🍴 3 forks  |  💻 Python  |  📅 2026-12-23
    🔗 https://github.com/xiaozealer/kakapo
    📡 来源: 📖 阅读/内容平台 | 新建 | audiobook text-to-speech
    🏷️ ai-agents, apple-silicon, audio-drama, audio-editor, audiobook, local-ai, local-first, mcp, mlx, music-generation
    📝 Kakapo — an AI-native audio studio with swappable models and plugins

    README 摘要:
    Design voices, direct a cast and score a scene. Ask AI Kakapo to edit the mix in your own words.
    
      
    
     &nbsp;AI KakapoReads the open timeline. Ask for an edit and audition it before applying.
     &nbsp;Community pluginsAdd an effect or menu action. AI Kakapo can discover it by what it does.
    
     &nbsp;MCP serverLet Claude Code or another agent generate audio or propose an edit to a selected clip.
     &nbsp;Any audio modelSwap compatible Hugging Face models per task. Connect other architectures with a plugin.
    
    Install Kakapo · Audio gallery · Guide · 中文
    
    ## Trailer
    
    Turn on sound in each player. GitHub starts videos muted.
    
    https://github.com/user-attachments/assets/57fd45c9-b19a-45d9-952a-fe3d5f088064
    
    ## The Lighthouse · From EPUB to audio drama
    
    **Three Knocks** · Chapter 2 · Full stereo mix · 0:56
    
    https://github.com/user-attachments/assets/33a80265-9109-496d-a4da-618d7f07f49d
    
    At **0:16**, Mother speaks through the radio. At **0:32**, the music cuts out. Three knocks. At **0:50**, listen to where her voice comes from.
    
    ### AI Kakapo
    
    Kakapo split the EPUB into lines for four voices. After directing the cast, we asked AI Kakapo to place wind, a radio switch, static, knocks and footsteps against the dialogue. Then we asked for one more edit.
    
    > “Generate 32 seconds of instrumental music for the beginning of this chapter. Low pulsing cello and an unsettling sustained bass drone, psychological horror, no melody, no vocals. Leave the ending without music. Keep the existing effects.”
    
    The five effects shown here used a separate Sony Woosh plugin marked for noncommercial use. Kakapo does not include that plugin.
    
    Read the chat up close · Five timed effects and a 32-second score
    
     
    
    ## Studio tour
    
