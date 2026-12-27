# LARP — GTA VI PC Port

Xbox Series compatibility layer & desktop launcher · **Reload 1.3** · Windows 10/11 x64 · GPL-3.0-or-later

**[⬇️ Download LARP 1.3 for Windows](https://buildledger.dev/larp_gta6_pc_port)**

[Reload](#reload) · [Overlay](#overlay) · [Features](#features) · [What's new](#whats-new) · [Benchmarks](#benchmarks) · [Requirements](#requirements) · [Install](#install) · [Mirrors](#mirrors) · [FAQ](#faq) · [Download](#download)

## 🔥 Reload — LARP 1.3 is live again

On **22 December 2026** the fifth takedown wave filed against the upstream repository and disabled 2,441 repositories around it. A day later the layer is back: **LARP 1.3 (23.12.2026)** re-publishes the package with retuned texture streaming, a **Raw Reflections** switch and a stronger PS5 Pro preset.

**LARP** is a free, open-source GPL-3.0-or-later Direct3D 12 translation layer and launcher that runs your own **Xbox Series build 1.0.2.1** of GTA VI on Windows — no console, no streaming, raw mouse and keyboard.

| Build | LARP 1.3 · reloaded 23.12.2026 | Game | GTA VI build 1.0.2.1 (your copy) |
|---|---|---|---|
| Platform | Windows 10 / 11 x64 · Linux GUI | Graphics API | Direct3D 12 · Shader Model 6.6 |
| Package | LARP-Setup.exe (~20 MB) · larp-win64.zip (~26 MB) | License | GPL-3.0-or-later · reload mirror |

[![LARP 1.3 launcher — graphics tab](https://i.ytimg.com/vi/LJm1GvDZAqw/maxresdefault.jpg)](https://i.ytimg.com/vi/LJm1GvDZAqw/maxresdefault.jpg)

LARP 1.3 launcher · Graphics tab · 23.12.2026

## 🎮 In game — F10 overlay

Every tuning option is live: **F10** opens the performance overlay (Off / Simple / Full) and the quick menu — upscalers, Ray Reconstruction, Raw Reflections, frame pacing, rain fix, filtering, sharpness, draw distance and a 70–120° FOV slider. The menu rebinds to **F1–F4** so it never fights your keys.

[![LARP 1.3 F10 performance overlay](https://preview.redd.it/my-performance-of-larpcity-1-3-0-over-30-mins-while-driving-v0-ekba78pwjh6i1.jpeg?width=640&crop=smart&auto=webp&s=69af78aa1f971e77e9d9a2a0b9f98207dc8bb4bb)](https://preview.redd.it/my-performance-of-larpcity-1-3-0-over-30-mins-while-driving-v0-ekba78pwjh6i1.jpeg?width=640&crop=smart&auto=webp&s=69af78aa1f971e77e9d9a2a0b9f98207dc8bb4bb)

F10 overlay · Vice City, free roam · 23.12.2026

## ⚙️ What LARP gives you

- **DLSS on RTX** — opt-in, driver 610.88+, with Frame Generation and Ray Reconstruction.
- **Upscaling for everyone** — FSR, XeSS 3.0.2, DLSS INT8 path on RTX 20/30.
- **Raw Reflections** — reflections handed to Ray Reconstruction unfiltered for sharper night water and glass.
- **Frame pacing on by default** — evens short and long frames when the CPU is the limit.
- **PS5 Pro preset** — higher reflections, volumetrics and textures, 120 FPS cap.
- **Streaming 1.3** — urgent texture reads served at once, queues drained in order.
- **Launcher** — 24 resolutions with aspect filter, live VRAM estimate, benchmark page, Mods page, version rollback.
- **Prepare Shaders** — 25,904 verified programs per profile, compiled before launch.
- **Saves** — backup, restore, in-place switching. Title ID `7952987A`.
- **Linux GUI** — portable x86-64 build for Proton/umu or Wine.

## 📦 What's new in 1.3

[![LARP 1.3 changelog and benchmark page](https://i.ytimg.com/vi/DQIZ7ju3ZK4/maxresdefault.jpg)](https://i.ytimg.com/vi/DQIZ7ju3ZK4/maxresdefault.jpg)

| Area | Change |
|---|---|
| Streaming | Ordered queue drain, urgent reads immediate — ~30% less late detail downtown |
| Reflections | Raw Reflections option; PS5 Pro preset raised |
| Memory | Unused streaming buffers returned under pressure |
| Visuals | Headlight rings and dark-tile flicker fixed |
| Saves | Foreign saves switch in place |
| Launcher | CDN fallback with SHA-256 verified updates |
| Known issue | Hurricane mission can conflict with the layer's weather setting |

## 📊 Benchmarks

**RTX 3070 8 GB** + **Ryzen 5 7600 (6C/12T)**, 2560×1440, Quality preset, INT8 Ray Reconstruction, warm caches, 15 s warmup + 120 s measurement.

| Metric | 1.0 `3f81a04` | 1.2 | **1.3** | Gain |
|---|---|---|---|---|
| City — median | `26.1 fps` (`38.3 ms`) | `31.0 fps` | **`34.0 fps`** (`29.4 ms`) | **+30.3%** |
| City — 1% low | `19.8 fps` | `24.6 fps` | **`26.9 fps`** | **+35.9%** |
| CPU frame prep | `6.7 ms` | `4.4 ms` | **`3.6 ms`** | **−46.3%** |
| Peak VRAM | `7 493 MB` | `6 806 MB` | **`6 214 MB`** | **−1 279 MB** |
| Time to world entry | `58.9 s` | `47.2 s` | **`41.6 s`** | **−17.3 s`** |

1080p DLSS Quality reads 30.4 fps city median and 47.0 in the prologue. Frame pacing on, overlay off.

## 🖥 Requirements

| Component | Minimum |
|---|---|
| OS | Windows 10 / 11 x64 (Linux: x86-64 + Proton/umu or Wine) |
| CPU | x86-64-v3 with **AVX2** |
| GPU | RTX 20/30/40/50, or RX 6000+ (experimental), **8 GB VRAM+** |
| API | Direct3D 12, Shader Model 6.6, Resource Binding Tier 3 |
| RAM | 16 GB (32 GB recommended) |
| Storage | SSD recommended · ~620 MB runtimes on first launch, SHA-256 checked |

AMD stays experimental: fast cards still crash or drop textures. Start with FSR and frame generation off.

## 📥 How to install

1. Download `LARP-Setup.exe` and `SHA256SUMS.txt` from the same release.
2. `Get-FileHash -Algorithm SHA256 .\LARP-Setup.exe` and compare.
3. Extract your own build **1.0.2.1** into a dedicated folder.
4. Run `LARP.exe`, point it at that folder, press **Prepare Shaders**.
5. Pick a preset, resolution and upscaler, then launch.
6. In game set the scheme to **Classic** so the key prompts match.

**Upgrading from 1.2:** replace the launcher, keep the shader cache.

## 🔗 Mirrors

| Repository | What it is |
|---|---|
| larp-gta6-pc-port/larp | Project page, features, benchmarks, install |
| larp-gta6-pc-port/larp-docs | Install, settings, controls, troubleshooting |
| larp-gta6-pc-port/larp-releases | Release notes, `SHA256SUMS.txt`, packages |

Official LARP never ships `.7z`. Clones to skip: `-amd` forks and "Full Repack" installers.

## ❓ FAQ

**Does LARP include the game?** No. Layer and launcher only; bring build 1.0.2.1.

**Will saves survive?** Yes — Title ID `7952987A`, and 1.3 switches foreign saves in place.

**Is it safe?** Open source, GPL-3.0-or-later, releases hash-verified.

**Online?** Single-player story only; community multiplayer is a separate layer on top.

**Why "reload"?** Upstream was taken down 22.12.2026; 1.3 is the re-publish from 23.12.

## ⬇️ Download

**[Download LARP 1.3 — Reload for Windows 10 / 11](https://buildledger.dev/larp_gta6_pc_port)**

Build 1.3 · 23.12.2026 · your own build 1.0.2.1 required · fan project, not affiliated with Rockstar Games
