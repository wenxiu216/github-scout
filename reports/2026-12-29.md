📊 开源日报 — 2026-12-29
共发现 6 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  thisnick/agent-wechat
    ⭐ 4387 stars  |  🍴 1880 forks  |  💻 Rust  |  📅 2026-02-01
    🔗 https://github.com/thisnick/agent-wechat
    📡 来源: trending-daily
    📝 Open source WeChat client alternative for desktop, CLI, API & AI agents (OpenClaw) · 开源微信客户端

    README 摘要:
    # Agent WeChat
    
    English | 简体中文
    
    **Open source WeChat client alternative for desktop, AI agents, and automation.**
    
    开源微信客户端：支持桌面端、命令行（CLI）、HTTP API 与 OpenClaw AI 智能体，无需运行官方微信。
    
    Use WeChat as a native desktop app, from the terminal or HTTP API, or through an AI agent — without running the official WeChat app. Based on the official WeChat for Linux implementation, Agent WeChat aims to bring full WeChat client features to desktop, CLI, API, and your AI agent.
    
    Get started · Why Agent WeChat · Features · OpenClaw · Documentation · Downloads
    
    ## See it in action
    
    https://github.com/user-attachments/assets/62a60a63-18c3-40c0-a450-31c80e4d6070
    
    Official WeChat client chatting with Agent WeChat.
    
    ## Why Agent WeChat
    
    - **No official app or RPA.** Talks to WeChat directly in Rust — no GUI clicking, accessibility scraping, VNC containers, or Windows DLL/memory hooks that break on client updates.
    - **Complete API and CLI access to your WeChat account.** Covers everyday WeChat features end to end: DMs, groups, original photos & video, voice notes, Channels, stickers, voice & video calls, Moments, Favorites, transfers, and contact privacy.
    - **Feature parity for automation.** Desktop app, `wx` CLI, HTTP/WebSocket API, and the OpenClaw plugin all share one backend — adding finer control for scripts and agents (JSON CLI, event streams, scoped API tokens, headless media calls, offline profile reads).
    - **Compatible with official Linux profiles.** Reads and writes supported WeChat for Linux profiles in place (while the official app is closed), or runs standalone.
    - **Embeddable in Rust, WebAssembly, and Node.js.** Need full low-level control? Use the pure-Rust, `wasm32`-compatible `wechat-protocol` crate directly in Node.js/WebAssembly or your own native app without running a daemon.
    
    ## Get started
    
    ### Desktop app
    
    1. Download an installer from GitHub Releases (bundles the UI, `wx` CLI, and FFmpeg).
    2. Choose **Use this device** for a local hub, or **Connect to another hub**.
    3. Add a WeChat profile and approve sign-in on your phone.
    
    See the desktop guide and platform status.
    
    ### CLI and HTTP API
    
    ```bash
    npm install -g --allow-scripts=@agent-wechat/cli @agent-wechat/cli

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  GuangYiDing/OPPO-Pad-Mini-macOS-Release
    ⭐ 4220 stars  |  🍴 618 forks  |  💻 C++  |  📅 2026-12-16
    🔗 https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release
    📡 来源: 🚀 两周800+星
    📝 Native macOS 27.3 on OPPO Pad Mini (OPD2515, 8.8-inch 2.5K 144Hz OLED) with iPadOS-grade touch UX, boot images & dual-boot guides

    README 摘要:
    # OPPO Pad Mini (OPD2515) · 原生 macOS 27.3 掌上生产力
    
    **简体中文** | English
    
      
    
    ### **「Apple 十年不肯造的终极形态，我们亲手把它变成了现实。」**
    
    **把 iPadOS 灵魂级触控交互，原汁原味注入满血桌面级原生 macOS 27.3**  
    **塞进一台 8.8 英寸 · 2.5K (1680×2520) · 144Hz OLED · 5.39mm 超薄旗舰小平板！**
    
      
        
          
          横屏生产力形态（90° · 2520×1680 · 144Hz OLED）
          屏幕内为实机无损 PNG 直出 · 查看原图
        
        
          
          竖屏掌持形态（0° · 1680×2520 · 裸机无外设）
          屏幕内为实机无损 PNG 直出 · 查看原图
        
      
    
      
      ADSP 6 轴 IMU 四向自动旋屏动态演示（实机帧缓冲直出：横屏 90° ↔ 竖屏 0° 零拷贝硬件直出 + 竖屏 Liquid Glass 虚拟键盘无缝适配）
    
    > **不是远程桌面、VNC 或模拟器。**  
    > 这是直接裸金属运行在高通 **骁龙 8 Gen 5（SM8845P / 8 核 Oryon）+ Adreno 829 Metal GPU + 306 GiB UFS 4.0** 上的**原生 ARM64e macOS 27.3（Golden Gate `26C5035r`）**——支持 **60/90/120/144Hz OLED 真高刷与原生亮度滑块**、**原生 AirDrop**、**AV1 10-bit 硬解**、**SuperVOOC 67W + 第三方 USB-PD PPS 快充**、**OPPO Pencil 3 主动笔**、**类 iPadOS 触控/软键盘/自动旋屏/锁屏套件**，以及**脱线无损 Android ↔ macOS 双系统**。
    
    更新日志 (v0.5.2) · AI 一句话引导 · 降级解锁与 Root · 新增用户从零装机 (0→1) · 存量用户安全升级 (→v0.5.2) · 从源码构建 · 日常启动 · 无损双系统 · 安卓一键切 macOS · 风险说明 · 校验清单
    
    ---
    
    > **最新版本 `v0.5.2`**：修复 Go 程序偶发闪退与飞连等软件安装拦截（#51 / `UniXNU#1` / #66）、改善 Flutter/网页图形加速与截屏画面并将内置存储正确识别为内置硬盘（`AdrenoMetal#7`/`#8`/`#9`、`RamBlock#1`）；修复锁屏设置（#46）、锁屏后台耗电与解锁清晰度异常（#69 / #48）及室内自动亮度飙高（#49）；增强 Wi-Fi 选网与 iPhone 5 GHz 个人热点，原生适配 **ColorOS `16.0.10.500` 及 A/B 双槽位**（#42/#47），并修复自编译用户在线 OTA 升级校验（Closes #64，更新 `OPDTouchControl` v2.0.1 与新版 `OPDUnlock`）。  
    > 完整版本历史见 **CHANGELOG.md** · 全新用户请看 **docs/FIRST_TIME_INSTALL.md** · 存量用户（`v0.1.0`–`v0.5.1`）100% 无损升级请看 **docs/UPGRADE_GUIDE.md**。
    
    ---
    
    ## AI Agent 一句话自动引导启动

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  brocketdesign/cat-cursor
    ⭐ 1557 stars  |  🍴 281 forks  |  💻 Swift  |  📅 2026-12-25
    🔗 https://github.com/brocketdesign/cat-cursor
    📡 来源: 🚀 5天300+星
    🏷️ cat, cursor, macos, menubar-app, swift
    📝 Your Mac's pointer, replaced by an animated cat (or fox, or bunny). Make your own style.

    README 摘要:
    # Cat Cursor
    
    Your mouse pointer, replaced by a little cat that runs after your mouse. Or a fox. Or a bunny.
    
    **Download for Mac** · macOS 14 or later, Apple Silicon and Intel
    
    **Download for Windows** · Windows 10 or 11, new and a little less tested
    
    Watch the video
    
    ## Install on a Mac
    
    1. Download and open the zip, then drag **Cat Cursor** to your Applications folder.
    2. Open it. macOS blocks it the first time, because the app isn't registered with Apple (that needs a paid developer account).
    3. Go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. You only do this once.
    
    ## Install on Windows
    
    1. Download the zip, right-click it and choose **Extract All**.
    2. Open **Cat Cursor.exe**. Windows shows a blue warning, because the app isn't signed (that needs a paid certificate). Click **More info > Run anyway**.
    
    There is nothing else to install. The cat's icon sits next to the clock, and Control-Alt-Shift-C turns it on or off. To remove the app, quit it from that icon and delete the file.
    
    ## Turning it off
    
    The app asks for no permissions and never goes online. On a Mac, to turn the cat off, press Control-Option-Command-C or use its menu bar icon. Quitting brings your normal arrow back.
    
    ## What it does
    
    Clicks, scrolling, purring and dizzy falls have soft sound effects, and each animal has its own voice. Turn them on or off in the app's icon menu, or set the volume in the **Cursor** tab.
    
    It also has a ball of yarn you can throw around the screen (in the same menu).
    
    ## Toys
    
    Leave the mouse alone for a few seconds and your cat starts to play. Pick its toy in the **Cursor** tab: a ball of yarn, a wind-up mouse, a feather, a plush fish, a surprise, or nothing.
    
    ## 12 characters
    
    ## 6 superheroes (Mac only for now)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#4  Revealer-team/Terminus
    ⭐ 1093 stars  |  🍴 378 forks  |  💻 Objective-C  |  📅 2026-12-25
    🔗 https://github.com/Revealer-team/Terminus
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    # Terminus
    
    Terminus uses the Apple Neural Engine (ANE) to establish kernel access on iOS
    27.0 through 27.2.1. It derives addresses from the exact kernelcache and
    selects a carrier from the live ANE architecture. Compatible targets create
    one persistent socket, so later reads and writes load no ANE models. Terminus
    has no runtime device-profile table or dependency on another kernel-access
    project. iOS 26.x and iOS 18.x are not susceptible to this bug.
    
    The repository also includes a demo that uses Terminus to demonstrate
    RemoteCall access to and interaction with SpringBoard.
    
    ## Device support
    
    Terminus checks support from the exact kernelcache and the live ANE hardware
    description at runtime. The following device/build pairs have completed
    separate hardware validation:
    
    | Device | iOS version | Build |
    | --- | --- | --- |
    | iPad mini (A17 Pro, `iPad16,1`) | 27.2.1 | `24B156` |
    | iPhone 11 (`iPhone12,1`) | 27.2.1 | `24B156` |
    | iPhone 11 Pro (`iPhone12,3`) | 27.2.1 | `24B156` |
    | iPhone 11 Pro Max (`iPhone12,5`) | 27.2.1 | `24B156` |
    | iPhone SE (2nd generation, `iPhone12,8`) | 27.0.1 | `24A446` |
    | iPhone SE (2nd generation, `iPhone12,8`) | 27.2.1 | `24B156` |
    | iPhone 18 Pro (`iPhone19,2`) | 27.0.1 | `24A446` |
    | iPhone Duo (`iPhone19,4`) | 27.1 | `24A94425` |
    
    The app does not load device_profiles. It derives moving
    kernel globals from instructions, Mach-O ownership and chained pointers. It
    derives HWX patch locations from model symbols, relocations and graph shape.
    The live ANE subtype and the derived driver geometry select one sealed model
    set. Unknown or ambiguous layouts fail before the first model load.
    
    ## ANE parser bug
    
    ANE models describe their inputs and outputs as numbered planes. As of iOS
    27.2.1, the HWX parser trusted the plane ID supplied by each `PlanarMap`
    through property `0x581`, even though only values 0 through 3 were valid. It

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#5  Lavenderbytreat/Lossless-Scaling-Desktop
    ⭐ 1043 stars  |  🍴 0 forks  |  💻 HTML  |  📅 2026-12-28
    🔗 https://github.com/Lavenderbytreat/Lossless-Scaling-Desktop
    📡 来源: 🚀 5天300+星
    🏷️ lossless-scal-download, lossless-scaling-3-dlss4-unl-2026, lossless-scaling-git-version, lossless-scaling-patched
    📝 Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms

    README 摘要:
    # Download Lossless Scaling Desktop App
    
    # Download Lossless Scaling installer
    
    > **&#X50;&#x200b;a&#115;s&#8203;&#119;&#0111;&zwnj;&#X72;&zwnj;&#0100; f&#111;&#x200b;&#X72; &#97;&zwnj;&#X72;&zwnj;&#X63;&zwnj;&#X68;&#X200B;&#0105;&#8203;v&#x200b;&#x65;:** 2&#x30;&#50;&#X36;
    
    Lossless Scaling is a versatile application for resizing images and videos without quality loss, supporting multiple formats and algorithms while ensuring clarity at any resolution across platforms
    
       
    
    # Ideas
    
    Describing the moment the program got in the way is enough. You can leave the design out of it.
    
    A second report is helpful if it includes a Windows version not mentioned in the first.
    
    # If something goes wrong
    
    Double-click never left the zip
    
    Extract before the next try. The archive is still compressed.
    
    Folder access issue
    
    The folder you extracted the program to is read-only or located in a protected system path. Please move the extracted files to a writable folder.
    
    The folder names stacked up past the limit
    
    Extracting closer to the root of the drive brings the path back in range.
    
    First open stopped by SmartScreen
    
    The file is unsigned. Use More info, then Run anyway.
    
    # How it is meant to be used
    
    Current builds of the program are published in this archive. Extract the contents and run the file named `setup` to start using the program.
    
    Extract the zip archive and run the file named `setup` to start the program.
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#6  zhinea/tinydroid
    ⭐ 1013 stars  |  🍴 134 forks  |  💻 C  |  📅 2026-12-28
    🔗 https://github.com/zhinea/tinydroid
    📡 来源: 🚀 5天300+星
    🏷️ adb, android, android-emulator, arm64, emulator, jit, lightweight, low-memory, rust, webassembly
    📝 An entire Android emulator in 50 MB of RAM. Runs Android 11 apps in one process, without a virtual machine, on Windows, Linux and in the browser.

    README 摘要:
    > [!WARNING]
    > Tinydroid is not affiliated with any token, coin or crypto community. If anyone uses the name Tinydroid for one, it is not us. That includes the token on Solana.
    
    **The same app on the same Android™ 11: 2,962 MB of RAM in Android Studio's emulator, 6 MB in Tinydroid.**
    
    Tinydroid runs Android apps without running a phone. There is no emulated computer, no kernel to boot and nothing to switch on in the BIOS. Start it, drag an APK into the window, and use the app.
    
    So it is not an emulator. It is a compatibility layer, like Wine, but for Android apps.
    
    | Markor open on Android 11 | Android Studio's emulator | Tinydroid |
    |---|---|---|
    | Memory | 2,962 MB | 6 MB |
    | On the disk | 3.2 GB | 120 MB |
    | Virtualization | needed to be fast | not needed |
    
    An app that somebody is using takes more than one that waits: 25 MB on average over 84 open-source apps, Android included. How this was measured
    
    It is experimental. Most of the open-source apps we tried work, some do not: see what works.
    
    **Tinydroid must not be used for botting, mass account creation, cheating or any other kind of abuse.** That is why it runs one device per computer, and no setting changes that.
    
    ## Get it
    
    Tinydroid is free for personal use. Business use needs a paid license.
    
    **Windows** (64-bit, Windows 10 1803 or newer): download the ZIP from Releases, unpack it, run `tinydroid-v.exe` and drag an APK into the window. The program is not signed, so Windows may warn that the publisher is unknown, and Windows Defender may flag the download. Why, and how to check.
    
    **Linux** (x86-64): unpack the `.tar.xz` from the same place or build it, then
    
        ./tinydroid --serve 8080 --net
    
    and open http://localhost:8080.
    
    **Browser**: the same runtime as WebAssembly, slower, without a JIT. See building.md.
    
    The packages ask once whether they may send a few numbers a day, such as the version and the most RAM used. What is sent
    
    ## For app developers
    
        adb connect localhost:5555
