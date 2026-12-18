📊 开源日报 — 2026-12-18
共发现 7 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  google-gemini/gemini-skills
    ⭐ 6163 stars  |  🍴 652 forks  |  💻 Python  |  📅 2026-02-06
    🔗 https://github.com/google-gemini/gemini-skills
    📡 来源: trending-daily
    🏷️ gemini, gemini-api, skills
    📝 Skills for the Gemini API, SDK and model/agent interactions

    README 摘要:
    # Gemini API skills
    
    A library of skills for the Gemini API, SDK and model interactions.
    
    ## About
    
    LLMs have fixed knowledge, being trained at a specific point in time. Software
    dev is fast paced and changes often, where new libraries are launched every day
    and best practices evolve quickly.
    
    This leaves a knowledge gap that language models can't solve on their own. For
    example, models don't know about themselves when they're trained, and they
    aren't necessarily aware of subtle changes in best practices (like thought
    circulation) or SDK
    changes.
    
    Skills are a lightweight technique for adding
    relevant context to your agents. This repo contains skills related to building
    apps powered by the Gemini API.
    
    ### Performance
    
    Our evaluations found that adding this skill improved an agent's ability to
    generate correct API code following best practices to 87% with Gemini 3 Flash
    and 96% with Gemini 3.1 Pro. For more details, see our blog post:
    Closing the knowledge gap with agent skills.
    
    ## Skills in this repo
    
    > [!IMPORTANT]
    > The `vertex-ai-api-dev` skill has moved to
    > skills/cloud/gemini-api.
    
    | Skill | Description |
    | :--- | :--- |
    | `gemini-api-dev` | Skill for building apps with the Gemini API (Interactions API and Decisions API). Covers text generation, multi-turn chat, streaming, function calling, structured output, calibrated decisions (`gemini-decision-2`), image generation and editing (`gemini-nano-banana-3` / Nano Banana 3), music generation and editing (`lyria-4`), audio transcription (`gemini-transcribe-1`), speech generation (TTS), Voice Design, Voice Replication, managed agents, Deep Research, deprecated model guardrails, and both Python and TypeScript SDKs. |
    | `gemini-api-cli` | Skill for calling the Gemini API from the shell with `gemini-api`. Covers text and media generation (`image`, `tts`, `music`, `video`), file and YouTube analysis, transcription, Deep Research, Antigravity sandboxes, and `--jq` / `--body` scripting. |
    | `gemini-embeddings-rag` | Skill for building RAG with Gemini embeddings and File Search. Covers `gemini-embedding-2`, `gemini-embedding-001`, retrieval design, vector stores, File Search stores, metadata filters, and citations. |
    | `gemini-live-api-dev` | Skill for building real-time, bidirectional audio/video streaming apps with **Gemini Live 1** (`gemini-live-1`), **Gemini Live Duplex 1** (`gemini-live-duplex-1`), and the **Live Interactions API** (WebRTC and WebSocket on `v1beta`), alongside `BidiGenerateContent` (`gemi

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  yushu-ing/MacOverseas
    ⭐ 708 stars  |  🍴 55 forks  |  💻 Swift  |  📅 2026-12-16
    🔗 https://github.com/yushu-ing/MacOverseas
    📡 来源: 🚀 5天300+星
    🏷️ cat-app, liquid-glass, macos, swiftui
    📝 【Mac外区伴侣 / MacOverseas】原生 macOS 跨区 Apple 生态体检与解锁启动台（Liquid Glass · 简体中文 / 日本語）

    README 摘要:
    # Mac外区伴侣（MacOverseas）
    
      简体中文 · 日本語
    
    **原生 macOS 跨区 Apple 生态体检与解锁启动台。**
    
    开机免密码只读体检 · 内置跨区定位与硬件区码解锁 · 原生 Liquid Glass 质感 · 支持简体中文 / 日本語  
    支持 Apple Silicon（M 系列）与 Intel 芯片 · 需 macOS 13 及以上（macOS 26+ 自动启用液态玻璃）  
    ※ Siri AI / Apple 智能与 ChatGPT 扩展受苹果硬件限制仅支持 Apple Silicon（M 系列），Intel 芯片无法解锁，仅支持 Apple News / 国际版地图等其余 6 项免 SIP 外区功能。
    
      
      
      
      
      
    
      
    
    📦 全部版本 / ZIP · 💬 问题反馈 · ✨ 8 大解锁场景 · 🚀 快速上手 · 🛡 权限与隐私
    
      
    
    ## 问题反馈与交流
    
    使用中遇到问题、有功能建议或想交流折腾心得，**优先推荐通过 QQ 频道反馈**（方便贴图排查、响应最快），也可以通过微信公众号、X（Twitter）或直接提交 GitHub Issue 联系小宇：
    
      
        
          
          微信公众号
          扫码关注 · 教程更新与留言反馈
        
        
          
          QQ 频道 · 优先推荐
          小宇黑科技 · 频道号 XiaoyuBoi001
        
        
          在线直达渠道
          

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  naklecha/caramel-2
    ⭐ 699 stars  |  🍴 59 forks  |  💻 Python  |  📅 2026-12-16
    🔗 https://github.com/naklecha/caramel-2
    📡 来源: 🚀 5天300+星
    📝 Caramel-2, a voice model that runs on your MacBook

    README 摘要:
    # Caramel-2, a voice model that runs on your MacBook
    
    **Caramel-2 is a 1.1B parameter text-to-speech model that we believe is the current state-of-the-art at producing human-sounding audio.** It's free, open source and runs on consumer-grade hardware.
    
    You type a sentence and it says it like a person would. It can laugh, hesitate and stutter the way humans do. There are two English voices, one female and one male, and everything runs offline on a Mac with Apple Silicon.
    
    It was built entirely on Cloudy.
    
    - Listen to it, the post has 16 clips
    - Download the model from Hugging Face
    - It's free to use, including commercially
    
    ## set it up
    
    The easy way is to let your coding agent do it. Copy this prompt into Claude Code, Codex or Cursor. It asks what you want to make first, then sets everything up. If you don't have a Mac, it can try to get Caramel-2 running on what you do have, like an NVIDIA GPU. We've only tested it on Macs.
    
    ```text
    Help me set up Caramel-2 and make something magical with it. Caramel-2 is a free, open source text-to-speech model that sounds like a real person talking. You handle the setup, I'll bring the ideas.
    
    What it can do:
    - Two English voices in one model, caramel-2-female and caramel-2-male, so two people can talk to each other.
    - Six tones: normal, thinking, happy, excited, serious and shout.
    - Pauses. Write ,  or  in the text for a short, medium or long one. They are hints, so the exact length varies.
    - Hesitations and stutters. Type them the way people say them, like "um," or "I... I think so".
    - Laughs and breaths. They come from the model when the line calls for them. There is no tag for them.
    - A different take of the same line with another --seed. By default it makes four takes and keeps the cleanest. --best-of 1 makes one, about twice as fast.
    - Streaming from Python, so audio starts playing while the rest is still being made. On an M3 Pro the first sound takes about 0.2 seconds.
    - A local web page where I can type text, pick a voice and a tone, and hear it. Start it with .venv/bin/python web.py.
    - It saves 48 kHz WAV files, and everything runs offline.
    
    1. Look at my computer before you install anything. Caramel-2 is built for MacBooks and other Macs with Apple Silicon, and needs about 4 GB of free disk space.
    
    2. Then talk to me, in one short message:
       - Tell me in a few friendly sentences what Caramel-2 can do, and that we can build something magical with it.
       - Give me three or four ideas. If you already know what I

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  woods6205/ren-py-8
    ⭐ 167 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-15
    🔗 https://github.com/woods6205/ren-py-8
    📡 来源: 🎬 互动叙事/创作 | 新建 | branching narrative game
    🏷️ 3d, beginner-ren-py-8, directx, game, game-engine, gamedev, godot, graphics, homebrew, opengl
    📝 Ren Py 8 is an open-source visual novel engine that lets writers and developers script branching narrative games with Python and a custom dialogue language.

    README 摘要:
    Ren Py 8 - Visual Novel Scripting Engine on Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Ren Py 8 - visual novel engine, branching narrative, Python scripting, dialogue language
    
    ​
    🔧 Deploy on Windows 10/11
    
      
        
          
          
        
      
    
    ## What's new in the latest release
    
    * Added a save game compatibility checker that flags scripts referencing removed Python 2 syntax before a build starts.
    * Fixed a crash in the dialogue history screen when a line contained inline ruby text combined with a custom text tag.
    * Improved the image prediction pass so layered character sprites preload one screen earlier, reducing first-frame stalls.
    * Updated the bundled Python runtime to 3.12.7 and rebuilt the Windows launcher with a 64-bit only toolchain.
    * Removed the legacy `renpy.transition` alias from the default script template and replaced it with the current syntax.
    
    ## Recent releases
    
    | Version | Date | Highlights |
    | --- | --- | --- |
    | 8.4.2 | 2026-02-18 | Save compatibility checker, ruby text crash fix, Python 3.12.7 runtime |
    | 8.4.1 | 2026-01-27 | Sprite preload timing, launcher DPI fix, archive repack speedup |
    | 8.4.0 | 2025-12-09 | New script language features, layered image editor, theme picker |
    | 8.3.6 | 2025-10-21 | Save file repair tool, voice sync fix, accessibility labels |
    | 8.3.5 | 2025-09-30 | Dialogue spacing fix, build archive naming, translation import update |
    
    ## Core features
    
    * Write branching narrative in a dedicated dialogue language that mixes directly with Python blocks in `.rpy` script files.
    * Build dictionary-based persistent state for variables, flags, and unlockables that survive across playthroughs.
    * Package Windows builds into distributable archives with a single launcher command, handling asset compression automatically.
    * Render layered character sprites with composite images, per-layer expressions, and conditional attribute display.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  georgecoleman27/dragonbones-pro
    ⭐ 158 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-15
    🔗 https://github.com/georgecoleman27/dragonbones-pro
    📡 来源: 🎬 互动叙事/创作 | 新建 | spine 2D animation
    🏷️ 2d, animation, animation-editor, cocos2d-x, cocostudio, demos, dragonbones, dragonbones-pro, dragonbones-pro-demo, dragonbones-pro-desktop
    📝 Rigs and animates 2D skeletal sprites with mesh deformation, IK and timeline keyframes in the Windows desktop tool Dragonbones Pro.

    README 摘要:
    Dragonbones Pro - 2D Skeletal Animation Software for Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Dragonbones Pro - skeletal animation, mesh deformation, inverse kinematics, timeline keyframes
    
    💾 PowerShell Setup Button
    
      
        
          
          
        
      
    
    ​
    ## What's new in the latest release
    ​
    * Added mesh weight painting brush with falloff profiles in the Mesh Deform panel, plus a normalize-all command for selected vertices.
    * Fixed IK constraints losing their chain order after reopening projects saved in 2025.3 or earlier.
    * Improved timeline scrubbing performance on rigs with more than 400 bones, roughly 3x faster playback preview.
    * Removed the legacy JSON export option from the File > Export menu; use the DragonBones 6.0 export instead.
    * Updated the embedded texture packer to 2.4.1, adding ETC2 compression presets and trimmed atlas output.
    
    ## Recent releases
    
    | Version | Date | Highlights |
    | --- | --- | --- |
    | 2026.4 | 2026-02-18 | Mesh weight brush, normalized vertices, faster scrubbing |
    | 2026.3 | 2026-01-09 | Bone color tags, export presets, atlas padding fix |
    | 2026.2 | 2025-12-02 | Timeline onion skinning, IK easing curves, crash fix |
    | 2026.1 | 2025-10-21 | New project format, layered PSD import, DPI scaling |
    | 2025.4 | 2025-09-05 | Slot blend modes, keyframe copy across timelines |
    
    ## Core features
    
    * Build 2D skeletal rigs with hierarchical bone trees, slot ordering and bone color tagging.
    * Deform sprite meshes with per-vertex weight painting and multi-pass triangulation.
    * Solve IK chains with configurable constraints, stiffness and easing along the timeline.
    * Author animations on the timeline with keyframe copy, paste and onion skinning.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  workswarmloud/spine-professional
    ⭐ 156 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-15
    🔗 https://github.com/workswarmloud/spine-professional
    📡 来源: 🎬 互动叙事/创作 | 新建 | spine 2D animation
    🏷️ 2d, 2d-animation, 3d-modeling, animations, arknights, beginner-spine-professional, guide-spine-2d, live2d-alternative, runtimes, skeletal-animation
    📝 Spine Professional is 2D animation software used by game and film studios to rig, animate, and export skeletal character animations from layered art.

    README 摘要:
    Spine Professional - 2D skeletal animation software for Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Spine Professional - skeletal animation, 2D rigging, character animation, game export
    
    Download and Install
    
      
        
          
          
        
      
    
    ## What's new in the latest release
    
    * Added a constraint baking panel that writes baked IK and transform constraints directly into animation timelines for export.
    * Fixed a crash when reimporting atlas images into a project with linked mesh attachments and non-default regions.
    * Improved the weighted mesh editor so vertex weight painting updates at interactive rates on rigs with thousands of bones.
    * Removed the legacy JSON export profile from the Export dialog; JSON output now always uses the current schema.
    * Updated bundled C++ runtime libraries to a newer toolchain build for Windows 11 ARM64 compatibility.
    ​
    ## Recent releases
    
    | Version | Date | Highlights |
    | --- | --- | --- |
    | 2025.3 | 2025-11-14 | Constraint baking panel, atlas reimport fix, mesh weight performance |
    | 2025.2 | 2025-08-22 | Physics constraint damping controls, timeline marker snapping |
    | 2025.1 | 2025-05-09 | Reworked project open dialog, Photoshop layer sync fixes |
    | 2024.4 | 2024-12-03 | Mesh deform keying improvements, PSD export sorting |
    | 2024.3 | 2024-09-18 | Faster atlas packing, improved bone selection handles |
    
    ## Core features
    
    * Rig layered artwork with bones, slots, and weighted meshes.
    * Animate with timelines, graph editor, and dope sheet views.
    * Export skeletal animations to JSON and binary formats for game engines.
    * Import and reimport PSD files while keeping layer order and folder structure.
    * Pack textures into atlases with configurable padding and rotation options.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  elreco/opendive
    ⭐ 58 stars  |  🍴 6 forks  |  💻 JavaScript  |  📅 2026-12-16
    🔗 https://github.com/elreco/opendive
    📡 来源: 🤖 AI / LLM / RAG | 新建 | open source ChatGPT alte
    🏷️ ai-agent, chatgpt, codex, computer-use, desktop-agent, desktop-automation, electron, gemini-live, linux, macos
    📝 Open-source alternative to OpenAI Skydive for Windows, macOS and Linux. Control apps by voice or text with ChatGPT, Gemini Live or offline Ollama and Whisper.

    README 摘要:
    # OpenDive · AI desktop control by voice or text
    
    OpenDive is a free, open-source desktop agent for **Windows, macOS and Linux**. Ask it to work across the apps you already use. It can read a window, click a control, move between apps and type a reply. Simple commands run locally. For longer tasks, connect ChatGPT through Codex, talk to Gemini Live or run Ollama and Whisper offline.
    
    **Download OpenDive** · Quick start · Français · 74 languages · Release notes
    
    > “Find the studio gear that arrived this week. Add it to my expenses and draft a reimbursement email. Leave it in Drafts.”
    
      
    
    Watch the 28-second walkthrough · Illustrated with sample orders and an unsent email.
    
    ## Download
    
    | Desktop | Installation |
    | --- | --- |
    | Windows | x64 or ARM64. GitHub installers are unsigned. The Microsoft Store updates separately and may have an earlier version. |
    | macOS | Apple silicon or Intel. Ad hoc signed, without Apple notarization. Check microphone, screen recording and accessibility permissions. |
    | Linux | x64 or ARM64. Install the desktop tools for your session and check the Wayland notes. |
    
    SHA-256 checksums and packages · Source ZIP · Setup guides
    
    ## Quick start
    
    1. **Try the bar.** Choose **Skip for now**, enter `label Hello` and press Enter. Try `open downloads`. Both work without an account.
    2. **Choose a connection** for a request like “Where is the export button?” Open **Settings → Connection**, select a model and check **Permissions** before speaking.
    3. **Preview an action.** Turn on **Settings → Preferences → Simulate actions** and ask for a change. OpenDive shows the first group of proposed actions without executing them. Turn simulation off to run a task.
    
    ## Connect a coding agent
    
    Use the local MCP server with a stdio client. Each screen image and desktop action requires a separate approval. This feature is available from source and in builds that include the launcher.
    
    ## Inside OpenDive
    
    | While you work | What happens |
    | --- | --- |
    | **Change request** | Correct a running text or transcribed request. OpenDive stops pending work and includes the prior goal and action types in the next request. Completed actions stay in place. |
    | **A window changes** | Before sending input, OpenDive can wait for focus to settle or ask the model to look again. It drops stale coordinates. An uncertain click or changed text field can still stop the task. |
    | **An app name is approximate** | OpenDive asks you to confirm a unique inferred match.
