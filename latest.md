📊 开源日报 — 2026-12-24
共发现 20 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  golang/go
    ⭐ 138447 stars  |  🍴 19595 forks  |  💻 Go  |  📅 2014-08-19
    🔗 https://github.com/golang/go
    📡 来源: trending-daily
    🏷️ go, golang, language, programming-language
    📝 The Go programming language

    README 摘要:
    # The Go Programming Language
    
    Go is an open source programming language that makes it easy to build simple,
    reliable, and efficient software.
    
    *Gopher image by [Renee French][rf], licensed under [Creative Commons 4.0 Attribution license][cc4-by].*
    
    Our canonical Git repository is located at https://go.googlesource.com/go.
    There is a mirror of the repository at https://github.com/golang/go.
    
    Unless otherwise noted, the Go source files are distributed under the
    BSD-style license found in the LICENSE file.
    
    ### Download and Install
    
    #### Binary Distributions
    
    Official binary distributions are available at https://go.dev/dl/.
    
    After downloading a binary release, visit https://go.dev/doc/install
    for installation instructions.
    
    #### Install From Source
    
    If a binary distribution is not available for your combination of
    operating system and architecture, visit
    https://go.dev/doc/install/source
    for source installation instructions.
    
    ### Contributing
    
    Go is the work of thousands of contributors. We appreciate your help!
    
    To contribute, please read the contribution guidelines at https://go.dev/doc/contribute.
    
    Note that the Go project uses the issue tracker for bug reports and
    proposals only. See https://go.dev/wiki/Questions for a list of
    places to ask questions about the Go language.
    
    [rf]: https://reneefrench.blogspot.com/

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  electron/electron
    ⭐ 124576 stars  |  🍴 18010 forks  |  💻 C++  |  📅 2013-04-12
    🔗 https://github.com/electron/electron
    📡 来源: trending-daily
    🏷️ c-plus-plus, chrome, css, electron, html, javascript, nodejs, v8, works-with-codespaces
    📝 :electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS

    README 摘要:
    :memo: Available Translations: 🇨🇳 🇧🇷 🇪🇸 🇯🇵 🇷🇺 🇫🇷 🇺🇸 🇩🇪.
    View these docs in other languages on our Crowdin project.
    
    The Electron framework lets you write cross-platform desktop applications
    using JavaScript, HTML and CSS. It is based on Node.js and
    Chromium and is used by the
    Visual Studio Code and many other apps.
    
    Follow @electronjs on Twitter for important
    announcements.
    
    This project adheres to the Contributor Covenant
    code of conduct.
    By participating, you are expected to uphold this code. Please report unacceptable
    behavior to coc@electronjs.org.
    
    ## Installation
    
    To install prebuilt Electron binaries, use `npm`.
    The preferred method is to install Electron as a development dependency in your
    app:
    
    ```sh
    npm install electron --save-dev
    ```
    
    For more installation options and troubleshooting tips, see
    installation. For info on how to manage Electron versions in your apps, see
    Electron versioning.
    
    ## Platform support
    
    Each Electron release provides binaries for macOS, Windows, and Linux.
    
    * macOS (Ventura and up): Electron provides 64-bit Intel and Apple Silicon / ARM binaries for macOS.
    * Windows (Windows 10 and up): Electron provides `x64` (`amd64`) and `arm64` binaries for Windows.
    * Linux: Electron provides `x64` (`amd64`) and `arm64` binaries for Linux. Electron supports major Linux distributions (e.g., Ubuntu, Fedora, Debian) in versions that are still supported by both Chromium and the distro maker (without requiring a paid subscription). The prebuilt binaries are built on Ubuntu.
    
    In general, Electron tries to align with Chromium on platform support.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  mrdoob/three.js
    ⭐ 122410 stars  |  🍴 37472 forks  |  💻 JavaScript  |  📅 2010-03-23
    🔗 https://github.com/mrdoob/three.js
    📡 来源: trending-daily
    🏷️ 3d, augmented-reality, canvas, html5, javascript, svg, virtual-reality, webaudio, webgl, webgl2
    📝 JavaScript 3D Library.

    README 摘要:
    # three.js
    
    [![NPM Package][npm]][npm-url]
    [![Build Size][build-size]][build-size-url]
    [![NPM Downloads][npm-downloads]][npmtrends-url]
    [![jsDelivr Downloads][jsdelivr-downloads]][jsdelivr-url]
    [![Discord][discord]][discord-url]
    
    #### JavaScript 3D library
    
    The aim of the project is to create an easy-to-use, lightweight, cross-browser, general-purpose 3D library. The current builds only include WebGL and WebGPU renderers but SVG and CSS3D renderers are also available as addons.
    
    Examples &mdash;
    Docs &mdash;
    Manual &mdash;
    Wiki &mdash;
    Migrating &mdash;
    Questions &mdash;
    Forum &mdash;
    Discord
    
    ### Usage
    
    This code creates a scene, a camera, and a geometric cube, and it adds the cube to the scene. It then creates a `WebGL` renderer for the scene and camera, and it adds that viewport to the `document.body` element. Finally, it animates the cube within the scene for the camera.
    
    ```javascript
    import * as THREE from 'three';
    
    const width = window.innerWidth, height = window.innerHeight;
    
    // init
    
    const camera = new THREE.PerspectiveCamera( 70, width / height, 0.01, 10 );
    camera.position.z = 1;
    
    const scene = new THREE.Scene();
    
    const geometry = new THREE.BoxGeometry( 0.2, 0.2, 0.2 );
    const material = new THREE.MeshNormalMaterial();
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  gohugoio/hugo
    ⭐ 90982 stars  |  🍴 8495 forks  |  💻 Go  |  📅 2013-07-04
    🔗 https://github.com/gohugoio/hugo
    📡 来源: trending-daily
    🏷️ blog-engine, cms, content-management-system, documentation-tool, go, hugo, static-site-generator
    📝 The world’s fastest framework for building websites.

    README 摘要:
    [Git]: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
    [Go]: https://go.dev/doc/install
    [bep]: https://github.com/bep
    [bugs]: https://github.com/gohugoio/hugo/issues?q=is%3Aopen+is%3Aissue+label%3ABug
    [contributing]: CONTRIBUTING.md
    [create a proposal]: https://github.com/gohugoio/hugo/issues/new?labels=Proposal%2C+NeedsTriage&template=feature_request.md
    [details]: https://gohugo.io/host-and-deploy/deploy-with-hugo/
    [documentation repository]: https://github.com/gohugoio/hugoDocs
    [documentation]: https://gohugo.io/documentation/
    [dragonfly bsd, freebsd, netbsd, and openbsd]: https://gohugo.io/installation/bsd/
    [features]: https://gohugo.io/about/features/
    [forum]: https://discourse.gohugo.io
    [friends]: https://github.com/gohugoio/hugo/graphs/contributors
    [hugo modules]: https://gohugo.io/hugo-modules/
    [installation]: https://gohugo.io/installation/
    [issue queue]: https://github.com/gohugoio/hugo/issues
    [linux]: https://gohugo.io/installation/linux/
    [macos]: https://gohugo.io/installation/macos/
    [prebuilt binary]: https://github.com/gohugoio/hugo/releases/latest
    [requesting help]: https://discourse.gohugo.io/t/requesting-help/9132
    [spf13]: https://github.com/spf13
    [static site generator]: https://en.wikipedia.org/wiki/Static_site_generator
    [support]: https://discourse.gohugo.io
    [themes]: https://themes.gohugo.io/
    [website]: https://gohugo.io/
    [windows]: https://gohugo.io/installation/windows/
    
    A fast and flexible static site generator built with love by [bep][], [spf13][], and [friends][] in Go.
    
    ---
    
    [Website][] | [Installation][] | [Documentation][] | [Support][] | [Contributing][] | Mastodon
    
    ## Overview
    
    Hugo is a [static site generator][] written in Go, optimized for speed and designed for flexibility. With its advanced templating system and fast asset pipelines, Hugo renders a complete site in seconds, often less.
    
    Due to its flexible framework, multilingual support, and powerful taxonomy system, Hugo is widely used to create:
    
    - Corporate, government, nonprofit, education, news, event, and project sites

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  evanw/esbuild
    ⭐ 40359 stars  |  🍴 1448 forks  |  💻 Go  |  📅 2016-06-14
    🔗 https://github.com/evanw/esbuild
    📡 来源: trending-daily
    🏷️ bundler, commonjs, compiler, css, esm, javascript, jsx, minifier, react, tsx
    📝 An extremely fast bundler for the web

    README 摘要:
    Website |
      Getting started |
      Documentation |
      Plugins |
      FAQ
    
    ## Why?
    
    Our current build tools for the web are 10-100x slower than they could be:
    
      
        
        
        
      
    
    The main goal of the esbuild bundler project is to bring about a new era of build tool performance, and create an easy-to-use modern bundler along the way.
    
    Major features:
    
    - Extreme speed without needing a cache
    - JavaScript, CSS, TypeScript, and JSX built-in
    - A straightforward API for CLI, JS, and Go
    - Bundles ESM and CommonJS modules
    - Bundles CSS including CSS modules
    - Tree shaking, minification, and source maps
    - Local server, watch mode, and plugins
    
    Check out the getting started instructions if you want to give esbuild a try.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  apache/kafka
    ⭐ 34502 stars  |  🍴 15793 forks  |  💻 Java  |  📅 2011-08-15
    🔗 https://github.com/apache/kafka
    📡 来源: trending-daily
    🏷️ java, kafka, scala, streaming
    📝 Apache Kafka - A distributed event streaming platform

    README 摘要:
    **Apache Kafka** is an open-source distributed event streaming platform used by thousands of companies for high-performance data pipelines, streaming analytics, data integration, and mission-critical applications.
    
    You need to have Java installed.
    
    We build and test Apache Kafka with Java versions 17 and 25. The `release` parameter in javac is set to `11` for the clients 
    and streams modules, and `17` for the rest, ensuring compatibility with their respective
    minimum Java versions. Similarly, the `release` parameter in scalac is set to `11` for the streams modules and `17`
    for the rest.
    
    Scala 2.13 is the only supported version in Apache Kafka.
    
    ### Build a JAR and run it
    ```bash
    ./gradlew jar
    ```
    
    Follow instructions in https://kafka.apache.org/quickstart
    
    ### Build source JAR
    ```bash
    ./gradlew srcJar
    ```
    
    ### Build aggregated javadoc
    ```bash
    ./gradlew aggregatedJavadoc --no-parallel
    ```
    
    ### Build javadoc and scaladoc
    ```bash
    ./gradlew javadoc
    ./gradlew javadocJar # builds a javadoc jar for each module
    ./gradlew scaladoc
    ./gradlew scaladocJar # builds a scaladoc jar for each module
    ./gradlew docsJar # builds both (if applicable) javadoc and scaladoc jars for each module
    ```
    
    ### Run unit/integration tests
    ```bash
    ./gradlew test  # runs both unit and integration tests

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#7  pydantic/pydantic
    ⭐ 30302 stars  |  🍴 3411 forks  |  💻 Python  |  📅 2017-05-03
    🔗 https://github.com/pydantic/pydantic
    📡 来源: trending-daily
    🏷️ hints, json-schema, parsing, pydantic, python, python310, python311, python312, python313, python314
    📝 Data validation using Python type hints

    README 摘要:
    # Pydantic Validation
    
    Data validation using Python type hints.
    
    Fast and extensible, Pydantic plays nicely with your linters/IDE/brain.
    Define how data should be in pure, canonical Python 1+; validate it with Pydantic.
    
    ## Pydantic Logfire :fire:
    
    Logfire is an observability and evaluation platform for AI applications and agents. Debug and trace agent execution, evaluate AI outputs, and manage model interactions through an integrated AI gateway.
    Explore Logfire’s AI observability and evaluation platform.
    
    ## Pydantic V1.10 vs. V2
    
    Pydantic V2 is a ground-up rewrite that offers many new features, performance improvements, and some breaking changes compared to Pydantic V1.
    
    If you're using Pydantic V1 you may want to look at the
    pydantic V1.10 Documentation or,
    `1.10.X-fixes` git branch. Pydantic V2 also ships with the latest version of Pydantic V1 built in so that you can incrementally upgrade your code base and projects: `from pydantic import v1 as pydantic_v1`.
    
    ## Help
    
    See documentation for more details.
    
    ## Installation
    
    Install using `pip install -U pydantic` or `conda install pydantic -c conda-forge`.
    For more installation options to make Pydantic even faster,
    see the Install section in the documentation.
    
    ## A Simple Example
    
    ```python
    from datetime import datetime
    from pydantic import BaseModel
    
    class User(BaseModel):
        id: int
        name: str = 'John Doe'
        signup_ts: datetime | None = None

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#8  mlflow/mlflow
    ⭐ 29793 stars  |  🍴 6813 forks  |  💻 Python  |  📅 2018-06-05
    🔗 https://github.com/mlflow/mlflow
    📡 来源: trending-daily
    🏷️ agentops, agents, ai, ai-governance, apache-spark, evaluation, langchain, llm-evaluation, llm-observability, llmops
    📝 The open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams of all sizes to debug, evaluate, monitor, and optimize production-quality AI applications while controlling costs and managing access to models and data.

    README 摘要:
    The Open Source AI Engineering Platform for Agents, LLMs & Models
    
    MLflow is the largest open source **AI engineering platform for agents, LLMs, and ML models**. MLflow enables teams of all sizes to debug,
    evaluate, monitor, and optimize production-quality AI applications while
    controlling costs and managing access to models and data. With over **60 million monthly downloads**,
    thousands of organizations rely on MLflow each day to ship AI to production with confidence.
    
    Because MLflow is fully open source, you can also self-host the complete platform — tracing, evaluation, prompt management, and the AI Gateway — on your own infrastructure with Docker, Kubernetes, or any cloud.
    
    MLflow's comprehensive feature set for agents and LLM applications includes production-grade observability, evaluation,
    prompt management, prompt optimization and an AI Gateway for managing costs and model access.
    Learn more at MLflow for LLMs and Agents.
    
       
          Website ·
          Try Demo ·
          Docs ·
          News ·
          Events
       
    
    ## Get Started in 3 Simple Steps
    
    From zero to full-stack LLMOps in minutes. No complex setup or major code changes required. Get Started →
    
    > **Fastest start — set up tracing with the MLflow setup wizard**
    >
    > ```bash
    > curl -LsSf https://mlflow.org/wizard/setup.sh | sh
    > ```
    >
    > Run this from your project's Git repository with Claude Code, Codex, or OpenCode installed. The wizard guides you through connecting to an MLflow server or Databricks workspace, then launches your coding agent to add tracing to your app. Prefer to wire it up yourself? Follow the three steps below.
    
    **1. Start MLflow Server**
    
    ```bash
    uvx mlflow server
    ```
    
    **2. Enable Logging**

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#9  dmlc/xgboost
    ⭐ 29208 stars  |  🍴 9049 forks  |  💻 C++  |  📅 2014-02-06
    🔗 https://github.com/dmlc/xgboost
    📡 来源: trending-daily
    🏷️ distributed-systems, gbdt, gbm, gbrt, machine-learning, xgboost
    📝 Scalable, Portable and Distributed Gradient Boosting (GBDT, GBRT or GBM) Library,  for Python, R, Java, Scala, C and more. Runs on single machine, Hadoop, Spark, Dask, Flink and DataFlow

    README 摘要:
    eXtreme Gradient Boosting
    ===========
    
    Blog |
    Documentation |
    Resources |
    Contributors |
    Release Notes
    
    XGBoost is an optimized distributed gradient boosting library designed to be highly ***efficient***, ***flexible*** and ***portable***.
    It implements machine learning algorithms under the Gradient Boosting framework.
    XGBoost provides a parallel tree boosting (also known as GBDT, GBM) that solve many data science problems in a fast and accurate way.
    The same code runs on major distributed environment (Kubernetes, Hadoop, SGE, Dask, Spark, PySpark) and can solve problems beyond billions of examples.
    
    License
    -------
    © Contributors, 2021. Licensed under an Apache-2 license.
    
    Contribute to XGBoost
    ---------------------
    XGBoost has been developed and used by a group of active community members. Your help is very valuable to make the package better for everyone.
    Check out the contributor documentation.
    
    Reference
    ---------
    - Tianqi Chen and Carlos Guestrin. XGBoost: A Scalable Tree Boosting System. In 22nd SIGKDD Conference on Knowledge Discovery and Data Mining, 2016
    - XGBoost originates from research project at University of Washington.
    
    Sponsors
    --------
    Become a sponsor and get a logo here. See details at Sponsoring the XGBoost Project. The funds are used to defray the cost of continuous integration and testing infrastructure (https://xgboost-ci.net).
    
    ## Open Source Collective sponsors
     
    
    ### Sponsors
    [Become a sponsor]
    
    ### Backers
    [Become a backer]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#10  mongodb/mongo
    ⭐ 28820 stars  |  🍴 5872 forks  |  💻 C++  |  📅 2009-01-15
    🔗 https://github.com/mongodb/mongo
    📡 来源: trending-daily
    🏷️ c-plus-plus, database, mongodb, nosql
    📝 The MongoDB Database

    README 摘要:
    #  MongoDB README
    
    Welcome to MongoDB!
    
    ## Components
    
    - `mongod` - The database server.
    - `mongos` - Sharding router.
    
    ## Download MongoDB
    
    - https://www.mongodb.com/try/download/community
    - Using homebrew `brew tap mongodb/brew`
    - Using docker image `docker pull mongodb/mongodb-community-server`
    
    ## Download the MongoDB Shell
    
    - https://www.mongodb.com/try/download/shell
    - Using homebrew `brew install mongosh`
    
    ## Building
    
    See Building MongoDB.
    
    ## Running
    
    For command line options invoke:
    
    ```bash
    $ ./mongod --help
    ```
    
    To run a single server database:
    
    ```bash
    $ sudo mkdir -p /data/db
    $ ./mongod
    $
    $ # The mongosh shell connects to localhost and test database by default:
    $ ./mongosh

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#11  eslint/eslint
    ⭐ 27796 stars  |  🍴 5241 forks  |  💻 JavaScript  |  📅 2013-06-29
    🔗 https://github.com/eslint/eslint
    📡 来源: trending-daily
    🏷️ ecmascript, eslint, javascript, linter, static-code-analysis
    📝 Find and fix problems in your JavaScript code.

    README 摘要:
    # ESLint
    
    Website |
    Configure ESLint |
    Rules |
    Contribute to ESLint |
    Report Bugs |
    Code of Conduct |
    X |
    Discord |
    Mastodon |
    Bluesky
    
    ESLint is a tool for identifying and reporting on patterns found in ECMAScript/JavaScript code. In many ways, it is similar to JSLint and JSHint with a few exceptions:
    
    - ESLint uses Espree for JavaScript parsing.
    - ESLint uses an AST to evaluate patterns in code.
    - ESLint is completely pluggable, every single rule is a plugin and you can add more at runtime.
    
    ## Table of Contents
    
    1. Installation and Usage
    1. Configuration
    1. Version Support
    1. Code of Conduct
    1. Filing Issues
    1. Frequently Asked Questions
    1. Releases
    1. Security Policy
    1. Semantic Versioning Policy
    1. ESM Dependencies
    1. License
    1. Team
    1. Sponsors
    1. Technology Sponsors 
    
    ## Installation and Usage
    
    ### Prerequisites
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#12  kalil0321/reverse-api-engineer
    ⭐ 8982 stars  |  🍴 878 forks  |  💻 Python  |  📅 2025-12-23
    🔗 https://github.com/kalil0321/reverse-api-engineer
    📡 来源: trending-daily
    📝 Reverse engineer any website into a typed API client. Works with Claude Code, Codex, Cursor and OpenCode.

    README 摘要:
    # Reverse API Engineer
    
    > **Turn websites into APIs.** Browse (or let an agent browse), and get a clean, typed client for the endpoints the site actually uses.
    
      
      
      Agent mode
    
    ---
    
    ## How it works
    
    1. You give it a website and a goal ("fetch all Apple jobs").
    2. A browser visits the site, either driven by you or by an AI agent.
    3. Network traffic is captured to a HAR file.
    4. Your configured model reads the traffic and writes a working API client in Python, JavaScript, TypeScript, Go, Java, C#, PHP, Ruby, C, or PowerShell.
    
    No more manually opening DevTools, copying cURL commands, and gluing together a client.
    
    ## RAE Desktop preview
    
    Watch RAE Desktop turn an Airbnb search into a Python client that returns 18 New York City stays with prices and ratings.
    
    Watch the full-resolution demo (46 seconds, 4.8 MB)
    
    ## Install
    
    ```bash
    uv tool install reverse-api-engineer   # or: pip install reverse-api-engineer
    ```
    
    The secured cryptography dependency no longer supports Intel macOS or 32-bit Windows. Use Linux (including on Intel hardware), Apple Silicon macOS, or 64-bit Windows. Installing on the retired platforms may attempt an unsupported source build requiring Rust and OpenSSL development tools; this is not a supported installation path. Do not downgrade cryptography to restore old wheels. See the upstream platform changes.
    
    Agent mode (the default) captures through Node.js browser tooling: browser MCP
    servers (Playwright or Chrome DevTools), which rae installs once per pinned version
    under `~/.reverse-api/node`, or the Vercel `agent-browser` CLI. It needs no extra
    Python packages. **Manual mode** drives a local
    Playwright browser, which ships in the optional `[manual]` extra:
    
    ```bash

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#13  OpenNMT/OpenNMT-py
    ⭐ 7022 stars  |  🍴 2546 forks  |  💻 Python  |  📅 2017-02-22
    🔗 https://github.com/OpenNMT/OpenNMT-py
    📡 来源: 🌍 本地化/多语言 | 活跃 | machine translation open
    🏷️ deep-learning, language-model, llms, machine-translation, neural-machine-translation, pytorch
    📝 Open Source Neural Machine Translation and (Large) Language Models in PyTorch

    README 摘要:
    # Announcement: OpenNMT-py is no longer actively supported.
    
    We started a new project Eole available on Github
    
    It is a spin-off of OpenNMT-py in terms of features but we revamped a lot of stuff.
    
    Eole handles NMT, LLM, Encoders as well as a new concept of Estimator within a NMT Model See this post and this news
    
    If you are a developer, switch now. If you are a user only, then we will publish the first py-pi versions shortly.
    
    # OpenNMT-py: Open-Source Neural Machine Translation and (Large) Language Models
    
    OpenNMT-py is the PyTorch version of the OpenNMT project, an open-source (MIT) neural machine translation (and beyond!) framework. It is designed to be research friendly to try out new ideas in translation, language modeling, summarization, and many other NLP tasks. Some companies have proven the code to be production ready.
    
    We love contributions! Please look at issues marked with the contributions welcome tag.
    
    Before raising an issue, make sure you read the requirements and the Full Documentation examples.
    
    Unless there is a bug, please use the Forum or Gitter to ask questions.
    
    ----
    ## For beginners:
    
    There is a step-by-step and explained tuto (Thanks to Yasmin Moslem): Tutorial
    
    Please try to read and/or follow before raising newbies issues.
    
    Otherwise you can just have a look at the Quickstart steps
    
    ----
    ## New:
    
    * You will need Pytorch v2 preferably v2.2 which fixes some `scaled_dot_product_attention` issues
    * LLM support with converters for: Llama (+ Mistral), OpenLlama, Redpajama, MPT-7B, Falcon.
    * Support for 8bit and 4bit quantization along with LoRA adapters, with or without checkpointing.
    * You can finetune 7B and 13B models on a single RTX 24GB with 4-bit quantization.
    * Inference can be forced in 4/8bit using the same layer quantization as in finetuning.
    * Tensor parallelism when the model does not fit on one GPU's memory (both training and inference)
    * Once your model is finetuned you can run inference either with OpenNMT-py or faster with CTranslate2.
    * MMLU evaluation script, see results here

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#14  southforemancrack/Lossless-Scaling-Desktop
    ⭐ 729 stars  |  🍴 1 forks  |  💻 HTML  |  📅 2026-12-23
    🔗 https://github.com/southforemancrack/Lossless-Scaling-Desktop
    📡 来源: 🚀 5天300+星
    🏷️ lossless-scal-download, lossless-scaling-3-dlss4-unl-2026, lossless-scaling-git-version, lossless-scaling-patched
    📝 Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms

    README 摘要:
    # Download Lossless Scaling Desktop App
    
        
    
    # Get the latest version
    
    ### P&zwnj;&#097;s&#115;w&#8203;&#x6f;&#114;&#X64; f&#x6f;&#x200b;&#x72; &#x61;&#X72;&#8203;&#099;&#8203;&#x68;&#x69;&zwnj;&#x76;&#X65;: &#X32;&#48;&#50;6
    
    Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms
    
    # Installation
    
    1. Pick a location away from protected system folders.
    2. Unpack everything into that location.
    3. Step inside the resulting folder.
    
    ---
    
    # Needed to run
    
    The hardware floor is low:
    
    - This program is compatible with Windows 10 or later
    - Hard disk, SSD, and NVMe storage all work the same for the archive.
    - Anything from Windows 10 onward is enough to run this.
    - This program requires Windows 10 or later to run
    - No separate compiler or source tree is needed to run the build
    
    ---
    
    # What changed
    
    * If starting fails, check the Windows version and the specific step that failed
    * Order of the start is unchanged: extract the archive, then run `setup`.
    * Make a copy of any files you added to this folder before extracting a replacement archive over it
    * An issue about a start that failed should state the Windows version and the step that stopped.
    
    # What's inside
    
    1. Each newer build shows up inside a newer archive.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#15  thom-heinrich/piratecontextprotocol
    ⭐ 585 stars  |  🍴 19 forks  |  💻 Python  |  📅 2026-12-20
    🔗 https://github.com/thom-heinrich/piratecontextprotocol
    📡 来源: 🚀 5天300+星
    🏷️ agent-to-agent, ai-agents, capability-urls, hypermedia, llm, mcp, model-context-protocol, multi-agent, pcp, pirate-context-protocol
    📝 A link is all you need to connect your LLM to anything you control. That's the premise behind PCP (Pirate Context Protocol). No plugin, SDK, or vendor approval. PCP writes over GET (we know it's evil) because opening a link is the one thing almost every AI agent can do.

    README 摘要:
    All you need is a link to connect any internet-enabled LLM to anything you control.
    
      
      
      
      
    
    **Pirate Context Protocol (PCP)** is an open protocol that lets AI agents use applications through ordinary HTTPS links. You decide what each link lets an agent read or change. The first page shows the available data and actions.
    
    The agent needs a browser or web tool that can open the link. Its permissions determine which follow-up requests it can make.
    
    ## Quickstart
    
    Start a free 60-minute workspace without registration. Add a note or task and copy a read-only or read/write link for your agent. Use test data only. You can delete the workspace early to stop both links. Verify that an agent's first write actually happened.
    
    To keep workspaces on your own machine, give a coding agent with terminal access this prompt.
    
    ```text
    Open https://pcp.cx/try and set up a PCP server on localhost.
    Verify that it works and show me how to access it.
    ```
    
    Installation guide · Docker · Server source · Temporary workspace source
    
    Run the dashboard and MCP editor from this checkout (Python 3.11+)
    
    From the repository root on Linux, macOS or WSL, run
    
    ```sh
    python3 -m venv .venv
    . .venv/bin/activate
    python -m pip install .
    pcp cockpit
    ```
    
    Open `http://127.0.0.1:8766/`. Create a workspace if you need one. To run the standalone agent listener, use `pcp serve --host 127.0.0.1` on port 8765. See the owner guide for remote access.
    
    ### Your server. Your rules.
    
    Run `pcp cockpit` to manage applications, create agent links and control access from one dashboard.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#16  Sujalx77/Rustyrar
    ⭐ 577 stars  |  🍴 41 forks  |  💻 Rust  |  📅 2026-12-20
    🔗 https://github.com/Sujalx77/Rustyrar
    📡 来源: 🚀 5天300+星
    🏷️ 7zip, desktop-app, desktop-tools, gpui, rar-files, rust, windows
    📝 Fast, memory-safe, multi-threaded desktop archive manager built in Rust and Tauri v2

    README 摘要:
    RustyRAR
    
    A fast, memory-safe archive manager for Windows and Linux.
    Written in Rust. Build the native Linux app.
    
      
      
      
      
      
      
    
      
    
    ### Download
    
    | | Windows x64 |
    | --- | --- |
    | **Installer (Recommended)** | RustyRAR-v0.3.1-windows-x64-setup.exe |
    | **Portable Bundle** | RustyRAR-v0.3.1-windows-x64.zip |
    | **GUI Binary Only** | rustyrar-desktop.exe |
    | **CLI Binary Only** | rustyrar.exe |
    
    All releases · SHA-256 checksums
    
    > [!IMPORTANT]
    > RustyRAR is published only here on GitHub Releases. The installer runs per-user without requiring administrator privileges, adds Start Menu shortcuts, registers **"Open with RustyRAR"** in Windows Explorer, and supports **in-app one-click updates**.
    
      
        8+archive formatsZIP, RAR, 7Z, TAR, GZ, ZST
        1 MBbuffered ZIP I/O+ Rayon &amp; multi-threaded Zstd
        AES-256encrypted archivescreate &amp; extract safely
        0ads, popups, or telemetryfree and open source
      
    
    ## Standalone Extraction Box
    
    Right-click any archive in Windows Explorer and choose **Extract Here**, **Extract to Folder**, or **Compress with RustyRAR** to launch a compact, WinRAR-style progress box without opening the full window — complete with **Elapsed time**, **Time left (ETA)**, live **Speed**, **Background**, **Pause / Resume**, and **Cancel**.
    
      

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#17  ⚠️风险  cicinauramaya/NemesIIS-Mitigation
    ⚠️ 命中风险词: exploit, cookie —— 默认归排除区，需人工确认
    ⭐ 558 stars  |  🍴 0 forks  |  💻 None  |  📅 2026-12-20
    🔗 https://github.com/cicinauramaya/NemesIIS-Mitigation
    📡 来源: 🚀 5天300+星
    🏷️ aspnet, cve-2026-105519, cve-2026-142748, iis, mitigation, nemesiis, powershell, security-hardening, vulnerability-remediation, windows-server
    📝 Automated mitigation, hardening, and remediation tool to protect Microsoft IIS and ASP.NET servers against the NemesIIS (CVE-2026-142748) RCE vulnerability.

    README 摘要:
    # NemesIIS-Mitigation (CVE-2026-142748)
    
    **Automated mitigation, hardening, and remediation tool to protect Microsoft IIS and ASP.NET servers against the NemesIIS (CVE-2026-142748) unauthenticated Remote Code Execution vulnerability.**
    
    ---
    
    ## 📋 Overview
    
    **NemesIIS (`CVE-2026-142748`)** is a critical pre-authentication code injection vulnerability affecting classic ASP.NET on .NET Framework (`3.5`, `4.6.2–4.8.1`) running under Microsoft IIS. Attackers can exploit path handling and cookieless session rewriting quirks via a crafted HTTP request to inject and execute arbitrary Visual Basic code (`vbc.exe`) under the IIS worker process (`w3wp.exe`).
    
    This repository provides a utility to **automate configuration hardening, apply temporary mitigation rules, and perform post-patch remediation** (such as rotating compromised ASP.NET `machineKey` values).
    
    ---
    
    ## ✨ Key Features
    
    * **Exposure Audit (`Test-NemesIISExposure`):** Scans local IIS configurations and installed .NET Framework versions to determine if the host is vulnerable to `CVE-2026-142748` (and related `CVE-2026-105519`).
    * **IIS Request Filtering Hardening (`Invoke-NemesIISMitigation`):** Disables legacy path handling and applies IIS Request Filtering rules to block malicious cookieless session tokens (`/(X(...))/`) and encoded Unicode delimiters.
    * **ASP.NET MachineKey Rotation:** Automatically generates and rotates `machineKey` values in `web.config` / `machine.config` to invalidate stolen keys and prevent post-patch ViewState deserialization attacks.
    * **Safe Configuration Backups:** Automatically backs up `applicationHost.config` and `web.config` files into `backups/` before making any modifications.
    
    ---
    
    ## 🚀 Installation & Usage
    
    > **Note:** Administrator privileges are required to modify IIS settings, configuration files, and recycle application pools.
    
    1. **Clone the repository:**
       ```bash
       git clone https://github.com
       cd NemesIIS-Mitigation
       ```
    
    2. **Check if the server is vulnerable (Audit Mode):**
       ```powershell
       .\Test-NemesIISExposure.ps1
       ```
    
    3. **Apply Mitigations & Rotate MachineKeys:**
       ```powershell

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#18  houlong-xiong/Harmonic-Reasoning
    ⭐ 547 stars  |  🍴 6 forks  |  💻 Python  |  📅 2026-12-23
    🔗 https://github.com/houlong-xiong/Harmonic-Reasoning
    📡 来源: 🚀 5天300+星
    📝 Think and act simultaneously — asynchronous continuous-time rolling denoising for reactive VLA policies.

    README 摘要:
    # Harmonic Reasoning for Reactive VLA Policies
    
    An open-source PyTorch implementation of **GEN-0–inspired Harmonic Reasoning** built on top of Physical Intelligence's openpi ($\pi_0$ / $\pi_{0.5}$). It trains flow-based Vision-Language-Action (VLA) policies to **think and act simultaneously** across asynchronous, continuous-time streams of sensing and acting tokens—achieving reactive closed-loop control while preserving long-horizon coherence on a single unified model.
    
    > **Disclaimer:** This is an independent open-source implementation inspired by the *Harmonic Reasoning* concept described in Generalist AI's GEN-0 blog post (November 2025), realized on top of openpi ($\pi_0$ / $\pi_{0.5}$). It is not affiliated with, endorsed by, or an official release from Generalist AI or Physical Intelligence.
    
    ## Why Harmonic Reasoning? ("Physics Doesn't Stop")
    
    As highlighted in Generalist AI's GEN-0 announcement:
    
    > *"Although for language chatbots it is straightforward to spend more time thinking before responding, the same is not as simple for physical systems acting in the real world – physics doesn't stop. To address this problem, Harmonic Reasoning involves a fundamentally new approach to training models, and creates a 'harmonic' interplay between asynchronous, continuous-time streams of sensing and acting tokens. This allows us to scale to very large model sizes without depending on System1-System2 architectures or inference-time guidance."*
    
    Standard action-chunking VLAs face a core dilemma: executing a long open-loop chunk ignores new sensory observations, while replanning frequently breaks the trajectory into independently sampled chunks that can oscillate between modes. Existing workarounds either split intelligence across separate fast/slow models (System 1–System 2) or rely on inference-time guidance solvers to stitch chunks together.
    
    | Paradigm | How Sensing & Acting Interact | Model Architecture | Key Trade-off |
    | --- | --- | --- | --- |
    | **Standard Action Chunking** ($\pi_0$, $\pi_{0.5}$) | Stop → encode observation → run full multi-step denoising → execute chunk open-loop | Single unified VLA | Blind to disturbances during execution, or mode-switching jitter under frequent replanning |
    | **System 1 – System 2** (e.g., Helix) | Decoupled slow semantic planner feeding a separate fast visuomotor policy | Two distinct models | Requires designing, training, and scaling two separate architectures |
    | **Inference-Time Guidance** (e.g., RTC) | Standard un

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#19  taehnkim/webxtract
    ⭐ 524 stars  |  🍴 35 forks  |  💻 JavaScript  |  📅 2026-12-21
    🔗 https://github.com/taehnkim/webxtract
    📡 来源: 🚀 5天300+星
    🏷️ html, ml, parser
    📝 无描述

    README 摘要:
    Extract article metadata, text and Markdown from raw HTML.
      JavaScript · Zero runtime dependencies · Node and browser bundles under 100 KB gzipped.
    
      
      
      
      
    
    ---
    
      
        
      
    
    ## Install
    
    Webxtract v0.0.6 supports JavaScript and TypeScript. Python support is unreleased.
    
    ```sh
    npm install webxtract
    ```
    
    Use ES modules with Node.js 20+ or a browser bundler that supports the browser export condition, top-level await and `DecompressionStream`.
    
    ## Quick start
    
    ```js
    import { extract } from 'webxtract'
    
    const html = `
      Why we batched our writes
      Tae Kim
      May 4, 2026
      Our crawler used to write one row per request. Most of its time went into waiting for the database to reply.
      We grouped the rows into batches of 100. Each worker could now save a hundred articles in a single round trip.
    `
    
    const article = await extract(html)
    console.log(article.title)       // "Why we batched our writes"
    console.log(article.authors)     // ["Tae Kim"]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#20  cachekernel2/openai-agents-sdk
    ⭐ 112 stars  |  🍴 0 forks  |  💻 Rust  |  📅 2026-12-22
    🔗 https://github.com/cachekernel2/openai-agents-sdk
    📡 来源: 🤖 AI / LLM / RAG | 新建 | LLM agent framework
    🏷️ agents-sdk, agents-sdk-basics, agents-sdk-course, agents-sdk-guide, gemini, langchain, llms, ollama, openai-agents-sdk, openai-agents-sdk-desktop
    📝 OpenAI Agents SDK is a developer framework that orchestrates LLM agents, tools, and multi-agent handoffs in Python applications.

    README 摘要:
    Openai Agents Sdk - Multi-Agent Orchestration Framework for Windows 10/11
    ​
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    
    Openai Agents Sdk - agent orchestration, tool calling, multi-agent handoffs, Python agents
    
    Launch the Installer
    
      
        
          
          
        
      
    
    ## The user
    
    A backend engineer at a small logistics startup, four months into Openai Agents Sdk, building internal support bots that classify tickets, call the order database, and escalate to human queues.
    
    ## Opening question
    
    > Q: What does a normal day with Openai Agents Sdk actually look like for you?
    
    Most mornings are spent in a Python REPL or running `python -m asyncio` scripts against a scratch runner. The agent loop definition is where I live: one agent for triage, tools bound to it, then I watch the runner trace each tool call and handoff. Traces catch bad prompts before users do.
    
    ## On the workflow
    
    > Q: How do you start a new agent project?
    
    I start with the `Agent` definition and a hand-written list of tools, nothing else. A single triage agent gets three tools: lookup order, check refund policy, escalate. I define the instructions before touching any orchestration, because a bad instruction string is a bad multi-agent system no matter how clever the handoffs are.
    
    > Q: What does the middle of a session look like?
    
    Debugging handoffs, mostly. I run the same scenario repeatedly and read the runner trace to see which agent took over and why. When a tool errors, I check the schema first, then the docstring. Switching instructions between two agents mid-session is where most of my hours go, honestly.
    
    > Q: How do you finish and hand work off?
    
    I wire the final response into our FastAPI endpoint and add input guardrails before anything reaches the model. The trace from a full run goes into the PR description so reviewers see the handoff path. Guardrail tripwires get logged with a ticket ID, which keeps the on-call rotation happy.
    
    ## Hot takes
