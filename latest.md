📊 开源日报 — 2026-12-06
共发现 8 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  mylxsw/aidea
    ⭐ 6931 stars  |  🍴 1038 forks  |  💻 Dart  |  📅 2023-08-30
    🔗 https://github.com/mylxsw/aidea
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | AI image generation
    🏷️ ai, chatbot, flutter, gpt, gpt-4, stable-diffusion, tongyiqianwen, wenxinyiyan
    📝 An APP that integrates mainstream large language models and image generation models, built with Flutter, with fully open-source code.

    README 摘要:
    # AIdea
    
    English | 简体中文
    
    AIdea is evolving from a multi-model chat client into an open-source Personal AI Agent that you own. V3 is in development on `main` and has not been released. For daily use or self-hosting, use V2 (`v2.x`).
    
    Official Website & V2.0 Downloads · Web App (V2.0)
    
    ## Versions
    
    | Version | Branch / Tag | Status |
    | --- | --- | --- |
    | V3 | `main` | In development, unreleased |
    | V2 | `v2.x` / `2.0.1` | Final source snapshot. For V2.0 binaries, see the 2.0.0 Release |
    | V1 | `v1.x` / `1.0.15` | Archived |
    
    To inspect a branch or its frozen snapshot, choose one command.
    
    ```bash
    # V2
    git checkout v2.x
    git checkout 2.0.1
    
    # V1
    git checkout v1.x
    git checkout 1.0.15
    ```
    
    ## V3 Development Goals
    
    - Plan tasks autonomously and call tools to carry them out.
    - Keep personal memory across sessions and let users inspect what the agent remembers.
    - Coordinate work across model families including Claude, GPT, Gemini, Grok, DeepSeek, Qwen, Kimi, GLM, Doubao and MiniMax, with access through OpenRouter and custom OpenAI-compatible endpoints.
    - Provide native apps across platforms and support open-source self-hosting.
    
    ## Repositories
    
    Client · Server · Homepage · Docker Deployment (V2)
    
    ## V2 Build & Self-Hosting

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  ArnasDon/wacrm
    ⭐ 3358 stars  |  🍴 7376 forks  |  💻 TypeScript  |  📅 2026-04-16
    🔗 https://github.com/ArnasDon/wacrm
    📡 来源: trending-daily
    🏷️ crm, crm-template, mcp-server, nextjs, no-code, open-source-crm, sales-pipeline, self-hosted, shared-inbox, supabase
    📝 Self-hostable CRM template for WhatsApp — shared inbox, contacts, sales pipelines, broadcasts, and no-code automations. Fork it, brand it, host it.

    README 摘要:
    # wacrm — open-source WhatsApp CRM
    
    > Free, MIT-licensed, self-hosted CRM for WhatsApp® — shared inbox,
    > contacts, sales pipelines, broadcasts, and no-code automations on the
    > official WhatsApp Business API. Fork it, brand it, host it.
    
    **Website and docs: wacrm.tech** ·
    Docs ·
    Compare with Kommo, Trengo, Chatwoot and others ·
    Guides
    
      
        
      
    
    This repo is the product — clone or fork it to run your own CRM. The
    website, self-host docs and comparison guides are at
    wacrm.tech.
    
    > **Not to be confused with** the WACRM Chrome extension, the WACRM
    > Shopify app or wacrm.net. Those are separate products with a similar
    > name; this project is the open-source one at wacrm.tech.
    
    ## How wacrm compares
    
    | | wacrm | Hosted WhatsApp CRMs (Kommo, Trengo, respond.io, WATI) |
    |---|---|---|
    | Licence | MIT, free | Proprietary subscription |
    | Where your data lives | Your own Supabase project | The vendor's cloud |
    | Per-seat fees | None | Usually per seat or per plan tier |
    | WhatsApp connection | Official Business API (Cloud API) | Official Business API |
    | Public API | Included | Often limited to higher plans |
    
    Detailed, sourced head-to-heads, including where each competitor is
    the better pick: wacrm vs Kommo ·
    vs Trengo ·
    vs Chatwoot ·
    vs respond.io ·
    vs WATI ·
    vs Interakt ·

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  gamingwithhomie/larp
    ⭐ 3279 stars  |  🍴 568 forks  |  💻 HLSL  |  📅 2026-12-05
    🔗 https://github.com/gamingwithhomie/larp
    📡 来源: 🚀 5天300+星
    📝 larp (CNF Build) - GPL-3.0-or-later Xbox Series to Windows D3D12 compatibility layer source (commit 1c2a608). No game files, code, or assets.

    README 摘要:
    # larp (Community Enhanced Fork)
    
    A modified version of VIctory, a
    compatibility layer that runs an Xbox Series title natively on Windows from
    files the user supplies.
    
    **This repository contains no game files, code or assets.** You need your own
    copy of the game. It is not affiliated with or endorsed by the game's
    developer or publisher.
    
    > **Community & Backup Channel (Fluxer):** Join **https://fluxer.gg/AIsq2bg7** for release announcements, AMD/Linux testing, troubleshooting, and backup updates.
    >
    > **Codeberg Mirror (backup if GitHub is unavailable):** **https://codeberg.org/gamingwithhomie/larp** — same code, branches, tags, and release ZIPs (`larp-v1.0.11-windows-nvidia.zip`, `larp-v1.0.11-linux-proton.zip`, `larp-v1.0.11-windows-amd.zip`).
    
    ---
    
    ## Documentation Hub
    
    | Guide | What It Covers |
    |---|---|
    | **Releases — Which One Do I Download?** | Stable vs AMD channels, FULL vs UPDATE zips, updating without recompiling shaders, verifying SHA-256 |
    | **Setup, Quick Start & Save Migration** | Required `Larp\` folder structure, `nv-profile`, VRAM presets (`series-s` vs `series-x`), laptop iGPU fix, save transfers, AmericasLauncher |
    | **Troubleshooting, Exit Codes & Crash Offsets** | Instant fixes for `-2005270523`, `-1073741819` (AMD), `-1073740791` (`WaterTarget`), `-2147483645` (`+0x3e42541`, `+0x247af2d`, etc.) |
    | **Controls, Mouse & Keyboard, DualSense & Mods** | Raw Input mouse capture, default PC GTA keys, custom `controls.example.ini`, native DualSense USB/BT, `mods\` loader |
    | **Community FAQ (Q&A)** | Why RAM/FPS is better (UMA), Ray Tracing & resolution defaults, 5–10 min 8 GB crash fix, Profile Inspector `victory.exe` mistake, building from source |
    | **CLI & Environment Variables Reference** | Every `larp.exe` command and `LARP_*` environment switch |
    
    ---
    
    ## Original Stock Source vs. Enhanced Fork
    
    Both the **untouched original `larp` release (`1c2a608`)** and our **Community Enhanced Fork** are preserved in this repository:
    
    | Version | Branch / Release | Direct Source ZIP |
    |---|---|---|
    | **Enhanced Fork (Recommended)** | `main` / **Latest Release** | Download Enhanced Source (.zip) |
    | **Original Stock `larp` (`1c2a608`)** | `stock-original` branch / `v1c2a608-stock-original` git tag (archive — not on the Releases page) | Download Stock Source (.zip) |
    
    ---
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  figma/mcp-server-guide
    ⭐ 2455 stars  |  🍴 309 forks  |  💻 Python  |  📅 2025-08-05
    🔗 https://github.com/figma/mcp-server-guide
    📡 来源: trending-daily
    📝 A guide on how to use the Figma MCP server

    README 摘要:
    # Figma MCP Server Guide
    
    The Figma MCP server brings Figma directly into your workflow by providing important design information and context to AI agents generating code from Figma design files.
    
    > [!NOTE]
    > Rate limits apply to Figma MCP server tools that read data from Figma. Some tools, such as those that write to Figma files, are exempt from the rate limits.
    > 
    > Users on the Starter plan or with View or Collab seats on paid plans will be limited to up to 6 tool calls per month.
    > 
    > Users with a Dev or Full seat on the Professional, Organization, or Enterprise plans have per minute rate limits, which follow the same limits as the Tier 1 Figma REST API. As with Figma’s REST API, Figma reserves the right to change rate limits.
    
    For the complete set of Figma MCP server docs, see our developer documentation. By using the Figma MCP server and the related resources (including these skills), you agree to the Figma Developer Terms. These skills are currently available as a Beta feature.
    
    ## Features
    
    - **Write to the canvas** (remote server only): Create and modify native Figma content directly from your MCP client. With the right skills, agents can build and update frames, components, variables, and auto layout in your Figma files using your design system as the source of truth.
    
        **Note:** We're quickly improving how Figma supports AI agents. The write to canvas feature will eventually be a usage-based paid feature, but is currently available for free during the beta period.
    
    - **Generate placeholder images**: When suitable source, captured, or library images are unavailable, agents can use Figma’s `generate_image` and then tell the user that Figma AI credits were used. If Figma AI is unavailable or its credit limit is reached, agents ask before using another provider and use `upload_assets` for images from that provider.
    
    - **Generate code from selected frames**
    
      Select a Figma frame and turn it into code. Great for product teams building new flows or iterating on app features.
    
    - **Extract design context**
    
      Pull in variables, components, and layout data directly into your IDE. This is especially useful for design systems and component-based workflows.
    
    - **Code smarter with Code Connect**
    
      Boost output quality by reusing your actual components. Code Connect keeps your generated code consistent with your codebase.
    
      Learn more about Code Connect →
    
    - **Generate Figma designs from web pages** *(rolling out)*
    
      Capture, import, or convert a web p

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  ever-co/traduora
    ⭐ 2138 stars  |  🍴 224 forks  |  💻 JavaScript  |  📅 2019-03-05
    🔗 https://github.com/ever-co/traduora
    📡 来源: 🌍 本地化/多语言 | 活跃 | localization i18n transl
    🏷️ angular, api, i18n, internationalization, localization, nodejs, opensource, self-hosted, teams, translation
    📝 Ever® Traduora™ - Open Translation Management Platform - https://traduora.co

    README 摘要:
    # Ever Traduora Platform
    
    ## 💡 What's New
    
    - 🔥🔥🔥 we just released Ever Works - An open agentic runtime that autonomously researches, ships, and maintains entire businesses, 24/7. Please grab it now from  and make it ⭐⭐⭐ on GitHub!
    - if you like Ever Traduora, you should also check Ever Gauzy - Open Business Management Platform (ERP/CRM/HRM/ATS/PM). Please review  and make it ⭐ on GitHub!
    
    ## 🌟 What is it
    
    Ever® Traduora - **Open Translation Management Platform** for teams.
    
    Once you setup your project you can import and export your translations to various formats, work together with your team, instantly deliver translation updates over the air, and _soon_ automatically translate your project via third-party integrations.
    
    We want Traduora to become the home for managing your translation workflow, that's why we have made all of the core products **open-source** with the intention of growing a **community** and enabling developers to build on top of it as a platform.
    
    We are going to also use Traduora from our other open-source platforms (currently https://github.com/ever-co/ever-gauzy and https://github.com/ever-co/ever-demand). You are welcome to check more information about the platforms at our official website - https://ever.co.
    
    ## ✨ Features
    
    For a quick features review, please see our official docs screenshots page.
    
    A short list of platform features:
    
    - 5-minute setup with Docker, Kubernetes, or from source
    - Find what you are looking for with an instant search
    - Invite your team, everyone can work together on the same project
    - Automate your translation workflow via our REST API
    - Import and export to your favorite formats: JSON flat and nested, CSV, YAML flat and nested, Java Properties, XLIFF 1.2, Gettext (po), Strings, Android Resources (xml).
    - Community-contributed CLI available at https://github.com/iilei/traduora-cli (not official CLI)
    
    For more information check out our official website traduora.co, or our docs at docs.traduora.co.
    
    Any missing feature you'd like to see? File an issue with the feature request to let us know.
    
    ## 📄 Documentation
    
    Please refer to our official Platform Documentation.
    
    ## 📊 Activity
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  okimesem1983/blender-ai-mcp-addon
    ⭐ 1215 stars  |  🍴 3 forks  |  💻 None  |  📅 2026-12-04
    🔗 https://github.com/okimesem1983/blender-ai-mcp-addon
    📡 来源: 🚀 5天300+星
    🏷️ ai-agents, ai-assistant, blender, blender-addon, blender-ai, blender-automation, blender-mcp, blender-plugin, blender-scripting, bpy
    📝 AI assistant and MCP server for Blender: visual chat, scene tools, multi-agent workflows. Works with ChatGPT/GPT, Claude, Gemini, Ollama, OpenCode. Blender AI addon, copilot for 3D, bpy Python scripting, MCP integration.

    README 摘要:
    ﻿# mcp-for-blender-pro
    
    ### Your Blender scene. Your AI models. One creative workspace.
    
    **An AI assistant for Blender that can inspect your scene, build objects, edit materials, find assets and carry out multi-step workflows—with a visual chat workspace and a built-in Model Context Protocol (MCP) server.**
    
    Download · Getting started · Connections and agents
    
    ## Turn a creative brief into scene operations
    
    Start with an idea. Ask the assistant to inspect your scene, create a product-display layout, arrange objects, assign materials or prepare an export. Follow its actions in the conversation and inspect the result in the viewport preview. Keep working in Blender throughout the process.
    
    **mcp-for-blender-pro brings conversation, scene tools, model choice and agent workflows together.** It is designed for artists who want faster iteration, technical artists who automate repetitive work, and developers connecting AI tools to Blender.
    
    ## Why choose mcp-for-blender-pro?
    
    | Capability | What it gives you |
    |---|---|
    | **Blender-aware assistance** | Scene and object inspection gives the assistant context before it acts. |
    | **A visual Studio workspace** | Chat, scene objects, viewport snapshots, approvals and a task board in a companion window. |
    | **Your choice of AI** | Connect supported cloud providers, local Ollama models or compatible custom endpoints. |
    | **Saved connections** | Keep work and personal connections separate, including multiple keys for the same provider. |
    | **One assistant or a team** | Use a single model for quick changes, or managers, workers and reviewers for structured tasks. |
    | **Built-in MCP server** | Connect OpenCode and other clients supporting authenticated Streamable HTTP MCP. |
    | **21 scene tools** | Create, inspect, edit, capture, search assets, consult Blender APIs and export scenes. |
    | **Multilingual menus** | Choose English, German, French, Spanish or Chinese for the main interface. |
    
    ## From a quick edit to an agent team
    
    Use **Single assistant** for direct, conversational work. For larger tasks, configure a **Team chain** with individual responsibilities, instructions and models.
    
    - **Manager:** breaks the request into assignments and acceptance criteria.
    - **Workers:** perform the assigned scene operations.
    - **Reviewers:** inspect results and approve work or return specific findings.
    
    Tasks run sequentially so scene edits stay ordered. A blocked task gets one correction attempt; a second failed review stops the work

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  GTA-Vl-Port-PC/.github
    ⭐ 713 stars  |  🍴 0 forks  |  💻 None  |  📅 2026-12-04
    🔗 https://github.com/GTA-Vl-Port-PC/.github
    📡 来源: 🚀 5天300+星
    🏷️ cyberleak-launcher, game-software, grand-theft-auto, grand-theft-auto-v, gta, gta-six-pc, gta-v-windows, gta-vi-pc-hype, gta6-pc-port-windows, gtaiv
    📝 Grand Theft Auto VI takes players into the fictional state of Leonida, featuring the iconic Vice City alongside diverse environments, detailed streets, and an expansive criminal underworld.

    README 摘要:
    # Grand Theft Auto VI – PC System Requirements for 20 FPS Gameplay
    
    Password: github
    
    ---
    
    # Installation Instructions
    
    1. Download the available GTA 6 PC package using the button above.
    2. Extract the downloaded archive with a compatible file extraction utility.
    3. When prompted for a password, enter **github** to unpack the files.
    4. Follow the included setup instructions and check that your system meets the requirements below before attempting to launch the game.
    
    ---
    
    ## 🧠 Overview
    
    Grand Theft Auto VI is an ambitious open-world action-adventure experience built around a richly detailed environment, cinematic storytelling, dynamic characters, and a wide range of activities. Its world combines busy urban areas, coastal locations, highways, and varied landscapes, creating an environment where exploration and interaction play an important role.
    
    This PC configuration is aimed at users targeting approximately 20 FPS on lower-end hardware. It focuses on reducing the demands placed on the processor and graphics card by using a 720p resolution, the lowest available graphics preset, and an SSD for storage. A system with the listed components may provide a starting point for evaluating low-end performance, although actual results will depend on the final PC version, optimization, drivers, and individual hardware.
    
    ## 🚀 Key Features
    
    | Feature | Description |
    |---|---|
    | 🌆 Open-World Environment | Explore a large game world featuring detailed locations, varied landscapes, and dynamic surroundings. |
    | 🎬 Story-Driven Experience | Follow a cinematic narrative with characters, missions, and connected events. |
    | 🚗 Vehicles and Exploration | Travel through the world using different vehicles and explore its many locations. |
    | 🎮 Gameplay Activities | Take part in missions, action sequences, exploration, and other open-world activities. |
    | ⚙️ Reduced Graphics Settings | Lower visual quality can help reduce the workload placed on your PC hardware. |
    | 🖥️ 720p Resolution Target | A lower resolution is intended to make gameplay more manageable on less powerful graphics cards. |
    | 🚀 Upscaling Support | FSR or a similar upscaling technology may help improve performance if supported by the PC version. |
    | 💾 SSD Storage | An SSD is recommended to provide suitable storage performance for a large open-world game. |
    
    ## 💻 System Requirements
    
    | Component | Minimum Requirements |
    |---|---|
    | Operating System | Windows 10 64-bit |
    | Processor | Intel Core i5-8400 / AMD Ryzen 5 2

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  synvia-corp/Open-Higgsfield
    ⭐ 56 stars  |  🍴 10 forks  |  💻 HTML  |  📅 2026-12-04
    🔗 https://github.com/synvia-corp/Open-Higgsfield
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    📝 Free and Open-source alternative to Higgsfield — Un-Sensored AI image and video generation & cinema studio with 20+ models (Flux, SDXL, Midjourney, Ideogram). Self-hosted, customizable, MIT licensed.

    README 摘要:
    # Open Higgsfield: Unrestricted Open-Source Alternative to Higgsfield
    
    > **The free, open-source alternative to Higgsfield.** Make images, videos, audio and finished clips with more than 240
    > image and video models and four production studios, from one app: no content filters of its own, no closed ecosystem,
    > no subscription. You pay your model provider only for what you generate. What a model will make is up to the model and
    > the host that runs it: some filter, and the app does not add to that.
    
    An open-source AI creative studio (image, video, audio, agent and production studios) that runs on your own computer. Your creations and files stay with you,
    and models are called with your own API key — VideoRouter by default, with Seedance,
    Kling, Veo, MiniMax, Wan, FLUX, Seedream and many more. **Or run models on your own GPU, with no API key:** pick
    **This computer** as the host of a model that supports it (see Run models on your own GPU).
    
    Join the community on Discord for questions, feedback and what you make.
    
    Open Higgsfield is an independent project. It is not affiliated with, endorsed by or connected to Higgsfield.
    
    ## Try it online: no install
    
    **Hosted version: https://videorouter.sh/open-higgsfield/**
    
    The whole app (Image, Video, Audio, AI Agent and the studios) in your browser. There is nothing to install and no
    account to create: paste your own VideoRouter API key when it asks for one, and
    generations are billed to it. Your library is kept apart from everyone else's and is found again by the same key (see
    Hosted version). Models that run on your own GPU need the app on your own computer.
    
    Developer docs: videorouter.sh/open-higgsfield/docs.
    
    ## Download the desktop app
    
    One-click installers: no Python and no terminal required. The same app in its own window.
    
    | Platform | Download |
    |---|---|
    | macOS, Apple silicon (M1 and later) | Open-Higgsfield-mac-apple-silicon.dmg |
    | Windows (x64) | Open-Higgsfield-windows-setup.exe |
    | Linux (x64) | Open-Higgsfield-linux.tar.gz, or build it yourself with `./packaging/build.sh` |
    
    All releases: github.com/synvia-corp/Open-Higgsfield/releases
    
    Your library, models and the local engine are kept in your user folder (`~/Library/Application Support/Open Higgsfield`
