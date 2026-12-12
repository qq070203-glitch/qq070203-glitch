<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="Weng Zihao — Linux Systems & Real-Time Audio/Video" src="./assets/banner-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/qq070203-glitch/rt_av_engine">
    <img src="https://img.shields.io/badge/Flagship-rt__av__engine-0969da?style=flat-square&logo=github&logoColor=white" alt="Flagship Project">
  </a>
  <a href="mailto:qq070203@gmail.com">
    <img src="https://img.shields.io/badge/Email-qq070203%40gmail.com-1f2937?style=flat-square&logo=gmail&logoColor=white" alt="Email">
  </a>
  <img src="https://img.shields.io/badge/Focus-Linux%20%C2%B7%20C%2FC%2B%2B14%20%C2%B7%20RTC-1f2937?style=flat-square" alt="Focus">
</p>

---

### About / 个人简介

Undergraduate developer focusing on **Linux user-space systems programming** and **real-time audio/video transmission** in **C / Modern C++14**. Passionate about low-latency network protocols, thread-safe media buffering, and memory-safe systems engineering.

专注于 **Linux 用户态系统编程** 与 **实时音视频传输**（**C / 现代 C++14**），关注低延迟网络协议、线程安全媒体缓冲与内存安全工程实践。目前正持续打磨开源音视频传输引擎并准备 Linux C/C++ 与音视频方向实习。

---

### Featured Project / 核心项目 — [`rt_av_engine`](https://github.com/qq070203-glitch/rt_av_engine)

<p>
  <img src="https://img.shields.io/github/v/tag/qq070203-glitch/rt_av_engine?style=flat-square&color=0969da&label=Version" alt="Version">
  <img src="https://img.shields.io/github/last-commit/qq070203-glitch/rt_av_engine?style=flat-square&color=1f2937&label=Last%20Commit" alt="Last Commit">
  <img src="https://img.shields.io/badge/Valgrind-0%20leaks%20%7C%200%20errors-1a7f37?style=flat-square" alt="Valgrind Clean">
  <img src="https://img.shields.io/badge/Weak--Net%20Playback-92%25%20%E2%86%92%2099%25-0969da?style=flat-square" alt="Weak-Net Playback">
</p>

A modular **Linux real-time audio transmission engine** built with a C / C++14 hybrid architecture — designed for predictable low-latency streaming and weak-network resilience.

| Dimension / 维度 | Engineering Highlights / 工程亮点 |
| :--- | :--- |
| **Architecture / 架构** | 4-layer decoupled design (`protocol` · `transport` · `buffer` · `io`); **TCP (`epoll`)** control signaling separated from **UDP** 20ms PCM media frames |
| **Resilience / 抗弱网** | Thread-safe C++14 ring **Jitter Buffer** (`O(1)` reorder + PLC silence concealment) + **NACK** retransmission + RAII (`SocketGuard`) |
| **Benchmark / 量化实测** | Under `--chaos` weak-net (5% loss + 60–100ms jitter, 100ms buffer): valid playback rate improved **`92.0% → 99.0%`** (**`-87.5%`** silence dropouts) |
| **Playback & QA / 验证** | Real-time **ALSA (`libasound`)** playback (`0` underruns) · Verified by **Valgrind** with **`0 bytes leaked / 0 errors`** |

**Evolution / 演进路线**：`v1.0` Pure C Loop + Ring Jitter Buffer + ALSA → **`v2.0` C++14 + RAII + NACK** → `v3.0` H.264 Video + A/V Sync + RTSP

---

### Tech Stack / 技术栈

| Category / 分类 | Technologies / 工具与技术 |
| :--- | :--- |
| **Languages** | ![C](https://img.shields.io/badge/C-161b22?style=flat-square&logo=c&logoColor=A8B9CC) ![C++14](https://img.shields.io/badge/C%2B%2B14-161b22?style=flat-square&logo=cplusplus&logoColor=00599C) ![Bash](https://img.shields.io/badge/Bash-161b22?style=flat-square&logo=gnubash&logoColor=white) ![Makefile](https://img.shields.io/badge/Makefile-161b22?style=flat-square&logo=gnu&logoColor=white) |
| **Systems & Media** | ![Linux](https://img.shields.io/badge/Linux-21262d?style=flat-square&logo=linux&logoColor=FCC624) ![POSIX / pthread](https://img.shields.io/badge/POSIX%20%2F%20pthread-21262d?style=flat-square) ![epoll](https://img.shields.io/badge/epoll-21262d?style=flat-square) ![TCP / UDP](https://img.shields.io/badge/TCP%20%2F%20UDP-21262d?style=flat-square) ![ALSA](https://img.shields.io/badge/ALSA%20(libasound)-21262d?style=flat-square) |
| **Toolchain & Debug** | ![GCC / G++](https://img.shields.io/badge/GCC%20%2F%20G%2B%2B-161b22?style=flat-square&logo=gnu&logoColor=white) ![GDB](https://img.shields.io/badge/GDB-161b22?style=flat-square) ![Valgrind](https://img.shields.io/badge/Valgrind-161b22?style=flat-square) ![strace](https://img.shields.io/badge/strace-161b22?style=flat-square) ![Git](https://img.shields.io/badge/Git-161b22?style=flat-square&logo=git&logoColor=F05032) |
| **Exploring / Roadmap** | ![Opus](https://img.shields.io/badge/Opus-21262d?style=flat-square) ![FFmpeg](https://img.shields.io/badge/FFmpeg-21262d?style=flat-square&logo=ffmpeg&logoColor=007808) ![H.264](https://img.shields.io/badge/H.264-21262d?style=flat-square) ![RTP / RTCP / RTSP](https://img.shields.io/badge/RTP%20%2F%20RTCP%20%2F%20RTSP-21262d?style=flat-square) ![WebRTC](https://img.shields.io/badge/WebRTC-21262d?style=flat-square&logo=webrtc&logoColor=white) |

---

### Current Focus / 近期聚焦

- **Media Engine / 引擎演进**：Integrating **Opus** audio compression, adaptive Jitter Buffer depth control, and **RTP/RTCP** telemetry into `rt_av_engine`
- **Systems Fundamentals / 底层夯实**：Deepening Linux concurrency, `epoll` ET/LT internals, and C/C++ memory & lock-free patterns
- **Opportunities / 实习方向**：Open to **2027 Linux C/C++ Systems** & **Real-Time Audio/Video (RTC)** internships

<!--
Optional GitHub Stats Card (uncomment once you have more repositories & stars):
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=qq070203-glitch&show_icons=true&theme=transparent&hide_border=true" height="165" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=qq070203-glitch&layout=compact&theme=transparent&hide_border=true" height="165" alt="Top Languages" />
</p>
-->
