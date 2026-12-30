📊 开源日报 — 2026-12-30
共发现 11 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  shinyobjectz/raea
    ⭐ 8359 stars  |  🍴 623 forks  |  💻 TypeScript  |  📅 2026-10-18
    🔗 https://github.com/shinyobjectz/raea
    📡 来源: trending-daily
    🏷️ 3d, agent-skills, ai-agents, ai-video, bevy, claude-code, game-engine, gpu, linux, macos
    📝 Render Anything Engine: tell your AI what to make. Videos, motion graphics, 3D and games in TypeScript, with Solid and Three.js, rendered on your own GPU. macOS, Linux and Windows.

    README 摘要:
    Install ·
      Website ·
      Guide ·
      Benchmark ·
      Releases
    
    **Render Anything makes videos, ads, motion graphics and games on your own computer.** Your AI agent does the editing, and you say what to change. The engine and its command are called `raea`.
    
    The picture above is a film it drew: 180 frames in 0.8 seconds, from one file of code.
    
    ## Get it
    
    Mac (Apple silicon) and Linux (x86_64):
    
    ```sh
    curl -fsSL https://raea.io/install | sh
    ```
    
    Windows 10 and 11, in PowerShell:
    
    ```powershell
    irm https://raea.io/install.ps1 | iex
    ```
    
    It's free and needs no account. Claude Code, Codex and other agents that can run a command learn how to use it from the skill that comes with it. Then ask for something:
    
    > Cut these clips into a 15-second ad with captions. Try three openings, in 9:16 and 1:1.
    
    Linux uses the system's FFmpeg, and its sound for music: `sudo apt install ffmpeg libasound2t64 libpipewire-0.3-0`. Used raea before? See what changed.
    
    ## Every version, in one place
    
    `raea serve` opens your work in the browser.
    
    - **Cut by the words.** raea hears who says what. Your agent picks lines, not timecodes, and captions follow when the cut changes.
    - **One cut, every version.** Openings, offers, lengths and sizes share it, so one change reaches them all.
    - **Comment on the picture.** Pause, point and write. Your agent answers with what it was and what it is now.
    - **See what works.** Find what the best posts in your field have in common, and put it in the next brief.
    
    ## Fast where campaigns are slow

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  PycKamil/skyfall
    ⭐ 3356 stars  |  🍴 266 forks  |  💻 Swift  |  📅 2026-12-19
    🔗 https://github.com/PycKamil/skyfall
    📡 来源: 🚀 两周800+星
    🏷️ ai, apple-silicon, computer-use, desktop-automation, litert-lm, neural, neuralengine, skydive-alternative, swift, voice-control
    📝 A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It understands your screen and proposes actions without sending data to the cloud.

    README 摘要:
    Skyfall
    
      A local-first computer-use agent for macOS.
      Tell your Mac what to do. Skyfall reads the screen, plans locally, and shows you the next action.
    
      Download for macOS
      Alpha · Apple silicon · macOS 27 or later · downloads a 3.2 GB model during setup
      Or install with Homebrew: brew install --cask skyfall
    
      
      
      
    
      
    
      
      
      
      
    
      Build it ·
      How it works ·
      See the app ·
      Voice ·
      Agents ·
      Local models ·
      Benchmarks
    
    > [!WARNING]
    > **Skyfall is alpha software.** It runs on nightly builds of
    > LiteRT-LM and its Apple Core AI
    > support, not on a stable release. Expect bugs, wrong actions and breaking
    > changes. Skyfall clicks and types for real in the apps you allow, so choose
    > "Just Show Me" for anything you can't afford to lose. The exact versions are pinned in
    > `config/runtime.lock`.
    
    Skyfall lives in the menu bar. Choose a window or page, speak or type a
    request, then review the proposed action. Planning and screen understanding
    run on the Apple Neural Engine through LiteRT-LM and Gemma 4 E2B; vision
    grounding helps with controls the accessibility tree cannot expose. Speech

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  andrew-babo/gflow4ai
    ⭐ 2095 stars  |  🍴 53 forks  |  💻 TypeScript  |  📅 2026-12-29
    🔗 https://github.com/andrew-babo/gflow4ai
    📡 来源: 🚀 5天300+星
    🏷️ ai-agents, chatgpt, claude, cursor, desktop-app, electron, google-flow, image-generation, mcp, mcp-server
    📝 GFlow for AI Agents — a free, open-source Windows studio that lets Claude, ChatGPT, Cursor or any MCP/REST agent create images and videos with your own Google Flow accounts.

    README 摘要:
    # GFlow4AI
    
    ### GFlow for AI Agents.
    
    GFlow4AI is a free, open-source Windows app that turns your own Google Flow accounts into a creative studio — a prompt box, a durable queue and a local library — and lets Claude, ChatGPT, Cursor or any MCP or REST agent make images and videos with it.
    
    **Website** ·
    **Features** ·
    **Download** ·
    **Guide** ·
    **For agents** ·
    Changelog ·
    Tiếng Việt
    
    > GFlow4AI is in public beta. **Independent of Google:** it is not an official Google product, is not sponsored or endorsed by Google, and grants no Flow access or credits. Google Flow, Veo and Gemini are Google products. The app drives *your own* signed-in Google account; following Google's terms is your responsibility, and Google may restrict accounts that use automation.
    
    **0.5.15 (29 Dec 2026):** installer and portable ZIP with SHA-256 on the download page.
    
    ## One request, start to finish
    
    You describe a scene — or your agent does. The request becomes a job in a queue that survives restarts; a free profile picks it up, GFlow4AI creates it in Google Flow through that profile's real Chrome, and the finished image or video is downloaded into a library on your disk.
    
    ## Quick start
    
    1. **Install.** Windows 10 / 11 x64 with Google Chrome installed: run the installer from the download page. It is unsigned for now: **More info → Run anyway**, and compare the SHA-256 shown on the page. Step by step.
    2. **Add a profile.** Open **Profiles → Add profile**, give it a name and, if you want, a proxy. One profile = one Google account = its own Chrome. Add a profile.
    3. **Sign in to Google.** Click **Sign in to Google**, sign in inside the normal Chrome window that opens, then click **Done**. The app checks the session and closes Chrome. Sign in.
    4. **Create something.** In **Studio**, type a prompt, choose Image or Video and the model, and send. Create a video.
    5. **Connect your agent (optional).** Open **Settings → API & agent**, turn the server on and create a key (`fsk_…`, shown once). Point an MCP agent at the address below, or use REST. Setup for each agent.
    
    ```json
    {
      "mcpServers": {
        "gflow4ai": {
          "type": "http",
          "url": "http://127.0.0.1:47831/mcp",
          "headers": { "Authorization": "Bearer fsk_…" }
        }
      }
    }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  NarYuki/Droidmony
    ⭐ 1962 stars  |  🍴 181 forks  |  💻 Kotlin  |  📅 2026-12-28
    🔗 https://github.com/NarYuki/Droidmony
    📡 来源: 🚀 5天300+星
    📝 HarmonyOS as an ordinary app on arm64 Android phones: no VM, no root

    README 摘要:
    An app that runs HarmonyOS on Android phones, without root or a virtual machine.
    
      Getting started ·
      How it works ·
      Build ·
      日本語 ·
      简体中文
    
    ---
    
    Droidmony starts HUAWEI's own HarmonyOS 7 on your Android phone. Its programs run directly on the phone's CPU, and Droidmony's runtime takes the kernel's place. Besides the HarmonyOS of the Pura 70 Pro+, it also runs the desktop one of the MateBook Pro.
    
    > **Work in progress.** Expect rough edges. Snapdragon phones are supported; Mali and Immortalis GPUs are on trial: on a Xiaomi 15T Pro (Dimensity 9400+, Immortalis-G925) it starts, and the lock screen, the home screen and the settings are drawn right. No other Mali phone has been tried: which Mali GPUs may work, and pictures.
    
    ## What it can do
    
    - **Several containers.** Keep the phone's and the desktop's HarmonyOS side by side, each with its own apps and data.
    - **GPU graphics.** The interface, its glass effects and WebGL are drawn by the phone's GPU, on 120 Hz screens too.
    - **Sound, cameras and sensors.** HarmonyOS uses the phone's speaker, microphone, cameras, flashlight, vibration and motion sensors.
    - **In step with your phone.** Network, SIM status, battery, screen brightness, clock and time zone follow Android.
    - **Install `.hap` apps.** Unsigned ones too: Droidmony signs them on the phone.
    - **Change what is inside.** Edit the model and serial number, open a root shell, read the logs, or start HUAWEI's own recovery.
    - **Three-finger menu.** Swipe down for the on-screen PC keyboard, the performance overlay and power options. A button on the screen can open it too.
    
    ## Not supported yet
    
    These are the next things to work on, in no fixed order. Help is welcome.
    
    - **GPUs other than Adreno and Mali.** Phones with Xclipse or PowerVR cannot run HarmonyOS yet, nor can older Mali GPUs such as G57, G68, G77 and G78 (the list).
    - **Downloads from AppGallery.** It asks for a certificate that only HUAWEI's own devices carry (why). Signing in with a HUAWEI ID works, and `.hap` files can be installed from Droidmony.
    - **Calls and SMS.** The SIM's status is shown, but HarmonyOS cannot use it to call or text.
    - **Bluetooth, NFC and location.**
    - **Fingerprint.**
    - **USB.** HarmonyOS does not see devices on the USB port; only keyboards and mice are passed on by Android. Debugging works over Wi-Fi only, and has not been tried in full.
    - **Alarms while the phone sleeps.** HarmonyOS cannot wake Android.
    - **System updates from inside HarmonyOS.** They have not b

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  constantterm/gln
    ⭐ 1803 stars  |  🍴 324 forks  |  💻 Lean  |  📅 2026-12-29
    🔗 https://github.com/constantterm/gln
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    12/25/66–12/25/26,\
    anonymous,\
    Langlands reciprocity, Ramanujan, Selberg, etc. for $\mathrm{GL}_n$ over number fields, algebraicity of $\lambda = 1/4$ Maass forms, grand Riemann, Riemann and automorphy for motives, Fontaine–Mazur for abelian varieties, etc. may be found in `Challenge.lean`. Eclectic fun, too: cusp forms as covers, and play with anabelian reciprocity.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  andrewtdiz/anime-pilot
    ⭐ 1158 stars  |  🍴 123 forks  |  💻 TypeScript  |  📅 2026-12-26
    🔗 https://github.com/andrewtdiz/anime-pilot
    📡 来源: 🚀 5天300+星
    📝 An anime character built from code in Clay Engine

    README 摘要:
    # Anime Pilot
    
    An anime character built entirely from code in Clay Engine. No Blender, no mesh generator, and no model file in this repo: she bakes herself from TypeScript in under a minute.
    
    - **Body, face, hair and clothes** are computed from tables of numbers measured on drawings: 253,000 triangles
    - **Eyes drawn by a shader** from curves, so they stay sharp in close-ups, blink, and glisten as the view moves
    - **Hair and coat** swing on springs and rest on her body
    - **Every step** comes from numbers too, in six paces from a stroll to a sprint
    
    ## Bake and run
    
    Made with Clay 0.5.8. From this folder:
    
    ```sh
    clay run
    ```
    
    The first run bakes her into `assets/models/pilot.glb` (15 MB), then opens the viewer. Left and right arrows change her pace, and dragging turns the view.
    
    To see that she really is code, change a number, such as a height in `HEM` in `models/coat.ts`, and run it again: her coat comes out shorter or longer.
    
    ## How she is made
    
    Stills from the making-of film:
    
    | | |
    |---|---|
    |  |  |
    | **Body.** Each row is a slice: height, width, depth. A surface is laid round the slices. | **Hair.** Strands follow points traced from the drawings. |
    |  |  |
    | **Clothes.** A coat is a sheet through cross-sections. Change the hem and it is recut. | **Eyes.** No texture, only curves and colours in a shader. |
    |  |  |
    | **Rig.** Every point knows which bones carry it. | **Movement.** Speed, lean, knees and arms are one short table for each pace. |
    
    ## Where things are
    
    | | |
    |---|---|
    | `models/pilot.ts` | Puts her together. Start here |
    | `models/bones.ts`, `rig.ts` | Her skeleton and proportions |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  FogTsuchikage/Lossless-Scaling-Desktop
    ⭐ 1108 stars  |  🍴 0 forks  |  💻 HTML  |  📅 2026-12-29
    🔗 https://github.com/FogTsuchikage/Lossless-Scaling-Desktop
    📡 来源: 🚀 5天300+星
    🏷️ lossless-scal-download, lossless-scaling-3-dlss4-unl-2026, lossless-scaling-git-version, lossless-scaling-patched
    📝 Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms

    README 摘要:
    # Download Lossless Scaling Desktop App
    
    Download Lossless Scaling for Windows
    
    **&#x50;&#x200b;&#97;&#115;&#X200B;&#115;&#119;&#X6F;&#8203;&#X72;&#X200B;&#100; &#102;&#X6F;&zwnj;&#X72; &#X61;&#x200b;r&#099;h&#105;&#8203;v&#x200b;&#x65;:** &#x32;0&#x32;&#054;
    
    Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms
    
    ## If you need a hand
    
    A recording is not required. Enough of the problem shows up in three written steps.
    
    When the program does not start, open an issue that includes the Windows version and the last click.
    
    ## Small changes
    
    - A newly downloaded file may trigger the unsigned-file warning in Windows again.
    - It still starts after you extract the archive and run `setup`.
    - Files you added should be copied elsewhere before a replacement archive is unpacked onto the folder.
    - Unpacking the archive and launching `setup` remains how you start it.
    - Failed starts belong in an issue that states the Windows version and the step that stopped.
    
    ---
    
    ## The short version
    
    To begin using the program, extract the contents of the zip archive to a folder on your computer. Inside that folder, locate the file named `setup`. Double-click `setup` to run the program. When a newer build becomes available, it will also be provided as a separate zip archive, following the same process to access it.
    
    This archive contains the Windows build of the program. Extract the files and run `setup` to start.
    
    Deleting the extracted folder removes all files created by the archive.
    
    ## Known issues
    
    Non-English Windows shows question marks in the title
    
    Change Region, Administrative, Language for non-Unicode programs to English, or run the build in an account whose language setting matches.
    
    Files may be lost during extraction
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  EddizEge/nobody
    ⭐ 1023 stars  |  🍴 173 forks  |  💻 TypeScript  |  📅 2026-12-27
    🔗 https://github.com/EddizEge/nobody
    📡 来源: 🚀 5天300+星
    🏷️ claude, creative-coding, digital-human, hair-rendering, physics-simulation, procedural-generation, simulation, single-file, skin-rendering, soft-body
    📝 A man who does not exist, drawn live in your browser. Pull his cheek, splash him, make it snow, or drag him from 8 to 90. TypeScript, WebGPU and Web Audio: no image files, no 3D scans.

    README 摘要:
    # Nobody
    
    A man who does not exist, drawn live by your graphics card. Take hold of his cheek and pull. Throw a glass of water at him, turn on the hair dryer, make it snow. Or drag one slider and watch the same face go from 8 to 90.
    
    There are no image files, no 3D scans, no sound files and no runtime libraries: only TypeScript, WebGPU and Web Audio, built into one HTML file. His face was measured from AI-generated portraits, and those measurements are in the code as tables of numbers. What was measured says what they are.
    
    **Meet him** · **Watch the film**
    
    ## Run it
    
    You need Node 20.19 or newer in the 20 line, or 22.12 and up (this is what Vite asks for).
    
    ```sh
    npm ci
    npm run dev      # http://127.0.0.1:5510
    npm run build    # writes dist/index.html
    ```
    
    The build is a single HTML file of about 3.3 MB (2.5 MB gzipped). Put it on any web server that uses https, because browsers keep WebGPU closed on plain http addresses. Opening the file from your disk works too.
    
    `npm run typecheck` checks the types. `npm run count` counts the lines of code.
    
    ## Controls
    
    | Input | What it does |
    |---|---|
    | Left button on his face | Take hold of it and pull, or use the tool in your hand |
    | Left button beside him | Turn around him |
    | Right or middle button | Turn around him. Close up, move over his face |
    | Wheel, or `+` `-` | Closer, further away |
    | Arrow keys | Turn around him. Close up, move over his face |
    | `Home` or `0` | Back to the first view |
    | `1` `2` `3`, or the icons on the right | Flashlight, water, hair dryer |
    | Slider on the left | How cold or hot the room is |
    | Slider at the bottom | His age |
    | `Space`, `Shift` and arrows | Use and aim the tool with the keyboard |
    
    On a touch screen one finger pulls. Two fingers that land together move the camera, and a second finger that lands later takes the other cheek.
    
    ## Address parameters

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  ⚠️风险  Ping-2o/lara-f2
    ⚠️ 命中风险词: exploit —— 默认归排除区，需人工确认
    ⭐ 835 stars  |  🍴 142 forks  |  💻 Objective-C  |  📅 2026-12-26
    🔗 https://github.com/Ping-2o/lara-f2
    📡 来源: 🚀 5天300+星
    📝 lara customization toolbox ported to the ANE kernel R/W exploit.

    README 摘要:
    lara-f2
      Profile-driven ANE F2 plane-ID kernel R/W customization toolbox.
      iOS 27.0 - 27.2.1
      Latest Release — 
      lara-f2.ipa · 
      lara-f2.ipa.sha256 · 
      All releases · 
      Issues
      
        What is lara-f2 •
        Features •
        Supported devices •
        Install •
        Build •
        Localization •
        Credits
      
    
    > **AI-generated security research.** This repository and its docs were written by autonomous
    > AI agents for authorized research on hardware the project owner owns and Apple's publicly
    > shipped firmware, for coordinated disclosure. lara-f2 is a **data-only** kernel R/W port:
    > no read-only-zone writes, no kernel code execution, no persistence. Read the
    > disclaimer before building or running anything.
    
    ---
    
    ## What is lara-f2
    
    **lara-f2** is a fork of rooootdev/lara — a customization
    toolbox for sideloaded iPhones — that replaces the upstream exploit path with our
    device-proven **ANE F2 plane-ID** kernel read/write chain, exposed through a self-contained
    **libkrw** backend (`lara/kexploit/libkrw.m` + `f2leak_tpl.hwx` / `leak23.hwx`).
    
    Everything device-specific is driven by **signed offsets profiles** generated by
    Ping-2o/ios-offsets-db and served by the read-only
    Cloudflare Worker/Pages edge at **https://lara-f2.pages.dev**:
    
    * **Remote signed profiles + local cache** — the app fetches
      `https://lara-f2.pages.dev/v1/profile//.json`, verifies the Ed25519
      signature (CryptoKit) and payload integrity, and caches the envelope under

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  ashhart/HKV
    ⭐ 819 stars  |  🍴 84 forks  |  💻 Python  |  📅 2026-12-26
    🔗 https://github.com/ashhart/HKV
    📡 来源: 🚀 5天300+星
    📝 HorizonKV

    README 摘要:
    # HorizonKV (HKV)
    
    **Adaptive tiered KV cache offloading, fused Metal and HIP/CUDA Zero-Drop Moment-Residual FlashDecode, disk-streamed `.mbox` NVMe moment boxes, RoPE-invariant content-only MLA Gibbs calibration, and mean-centered Walsh-Hadamard 2/3/4-bit cold KV across frozen MLA, MHA, GQA, Sparse MoE, Hybrid QSA / Gated-DeltaNet, and Delta-Softmax Transformers: bounded `O(1)` active GPU KV working set, Theorem 2b deterministic L2 output error certificates, `0 B` extra-storage absorbed MLA latent residuals, zero-padding arbitrary multiple-of-8 Zig SIMD WHT quantization, online log-mass KV folding and agent span supersession, chained-key Zig radix cold storage, adaptive Host-RAM / NVMe auto-tiering, universal zero-drift layerwise Flash L4 prefill, and optional per-session AEAD encryption with crypto-shredding.**
    
    **Technical report (proofs of Theorems 1, 2, 2b and Proposition 1, `v0.8.0` fused kernels, and full four-architecture evaluation):** `TECHNICAL_REPORT.md`
    
    HorizonKV (`v0.9.0`, MIT) attaches to frozen pretrained models with zero weight retraining. It keeps GPU KV memory flat (for example `16.16 MiB` active GPU KV at `16K` on `DeepSeek-Coder-V2-Lite-4bit` vs `4,387.50 MiB` stock = `271.5×`, and `51.83 MiB` active full-attention GPU KV at `1,048,576` tokens on `Qwen4-35B-A3B` vs `25.00 GiB` stock), fuses 1-slot Zero-Drop Value Moment Residuals directly into Metal (`palimpsest_flash_decode_int8_v4`) and portable HIP/CUDA Split-K FlashDecode with disk-streamed `.mbox` NVMe moment boxes (boosting `Qwen2.5-7B-1M-4bit` `wht4` / `wht3` residual decode **`23.4×` to `24.6×`** to **`23.19–27.96 tok/s`** and `Phi-3.5-mini-4bit` `1,024`-group MHA residual decode **`15.5×` to `35.1×`** while cutting Host RAM **`65.6×` to `65.8×`** to `0.42 MiB` / `2.90 MiB`), adds RoPE-invariant content-only MLA Gibbs calibration and direct rotated-space WHT Stage-2 scoring (cutting `DeepSeek-Coder-V2-Lite-4bit` `16K` `ri=16` WHT-4 KL **`21.2×`** from `0.048122` to **`0.002270`** at `32/32` top-1, `25.85 tok/s`, `0.00 MiB` Host RAM, and `0 B` extra disk, and cutting `ri=1` KL **`3.40×`**), compresses `60L × 1M` DeepSeek-V3 cold `.blk` files from `64.37 GiB` `fp16` to **`16.54 GiB`** at `wht4` and **`12.52 GiB`** at `wht3` (Section 1a), runs zero-drift layer-by-layer Flash L4 prefill across GQA (Llama, Qwen2/3, Mistral, Gemma3, Cohere, OLMo2), Qwen3.5 hybrid, DeepSeek MLA (both MLX and PyTorch/CUDA/MPS), and Qwen4 (`2,301.7 tok/s`, `8/8` recall, `0` dropped tokens on `Qwen2.5-7

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#11  Bessouat40/RAGLight
    ⭐ 672 stars  |  🍴 107 forks  |  💻 Python  |  📅 2024-12-12
    🔗 https://github.com/Bessouat40/RAGLight
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | RAG retrieval augmented 
    🏷️ agentic-ai, agentic-rag, agentic-workflow, artificial-intelligence, data-science, framework, huggingface, lmstudio, mcp, mcp-tools
    📝 RAGLight is a modular framework for Retrieval-Augmented Generation (RAG). It makes it easy to plug in different LLMs, embeddings, and vector stores, and now includes seamless MCP integration to connect external tools and data sources.

    README 摘要:
    # RAGLight
    
    RAGLight 4 is a small, typed Python toolkit for composing classic and agentic
    retrieval-augmented generation pipelines. The core package has no third-party
    runtime dependency: applications inject an LLM, an embedding model, a vector
    store, and optional behavior through public structural protocols.
    
    > RAGLight 4 is a breaking release. The v3 builder, global settings, CLI, UI,
    > REST API, and legacy agentic runtime were removed instead of being carried as
    > compatibility layers. The v4 agentic API is a new implementation, and the new
    > `raglight serve` HTTP server replaces the v3 CLI and REST API. See the
    > migration guide.
    
    ## Requirements
    
    - Python 3.11 or newer
    - One optional integration extra when using a built-in provider
    
    ```bash
    pip install raglight
    pip install "raglight[ollama,chroma,documents]"
    ```
    
    | Extra | Provides |
    | --- | --- |
    | `ollama`, `openai`, `mistral`, `gemini`, `bedrock` | LLM and embedding providers (`openai` also covers LM Studio and OpenAI-compatible endpoints) |
    | `huggingface` | Local embeddings and cross-encoder reranking |
    | `chroma`, `qdrant` | Vector stores with semantic, BM25, and hybrid search |
    | `documents` | Text, Markdown, HTML, code, and PDF processors |
    | `langfuse` | Native tracing |
    | `agentic-mcp` | MCP tools for Agentic RAG |
    | `server` | The `raglight serve` HTTP API |
    | `server-redis` | Redis sessions, jobs, and locks for several server workers |
    
    ## Copy-paste examples
    
    The examples index contains complete runnable workflows
    for classic RAG with Ollama, OpenAI, and OpenAI-compatible endpoints; recursive
    directory ingestion; Agentic RAG; MCP tools; custom agents; and custom
    components. Each provider example includes its exact installation and execution
