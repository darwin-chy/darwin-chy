# Hi, I'm darwin-chy 👋

**Senior Audio & Signal Processing System Architect | 10+ Years Linux C++ | Embedded Acoustics & Edge AI**  
资深音频与信号处理系统架构师 | 10+年 Linux C++ 架构经验 | 嵌入式声学与端侧 AI 落地

Focused on bridging the gap between **acoustic physics** and **industrial-grade embedded systems**—from mathematical modeling and real-time DSP algorithms to low-latency C++ engines on edge hardware (ARM64 / NPU / NEON).  
专注于打通**声学物理建模**与**工业级嵌入式系统**的工程全链路——覆盖底层算法仿真、超低延迟实时 C++ 引擎及端侧异构算力（ARM64 / NPU / NEON）落地。

---

### 🛠️ Core Competencies / 核心技术栈

*   **Languages & Architecture:** Modern C/C++ (10+ yrs), Python, Lock-free Real-time Audio Pipelines, High-Concurrency System Architecture
*   **Acoustic & DSP Algorithms:** Active Noise Control (FxLMS / BMD-FxLMS), Phased-Array Beamforming (WFS / ACC / DAS), 3A (AEC / NS / DR), Spatial Audio (HRIR / HOA)
*   **Embedded & Edge AI:** Embedded Linux (ALSA / TDM), RK3576 (CPU NEON + NPU Heterogeneous Acceleration), Qualcomm Platforms, Demucs Real-time Stem Separation
*   **Tools & Frameworks:** JUCE, CMake, PyTorch / ONNX, Acoustic Measurement & Calibration

---

### 🚀 Featured Acoustic Engineering Matrix / 核心声学工程矩阵

> *Note: To respect IP boundaries, repositories below focus on personal research, architecture designs, C++ API interfaces, and benchmark reports.*  
> *注：以下仓库均聚焦个人算法研究、系统架构设计、脱敏 C++ 接口规范及实测性能报告。*

| Project / 项目 | Domain / 领域 | Core Highlights / 核心亮点 |
| :--- | :--- | :--- |
| **SpatialField-Architect-ANC**<br>*(In Progress)* | Digital Twin & ANC<br>声学数字孪生与主动降噪 | Closed-space acoustic modeling & Sim-to-Real ANC validation pipeline; ultra-low-latency C++ adaptive filtering engine.<br>封闭空间声场建模与 Sim-to-Real 主动降噪闭环；超低延迟 C++ 自适应滤波引擎。 |
| **EdgeAI-SpatialAudio-SDK**<br>*(In Progress)* | Edge AI & Spatial Audio<br>端侧 AI 分轨与空间渲染 | Real-time 6-stem AI audio separation (Demucs) & 7.1.4 / HRIR spatial rendering C++ SDK on RK3576 (RTF < 0.9 via NEON + NPU).<br>基于 RK3576（NEON + NPU 异构加速）的实时 6 轨 AI 分离与空间音频渲染 C++ SDK（RTF < 0.9）。 |
| **PhasedArray-DSP-Engine**<br>*(In Progress)* | Phased-Array & Real-time DSP<br>相控阵与多通道实时引擎 | Multi-channel synchronized Linux C++ convolution & routing architecture for WFS / ACC beamforming with click-free cross-fade.<br>面向 WFS / ACC 波束成形的 Linux C++ 多通道同步卷积与无爆音切换路由架构。 |

---

### 📚 Technical Writing & Engineering Notes / 技术笔记与工程博客

*   **[Acoustics-and-DSP-Notes](https://github.com/darwin-chy/Acoustics-and-DSP-Notes)** — 30+ technical notes, simulations, and embedded benchmarks covering spatial acoustics, ANC, speech front-end (3A), wavelet/vibration DSP, and applied deep learning.<br>持续更新的 30+ 篇声学与信号处理技术笔记、算法仿真及嵌入式实测记录，涵盖空间声场、主动降噪（ANC）、语音前端（3A）、小波/振动分析及深度学习实践。
    *   *Featured / 精选*：[Long FIR Partitioned Convolution on RK3576](https://github.com/darwin-chy/Acoustics-and-DSP-Notes/blob/main/acoustics/embedded_long_fir_partitioned_convolution.md) · [WFS / ACC / IWS Sound Zones](https://github.com/darwin-chy/Acoustics-and-DSP-Notes/blob/main/acoustics/spatial_wfs_acc_iws_sound_zones.md) · [Acoustic Simulation: GA / FEM / BEM](https://github.com/darwin-chy/Acoustics-and-DSP-Notes/blob/main/acoustics/sim_acoustic_ga_fem_bem.md) · [ANC Secondary Path Modeling](https://github.com/darwin-chy/Acoustics-and-DSP-Notes/blob/main/acoustics/anc_secondary_path_modeling.md)

---

### 📄 Publications & Research / 学术与研究方向

*   **Active Noise Control:** Research on improved FxLMS algorithms (BMD-FxLMS) with physical acoustic testbed verification (*SCI Manuscript Under Review / In Preparation*).
*   **AI + Spatial Audio:** Exploring real-time music stem separation combined with Higher-Order Ambisonics (HOA) for next-gen immersive audio rendering.