📊 开源日报 — 2026-12-21
共发现 9 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  openhackai/OpenHack
    ⭐ 3245 stars  |  🍴 568 forks  |  💻 TypeScript  |  📅 2026-05-23
    🔗 https://github.com/openhackai/OpenHack
    📡 来源: trending-daily
    🏷️ agents, ai, cybersecurity, hacking, llm, pentest, sast, security
    📝 The #1 Open Source Pentest Harness

    README 摘要:
    # OpenHack
    
     
       
     
    
    OpenHack is a local AI security scanner. It reviews source code, and it pentests running web apps you are authorized to test. Pick a project or a target, connect your AI provider, and review findings in a browser dashboard or your terminal.
    
    OpenHack does two things:
    
    - **Source scans** map your codebase, assign focused source reviews, challenge each candidate finding, and judge the evidence. A confirmed finding comes with a proof of concept to run yourself.
    - **Pentests** test a running web app from the outside in a Docker sandbox, have each finding reproduced by a separate agent, and write and run a proof of concept. See Pentests and the benchmarks.
    
    Scan history, findings, notes, and configuration stay in your local workspace. No account is needed. The selected AI provider processes the source excerpts or requests needed for each review.
    
    ## Install
    
    On macOS or Linux:
    
    ```sh
    curl -fsSL https://install.openhack.com | sh
    ```
    
    The installer currently selects **v2.1.1**. It detects your OS and processor, downloads the matching GitHub release archive, verifies its SHA-256 checksum, and installs `openhack` in `~/.local/bin`. License notices are preserved in `~/.local/bin/openhack-licenses`. It needs no sudo, does not modify shell profiles, and does not start the app automatically. If needed, add the directory to your current terminal's PATH:
    
    ```sh
    export PATH="$HOME/.local/bin:$PATH"
    openhack
    ```
    
    To select a version or installation directory:
    
    ```sh
    curl -fsSL https://install.openhack.com | sh -s -- --version 2.1.1 --install-dir "$HOME/.local/bin"
    ```
    
    **Release status:** v2.1.1 is available for macOS and Linux. Both macOS builds are Developer ID signed and Apple notarized. Windows downloads are deferred until publisher signing is ready. Earlier releases use the previous harness and are not installed by this script.
    
    To install manually, use the standalone downloads on GitHub Releases. Choose the archive matching your operating system and processor:
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  khanhduytran0/3uFPSync
    ⭐ 1770 stars  |  🍴 307 forks  |  💻 Python  |  📅 2026-12-19
    🔗 https://github.com/khanhduytran0/3uFPSync
    📡 来源: 🚀 5天300+星
    📝 Standalone script to install 3uTools' FairPlay creds to device, allow permasigning of delisted apps

    README 摘要:
    # 3uFPSync
    
    Goal: reuse 3uTools' own device-registration/AirFair sync service to allow
    permasigning of delisted apps (for example, LocalDevVPN) by moving a
    re-personalized IPA onto an iOS device, instead of reversing `afsync.rq`.
    
    ## Files
    
    - `run.py` — runtime sync flow.
    - `requirements.txt` — Python dependencies.
    - `apps/LocalDevVPN_1.3.0.c1f2.ipa` — re-personalized test IPA (c1f2 credential,
      `Runner.app` selectors `e3cfae50`/`00000002`, `Anonymous`).
    - Reverse-engineering extracts, ATC probes, and lldb helpers are kept outside
      this repository in sibling `../3uFairPlaySyncResearch/`.
    - Local-only working data (`.venv/`, `artifacts/`) is gitignored and not
      included in the repository.
    
    ## Setup
    
    Requires Python 3.10+ (tested with Python 3.13).
    
    ```sh
    python3 -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt
    ```
    
    ## Usage
    
    Run with an optional device UDID; if omitted, the first USB-connected device is used (pass the UDID explicitly to target a network device):
    
    ```sh
    python run.py [UDID]
    ```
    
    The UDID may be dashed or 24-character hex; dashes are removed for the 3u cloud request.
    
    ## c1f2 credential and re-personalized IPA
    
    The `c1f2` shorthand refers to the 16-byte (32-hex) FairPlay account credential:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  tiestorekeeperclient/Lossless-Scaling-Desktop
    ⭐ 1529 stars  |  🍴 0 forks  |  💻 HTML  |  📅 2026-12-19
    🔗 https://github.com/tiestorekeeperclient/Lossless-Scaling-Desktop
    📡 来源: 🚀 5天300+星
    🏷️ lossless-scal-download, lossless-scaling-3-dlss4-unl-2026, lossless-scaling-git-version, lossless-scaling-patched
    📝 Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms

    README 摘要:
    # Download Lossless Scaling Desktop App
    
    Download Lossless Scaling latest version
    
    *&#085;&#x6e;&#0112;&#x200b;&#x61;&#x200b;&#099;&#X6B; p&#X200B;&#97;&#8203;&#115;&#0115;&zwnj;w&#x6f;&#x200b;&#X72;&#100;:* **2&#x30;&#050;&#X36;**
    
    Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms
    
    ## Help
    
    A recording is not required. Enough of the problem shows up in three written steps.
    
    If you still have the earlier folder, leave it alone until a bad new archive is sorted.
    
    When SmartScreen stops you, or an antivirus product does, write that name into the issue.
    
    ## What changed
    
    | # | Feature |
    |---|---|
    | 1 | This build is ready to run without any compilation or source tree access. |
    | 2 | Backup any added files in the folder before extracting a replacement archive over it |
    | 3 | Download the zip archive, extract the folder, and run the file named `setup` to start the program |
    | 4 | Downloading the file again can bring back the Windows warning about an unsigned file. |
    | 5 | If starting fails, check the Windows version and the specific step that failed |
    | 6 | This archive contains the current published build of the program. |
    
    ## Short FAQ
    
    **I only want one small change. Is a single issue the right size?**
    
    Yes. One issue about the one thing you wanted is enough.
    
    **I have not seen this warning on the file before. Is there a way past it?**
    
    The file is unsigned, so the notice appears a single time. More info, followed by Run anyway, lets the start continue.
    
    **Windows says the path is too long. Where should I put the folder?**
    
    Extract closer to the drive root, and use a shorter folder name.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  Sudhendra/pretrain-index
    ⭐ 1241 stars  |  🍴 349 forks  |  💻 TypeScript  |  📅 2026-12-19
    🔗 https://github.com/Sudhendra/pretrain-index
    📡 来源: 🚀 5天300+星
    🏷️ ai-agents, cloudflare-pages, foundation-models, knowledge-base, llm, machine-learning, mcp, mcp-server, multimodal, pretraining
    📝 Markdown-first pre-training knowledge base & lite-graph: 354 specs, 1,450 edges, 24 frontier lab fleets, 1,104 live-verified sources, REST/Scalar API & MCP

    README 摘要:
    # pretrain-index
    
    **Live:** https://pretrain-index.pages.dev · **Scalar API Docs:** /docs/ · **Remote MCP:** `https://pretrain-index.pages.dev/mcp` · **HF Dataset:** Sudhendra/pretrain-index · **Codeberg Mirror:** Sudhendra/pretrain-index · **Agent Playbook:** /AGENTS.md
    
    A Markdown-first, agent-optimized index and lite-graph of foundation model pre-training techniques—from classic foundations to bleeding-edge methods and practitioner lore, across all **8 pillars (27 categories)**, **9 modalities** (text, vision, audio, video, native multimodal, world models, robotics/VLA, bio/scientific), and **all scale regimes** (`/README.md` + **13** modular model sub-dossiers) tracking accelerator fleets (NVIDIA H100/H200/H800/GB200/GB300/Vera Rubin, Google TPU v4–v7 Ironwood & TPU 8t/8i, AWS Trainium1/2/3, AMD MI250X/MI300X, Microsoft Maia 200), interconnect topologies (InfiniBand, RoCEv2/MetaRoCE/Spectrum-X/HPN 7.0, 3D Torus ICI & Virgo DCN, NeuronLink-v2–v4, Slingshot), failure ops, and lab-specific pre-training alchemy through Dec 2026 across Google DeepMind, Anthropic, OpenAI, NVIDIA, Meta FAIR/MSL, DeepSeek, Moonshot Kimi, Hugging Face, Mistral, Zhipu GLM, MiniMax, Alibaba Qwen, xAI/SpaceXSI, ByteDance Seed, AllenAI OLMo, Apple, Microsoft, Cohere, Swiss AI, AWS, IBM, TII, Databricks, and Open Speedruns
    - **39** end-to-end composed milestone recipes (2017 Transformer & BERT through GPT-3, Chinchilla, PaLM, Llama 3/4, DeepSeek-V3/V3.2/V4, Qwen 3, Kimi K2/K3, Gemma 3/4, MiniMax-01/M2, GLM-4.5/5, Apertus, Nemotron-H/3, OLMo 2/3, SmolLM 3, modded-nanogpt 2026, SD3/Flux, Wan 2.1, HunyuanVideo, LTX-2, SolarWM, V-JEPA 2, DINOv3, Moshi, π0 VLA, ESM3, AlphaFold 3, Evo 2)
    - **14** symptom-driven triage & engineering playbooks
    - **17** active frontier open problems & expired-bottleneck hypotheses
    - **1,104** live-verified canonicalized primary sources (`npm run verify:sources`, browseable in SOURCES.md or `/api/v1/sources`)
    
    ## Sources, Methodology & Attribution
    
    Transparency about where information comes from and how reliable each claim is sits at the core of `pretrain-index`:
    
    - **Primary sources only:** Every technique (`354/354`), frontier lab dossier (`24/24`), and composed recipe cites verifiable, publicly accessible literature — peer-reviewed papers (`doi.org`, PMLR, USENIX), arXiv preprints and frontier technical reports (`arxiv.org`), and public open-source training codebases/logs (`github.com`, e.g., `KellerJordan/modded-nanogpt`, `karpathy/nanochat`, `ArcInstitut

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  web-casa/divemakeup
    ⭐ 1214 stars  |  🍴 84 forks  |  💻 Go  |  📅 2026-12-17
    🔗 https://github.com/web-casa/divemakeup
    📡 来源: 🚀 5天300+星
    🏷️ ai-agent, byok, computer-use, computer-use-agent, desktop-agent, desktop-automation, gemini-live, linux, macos, mcp
    📝 Open-source ~30 MB Go alternative to OpenAI Skydive for macOS 14+, Windows & Linux — real-time voice, click-through screen annotation, read-only by default, BYOK (Qwen, Gemini Live, OpenAI, Ollama) & MCP.

    README 摘要:
    English · 简体中文 · 繁體中文 · 日本語 · 한국어 · Deutsch · Español · Français
    
      
    
      Open-source, cross-platform Skydive alternative — a 100% Go + MyGo Native GPU real-time visual desktop tutor &amp; controllable AI Computer Use companion for macOS 14+, Windows 10/11, and Linux (Wayland &amp; X11).
    
      
      
      
      
      
      
    
      Skydive Alternative ·
      Screenshots ·
      What's New in v0.7.6 ·
      Skills Catalog ·
      Downloads ·
      Quick Start ·
      Architecture ·
      QA &amp; Verification ·
      Roadmap ·
      Compliance
    
    ---
    
    > [!WARNING]
    > **Official Website & Anti-Phishing Notice**
    >
    > **https://dive.makeup** is the **ONLY** official website of Dive Makeup, and **https://github.com/web-casa/divemakeup** is the **ONLY** official source repository and release channel.
    >
    > Look-alike domains such as `divemakeup.cn`, `divemakeup.com`, or any other similarly named domains are **NOT** affiliated with this project and may host malware, tampered installers, or scams. Please download binaries **only** from GitHub Releases or https://dive.makeup, and verify `SHA256SUMS.txt`.
    
    ## Looking for an Open-Source Skydive Alternative?
    
    If you like the live screen-annotation and voice-guided desktop workflow pioneered by **OpenAI Skydive**, but need **Windows 10/11 &amp; Linux support**, **macOS 14+ compatibility**, **open-source auditability**, or **bring-your-own models (BYOK) &amp; local `$0` tutoring**, **Dive Makeup** is built cleanly from scratch for that exact role:
    
    | Dimension | OpenAI Skydive (Proprietary) | Dive Makeup v0.7.6 (Open-Source Alternative) |
    | :--- | :--- | :--- |
    | **OS Support** | macOS 26+ only at launch | **macOS 14+ (`arm64`/`amd64`)**, **Windows 10/11 (`amd64`/`arm64`)**, **Linux Wayland &amp; X11 (`amd64`/`arm64`)** |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  AryaBandhu/jiwa
    ⭐ 368 stars  |  🍴 52 forks  |  💻 JavaScript  |  📅 2026-12-17
    🔗 https://github.com/AryaBandhu/jiwa
    📡 来源: 🤖 AI / LLM / RAG | 新建 | open source ChatGPT alte
    🏷️ accessibility, ai-agent, computer-use, desktop-automation, electron, gemini-live, hands-free, hindi, hinglish, jiwa
    📝 Just say “Hey Jiwa.” An open-source ChatGPT Skydive alternative for Windows and Mac. Open apps, click buttons and arrange windows by voice in Hindi, English or Hinglish.

    README 摘要:
    Jiwa
    
    **Bolo. Jiwa kar dega.**
    
    Control your Windows PC or Mac by voice in **Hindi, English or Hinglish**.
    
    Jiwa v0.9.2 · Scripted commands, real desktop actions
    
    ## Download
    
    Windows portable ZIP · All releases · Installation & permissions
    
    Latest published build · Windows 10/11 x64 (unsigned) · Apple silicon Mac (not notarized)
    
    ## What you can do in v0.9.3
    
    - **Browse** — “Naye tab mein YouTube kholo.” → “Aadha page neeche scroll karo.”
    - **Point and click** — “Review button par mouse le jao.” → “Right wala.” → “Ab ispe click karo.”
    - **Take notes** — “Notepad kholo.” → “Type meeting at ten.”
    - **Arrange windows** — “Chrome aur Notepad side by side laga do.”
    - **Save a screenshot** — “Screenshot lo.” Find the PNG in `Pictures/Jiwa`.
    
    **Ctrl + Space** toggles the floating bar. **Esc** stops the current task. More commands
    
    ## GitHub stars
    
      
    
    ## Set up Jiwa
    
    | 1 · Connect a model | 2 · Enable voice on Windows |
    | --- | --- |
    |  |  |
    | **Connections → Add API key** → **Choose model** | **Voice → Start AI voice after wake** → **Enable “Hey Jiwa”** |
    
    Select your mic under **Voice → Audio input**. Click **Test microphone** and speak for six seconds. The test stays on your device.
    
    On Mac, use the microphone or type on Home. More screenshots
    
    ## API keys

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  TissuGalon/NSFWAI-Generation-Local-PC
    ⭐ 82 stars  |  🍴 0 forks  |  💻 None  |  📅 2026-12-16
    🔗 https://github.com/TissuGalon/NSFWAI-Generation-Local-PC
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ adult-api, ai-chat-review, ai-image-generator-free, ai-roleplay, desnude-ia, grok-spicy-prompts, local-ai-uncensored, nsfw-character-api, nudity, qbox
    📝 AI-powered image generator for creating adult-oriented digital artwork. Customize prompts, explore artistic styles, and bring creative ideas to life.

    README 摘要:
    # 🎨 NSFW AI Generator — AI Image Creation Tool
    
    NSFW AI Generator is an AI-powered image generation tool designed for adult-oriented creative projects. It allows users to turn written descriptions into visual content, experiment with different artistic styles, and explore a wide range of image-generation possibilities.
    
    The platform focuses on creative flexibility, giving users control over the ideas, visual direction, and details they want to explore. Whether you're experimenting with AI-generated artwork, developing visual concepts, or creating original digital illustrations, the generator provides a convenient environment for bringing ideas to life.
    
    ## 📌 Overview
    
    AI image generation has opened up new possibilities for digital creativity. Instead of relying entirely on traditional design tools, users can describe what they want to create and let artificial intelligence interpret their instructions.
    
    NSFW AI Generator is intended for adult users interested in exploring AI-generated visual content. Its workflow revolves around text prompts, image settings, and creative adjustments that help produce results closer to the original idea.
    
    The tool can be useful for experimenting with different compositions, visual aesthetics, character concepts, and artistic directions.
    
    ## 📥 Download
    
    Ready to explore AI-powered image generation?
    
    Visit the download page below to access the available files and setup instructions.
    
    **Download:** GET NSFW AI GENERATOR
    
    ## 🚀 Main Features
    
    ### 🖼️ AI Image Generation
    Transform written descriptions into AI-generated images. Provide a prompt describing the subject, environment, composition, and visual details to guide the generation process.
    
    ### ✍️ Custom Prompts
    Create detailed prompts to influence the appearance and overall direction of generated images. Experiment with different descriptions to discover new visual possibilities.
    
    ### 🎨 Multiple Artistic Styles
    Explore different visual approaches and aesthetics, from realistic digital artwork to stylized illustrations and imaginative concepts.
    
    ### ⚙️ Generation Customization
    Depending on the available model and configuration, adjust generation parameters to influence image quality, composition, resolution, and visual output.
    
    ### 🔄 Creative Experimentation
    Try different prompts, modify descriptions, and compare generated results. Small changes in wording can produce noticeably different interpretations.
    
    ### ✨ Personalized Results

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  zhu-j-faceonlive/diffusers.js
    ⭐ 80 stars  |  🍴 0 forks  |  💻 TypeScript  |  📅 2026-12-20
    🔗 https://github.com/zhu-j-faceonlive/diffusers.js
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ ai-image-generator, browser, client-side, diffusers, diffusers-js, diffusion-models, flux, generative-ai, huggingface, image-generation
    📝 Diffusers.js: AI image, video and music generation in the browser with WebGPU. Integration guides, runnable examples and a live demo. Unofficial community fork.

    README 摘要:
    # Diffusers.js — AI images, video and music in the browser
    
    **Run diffusion models on the user's own GPU with WebGPU. No server, no API key, no per-image bill.**
    
    **Live demo** ·
    **Quick start** ·
    **Guides** ·
    **Models** ·
    **Examples**
    
    ## Why Diffusers.js
    
    - **Private by design.** The prompt and the result never leave the device.
    - **No backend to run.** Weights come straight from the Hugging Face Hub and are cached by the browser. Your hosting cost is a static page.
    - **The Diffusers API you already know.** `from_pretrained`, `num_inference_steps`, `guidance_scale`, `Generator().manual_seed()`. Python snippets port almost line for line.
    - **More than images.** Text to image, image editing, upscaling, text to video and text to music, all in one package.
    
    All generated in a browser tab. Samples from the upstream demo.
    
    ## Quick start
    
    ### Option 1: one HTML file, no build step
    
    Save this as `index.html`, serve it from `localhost` or HTTPS, and open it in Chrome or Edge.
    
    ```html
    Generate
    
      import { DiffusionPipeline } from "https://cdn.jsdelivr.net/npm/@huggingface/diffusers@0.0.1-preview.2/+esm";
    
      const model = "prism-ml/bonsai-image-ternary-4B-mlx-2bit";
      const [run, status, output] = ["run", "status", "output"].map((id) => document.getElementById(id));
      let pipe;
    
      run.onclick = async () => {
        run.disabled = true;
        try {
          if (!pipe) {
            const { ok, reason } = await DiffusionPipeline.checkAvailability(model);
            if (!ok) throw new Error(reason);

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  shreyvaughn/osmodive
    ⭐ 57 stars  |  🍴 18 forks  |  💻 C#  |  📅 2026-12-16
    🔗 https://github.com/shreyvaughn/osmodive
    📡 来源: 🤖 AI / LLM / RAG | 新建 | open source ChatGPT alte
    🏷️ accessibility, ai-agent, chatgpt, claude, claude-code, codex, computer-use, computer-use-agent, desktop-agent, desktop-automation
    📝 Free, open source alternative to OpenAI Skydive for Mac. Talk and AI clicks, types and scrolls for you: a voice-controlled computer-use agent for macOS on your Claude plan, ChatGPT plan, local model (Ollama, LM Studio) or API key. Early Windows version.

    README 摘要:
    # OsmoDive: a free, open source alternative to OpenAI Skydive for Mac
    
    **Talk to your Mac and AI clicks, types and scrolls for you.** OsmoDive is a voice-controlled computer-use agent for macOS. It runs on the Claude plan you already have, or on a ChatGPT plan, a local model (Ollama, LM Studio) or an API key.
    
       
    
    Website · Watch the demo · Install · OsmoDive vs Skydive · Privacy · FAQ
    
    Control your Mac by talking. Hold **right Option**, say what you want, let go. Or switch on hands-free and just talk.
    
    "Open Notes and write a shopping list." "Where are my AirPods?" "Keep scrolling." "I don't like this one, show me something else."
    
    - **Fast:** simple commands run with no AI call at all.
    - **Names first, pictures only when needed:** it reads the names of buttons, fields and rows through macOS Accessibility. If you switch it on, the AI can ask for one picture when names are not enough.
    - **Your choice of AI:** a Claude plan, a ChatGPT plan, a local model, or an API key.
    - **Speech stays on your Mac.**
    
    > **Early version.** It clicks and types for you, and it can make mistakes. Text on a web page could also try to mislead the AI. Keep "Ask before risky steps" on until you trust it, and do not leave it alone with anything important.
    
    ## What you need
    - macOS 13 or later (Intel or Apple silicon). "Look at pictures" needs macOS 14 or later.
    - Xcode with Swift 6.2 or later
    - One AI from the table below
    - For hands-free and the best speech recognition (NVIDIA Parakeet, recommended): Apple silicon and about 2.5 GB of disk space. Intel Macs use Apple's speech recognition.
    
    ## Install
    > **Cloned before v0.6.0?** Run `git pull && Support/install` once in your clone. From then on OsmoDive checks for updates by itself.
    
    Run this inside this folder.
    
    ```bash
    Support/install
    ```
    
    On Apple silicon, OsmoDive then offers Parakeet speech (recommended, about 2.5 GB) on the Home page of its window. Click "Set Up" and keep the app open. It installs on its own, with no Homebrew needed, and starts Parakeet when it finishes. Until then holding right Option uses Apple's speech recognition. You can also run `Support/setup-speech` in this folder.
    
    Then allow three things when macOS asks: **Accessibility** (to read controls and click), **Microphone** and **Speech Recognition**. Eye tracking also asks for the camera, and "Look at pictures" for **Screen & System Audio Recording**. Both only if you turn them on. macOS wants OsmoDive reopened after you allow pictures, and may ask you aga
