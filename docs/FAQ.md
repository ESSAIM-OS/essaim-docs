# Frequently Asked Questions (FAQ) — Essaim OS

Direct technical answers about **Essaim OS**, self-hosted GPU/CPU/ASIC mining, pricing, Windows WSL2, NVIDIA RTX 50-Series Blackwell, Shelly smart plugs, and smart electricity tariffs.

---

## General & Pricing

### What is Essaim OS?
**Essaim OS** is a proprietary (closed-source), self-hosted cryptocurrency mining operating system and local-LAN fleet hub delivered as lightweight native compiled binaries. It manages bare-metal Linux USB rigs, Windows WSL2 PCs, and Solo/CGMiner ASICs from a local Hub running on a Raspberry Pi, Docker, mini-PC, or Proxmox VM — with zero cloud dependency (Hub web UI in 8 languages: FR, EN, ES, DE, IT, PT, ZH, ID).

### Is Essaim OS open-source?
**No.** Essaim OS (`essaim-hub`, `essaim-agent`, disk images, and mobile app) is **proprietary, closed-source commercial software** distributed exclusively as Ed25519-signed compiled binaries and disk images at [essaimos.com/en/releases](https://essaimos.com/en/releases) (1st GPU/CPU worker and micro Solo ASICs free forever; $1/month per additional active rig).
However, this repository (`ESSAIM-OS/essaim-docs`) publishes public documentation, `SHA256SUMS` manifests, and issue tracking, and the Essaim OS team separately maintains **standalone open-source Linux hardware drivers** ([`xpg-maestro-62da-linux`](https://github.com/ESSAIM-OS/xpg-maestro-62da-linux), [`gigabyte-rtx50-rgb-linux`](https://github.com/ESSAIM-OS/gigabyte-rtx50-rgb-linux), [`ESSAIM-OS/liquidctl`](https://github.com/ESSAIM-OS/liquidctl), and the optional unofficial third-party [`ESSAIM-OS/nvdriver`](https://github.com/ESSAIM-OS/nvdriver) fork).

### How much does Essaim OS cost compared to HiveOS?
- **1st GPU/CPU worker**: **Free forever** per Hub (no account or credit card required).
- **Micro Solo ASICs** (Bitaxe, NerdQAxe, NerdMiner, Avalon Nano 3): **Free forever** and excluded from worker quota.
- **Additional active GPU/CPU workers**: **$1/month** per active rig, counted in **Worker-Days** so powered-off or idle rigs do not consume credits.
- **HiveOS**: **$0.50 per GPU per month, up to $3 per rig**. Essaim OS is about 3× cheaper for farms of 3+ rigs with 6+ GPUs each; HiveOS is cheaper with a single GPU per rig.
- See the detailed breakdown in [Comparison vs HiveOS, RaveOS, minerstat & SimpleMining](COMPARE.md) or [essaimos.com/en/tarifs](https://essaimos.com/en/tarifs).

### What happens if my Internet connection goes down?
Unlike cloud-managed mining OSes, **Essaim Hub runs locally on your LAN (`:8420`)**. Your dashboard, worker monitoring, thermal protection, Shelly smart plugs, and overclocking continue operating locally. Ed25519-signed license tokens remain valid offline for **10 days**.

---

## Workers, GPUs & Windows WSL2

### Can I mine on a Windows gaming PC without wiping Windows?
Yes. Essaim OS includes a dedicated **Windows WSL2 launcher** (`essaim-agent.exe` + `essaim-wsl.tar.gz`) served directly by your local Hub. It runs CUDA GPU and CPU workloads inside an isolated WSL2 environment (`/etc/wsl.conf` keeps `interop = false` and `automount = false` so closed-source mining binaries never access Windows drives or executables) while keeping Windows intact.
- **HiDPI & System Tray Mode (`v2.0.60+`)**: Crisp native scaling (`125%`–`200%` 4K displays) and single-instance System Tray behavior (closing the launcher window folds cleanly into the Windows notification tray while mining runs; double-clicking or re-launching focuses the existing window).
- **Anti-Freeze & Readiness Diagnostics**: Optional **anti-freeze CPU thread guard** (reserves threads for Windows and lowers miner priority), passive launcher update indicator, read-only Windows **Fast Startup / Hibernate / Ethernet WoL** diagnostics, gentle rate-limited LAN Hub discovery, and end-to-end **Tailscale CGNAT (`100.64.0.0/10`)** support.

### Can Tariff Guard hibernate or power off my Windows WSL2 PC at 0 W and wake it automatically?
Yes, starting with **`v2.0.60`**, Windows WSL2 workers support opt-in **Windows Host Power Management**:
- **Opt-in & Strictly Isolated**: Check *“Allow Essaim to hibernate or power off this PC”* (*« Autoriser l'Essaim à mettre en veille ou éteindre ce PC »*) in `essaim-agent.exe`. Commands cross a dedicated `0700 root:root` isolated host bridge while preserving `/etc/wsl.conf` `interop = false` and `automount = false`.
- **0 W `S4` Hibernate (CUDA-Safe & Session-Preserving)**: Cleanly pauses GPU miners before sleeping to protect WSL2 CUDA (`/dev/dxg`), drops PC wall consumption to **0 W** while preserving all open Windows applications and your desktop session, and resumes mining automatically behind the Windows lock screen upon wake-up — **without storing any Windows password**.
- **Dual Wake Paths — Ethernet WoL + Native Windows ACPI Hardware Wake Timer**: Wakes automatically via **Wake-on-LAN** AND/OR a native **Windows ACPI hardware wake timer** (so even Wi-Fi PCs or motherboards without Ethernet WoL wake themselves automatically when off-peak rates return).
- **20-Second Cancellable Desktop Countdown**: Before any remote hibernate, shutdown, or reboot, a 20-second cancellable countdown appears on the Windows desktop. Clicking **Cancel** keeps your PC running while keeping the miner paused for Tariff Guard.

### Does Essaim OS support NVIDIA RTX 5090, RTX 5080, RTX 5070 Ti, and RTX 5060 (Blackwell)?
Yes. Bare-metal Linux workers include:
- **PEARL (PRL / PearlHash) FP8 (PIP-3) readiness** on native NVIDIA Blackwell FP8 Tensor Cores (dual RTX 5080 ~400 MH/s / 200 MH/s per GPU), with 1-click HiveOS / PoWSniper JSON & `.sh`/`.bat` import in the Code Window and rapid miner switching.
- **Live NVML hardware OC limit probing** (clocks, offsets, and power limits work immediately on new Blackwell cards without requiring a pre-hardcoded table or prior autotune).
- **Per-model Batch OC, algorithm-adaptive Auto-Tune v2.1** (`balanced`, `eco`, `max`), 48h per-device GPU/CPU history charts, and 10-minute supervised overclock trials with per-GPU `PCI_BUS_ID` Xid fault isolation.
- **Hot NVIDIA open-kernel driver switching & optional unofficial `nvdriver` (`0.4.0` – `0.5.1`, `nvidia_rs.ko`) channel** via [ESSAIM-OS/essaim-drivers](https://github.com/ESSAIM-OS/essaim-drivers) and [ESSAIM-OS/nvdriver](https://github.com/ESSAIM-OS/nvdriver) (with `0.5.1` rebased on upstream `0.5.0` plus merged PR [#3325](https://github.com/nvdriver/nvdriver/pull/3325)), featuring a `4-step` live switch tracker, `10-minute` supervised trial, automatic rollback, planned-reboot miner restoration (`v2.0.62+`), and a clear 2-card Driver Architecture UI (`v2.0.68+`).
- **Native Gigabyte / AORUS RTX 50-Series RGB control** over NVIDIA I²C `0x75` (also released standalone at [ESSAIM-OS/gigabyte-rtx50-rgb-linux](https://github.com/ESSAIM-OS/gigabyte-rtx50-rgb-linux)).

### What is `nvdriver` (`nvidia_rs.ko`), is it official, and why do I still see NVIDIA `620.x` listed next to it?
> [!WARNING]
> **Unofficial Third-Party Driver**: `nvdriver` (`nvidia_rs.ko`, [`ESSAIM-OS/nvdriver`](https://github.com/ESSAIM-OS/nvdriver)) is an **independent, community-developed open-source experimental kernel module** — it is **NOT an official NVIDIA driver** and is neither provided, certified, nor supported by NVIDIA Corporation. **Official NVIDIA** open kernel modules remain the **default and recommended** driver on RTX 20–50 rigs.

Starting in **`v2.0.61`** (expanded through **`v2.0.72`**), Essaim OS lets you optionally hot-switch bare-metal Linux workers between the default **Official NVIDIA** open kernel modules and **`nvdriver`** (`0.4.0` – `0.5.1`, where `0.5.1` is rebased on `0.5.0` with upstream-merged PR [#3325](https://github.com/nvdriver/nvdriver/pull/3325) for R620 power-policy/fan controls) with **10-minute supervised validation and automatic rollback**:
- **Why NVIDIA `620.x` stays installed (`v2.0.68` 2-Card Architecture UI)**: `nvdriver` (`nvidia_rs.ko`) replaces **only the Linux kernel module** (`nvidia.ko` is completely unloaded when `nvdriver` is active). The NVIDIA userspace package (`libcuda.so`, `libnvidia-ml.so`, `nvidia-smi`, and signed GSP firmware) remains on disk so CUDA miners and NVML tools keep working — shown clearly in `v2.0.68` as **`1 · Active Kernel Driver (GPU Hardware)`** vs **`2 · CUDA / NVML Runtime & GSP Firmware`** (`CUDA / GSP only (nvidia.ko unloaded)`).
- **GDDR7 VRAM & `12V-2x6` Safety Telemetry + R620 Fan Control**: Only `nvdriver` exposes live **GDDR7 VRAM junction temperature** (`58–64 °C` under RTX 5080 load), GPU hotspot temperature, and **`12V-2x6` / `12VHPWR` per-pin & rail currents** via standard Linux `hwmon` (flagging pin overload above **`9.8 A`**), plus native R620 GSP fan RPCs in `0.4.2`.
- **Pre-Turing GPU Revival**: Automatically loads on unbound **Maxwell, Pascal, and Volta** GPUs (`GTX 9xx`, `GTX 10xx`, `P102/P104/P106`, `Tesla P4/P40/P100/V100`, `CMP 100-210`) rejected by `nvidia-kernel-open`, with direct per-BDF overclocking via sysfs maps (`gpc_clk_max_map`, `mem_clk_max_map`, `gpc_clk_offset_map`, `mem_clk_offset_map`, `force_pcie_gen_map`).
- **Verified Live A/B RTX 5080 Benchmark (`0.4.2` vs `nvidia.ko 620.70.10`)**: Measured on dual RTX 5080 (`WildRig NG 1.0.16`, `pearlhash`, `2685 / 810 MHz`): **`457.80 TH/s` rock-solid** (`+1.52 TH/s` over `nvidia.ko`'s `456.28 TH/s` with zero CILP dips) @ **`370.8–373.4 W`** (`1.226–1.234 TH/W`), **`18.1–19.2 W` total `P8` idle** (companion PCI audio suspended in `D3hot`), **`14.9 MB` vs `22.1 MB` kernel RAM (`-32%`)**, and `0` Xid errors.

### Does Essaim OS automatically restart crashed or stalled miners and cache miner updates on LAN?
Yes:
- **Autonomous 24/7 Miner Watchdog & Per-Machine Uptime (`v2.0.65+`)**: Every worker reports live host & miner session uptime and monitors active miners outside OC trials, Auto-Tune, driver switches, and tariff pauses — automatically restarting crashed processes, `0 H/s` stalls (`45 s` after `90 s` warmup), or degraded hashrate (`< 50%` of observed peak) with a `300 s` cooldown and `4/hour` anti-loop circuit breaker.
- **Multi-Repo SemVer Miner Discovery (`WildRig NG 1.0.16`) & Hub LAN `SHA-256` Cache (`v2.0.67+`)**: The Hub discovers new miner releases across successor repositories (e.g. `andru-kun/wildrig-ng` + `wildrig-multi`) using `ETag` `304` caching and quota-free `releases.atom` fallback, caches `SHA-256`-verified archives once on the Hub (`/miner-cache/...`) for the whole LAN farm, and updates paused workers without waking their miners.

### Does Essaim OS monitor `12V-2x6` / `12VHPWR` connector current and protect against connector overheating or pin imbalance?
Yes, starting in **`v2.0.69`**. Whenever the GPU hardware exposes auxiliary power telemetry, `essaim-agent` automatically streams live **`12V-2x6` / `12VHPWR`** current (`A`), bus voltage (`V`), connector power (`W`), and individual 6-pin currents (`B1..B6`):
- **Supported sources**: Native **NVIDIA Blackwell RTX 50-series `PMGR`** connector shunts work out-of-the-box with Official NVIDIA drivers or `nvdriver`, while **Ada RTX 40-series** and `nvdriver` Linux `hwmon` expose per-pin currents. GPUs without `12V-2x6` sensors (such as standard 8-pin cards) automatically omit those UI sections.
- **PCI-SIG / ATX 3.1 Safety Thresholds & Alerts**: Warning triggers at `>= 42 A`, `>= 8.8 A` per pin, or `< 11.55 V`; critical triggers at `>= 48 A`, `>= 9.5 A` per pin, or `< 11.40 V`, surfacing alerts inline in Fleet, Worker banners, Machine 6-pin tables, 30-day charts, and deduplicated Telegram `alerte_12v2x6` alerts.

### How does algorithm-adaptive Auto-Tune v2.1 work?
Starting with **`v2.0.58`**, chained per-GPU Auto-Tune automatically classifies the active mining algorithm and adapts its sweep strategy accordingly:
- **`CoreBound` algorithms** (`pearlhash`, `alephium`, `radiant`, `sha3x`, `pyrinhash`, `blake3`, etc.): automatically pre-locks NVIDIA VRAM to **`810 MHz`** live *before* the sweep so power and thermal readings match production, then saves `mem_clock: 810` in the resulting OC profile.
- **`MemoryBound` DAG algorithms** (`kawpow`, `firopow`, `autolykos2`, `etchash`, `ethash`, `fishhash`, `karlsenhashv2`, `octopus`, etc.): never locks memory low; sweeps `+mem_offset` carefully while continuously monitoring VRAM temperature.
- **`Hybrid` / custom algorithms** (`nexapow`, `flux`, `xelishashv3`, etc.): leaves memory untouched and optimizes core lock + core offset only.
- **Stable convergence**: adaptive moving-average convergence waits for slow-averaging miners (such as `WildRig`) to stabilize after large clock jumps, paired with an anti-false-plateau guard requiring **2 consecutive non-gaining steps** before stopping.

### Does Essaim OS support Bitaxe, NerdQAxe, NerdMiner, and Avalon Nano 3?
Yes. Essaim Hub polls Solo and CGMiner ASICs directly over your local LAN:
- **AxeOS** (Bitaxe Supra, Ultra, Gamma, Hex, NerdQAxe): live hashrate, J/TH efficiency, chip & VRM temperatures, Best Diff record tracking, Solo Block Found alerts, remote pool/wallet editing, and safe frequency/voltage tuning (`100–1200 MHz`, `900–1450 mV` anti-overvoltage guard).
- **NerdMiner v2** & **Canaan Avalon Nano 3** (CGMiner API).
- Micro Solo miners are **free** and do not count against your GPU/CPU worker quota.

---

## Smart Energy & Shelly Smart Plugs

### Can Essaim OS auto-tune a Bitaxe or another ASIC?
Yes, starting in **`v2.0.70`**, from the device's **ASIC Tuning** page. Choose a goal (**Eco**, **Balanced**, or **Maximum**) and start; allow about 40 minutes on a Bitaxe, while mining continues.
- **AxeOS devices (Bitaxe, NerdAxe, NerdQAxe+)**: frequency and core voltage, within the chip's official range. **Extended** mode adds at most `+15%` frequency and never exceeds the official maximum voltage.
- **Avalon and Antminer on LuxOS**: experimental, by comparing power modes or firmware profiles. Watch the first run.
- **Power reading**: Eco and Balanced need a power measurement, from the device itself or from a linked Shelly plug. Without one, only Maximum is available.
- **Safety**: the original setting comes back at `70 °C`, at the end, on cancel, or after a power cut. Nothing changes until you click **Apply this setting**.

### Can I update the firmware of a Bitaxe or NerdQAxe+ from the Hub?
Yes, starting in **`v2.0.72`**, from the device's **ASIC Tuning** page. The Hub shows the installed version and the file to download from the manufacturer's official releases, then checks the file, sends it, and waits for the device to restart. Mining stops for about a minute: do not cut the power during that time. The Hub never installs a firmware on its own.

### Which electricity tariffs and Spot APIs are built in?
Essaim Hub supports **9 currencies** and:
- Fixed kWh rate
- Simple Off-Peak / Peak (HC/HP)
- Global 2-tier and 3-tier Time-of-Use (TOU) presets (France, Spain `2.0TD`, UK Economy 7 / Octopus Go, US, Canada, Australia, Switzerland)
- **EDF Tempo** (France Blue / White / Red days) with automatic Red-Day stop/shutdown, Windows WSL2 **`S4` 0 W Hibernate + native ACPI hardware wake timer** (`v2.0.60+`), verified Wake-on-LAN or Shelly wake-up, and optional per-rig **`Force power off (no WoL)`** (`v2.0.59+`) for non-WoL Linux & authorized Windows WSL2 rigs
- Live Spot APIs: **Octopus Agile** (UK), **REE PVPC** (Spain), **aWATTar** (DE/AT), and **Tibber**
- Configurable price-cap auto-pause and automatic resume when rates drop.

### Can Tariff Guard / Red Days sleep or shut down a rig without Wake-on-LAN (e.g. Wi-Fi)?
Yes, on both Bare-Metal Linux and Windows WSL2 workers:
- **Windows WSL2 PCs (`v2.0.60+`)**: With *“Allow Essaim to hibernate or power off this PC”* enabled in `essaim-agent.exe`, Tariff Guard can place the PC into **`S4` 0 W Hibernate** and program a native **Windows ACPI hardware wake timer** so the PC wakes automatically at off-peak hours even on Wi-Fi without Ethernet WoL (preserving open Windows apps and resuming behind the lock screen after a 20-second cancellable countdown). **`Force power off (no WoL)`** (`poweroff_force`) is also supported on authorized Windows WSL2 rigs and **never switches Shelly smart plugs**.
- **Bare-Metal Linux Rigs (`v2.0.59+`)**: *Red Days & Tariff Guard* provides a per-rig **`Force power off (no WoL)`** (`poweroff_force`) option for Linux rigs on Wi-Fi, non-WoL NICs, or untested BIOS WoL:
  - Runs a **pure software shutdown** (`/v1/poweroff` with `require_wake: false`) — it **never uses or switches Shelly smart plugs** (neither on shutdown nor on resume).
  - Still schedules the motherboard **RTC wake alarm** (`/sys/class/rtc/rtc0/wakealarm`) whenever supported by hardware.
  - Still protects active overclock trials (the agent refuses shutdown with HTTP `409` while an OC `trial` is running).
- The default **`Power off machine`** action preserves mandatory verified WoL so unattended rigs are never powered off without a verified wake path.

### How do Shelly smart plugs and energy meters work in Essaim OS?
Essaim Hub talks **100% locally over LAN HTTP** (no Shelly Cloud) to **Gen1** (`Plug S`, `1PM`, `2.5`, `EM`, `3EM`) and **Gen2/Gen3/Gen4** (`Plus Plug S`, `Plug S Gen3`, `Plug M Gen3`, `Plus 1PM/2PM`, `Pro 1PM/2PM/4PM`, `Pro EM`, `Pro 3EM`, `PM Mini`) with Basic and SHA-256 Digest auth:
- Replaces manual non-GPU overhead estimates with exact **wall power (`W`)**, voltage (`V`), current (`A`), power factor (`PF`), plug temperature (`°C`), and cumulative energy (`kWh`).
- **Multi-worker shared plugs (N:M, `v2.0.55+`)**: Assign one Shelly plug or circuit meter to **multiple rigs on the same power strip or breaker** — Essaim Hub splits the measured wall wattage proportionally across active linked workers (with **zero double-counting** in fleet totals and electricity bills), deduplicates Telegram alerts, and displays explicit warnings listing every linked worker before power actions.
- Supports **Read-Only mode** (blocks accidental power cuts), **synchronized Graceful Off** (sends Linux `/v1/poweroff` to every linked worker → waits for all linked rigs offline and `<15 W` for 10 s → cuts relay; aborts safely if any worker refuses), and **Hardware Hard Reboot** (`toggle_after=10` / `timer=10` run by the plug's internal timer so power always restores even if the network drops).

---

## Hardware RGB, Cooler Displays & Liquid Cooling

### Can I turn off or control Gigabyte RTX 5080/5090 and motherboard RGB on Linux without OpenRGB?
Yes. Bare-metal Essaim OS agents include a built-in native hardware driver (zero OpenRGB, zero Qt) supporting Gigabyte/AORUS Blackwell GPUs (`I2C 0x75`), RTX 20/30/40 GPUs, Gigabyte ITE motherboards (`IT5711`, `IT5702`, `IT8297`), AMD Wraith Prism (`2516:0051`), ASUS Aura Sync, and `/sys/class/leds` — with 1-click Night Blackout, live GPU temperature gauge, and 22 lighting effects. For non-Essaim Linux systems, use our standalone open-source driver [ESSAIM-OS/gigabyte-rtx50-rgb-linux](https://github.com/ESSAIM-OS/gigabyte-rtx50-rgb-linux).

### Are XPG MAESTRO PLUS 62DA cooler displays and AIO liquid coolers supported?
Yes:
- **XPG MAESTRO PLUS 62DA (`125f:7601`)**: hybrid native Linux `usbfs` driver + atomic `/run/essaim/display.json` bridge for [ESSAIM-OS/xpg-maestro-62da-linux](https://github.com/ESSAIM-OS/xpg-maestro-62da-linux) (modes: Auto GPU/CPU, CPU, GPU, Hybrid, 5s Cycle, Custom 3-zone, °C/°F, Night Mode).
- **AIO Liquid Coolers, USB Fan Hubs & USB PSUs**: powered by our Linux-optimized [ESSAIM-OS/liquidctl](https://github.com/ESSAIM-OS/liquidctl) fork (no Pillow, `<0.5 ms` sysfs pre-scan, 0 Python processes spawned when no AIO is attached, enforced pump safety floor `>=40%`, and `100%` emergency cooling at `>=48°C` liquid temp).

---

## Remote Access & Security

### Do I need to open ports on my router for mobile monitoring or remote Tailscale rigs?
No. The Android app embeds **Tailscale (`tsnet`)** directly inside the app (no separate VPN app or port forwarding required), **`v2.0.60+`** supports end-to-end **Tailscale CGNAT (`100.64.0.0/10`)** across Windows WSL2 setup, worker firewall rules, Hub worker registration, and launcher discovery, and the Telegram bot uses outbound-only long polling (`getUpdates`) with one-time pairing codes.

### What are the default SSH credentials for Hub disk images and bare-metal rigs?
Username `essaimos` (with `sudo`), default password `essaimos-pass` (forced change on first login). Direct `root` SSH is disabled and SSH is restricted to the local LAN.

---

## Troubleshooting: Boot, USB & Multi-GPU Stability

### My rig freezes at boot on `xhci_hcd 0000:xx:00.0: can't setup: -19` / `init fail, -19`
This error comes from a **USB 3.x host controller (`xhci_hcd`)** returning `-ENODEV` (`-19`) during PCIe resource allocation (commonly seen on AM5 B650/B850 motherboards when populating multiple GPU slots). If your Essaim OS USB boot stick is plugged into a port driven by that controller, Linux loses access to the root filesystem (`LABEL=ESSAIMROOT`) and boot stalls.
- **Immediate fix**: Move the Essaim OS USB stick to a **black USB 2.0 port** or a **CPU-direct rear USB port** (top I/O cluster), away from chipset USB 3.2 ports.
- **BIOS settings**: Set `XHCI Hand-off = Enabled`, `Above 4G Decoding = Enabled`, `Re-Size BAR Support = Disabled`, `IOMMU = Disabled`, and `PCIe ASPM = Disabled`.
- **Inspect hidden boot logs**: On USB images **`v2.0.58+`**, select **Verbose Boot Mode** directly from the GRUB menu (or on older sticks, press `e`, remove `quiet` from the `linux` line, and press `F10` to see every kernel message live).

### How do I test RAM or recover an unstable multi-GPU rig directly from the USB stick?
Bare-metal USB images **`v2.0.58+`** bundle built-in hardware diagnostics and recovery modes directly in the GRUB boot menu (no second USB stick needed):
- **Memtest86+ 7.20**: UEFI memory testing directly at boot.
- **Diagnostic Mode (`essaim.diag=1`)**: runs `essaim-diag` automatically on console and SSH (PCIe topology, NVIDIA/AMD GPUs, USB controllers/xHCI, NVMe SMART, sensors, network, and memory) without starting miners.
- **Safe Rescue Mode (`essaim.safe=1`)**: boots cleanly to SSH without loading NVIDIA/AMD GPU drivers or starting miners — ideal for recovering an unstable multi-GPU rig.
- **Verbose Boot Mode**: full kernel and `systemd` console logs.
- **`v2.0.58+` GPU boot hardening** also adds a transient early-boot NVML retry cache, `nvidia-modprobe` before sandbox launch, PCIe ASPM disabled, and deferred mining during active driver switches.

### One of my GPUs disappeared after boot or during mining (`Xid 79` / `Xid 154` / `Xid 13`)
When a GPU vanishes from the Hub (or a miner drops to `0 H/s`), check the Xid counters on the rig card:
- **`Xid 79` (*GPU has fallen off the bus*) + `Xid 154` (*Node Reset Required*)**: A GPU lost PCIe communication or power. A soft software reboot often **will not** bring it back — perform a **full cold power cycle** (shut down and cut AC power for 15–30 seconds, or run a Shelly Hardware Hard Reboot).
- **`Xid 13` / `Xid 43` (*Graphics Engine Exception* / *GPU stopped processing*)**: Unstable overclock (very common on mixed GPU models in the same rig — e.g. applying an RTX 5060's `+500 MHz` core offset to an RTX 5050). Reset OC to stock or set separate per-card OC profiles / run Auto-Tune per card.
- **Multi-GPU BIOS checklist (especially AM5 Gigabyte B650 / B850)**:
  - `Above 4G Decoding = Enabled` (mandatory for multi-GPU / 16 GB+ VRAM cards)
  - `Re-Size BAR Support = Disabled` (prevents 64-bit MMIO exhaustion in multi-GPU rigs)
  - Force **secondary / chipset PCIe slots to `Gen2`** (for `x1` slots or risers) or `Gen3` (dedicated `x4` slots), keeping primary `PCIEX16` on `Auto` (or `Gen4` on a riser)
  - `PCIe ASPM = Disabled`, `IOMMU = Disabled`, `AC BACK = Always On`
  - Double-check riser USB cables and dedicated PCIe power lines. See the detailed board-by-board table in [HARDWARE.md — Multi-GPU BIOS Stability Guide](HARDWARE.md#6-multi-gpu-bios-stability-guide-am5--nvidia-rtx-50-series-blackwell).
- **Adding an AMD GPU**: Bare-metal USB images **`v2.0.57+`** include `firmware-amd-graphics` and `amdgpu.ppfeaturemask=0xffffffff` out of the box (older USB sticks `< v2.0.57` must be reflashed to detect modern Radeon cards). Then install **ROCm** in 1 click from `Settings → Drivers` in Essaim Hub.

### Can NVIDIA and AMD GPUs coexist on the same rig?
Yes, starting with **`v2.0.57`** on Bare-Metal Linux USB rigs (not supported on Windows WSL2, where `/sys/class/drm` does not expose AMD GPUs):
- Essaim OS bundles `firmware-amd-graphics`, unlocks AMD OverDrive in GRUB (`amdgpu.ppfeaturemask=0xffffffff`), automatically filters out Ryzen AM5 integrated iGPUs, and isolates OpenCL ICD / CUDA / ROCm per miner slot while translating GPU indexes automatically for `WildRig`, `SRBMiner`, `lolMiner`, `BzMiner`, and `Rigel`.
- **Recommended setup**: Install **ROCm** from `Settings → Drivers`, then create **2 workloads** in your profile (Slot 1 assigned to your NVIDIA GPUs, Slot 2 assigned to your AMD GPUs) for accurate per-card hashrates, OC, and Auto-Tune.

### My rig refuses to boot the Essaim OS USB stick after a BIOS update
Motherboard BIOS updates (for example Gigabyte AM5 `F37+`) often reset settings to defaults and re-enable **Secure Boot**. Enter UEFI BIOS, set `Secure Boot = Disabled`, re-apply `Above 4G Decoding = Enabled` / `Re-Size BAR = Disabled` / `AC BACK = Always On`, and reboot.

### Why did a remote reboot hang after a GPU crashed (`Xid 79`)?
When a GPU drops completely off the PCIe bus (`Xid 79`), the Linux kernel can wait indefinitely while unloading the driver during shutdown. Bare-metal images **`v2.0.56+`** configure a **45-second systemd shutdown/reboot watchdog** (`ShutdownWatchdogSec=45s` / `RebootWatchdogSec=45s`), and pairing the rig with a local **Shelly smart plug** lets you trigger an autonomous hardware Hard Reboot (`toggle_after=10`) when a cold AC power cycle is required.
