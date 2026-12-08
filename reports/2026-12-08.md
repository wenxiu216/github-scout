📊 开源日报 — 2026-12-08
共发现 15 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  prettier/prettier
    ⭐ 52533 stars  |  🍴 5080 forks  |  💻 JavaScript  |  📅 2016-11-29
    🔗 https://github.com/prettier/prettier
    📡 来源: trending-daily
    🏷️ angular, ast, css, flow, formatter, graphql, html, javascript, json, jsx
    📝 Prettier is an opinionated code formatter.

    README 摘要:
    Opinionated Code Formatter
    
      
        JavaScript
        · TypeScript
        · Flow
        · JSX
        · JSON
      
      
      
        CSS
        · SCSS
        · Less
      
      
      
        HTML
        · Vue
        · Angular
      
      
      
        GraphQL
        · Markdown
        · YAML
      
      
      
        
          Your favorite language?
        
      
    
      
        
      
        
      
        

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  ⚠️风险  jackwener/OpenCLI
    ⚠️ 命中风险词: cookie —— 默认归排除区，需人工确认
    ⭐ 32525 stars  |  🍴 3264 forks  |  💻 JavaScript  |  📅 2026-03-14
    🔗 https://github.com/jackwener/OpenCLI
    📡 来源: trending-daily
    🏷️ agent-browser, ai-agent, ai-agents, ai-tools, automation, browser-automation, browser-use, chrome-extension, claude-code, cli
    📝 Make Any Website your CLI & automate your logged-in Chrome for AI agents (Claude Code, Cursor, MCP). 170+ built-in site adapters + general browser primitives.

    README 摘要:
    # OpenCLI
    
    > **Convert any website into a CLI & run Browser Use on your logged-in Chrome.**
    > Turn websites and browser sessions into deterministic interfaces for humans and AI agents.
    > Or run Browser Use against any page — navigate, fill forms, click, extract, automate.
    
      
        
          
        
        Sponsored by NiuProxy — NiuProxy Plus: 100TB $0.20/GB, 10TB $0.25/GB. PAY2: 10% off recharges. Promo: Nov 19–Dec 19, 2026.
      
    
    OpenCLI is a **general-purpose browser automation CLI for AI agents** and an **agent-browser alternative** (Apache-2.0, 170+ built-in site adapters). Navigate, inspect, click, fill forms, extract, and screenshot websites through your logged-in Chrome — zero cookie export and zero built-in LLM token overhead. Install: `npm install -g @jackwener/opencli` · Compare vs browser-use / Playwright MCP / agent-browser · Use Cases · llms.txt · Migration guide.
    
    OpenCLI gives you one surface for three different kinds of automation:
    
    - **Use built-in adapters** for sites like Bilibili, Zhihu, Xiaohongshu, Reddit, HackerNews, Twitter/X, and many more.
    - **Let AI Agents operate any website** — install the `opencli-browser` skill in your AI agent (Claude Code, Cursor, etc.), and it can navigate, click, type/fill, extract, and inspect any page through your logged-in browser via `opencli browser` primitives.
    - **Write new adapters** end-to-end with `opencli browser` + the `opencli-adapter-author` skill, which guides from first recon through field decoding, code, and `opencli adapter test`.
    
    ## Agent command contract
    
    Commands default to JSON: `{ "ok": true, "data": ... }`; failures return
    `{ "ok": false, "error": { "code": "...", "message": "...", "hint": "..." } }`
    on stdout with a nonzero exit code. Logs use stderr. Explicit human formats,
    help, version and completion retain their own formats; browser follow modes use JSON Lines.
    
    ```sh
    opencli list --site github
    opencli browser open https://example.com --session research
    opencli browser network --static --session research
    opencli browser chrome describe
    opencli adapter check github/search
    ```
    
    `list` returns compact, paginated capabilities (`commands`, `total`, `nextOffset`);
    read arguments with ` --help -f json`. Page scope is `--session`, native
    Chrome calls need no session. Adapter authoring is grouped under `adapter init|check|test`.
    `state --diagnostics` and `network --static` replace `analyze` and `discover`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  helm/helm
    ⭐ 30646 stars  |  🍴 7969 forks  |  💻 Go  |  📅 2015-10-06
    🔗 https://github.com/helm/helm
    📡 来源: trending-daily
    🏷️ chart, charts, cncf, helm, kubernetes
    📝 The Kubernetes Package Manager

    README 摘要:
    # Helm
    
    Helm is a tool for managing Charts. Charts are packages of pre-configured Kubernetes resources.
    
    Use Helm to:
    
    - Find and use popular software packaged as Helm Charts to run in Kubernetes
    - Share your own applications as Helm Charts
    - Create reproducible builds of your Kubernetes applications
    - Intelligently manage your Kubernetes manifest files
    - Manage releases of Helm packages
    
    ## Helm in a Handbasket
    
    Helm is a tool that streamlines installing and managing Kubernetes applications.
    Think of it like apt/yum/homebrew for Kubernetes.
    
    - Helm renders your templates and communicates with the Kubernetes API
    - Helm runs on your laptop, CI/CD, or wherever you want it to run.
    - Charts are Helm packages that contain at least two things:
      - A description of the package (`Chart.yaml`)
      - One or more templates, which contain Kubernetes manifest files
    - Charts can be stored on disk, or fetched from remote chart repositories
      (like Debian or RedHat packages)
    
    ## Helm Development and Stable Versions
    
    Helm v4 is the current stable release, developed on the `main` branch.
    Helm v3 is in support mode on the `dev-v3` branch: bug fixes until July 8th 2026, security fixes until November 11th 2026.
    
    ## Install
    
    Binary downloads of the Helm client can be found on the Releases page.
    
    Unpack the `helm` binary and add it to your PATH and you are good to go!
    
    If you want to use a package manager:
    
    - Homebrew users can use `brew install helm`.
    - Chocolatey users can use `choco install kubernetes-helm`.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  goharbor/harbor
    ⭐ 29889 stars  |  🍴 5468 forks  |  💻 Go  |  📅 2016-01-28
    🔗 https://github.com/goharbor/harbor
    📡 来源: trending-daily
    🏷️ cloud-native, cncf, cncf-project, container, container-management, container-registry, containers, docker, hacktoberfest, helm
    📝 Harbor is a CNCF graduated open-source container registry to manage container images and other OCI artifacts securely with policies, role-based access control, vulnerability scans and signing.

    README 摘要:
    # Harbor
    
    |Community Meeting|
    |------------------|
    |The Harbor Project holds bi-weekly community calls in two different timezones. To join the community calls or to watch previous meeting notes and recordings, please visit the meeting schedule.|
    
    **Note**: The `main` branch may be in an *unstable or even broken state* during development.
    Please use releases instead of the `main` branch in order to get a stable set of binaries.
    
    Harbor is an open source trusted cloud native registry project that stores, signs, and scans content. Harbor extends the open source Docker Distribution by adding the functionalities usually required by users such as security, identity and management. Having a registry closer to the build and run environment can improve the image transfer efficiency. Harbor supports replication of images between registries, and also offers advanced security features such as user management, access control and activity auditing.
    
    Harbor is hosted by the Cloud Native Computing Foundation (CNCF). If you are an organization that wants to help shape the evolution of cloud native technologies, consider joining the CNCF. For details about who is involved and how Harbor plays a role, read the CNCF
    announcement.
    
    ## Features
    
    * **Cloud native registry**: With support for both container images and Helm charts, Harbor serves as registry for cloud native environments like container runtimes and orchestration platforms.
    * **Role based access control**: Users access different repositories through 'projects' and a user can have different permission for images or Helm charts under a project.
    * **Policy based replication**: Images and charts can be replicated (synchronized) between multiple registry instances based on policies with using filters (repository, tag and label). Harbor automatically retries a replication if it encounters any errors. This can be used to assist loadbalancing, achieve high availability, and facilitate multi-datacenter deployments in hybrid and multi-cloud scenarios.
    * **Vulnerability Scanning**: Harbor scans images regularly for vulnerabilities and has policy checks to prevent vulnerable images from being deployed.
    * **LDAP/AD support**: Harbor integrates with existing enterprise LDAP/AD for user authentication and management, and supports importing LDAP groups into Harbor that can then be given permissions to specific projects.
    * **OIDC support**: Harbor leverages OpenID Connect (OIDC) to verify the identity of users authenticated by an ex

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  grafana/loki
    ⭐ 29414 stars  |  🍴 4246 forks  |  💻 Go  |  📅 2018-04-16
    🔗 https://github.com/grafana/loki
    📡 来源: trending-daily
    🏷️ cloudnative, grafana, hacktoberfest, logging, loki, prometheus
    📝 Like Prometheus, but for logs.

    README 摘要:
    # Loki: like Prometheus, but for logs.
    
    Loki is a horizontally-scalable, highly-available, multi-tenant log aggregation system inspired by Prometheus.
    It is designed to be very cost effective and easy to operate.
    It does not index the contents of the logs, but rather a set of labels for each log stream.
    
    Compared to other log aggregation systems, Loki:
    
    - does not do full text indexing on logs. By storing compressed, unstructured logs and only indexing metadata, Loki is simpler to operate and cheaper to run.
    - indexes and groups log streams using the same labels you’re already using with Prometheus, enabling you to seamlessly switch between metrics and logs using the same labels that you’re already using with Prometheus.
    - is an especially good fit for storing Kubernetes Pod logs. Metadata such as Pod labels is automatically scraped and indexed.
    - has native support in Grafana (needs Grafana v6.0).
    
    A Loki-based logging stack consists of 3 components:
    
    - Alloy is agent, responsible for gathering logs and sending them to Loki.
    - Loki is the main service, responsible for storing logs and processing queries.
    - Grafana for querying and displaying the logs.
    
    **Note that Alloy replaced Promtail in the stack, because Promtail is considered to be feature complete, and future development for logs collection will be in Grafana Alloy.**
    
    Loki is like Prometheus, but for logs: we prefer a multidimensional label-based approach to indexing, and want a single-binary, easy to operate system with no dependencies.
    Loki differs from Prometheus by focusing on logs instead of metrics, and delivering logs via push, instead of pull.
    
    ## Getting started
    
    * Installing Loki
    * Installing Alloy
    * Getting Started
    
    ### ⚠️ Helm Chart Migration
    Effective March 16, 2026, the Grafana Loki Helm chart will be forked to a new repository grafana-community/helm-charts.  The chart in the Loki repository will continue to be maintained for GEL users only.  See #20705 for details.
    
    ## Upgrading
    
    * Upgrading Loki
    
    ## Documentation
    
    * Latest release

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  rancher/rancher
    ⭐ 26133 stars  |  🍴 3254 forks  |  💻 Go  |  📅 2014-11-07
    🔗 https://github.com/rancher/rancher
    📡 来源: trending-daily
    🏷️ cattle, containers, docker, kubernetes, orchestration, rancher
    📝 Complete container management platform

    README 摘要:
    # Rancher
    
    Rancher is an open source container management platform built for organizations that deploy containers in production. Rancher makes it easy to run Kubernetes everywhere, meet IT requirements, and empower DevOps teams.
    
      
    
    ## Stable Release
    
    * v2.16.0 - `rancher/rancher:v2.16.0` / `rancher/rancher:stable` - Read the full release notes.
      
    To get automated notifications of our latest release, you can watch the announcements category in our forums, or subscribe to the RSS feed `https://forums.suse.com/c/announcements/12.rss`.
    
    ## Quick Start
    
        sudo docker run -d --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher
    
    Open your browser to https://localhost
    
    ## Installation
    
    See Installing/Upgrading Rancher for all installation options.
    
    ### Minimum Requirements
    
    * Operating Systems
      * Please see Support Matrix for specific OS versions for each Rancher version. Note that the link will default to the support matrix for the latest version of Rancher. Use the left navigation menu to select a different Rancher version. 
    * Hardware & Software
      * Please see Installation Requirements for hardware and software requirements.
    
    ### Using Rancher
    
    To learn more about using Rancher, please refer to our Rancher Documentation.
    
    ## Source Code
    
    This repo is a meta-repo used for packaging and contains the majority of Rancher codebase. For other Rancher projects and modules, see go.mod for the full list.
    
    Rancher also includes other open source libraries and projects, see go.mod for the full list.
    
    ## Build configuration

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  wrong-nebula/sculta
    ⭐ 13380 stars  |  🍴 1083 forks  |  💻 Rust  |  📅 2026-12-02
    🔗 https://github.com/wrong-nebula/sculta
    📡 来源: 🚀 两周800+星
    🏷️ 3d, 3mf, ai-agents, cad, gltf, mcp, rust, step
    📝 A 1.2 MB pure-Rust rewrite of headless Blender built for AI agents — 3D B-rep modeling engine, CLI, and MCP server

    README 摘要:
    # Sculta
    
    **A ~1.7 MB native / ~0.8 MB WASM pure-Rust headless 3D polyhedral modeling engine built for AI agents — CLI, WASM, and MCP server.**
    
      
    
    Sculta replaces headless Blender's 3D mesh modeling, boolean, and studio-preview workflow for AI agents with a single pure-Rust binary—trading the 953 MB desktop stack and brittle `bpy` scripting for a compact declarative pipe language (`Sculta-Pipe`), semantic edge/face selectors, strict-by-default manifold CSG booleans, transactional snapshots, and a built-in zero-GPU studio renderer.
    
    | Metric | Stock Headless Blender 5.3 (`bpy`) | **Sculta** | Improvement |
    |---|---:|---:|---:|
    | **Cold-Start Eval + GLB Export** | 1,306.8 ms | **15.3 ms** 8-model suite (`3.9 ms` batch flange) | **~77×–89× faster** |
    | **Completion Tokens (12-model avg)** | 294,661 total | **84,551 total** | **3.49× fewer** (up to **15.5×**) |
    | **Pass Rate (12 models / 9 labs)** | 79.1% (`bpy`) | **95.5% – 100%** | **+16.4 pp** |
    | **Binary / Install Footprint** | 953 MB | **~1.7–1.8 MB** native (**~0.8–0.99 MB** WASM) | **~530× smaller** |
    | **Peak Memory RSS** | 223 MB | **~6–14 MB** (`6.1 MB` macOS / `13.5 MB` Linux) | **~16×–36× less RAM** |
    | **MCP Tool Schema Budget** | — | **900 `o200k` tokens** (4 tools, Native = WASM) | Fused 1-turn `eval+out[]` |
    
    ---
    
    ## Features
    
    - **Declarative `Sculta-Pipe` Language:** Chain primitives and ops cleanly (`box | bevel | shell | cut`) with semantic selectors (`vertical`, `top_rim`, `bottom_rim`, `outer_rim`, `top`, `sides`)—zero fragile integer vertex indices.
    - **Fast, Watertight Pure-Rust Kernel:** Double-precision polyhedral mesh kernel (watertight manifold polygons/triangles), BVH-localized booleans with automatic batch chunking & fallback for multi-hole patterns, Link-Condition coplanar mesh simplification, ring-preserving bevels, shell/solidify, crease-aware Catmull-Clark subsurf, `pipe`, `loft` (`segs` 8..128), helical `thread`, `sweep`, `text3d`, and `pattern_linear`/`pattern_radial`.
    - **Spatial Constraints, Feature Queries & Deterministic Craftsmanship Lint:** Relational placement (`| on(base)`, `| align(axis, min|center|max, val)`), BVH-accelerated 3D `clearance(a, b)`, 2D `section(part, z)` loop/area queries, deterministic `features(part)` geometric fact extraction (planes, bores/bosses, symmetry, `min`/`p01`/`med` wall thickness — cached lazily per part and available via `sculta inspect ` or MCP `inspect(part=...)`), Euler genus (`g`) diagnostics, and `sculta lint` / `--critique` / M

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  fluxcd/flux2
    ⭐ 8600 stars  |  🍴 843 forks  |  💻 Go  |  📅 2020-04-24
    🔗 https://github.com/fluxcd/flux2
    📡 来源: trending-daily
    🏷️ continuous-delivery, gitops, gitops-toolkit, helm, kubernetes, kustomize
    📝 Open and extensible continuous delivery solution for Kubernetes. Powered by GitOps Toolkit.

    README 摘要:
    # Flux version 2
    
    Flux is a tool for keeping Kubernetes clusters in sync with sources of
    configuration (like Git repositories and OCI artifacts),
    and automating updates to configuration when there is new code to deploy.
    
    Flux version 2 ("v2") is built from the ground up to use Kubernetes'
    API extension system, and to integrate with Prometheus and other core
    components of the Kubernetes ecosystem. In version 2, Flux supports
    multi-tenancy and support for syncing an arbitrary number of Git
    repositories, among other long-requested features.
    
    Flux v2 is constructed with the GitOps Toolkit, a
    set of composable APIs and specialized tools for building Continuous
    Delivery on top of Kubernetes.
    
    Flux is a Cloud Native Computing Foundation (CNCF) graduated project, used in
    production by various organisations and cloud providers.
    
    ## Quickstart and documentation
    
    To get started check out this guide
    on how to bootstrap Flux on Kubernetes and deploy a sample application in a GitOps manner.
    
    For more comprehensive documentation, see the following guides:
    - Ways of structuring your repositories
    - Manage Helm Releases
    - Automate image updates to Git  
    - Manage Kubernetes secrets with Flux and SOPS  
    
    If you need help, please refer to our **Support page**.
    
    ## GitOps Toolkit
    
    The GitOps Toolkit is the set of APIs and controllers that make up the
    runtime for Flux v2. The APIs comprise Kubernetes custom resources,
    which can be created and updated by a cluster user, or by other
    automation tooling.
    
    You can use the toolkit to extend Flux, or to build your own systems

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  ⚠️风险  MiniMax-AI/MFlashKV
    ⚠️ 命中风险词: bypass —— 默认归排除区，需人工确认
    ⭐ 2112 stars  |  🍴 173 forks  |  💻 C++  |  📅 2026-12-05
    🔗 https://github.com/MiniMax-AI/MFlashKV
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    # MFlashKV
    
    Read the paper (PDF)
    
    MFlashKV lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD. Each IoLink owns one NVMe I/O queue pair. Applications group requests by link and enqueue two stages on a native stream. The accelerator issues the first wave during submit and drains the batch during finish. The Linux target owns the controller and exports its queues, data slots and doorbells.
    
    | Initiator | Data path | Public headers |
    |---|---|---|
    | NVIDIA CUDA | A GPU warp drives a RoCEv2 RC queue pair through DOCA GPUNetIO. | Batch descriptors, CUDA API |
    | Ascend 950 AIV | An AIV drives a dedicated UDMA queue to segments exported by a local CPU URMA endpoint. | Batch descriptors, Ascend API |
    
    The application owns payload memory and chooses the link for each request. Both backends accept the same descriptor array, device-side request counts and per-request status layout. Shared descriptors live in `mflashkv`. The `mflashkv::cuda` and `mflashkv::ascend` APIs supply connection setup and kernel launch on their native streams. API and ownership · Transport design
    
    ## SSD access while the target module is active
    
    The `mflashkv_target.ko` kernel module runs on the SSD host. It takes exclusive control of the selected NVMe controller, creates I/O queues for the initiator and exposes its control interface at `/dev/mflashkv_target`. Before takeover, unmount filesystems, disable swap on the controller and stop I/O to all its namespaces. Once the native `nvme` driver is unbound, Linux loses block-device access to those namespaces and their filesystems.
    
    **Taking over the controller preserves the data on the SSD.** Module startup and shutdown reinitialize the controller and its in-memory queues without formatting or erasing the media. After a read-only session, stop the target, unload the module and rebind the native driver. Linux can then rediscover the original partitions and mount any previously intact filesystems.
    
    **A write overwrites the selected block.** The `write` example bypasses the filesystem and counts 4 KiB blocks from the start of namespace 1. A block can hold file contents, a partition table or filesystem metadata. Overwriting metadata can make the entire filesystem unmountable. Rebinding the driver cannot undo a write. Run the write example on a dedicated offline SSD whose contents you can overwrite. Target configuration
    
    ## Build
    
    Run `make` to list the available targets. Each initiator target builds its library and both block I/O exa

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  datawhalechina/how-agentic
    ⭐ 1100 stars  |  🍴 105 forks  |  💻 Python  |  📅 2026-12-04
    🔗 https://github.com/datawhalechina/how-agentic
    📡 来源: 🚀 5天300+星
    📝 📚 《从零开始设计智能体》

    README 摘要:
    How-Agentic
      🐋 《从零开始设计智能体》
      从基本概念到系统构建，从上下文组织到环境交互，理解并设计能够行动的智能体
      
      
      
      
      
    
    ## 🎯 项目介绍
    
    > 很多小伙伴在看完 Datawhale 开源项目：Hello-Agents 从零开始构建智能体 后，感觉意犹未尽，想要深入了解智能体为什么能够行动，以及有哪些值得继续探索的研究方向。How-Agentic 希望帮助大家对智能体的理解更进一步。
    
    &emsp;&emsp;2025 年被称为“Agent 元年”，而 2026 年已经迸发出许多与智能体相关的应用。此前，Hello-Agents 系统梳理了 2025 年的智能体核心知识，2026 年 5 月发布的 Agent Learning Hub 则整理了一份精炼的学习路线与开源项目索引。顺着这条脉络，我们希望在 How-Agentic 中把 2026 年的新知识点与代表性应用继续补齐并讲解清楚。
    
    &emsp;&emsp;与此同时，借助 AI 工具学习已经是最便捷、高效的途径。既然如此，现在再写一本教程的意义在哪里？我更愿意把 How-Agentic：《从零开始设计智能体》 称为一本学习手册。它期望以简洁的语言梳理智能体相关知识点，保持较强的可操作性，并在下篇拆解几个当下热门的智能体应用的制作方法与核心知识点。学习过程中，我们也强烈建议大家配合 AI 工具边学边做。
    
    ## 📚 快速开始
    
    > **项目维护者**：陈思州（Datawhale 成员 · GitHub · 小红书）
    
      📖 阅读方式：在线阅读 · 本地阅读 &nbsp;｜&nbsp; 💬 学习交流群：点击查看群二维码
    
    ## 📖 内容导航
    
    上篇建立共同基础，下篇提供独立的专题路线。上篇系统讲解与智能体有关的基础知识，并配套可动手操作的小实验，帮助读者在实践中理解系统设计与取舍。下篇围绕智能体记忆、多智能体协作、自进化智能体、Agentic RL、具身智能体与 Agent Infra 六个专题展开，结合完整主题项目与分阶段拆解实验，帮助读者在建立整体认识的基础上，按兴趣独立切入并深入实践。
    
    上篇：智能体基础
    
    前四章建议按顺序阅读，在同一个旅行助手代码上逐步增加工具组织、上下文管理、知识检索与记忆能力。
    
    | 章节 | 核心内容 | 配套实践 |
    | --- | --- | --- |
    | 第⁠ ⁠1⁠ ⁠章⁠ ⁠认⁠识⁠智⁠能⁠体 | 拆解模型、工具与反馈如何组成持续运行的 Agent Loop，并从零实现旅行助手。 | 旅⁠行⁠助⁠手⁠起⁠步 |
    | 第⁠ ⁠2⁠ ⁠章⁠ ⁠工⁠具⁠与⁠执⁠行 | 设计 Agent Harness 与容错恢复，完成本地工具、MCP 与 Skills 等基建接入并按需加载 | 工⁠具⁠与⁠插⁠件 |
    | 第⁠ ⁠3⁠ ⁠章⁠ ⁠理⁠解⁠上⁠下⁠文 | 实现多轮任务状态、输入预算与压缩回读等上下文管理，并剖析 KV 与前缀缓存复用机制 | 上⁠下⁠文⁠管⁠理 |
    | 第⁠ ⁠4⁠ ⁠章⁠ ⁠知⁠识⁠与⁠记⁠忆 | 结合 RAG 混合检索重排与跨会话偏好 Memory，兼顾依据溯源与偏好更新，让回答有据可查 | 检⁠索⁠与⁠记⁠忆 |
    
    下篇：专题设计与实践
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#11  sai2fast/zword
    ⭐ 804 stars  |  🍴 87 forks  |  💻 Rust  |  📅 2026-12-07
    🔗 https://github.com/sai2fast/zword
    📡 来源: 🚀 5天300+星
    📝 The reverse engineering engine built for AI agents. Decompile whole binaries in seconds; every answer is backed by the original bytes.

    README 摘要:
    The reverse engineering engine built for AI agents.
      Decompile whole binaries in seconds. Every answer is backed by the original bytes.
    
      
      
      
      
    
      Quick start ·
      Agents ·
      Terminal ·
      Formats ·
      Benchmarks ·
      Docs
    
    ---
    
    Zword reads executables, libraries, firmware and app packages. It finds their functions, follows every reference and decompiles machine code to clean, typed C. Point your agent at a binary and ask what it does. You get the function, its callers, its pseudocode and the evidence behind each answer, all in one call.
    
    It ships as two binaries with no runtime to install: `zword` for the terminal and scripts, and `zword-mcp`, an MCP server that many agents can share at once.
    
    ## Why Zword
    
    **⚡ Whole-binary speed.** Zword decompiles every function in a 12,000-function binary in under 7 seconds. Across five real-world binaries it turned 34,063 functions into pseudocode in 18 seconds, and not one failed.
    
    **🧠 Built for agents from day one.** MCP is native here, not bolted on. Agents get one-call tools for find, decompile, callers, strings and diffs. Answers are compact and come back in pages, so even huge functions fit a model's context. Many agents can share one server, and an interrupted sweep picks up where it stopped.
    
    **🔍 Answers you can trust.** Every answer says what was read directly from the file and what was inferred. Each function carries an explicit `complete` or `partial` status, and pseudocode cites the original instructions. On every gate run, more than 300 decompiled functions are recompiled and executed against the original binaries.
    
    **📖 Pseudocode people actually read.** Measured function by function against Ghidra 12.2, Zword's output wins **53 to 33**, with 18 ties. It has 35% fewer `goto`s, 78% fewer unknown values and no `DAT_` placeholder names. It names imports, strings and globals, prints recovered struct definitions, and infers `void` returns.
    
    **📦 Goes where the code lives.** Zword works inside IPSWs, kernelcaches, dyld shared caches, APKs, IPAs, disk images and console packages. It keeps each piece's original coordinates, so every answer points back to the exact bytes.
    
    **🦀 One Rust binary.** No JVM, no Python and no project setup. Run it on Linux, macOS or Windows, on a laptop, in CI or in a container.
    
    ## Benchmarks
    
      
    
    The task was to analyse each binary and decompile every function in it. Across eight real binaries, Zword finished all of them in **61 seconds**. Ghidra 12.2, in its fastest headless

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#12  BilibiliSponsorBlock/plugin
    ⭐ 719 stars  |  🍴 47 forks  |  💻 TypeScript  |  📅 2026-12-05
    🔗 https://github.com/BilibiliSponsorBlock/plugin
    📡 来源: 🚀 5天300+星
    📝 小电视空降助手（Re 复活版？）

    README 摘要:
    Logo based on @munadikieh
    
    小电视空降助手
    
      
      
    
    受够了视频中无处不在的赞助广告了吗？受够了看了一半才发现的软广视频了吗？小电视空降助手是一款帮你精准空降到广告之后的浏览器插件。插件自动获取并跳过广告片段，让你的视频体验毫无中断！
    
    除了广告之外，插件还支持跳过其他类别的片段，例如开场结尾的动画、一键三连提示，或者直接空降到视频封面的位置。插件中所有的标注片段都来自网友标注，您也可以提交自己的片段来为空降指挥部添砖加瓦。
    
    本插件移植自插件SponsorBlock，保留了大部分的 UI 和使用方法，加入了一些小电视特色的功能。
    
    ### 维护频道
    
    #  安装
    
    - Edge 用户 >> 
    - Chrome、Edge 及其他 Chromium 浏览器需要 102 或更新的内核版本。
    - Chrome、其他 Chromium 浏览器和需要侧载安装的用户，可以从 GitHub Release 页面获取未打包的插件。
    
        1. 根据您浏览器的类型下载适合的版本，Chrome、Edge、360 和基于 Chromium 的国产浏览器下载 `ChromeExtension.zip` / `EdgeExtension.zip`；火狐浏览器下载 `FirefoxExtension.zip`。并解压缩。
    
        1. 打开浏览器的插件管理页面，启用“开发者模式”，点击`加载已解压的扩展程序`，选择刚刚下载解压的插件文件夹，就可以完成安装。
    
    ## macOS Safari 安装（开发测试包或源码构建）
    
    ### GitHub Actions 测试应用
    
    新版本发布时，Release 工作流会从该版本 tag 自动构建并上传 `Safari-macOS-universal.zip`，
    解压后可获得包含扩展的 macOS 应用。原有 `SafariExtension.zip` 仍保留，它仅包含网页扩展资源，不是 macOS 应用。
    下面的签名限制和启用步骤同时适用于 Release 和 Actions 中的测试应用。
    
    仓库的 **Actions → Safari macOS** 工作流支持手动选择分支进行构建验证，也会由 tag 发布工作流调用。手动构建只上传 Actions 产物，不创建或更新 Release。
    运行成功后，登录 GitHub，在该次运行的 Artifacts 中下载 `Safari-macOS-universal`，
    解压其中的 `Safari-macOS-universal.zip` 即可得到包含扩展的 `.app`，同时支持 Intel 和 Apple Silicon。
    
    这是采用 ad-hoc 签名、未经 Apple 公证的开发测试包，不是 App Store 安装包。
    macOS 可能阻止打开；仅在确认来源可信后按系统提示允许打开。
    测试时还需要在 Safari 开发设置中启用“允许未签名的扩展”，然后在“设置 → 扩展”中启用扩展并授予网站权限。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#13  awelist/awesome-prompt-engineering
    ⭐ 256 stars  |  🍴 53 forks  |  💻 Python  |  📅 2025-06-28
    🔗 https://github.com/awelist/awesome-prompt-engineering
    📡 来源: 🤖 AI / LLM / RAG | 活跃 | prompt engineering tool
    🏷️ ai, awesome, awesome-list, awesome-lists, prompt-engineering
    📝 A curated list of resources, tools, papers, and platforms for prompt engineering in large language models (LLMs) and generative AI.

    README 摘要:
    # Awesome Prompt Engineering 
    
     
     
     
     
     
     
    
    > A curated list of resources, tools, papers, and platforms for prompt engineering in large language models (LLMs) and generative AI.
    
    Prompt engineering is the craft of designing effective prompts to instruct and guide AI models to perform specific tasks accurately, creatively, and reliably.
    
    ## Contents
    
    - Guides & Introductions
    - Courses & Tutorials
    - Prompt Libraries
    - Prompt Engineering Tools
    - Research & Papers
    - Communities & Blogs
    - Applications & Use Cases
    - Related Awesome Lists
    
    ## Guides & Introductions
    
    - **OpenAI – Prompt Engineering Guide** – Best practices from OpenAI on writing effective prompts for GPT models.
    - **Prompt Engineering Guide** – Comprehensive GitHub resource with examples and tips.
    - **DeepLearning.AI’s Prompt Engineering Guide** – Short course by Andrew Ng and OpenAI.
    - **Anthropic Prompting Guide** – Guidelines for crafting prompts with Claude models.
    
    ## Courses & Tutorials
    
    - **Learn Prompting** – Open-source and beginner-friendly prompt engineering course.
    - **LangChain Prompt Templates** – How to design reusable prompt templates in LangChain.
    - **FreeCodeCamp – Prompt Engineering Tutorial** – Hands-on tutorial with examples.
    - **Prompt Engineering Techniques** – 22 prompt engineering techniques with hands-on Jupyter Notebook tutorials, from fundamentals to advanced LLM strategies.
    
    ## Prompt Libraries
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#14  Leon-Ning-san/HomuraReader
    ⭐ 191 stars  |  🍴 12 forks  |  💻 TypeScript  |  📅 2026-10-21
    🔗 https://github.com/Leon-Ning-san/HomuraReader
    📡 来源: 📖 阅读/内容平台 | 活跃 | epub reader open source
    🏷️ acg, acgn, android, android-app, cbz-reader, comics-reader, epub, epub-reader, homura, library-management
    📝 An open-source local-first comic and novel reader for Windows, Linux, macOS, and Android. Supports EPUB / KEPUB, PDF, MOBI, AZW3 / KF8, CHM, CBZ / ZIP, TXT, and Markdown.

    README 摘要:
    HOMURA
      本地漫画与轻小说阅读器
      
        简体中文 ·
        English ·
        日本語
      
      
        
          
        
        
          
        
        
          
        
      
      
        
          STAR 喵 STAR 喵！！！🐱🐱🐱
        
      
      
        Stories are found things, like fossils in the ground.
        故事是埋在地下的宝藏，静待有心人拾起。
        — Stephen William Hawking
      
      
    
    > 本鱼把书留在你的本地书架；阅读进度要不要跨设备，听你的。🐋
    
    ## 关于项目
    
    HOMURA 是一个**本地优先**的阅读器：漫画、轻小说、PDF、CHM 文档和图集导入后即可阅读，解析、分页与渲染全部在本机完成，书籍内容不会上传。桌面端使用 Tauri 2 打包，同一套前端也提供 Android 构建。
    
    - 当前版本：**2.3.9**
    - 技术栈：Vue 3 + Pinia + Vite 6 + Tauri 2 + TypeScript
    - 仓库：Leon-Ning-san/HomuraReader
    - 下载：GitHub Releases

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#15  dongtl/canvasweave
    ⭐ 50 stars  |  🍴 2 forks  |  💻 TypeScript  |  📅 2026-12-04
    🔗 https://github.com/dongtl/canvasweave
    📡 来源: 🤖 AI / LLM / RAG | 新建 | AI image generation
    📝 CanvasWeave（画织）｜AI 对话与可编辑画布，支持文档导入、生图、修改、合成、排版和导出，提供版本管理、来源追溯、本地部署及中英双语。AI chat and canvas for image generation, editing, composition, layout and export, with document imports, version history, source tracking, local deployment and English/Chinese UI.

    README 摘要:
    对话驱动的 AI 图片创作与可视化工作台
      本地存储 · 素材理解 · 图片生成与修改 · 版本与来源 · 可接续的创作流程
    
      中文 · English · 快速启动 · 操作入门 · 商业授权
    
    > **个人非商业自用、学习与交流免费；商业用途须事先取得书面授权。** 详见 LICENSE。本项目是非商业许可的源码公开项目，不是允许自由商用的 MIT/Apache 开源项目。目前仍在开发迭代中。
    
    ## 中英文使用
    
    界面支持简体中文和 English。首次打开按浏览器语言选择，之后可在页面顶部手动切换并记住选择。界面、画布操作和任务状态会即时更新；后续助手请求以所选语言为默认，也可在对话中明确要求其他语言。已有对话、项目名、素材和用户编辑的提示词保持原文，切换不会重置画布、草稿或正在执行的任务。公开版默认资源和英文操作指南、英文配置说明、英文 Agent 指南均已提供。
    
    ## 它能帮你做什么
    
    你可以从一句描述开始，也可以上传 PPTX、DOCX、PDF 或图片，和助手讨论要做什么，再把结果放进画布中继续处理。
    
    CanvasWeave 将对话、图片、处理步骤和历史版本放在同一个项目里。想改一处时，可以直接选中那张图；想自己搭建时，可以在节点后添加下一步。界面当前使用 **AI Media** 作为工作台标识。
    
    *当前应用的真实界面。截图采用项目自制的「山海来信」演示素材，生图与改图响应来自本机测试替身，用于说明交互流程，不代表模型生成效果；未使用客户材料。*
    
    | 你想做的事 | 可以怎样操作 |
    | --- | --- |
    | 描述一个画面，或参考已有图片创作 | 对话说明要求，或添加「生成图片」 |
    | 用资料制作配图 | 上传文档，读取相关文字和图片，再指定要引用的材料 |
    | 只调整一张图 | 选图 →「AI 修改」→ 对比版本 → 选用 |
    | 换成自己上传的图 | 选图 →「替换图片」，直接使用原文件 |
    | 组合几张图 | 多选后选择「多图融合」或本地「拼成一张」 |
    | 加标题与说明 | 使用本地「添加文字与排版」 |
    | 看清结果依据 | 「查看来源」查看可核实的实际输入和执行提示词 |
    | 自己接续流程 | 节点底部「在后面添加一步」，自动绑定输入并连线 |
    | 换图后更新关联作品 | 「更新后续结果」，检查并选择更新范围 |
    | 整理与交付 | 「一键整理」排开卡片，导出文件或 ZIP |
    | 选择或切换模型 | 左侧栏底部或右上角「…」→「模型设置」，按用途选择并保存，新任务生效 |
    
    ## 先学会这三个操作
    
    ### 1. 说清目标，也可以先放入素材
    
    新建项目，上传资料或直接输入需求。例如：
    
    > 参考我上传的图片，先做两个不同方向。我选定后，再调整其中一张并加上标题。保留原图和旧版本。
