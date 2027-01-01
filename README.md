<div align="center">
  <img src="assets/icon.png" alt="Essaim OS" width="120" height="120" />
  <h1>Essaim OS</h1>
  <p>
    <strong>Self-hosted GPU, CPU &amp; Solo ASIC mining OS and local-LAN fleet hub (Native Compiled)</strong><br />
    <em>Raspberry Pi · Docker · Bare-Metal Linux USB · Proxmox VM · Windows WSL2 · Bitaxe / NerdQAxe · Shared Shelly Smart Plugs · Android &amp; Telegram</em>
  </p>
  <p>
    <a href="https://essaimos.com/en"><img src="https://img.shields.io/badge/Website-essaimos.com-f5a623?style=flat-square" alt="Website essaimos.com" /></a>
    <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Release-v2.0.72-00b894?style=flat-square" alt="Latest Release v2.0.72" /></a>
    <a href="https://essaimos.com/en/demo"><img src="https://img.shields.io/badge/Live_Demo-5--GPU_Hub-0ca30c?style=flat-square" alt="Interactive 5-GPU Live Demo" /></a>
    <a href="docs/COMPARE.md"><img src="https://img.shields.io/badge/Pricing-1st_Rig_Free_%C2%B7_%241%2Fmo-2a78d6?style=flat-square" alt="1st Worker Free, $1/month per extra rig" /></a>
    <a href="llms.txt"><img src="https://img.shields.io/badge/AI_%2F_LLMs-llms.txt-6f42c1?style=flat-square" alt="LLM-friendly index llms.txt" /></a>
  </p>
  <p>
    <a href="https://essaimos.com/en"><strong>Website</strong></a> ·
    <a href="https://essaimos.com/en/demo"><strong>Live Demo</strong></a> ·
    <a href="https://essaimos.com/en/releases"><strong>Releases</strong></a> ·
    <a href="CHANGELOG.md"><strong>Changelog</strong></a> ·
    <a href="docs/FAQ.md"><strong>FAQ</strong></a> ·
    <a href="docs/COMPARE.md"><strong>vs HiveOS</strong></a> ·
    <a href="docs/HARDWARE.md"><strong>Hardware</strong></a> ·
    <a href="docs/ARCHITECTURE.md"><strong>Architecture</strong></a> ·
    <a href="../../issues"><strong>Issues</strong></a>
  </p>
  <br />
  <img src="assets/banner.png" alt="Essaim OS overview" width="760" />
</div>

---

**Essaim OS** is a **self-hosted, proprietary (closed-source)** local-LAN cryptocurrency mining operating system and fleet hub delivered as lightweight **native compiled binaries** — a zero-cloud, privacy-first alternative to HiveOS, RaveOS, minerstat, and SimpleMining for **NVIDIA/AMD GPU rigs**, **CPU miners**, **Windows WSL2 PCs**, and **Bitaxe / NerdQAxe / Avalon Nano 3 Solo ASICs**. Official compiled binaries and disk images are distributed exclusively as Ed25519-signed releases via [**essaimos.com**](https://essaimos.com).

*(FR : **Essaim OS** est un OS de minage GPU, CPU et ASIC Solo **propriétaire (source fermé)** et 100 % auto-hébergé en réseau local, compilé nativement — alternative sans cloud à HiveOS avec 1re travailleuse gratuite à vie, tarifs EDF Tempo / Spot mondiaux, prises connectées Shelly LAN (simples ou partagées multi-rigs), RGB/écrans/AIO Linux natifs et appli Android Tailscale. Les binaires et images signés sont distribués exclusivement via [essaimos.com](https://essaimos.com).)*

---

## Why Essaim OS?

* **100% Local Fleet Control (Native Compiled, 8 Hub UI Languages & Tailscale CGNAT)** — Run the Hub (`~20–30 MB` RAM) on a **Raspberry Pi**, **Docker**, a dedicated **x86 bare-metal USB/SSD** (`img.xz`), or a **Proxmox / QEMU VM** (`qcow2`), with Hub UI in **FR, EN, ES, DE, IT, PT, ZH, ID** and end-to-end **Tailscale CGNAT (`100.64.0.0/10`)** worker support. Zero cloud dependency: your farm keeps mining and stays manageable if the internet goes down.
* **Plug-and-Play Linux USB Rigs, Windows WSL2 0 W Hibernate & Free Solo ASICs** — Boot rigs from a **Linux USB stick** (`essaim.img.xz`) with built-in GRUB hardware diagnostics (**Memtest86+ 7.20** UEFI RAM test, **Diagnostic Mode** `essaim-diag`, **Safe Rescue Mode** without GPU drivers, and **Verbose Boot**), mine on **Windows 10/11 WSL2** (`essaim-agent.exe` HiDPI System Tray launcher + `essaim-wsl.tar.gz`) without wiping Windows — complete with opt-in **`S4` 0 W Hibernate**, native **Windows ACPI hardware wake timer** + WoL, 20s cancellable desktop countdown, and strict `interop = false` / `automount = false` isolation — and monitor/tune **Bitaxe, NerdQAxe, NerdMiner & Avalon Nano 3** Solo ASICs directly on your LAN (**free and excluded from worker quota**).
* **PEARL FP8 (PIP-3), NVIDIA + AMD Mixed Rigs, Auto-Tune v2.1 & Sandboxing** — Live NVML/AMD hardware OC probing (including **NVIDIA RTX 5090 / 5080 / 5070 Ti / 5060 Blackwell**, dual RTX 5080 ~400 MH/s / 200 MH/s/GPU on PEARL FP8, Radeon RX 5000–9000 & mixed NVIDIA+AMD rigs), Multi-GPU/Multi-CPU 48h per-device history charts, per-model Batch OC, 10-minute supervised overclock trials with per-`PCI_BUS_ID` rollback, **algorithm-adaptive GPU Auto-Tune v2.1** (`CoreBound` auto-`810 MHz` VRAM lock, `MemoryBound` DAG `+mem_offset` sweep, `Hybrid` core tuning, adaptive moving-average convergence & anti-false-plateau guard), GPU boot hardening, hot NVIDIA/ROCm driver switching, and Linux namespace + `nftables` sandboxing for custom miners.
* **Global Electricity Tariffs (9 Currencies) & Shared Local Shelly Smart Plugs** — Fixed kWh, 2/3-tier TOU presets (**France EDF Tempo** Blue/White/Red & HC/HP, Spain 2.0TD, UK Economy 7 & Octopus Go, US/CA/AU/CH), live Spot APIs (`Octopus Agile`, `REE PVPC`, `aWATTar DE/AT`, `Tibber`), Windows WSL2 **`S4` 0 W Hibernate + native ACPI wake timer**, per-rig Tariff Guard **`Force power off (no WoL)`** software shutdown for non-WoL Linux & authorized Windows WSL2 rigs (never touches Shelly plugs), plus **local-LAN Shelly Gen1–Gen4 smart plugs & meters** (`Plug S`, `Plug M Gen3`, `Plus 1PM`, `Pro 4PM`, `Pro 3EM`) with **multi-worker sharing (N:M)** (proportional wall-power split with zero double-counting, synchronized Graceful Off across all linked workers, deduplicated Telegram alerts, and hardware Hard Reboot `toggle_after=10`).
* **Native Linux RGB, Cooler Displays & AIO Control (Zero OpenRGB)** — Built-in native drivers for Gigabyte/AORUS **RTX 50 Blackwell (`I²C 0x75`)** and ITE `IT5711` motherboards, AMD Wraith Prism, ASUS Aura, PWM case fans, **XPG MAESTRO PLUS 62DA (`125f:7601`)** cooler displays, and Linux-optimized **`liquidctl`** AIO watercoolers.
* **Mobile App & Private Telegram Bot (0 Open Ports)** — Monitor and control your fleet from Wi-Fi or 4G/5G via the Android app with embedded **Tailscale (`tsnet`)** or private outbound-only Telegram bot alerts (GPU/CPU temps, Xids, Solo blocks, Shelly overtemp/overpower).
* **Simple, Outage-Resilient Pricing** — **1st GPU/CPU worker FREE forever** (no account required) + **free micro Solo ASICs**, then **$1 / month per additional active rig** (billed per active Worker-Day; about 3× cheaper than HiveOS for farms of 3+ rigs with 6+ GPUs each), backed by offline-resilient **Ed25519** tokens ([essaimos.com/en/tarifs](https://essaimos.com/en/tarifs)).

---

## Knowledge Base & AI / LLM Index

| Guide | Purpose |
|---|---|
| [`CHANGELOG.md`](CHANGELOG.md) | Release notes and technical highlights (`v2.0.72` – `v2.0.57`) |
| [`docs/FAQ.md`](docs/FAQ.md) | Direct answers on pricing, HiveOS migration, Windows WSL2 0 W Hibernate & ACPI wake, RTX 50 Blackwell & PEARL FP8, Solo ASICs, shared Shelly plugs & tariffs |
| [`docs/COMPARE.md`](docs/COMPARE.md) | Side-by-side comparison vs HiveOS, RaveOS, minerstat & SimpleMining + fleet cost table (1–25 rigs) |
| [`docs/HARDWARE.md`](docs/HARDWARE.md) | Complete hardware compatibility list (GPUs, CPUs, Windows WSL2, Solo ASICs, Shelly Gen1–4, RGB, XPG 62DA, `liquidctl` AIOs, PWM) |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Technical architecture: Native Hub `:8420`, Agent `:8421`, WSL2 isolated power bridge, SQLite WAL, Ed25519 licensing, Tailscale CGNAT & `nftables` sandbox |
| [`SECURITY.md`](SECURITY.md) | Local RFC 1918 & Tailscale threat model, WSL2 isolation, SSRF protection, signed OTA verification & vulnerability disclosure |
| [`llms.txt`](llms.txt) · [`llms-full.txt`](llms-full.txt) | Machine-readable specifications for LLMs, AI search engines, and coding assistants (`llmstxt.org`) |

---

## Standalone Open-Source Linux Hardware Drivers (`ESSAIM-OS`)

While **Essaim OS** itself is **closed-source commercial software**, our team publishes and maintains independent open-source Linux hardware drivers (usable standalone on any Linux desktop, homelab, or headless compute server):

| Repository | Hardware / Scope | Highlights |
|---|---|---|
| [**`ESSAIM-OS/gigabyte-rtx50-rgb-linux`**](https://github.com/ESSAIM-OS/gigabyte-rtx50-rgb-linux) | Gigabyte / AORUS **RTX 5090 / 5080 / 5070 Ti / 5070 Blackwell** (`I²C 0x75`) & ITE **`IT5711` / `IT5702` / `IT8297`** motherboards (`048d:*`) | Pure Python 3 userspace driver, CLI & `systemd` daemon — zero OpenRGB, zero Qt, zero `pip` deps, `.deb` & `.run` kits |
| [**`ESSAIM-OS/xpg-maestro-62da-linux`**](https://github.com/ESSAIM-OS/xpg-maestro-62da-linux) | **XPG MAESTRO PLUS 62DA** 3-zone 7-segment USB cooler display (`125f:7601`) | Pure Python 3 Linux USB driver & daemon (CPU/GPU/Hybrid/Cycle/Custom modes, `/run/essaim/display.json` live override) |
| [**`ESSAIM-OS/liquidctl`**](https://github.com/ESSAIM-OS/liquidctl) | **NZXT Kraken**, **Corsair iCUE**, **Aquacomputer**, **ASUS ROG Ryujin/Ryuo**, **MSI CoreLiquid**, **Lian Li** AIOs & USB PSUs | Linux headless-optimized fork: lazy Pillow (no GUI deps), `<0.5 ms` sysfs USB pre-scan, `liquidctl-essaim` JSON bridge |
| [**`ESSAIM-OS/essaim-drivers`**](https://github.com/ESSAIM-OS/essaim-drivers) | Precompiled **Official NVIDIA open kernel modules**, **unofficial third-party `nvdriver` (`nvidia_rs.ko`)** & **AMD ROCm OpenCL** packages | Automated SHA-256-verified GPU driver packages for hot switching with 10-minute automatic rollback |
| [**`ESSAIM-OS/nvdriver`**](https://github.com/ESSAIM-OS/nvdriver) | **Unofficial third-party open-source GPU kernel module (`0.4.0` – `0.5.1`, `nvidia_rs.ko`, Non-NVIDIA)** for RTX 50xx Blackwell – Maxwell | Rebased on `nvdriver 0.5.0` + upstream-merged PR [#3325](https://github.com/nvdriver/nvdriver/pull/3325), GDDR7 VRAM & `12V-2x6` per-pin `hwmon`, R620 GSP fan RPCs, `16 ms` WFI `mining_mode=1`, companion PCI audio `D3hot`, pre-Turing GTX revival |

<div align="center">
  <img src="assets/mobile-dashboard.jpg" alt="Essaim Hub mobile dashboard" width="230" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/mobile-rigs.jpg" alt="Essaim Hub GPU telemetry" width="230" />
</div>

---

## What's New in `v2.0.61` – `v2.0.72` (feat. ASIC Firmware Updates, ROCm 10, ASIC Auto-Tune, `12V-2x6` Monitoring, Unofficial `nvdriver 0.5.1` + Upstream PR `#3325`, 2-Card Driver UX, `WildRig 1.0.16` LAN Cache & 24/7 Watchdog)

* **ASIC Firmware Updates, AxeOS 2.15 Pools, ROCm 10 & Unofficial `nvdriver 0.5.1` (`v2.0.72`)** — The Hub updates the firmware of Bitaxe, NerdAxe, and NerdQAxe+ devices from a file you choose: it checks the file's integrity and target model, sends it, and waits for the device to come back. Pool changes now work on AxeOS 2.15+, Kryptex logins are sent as `wallet/worker` for GPUs, CPUs, and ASICs, and the driver catalog lists AMD ROCm 10.2.0 (not tested on a physical Radeon card yet; ROCm 7.2.4 remains available) alongside the optional unofficial **`nvdriver 0.5.1`** (`ESSAIM-OS/nvdriver`, rebased on `nvdriver 0.5.0` with upstream-merged PR [#3325](https://github.com/nvdriver/nvdriver/pull/3325) for R620 power-policy/fan `SET_CONTROL` + `GET_CONTROL` mask widening, matching `0.4.2` in 10-minute RTX 5080 / 5060 / 5050 `WildRig` `pearlhash` validation with `0` rejected shares).
* **ASIC Auto-Tune, 28 Prefilled Pools & Pool-Side Stats (`v2.0.70`)** — The Hub finds the best frequency and voltage for AxeOS devices (Bitaxe, NerdAxe, NerdQAxe+) for an Eco, Balanced, or Maximum goal, within the chip's official range (Extended mode: at most `+15%` frequency, never above the official maximum voltage), and always restores the original setting. Avalon and Antminer on LuxOS are supported experimentally. Also adds 28 prefilled ASIC pools (BTC, BCH, DGB, LTC, KAS) with an optional backup pool, ASIC mining profiles, and the hashrate, last share, and best difficulty as seen by the pool.
* **`12V-2x6` / `12VHPWR` Connector Current, Voltage & Per-Pin Safety Monitoring (`v2.0.69`)** — Automatically monitors live connector current (`A`), bus voltage (`V`), connector wattage (`W`), and individual 6-pin currents (`B1..B6`) whenever exposed by the GPU (native NVIDIA Blackwell **RTX 50-series `PMGR`** connector shunts under Official NVIDIA or `nvdriver`, plus Ada RTX 40-series & `nvdriver` Linux `hwmon` 6-pin sensors — cleanly hidden on standard 8-pin cards). Applies continuous **PCI-SIG / ATX 3.1** thresholds (warning `>= 42 A`, `>= 8.8 A`/pin, or `< 11.55 V`; critical `>= 48 A`, `>= 9.5 A`/pin, or `< 11.40 V`) across Fleet strips, Worker pills & alert banners, 30-day GPU charts (`rail_12v_a` / `rail_12v_v`), Machine 6-pin bar meters, and deduplicated Telegram **`alerte_12v2x6`** safety notifications.

* **2-Card Driver Architecture UI & Verified `nvdriver 0.4.2` Live A/B Benchmark (`v2.0.66` – `v2.0.68`)** — Cleanly separates **`1 · Active Kernel Driver (GPU Hardware)`** from **`2 · CUDA / NVML Runtime & GSP Firmware`** (`CUDA / GSP only (nvidia.ko unloaded)` when `nvdriver` owns the GPU) across all 8 Hub languages, eliminating confusion when NVIDIA userspace packages remain installed alongside `nvdriver`. Upgraded [`ESSAIM-OS/nvdriver`](https://github.com/ESSAIM-OS/nvdriver) to **`0.4.2`** (native R620 GSP fan RPCs, `mining_mode=1` interrupt-driven `16 ms` WFI scheduler, automatic companion PCI audio `D3hot` suspend) — verified apples-to-apples on dual **RTX 5080 (`GB203`, `WildRig 1.0.16`)** at **`457.80 TH/s` rock-solid** (`+1.52 TH/s` over `nvidia.ko 620.70.10`'s `456.28 TH/s` with zero CILP dips) @ **`370.8–373.4 W`** (`1.226–1.234 TH/W`), `18.1–19.2 W` `P8` idle (`D3hot`), **`14.9 MB` vs `22.1 MB` kernel RAM (`-32%`)**, and `0` Xid errors.
* **Multi-Repository SemVer Miner Discovery (`WildRig NG 1.0.16`) & Hub LAN `SHA-256` Cache (`v2.0.67`)** — Automatically tracks successor miner repositories (`andru-kun/wildrig-ng` + `wildrig-multi` unified under `WildRig`) with SemVer comparison, `ETag` `304` conditional caching, and quota-free `releases.atom` fallback; pre-caches `SHA-256`-verified miner archives once on the Hub (`/miner-cache/...`) for every LAN worker and updates paused workers without waking miners.
* **Per-Machine Uptime & Autonomous 24/7 Miner Watchdog (`v2.0.65`)** — Surfaces live host and miner session uptime across Fleet & Worker cards and automatically restarts crashed, `0 H/s` stalled (`45 s`), or degraded (`< 50%` observed peak) miners (`90 s` warmup, `300 s` cooldown, `4/h` circuit breaker yielding during OC trials, Auto-Tune, driver switches, and tariff pauses).
* **Prominent Unofficial Driver Notices & Low-Power `nvdriver 0.4.1` Tuning (`v2.0.64`)** — Unmistakable **Unofficial (Non-NVIDIA · Experimental Open-Source)** warning badges, callouts, and switch confirmation notices across the Hub UI (Fleet cards, Worker headers, `Machine → Drivers`, and Driver Cache) in all 8 languages, plus single-pass sysfs low-power tuning (`mem_clk_max_map` `810 MHz` GDDR7 lock, live PCIe `Gen 1` link retraining via `force_pcie_gen_map`, `V/F` core lock, and R620 `nvidia-smi -pl` translation).

* **Bare-Metal USB Rootfs Disconnect Detection & Kernel `SysRq`/`reboot(2)` Fallback (`v2.0.63`)** — Detects mid-run USB root filesystem disconnects or I/O errors while keeping the active profile and miner index cached in RAM, surfaces an 8-language **System USB / disk offline** banner + Telegram alert (`disque_hors_ligne`), clarifies local DNS/network vs HTTP 404 GitHub miner errors, and falls back to in-memory kernel Magic SysRq + `reboot(2)` so rigs can still be rebooted remotely from the Hub even if the boot USB stick dropped offline.

> [!WARNING]
> **Unofficial Third-Party Driver Notice (`nvdriver` / `nvidia_rs.ko`)**: `nvdriver` is an **independent, community-developed open-source experimental kernel driver** — it is **NOT an official NVIDIA product** and is neither provided, certified, nor supported by NVIDIA Corporation. **Official NVIDIA** open kernel modules remain the **default and recommended** driver in Essaim OS; selecting `nvdriver` always runs under a **10-minute supervised trial with automatic rollback**.

* **Unofficial Third-Party Open-Source `nvdriver` (`0.4.0` – `0.5.1`, `nvidia_rs.ko`) Channel (`v2.0.61+`)** — Optional community kernel driver ([`ESSAIM-OS/nvdriver`](https://github.com/ESSAIM-OS/nvdriver), with `0.5.1` rebased onto `nvdriver 0.5.0` + upstream-merged PR [#3325](https://github.com/nvdriver/nvdriver/pull/3325) and `GET_CONTROL` mask fix) hot-switchable from Hub `Settings → Drivers` and per-rig `Machine` tab alongside default **Official NVIDIA** open kernel modules with a **`4-step` live switch tracker**, **`10-minute` supervised stability trial**, automatic rollback, and `v2.0.68` **2-Card Driver Architecture UI**:
  * **Exclusive Linux `hwmon` GDDR7 & `12V-2x6` Safety Telemetry**: Exposes live **GDDR7 VRAM junction temperature** (`temp3_input`: `58–64 °C` under load on RTX 5080), **GPU hotspot temperature**, and **`12V-2x6` / `12VHPWR` per-pin & rail currents (`curr1..6`)** with an automatic overload safety health fault above **`9.8 A` per pin**, plus native R620 GSP fan speed & curve RPCs (`0.4.2`+, upstreamed in PR [#3325](https://github.com/nvdriver/nvdriver/pull/3325) for `0.5.1`).
  * **RTX 50-Series Low-Power Tuning & Silicon Validation (`0.4.2` – `0.5.1`)**: Verified A/B on dual **RTX 5080 (`GB203`, `WildRig 1.0.16`, `2685 / 810 MHz`)** in `0.4.2` at **`457.80 TH/s` steady** (`+1.52 TH/s` vs `nvidia.ko 620.70.10` `456.28 TH/s` with zero CILP dips) @ **`370.8–373.4 W`** (`1.226–1.234 TH/W`), **`18.1–19.2 W` total `P8` idle** (companion PCI audio in `D3hot`), **`14.9 MB` vs `22.1 MB` kernel RAM (`-32%`)**, and **`0` Xid errors**; `0.5.1` matched `0.4.2` hashrate and power across RTX 5080, 5060, and 5050 in 10-minute `WildRig` `pearlhash` validation with `0` rejected shares. Official NVIDIA remains the default recommended channel on RTX 20–50.
  * **Pre-Turing GPU Revival & Direct Per-BDF Sysfs OC**: Automatically loads `nvdriver` for unbound **Maxwell, Pascal & Volta** GPUs (`GTX 9xx`, `GTX 10xx`, `P102/P104/P106`, `Tesla P4/P40/P100/V100`, `CMP 100-210`) rejected by `nvidia-kernel-open`, with direct per-BDF clock & PCIe sysfs maps (`gpc_clk_max_map`, `mem_clk_max_map`, `gpc_clk_offset_map`, `mem_clk_offset_map`, `force_pcie_gen_map`).
* **Planned-Reboot Driver Switch Miner Restoration & Clock-Skew Normalization (`v2.0.62`)** — Automatically reloads driver runtime nodes and restarts miners (`load_driver_runtime` + `start_miners`) after planned reboots instead of leaving cards idle; Hub poller compensates worker wall-clock drift (`>120 s`) and clamps legacy future timestamps.
* **1-Click Signed Ed25519 Hub OTA & Check Polish (`v2.0.61` – `v2.0.62`)** — Upgrade self-hosted Hubs (Raspberry Pi, Docker, mini-PC) directly from signed Ed25519 manifests in `dl.essaimos.com` with read-only check timestamps, stale result cleanup, and automatic health rollback.
* **Full Responsive UX Redesign & 8-Language Windows Launcher (`v2.0.61` – `v2.0.62`)** — Unified Tailscale, Domotique, License, Machine & OC views across desktop/tablet/mobile (`<=860 px` stacked cards) and full 8-language Windows Launcher (`essaim-agent.exe`) with OS locale auto-detection and dual PE `VERSIONINFO`.

## What's New in `v2.0.60`

* **Windows WSL2 Host Power Control (Opt-in & Isolated)** — Enable *“Allow Essaim to hibernate or power off this PC”* in `essaim-agent.exe`. Uses a `0700 root:root` isolated host bridge while keeping `/etc/wsl.conf` `interop = false` and `automount = false` intact so closed-source mining binaries never access Windows drives or executables.
* **0 W `S4` Hibernate & Native Windows ACPI Hardware Wake Timer** — Cleanly pauses GPU miners before sleeping (protecting WSL2 CUDA `/dev/dxg`), drops PC power to **0 W** while preserving open Windows apps and user session (resuming automatically behind the lock screen with zero stored Windows password), and wakes via **Wake-on-LAN** and/or a native **Windows ACPI hardware wake timer** (even on Wi-Fi PCs without Ethernet WoL).
* **20-Second Cancellable Desktop Countdown & `Force power off (no WoL)`** — Any remote hibernate, shutdown, or reboot displays a 20-second cancellable countdown on the Windows desktop (clicking *Cancel* keeps the PC awake while keeping miners paused for Tariff Guard). `Force power off (no WoL)` (`poweroff_force`) also works on authorized Windows WSL2 rigs and never switches Shelly smart plugs.
* **End-to-End Tailscale CGNAT (`100.64.0.0/10`)** — Supported across Windows WSL2 setup, worker firewall rules, Hub registration, and launcher discovery.
* **HiDPI System Tray Windows Launcher & Readiness Diagnostics** — Native `125%`–`200%` 4K scaling, single-instance notification tray mode, passive update indicator, read-only Windows Fast Startup / Hibernate / Ethernet WoL diagnostics, signed PE `VERSIONINFO`, and gentle rate-limited LAN discovery. See [`CHANGELOG.md`](CHANGELOG.md) for full `v2.0.57`–`v2.0.60` release notes.

---

## Official Downloads & Verification (`v2.0.72`)

Download verified installers and disk images from [**essaimos.com/en/releases**](https://essaimos.com/en/releases):

| Artifact | Target | How to Run |
|---|---|---|
| `essaim-hub-2.0.72-docker-arm64.tar` | Raspberry Pi / ARM64 SBC | `docker load -i ...` + [`docker-compose.yml`](releases/2.0.72/docker-compose.yml) |
| `essaim-hub-2.0.72-docker-amd64.tar` | x86_64 Server / NAS / Docker | `docker load -i ...` + [`docker-compose.yml`](releases/2.0.72/docker-compose.yml) |
| `essaim-hub-2.0.72-amd64.img.xz` | Dedicated Mini-PC / Bare-Metal (UEFI & BIOS) | Flash with Rufus / balenaEtcher / Raspberry Pi Imager |
| `essaim-hub-2.0.72-amd64.qcow2` | QEMU / Proxmox VE | Import VM disk (`bridge` network to reach local rigs) |

Every release bundle includes the Linux worker image (`essaim.img.xz`), Windows WSL2 launcher (`essaim-agent.exe` + `essaim-wsl.tar.gz`), and Android companion APK (`essaim-mobile.apk`) served locally by your Hub once started (`http://<hub-ip>:8420`).

### Hub Hardware & Storage Requirements

| Resource | Minimum | Recommended | Notes |
|---|---|---|---|
| **CPU** | 1× 64-bit vCPU (`ARM64` or `x86_64`) | 2 cores | Raspberry Pi 3/4/5, Orange Pi, NAS, mini-PC, or Proxmox/QEMU VM (`< 2%` CPU usage in daily operation). |
| **RAM** | **512 MB** (128 MB free in Docker) | **1 GB** (dedicated mini-PC / VM) | The compiled native Hub process itself uses only **~20–30 MB** RAM (runs cleanly under Docker `--memory 96m`). |
| **Storage — Disk Image / VM (`.img.xz` / `.qcow2`)** | **8 GB** (strict minimum) | **16 GB** (32 GB comfortable) | ~1.7 GB used on first boot, plus headroom for 1-click worker image sync (`essaim.img.xz` ~1.15 GB + WSL/APK ~150 MB), NVIDIA/ROCm GPU driver cache (~400–600 MB per version), and SQLite history. VM resize: `qemu-img resize essaim-hub-<version>-amd64.qcow2 +12G`. |
| **Storage — Docker (Raspberry Pi / NAS / Linux)** | **4 GB free** (strict minimum) | **8–16 GB free** | ~1.3 GB `.tar` archive (removable after `docker load`), ~1.4 GB loaded Docker image, plus the `essaim-hub-data` volume (~1.3 GB synced worker images + ~0.5–1.5 GB GPU driver cache + temporary `.part` download headroom). |
| **Network** | Private LAN (TCP `8420`) | Wired Ethernet | Same LAN as workers (`network_mode: host` in Docker, `bridge` NIC on Proxmox/QEMU VMs). |

### Default Maintenance SSH Credentials (`.img.xz` / `.qcow2` & Bare-Metal Rigs)

* **Username**: `essaimos` (member of `sudo`)
* **Default password**: `essaimos-pass` (**mandatory change on first login** via console or SSH)
* **Security**: SSH is restricted to the local LAN (and Tailscale) and direct `root` SSH login is disabled (`PermitRootLogin no`). Daily management stays in the browser (`http://essaim-hub.local:8420`). On Docker installs, SSH belongs to the host OS.

### Supported Native RGB, Cooler Displays, AIOs & Case Fan Hardware (Bare-Metal Linux)

Bare-metal workers include built-in native hardware control for RGB lighting, cooler displays, AIO watercoolers, and motherboard PWM case fans (zero OpenRGB or heavy daemon required). Under Windows WSL2, Windows keeps control of case fans and LEDs.

| Category | Supported Models & Chipsets | Bus / IDs | Capabilities |
|---|---|---|---|
| **Cooler Digital Displays** | **XPG MAESTRO PLUS 62DA** (3-zone 7-segment) & **DeepCool Digital** (AK400/AK500/AK620/AG/LS/LT Digital) | USB (`125F:7601`), HID (`3633:*`) | Live GPU/CPU temps, load % & RAM (Auto, CPU, GPU, Hybrid, 5 s Cycle, Custom, °C/°F, Night Mode; hybrid native `usbfs`/HID + [`xpg-maestro-62da-linux`](https://github.com/ESSAIM-OS/xpg-maestro-62da-linux)) |
| **AIO Coolers, USB Hubs & PSUs** | NZXT Kraken X/Z/Elite, Corsair iCUE Commander/Hydro/HX-RMi-AXi, Aquacomputer D5 Next/Quadro/Octo, ASUS ROG Ryujin/Ryuo, MSI CoreLiquid, Lian Li Galahad II/Uni Fan, Asetek/EVGA | USB HID / Bulk ([`ESSAIM-OS/liquidctl`](https://github.com/ESSAIM-OS/liquidctl), 60+ IDs) | Liquid temp, pump/fan RPM, PSU W, pump safety floor `>=40%`, `100%` emergency at `48 °C` liquid, RGB sync, 0 Python processes if no AIO attached |
| **Gigabyte / AORUS Motherboards** | ITE `IT8297`, `IT5702`, `IT5711` (AORUS / Gaming / Ultra Durable AM4, AM5, LGA1700/1851 — e.g. B850M AORUS ELITE, B650 EAGLE, X670/X870, Z690/Z790) | USB HID (`048D:*`) | Up to 11 onboard zones + 6 addressable 5 V ARGB headers per-LED (57 LEDs/strip, automatic GRB/RGB calibration) |
| **ASUS Aura Sync Motherboards & Hubs** | ASUS ROG / TUF / Prime USB Aura & addressable controllers (AM4, AM5, LGA1700/1851) | USB HID (`0B05:18F3`, `1939`, `19AF`, `1872`, `1867`, `193B`, `19B6`, `1A52`, `1A53`, `1AA6`, `1B11`, `1B7C`, `1B8F`, `1B9A`…) | Static color, Night blackout, GPU temp gauge & hive status |
| **MSI Mystic Light Motherboards** | MSI AM4 / AM5 / Intel boards (B550, B650, X670, B850, X870, Z690/Z790/Z890) | USB HID (`1462:*`, `0DB0:*`) | Onboard, JRGB, JRAINBOW & JCORSAIR zones: static color, Night blackout, GPU temp gauge & hive status (zero EEPROM wear) |
| **ASRock Polychrome Motherboards** | Steel Legend, Taichi, Pro RS, Phantom Gaming | USB HID (`26CE:01A2`) | 8 onboard & ARGB zones: static color, Night blackout, GPU temp gauge & hive status |
| **NVIDIA GPU I²C RGB** | **Gigabyte / AORUS RTX 50-Series** (`5090 / 5080 / 5070 Ti / 5070 / 5060 Ti / 5060 / 5050`), **RTX 20/30/40**, **ASUS ROG/TUF Aura**, **MSI Mystic Light** | NVIDIA I²C (`0x75`, `0x62–0x72`, `0x29`/`0x49`/`0x67`, `0x68`) | Static color, 1-click Night blackout, live GPU temp gauge & effects (PCI subsystem-verified) |
| **AMD Wraith Prism CPU Cooler** | Cooler Master / AMD Wraith Prism (via internal USB header cable) | USB HID (`2516:0051`) | Per-LED control of the 15-LED ring, fan blade LEDs, and AMD logo |
| **Generic Linux Kernel LEDs** | Any RGB / multicolor LED exposed by the Linux kernel (`*rgb*`, `*multicolor*`, `*aura*`, `*aorus*`, or `multi_intensity`) | `/sys/class/leds` | RGB color / brightness control & Night blackout |

* **Motherboard & USB PWM case fans (`/sys/class/hwmon`)**: auto-loads `nct6775` (Nuvoton), **`nct6683` (MSI AM4/AM5/Intel)**, `it87` (ITE `it8628`/`it8686`), `f71882fg`, `w83627ehf`, `gigabyte-wmi`, `asus-wmi-sensors`, `asus-ec-sensors`, `dell-smm-hwmon`, `corsair-cpro`, `nzxt-kraken2/smart2`, `aquacomputer_d5next`, and `gigabyte_waterforce` — supports BIOS Auto, Fixed % while mining, and **GPU-temp target** mode.
* **22 built-in lighting modes**: Stock, 1-click Night Blackout, Static Color, GPU Temp Gauge (green/gold/red), Hive Status, EDF Tempo Indicator, plus 16 smooth animations (Swarm Pulse, Cyber Bee, Plasma Reactor, Aurora Ice, Magma Forge, Heartbeat, Caterpillar, K2000 Scanner, Meteor Chase, Dual Vortex, Police Strobe, Lightning Storm, Beacon Flash, Starlight Twinkle, Matrix Rain, Party Disco).
* Want another RGB controller added? [Open an issue](../../issues/new/choose) with your `lsusb` and `i2cdetect -l` output.

### Checksums & Manifests

* [`releases/2.0.72/SHA256SUMS`](releases/2.0.72/SHA256SUMS) — Checksums for release `2.0.72`
* [`releases/2.0.72/SHA256SUMS.sig`](releases/2.0.72/SHA256SUMS.sig) — Detached Ed25519 signature for `2.0.72`
* [`releases/2.0.72/VERSIONS.txt`](releases/2.0.72/VERSIONS.txt) — Component versions bundled in `2.0.72`
* Full release history and verification instructions are published in [`CHANGELOG.md`](CHANGELOG.md) and on [**essaimos.com/en/releases**](https://essaimos.com/en/releases).

```bash
sha256sum -c SHA256SUMS
```

---

## Documentation & Live Demo (FR / EN / ES / DE)

* **Interactive Hub Live Demo (2× 5-GPU Linux Rigs + Windows WSL2)**: [essaimos.com/en/demo](https://essaimos.com/en/demo) ([FR: /demo](https://essaimos.com/demo) · [ES: /es/demo](https://essaimos.com/es/demo) · [DE: /de/demo](https://essaimos.com/de/demo))
* **Quick Install & Network Setup**: [essaimos.com/en/docs](https://essaimos.com/en/docs)
* **World Tariffs & Spot Simulator**: [essaimos.com/en/smart-energy](https://essaimos.com/en/smart-energy)
* **HiveOS Comparison**: [essaimos.com/en/compare](https://essaimos.com/en/compare)
* **Mobile App & Telegram Guide**: [essaimos.com/en/mobile-telegram](https://essaimos.com/en/mobile-telegram)
* **Ad Banners & Embeddable Media Kit**: [essaimos.com/en/banners](https://essaimos.com/en/banners) ([FR: essaimos.com/bannieres](https://essaimos.com/bannieres))

## Promo Banners & Media Kit ([`promo/`](promo/))

Want to link to or promote **Essaim OS** on a website, mining blog, forum, or social campaign? Use our hosted assets in [`promo/`](promo/) or copy ready-made HTML / Markdown / BBCode snippets from [**essaimos.com/en/banners**](https://essaimos.com/en/banners) ([FR](https://essaimos.com/bannieres)):

| Format | English (`-en`) | French (`-fr`) |
|---|---|---|
| **Fluid Animated Vector (960×176 SVG)** | [`essaim-banner-fluid-en.svg`](promo/essaim-banner-fluid-en.svg) | [`essaim-banner-fluid-fr.svg`](promo/essaim-banner-fluid-fr.svg) |
| **Leaderboard (728×90 PNG)** | [`essaim-banner-728x90-en.png`](promo/essaim-banner-728x90-en.png) | [`essaim-banner-728x90-fr.png`](promo/essaim-banner-728x90-fr.png) |
| **Medium Rectangle (300×250 PNG)** | [`essaim-banner-300x250-en.png`](promo/essaim-banner-300x250-en.png) | [`essaim-banner-300x250-fr.png`](promo/essaim-banner-300x250-fr.png) |
| **Social / Wide Display (1200×628 PNG)** | [`essaim-banner-1200x628-en.png`](promo/essaim-banner-1200x628-en.png) | [`essaim-banner-1200x628-fr.png`](promo/essaim-banner-1200x628-fr.png) |

```html
<a href="https://essaimos.com/en" target="_blank" rel="noopener">
  <img src="https://essaimos.com/promo/essaim-banner-fluid-en.svg"
       alt="Essaim OS — Self-hosted GPU & CPU mining OS"
       style="width:100%;max-width:960px;height:auto;border:0;display:block;" loading="lazy" />
</a>
```

<div align="center">
  <img src="promo/essaim-banner-fluid-en.svg" alt="Essaim OS fluid banner" width="760" />
</div>

## Support & Bug Reports

Found a bug with a GPU driver, electricity tariff preset, or installer?
[Open an issue](../../issues/new/choose) and attach your hardware model, release version, and logs.

---

> *Note: **Essaim OS** is proprietary, closed-source software (see [`LICENSE`](LICENSE)). This repository hosts public documentation, release manifests, and community issue tracking only — source code for Essaim OS is private, and official compiled binaries / disk images are distributed exclusively via [essaimos.com](https://essaimos.com).*
