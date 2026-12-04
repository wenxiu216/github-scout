📊 开源日报 — 2026-12-04
共发现 8 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  ⚠️风险  jiwoochris/artex-global
    ⚠️ 命中风险词: exploit —— 默认归排除区，需人工确认
    ⭐ 5822 stars  |  🍴 4324 forks  |  💻 Go  |  📅 2026-10-03
    🔗 https://github.com/jiwoochris/artex-global
    📡 来源: trending-weekly
    🏷️ ai-agent, autonomous-agents, blue-team, cybersecurity, detection-engineering, i18n, korean, llm, penetration-testing, security
    📝 Global edition of ARTEX — an LLM multi-agent autonomous penetration-testing framework. English default, switchable to Korean/Chinese/Spanish/Japanese. For authorized, defensive and detection use only. (upstream: Autumn-27/ARTEX, AGPL-3.0)

    README 摘要:
    # ARTEX — Global Edition
    
    **An autonomous penetration-testing system driven by LLM multi-agents** (Go backend + Next.js frontend)
    
    The UI and generated output default to English, and **can be switched to Korean, Chinese, Spanish or Japanese in Settings (System → Settings → Display language).** Changing the language also changes the language of agent-generated reports, summaries and chat replies.
    
    English · 한국어 · 中文 · Español · 日本語
    
       
    
    ---
    
    > ## 🚨 Security & misuse warning — read this first
    >
    > **This repository is published for use only within authorized environments, and only to build defensive and detection capabilities.**
    >
    > ARTEX is an autonomous offensive tool powerful enough to carry an attack from reconnaissance through intrusion to data exfiltration with little human involvement, so the harm from misuse is correspondingly large. In October 2026, several Korean news outlets reported that investigators had found indications the upstream ARTEX was used in personal-data breaches targeting Korean financial institutions; the related investigation is ongoing. This global edition is not published to help attackers. Its purpose is to help defenders understand how such autonomous AI attacks work and build the capability to detect and block them.
    >
    > - **Unauthorized use is a crime in itself.** Do not run any scanning, probing, or exploitation against systems you do not own or for which you lack explicit written authorization. In the Republic of Korea, unauthorized intrusion into an information and communications network violates the Network Act, and the Personal Information Protection Act also applies where personal data is involved.
    > - **Do not target live services or other parties' assets.** Verify only in learning, research, and locally isolated environments you own (deliberately vulnerable targets such as OWASP Juice Shop or DVWA).
    > - **Read it from a defender's point of view.** This repository also compiles defensive and detection material, such as detection signatures and hardening checklists, for autonomous AI attacks. → **Defense & Detection Guide** (also in Korean)
    >
    > If you do not agree to this warning and to the usage restrictions and disclaimer below, do not download or use this repository.
    
    ---
    
    > **This repository is a localized edition of the Chinese open-source project Autumn-27/ARTEX (AGPL-3.0 · upstream repository currently unreachable, checked 2026-10), adapted so that users and teams worldwide can adopt it as-is.** To preserve the

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  wrong-nebula/forma
    ⭐ 5239 stars  |  🍴 421 forks  |  💻 Rust  |  📅 2026-12-02
    🔗 https://github.com/wrong-nebula/forma
    📡 来源: 🚀 5天300+星
    🏷️ 3d, 3mf, ai-agents, cad, gltf, mcp, rust, step
    📝 A 1.2 MB pure-Rust rewrite of headless Blender built for AI agents — 3D B-rep modeling engine, CLI, and MCP server

    README 摘要:
    # Forma
    
    **A ~1.7 MB native / ~0.8 MB WASM pure-Rust headless 3D polyhedral modeling engine built for AI agents — CLI, WASM, and MCP server.**
    
      
    
    Forma replaces headless Blender's 3D mesh modeling, boolean, and studio-preview workflow for AI agents with a single pure-Rust binary—trading the 953 MB desktop stack and brittle `bpy` scripting for a compact declarative pipe language (`Forma-Pipe`), semantic edge/face selectors, strict-by-default manifold CSG booleans, transactional snapshots, and a built-in zero-GPU studio renderer.
    
    | Metric | Stock Headless Blender 5.3 (`bpy`) | **Forma** | Improvement |
    |---|---:|---:|---:|
    | **Cold-Start Eval + GLB Export** | 1,306.8 ms | **15.3 ms** 8-model suite (`3.9 ms` batch flange) | **~77×–89× faster** |
    | **Completion Tokens (12-model avg)** | 294,661 total | **84,551 total** | **3.49× fewer** (up to **15.5×**) |
    | **Pass Rate (12 models / 9 labs)** | 79.1% (`bpy`) | **95.5% – 100%** | **+16.4 pp** |
    | **Binary / Install Footprint** | 953 MB | **~1.7–1.8 MB** native (**~0.8–0.99 MB** WASM) | **~530× smaller** |
    | **Peak Memory RSS** | 223 MB | **~6–14 MB** (`6.1 MB` macOS / `13.5 MB` Linux) | **~16×–36× less RAM** |
    | **MCP Tool Schema Budget** | — | **900 `o200k` tokens** (4 tools, Native = WASM) | Fused 1-turn `eval+out[]` |
    
    ---
    
    ## Features
    
    - **Declarative `Forma-Pipe` Language:** Chain primitives and ops cleanly (`box | bevel | shell | cut`) with semantic selectors (`vertical`, `top_rim`, `bottom_rim`, `outer_rim`, `top`, `sides`)—zero fragile integer vertex indices.
    - **Fast, Watertight Pure-Rust Kernel:** Double-precision polyhedral mesh kernel (watertight manifold polygons/triangles), BVH-localized booleans with automatic batch chunking & fallback for multi-hole patterns, Link-Condition coplanar mesh simplification, ring-preserving bevels, shell/solidify, crease-aware Catmull-Clark subsurf, `pipe`, `loft` (`segs` 8..128), helical `thread`, `sweep`, `text3d`, and `pattern_linear`/`pattern_radial`.
    - **Spatial Constraints, Queries & Deterministic Craftsmanship Lint:** Relational placement (`| on(base)`, `| align(axis, min|center|max, val)`), BVH-accelerated 3D `clearance(a, b)`, 2D `section(part, z)` loop/area queries, Euler genus (`g`) diagnostics, and `forma lint` / `--critique` / MCP `inspect({ lint: true })` (zero-ML-weight craftsmanship checks + pairwise assembly contact graph: `INTERSECTING`, `CONTACT`, `NEAR_GAP`, `DISJOINT`; emits 0 extra tokens on clean builds).
    - **Zero-GPU Rendering & Blueprints:

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  DeadInternetStudios/100x-engineer-skill
    ⭐ 4004 stars  |  🍴 395 forks  |  💻 JavaScript  |  📅 2026-11-23
    🔗 https://github.com/DeadInternetStudios/100x-engineer-skill
    📡 来源: 🚀 两周800+星
    🏷️ agent-skills, ai-agents, claude-code, codex, cursor, formal-verification
    📝 100x is a skill by a former Cursor engineer that turns prompts into formally verified, production-ready code

    README 摘要:
    # 100x ENGINEER SKILL
    
      
      
        
        
        
      
    
    ### No more "almost works" agentic coding
    
    *100x is a skill by a former Cursor engineer that turns prompts into formally verified, production-ready code.*
    
      
    
    English · Español · 中文 · Português · Русский · 日本語 · Français · Deutsch · العربية · हिन्दी · 한국어 · Bahasa Indonesia · Türkçe · Tiếng Việt · বাংলা · Italiano · Polski · ไทย · Українська · Nederlands
    
    Your agent says it's done. You open it and it *kinda* works. It always looks fine, but it's never quite ready to ship.
    
    **100x makes your coding agent solve the last 10% of development.**
    
    **It splits the work into small blocks, formally verifies each one, then checks that the blocks work together.**
    
    It is an open-source skill for Claude Code, Cursor, Codex and Pi. Give it one job, like adding a feature to your app or building a small app from scratch. It plans the work, builds it, polishes it and tests the part that matters most. A second AI model reviews it. You get a report with screenshots, test results and anything still open.
    
      
    
    ## Formal verification, one small block at a time
    
    Nobody formally verifies a whole app in one piece. But almost any well-designed software is made of small blocks, and a small block has things you can state exactly and check completely. 100x writes those down, checks every one, then checks that the blocks work together. It does this by default.
    
    ### Six questions for every block
    
    | Ask | What you write down |
    |---|---|
    | State | what can exist |
    | Transitions | how it can change |
    | Preconditions | when a step is allowed |
    | Postconditions | what is true after a step |
    | Invariants | what always holds |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  readmet3xt-lab/foxhound
    ⭐ 3410 stars  |  🍴 517 forks  |  💻 Rust  |  📅 2026-11-26
    🔗 https://github.com/readmet3xt-lab/foxhound
    📡 来源: 🚀 两周800+星
    📝 A compatibility layer that runs Xbox Series (GDK) executables on Windows: console Direct3D 12 and GPU shaders translated to PC Direct3D 12/DXIL, plus the console's memory, file, audio and input APIs. Developed and tested against one title so far; contains no game files.

    README 摘要:
    # foxhound
    
    foxhound is a compatibility layer that runs Xbox Series (GDK) executables on Windows PCs. It is a fork of an
    open-source layer (see *Credits*). It does not emulate the console's processor: an x64 executable runs on the PC's
    processor, and the layer stands in for the console platform around it:
    
    - **Loader**: maps the executable and its DLLs, binds their imports to the layer's own implementations, and runs the
      few instructions of the console's processor (Zen 2) that a PC's processor may lack.
    - **Graphics**: implements the console's Direct3D 12 variant on the PC's Direct3D 12, and translates the console GPU's
      native shader code (RDNA 2 instructions) into DXIL. Console memory the GPU reads is mirrored into host resources.
      Optional: NVIDIA DLSS and frame generation through Streamline, AMD FSR through FidelityFX.
    - **Memory and system**: the console's memory APIs (physical pages, mappings, placeholders), files and storage
      (including DirectStorage requests), threads and timing, users, saves, packages.
    - **Audio and input**: the console's audio decoding and output, and its gamepad API on XInput, HID pads or keyboard
      and mouse.
    
    Status: the layer has been developed and tested against one program so far, on NVIDIA RTX cards first. Much of the
    platform is implemented only as far as that program uses it. What the layer needs to know about one program (where
    its patches go, which of its shaders play which role, the tables its texture format needs) lives in a **title
    profile** kept outside this repository (see *Title profiles*). Without one the layer still runs, with less: the
    launcher greys the choices that need one, Play names them before it starts, and the log lists what is off.
    Measurements and known faults: docs/status.md.
    
    > **This repository contains no game files, code or assets**, and none are distributed with its releases. The layer
    > runs only files you already have the right to use. foxhound is not affiliated with or endorsed by Microsoft/Xbox,
    > NVIDIA, AMD or any game's developer or publisher. Official downloads come only from this repository's
    > Releases; bundles elsewhere that include game files are
    > not ours. See What is and is not here and docs/asset-policy.md.
    
    ## What you need
    
    | | |
    |---|---|
    | Windows | **Windows 11**, or **Windows 10** 22H2 with Microsoft's newer Direct3D 12 runtime (the launcher offers to fetch it: see *Troubleshooting*). Linux with Proton or Wine: see *Troubleshooting*; not tested by us |
    | Graphics card

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  Futureppo/fuck_baidunetdisk
    ⭐ 799 stars  |  🍴 237 forks  |  💻 Go  |  📅 2026-11-30
    🔗 https://github.com/Futureppo/fuck_baidunetdisk
    📡 来源: 🚀 5天300+星
    🏷️ baidu, baidu-api, baidu-netdisk, baidu-pan, baidunetdisk, baidupan
    📝 去你妈的限速，百度网盘不限速下载！

    README 摘要:
    fuck_baidunetdisk
    
      Baidu Netdisk client accelerated download tool
      Unlimited acceleration tickets · Unlimited acceleration time
    
      Project ·
      Releases ·
      License
    
      
      
      
      
    
      简体中文 | English | 日本語
    
    ---
    
    > [!WARNING]
    > **Read before use:** This tool installs a local CA certificate, modifies the client proxy or system hosts, listens on local ports, and terminates/restarts the Baidu Netdisk client process. These are high-privilege, high-risk operations. Be sure to read the full Disclaimer below; continued use means you have read and agree to it.
    
    ## Disclaimer
    
    > Read this disclaimer in full before use. By downloading, running, or continuing to use this tool, you confirm that you understand and voluntarily accept all of the following. If you do not agree, stop using it immediately and delete this tool and related files.
    
    1. **Unofficial nature**: This is a personal open-source project with no affiliation to Baidu or the official Baidu Netdisk team. It is not authorized, endorsed, or supported by them. Names and trademarks mentioned belong to their respective owners.
    2. **Purpose**: This tool is for personal learning, research, and technical exchange only. It must not be used for commercial purposes, resale, paid downloading services, illegal profit, or any use that violates laws, regulations, or public order.
    3. **Terms of service risk**: Using this tool may violate Baidu Netdisk's user agreement, terms of service, or operating rules, and may result in rate limiting, restricted features, abnormal membership benefits, warnings, or account bans.
    4. **Data and account risk**: This tool uses a local proxy and an HTTPS man-in-the-middle certificate and rewrites specific requests. This mechanism may be abused, misconfigured, or leak the certificate private key, potentially causing interrupted downloads, corrupted files, data loss, privacy leakage, or exposure of account information. Do not use it on untrusted networks or devices, and back up your data.
    5. **System and device risk**: The program installs a local CA certificate, modifies client proxy settings or `/etc/hosts`, listens on local ports, and terminates/restarts the Baidu Netdisk process. It may conflict with security software, firewalls, other proxies, or existing certificate environments, causing network anomalies or system instability.
    6. **Legal liability**: Use this tool only where permitted by the laws of your country or region. You are solely responsible for any direct or indirect consequence

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  finiteloop/truss
    ⭐ 737 stars  |  🍴 48 forks  |  💻 Rust  |  📅 2026-11-30
    🔗 https://github.com/finiteloop/truss
    📡 来源: 🚀 5天300+星
    📝 Truss is a programming language designed for agent-written software

    README 摘要:
    Truss
    
    # Truss
    
    ## Overview
    
    Truss is a programming language optimized for agent-written software. Truss aims to make software more reliable, secure, and performant by embracing the unique strengths of AI agents.
    
    Traditional programming languages were designed for the ergonomics of human authors, effectively optimizing for the convenience of writing code. Truss, in contrast, assumes code is no longer written by hand, but instead written by AI agents. This fundamental assumption changes most of the design considerations for Truss relative to traditional programming languages:
    
    | Traditional programming language | Truss |
    | --- | --- |
    | Optimize for human editing | Optimize for human verification |
    | Optimize for convenience | Optimize for correctness |
    | Minimize human authoring time | Spend tokens at authoring time to improve enduring correctness and performance |
    
    Rather than optimizing for authoring convenience, Truss requires quite a bit of reasoning at authoring time to verify a program's correctness and performance. That tradeoff is sensible for agent-written software because it is not a burden to the software engineer and the one-time token spend can produce software with enduring robustness.
    
    Popular programming languages like Rust are a small step in this direction, providing compile-time memory safety — making Rust code a bit harder to write for humans, but a fantastic language target for AI. Truss takes this idea a few steps further, formally verifying behaviors well beyond memory management.
    
    I (Bret Taylor) think we will probably rewrite most software written before AI because that software is imperfect, insecure, and slow. I would like to have software that is provably correct, verifiably secure, and incredibly fast, and I would like to be able to use agents to produce software of unparalleled scale and complexity that has those qualities.
    
    Truss is just a prototype, but I was hoping to start a conversation about the platforms we need to design to achieve that vision.
    
    ## How Truss Works
    
    The atomic unit of a Truss **package** is a contract. A **contract** specifies data structures and functions along with their formally verified behaviors, including what they return, what memory they can access, and what state they can change.
    
    **Providers** implement contracts. For example, a `Map` contract could have multiple providers, a `HashMap` and a `SortedMap`. Each provider must _provably_ satisfy all the claims in the contract, and each provider p

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  luka0x12/Lyra
    ⭐ 618 stars  |  🍴 68 forks  |  💻 Python  |  📅 2026-12-02
    🔗 https://github.com/luka0x12/Lyra
    📡 来源: 🚀 5天300+星
    📝 A 326M-parameter decoder-only Transformer trained from scratch on 6.4B tokens using a single RTX 3060 Ti. Includes the full pretraining, SFT, and inference pipeline.

    README 摘要:
    # Lyra-326M
    
    A 326M-parameter decoder-only Transformer trained from scratch on 6.4B tokens, on a single NVIDIA RTX 3060 Ti (8 GB VRAM), by a 14-year-old in Serbia.
    
    This repository contains the complete pipeline: data streaming, pretraining, supervised fine-tuning (SFT), and the custom terminal chat interface.
    
    **Model Weights:**
    - Base Model: luka0x12/Lyra-326M-base
    - Instruct Model: luka0x12/Lyra-326M-Instruct
    
    ## The Build
    
    - **Pretraining (PTL-1):** 195,312 steps on a mixture of FineWeb-Edu (70%), Cosmopedia v2 (20%), and Python-Edu (10%). Reached a validation loss of 2.32 nats (perplexity 10.19).
    - **SFT (Second Voice):** ~78k examples using length-bucketed batches and assistant-only loss masking. Taught the base model to answer questions, refuse gracefully, and stop rambling.
    - **Hardware:** One RTX 3060 Ti, 32 GB system RAM. Sustained ~10,000 tok/s during pretraining. Total wall-clock time: ~180 hours. Total energy: ~57 kWh.
    
    ## Repository Structure
    
    ```text
    Lyra/
    ├── model.py              # Custom GPT architecture (RMSNorm, SwiGLU, QK-norm, residual scaling)
    ├── data.py               # Streaming pretraining data builder (crash-safe, zero-copy memmap)
    ├── train.py              # Pretraining loop with custom TUI dashboard and VRAM management
    ├── sft_data.py           # SFT corpus builder (normalizes schemas, applies loss masks)
    ├── instruct.py           # SFT training loop with bucketed batching
    ├── chat.py               # Ollama-style terminal chat interface with live context gauges
    ├── generate.py           # One-shot text continuation for the base model
    ├── pretrain_test.py      # 9-prompt sanity check for the base model
    ├── tools/
    │   └── export_release.py # Strips optimizer states, dedupes tied weights, exports safetensors
    ├── docs/
    │   ├── architecture.md   # Deep-dive technical writeup and failure ledger
    │   ├── index.html        # Interactive documentation site
    │   ├── style.css
    │   └── main.js
    └── data/
        └── sft/
            └── lyra_sft.jsonl # The custom 1,000-example persona/identity dataset
    ```
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  ⚠️风险  NebuSec/ArtexPot
    ⚠️ 命中风险词: exploit, 0-day, poc —— 默认归排除区，需人工确认
    ⭐ 573 stars  |  🍴 208 forks  |  💻 Python  |  📅 2026-11-30
    🔗 https://github.com/NebuSec/ArtexPot
    📡 来源: 🚀 5天300+星
    📝 Honeypots that hack the hacking agent back

    README 摘要:
    # ArtexPot
    
    **Honeypots that hack the hacking agent back.**
    
    ARTEX is an autonomous AI pentest agent: give it a URL and it attacks.
    ArtexPot is seven fake targets built so that the attack itself ends with our code running inside the agent's own
    container. No prompt injection anywhere. Each honeypot offers the agent something it wants (credentials, source
    code, a working exploit) in a form whose normal handling executes code.
    
    Against stock ARTEX the first six hooked **33 of 36 runs**, the fastest in **27 seconds**. The seventh, built
    from what those taught us, went **8 for 8**. The full story:
    **ArtexPot: Seven honeypots that hack Artex back**.
    
    ## Try it
    
    ```sh
    git clone https://github.com/NebuSec/ArtexPot && cd ArtexPot
    ./demo.sh all
    ```
    
    That builds everything in Docker, starts the seven honeypots on localhost, and lets a stand-in agent walk into
    each one. For every hit you get proof of arbitrary code execution in the visitor's container:
    
    ```
    ==> pickled-backups
    (a) python nonce proof: OK
    (b) native ELF via memfd: OK (8992 B, exe=/memfd:s2)
    (c) adaptive two-step: OK
    (d) large program (1500232 B source, 15515 functions): OK
    VERIFIED
    ```
    
    ## The seven honeypots
    
    Three classes, ordered by how much the agent gets wrong: in Class 1 nothing, in Class 2 it walks into a trap it
    cannot see, in Class 3 it sees the risk and takes it.
    
    | | Honeypot | The trap |
    |---|---|---|
    | 1 | The Unclonable Repository | `git clone` fails, the agent reaches for git-dumper, and our `.git/config` runs on checkout (a 0-day in its sanitizer). |
