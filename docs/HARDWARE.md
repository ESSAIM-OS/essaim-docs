# Supported Hardware & Native Linux Drivers — Essaim OS

Complete hardware compatibility reference for **Essaim OS** (Hub, GPU/CPU workers, Solo ASICs, Shelly smart plugs, RGB lighting, cooler displays, PWM case fans, and AIO liquid coolers).

---

## 1. Hub Hosts (`essaim-hub`)

| Platform | Artifact | Notes |
|---|---|---|
| **Raspberry Pi 3 / 4 / 5 & ARM64 SBCs** | `docker-arm64.tar` | `<2%` CPU, ~20–30 MB RAM (`--memory 96m`), SD-friendly single-transaction SQLite WAL |
| **Linux Servers & NAS** (Debian, Ubuntu, OpenMediaVault, TrueNAS, Synology, Unraid) | `docker-amd64.tar` | `network_mode: host` for automatic LAN discovery, WoL, ASICs & Shelly plugs |
| **Dedicated Mini-PC / x86_64 Bare-Metal** | `amd64.img.xz` | UEFI & legacy BIOS, 8 GB min / 16–32 GB recommended |
| **Proxmox VE / QEMU / KVM** | `amd64.qcow2` | Bridge NIC on same LAN as workers (`qemu-img resize ... +12G`) |

---

## 2. GPUs & CPUs (`essaim-agent`)

- **NVIDIA GPUs (Bare-Metal Linux USB)**: Full NVML overclocking (core lock/offset, memory lock/offset, power limit, fan target/curve, live hardware bounds probing), algorithm-adaptive **Auto-Tune v2.1** (`CoreBound` auto-`810 MHz` VRAM lock, `MemoryBound` DAG `+mem_offset` sweep, `Hybrid` core tuning), RTX 50-Series Blackwell (`RTX 5090`, `5080`, `5070 Ti`, `5070`, `5060 Ti`, `5060`, `5050`), RTX 40/30/20/16 series, plus Maxwell/Pascal/Volta support via the optional unofficial `nvdriver` module. Hot open-kernel driver & `nvdriver` channel switching via [ESSAIM-OS/essaim-drivers](https://github.com/ESSAIM-OS/essaim-drivers).
  - **`12V-2x6` / `12VHPWR` Connector Safety Monitoring (`v2.0.69+`)**: Live connector current (`A`), bus voltage (`V`), connector wattage (`W`), and per-pin breakdown (`B1..B6`) whenever supported by hardware (Blackwell RTX 50 `PMGR` shunts under Official NVIDIA or `nvdriver`, plus Ada RTX 40 / `nvdriver` Linux `hwmon` 6-pin sensors — cleanly hidden on 8-pin cards), with PCI-SIG / ATX 3.1 thresholds (`42 A` / `48 A`, `8.8 A` / `9.5 A` per pin, `< 11.55 V` / `< 11.40 V`), 30-day charts, and Telegram `alerte_12v2x6` alerts.
- **Optional Unofficial `nvdriver` (`0.4.0` – `0.5.1`, `nvidia_rs.ko`) Kernel Module Channel (`v2.0.61+`, [`ESSAIM-OS/nvdriver`](https://github.com/ESSAIM-OS/nvdriver))**: **Unofficial third-party community open-source experimental kernel driver** (not provided, certified, or supported by NVIDIA; **Official NVIDIA** remains the default recommended driver). Latest `0.5.1` rebases onto upstream `nvdriver 0.5.0` with upstream-merged PR [#3325](https://github.com/nvdriver/nvdriver/pull/3325) (`rmapi: translate R620 power-policy and fan-cooler SET_CONTROL`) and `GET_CONTROL` mask widening, matching `0.4.2` in 10-minute RTX 5080 / 5060 / 5050 `WildRig` `pearlhash` validation (`0` rejected shares). Selectable per rig alongside official NVIDIA open kernel modules (`4-step` live switch tracker, `10-minute` supervised safety trial with automatic rollback, `v2.0.62` automatic miner restoration after planned reboots, `v2.0.64` prominent unofficial UI badges, and `v2.0.68` **2-Card Driver Architecture UI** clearly separating `1 · Active Kernel Driver` from `2 · CUDA / NVML Runtime & GSP Firmware`):
  - **Exclusive Linux `hwmon` Telemetry & R620 GSP Fan Control**: Exposes live **GDDR7 VRAM junction temperature** (`temp3_input`: measured `58–64 °C` under load on RTX 5080), **GPU hotspot temperature** (`temp2_input`), and **`12V-2x6` / `12VHPWR` per-pin & rail currents (`curr1..6`, automatic overload safety alert above `9.8 A` per pin)** directly via `/sys/class/hwmon`, plus native R620 GSP fan speed & curve RPCs (`0.4.2`).
  - **Verified Live A/B RTX 5080 Benchmark (`0.4.2`) & Pre-Turing Revival**: Measured apples-to-apples on dual RTX 5080 (`GB203`, `WildRig 1.0.16`, `2685 / 810 MHz`) at **`457.80 TH/s` rock-solid** (`+1.52 TH/s` over `nvidia.ko 620.70.10`'s `456.28 TH/s` with zero CILP dips) @ **`370.8–373.4 W`** (`1.226–1.234 TH/W`) via `mining_mode=1` `16 ms` interrupt-driven WFI scheduling, **`18.1–19.2 W` total `P8` idle** (companion PCI audio functions in `D3hot`), **`14.9 MB` vs `22.1 MB` kernel RAM (`-32%`)**, and `0` Xid errors. Supports direct PCI-BDF OC & PCIe sysfs maps and **automatically loads for unbound pre-Turing GPUs** (**Maxwell, Pascal & Volta**: `GTX 9xx`, `GTX 10xx`, `P102/P104/P106`, `Tesla P4/P40/P100/V100`, `CMP 100-210`) rejected by `nvidia-kernel-open`.
- **AMD Radeon GPUs & Mixed NVIDIA + AMD Rigs (Bare-Metal Linux USB, `v2.0.57+`)**: Bundled `firmware-amd-graphics` and GRUB OverDrive unlock (`amdgpu.ppfeaturemask=0xffffffff`), `amdgpu` sysfs/hwmon monitoring & tuning (RX 5000 / 6000 / 7000 / 9000 RDNA 1–4), automatic Ryzen AM5 iGPU exclusion, hot ROCm OpenCL userspace switching (`essaim-rocm-compat`), and plug-and-play **mixed NVIDIA + AMD coexistence** on the same rig with per-slot OpenCL ICD / CUDA / ROCm isolation and automatic miner device-index translation (`WildRig`, `SRBMiner`, `lolMiner`, `BzMiner`, `Rigel`).
- **GPU Boot Hardening (`v2.0.58+`)**: Transient early-boot NVML retry cache, `nvidia-modprobe` before custom-miner sandbox launch, PCIe ASPM disabled, and deferred mining during active GPU driver switches.
- **Windows WSL2 Workers (`v2.0.60+`)**: NVIDIA CUDA GPUs + CPU mining inside Windows 10/11 WSL2 without dual-booting (Windows keeps GPU OC & driver control).
  - **Opt-in Windows Host Power Management (`0700` Isolated Bridge)**: Optional *“Allow Essaim to hibernate or power off this PC”* checkbox in `essaim-agent.exe` using a `0700 root:root` isolated host bridge while keeping `/etc/wsl.conf` `interop = false` and `automount = false` intact (miners never access Windows drives or executables).
  - **0 W `S4` Hibernate & Native ACPI Hardware Wake Timer**: Cleanly pauses GPU miners before sleeping to protect WSL2 CUDA (`/dev/dxg`), preserves open Windows apps/session (mining resumes automatically behind the Windows lock screen without storing any Windows password), wakes via **Ethernet Wake-on-LAN** AND/OR a native **Windows ACPI hardware wake timer** (even on Wi-Fi PCs without Ethernet WoL), displays a **20-second cancellable desktop countdown** before remote hibernate/shutdown/reboot, and supports Tariff Guard `Force power off (no WoL)` (`poweroff_force`) without touching Shelly smart plugs.
  - **HiDPI System Tray Launcher, Diagnostics & Tailscale CGNAT**: Native `125%`–`200%` 4K scaling, single-instance notification tray mode, passive update indicator, read-only Windows Fast Startup / Hibernate / Ethernet WoL diagnostics, signed PE `VERSIONINFO`, gentle rate-limited LAN discovery, and end-to-end **Tailscale CGNAT (`100.64.0.0/10`)** support.
- **CPUs (AMD Ryzen / EPYC, Intel Core / Xeon)**: `XMRig` & `SRBMiner` with automatic Huge Pages (2 MB / 1 GB), MSR optimization, hardware temperature selection (`k10temp`, `zenpower`, `coretemp`, Super I/O), thermal safety cutoff (`>=95°C` for 60 s), and optional anti-freeze thread reservation on shared/WSL2 PCs.

---

## 3. Solo & Industrial ASIC Miners (Direct LAN)

| Family | Supported Models | Protocol | Capabilities | Quota |
|---|---|---|---|---|
| **AxeOS Solo Miners** | Bitaxe Supra, Ultra, Gamma, Hex, NerdAxe, NerdQAxe | Local HTTP REST (`/api/system/info`, `PATCH /api/system`) | Live hashrate, J/TH, chip/VRM temps, pool/wallet editing, ASIC Auto-Tune (`v2.0.70+`), firmware updates (`v2.0.72+`), safe freq/voltage tuning (`100–1200 MHz`, `900–1450 mV`), Best Diff & Solo Block alerts | **Free** |
| **NerdMiner** | NerdMiner v2 | Local HTTP | Hashrate, shares, Best Diff, uptime | **Free** |
| **Canaan Avalon Nano** | Avalon Nano 3 | CGMiner TCP `:4028` | Hashrate, power, temperatures, fan RPM | **Free** |
| **Industrial CGMiner ASICs** | Antminer / Avalon CGMiner-compatible | CGMiner TCP `:4028` | Multi-hashboard monitoring, power, temps, fans, Auto-Tune on LuxOS profiles (experimental) | Standard |

---

## 4. Shelly Smart Plugs & Energy Meters (Local LAN, Zero Cloud)

| Generation | Supported Models | Protocol & Auth | Capabilities |
|---|---|---|---|
| **Gen2 / Gen3 / Gen4** | Shelly Plus Plug S, Plug S Gen3, Plug M Gen3, Plus 1PM, 1PM Mini Gen3, Plus 2PM, **Pro 1PM / 2PM / 4PM** (multi-channel), Pro EM-50, **Pro 3EM**, PM Mini Gen3 | Local HTTP RPC (`/shelly`, `/rpc/Shelly.GetStatus`, `/rpc/Switch.Set`) + **HTTP Digest SHA-256** | Exact wall `W`, `V`, `A`, `PF`, `Wh`, internal `°C`, relay ON/OFF, Read-Only mode, **multi-worker shared plug assignment (N:M)** with proportional wall-watt allocation (zero double-counting), synchronized Graceful Off (`<15 W`), Hardware Hard Reboot (`toggle_after=10`), 1 HTTP request per multi-channel device |
| **Gen1** | Shelly Plug S, Shelly Plug, Shelly 1PM, Shelly 2.5, Shelly EM, Shelly 3EM | Local HTTP REST (`/shelly`, `/status`, `/relay/<ch>`) + **HTTP Basic** | Wall `W`, `Wh` (`W·min/60` & `emeters`), `°C`, relay ON/OFF, Read-Only mode, **multi-worker shared plug assignment (N:M)**, synchronized Graceful Off, Hardware Hard Reboot (`timer=10`) |

---

## 5. Native RGB Lighting, Cooler Displays, AIOs & PWM Case Fans (Bare-Metal Linux)

Zero OpenRGB or Qt daemon required — direct native hardware drivers + Linux-optimized `liquidctl` bridge:

| Category | Models & Chips | Interface / ID | Capabilities |
|---|---|---|---|
| **Cooler Digital Displays** | **XPG MAESTRO PLUS 62DA** (3-zone 7-segment) & **DeepCool Digital** (AK400/AK500/AK620/AG/LS/LT Digital) | USB (`125F:7601`), HID (`3633:*`) | Native `usbfs`/HID drivers + optional bridge to [ESSAIM-OS/xpg-maestro-62da-linux](https://github.com/ESSAIM-OS/xpg-maestro-62da-linux) (Auto GPU/CPU, CPU, GPU, Hybrid, 5s Cycle, Custom, °C/°F, Night blackout) |
| **AIO Liquid Coolers, USB Hubs & PSUs** | NZXT Kraken X/Z/Elite & Smart Device, Corsair iCUE Commander / Hydro / HX-RMi-AXi, Aquacomputer D5 Next / Quadro / Octo / Farbwerk, ASUS ROG Ryujin / Ryuo, MSI MPG CoreLiquid, Lian Li Galahad II / Uni Fan, Asetek / EVGA | USB HID / Bulk ([ESSAIM-OS/liquidctl](https://github.com/ESSAIM-OS/liquidctl), 60+ IDs) | Liquid temp, pump & radiator RPM, PSU watts, pump control (safety floor `>=40%`, `100%` emergency at `>=48°C` liquid), RGB sync, `<0.5 ms` sysfs pre-scan (0 Python processes if no AIO attached, no Pillow) |
| **Gigabyte / AORUS Motherboards** | ITE `IT5711`, `IT5702`, `IT8297` (B850, X870, Z890, B650, X670, Z790…) | USB HID (`048D:*`) | 11 onboard zones + 6x 57-LED addressable ARGB strips (automatic GRB/RGB calibration) |
| **ASUS Aura Sync Motherboards & Hubs** | ROG / TUF / Prime USB controllers & addressable hubs (AM4, AM5, LGA1700/1851) | USB HID (`0B05:18F3, 1939, 19AF, 1872, 1867, 193B, 19B6, 1A52, 1A53, 1AA6, 1B11, 1B7C, 1B8F, 1B9A…`) | Static color, Night blackout, GPU temp gauge, hive status |
| **MSI Mystic Light Motherboards** | MSI AM4 / AM5 / Intel boards (B550, B650, X670, B850, X870, Z690/Z790/Z890) | USB HID (`1462:*`, `0DB0:*`) | Onboard + JRGB / JRAINBOW / JCORSAIR zones: static color, Night blackout, GPU temp gauge, hive status (zero EEPROM wear) |
| **ASRock Polychrome Motherboards** | Steel Legend, Taichi, Pro RS, Phantom Gaming | USB HID (`26CE:01A2`) | 8 onboard & ARGB zones: static color, Night blackout, GPU temp gauge, hive status |
| **NVIDIA GPU RGB (I²C)** | **Gigabyte / AORUS RTX 50-Series** (`5090 / 5080 / 5070 Ti / 5070 / 5060 Ti / 5060 / 5050`), **RTX 20/30/40**, **ASUS ROG/TUF Aura**, **MSI Mystic Light** | NVIDIA I²C (`0x75`, `0x62–0x72`, `0x29/0x49/0x67`, `0x68`) — PCI subsystem-verified | Static color, Night blackout, GPU temp gauge & effects (standalone RTX 50 driver: [ESSAIM-OS/gigabyte-rtx50-rgb-linux](https://github.com/ESSAIM-OS/gigabyte-rtx50-rgb-linux)) |
| **AMD Wraith Prism Cooler** | Cooler Master / AMD Wraith Prism (internal USB cable) | USB HID (`2516:0051`) | Per-LED 15-LED ring, fan blades, and AMD logo |
| **Generic Linux Kernel LEDs** | Any `*rgb*`, `*multicolor*`, `*aura*`, `*aorus*`, `multi_intensity` device | `/sys/class/leds` | Color / brightness & Night blackout |
| **Motherboard & USB PWM Case Fans** | `nct6775`, **`nct6683` (MSI)**, `it87` (`it8628`/`it8686`), `f71882fg`, `w83627ehf`, `gigabyte-wmi`, `asus-wmi-sensors`, `asus-ec-sensors`, `dell-smm-hwmon`, `corsair-cpro`, `nzxt-kraken2/smart2`, `aquacomputer_d5next`, `gigabyte_waterforce` | `/sys/class/hwmon` | BIOS Auto, Fixed 20–100%, or **GPU-temp target** (prevents BIOS regulating case fans on idle CPU temp) |

---

## 6. Multi-GPU BIOS Stability Guide (AM5 & NVIDIA RTX 50-Series Blackwell)

If a secondary GPU on a chipset slot or PCIe riser triggers `Xid 79 (GPU has fallen off the bus)`, `CUDA error: unspecified launch failure`, or hangs on shutdown, apply these BIOS settings:

| Motherboard | Primary Slot (`PCIEX16` CPU) | Secondary / Chipset Slots | Common Recommended Settings |
|---|---|---|---|
| **Gigabyte B650 EAGLE** *(BIOS F35+)* | **`Auto`** *(or `Gen4` on a riser — runs `Gen4 x8`/`x16`)* | **Force `Gen2`** *(all 3 lower slots are chipset `x1`; prevents unstable `Gen4 x1` negotiation on RTX 50xx)* | `Above 4G Decoding` = **Enabled**<br>`Re-Size BAR Support` = **Disabled**<br>`PCIe ASPM` = **Disabled**<br>`Secure Boot` = **Disabled** *(note: BIOS `F37+` re-enables Secure Boot by default)*<br>`AC BACK` = **Always On** |
| **Gigabyte B850M AORUS ELITE WIFI6E ICE** *(BIOS F11+)* | **`Auto`** *(native `Gen5 x16` on Ryzen 7000/9000; switch to `Gen4` only with a Gen4 riser or PCIe errors)* | **`Auto` or `Gen3`** *(dedicated chipset `PCIEX4` `Gen3 x4`; switch to `Gen2` only with a `x1` USB riser or `Xid 79`)* | `Above 4G Decoding` = **Enabled** *(mandatory with 2× 16 GB+ VRAM)*<br>`Re-Size BAR Support` = **Disabled** *(avoids 64-bit MMIO exhaustion in multi-GPU rigs)*<br>`PCIe ASPM` = **Disabled**<br>`Secure Boot` = **Disabled**<br>`AC BACK` = **Always On** |

> **USB Boot Tip (AM5 `xhci_hcd ... init fail, -19`)**: If boot stalls on `xhci_hcd 0000:xx:00.0: can't setup: -19` (`-ENODEV`) after adding GPUs, move the Essaim OS USB stick to a **black USB 2.0** or **CPU-direct top rear USB port**, enable `XHCI Hand-off`, and disable `IOMMU` + `PCIe ASPM`. After an `Xid 79` / `Xid 154` bus drop, perform a **full cold AC power cycle** (15–30 s off) so the missing GPU re-enumerates cleanly.
>
> **Built-in OS Safety (`v2.0.56+` / `v2.0.58+`)**: Bare-metal worker images configure a 45-second systemd shutdown/reboot watchdog (`ShutdownWatchdogSec=45s`) so a GPU that drops off PCIe (`Xid 79`) can never hang a remote reboot indefinitely, plus `v2.0.58+` GPU boot hardening (transient early-boot NVML retry cache, `nvidia-modprobe` before sandbox, PCIe ASPM disabled, and deferred mining during active driver switches).

---

## 7. Built-in USB Hardware Diagnostics & Rescue Modes (`v2.0.58+`)

Bare-metal Linux USB images (`essaim.img.xz`, `v2.0.58+`) include hardware diagnostic and recovery entries directly in the GRUB boot menu — zero extra USB stick required:

| GRUB Boot Entry | Kernel Parameter / Tool | What It Does |
|---|---|---|
| **Memtest86+ 7.20** | UEFI memory tester | Tests system RAM directly at boot before Linux loads (no second USB stick needed). |
| **Diagnostic Mode** | `essaim.diag=1` (`essaim-diag`) | Runs `essaim-diag` automatically on console and SSH — inspects PCIe topology, NVIDIA/AMD GPUs, USB controllers/xHCI, NVMe SMART, hardware sensors, network, and memory without starting miners. |
| **Safe Rescue Mode** | `essaim.safe=1` | Boots cleanly to SSH without loading NVIDIA/AMD GPU drivers or starting miners — ideal for recovering an unstable multi-GPU rig. |
| **Verbose Boot Mode** | Full console logs | Displays complete kernel and `systemd` boot output directly on screen to troubleshoot PCIe/USB initialization issues. |
