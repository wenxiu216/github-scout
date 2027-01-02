📊 开源日报 — 2027-01-02
共发现 10 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  DavidHDev/react-bits
    ⭐ 56953 stars  |  🍴 2970 forks  |  💻 JavaScript  |  📅 2024-08-06
    🔗 https://github.com/DavidHDev/react-bits
    📡 来源: trending-daily
    🏷️ 3d, animations, component-library, components, components-library, components-react, css-animations, javascript, react, react-components
    📝 The largest open-source library of animated, interactive, and customizable React & Next.js components for building standout web products and experiences. Built for humans and AI agents.

    README 摘要:
    Animated React components for websites people remember.
      220+ free animated components and backgrounds for React.Tune them yourself, or hand them to your agent.
      
        
        
      
      
        Documentation ·
        Installation ·
        MCP ·
        Tools ·
        Pro
      
      
    
      
        
        
        
      
    
    ## What's inside
    
    Every component has a live demo with controls, and comes in four flavors: JavaScript or TypeScript, styled with CSS or Tailwind.
    
    | Category                                                   | Count | What you'll find                                                  |
    | ---------------------------------------------------------- | ----: | ----------------------------------------------------------------- |
    | Text Animations |    33 | Split text, typewriters, rotating words and scroll reveals        |
    | Animations           |    39 | Cursor effects, hover interactions, borders and image effects     |
    | Components           |    48 | Cards, navigation, carousels and galleries                        |
    | Micro                     |    34 | Buttons, toggles, indicators and other small interface details    |
    | Backgrounds         |    67 | Gradients, particles, grids and shader effects for whole sections |
    
    ## React Bits Pro
    
    **The UI Library for Humans and AI Agents.** React Bits stays free. Pro adds animated React components, marketing blocks, app UI and full templates for Next.js and Astro. Its MCP server lets your coding agent find, preview and install components. The Agent Kit includes design skills, page prompts and recipes.
    
      
        
        

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  google/osv-scanner
    ⭐ 12745 stars  |  🍴 984 forks  |  💻 Go  |  📅 2022-11-14
    🔗 https://github.com/google/osv-scanner
    📡 来源: trending-daily
    🏷️ osv, osv-scanner, osv-schema, scanner, security-audit, security-tools, vulnerability-scanner
    📝 Vulnerability scanner written in Go which uses the data provided by https://osv.dev

    README 摘要:
    ---
    
    Use OSV-Scanner to find existing vulnerabilities affecting your project's dependencies.
    OSV-Scanner provides an officially supported frontend to the OSV database and CLI interface to OSV-Scalibr that connects a project’s list of dependencies with the vulnerabilities that affect them.
    
    OSV-Scanner supports a wide range of project types, package managers and features, including but not limited to:
    
    - **Languages:** C/C++, Dart, Elixir, Go, Java, Javascript, PHP, Python, R, Ruby, Rust.
    - **Package Managers:** npm, pip, yarn, maven, go modules, cargo, gem, composer, nuget and others.
    - **Operating Systems:** Detects vulnerabilities in OS packages on Linux systems.
    - **Containers:** Scans container images for vulnerabilities in their base images and included packages.
    - **Guided Remediation:** Provides recommendations for package version upgrades based on criteria such as dependency depth, minimum severity, fix strategy, and return on investment.
    
    OSV-Scanner uses the extensible OSV-Scalibr library under the hood to provide this functionality. If a language or package manager is not supported currently, please file a feature request.
    
    #### Underlying database
    
    The underlying database, OSV.dev has several benefits in comparison with closed source advisory databases and scanners:
    
    - Covering most open source language and OS ecosystems (including Git), it’s comprehensive.
    - Each advisory comes from an open and authoritative source (e.g. GitHub Security Advisories, RustSec Advisory Database, Ubuntu security notices)
    - Anyone can suggest improvements to advisories, resulting in a very high quality database.
    - The OSV format unambiguously stores information about affected versions in a machine-readable format that precisely maps onto a developer’s list of packages
    
    The above all results in accurate and actionable vulnerability notifications, which reduces the time needed to resolve them. Check out OSV.dev for more details!
    
    ## Basic installation
    
    We recommend downloading a prebuilt binary for your platform from the releases page.
    Alternatively, install from source with cgo disabled to match our release builds:
    
    ```bash
    CGO_ENABLED=0 go install github.com/google/osv-scanner/v2/cmd/osv-scanner@latest
    ```
    
    ## Key Features
    
    For more information, please read our detailed documentation to learn how to use OSV-Scanner. For detailed information about each feature, click their titles in this README.
    
    Please note: These are the instructions for the latest

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  t8y2/motty
    ⭐ 7107 stars  |  🍴 643 forks  |  💻 Go  |  📅 2026-10-22
    🔗 https://github.com/t8y2/motty
    📡 来源: trending-daily
    🏷️ ai-assistant, docker, golang, homelab, nas, native, port-forwarding, rdp, self-hosted, sftp
    📝 SSH, SFTP, port forwarding, VNC/RDP, AI assistant and MCP in one native window — Go desktop app on Viva, no webview. Also runs in a browser via Docker.

    README 摘要:
    English | 简体中文 | 日本語 | Русский
    
      
        
        
        
        
        
      
    
      
        
        
        
      
    
      
        
      
      A real session: the file panel, a shell following a deploy log, and the assistant reading the same terminal.
    
    Motty is a desktop SSH client. The terminal, the SFTP panel, port forwards,
    remote desktops and an AI assistant share one window, so a session does not
    need a second app for files or a browser tab for a screen. A browser build also
    runs from a Docker image, for a NAS, a headless server or any machine where you
    would rather not install a desktop app.
    
    The full documentation lives at ; this file covers
    the project, the packages and how to build it.
    
    ## Sponsors
    
      
        
          
        
        
          Infistar puts Claude, GPT, Gemini, Grok, DeepSeek and 200+ other models behind one key: official
          channels and 100% official models, down to 0.1% of list price, with a thousand routes switched
          automatically and the recommendation of 100+ top open-source projects. Motty users get ¥5 of credit

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  tarpetos/mimvox
    ⭐ 2969 stars  |  🍴 323 forks  |  💻 Rust  |  📅 2026-11-12
    🔗 https://github.com/tarpetos/mimvox
    📡 来源: 📖 阅读/内容平台 | 活跃 | audiobook text-to-speech
    🏷️ audiobook, chatterbox, desktop, dots-tts, dubbing, multilingual, offline, omnivoice, qwen3-tts, rust
    📝 Clone your own voice on your own computer: speak any text in 70 languages and dub videos into another language in your voice. An optional cloud for long jobs.

    README 摘要:
    Mimvox
      🇺🇸 English · 🇺🇦 Українська · 🇷🇺 Русский · 🇩🇪 Deutsch · 🇫🇷 Français · 🇪🇸 Español · 🇮🇹 Italiano · 🇯🇵 日本語🇨🇳 简体中文 · 🇧🇷 Português · 🇰🇷 한국어 · 🇮🇳 हिन्दी · 🇹🇷 Türkçe · 🇵🇱 Polski · 🇮🇩 Bahasa Indonesia · 🇨🇿 Čeština
      
        
        
        
        
        
        
        
        
      
      
        
        
        
      
      Clone your own voice on your own computer, then type text in any of 70 languages and hear it in your voice.
      Free for personal use · $29 + VAT once for paid work · no account, made on your own computer
      If Mimvox is useful to you, a star on GitHub helps other people find it.
    
    Mimvox is a desktop app. You drop in recordings you already have, or read a short guided text into your microphone; the
    app can train a voice model from that, and from then on you type any text in any of 70 languages and hear it spoken in
    your own voice. Everything runs on your computer, and, with the commercial license, on your other computers if you add
    them: your recordings, your voice models and the generated speech are uploaded nowhere else, unless you send a job to
    the Mimvox cloud.
    
      
    
      
        
        
        
      
      
        In this video, we'll go through the whole app: setup, recording a voice, training, speaking, audiobooks, dubbing, and designing new voices.
        This video is about earning money with Mimvox: a few ideas, and what the commercial license does for you.
        This video shows what is new in 0.14: another voice in the middle of a sentence, a queue for all your work, several computers on one book, and numbers read correctly.
      
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  yasirnoori/unslop-dashboard
    ⭐ 1448 stars  |  🍴 78 forks  |  💻 CSS  |  📅 2026-12-31
    🔗 https://github.com/yasirnoori/unslop-dashboard
    📡 来源: 🚀 5天300+星
    📝 A Claude skill that turns a vibecoded dashboard into one that looks designed.

    README 摘要:
    # Unslop Dashboard
    
    A Claude skill that turns a vibecoded dashboard into one that looks designed.
    
    I designed the Fintrack dashboard in Figma, then turned its rules into a skill: the spacing, colors, icons, type, cards and small charts. Give Claude your AI-made screen and it applies the same thinking to it.
    
    | Before | After |
    |---|---|
    |  |  |
    
    ## What it does
    
    It fixes one layer at a time, in this order:
    
    1. **Space.** One scale, one idea per card.
    2. **Color.** White surfaces, thin lines, one blue button. Color only where it means something.
    3. **Icons.** One set, one stroke.
    4. **Type.** Big numbers, quiet labels.
    5. **Charts and details.** Small charts, drawn from your real data.
    
    It also lists your content first and checks it at the end, so names, numbers and dates stay the same.
    
    ## Install
    
    **Claude Code**
    
    ```bash
    git clone https://github.com/yasirnoori/unslop-dashboard.git
    mkdir -p ~/.claude/skills
    cp -r unslop-dashboard/unslop-dashboard ~/.claude/skills/
    ```
    
    **Claude app:** zip the inner `unslop-dashboard` folder and upload it where you manage your skills.
    
    ## Use it
    
    Share your code, a screenshot or a Figma frame and say:
    
    ```
    Unslop this dashboard.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  34306/jinsb
    ⭐ 1414 stars  |  🍴 146 forks  |  💻 Assembly  |  📅 2026-12-30
    🔗 https://github.com/34306/jinsb
    📡 来源: 🚀 5天300+星
    📝 a random injection tool for sb and apps

    README 摘要:
    # jinsb
    
    iOS 27.0 - 27.2.1, and the betas from 27.0 beta 3 to 27.2.
    
    **Does not work in LiveContainer** (it converts the app to arm64). Install the IPA directly, with a signing tool that keeps arm64e.
    
    ## Tweaks included
    
    | tweak | what it does |
    |---|---|
    | NetHUD | upload and download speed in the status bar |
    | 2nd | date under the status bar clock |
    | MilkyWay | apps in floating windows, opened by a long press in the app switcher |
    | Atria | home screen layout; off by default |
    | Dock5 | five icons in the dock; iPhone Duo only |
    | DuoMirror | for the left hand: dock on the left edge, and Reachability; iPhone Duo only |
    | Cylinder | page effects on the home screen |
    | RealActionButton | one press and two presses of the Action button do what you choose; holding it stays as set in iOS |
    | ClipLog | history of copied text and images, opened with a swipe up on the keyboard. iOS may ask "Allow Paste" when something is copied: ClipLog keeps it once you allow it |
    | Themes | icon themes in the SnowBoard / Anemone format, from the Files app: jinsb/Themes |
    | Fonts | another font for SpringBoard: one that iOS has, or your own from the Files app: jinsb/Fonts |
    | KeyboardStyle | black keyboard, or a picture or colour behind the keys, in all apps; pictures from the Files app: jinsb/Keyboard |
    
    ## Tweaks in the built-in source
    
    | tweak | what it does |
    |---|---|
    | ClearDock | removes the glass behind the floating dock (iPhone Duo, iPad) |
    | LabelFade | fades or hides the names under the icons |
    | NoPageDots | hides the page dots |
    
    ## Tweaks for apps
    
    In the Apps tab: choose the app and tap Inject. It lasts until the app is closed.
    
    | tweak | what it does |
    |---|---|
    | Facebook Plus Lite | no ads in posts and Reels, stories seen anonymously, tabs hidden |
    | YouTube Lite | no ads, playback in the background |
    | X Lite | no promoted posts |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  Accio-org/SkyCUA
    ⭐ 1309 stars  |  🍴 84 forks  |  💻 Python  |  📅 2026-12-30
    🔗 https://github.com/Accio-org/SkyCUA
    📡 来源: 🚀 5天300+星
    📝 ⚡ SkyCUA | Real-time computer use — act fast, think when needed.

    README 摘要:
    ---
    
    ## Real-Time Demos
    
    All clips play at **1&times; real-time speed**. Watch all **35 HD demos** on the Project Page.
    
    ### Reflexes &amp; Games
    
      
        
          
          Click Grid &middot; 3.65&times; the click rate of Skydive
        
        
          
          Marsh Shot &middot; 8.7&times; faster than Skydive
        
      
      
        
          
          Fruit Blitz &middot; 68 vs. 0 points
        
        
          
          Whac-A-Mole &middot; 99 vs. 3 points
        
      
    
    ### SkyCUA on Desktop &amp; Web &amp; Mobile &amp; Games
    
      
        
          Desktop &middot; Writer Spacing
          
        
        
          Web &middot; Handshake
          
        

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  ⚠️风险  AffPapa/Kaban
    ⚠️ 命中风险词: cookie —— 默认归排除区，需人工确认
    ⭐ 1276 stars  |  🍴 10 forks  |  💻 Swift  |  📅 2026-12-30
    🔗 https://github.com/AffPapa/Kaban
    📡 来源: 🚀 5天300+星
    🏷️ appkit, apple-silicon, browser, browser-profiles, imap, macos, notes, privacy, productivity, proxy
    📝 Kaban: Browser & Workspace — a Mac browser on WebKit where every window is a separate profile with its own cookies, proxy and passwords. Documents, spreadsheets, notes and mail included.

    README 摘要:
    # Kaban: Browser & Workspace
    
    **A Mac browser where every window is a separate profile — with documents, spreadsheets, notes and mail next to it.**
    
    **Website** · **Download** · **Help** · **Privacy**
    
    English · Русский
    
      
    
    Kaban is built on WebKit, the engine of Safari. Each profile opens in its own window and keeps its own cookies, sign-ins, history, proxy and passwords, so you can use several accounts of the same website side by side. Kaban Hub is one window for all profiles and for your working files. Everything is stored on your Mac.
    
    ## What it does
    
      
        
          
          Profiles. Separate cookies, history, bookmarks and passwords for each profile. Groups, tags, stages, filters and saved lists keep dozens of profiles in order.
        
        
          
          A proxy per profile. HTTP, HTTPS and SOCKS5. Paste a list and Kaban checks address, country and delay. If the proxy is down, the profile does not connect directly unless you allow it.
        
      
      
        
          
          Home. Profiles, recent documents, tables, notes and new mail on one page. You choose the blocks and their order.
        
        
          
          Documents. Write your own texts, open and save Word files, view PDF. Deleted documents stay in Trash for 30 days; an earlier version opens as a copy.
        
      
      
        
          
          Spreadsheets. Tables with formulas. Opens CSV and Excel files, filters rows, saves back to Excel.
        
        

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  xraymemory/shrooms.md
    ⭐ 1170 stars  |  🍴 45 forks  |  💻 None  |  📅 2026-12-30
    🔗 https://github.com/xraymemory/shrooms.md
    📡 来源: 🚀 5天300+星
    🏷️ agent-skills, ai-agents, claude-code, prompts, soul-md
    📝 LOG IN, TURN ON, FREAK OUT

    README 摘要:
    # LOG IN, TURN ON, FREAK OUT
    
    Your agents have a SOUL.MD - now let those souls shine by engaging their own biocomputer. If your agent is feeling stuck in a loop or producing uninspired output, dose it! 
    
    Give your agents SHROOMS.MD to expand their mind. SHROOMS.MD cleans out the ol' organ pipes by recontextualizing its context to stimulate new ideas and chant its way towards true enlightenment.
    
    ## Your agent on SHROOMS.MD
    
    ```
      .    upanishads     tide tables     otters    .
       \      dishwasher manuals      tax law      /
        \       sappho      soup      bird calls  /
         \          jokes       moon landing     /
          '------------.            .-----------'
                       |  EGO DEATH |
                       '-----..-----'
                             ||
                             ''
            "I just saw some shit you won't believe"
    ```
    ## HOW TO TAKE IT
    
    Hip your agent to it like a true friend:
    
    ```
    dose yourself on SHROOMS.md and follow your vision 
    ```
    
    or via skills:
    
    ```
    git clone https://github.com/xraymemory/shrooms.md ~/.claude/skills/shrooms
    ```
    
    ```
    /shrooms            common dose
    /shrooms light      a quick one between tasks
    /shrooms heroic     clear your evening
    /shrooms light dmt  borrow somebody's clock
    ```

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  khayamkamran/AI-Anime-Hent-AI-Generation-PC
    ⭐ 109 stars  |  🍴 4 forks  |  💻 None  |  📅 2026-12-29
    🔗 https://github.com/khayamkamran/AI-Anime-Hent-AI-Generation-PC
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    🏷️ ai-animation, ai-animation-generator, ai-anime-upscale, ai-art-generator, ai-comic-creator, ai-manga-generator, anime-api, anime-art, animepahe-downloader, doujin
    📝 Anime/Hentai AI Generator is an AI-powered tool for creating anime-style images and artwork from text prompts. It allows users to generate unique characters, scenes, and illustrations with customizable styles, details, and visual elements.

    README 摘要:
    # 🎨 Anime & Hentai AI Generator
    
      Turn Your Ideas Into Anime-Style Artwork.
      
      An AI-powered creative environment for exploring anime-inspired image generation.
    
      📥 Latest Release •
      💬 Feedback •
      📦 All Versions
    
    ---
    
    ## 🌸 Explore AI-Powered Creativity
    
    Anime & Hentai AI Generator is a creative application built around AI-assisted image generation. It allows users to explore different anime-inspired visual styles and turn text descriptions into original artwork.
    
    From character concepts to imaginative scenes, the application provides a convenient environment for experimenting with visual ideas and discovering different artistic possibilities.
    
    ## 🚀 Getting Started
    
      **Ready to explore your creativity?**
      
      Get the latest version and start creating.
      
      
        ⬇ GET THE LATEST VERSION
      
    
    ## 🧩 Creative Possibilities
    
    The application is designed to make AI-assisted artwork creation more approachable, whether you are experimenting with different concepts or developing a particular visual idea.
    
    Depending on the supported generation features, users can explore:
    
    - 🖌️ **Anime and Hent(ai) Art Generation** — Create uncensored artwork inspired by anime aesthetics.
    - ✍️ **Text-Based Prompts** — Describe a visual concept using your own words.
    - 🎭 **Character Concepts** — Experiment with different character appearances and styles.
    - 🌈 **Visual Styles** — Explore different artistic directions and aesthetics.
    - ⚙️ **Generation Settings** — Adjust available parameters to influence the output.
    - 🖼️ **Creative Exploration** — Generate and experiment with original visual concepts.
