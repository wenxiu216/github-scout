📊 开源日报 — 2026-12-01
共发现 3 个新项目（已自动过滤历史记录）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#1  QuixiAI/nvdriver
    ⭐ 3267 stars  |  🍴 353 forks  |  💻 Rust  |  📅 2026-11-27
    🔗 https://github.com/QuixiAI/nvdriver
    📡 来源: 🚀 5天300+星
    📝 无描述

    README 摘要:
    # nvdriver
    
    **`nvdriver` (`nvidia_rs.ko`) is a clean-room, open-source `#** and **FBR-ROM/FBR-RAM-Downloader**.
    
    ---
    
    ## Why `nvdriver`?
    
    - **Drop-In Compatibility:** Runs unmodified `libcuda.so`, `libnvidia-ml.so`, `nvidia-smi`, `libnvidia-encode.so`, `libnvcuvid.so`, PyTorch, cuDNN, NCCL, and `llama.cpp` — plus unmodified stock `nvidia-uvm.ko` and `nvidia-modeset.ko` / `nvidia-drm.ko` via exact `CONFIG_MODVERSIONS` bridges.
    - **Unlocks Artificial Software Restrictions:** Removes NVIDIA's closed-driver product-tier and chipset gates — enabling **PCIe & Dynamic BAR1 P2P** (`RMDynBar1P2PEnable=1` + `RMDisableFeatureDisablement=1`, including optional PCIe P2P Atomics), **Resizable BAR1** by default, **Native Linux `dma-buf` + `P2PDMA` / GPUDirect RDMA**, unrestricted **NVENC** sessions/telemetry, **CMP Mining Card Full Compute Unlock** (`CMP 100-210`, `170HX`, `90HX`, `70HX`, `50HX`, `40HX`, `30HX`), **Ada Lovelace SM Speed-Select Tensor Unlock** (`unlock_ada_tensor=1`), **Unprivileged Hardware Profiling** (`unpriv_profiling=1` default for non-root `ncu`/`nsys`/CUPTI), **Zero-Reboot Dynamic ECC Toggle** (`disable_ecc=1`), and **vGPU / SR-IOV** without CPUID or GRID licensing timers.
    - **+26.2% Tesla V100 Memory Bandwidth Out of the Box (`1,041.7 GB/s` / `8.33 TB/s` on 8× V100):** Safely raises GV100 HBM2 clocks from the stock `877.5 MHz` cap to **`1107.0 MHz`** (`v100_hbm_ndiv=82`, V100S factory spec) with dynamic P0 boost (`1290 MHz` all-bin stable GPC / `1380 MHz` XBAR + 1 Hz thermal guard, `1425 MHz` configurable), live runtime-writable sysfs clocks (no module reload), per-partition lock verification, automatic rollback on error, and clean restore on unload — thanks to **arikamidotnet** and **FBR-ROM/FBR-RAM-Downloader**.
    - **Live Hardware Telemetry (`nvidia-smi` / NVML + Native Linux `/sys/class/hwmon`):** Exposes per-GPU Linux `hwmon` sensors (`temp1_input`, `power1_average`, `in0_input`, `gpc_clock_mhz`, `mem_clock_mhz`, `gpu_util_pct`, `mem_util_pct` for `lm-sensors`, `btop`, `nvtop`, and Prometheus `node_exporter`) alongside NVML/RMAPI telemetry (PROM BIT VBIOS version `88.00.80.00.01`, hardware `NV_PPWR_PMU_IDLE_COUNT` GPU & memory utilization counters `0x2080a097` / `0x20802087`, and PMGR I2C INA3221 power probe).
    - **x86_64 & ARM64 / SBC PCIe Support (`ARCH=arm64`):** Builds for both `x86_64-unknown-none` and `aarch64-unknown-none` (`-C target-feature=-neon,-fp-armv8`) with explicit non-coherent DMA cache sync (`dma_sync_single_for_cpu`/`device`)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#2  Loris-593/notebook-fan-control-windows
    ⭐ 1777 stars  |  🍴 1 forks  |  💻 C#  |  📅 2026-11-27
    🔗 https://github.com/Loris-593/notebook-fan-control-windows
    📡 来源: 🚀 5天300+星
    🏷️ c-sharp, computer, desktop-application, dotnet, fan-control, fan-speed-control, hardware, laptop, linux, mono
    📝 Free open-source Windows laptop fan control software with custom cooling profiles and notebook temperature management.

    README 摘要:
    **Notebook Fan Control is a free, open-source Windows laptop fan control application designed to help users manage cooling, customize fan speeds, and maintain better thermal performance.** Configure notebook-specific cooling profiles through a convenient graphical interface without needing command-line tools.
    
    ## ⬇️ Installation
    
    **Download the Windows application**
    
    1. Open the repository's Releases page.
    2. Download the latest release archive **`Notebook Fan Control for Windows 4.4.4.zip`**.
    3. Extract the archive into a folder of your choice.
    4. Keep **`Notebook Fan Control for Windows 4.4.4.exe`** and `libvlc.dll` together in that folder.
    5. Double-click **`Notebook Fan Control for Windows 4.4.4.exe`** to launch the application.
    
    ## ✨ Features
    
    - 🌬️ **Custom Fan Speed Control** — Adjust supported laptop cooling fans using configurable speed settings and hardware-specific control profiles.
    - 💻 **Laptop Model Compatibility** — Use dedicated hardware configurations to support different notebook manufacturers and models.
    - 🌡️ **Temperature Monitoring** — Keep track of available thermal sensor readings and understand your laptop's cooling behavior.
    - ⚙️ **Custom Cooling Profiles** — Configure fan behavior with adjustable parameters tailored to your notebook hardware.
    - 🔄 **Automatic Fan Regulation** — Apply supported automatic control strategies to respond to changing system temperatures.
    - 🛠️ **Hardware Configuration Management** — Organize, customize, and maintain notebook-specific fan control configurations.
    - 🖥️ **Windows Desktop Interface** — Manage cooling settings through a straightforward graphical application instead of a command-line workflow.
    
    ## 🖼️ Overview
    
    The application brings notebook cooling configuration and fan management together in one desktop experience.
    
    ### Designed for practical laptop cooling
    
    | Capability | Description |
    |---|---|
    | Fan management | Configure supported fan control parameters |
    | Cooling profiles | Select and customize hardware profiles |
    | Temperature data | Review available thermal information |
    | Hardware support | Use configurations for compatible notebook models |
    | Desktop operation | Manage settings through a graphical interface |
    
    **Compatibility note:** Fan control depends on the laptop's embedded controller, firmware, hardware implementation, and available configuration. Not every notebook supports direct fan speed adjustment.
    
    ## 🚀 Usage
    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#3  leaf7684/windows-modern-media-player
    ⭐ 1692 stars  |  🍴 0 forks  |  💻 C#  |  📅 2026-11-27
    🔗 https://github.com/leaf7684/windows-modern-media-player
    📡 来源: 🚀 5天300+星
    🏷️ audio-player, chromecast, csharp, desktop-app, dotnet, libvlc, libvlcsharp, media-player, multimedia, open-source
    📝 Free open-source Windows media player with VLC playback, video streaming, subtitles and picture-in-picture.

    README 摘要:
    **Modern Windows Media Player is a free, open-source video and audio player for Windows 10 and Windows 11.** Built around VLC playback technology and a clean Windows interface, it makes watching movies, listening to music, streaming network media, and managing playback simple — without requiring a command line.
    
    ## ⬇️ Installation
    
    **Download the Windows application**
    
    1. Open the repository's Releases page.
    2. Download the latest release archive **`Modern Windows Media Player 4.4.5.zip`**.
    3. Extract the archive into a folder of your choice.
    4. Keep **`Modern Windows Media Player 4.4.5.exe`** and `libvlc.dll` together in that folder.
    5. Double-click **`Modern Windows Media Player 4.4.5.exe`** to launch the application.
    
    ## ✨ Features
    
    Everything you need for a comfortable desktop media playback experience.
    
    - 🎬 **Universal Video Playback** — Play a wide variety of video formats using the powerful VLC-based media engine.
    - 🎵 **Audio File Support** — Enjoy music and audio files with convenient playback controls and an intuitive interface.
    - 🪟 **Modern Windows Interface** — Experience a clean, Fluent-inspired desktop design with layouts adapted to different screen sizes.
    - 📺 **Picture-in-Picture Mode** — Keep videos visible in a compact floating player while working in other applications.
    - 🌐 **Network Media Streaming** — Browse supported network locations and play media stored on other devices.
    - 📡 **Chromecast Support** — Send compatible media to supported Chromecast devices for playback on a larger screen.
    - ⌨️ **Keyboard Shortcuts** — Control playback, volume, seeking, and window size using convenient keyboard commands.
    - 👆 **Touch and Gesture Controls** — Navigate playback and adjust volume using intuitive touch-friendly interactions.
    - 📸 **Video Frame Capture** — Save individual video frames as image files directly from the player.
    - 📐 **Flexible Window Sizing** — Adjust the playback window quickly with dedicated keyboard shortcuts.
    - 🎞️ **Subtitle Support** — Enjoy supported subtitle tracks and a more accessible viewing experience.
    - ⚡ **Hardware-Accelerated Playback** — Benefit from supported video acceleration capabilities offered by the underlying playback platform.
    
    ## 🖼️ Overview
    
    A desktop media experience designed to keep playback controls accessible without getting in the way of your content.
    
    ### A player for everyday media
    
    Whether you are watching downloaded movies, browsing personal video collections, listening to music,
