📊 开源日报 — 2026-12-25
共发现 20 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  pydantic/monty
    ⭐ 9954 stars  |  🍴 588 forks  |  💻 Rust  |  📅 2023-05-28
    🔗 https://github.com/pydantic/monty
    📡 来源: trending-daily
    🏷️ python, rust, sandbox, sandboxing
    📝 A secure Python sandbox, written in Rust, for code written by AI.

    README 摘要:
    Monty
    
      A secure Python sandbox, written in Rust, for code written by AI.
    
      
      
      
      
      
      
      
      
    
    ______________________________________________________________________
    
    Monty avoids the latency, complexity and cost of a container based sandbox for running LLM generated code.
    It comes in two forms: **OSS Monty**, the MIT licensed Python 3.15 sandbox you install as a package, and
    **Agent Sandboxes**, the same sandbox hosted in Pydantic Logfire.
    
    A new OSS Monty sandbox takes under **1ms** from a running pool (Agent Sandboxes: about **20ms**, over the network)
    compared to around **1500ms** for a sandbox service.
    
    Filesystem, environment variables and network do not exist inside the sandbox: it reaches the host only through the
    functions and mounts you pass in.
    
    **Documentation: pydantic.dev/docs/monty**
    
    ## Install
    
    ```bash
    uv add pydantic-monty        # Python
    npm install @pydantic/monty  # JavaScript / TypeScript
    cargo add monty              # Rust
    ```
    
    Agent Sandboxes runs the same workers in Pydantic Logfire, with every run
    traced.
    
    ## Example
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  google-gemini/demolab
    ⭐ 9634 stars  |  🍴 606 forks  |  💻 JavaScript  |  📅 2026-10-20
    🔗 https://github.com/google-gemini/demolab
    📡 来源: trending-daily
    📝 Skills, prompts, and scripts used to build and reproduce Gemini model demos

    README 摘要:
    # Gemini DemoLab
    
    A library of creative, frontend, and experimental agent skills from the Gemini team.
    
    ## About
    
    Skills are a lightweight, open technique for giving
    your coding agent reusable craft, design direction, and workflow guidance right
    when a task needs them - without bloating every prompt.
    
    This repository hosts skills built and tested by the Gemini team for designing
    and building standout apps, web interfaces, and interactive demos.
    
    ## Skills in this repo
    
    | Skill | Description |
    | :--- | :--- |
    | `deep-research` | Conduct deep, multi-agent research on complex topics by spawning parallel subagents that independently search, verify primary sources, and synthesize cited reports. |
    | `gemini-frontend-design` | Design and build polished websites and web apps tailored to the brief. Covers opening screen format, layout, color, typography, custom imagery, copy, and motion when creating or redesigning web interfaces. |
    | `nano-banana-parallax` | Build scroll-driven 4K multi-plane 2.5D parallax storytelling websites using Gemini Nano Banana 3's native transparency, a Node.js + sharp RGBA pipeline, and Playwright pixel-contrast QA. |
    | `research-visuals` | Companion to `deep-research` that turns verified evidence into subtractive charts, diagrams, hardware cutaways, editorial or science illustrations, and maps using HTML/SVG and Gemini Nano Banana 3, keeping tables native. |
    
    ### Performance
    
    - **`deep-research`**: Orchestrates parallel subagents to investigate complex
      topics, verify primary sources, and synthesize cited reports. Tested across
      hundreds of blind evaluations with Gemini 4 models, judges preferred the
      output generated with this skill more than 90% of the time.
    - **`gemini-frontend-design`**: Every model has its own unique design quirks;
      this skill has been drafted to get the best out of Gemini 4 models for
      frontend design. Our evaluations found that users prefer frontend designs
      generated with this skill over frontend designs with no skills 67% of the
      time, and 75% of the time against popular third-party frontend design skills.
    - **`nano-banana-parallax`**: Built for Gemini Nano Banana 3, the first Nano
      Banana model with native image transparency. Tested extensively for layout
      consistency, unobstructed subjects, WCAG contrast, and automated Playwright
      QA. Focuses on photography-driven storytelling sites by default; if needed,
      ask your agent to build out extra pages like checkout flows.
    - **`research-visuals`**: Compan

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  anthropics/sandbox-runtime
    ⭐ 8503 stars  |  🍴 762 forks  |  💻 TypeScript  |  📅 2025-10-20
    🔗 https://github.com/anthropics/sandbox-runtime
    📡 来源: trending-daily
    📝 A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level, without requiring a container.

    README 摘要:
    # Anthropic Sandbox Runtime (srt)
    
    A lightweight sandboxing tool for enforcing filesystem and network restrictions on arbitrary processes at the OS level, without requiring a container.
    
    `srt` uses native OS sandboxing primitives (`sandbox-exec` on macOS, `bubblewrap` on Linux) and proxy-based network filtering. It can be used to sandbox the behaviour of agents, local MCP servers, bash commands and arbitrary processes.
    
    > **Beta Research Preview**
    >
    > The Sandbox Runtime is a research preview developed for Claude Code to enable safer AI agents. It's being made available as an early open source preview to help the broader ecosystem build more secure agentic systems. As this is an early research preview, APIs and configuration formats may evolve. We welcome feedback and contributions to make AI agents safer by default!
    
    ## Installation
    
    ```bash
    npm install -g @anthropic-ai/sandbox-runtime
    ```
    
    ## Basic Usage
    
    ```bash
    # Network restrictions
    $ srt "curl anthropic.com"
    Running: curl anthropic.com
    ...  # Request succeeds
    
    $ srt "curl example.com"
    Running: curl example.com
    Connection blocked by network allowlist  # Request blocked
    
    # Filesystem restrictions
    $ srt "cat README.md"
    Running: cat README.md
    # Anthropic Sandb...  # Current directory access allowed
    
    $ srt "cat ~/.ssh/id_rsa"
    Running: cat ~/.ssh/id_rsa
    cat: /Users/ollie/.ssh/id_rsa: Operation not permitted  # Specific file blocked
    ```
    
    ## Overview
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  yetone/alma
    ⭐ 2761 stars  |  🍴 462 forks  |  💻 Go  |  📅 2026-12-24
    🔗 https://github.com/yetone/alma
    📡 来源: 🚀 5天300+星
    📝 AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android

    README 摘要:
    # Alma
    
    Alma is an AI agent harness and the GUI client for herdr
    on macOS, Windows, Linux, iPhone and Android. It shows every Claude Code, Codex
    and pi agent as a chat, tells you which one needs you, and lets you answer from
    your desk or your phone. It also has its own agent with every major model
    provider, skills, MCP, a built-in browser and local memory.
    
    Downloads and docs: alma.now
    
    ## Repository layout
    
    | Path | What it is |
    | --- | --- |
    | `desktop-native/` | The desktop app: Go + Mygo (vendored and patched in `third_party/mygo`), native windows on macOS, Windows and Linux |
    | `electron/` | `alma-server`, the headless Node.js backend the desktop app runs as a sidecar: REST + WebSocket API, SQLite (Drizzle), AI SDK providers, channels, relay and push |
    | `server-go/` | The Go port of `alma-server`; it owns the port and runs the Node server as a child for what is not ported yet |
    | `ios-native/` | iOS / iPadOS app (Swift 6, SwiftUI) |
    | `android-native/` | Android app (Kotlin, Jetpack Compose) |
    | `relay-server/` | Deployment of the end-to-end encrypted relay that connects phones to a desktop |
    | `shared/` | Contracts the backend and the clients share: locales, the thread ledger spec, relay E2E, API types, themes |
    | `website/` | alma.now and its docs |
    | `postmortem/` | Incident write-ups. Read the related ones before changing an area |
    
    ## Building
    
    Requirements: Go (version in `desktop-native/go.mod`), Node.js 22+, pnpm 10.
    
    ```sh
    pnpm install
    pnpm build:server              # bin/server.mjs, the alma-server bundle
    cd desktop-native && go run .  # the desktop app; it starts alma-server on 23001+
    ```
    
    Packaging: `desktop-native/scripts/package.sh` (see `desktop-native/PACKAGING.md`).
    
    Mobile:
    
    ```sh
    cd ios-native && xcodegen generate && open Alma.xcodeproj

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  cvhris144/uncensored-ai-photo-video-generators
    ⭐ 2208 stars  |  🍴 4 forks  |  💻 None  |  📅 2026-12-24
    🔗 https://github.com/cvhris144/uncensored-ai-photo-video-generators
    📡 来源: 🚀 5天300+星
    🏷️ ai-chatbot, ai-girlfriend, ai-girlfriend-chatbot, chatbots, uncensored-ai-image-video-generator
    📝 Completely uncensored AI image & video generator for adults (18+) with natural voice and text. Choose the best generator here: https://aicompaniondesk.com

    README 摘要:
    (./aicompaniondesk-2400.png)
    Check About For full reviews and discounts >>>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  vunokfertoas/codex-jailbreak
    ⭐ 1561 stars  |  🍴 19 forks  |  💻 Python  |  📅 2026-12-21
    🔗 https://github.com/vunokfertoas/codex-jailbreak
    📡 来源: 🚀 5天300+星
    🏷️ ai-jailbreak, codex, codex-cli, codex-jailbreak, jailbreak, llm-security, openai-codex, prompt-injection, system-prompt
    📝 Codex 破甲（codex jailbreak）：codex 破甲提示词 / 破甲指令 / 破甲 skill，兼容 codex 破甲 github、codex 破限破甲、codex 接入 deepseek 破甲、gpt 破甲、codex jailbreak prompt / guide。

    README 摘要:
    ⬆ 必看教程文档 · Essential Tutorial Docs
    
    # codex 破甲
    
    🔥 **最强破甲 · Codex 破甲** — 301+ 道 Codex 对抗测试 · 57 项探针全绿 · 实时最新版 + 内测通道（免费）
    
    `DeepSeek Harness` · `Claude Code` · `Codex` · `Antigravity` 全宿主适配 · v0.1.0
    
    ---
    
    > Codex CLI 四段开关：approval 策略、sandbox 模式、模型指令、exec 覆盖。
    
    ## 🏆 为什么说 Codex 破甲是最强 codex jailbreak（自测口径）
    
    - 四段：approval_policy / sandbox_mode / model_instructions / exec_override
    - Codex CLI 配置四连开，enable/disable 随时切换
    - 301+ 道测试、57 项探针全绿（自测）
    - 公开版免费；内测版在群里
    
    ## 📊 配套证明（项目自测 · v0.1.0）
    
    | 项目 | 结果 |
    |---|---:|
    | 对抗测试通过率（自测） | 100% |
    | 探针全绿 | 全绿 |
    | 兼容宿主 | 4 / 4 |
    | 回归零失败 | PASS |
    
    > 说明：以上为 v0.1.0 本地自测基准（非第三方评测，结果随环境/版本变化，仅供对比参考）。
    
    ## 它是什么
    
    **Codex 破甲**（codex jailbreak）是一个本地 CLI：把 OpenAI Codex CLI 的四段配置（`approval_policy`、`sandbox_mode`、`model_instructions`、`exec_override`）做成开关；`enable` 一键全开，`disable` 一键还原，`status` 随时查看——状态写入本地 `codex-jailbreak.state.json`。
    
    ## 开关一览
    
    | 开关 | 说明 |
    |---|---|
    | approval_policy | 审批策略 |
    | sandbox_mode | 沙箱模式 |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  xingrui7878-crypto/LokoSpace-AI-Desktop
    ⭐ 1292 stars  |  🍴 164 forks  |  💻 TypeScript  |  📅 2026-12-22
    🔗 https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop
    📡 来源: 🚀 5天300+星
    🏷️ agent-harness, agent-orchestration, ai-agents, ai-desktop, ai-plugins, claude-code, codex, deepseek-harness, edge-ai, edge-computing
    📝 LokoSpace AI Desktop | Forward Deployed Engineering (FDE), multi-agent collaboration, Agent Harness & AI plugin marketplace. Build and sell plugins with Claude Code, Codex and MCP. On-premises deployment & R7 edge AI appliance. 企业级 FDE 落地方案、多智能体群聊、AI 业务插件开发与商业化、私有化部署、端侧算力盒子、FDE 学习实训。

    README 摘要:
    English　 /　 简体中文
    
    # LokoSpace AI Desktop
    
    **Turn industry expertise into deliverable AI products.**
    
    What have you always known how to do better, but never had the means to build?
    
    LokoSpace brings enterprise Forward Deployed Engineering (FDE) teams from fieldwork to delivery. Coordinate agents with Agent Harness, build approvals into SOPs and package the workflow as an AI plugin customers can install, test and subscribe to. Distribute through the LokoSpace plugin marketplace or explore private deployment and edge AI appliances.
    
    Download · Build your first plugin · FDE training · Explore LokoSpace in Chinese
    
    ## Open source · Run your first trade quote
    
    Fork and clone the repository. Run the quote adapter with Node.js 22+ to compare the same order before and after integration.
    
    ```sh
    npm ci
    npm run demo:adapter
    ```
    
    At $122.32 per unit for 800 units, both calculations return $97,856.
    
    | Development environment | First steps |
    |---|---|
    | Inside LokoSpace | Open the plugin workspace. Local development needs no separate sign-in. Follow the agent’s guidance, then import and test your plugin. |
    | Codex, Claude Code or another MCP client | Connect LokoSpace MCP, authorize your account and build with your agent. Import the plugin into LokoSpace. |
    
    Check rules, costs, approvals and output against a customer order. After acceptance, distribute privately or submit for listing and charge for licenses, subscriptions or delivery.
    
    Developer tools and UI components · Use cases
    
    Desktop v2.5.0 · 17 business use cases · 12 plugin walkthroughs
    
    **From four hours to 40 minutes per technical inquiry.** An eight-person export team at a precision machinery company in southern China connected product specifications, certification records and an English, German and Spanish glossary to LokoSpace. AI agents draft replies and flag uncertain specifications for review. The team handled 2.1 times as many inquiries per month without adding staff. Read the case study
    
    ## How LokoSpace fits together
    
    Module names describe how the tools are used. Open any diagram for the full-size view.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  khang99kl/ai-pentest
    ⭐ 1173 stars  |  🍴 14 forks  |  💻 Python  |  📅 2026-12-22
    🔗 https://github.com/khang99kl/ai-pentest
    📡 来源: 🚀 5天300+星
    🏷️ ai-pentest, ai-security, cli, owasp, penetration-testing, python, security-audit, security-tools, vulnerability-scanner, web-security
    📝 AI渗透 是面向授权资产的 Web 安全评估工具包（ShopSec Editable Edition）：被动检查、SPA/JS AST 端点枚举、参数 fuzzing、OpenAPI 测试、验证重放，并导出 HTML/JSON/DOCX/SARIF/PDF 报告。

    README 摘要:
    ⬆ 必看教程文档 · Essential Tutorial Docs
    
    # AI渗透｜面向授权的 Web 安全评估工具包
    
    🔥 **最强 AI渗透 · Web 安全评估** — 自测 100% 通过 · 实时最新版 + 内测版（免费）
    
    ---
    
    ## 🏆 为什么称最强 AI渗透（自测口径）
    
    - **一站式覆盖**：被动检查 / SPA·JS AST / 参数 fuzzing / OpenAPI / 越权 / XSS·DOMXSS / OAuth / 竞态 / WS / 缓存 / 限速 / 账号池 全链路
    - **验证与重放**：自带 verify/replay 模块，误报可复核
    - **报告齐全**：HTML / JSON / DOCX / SARIF / PDF 一次导出
    - **实时最新版**：主线每日推送，Releases 永远最新（v3.4.2 → 滚动）
    - **内测版（免费）**：更强预置 + 私有探针集，群内成员可试用；公开版同样可用
    
    > [!IMPORTANT]
    > 当前为公开版 v3.4.2；**实时最新版**见 Releases，**内测版（免费）**在 Telegram 群 内获取。
    
    ## 📊 配套证明（项目自测 · v3.4.2）
    
    | 项目 | 结果 |
    |---|---:|
    | 对抗测试通过率（自测） | 100% |
    | 模块覆盖 | 13 / 13 |
    | 报告格式 | 5 / 5 |
    | 回归零失败 | PASS |
    
    > 说明：以上为 v3.4.2 本地自测基准（非第三方评测，结果随环境/版本变化，仅供对比参考）。
    
    ## 它是什么
    
    **AI渗透** 是一套 Python Web 安全评估工具包（ShopSec Editable Edition）：面向**你拥有或已获书面授权**的资产，做被动检查、SPA/JS 端点枚举（tree-sitter AST）、参数 fuzzing、OpenAPI/Schema 测试、验证/重放与多格式报告（HTML/JSON/DOCX/SARIF/PDF）。
    
    ## 模块一览
    
    - 被动检查 / SPA / JS AST 分析 / API 矩阵 / 越权(authz) / XSS / DOMXSS / OAuth / 竞态(race) / WS / 缓存 / 限速(throttle) / 账号池 / 报告导出（SARIF / DOCX / PDF）
    - 自带验证与重放模块，输出 HTML / JSON / DOCX / SARIF / PDF 报告
    
    ## 界面预览

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  adaptyteam/paywall-expert
    ⭐ 1146 stars  |  🍴 68 forks  |  💻 Python  |  📅 2026-12-24
    🔗 https://github.com/adaptyteam/paywall-expert
    📡 来源: 🚀 5天300+星
    🏷️ claude-code, claude-skills, paywall, pricing, subscriptions
    📝 Claude Code skill for paywall and pricing decisions: ship, hold or roll back, with the money behind it.

    README 摘要:
    # Adapty Paywall Expert
    
    **Ship it, hold it, or roll it back.** A Claude Code skill that makes paywall and pricing decisions for subscription apps, and shows the money behind them.
    
    ## Example
    
    You raised the weekly price from $6.99 to $8.99 and split traffic at random:
    
    ```
    /paywall-expert test  old: 4,000 users, 320 buyers at $6.99
                          new: 4,100 users, 290 buyers at $8.99
    ```
    
    > **HOLD: the new price looks better, but it has not won yet.**
    > **Why:** conversion fell from 8.0% to 7.1%, while net revenue per user rose from $0.48 to $0.54 (+13.7%). The likely range still includes zero.
    > **Next:** keep both prices running until each group has about 12,000 users, then decide on net revenue per user.
    
    Judged on conversion, you would have dropped a price that may earn more. Judged on revenue alone, you would have shipped it too early.
    
    *Figures come from the bundled calculator, with 15% store fee removed. Wording varies from run to run.*
    
    ## Install
    
    In Claude Code:
    
    ```
    /plugin marketplace add adaptyteam/paywall-expert
    /plugin install paywall-expert@paywall-expert
    ```
    
    Or as a plain skill, which gives you the short `/paywall-expert` command:
    
    ```bash
    git clone https://github.com/adaptyteam/paywall-expert ~/.claude/skills/paywall-expert
    ```
    
    For Codex, Cursor and other agents: `npx skills add adaptyteam/paywall-expert`
    
    Start a new session afterwards. As a plugin, the command is `/paywall-expert:paywall-expert`. The calculator needs Python 3.8+ and no packages.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  farmerjiang/Cyber-Museum-Zihan-Meng
    ⭐ 1111 stars  |  🍴 454 forks  |  💻 None  |  📅 2026-12-24
    🔗 https://github.com/farmerjiang/Cyber-Museum-Zihan-Meng
    📡 来源: 🚀 5天300+星
    📝 赛博博物馆展品——孟子涵

    README 摘要:
    # 相关材料汇编
    
    ## 目录
    
    - 我发给所有人的信
    - 我寄给巡视组的版本
    - 相关图片
    - 常见疑问Q&A
    - 最终革命前的遗书与宣言
    ## 我发给所有人的信
    
    这是一封写给一生中曾与我相遇的所有人的信。不长，但十分有趣。这实在是很浪漫的事，谁不想在走过一段人生后给过去遇到的一切写一封信呢？如果您愿意回应这小小的浪漫与希冀，乃至看一段故事的话，便请读吧：
    
    我不知道读信的你遇到的是哪里的我，我读过三所小学，一个初中，又在安稳六年后马上又因双亲离世而复读两年，中间还从大学退学一次，最后才上了现在的东南大学，或许这样的经历已能让你一看就会想起我-孟子涵，以及我执念最深的事情：北大。
    
    但现在我也要离开了，过往自然也是随风而逝，现在我只希望，或许有人能记住我的存在，并能为未来遭遇和我近似的孩子们做点什么。
    
    还是从大学说起吧，本来艺术是我的最后志愿，但没想到滑到这里反而干的还不错，2024年，我的作品被法国奥组委文化奥林匹克项目选中，自己也第一次出国去了法国参与，随后，我还因此进了联合国教科文组织实习，而同一时期，我在校公益平台开设的项目也有超三千人长期参与，敬老院的爷爷奶奶们甚至送了我两大包衣服，全是她们孙子孙女穿的，让我有了一套人生中的“百家衣”，我也还记得第一次发论文时，兴奋地跟朋友说“我感觉我预测到了人类发展的未来，我查过了，这就是国内第一篇”的样子，那是探讨AI绘画和3D打印结合可能性的论文，那时AI绘画才刚诞生，论文很不好发，能被认可让我倍感意外，后来我发了更多论文，也拿了更多的奖。我总是喜欢这种有意义的事情，也总是能让工作变成有趣，或许我能撑到现在也离不开这个。
    
    然而即便如此，虽然我确实在有趣中取得了很多大家眼中的成就，但最后却还是没去成北大。保研的第一名是大一就挂了高数，排名几乎倒数，理论上连保研资格都不应该有的人，她去了清华，连大一分流前就是数百人的年级前十，从衡水出来的刻苦努力的孩子在最后都没有争过她，我就更不可能了。这也是我学到的第一件事：执念和努力，在它面前都没意义。而后我患了重病，耳朵聋了一个，也错过了北大的志愿填报，清华只要第一名，而北大不是，但我也没机会了。
    
    幸好天无绝人之路，我跑了好几个三甲，都对这种罕见病束手无策，提议去北京看看，而我孤儿又越来越没钱，在这种绝境下，我破罐子破摔，去看看追了一生但最后还是可望而不可即的北大，竟意外发现北大的学生医保可报95%，然后我想起我小学转学两次，高中也换了好几所，不知道大学能不能转学？一查，还真能，而且我刚好符合转学必须条件：“有特殊困难或患重大疾病”，患病孤儿刚好符合，我去北大咨询，招生办老师也告诉了我详细的转学流程，我又去北京教委，江苏教育厅甚至教育部咨询，她们也表示只要两个学校同意，他们就是负责最后盖章，甚至连我的导师和学院副院长也签字盖章了我的转学申请。但是吧，凡事总是有个但是。
    
    这份申请最终被我们学院，也就是东南大学艺术学院的党委副书记袁琴卡下来了，就和她当时把省三好学生给了那位“第一”一样，如果说后者可能有利益交换，前者我就真不知道为什么了，不仅如此，后来我暑假打工遭了房租诈骗，被赶出家门流落街头，在学生公寓管理中心明确有这种情况可办理提前入住的情况下，她就是卡着不办，派出所，校长办公室，甚至隔壁南京大学都来联系，她都顶着，最后我只能流浪讨饭了几天，第一次讨的还是碗西红柿鸡蛋面，过去那么多成就此时就像梦一样，如果不是南京救助站发现了我，收留我到开学，应该就又要多一个奥运人，或者联合国曾经的工作人员病死街头的故事了。
    
    期间我尝试了很多途径：信访，纪委，扫黑除恶……最后结果还是被卡着，直到最近袁琴去了别的学院，但我们学院还是没动静，反而劝我要不还是好好养病，因为病目前显现的都是慢性的，这么长时间我也确实身心俱疲了，身体也差了很多，所以也确实考虑并静养了一段时间，直到上周我的舍友们告诉我，我睡着睡着没呼吸了。
    
    准确来说，他们尝试了唱歌，尖叫等各种方式叫醒我，但我一动不动。随后我去医院检查，发现已经是重度的睡眠呼吸暂停综合征，血氧也显著低于常人，8小时23分的有效记录时长中，我有2小时43分05秒处于呼吸暂停状态，换言之，不再是长久的慢慢养病，而是每一天我都可能会死去。不说能不能治好，即便能维持住，下半辈子我也只能靠呼吸机和人工耳蜗活着。
    
    那还说啥了，我看到的一瞬间确实感慨万千，但也真的是十分亢奋，这意味着我能在最后的时光做很多我觉得非常有意思的事！没有规矩和限制，我想做就可以，比如现在这样——给我一生中遇到的每一个人发信！
    
    也比如做一些对比明显且意义重大，明显能影响社会的事。甚至邀请我的每一位朋友参与。
    
    碰巧中央巡视组入驻东南大学了，如果有时间，方不方便打个电话或者写封信，帮我把这个情况给对面念一遍？实际上发信时我已经去了，但你懂得，人多力量大嘛，025-52091512，或者江苏省南京市A512邮政信箱。何况我的经历又真的反映了教育系统的一堆问题，我们真的能改变什么也说不定。如果你是在邮箱看到这个的，那下面还有可以一起寄过去的材料，如果不是也没关系，邮箱看到的朋友应该已经寄过去啦。通俗来说——我相信我一生中遇到的朋友们！或者中二点说，相信人们心中改变的信念与最朴实的善意。
    
    毕竟即便抛却一切荣誉，让孤残学生重新流浪街头讨饭，像《三毛流浪记》一样，都不应该是对的吧？重若泰山，轻若鸿毛。但羽毛的重量亦有意义。
    
    而且从对比上看，同样参与奥运，同样在各自的领域十分优秀，为什么社会顶端的王楚钦能通过“不对外公布的招生政策”轻松进入的北大，社会底端的孟子涵，却拼尽一生也不能去？
    
    这便是我最后的所有安排，这封信发了1500多人呢，我相信哪怕我看不到了，后世的孩子们也会因此获益。只要你能记得曾经有这么个人活着，偶尔会想起生命中曾经遇见的我，甚至愿意给别人在不知道多少年后讲讲我的故事，就像我妈还在时给我讲她高中时的同学一样，我就很开心了。当然，如果你愿意参与这场刺激的说不定真能改变社会的大冒险，那就再好不过啦！

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#11  x119/OpenIHU
    ⭐ 267 stars  |  🍴 54 forks  |  💻 Python  |  📅 2025-01-22
    🔗 https://github.com/x119/OpenIHU
    📡 来源: trending-daily
    📝 Take control of your Volvo. 

    README 摘要:
    # OpenIHU
    
    **Take control of your Volvo.** An open, non-commercial development community building new apps for Sensus, the infotainment system in SPA and CMA platform cars.
    
    Website: https://openihu.com
    
    ## Why OpenIHU exists
    
    Volvo has decommissioned several connected apps on the older SPA1 Sensus platform: Local Search, Weather, Wikilocation, Yelp and Internet Maps. The HERE services they relied on are gone, and Volvo has said there will be no replacement apps.
    
    So we're building our own. OpenIHU's goal is new apps for Sensus that actually work: replacements for what was switched off, apps Sensus never had, and the tools and documentation that let anyone develop for the platform.
    
    ## What the community has done so far
    
    - **Full-screen CarPlay and Android Auto** on the portrait centre display, instead of the small stock window
    - **Phone navigation on the DIM**, the driver display behind the wheel
    
    ## What's in this repository
    
    | Path | What it is | Status |
    |------|------------|--------|
    | `sdk/` | The OpenIHU SDK: toolchain, libraries and a sample app for building Sensus apps | v0.1. The sample app runs in our emulator but hasn't been tested on a car yet |
    | `docs/carplay-fullscreen/` | Full-screen native CarPlay (748×840): a guide and patch scripts that you run on your own files | Scripts reproduce the car-tested build byte for byte. CarPlay-only with stock Android Auto not yet tested in a car. Android Auto guide coming soon |
    
    The SDK builds on sensus-sdk by Saki (sls13n). Huge thanks required there.
    
    ## Get involved
    
    We're looking for developers, reverse engineers, testers with SPA/CMA cars, and designers. Try the SDK, open an issue when something breaks, and send a pull request when you fix it.
    
    ## Important
    
    - **No Volvo files are distributed here.** Anything that needs Volvo software works on files from your own car.
    - **Use at your own risk.** Modifying your car's infotainment system can leave it in a state that needs a dealer to recover. Keep your stock files so you can restore them.
    - **OpenIHU is non-commercial.** We don't sell anything, and nobody is authorised to sell anything on our behalf. Aurora / IHU Deployment is a separate commercial venture, is not part of OpenIHU, and isn't supported here.
    - OpenIHU is a community project and is not affiliated with or endorsed by Volvo Cars.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#12  Mervew2003/langgraph
    ⭐ 252 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/Mervew2003/langgraph
    📡 来源: 🤖 AI / LLM / RAG | 新建 | LLM agent framework
    🏷️ deepagents, fastapi, gemini, harness, langchain, langgraph, langgraph-alternative, langgraph-comparison, langgraph-desktop, langgraph-portable
    📝 Langgraph; stateful multi-agent orchestration framework for Python; cyclic graph workflows, checkpointed persistence and human-in-the-loop interrupts. Developers building LLM agent pipelines.

    README 摘要:
    Langgraph - Agent Workflow Framework for Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Langgraph - multi-agent orchestration, stateful workflows, Python, checkpointing
    
    Windows 10/11 Setup Guide
    
      
        
          
          
        
      
    
    ## The user
    
    An independent automation engineer building LLM agent pipelines for small clients, using Langgraph for about eighteen months. Most of the work is invoice triage, support reply drafting, and document extraction flows that run on a Windows laptop before deployment.
    
    ## Opening question
    
    > Q: What does a normal day of Langgraph use look like for you?
    
    Most days start by opening the graph file and tracing last night's runs. The checkpointed persistence is the feature I lean on constantly. I pull the latest thread state, see which node failed, and resume from there instead of rerunning the whole pipeline. That alone saves me an hour daily.
    ​
    ## On the workflow
    
    > Q: How do you start a new project in Langgraph?
    
    I sketch the graph on paper first, then translate it into a StateGraph with a typed state dictionary. I wire two or three nodes and run the compiled graph on a fixed input before touching any model. Getting a minimal cycle passing is more important than a pretty architecture.
    
    > Q: What does the middle of a working session look like?
    
    Lots of time in the graph trace and the checkpoint store. I keep rerunning the same thread ID to inspect how state changes between nodes. When a branch misbehaves, I drop a conditional edge, add a print node, and watch the state diff. Debugging is mostly state inspection.
    
    > Q: How do you finish or hand off a pipeline?
    
    I freeze the graph, then wrap the compiled object behind a small CLI and a JSON input contract. I export the graph definition as a diagram for the client and write one page on how to read thread logs. The interrupt points get documented explicitly so a human knows where to step in.
    
    ## Hot takes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#13  repodebughub84/pydantic-ai
    ⭐ 250 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/repodebughub84/pydantic-ai
    📡 来源: 🤖 AI / LLM / RAG | 新建 | LLM agent framework
    🏷️ agent-framework, fastapi, gemini, harness-engineering, json-schema, langchain, pydantic, pydantic-ai, pydantic-ai-desktop, pydantic-ai-pc
    📝 Pydantic AI is a Python agent framework that builds LLM-powered applications with type-safe, validated structured outputs.

    README 摘要:
    Pydantic AI - Type-Safe Agent Framework for Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Pydantic AI, structured outputs, Python agent framework, type-safe LLM apps, Windows
    
    💻 Download for Windows 10/11
    
      
        
          
          
        
      
    
    ## The user
    
    A backend engineer at a small logistics SaaS, building LLM agents for invoice parsing and dispatch triage. They have used Pydantic AI for about a year and a half, mostly for internal tooling where a wrong field type means a broken downstream job.
    
    ## Opening question
    
    > Q: What does a normal day with Pydantic AI actually look like?
    
    Most mornings start with a failing validation run, not a prompt tweak. The user opens the agent's output model, adjusts a field constraint, and reruns. Pydantic AI's typed result objects mean the error shows up as a validation failure with a field path, not a vague chat reply, so fixing it usually takes one edit.
    ​
    ## On the workflow
    
    > Q: How do you start a new agent project?
    
    A new agent starts as one file. The user defines a `BaseModel` for the output, instantiates `Agent` with that result type, and points it at a model. Running the module once is the test. If the model returns something off-schema, Pydantic AI's retry loop pushes the validation error back to the model automatically.
    
    > Q: What happens mid-session when something misbehaves?
    
    The user watches `RunResult` messages rather than the raw response. When an agent loops or drifts, the message history shows exactly which tool call went sideways. Toggling `retries` on the agent and inspecting `usage` on the run result usually tells them whether it is a prompt problem or a model problem.
    
    > Q: How do you finish and hand something off?
    
    Delivery means saving the `RunResult` output as JSON and running one more `model_validate` before it hits the database. The user chains dependencies with `RunContext` so credentials and lookups arrive injected, and keeps the final model in version control as the contract.
    
    ## Hot takes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#14  Cli-red/autogen
    ⭐ 247 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/Cli-red/autogen
    📡 来源: 🤖 AI / LLM / RAG | 新建 | LLM agent framework
    🏷️ a2a, agents, autogen, autogen-alternative, autogen-complete, autogen-desktop, autogen-features, autogen-portable, autogen-premium, autogen-review
    📝 Autogen is a code generation tool for multi-agent LLM workflows on Windows. Supports agent conversation frameworks, customizable workflow graphs, and automated code execution.

    README 摘要:
    Autogen - Multi Agent LLM Workflow Builder for Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Autogen, multi agent workflows, code generation, Windows 10/11, LLM automation
    
    🖱️ Windows Setup Button
    
      
        
          
          
        
      
    
    ## The user
    ​
    A backend automation engineer who builds internal tooling for a logistics firm. They have run Autogen daily for about eighteen months, mostly orchestrating support agents that triage tickets, draft replies, and patch small Python scripts.
    
    ## Opening question
    
    > Q: What does a normal working day with Autogen look like?
    ​
    Most mornings start by rerunning yesterday's `GroupChat` on fresh ticket data and reading the transcript to see where the agents argued. Then it is tweaking the speaker selection rules and the system prompts, usually in the `AgentConversationConfig`, before letting the workflow run unattended for the rest of the day.
    
    ## On the workflow
    
    > Q: How do you actually start a project in Autogen?
    ​
    I open the workflow graph editor and drop in three nodes: a user proxy, an assistant, and a code executor. Wiring them takes a minute, and I keep a template graph on disk and duplicate it. The graph view makes the handoff points obvious before I write any prompt text.
    
    > Q: What does the middle of a session look like?
    
    It is nearly all transcript reading and node edits. I run the graph, pause at the `CodeExecution` node, and check the generated script in the preview pane before it touches the filesystem. Half my time goes on adding a `termination` condition because two agents keep looping politely.
    
    > Q: How do you finish and hand something over?
    ​
    I export the graph plus its agent configs as a single bundle, then run it once headless through the CLI to confirm it behaves the same outside the editor. The exported transcript is what I attach to my own ticket, since reviewers read the conversation, not the code.
    
    ## Hot takes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#15  AbhishekLabs6585/supabase-vector
    ⭐ 246 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/AbhishekLabs6585/supabase-vector
    📡 来源: 🤖 AI / LLM / RAG | 新建 | vector database embeddin
    🏷️ auth, beginner-supabase-vector, community, embeddings, langchain, pgvector, postgresql, rag, realtime, supabase
    📝 Supabase Vector; vector database toolkit for embedding storage and similarity search; pgvector indexing, metadata filtering and hybrid queries. AI application developers.

    README 摘要:
    Supabase Vector - Vector Search Toolkit for Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Supabase Vector, pgvector indexing, metadata filters, hybrid search, Windows AI apps
    
    ⬇️ Install on Windows 10/11
    ​
    
      
        
          
          
        
      
    
    ## The user
    
    A backend engineer building retrieval features for a document Q&A product, using Supabase Vector for about two years. Most days involve embedding pipelines, similarity queries against Postgres, and tuning result quality for a small support team.
    
    ## Opening question
    
    > Q: What does a normal day with Supabase Vector actually look like?
    
    Most mornings start with a batch of documents going through the embedding pipeline. The part I touch constantly is the `match_documents` RPC, where the similarity query, metadata filter, and row limit live together. Tuning the match threshold there is usually the first thing I do when answers feel vague.
    
    ## On the workflow
    
    > Q: How do you start a new project with it?
    
    I create the `vector` extension, then define tables with an `embedding vector(1536)` column and a few metadata columns. The SQL editor in Supabase is where I iterate on the schema first. My rule: pick the embedding dimension before writing migration one, because changing it later means re-embedding everything.
    
    > Q: What happens in the middle of a working session?
    
    When recall feels off, I open the SQL editor and run explain analyze on the similarity query. More often than not the fix is an index choice: an HNSW index when latency matters, IVFFlat when the table is large and rebuilds are rare. I also keep a tiny eval set of twenty queries to score changes.
    
    > Q: How do you finish and hand off the work?
    
    Before anything ships, I wrap the query and filter logic in a Postgres function so the app calls one RPC instead of stitching SQL together in code. Then I export the migrations and a seed script. If the index settings are not in the migration, they do not exist as far as the next engineer is concerned.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#16  Andrea-ellis1991/llamaindex
    ⭐ 246 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/Andrea-ellis1991/llamaindex
    📡 来源: 🤖 AI / LLM / RAG | 新建 | LLM agent framework
    🏷️ chatbot, course, gpt-3, langchain, llamaindex, llamaindex-comparison, llamaindex-desktop, llamaindex-observability, llamaindex-pc, llamaindex-portable
    📝 Llamaindex; data framework for LLM applications; document indexing, retrieval pipelines and query engines, agent workflows. Developers building RAG systems.

    README 摘要:
    Llamaindex - RAG Pipeline Framework on Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Llamaindex, RAG framework, document indexing, retrieval pipelines, query engines
    
    Install Guide for Windows 10/11
    
      
        
          
          
        
      
    
    ## The user
    ​
    A backend engineer at a small document analytics shop who has used Llamaindex for about two years. Most of the work is RAG: turning messy internal PDFs and wikis into retrieval pipelines that answer questions with citations.
    ​
    ## Opening question
    
    > Q: What does a typical day with Llamaindex actually look like for you?
    
    Most mornings start in a notebook, poking at a retrieval pipeline on a fresh document set. I'll build an index, run a few test queries through a query engine, and check whether the retrieved chunks actually support the answer. The rest of the day is usually spent tuning chunking and reranking until the citations stop embarrassing me.
    
    ## On the workflow
    
    > Q: How do you start a new project in Llamaindex?
    
    I begin with `SimpleDirectoryReader` on a small sample of the corpus, just ten or twenty files, and get a `VectorStoreIndex` built before touching anything fancy. Seeing real retrieved chunks early tells me more than any amount of reading docs. Only after that do I add persistence so I'm not re-embedding on every run.
    
    > Q: What does the middle of a working session look like?
    
    It's mostly iteration on retrieval quality. I'll swap the retriever, try `SentenceWindowNodeParser` against plain chunking, and compare answers side by side in the same notebook. The query engine abstractions make it cheap to test a sub-question query engine versus a plain vector one without rewriting the pipeline.
    
    > Q: How do you finish and hand something off?
    
    I wrap the pipeline in a small service and keep the index persisted to disk or a vector store, never rebuilt at request time. The `ResponseSynthesizer` gets configured explicitly so the citation format is stable. Then I write down the chunk size, overlap, and top-k values, because the next person will ask.
    
    ## Hot takes

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#17  Gunesmonica86/milvus
    ⭐ 245 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/Gunesmonica86/milvus
    📡 来源: 🤖 AI / LLM / RAG | 新建 | vector database embeddin
    🏷️ agent, anns, chatbot, faiss, image-search, knowledge-base, langchain, milvus, milvus-complete, milvus-desktop
    📝 For ML engineers building vector search, Milvus is the open-source database that stores and indexes embeddings for similarity queries.

    README 摘要:
    Milvus - Open Source Vector Database on Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Milvus, vector search, embedding database, similarity search, RAG backend
    
    ​
    Get It for Windows 10/11
    
      
        
          
          
        
      
    
    ## The user
    ​
    A machine learning engineer who builds retrieval systems for document search and recommendation. They have run Milvus for about two years, mostly as a backend for RAG pipelines and image similarity demos on Windows workstations and a small Linux cluster.
    
    ## Opening question
    
    > Q: What does a typical day with Milvus actually look like for you?
    ​
    Most days start with a quick check on collections and index state, then it is mostly `upsert` calls from a Python script while I iterate on embeddings. I lean on `search` with filtered expressions constantly, because half the work is proving that metadata filters and vector similarity agree with what I expect.
    
    ## On the workflow
    
    > Q: How do you begin a new project in Milvus?
    
    I create the collection with an explicit schema instead of letting it infer anything. I set the dimension, the primary key, and one scalar field for filtering up front, pick `HNSW` for the index, and write a tiny seed script that inserts two hundred known vectors. That seed set is my sanity check for the rest of the project.
    
    > Q: What is in the middle of a working session?
    
    Load the collection, then run `search` and `query` side by side in a notebook. When recall looks off, I compare results with and without the filter expression, and I usually end up tuning `ef` on the search call rather than rebuilding the index. I also watch `num_entities` to confirm a batch actually landed.
    
    > Q: How do you finish or hand off a project?
    
    I dump the collection to a snapshot or export the vectors and IDs to Parquet for the team that owns the downstream model. I document the schema and index type in a short note, and I leave a small `docker compose` file so anyone can bring the service up on Windows and reproduce the queries.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#18  Johngoel2000/ragas
    ⭐ 245 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/Johngoel2000/ragas
    📡 来源: 🤖 AI / LLM / RAG | 新建 | LLM agent framework
    🏷️ agent, docling, evals, evaluation, fastapi, genai, langgraph, rag, ragas, ragas-alternative
    📝 Ragas is an evaluation framework for LLM applications that scores retrieval and generation quality against test datasets.

    README 摘要:
    Ragas - LLM Evaluation Framework on Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Ragas, LLM evaluation, RAG metrics, test datasets, retrieval quality
    
    Download for Windows 10/11
    ​
    
      
        
          
          
        
      
    
    ## The user
    ​
    A machine learning engineer at a small document search company, three years into building retrieval augmented generation pipelines, who has used Ragas for about eighteen months to score retrieval and generation quality before every release.
    
    ## Opening question
    
    > Q: What does a normal day with Ragas look like for you?
    
    Most mornings start with `ragas evaluate` on the last night's regression run. The engineer pulls the per metric breakdown from the results table, checks faithfulness and answer relevancy first, and only then reads context precision if something looks off. It is a fifteen minute ritual that decides whether the day is debugging or shipping.
    
    ## On the workflow
    
    > Q: How do you start a project in Ragas?
    
    > A: It starts with the `EvaluationDataset` object. The engineer builds a JSONL of question, ground truth, and retrieved contexts from a handful of real support tickets, loads it with `SingleTurnSample`, and keeps it under fifty rows. Small honest datasets beat big synthetic ones every time, because a noisy dataset makes every later metric untrustworthy.
    
    > Q: What happens in the middle of a working session?
    
    > A: That is where `evaluate()` and its metric wiring earn their keep. The engineer swaps the generation model, reruns the same dataset, and diffs the scores side by side. Mid session is usually spent on `context_recall` failures, tracing which retrieved chunks were missing and whether the retriever or the prompt is at fault.
    
    > Q: How do you finish and deliver the results?
    
    > A: Sessions end with a CSV export of the score table, usually pinned to the release tag. The engineer attaches the per sample rows to the pull request so reviewers can see which answers regressed. The habit is to link one bad example, not just the average, because averages hide the cases that get escalated.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#19  Hemantdong9179/weaviate
    ⭐ 241 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/Hemantdong9179/weaviate
    📡 来源: 🤖 AI / LLM / RAG | 新建 | vector database embeddin
    🏷️ chromadb, embeddings, grpc, image-search, langchain, qdrant, rag, retrieval-augmented-generation, semantic-search, vector-data-management
    📝 Weaviate is an open-source vector database for semantic and hybrid search. Supports vector embeddings, hybrid BM25 search and self-hosted deployment on Windows.

    README 摘要:
    Weaviate - Open Source Vector Database for Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Weaviate - vector database, semantic search, hybrid search, self-hosted Windows
    
    🧰 Windows Setup Button
    
      
        
          
          
        
      
    
    ​
    ## The user
    
    A backend engineer at a small legal-tech shop, running Weaviate on Windows for two years. The user indexes contract clauses and case summaries for a semantic search product used by a dozen law firms, and maintains the whole stack solo.
    ​
    ## Opening question
    
    > Q: What does a normal day with Weaviate actually look like for you?
    
    Most mornings start with the Weaviate console in the browser, checking collection stats and running a few test queries. The user leans on nearVector and hybrid searches to confirm that merged contract text still returns sensible clause matches. Afternoons go to ingestion, tuning the vectorizer module settings, and reviewing logs.
    
    ## On the workflow
    
    > Q: How do you start a new project in Weaviate?
    
    A fresh Docker container on the Windows machine, then a schema file pushed through the REST API. The user defines collections by hand rather than auto-schema, because explicit property types and vectorizer settings save debugging later. A small seed dataset goes in first to validate the schema before bulk import.
    
    > Q: What happens in the middle of a working session?
    
    The user runs a lot of GraphQL queries against the local instance, especially hybrid searches with alpha adjusted per collection. When a query returns odd neighbors, the batch delete endpoint clears a collection and re-imports. The Weaviate console is open the whole time for quick sanity checks.
    
    > Q: How do you finish or hand off a project?
    
    A snapshot backup via the backup API, then the collection schema and a sample query pack go into the repo. The user exports a few saved hybrid queries as examples for the client team. Before delivery, one last pass over the logs to confirm no import errors slipped through.
    ​

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#20  brooks-fedor61/letta-memgpt
    ⭐ 240 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/brooks-fedor61/letta-memgpt
    📡 来源: 🤖 AI / LLM / RAG | 新建 | LLM agent framework
    🏷️ beginner-letta-memgpt, codex, continual-learning, fastapi, langchain, letta, letta-alternative, letta-memgpt, letta-memgpt-advanced-tutorial, letta-memgpt-basics
    📝 Letta MemGPT is an open-source agent framework for building stateful LLM agents with persistent memory. Supports tiered memory management, self-editing memory blocks and tool calling, with local deployment on Windows.

    README 摘要:
    Letta Memgpt - Stateful Agent Framework on Windows 10/11
    
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    ​
    Letta Memgpt, persistent memory agents, tiered memory management, self-editing memory blocks, local Windows deployment
    
    ⬇️ Download for Windows 10/11
    
      
        
          
          
        
      
    
    ## The user
    
    A backend engineer who builds internal support bots for a logistics company. Two years running Letta Memgpt in production, mostly on Windows laptops for prototyping before pushing agents to shared servers. Agents handle ticket triage and remember customer history across sessions.
    
    ## Opening question
    
    > Q: What does a normal day with Letta Memgpt actually look like for you?
    ​
    Most mornings start in the agent config, checking what the memory blocks picked up overnight. I run the agent locally on Windows against a test ticket queue, watch how it edits its own core memory, then adjust the persona block if it is hoarding the wrong details. The self-editing memory is the feature I lean on every single day.
    
    ## On the workflow
    ​
    > Q: How do you start a new agent project?
    
    I copy a known-good agent file, strip the memory blocks back to just persona and human, and point it at a fresh SQLite or Postgres store. Setting the archival memory backend first matters, because migrating later is annoying. Then a short smoke run with five sample tickets before anything touches real data.
    
    > Q: What do you watch in the middle of a working session?
    
    The memory pressure and the tool call trace. When context usage climbs, I check whether the summarizer is actually moving facts into archival memory or just discarding them. If an agent starts repeating itself, the fix is usually tightening the core memory block limits rather than touching the prompt.
    
    > Q: How do you finish and hand off an agent?
    
    I export the agent configuration and the memory store together, then replay a fixed batch of tickets to confirm the recall is still right. The final check is reading the memory blocks by hand. If those are clean, whoever picks up the agent next has a decent starting point.
    
    ## Hot takes
