# SerumForge — One-Shot to Editable Xfer Serum 2 Presets

<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.0.0-2de2e6?style=flat-square" alt="Version v1.0.0" />
  <img src="https://img.shields.io/badge/Download-macOS%20%7C%20Windows-2de2e6?style=flat-square" alt="Download SerumForge v1.0.0" />
  <img src="https://img.shields.io/badge/App-Standalone%20Desktop%20App-38bdf8?style=flat-square" alt="Standalone Desktop App" />
  <img src="https://img.shields.io/badge/Platform-macOS%20ARM64%2FIntel%20%7C%20Windows%20x64%2FARM64-34d399?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Processing-100%25%20Local%20DSP-e59a4b?style=flat-square" alt="100% Local DSP" />
</p>

**English** · [Tiếng Việt](#tiếng-việt)

**SerumForge (`v1.0.0`)** is a lightweight native C++20 **standalone desktop app** for **macOS** and **Windows** that turns any audio one-shot into **5 editable `.SerumPreset` variants** for **Xfer Serum 2 (`v2.1.5+`)**.

All audio analysis, wavetable extraction, sinusoidal-transient-noise (STN) decomposition, and patch generation run **100% locally on your machine** — zero raw audio upload, zero cloud rendering queues, and instant drag-and-drop workflow straight into Serum 2.

> **Official site & account portal:** [sickcode.vn/serumforge](https://sickcode.vn/serumforge) · Source code is maintained in a private repository. Release artifacts in this repo are verified by SerumForge's in-app updater using Ed25519-signed `SF-UPD-V1` manifests and SHA-256 checksums.

---

## What's New in `v1.0.0`

* **5 Editable Synthesis Variants:** Drop any one-shot WAV/AIFF/FLAC/MP3/M4A/OGG and immediately receive 5 distinct `.SerumPreset` variations (`Pure Synth SMS+`, `EDM RAG Synth`, `FM Dual-Warp`, `Sample Stereo`, `Granular`).
* **Auto Tune Key → C + Original-Pitch A/B:** Automatically detects root pitch and tunes playable presets to **C** so you can play chords and melodies straight on the built-in piano keyboard — while keeping a dedicated **Preview Resynth** at original pitch for instant honest A/B checking.
* **Live Serum 2 Refine (PRO):** Renders candidates directly through your installed **Xfer Serum 2** (AUv2 / VST3) to refine patch likeness toward the original one-shot, with `Undo Refine` and `Cancel`.
* **Batch Convert:** Convert whole folders of one-shots (PRO) into editable `.SerumPreset` patches locally in seconds.
* **Lightweight Standalone-Only Installers:** Ships strictly as a clean standalone desktop app (**no extra DAW plugin clutter**) for **macOS Apple Silicon (`ARM64`)**, **macOS Intel (`x86_64`)**, **Windows `x64`**, and **Windows `ARM64`**, with zero `.NET` / `VC++ Redistributable` dependency on Windows.
* **Clean Trial & PRO Licensing + Hardened Transport:** Online-verified **7-day Trial** (`2 samples / UTC day`, **export included**) and perpetual **PRO** license with **72-hour offline grace**, `6-hour` background heartbeat + open/exit sync, **full-chain TLS SPKI pinning**, and **encrypted in-RAM UI bundle** (zero loose `ui_web/` files).

---

## Why SerumForge?

| Feature | **SerumForge `v1.0.0` (Standalone App)** | Manual Sound Design | Cloud AI Audio-to-Synth Tools |
|---|---|---|---|
| **Audio Privacy** | **100% local C++20 DSP** (zero upload) | Local | Uploads raw audio to remote servers |
| **Output Format** | **Editable `.SerumPreset` (Serum 2 `v2.1.5+`)** | Editable | Often static audio or limited params |
| **Variants per Drop** | **5 synthesis modes** simultaneously | 1 manual patch at a time | Usually 1 opaque render |
| **Pitch & Playability** | **Auto Tune Key → C** + original-pitch A/B | Manual tuning | Often fixed root or off-key |
| **Refinement Engine** | **Live render through real Xfer Serum 2** | Manual ear tweaking | No DAW/Serum 2 feedback loop |
| **Footprint** | **1.9–3.9 MB standalone desktop app** | Inside Serum 2 | Browser tab upload/download |

---

## Download (`v1.0.0`)

| Platform | Installer (`v1.0.0`) | Size | SHA-256 |
|---|---|---|---|
| **macOS Apple Silicon (`ARM64`)** | [`SerumForge_1.0.0_macOS_ARM64.pkg`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SerumForge_1.0.0_macOS_ARM64.pkg) | `3.7 MB` | `6780c211aba42cc65f7277338eb92fbb58d1eaa18a12a8d994726ed073331d86` |
| **macOS Intel (`x86_64`)** | [`SerumForge_1.0.0_macOS_Intel.pkg`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SerumForge_1.0.0_macOS_Intel.pkg) | `3.9 MB` | `d1efda8dc3b0e52c3b85782a9a23dc0b452919a3bb99758f70f3688d62201fe1` |
| **Windows 64-bit (`x64`)** | [`SerumForge_1.0.0_Windows_x64_Setup.exe`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SerumForge_1.0.0_Windows_x64_Setup.exe) | `2.5 MB` | `8db5e810b0ed5982f2f605fb93fbba6a26f80a641539f6a7577e211c3b448fdb` |
| **Windows ARM64 (`arm64`)** | [`SerumForge_1.0.0_Windows_ARM64_Setup.exe`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SerumForge_1.0.0_Windows_ARM64_Setup.exe) | `1.9 MB` | `93849bc49e6409b4c694f6983da6c71c9ad171915fee709fc43588c22af1bfaf` |
| **Checksums** | [`SHA256SUMS.txt`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SHA256SUMS.txt) | `410 B` | Verify downloads locally |

---

## System Requirements

* **Xfer Serum 2:** Requires **Xfer Serum 2 (`v2.1.5+`)** installed on your system to open exported `.SerumPreset` files and run live **Refine**.
* **Supported Audio Inputs:** `WAV`, `AIFF`, `FLAC`, `MP3`, `M4A`, and `OGG Vorbis` *(Windows N/KN supports WAV/AIFF/OGG natively; MP3/FLAC/M4A require Microsoft's Media Feature Pack)*.

### macOS
* **OS:** `macOS 13.0 (Ventura)` or newer.
* **Architectures:** Native **Apple Silicon (`arm64`)** and **Intel (`x86_64`)** installers.
* **Installed App:** `/Applications/SerumForge.app` *(automatically cleans up any legacy SerumForge plugin bundles on upgrade)*.

### Windows
* **OS:** **Windows 10 / 11** (`x64` and native `ARM64`), including Windows N/KN editions.
* **Standalone Runtime:** Zero `.NET` or `Visual C++ Redistributable` installation required *(uses WebView2 when available, with built-in native Win32/GDI+ UI fallback)*.

---

## Installation Guide

### macOS
1. Open the matching installer (`SerumForge_1.0.0_macOS_ARM64.pkg` for Apple Silicon M1–M4, or `SerumForge_1.0.0_macOS_Intel.pkg` for Intel Macs) and follow the prompts.
2. On first launch (unsigned community/early-release build): right-click `/Applications/SerumForge.app` → **Open**, or allow it via **System Settings → Privacy & Security → Open Anyway**.

### Windows
1. Run `SerumForge_1.0.0_Windows_x64_Setup.exe` (or `ARM64` on Snapdragon/ARM PCs) and click **Install**.
2. If **Windows SmartScreen** appears on an unsigned build, click **More info → Run anyway**.
3. Clean uninstallation is supported anytime via **Settings → Apps → SerumForge**.

---

## 5 Editable Synthesis Variants & Quick Usage

| # | Variant | Mode | Best For |
|---:|---|---|---|
| `1` | **Pure Synth SMS+** | `HybridWavetable` | Clean tonal leads, basses, and wavetable morphs synthesized from extracted waveforms + STN layers |
| `2` | **EDM RAG Synth** | `CleanEditable` | Zero raw PCM dependency — editable analog/EDM patches seeded via preset descriptor RAG + neural warm-start |
| `3` | **FM Dual-Warp** | `SpectralHybrid` | Metallic basses, zaps, bells, and complex 3-oscillator cross-modulation timbres |
| `4` | **Sample Stereo** | `SampleResynth` | True-stereo C3 sample playback inside Serum 2 with calibrated loudness, 4 macros, and ADSR parity |
| `5` | **Granular** | `GranularTexture` | Lush pads, textures, and evolving stereo grain clouds |

### Quick Start
1. **Drop a one-shot** onto the SerumForge window.
2. **Audition all 5 variants** instantly — compare **Original** vs **Resynth** and play chords on the built-in piano (auto-tuned to **C**; **Preview Resynth** plays original pitch).
3. *(Optional, PRO)* Click **Refine** to optimize likeness directly through your installed **Xfer Serum 2**.
4. **Drag `.SerumPreset`** straight into Xfer Serum 2 (or your DAW track).

---

## Trial & PRO License Policy

* **Trial (Free, Online Required):**
  * **7-day trial window** with up to **2 sample analyses per UTC day**.
  * **`.SerumPreset` export is included** for each verified trial sample (active 1-hour session per sample, up to 3 trim/re-analysis tweaks per sample; malformed audio files do not burn a slot).
  * Requires an active internet connection for server verification.
* **PRO (Perpetual License):**
  * Unlimited sample conversions, **Batch Convert**, and live **Serum 2 Refine**.
  * **72-hour (3-day) offline grace lease** with automatic **6-hour background heartbeat**, plus open-app & exit-app sync.
  * Self-service online seat transfer via browser + Email OTP (**1x / 90 days** after initial 14-day hold, up to 3 lifetime transfers). Manage your account anytime at [sickcode.vn/serumforge](https://sickcode.vn/serumforge).

---

## Verify Downloads (SHA-256)

```bash
# macOS
shasum -a 256 SerumForge_1.0.0_macOS_ARM64.pkg SerumForge_1.0.0_macOS_Intel.pkg

# Windows (PowerShell)
Get-FileHash .\SerumForge_1.0.0_Windows_x64_Setup.exe -Algorithm SHA256
```

Compare output against [`SHA256SUMS.txt`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SHA256SUMS.txt).

---

## Tiếng Việt

[Back to English](#serumforge--one-shot-to-editable-xfer-serum-2-presets)

**SerumForge (`v1.0.0`)** là **ứng dụng desktop độc lập (Standalone App)** gọn nhẹ viết bằng **C++20 thuần** cho **macOS** và **Windows**, giúp biến mọi file one-shot audio thành **5 biến thể preset `.SerumPreset` CHỈNH SỬA ĐƯỢC** cho **Xfer Serum 2 (`v2.1.5+`)**.

Toàn bộ quá trình phân tích, trích wavetable, tách lớp STN và xuất preset đều chạy **100% cục bộ trên máy** — không upload file audio thô lên cloud.

### Điểm mới trên `v1.0.0`
* **5 biến thể tổng hợp chỉnh sửa được:** `Pure Synth SMS+`, `EDM RAG Synth`, `FM Dual-Warp`, `Sample Stereo` và `Granular`.
* **Auto Tune Key → C & so sánh A/B chuẩn:** Tự động căn tông về nốt **C** để đánh hợp âm ngay trên bàn phím tích hợp, đồng thời giữ nút **Preview Resynth** phát đúng cao độ gốc để so A/B trực tiếp.
* **Refine trực tiếp qua Serum 2 (PRO):** Render đối chiếu trực tiếp qua chính **Xfer Serum 2** cài sẵn trên máy để tối ưu độ giống bản gốc, có `Undo Refine` và `Cancel`.
* **Batch Convert:** Chuyển đổi hàng loạt thư mục sample (PRO) thành preset `.SerumPreset` cục bộ.
* **Chỉ đóng gói App độc lập cực gọn (`1.9–3.9 MB`):** 4 bộ cài chuẩn cho macOS Apple Silicon (`ARM64`), macOS Intel (`x86_64`), Windows `x64` và Windows `ARM64` — không kèm plugin thừa, không cần `.NET` hay `VC++ Redistributable` trên Windows.
* **Dùng thử & bản quyền PRO bảo mật cao:** Bản **Trial 7 ngày** (**2 sample/ngày UTC**, **đã gồm xuất file `.SerumPreset`**, bắt buộc online) và bản **PRO vĩnh viễn** (nhãn `PRO` gọn trong app, dùng ngoại tuyến tối đa **72 giờ**, tự check nền mỗi **6 giờ** + lúc mở/thoát app, **TLS SPKI Pinning** & **UI mã hóa trong RAM**).

### Tải xuống `v1.0.0`

| Nền tảng | Bộ cài (`v1.0.0`) | Dung lượng |
|---|---|---|
| **macOS Apple Silicon (`ARM64`)** | [`SerumForge_1.0.0_macOS_ARM64.pkg`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SerumForge_1.0.0_macOS_ARM64.pkg) | `3.7 MB` |
| **macOS Intel (`x86_64`)** | [`SerumForge_1.0.0_macOS_Intel.pkg`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SerumForge_1.0.0_macOS_Intel.pkg) | `3.9 MB` |
| **Windows 64-bit (`x64`)** | [`SerumForge_1.0.0_Windows_x64_Setup.exe`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SerumForge_1.0.0_Windows_x64_Setup.exe) | `2.5 MB` |
| **Windows ARM64 (`arm64`)** | [`SerumForge_1.0.0_Windows_ARM64_Setup.exe`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SerumForge_1.0.0_Windows_ARM64_Setup.exe) | `1.9 MB` |
| **Kiểm tra SHA-256** | [`SHA256SUMS.txt`](https://github.com/khangbachhh/serumforge/releases/download/v1.0.0/SHA256SUMS.txt) | `410 B` |

### Hướng dẫn cài nhanh
* **macOS (`13.0+`):** Chạy file `.pkg` đúng chip (`ARM64` cho M1–M4, `Intel` cho máy Intel). Bộ cài tự gỡ các file plugin SerumForge cũ nếu còn. Lần mở đầu tiên (bản chưa ký Apple Developer ID): chuột phải `SerumForge.app` trong `/Applications` → **Open** (hoặc **System Settings → Privacy & Security → Open Anyway**).
* **Windows (`10/11`, `x64` / `ARM64`):** Chạy file `Setup.exe` → **Install** *(tự dọn plugin cũ nếu có, gỡ sạch qua Settings → Apps)*. Nếu hiện **Windows SmartScreen**, bấm **More info → Run anyway**. Windows N/KN đọc tốt WAV/AIFF/OGG (cần *Media Feature Pack* nếu giải mã MP3/FLAC/M4A).
* **Yêu cầu Xfer Serum 2:** Cần **Xfer Serum 2 (`v2.1.5+`)** để mở `.SerumPreset` và chạy **Refine**.
* **Trang chủ & tài khoản:** [sickcode.vn/serumforge](https://sickcode.vn/serumforge)
