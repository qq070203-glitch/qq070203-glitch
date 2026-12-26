<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="Weng Zihao — Embedded Linux & Real-Time Audio/Video" src="./assets/banner-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/qq070203-glitch/rk3576_edge_vision">
    <img src="https://img.shields.io/badge/Edge%20Vision-rk3576__edge__vision-2563eb?style=flat-square&logo=github&logoColor=white" alt="rk3576_edge_vision">
  </a>
  <a href="https://github.com/qq070203-glitch/rk3576_ipc_ota">
    <img src="https://img.shields.io/badge/IPC%20%26%20OTA-rk3576__ipc__ota-0d9488?style=flat-square&logo=github&logoColor=white" alt="rk3576_ipc_ota">
  </a>
  <a href="https://github.com/qq070203-glitch/rt_av_engine">
    <img src="https://img.shields.io/badge/RTC%20Engine-rt__av__engine-0969da?style=flat-square&logo=github&logoColor=white" alt="rt_av_engine">
  </a>
  <a href="mailto:qq070203@gmail.com">
    <img src="https://img.shields.io/badge/Email-qq070203%40gmail.com-1f2937?style=flat-square&logo=gmail&logoColor=white" alt="Email">
  </a>
</p>

---

### About / 个人简介

Undergraduate developer focusing on **Embedded Linux C/C++ systems engineering** and **real-time audio/video pipelines** — from **V4L2 / DMA-BUF zero-copy** and **dual-core NPU inference** on RK3576 hardware to **lock-free shared-memory IPC**, **hardware watchdogs**, **atomic A/B OTA**, and **weak-network RTC streaming**.

专注于 **嵌入式 Linux C/C++ 系统开发** 与 **实时音视频链路**，在 RK3576 真机上完整落地 **零拷贝视频流水线、双核 NPU 动态 ROI、无锁共享内存总线、硬件看门狗假死自愈、应用层 A/B 增量 OTA** 及 **弱网音频传输引擎**。

---

### Featured Projects / 核心项目矩阵

| Project / 项目 | Domain / 定位 | Verified Highlights / 真机量化亮点 |
| :--- | :--- | :--- |
| [**`rk3576_edge_vision`**](https://github.com/qq070203-glitch/rk3576_edge_vision) | **C++17 · RK3576 Edge Vision**<br>零拷贝视觉终端与音画同步 | `1080p@30` DMA-BUF 零拷贝（较单跳 `memcpy` CPU **`-8.98 pp`**）· 双核 RKNN `zc_io_mem=1`（P99 **`29.19 ms`**）· **12h** 联合长稳 `0 hang` / `H08–H12` `66,516 KB` 恒定 · `\|A/V off\|` max **`2.101 ms`** · **20/20** 物理拔电通过 |
| [**`rk3576_ipc_ota`**](https://github.com/qq070203-glitch/rk3576_ipc_ota) | **C11 · Lock-Free IPC & OTA**<br>控制面总线、看门狗与升级 | `libipc_bus.so`（Seqlock + CRC32）：`1 KB` P99 **`0.65 µs`**、峰值 **`5.03 GB/s`**、`SIGKILL` **`0 µs`** 零死锁 · `5,022 ms` 假死自愈 · HTTPS Range + `bsdiff` + `Ed25519`（切换 **`33.67 ms`**、回滚 **`~1.2 s`**）· 12h Daemon 恒定 **`832 KB / 9 FDs`** |
| [**`rt_av_engine`**](https://github.com/qq070203-glitch/rt_av_engine) | **C / C++14 · RTC Audio**<br>实时音频传输与抗弱网引擎 | 4 层解耦（`epoll` TCP 信令 + UDP 20ms PCM）· 线程安全环形 Jitter Buffer + PLC + NACK · 弱网有效播放率 **`92.0% → 99.0%`** · Valgrind **`0 leaks / 0 errors`** |

> **`rk3576_edge_vision` + `rk3576_ipc_ota`** 构成一套双进程强联动闭环（逐字节共享 `ipc_schema.h` ABI v2.0）：数据面零拷贝视觉流水线实时上报心跳与延迟指标，控制面 `edge_daemon` 负责硬件 `/dev/watchdog` 喂狗、假死黑匣子自愈与 30 s OTA 健康试用自动回滚。

---

### Tech Stack / 技术栈

| Category / 分类 | Technologies / 工具与技术 |
| :--- | :--- |
| **Languages** | ![C](https://img.shields.io/badge/C11-161b22?style=flat-square&logo=c&logoColor=A8B9CC) ![C++17](https://img.shields.io/badge/C%2B%2B14%2F17-161b22?style=flat-square&logo=cplusplus&logoColor=00599C) ![Python](https://img.shields.io/badge/Python-161b22?style=flat-square&logo=python&logoColor=3776AB) ![CMake](https://img.shields.io/badge/CMake-161b22?style=flat-square&logo=cmake&logoColor=064F8C) ![Bash](https://img.shields.io/badge/Bash-161b22?style=flat-square&logo=gnubash&logoColor=white) |
| **Embedded & Media** | ![Linux](https://img.shields.io/badge/Linux%206.x-21262d?style=flat-square&logo=linux&logoColor=FCC624) ![V4L2 / DMA-BUF](https://img.shields.io/badge/V4L2%20%2F%20DMA--BUF-21262d?style=flat-square) ![RK MPP / RGA / RKNN](https://img.shields.io/badge/RK%20MPP%20%2F%20RGA%20%2F%20RKNN-21262d?style=flat-square) ![FFmpeg](https://img.shields.io/badge/FFmpeg-21262d?style=flat-square&logo=ffmpeg&logoColor=007808) ![ZLMediaKit](https://img.shields.io/badge/ZLMediaKit-21262d?style=flat-square) ![ALSA](https://img.shields.io/badge/ALSA%20(libasound)-21262d?style=flat-square) |
| **Systems & Security** | ![epoll / signalfd](https://img.shields.io/badge/epoll%20%2F%20signalfd-21262d?style=flat-square) ![Seqlock SHM](https://img.shields.io/badge/Lock--Free%20Seqlock%20SHM-21262d?style=flat-square) ![Watchdog](https://img.shields.io/badge/%2Fdev%2Fwatchdog-21262d?style=flat-square) ![OpenSSL Ed25519](https://img.shields.io/badge/OpenSSL%20Ed25519-21262d?style=flat-square) ![libcurl](https://img.shields.io/badge/libcurl%20Range-21262d?style=flat-square) ![systemd](https://img.shields.io/badge/systemd-21262d?style=flat-square) |
| **QA & Tooling** | ![ASan / UBSan / TSan](https://img.shields.io/badge/ASan%20%2F%20UBSan%20%2F%20TSan-161b22?style=flat-square) ![Valgrind](https://img.shields.io/badge/Valgrind-161b22?style=flat-square) ![GDB](https://img.shields.io/badge/GDB-161b22?style=flat-square) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-161b22?style=flat-square&logo=githubactions&logoColor=2088FF) ![Git](https://img.shields.io/badge/Git-161b22?style=flat-square&logo=git&logoColor=F05032) |

---

### Current Focus / 近期聚焦

- **Embedded Linux & Edge AI**：持续完善 RK3576 双项目测试基建（`GoogleTest` 迁移、动态多目标 ROI 码率曲线补测）
- **Media Engine / 引擎演进**：`rt_av_engine` 集成 **Opus** 压缩、自适应 Jitter Buffer 与 **RTP/RTCP** 遥测
- **Opportunities / 求职方向**：Open to **2027 Embedded Linux C/C++** & **Real-Time Audio/Video (RTC)** internships / campus roles
