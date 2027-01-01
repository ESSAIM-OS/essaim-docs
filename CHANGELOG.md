# Changelog — Essaim OS

All notable user-facing enhancements, hardware drivers, Smart Energy features, and security updates in **Essaim OS** official signed releases.

Official compiled binaries and disk images (`SHA256SUMS` + detached Ed25519 `SHA256SUMS.sig`) are distributed exclusively via [**essaimos.com/en/releases**](https://essaimos.com/en/releases).

---

## `v2.0.72` — ASIC Firmware Updates from the Hub, AxeOS 2.15 Pools & ROCm 10

- **ASIC Firmware Updates from the Hub (Bitaxe, NerdAxe, NerdQAxe+)**: The **ASIC Tuning** page shows the installed version, the exact file the device expects, and a link to the official releases. Choose the file and the Hub checks its integrity and target model, sends it, then waits for the device to come back. Other changes to that device are blocked during the update.
- **AxeOS 2.15+ Pools**: Recent AxeOS versions store pools in a new list and silently ignore the older settings, so a pool change could appear to succeed without being applied. The Hub now uses the new format, keeps the other pools saved on the device, and reads the setting back to confirm it was applied.
- **Stratum V2 Cleanup**: Switching a device from a Stratum V2 pool to a standard pool now also clears the old protocol, key, and TLS settings.
- **NerdAxe Fan**: Automatic fan mode now uses the device's temperature control instead of a mode that NerdOS 2 runs at 100%.
- **Kryptex Logins**: Kryptex expects `wallet/worker` with a slash. The Hub (ASIC) and the agent (GPU and CPU miners) now send this format automatically; other pools are unchanged.
- **AMD ROCm 10**: The driver page now lists **ROCm 10.2.0**, which AMD publishes on a new repository. Installation, version switching, and removal are tested automatically, but it has not been tested on a physical Radeon card yet: ROCm 7.2.4 remains available.
- **Optional unofficial `nvdriver 0.5.1` (`ESSAIM-OS/nvdriver`)**: Added to the driver catalog on December 31, 2026 (also for Hubs on earlier versions), rebasing onto upstream `nvdriver 0.5.0` with upstream-merged PR [#3325](https://github.com/nvdriver/nvdriver/pull/3325) (`rmapi: translate R620 power-policy and fan-cooler SET_CONTROL`) and `GET_CONTROL` mask widening. In a 10-minute mining test on RTX 5080, 5060, and 5050 cards (WildRig, `pearlhash`), hashrate and power were level with `0.4.2`, with no rejected shares. Official NVIDIA drivers remain the recommended default.

---

## `v2.0.70` — ASIC Auto-Tune, 28 Prefilled Pools with Backup Pool & Pool-Side Stats

- **Hub-Driven ASIC Auto-Tune**: Finds the best frequency and core voltage for **AxeOS** devices (Bitaxe, NerdAxe, NerdQAxe+) for a chosen goal (**Eco**, **Balanced**, or **Maximum**) in about 40 minutes, while mining continues. Each step is measured, steps with hashing errors are rejected, and the winner is validated before being offered. Results are kept on the Hub and applied in one click.
- **Safety Limits**: Stays within the chip's official AxeOS range. Optional **Extended** mode adds at most `+15%` frequency and never exceeds the official maximum voltage. The sweep stops climbing at `66 °C` (chip) or `85 °C` (VRM) and returns to the original setting at once at `70 °C`. The original setting is saved before the first step and always restored at the end, on cancel, or after a Hub restart or power cut.
- **Avalon & LuxOS (Experimental)**: Compares the manufacturer power modes on Avalon and the firmware profiles on Antminer running **LuxOS**. These two paths have only been validated against simulated devices so far: watch the first run.
- **28 Prefilled ASIC Pools (BTC, BCH, DGB, LTC, KAS)**: Solo and shared pools with their published fees, custom entry, and an optional **backup pool**. The Hub warns when a pool expects an account name instead of a wallet address.
- **ASIC Mining Profiles**: Mining profiles can now target ASICs, so the same pool, wallet, and backup pool can be applied to several devices.
- **Pool-Side Stats**: The device page shows the hashrate seen by the pool, last share, and best difficulty for CKPool, Braiins Solo, Public Pool, NerdMiners, FindMyBlock, Ocean, and Parasite. The mining address is only sent to the pool the device already mines on.
- **ASIC Page**: Rename a device, change its address, and reboot it from the same header as GPU rigs. Fixes: manual fan speed is now applied, and the target temperature is limited to the `35–66 °C` range accepted by AxeOS.

---

## `v2.0.69` — `12V-2x6` / `12VHPWR` Connector Current, Voltage & Per-Pin Safety Monitoring

- **Automatic `12V-2x6` / `12VHPWR` Telemetry (`PMGR` + Linux `hwmon` 6-Pin)**: Dynamically reports live connector current (`A`), bus voltage (`V`), connector wattage (`W`), and individual 6-pin currents (`B1..B6`) whenever supported by the GPU hardware (native NVIDIA Blackwell RTX 50-series `PMGR` connector shunts with Official NVIDIA drivers or `nvdriver`, plus Ada RTX 40-series & `nvdriver` Linux `hwmon` per-pin sensors) and stays cleanly hidden on legacy 8-pin cards.
- **PCI-SIG / ATX 3.1 Safety Thresholds & 30-Day History**: Evaluates live load & balance limits (warning `>= 42 A`, `>= 8.8 A`/pin, or `< 11.55 V`; critical `>= 48 A`, `>= 9.5 A`/pin, or `< 11.40 V`), displaying status in Fleet strips, Worker tables & alert banners, Comparator cards, 30-day GPU history charts (`rail_12v_a`, `rail_12v_v`), Machine 6-pin meters, and deduplicated Telegram **`alerte_12v2x6`** alerts.

---

## `v2.0.68` — 2-Card Driver Architecture UX & Verified `nvdriver 0.4.2` Live A/B Hardware Benchmark

- **2-Card Driver Architecture Summary (`Machine → Drivers`)**: Eliminates visual ambiguity when the optional unofficial `nvdriver` (`nvidia_rs.ko`) kernel module is active alongside NVIDIA userspace packages. Separates **`1 · Active Kernel Driver (GPU Hardware)`** (active kernel module owning `/dev/nvidia*`) from **`2 · CUDA / NVML Runtime & GSP Firmware`** (explicitly displaying **`CUDA / GSP only (nvidia.ko unloaded)`** when `nvdriver` is active, vs **`Kernel + CUDA / GSP`** when Official NVIDIA is active), reorders the active GPU kernel driver row first, and widens version dropdowns across all 8 Hub languages.
- **Verified Live A/B Silicon Benchmark (`nvdriver 0.4.2` vs `nvidia.ko 620.70.10`)**: Measured apples-to-apples on dual **RTX 5080 (`GB203`)** running **`WildRig NG 1.0.16`** (`pearlhash`, `2685 / 810 MHz`): **`457.80 TH/s`** rock-solid steady-state (`457.69–457.94 TH/s`, **`+1.52 TH/s`** over `nvidia.ko 620.70.10`'s `456.28 TH/s` with zero periodic CILP preemption dips) at **`370.8–373.4 W`** (`1.226–1.234 TH/W`), **`18.1–19.2 W` `P8` idle** (both companion PCI audio functions suspended in `D3hot`), and **`14.9 MB` vs `22.1 MB` kernel module RAM (`-32%`)**, `0` Xid errors.

---

## `v2.0.67` — Multi-Repository SemVer Miner Update Discovery (`WildRig NG 1.0.16`) & Hub LAN `SHA-256` Archive Cache

- **Multi-Repository SemVer Miner Discovery**: Tracks miner lineages across successor repositories (e.g. **`andru-kun/wildrig-ng`** `1.0.16` + legacy `andru-kun/wildrig-multi` unified under `WildRig`) using semantic version ordering (`1.0.16 > 0.52.3`, `1.98a > 1.98`, `v6.27.0 == 6.27.0`), `ETag` / `If-None-Match` (`304 Not Modified`), quota-free `releases.atom` + `expanded_assets` HTML fallback when GitHub REST API rate limits are exhausted, background 2-hour auto-refresh, and `POST /api/miner-releases/refresh-all`.
- **Hub LAN `SHA-256` Miner Archive Cache (`/miner-cache/...`) & Paused-Worker Updates**: The Hub downloads and `SHA-256`-verifies upstream miner archives once onto local storage and serves them over LAN to every worker (falling back cleanly to direct GitHub download if needed). Updating a miner on a paused or stopped worker installs and activates the new version without waking the miner.
- **Instant Miner API Socket Release**: Eliminates idle HTTP keep-alive socket retention on local miner telemetry ports (`18421+`) so rapid version switches bind immediately with zero port contention.

---

## `v2.0.66` — Unofficial `nvdriver 0.4.2` (`ESSAIM-OS/nvdriver`) R620 Fan Control, `16 ms` WFI `mining_mode` & `D3hot` Audio Power-Down

- **Public Mining-Optimized Fork ([`ESSAIM-OS/nvdriver`](https://github.com/ESSAIM-OS/nvdriver) `0.4.2`, Unofficial Non-NVIDIA)**: Adds native R620 GSP fan speed & curve RPCs (`NV_RM_RPC_GSP_MSG_FAN_CONTROL`), `mining_mode=1` interrupt-driven `16 ms` `WFI` polling scheduler (cutting host CPU kthread wakeups without starving GSP RPC queues), automatic `D3hot` PCI power-state transition on companion GPU HD-Audio functions (`-0.65 W` idle saving per card), and faster `P8` idle power decay (`0` Xid errors; Official NVIDIA remains default & recommended).

---

## `v2.0.65` — Per-Machine Host/Miner Uptime & Autonomous 24/7 Miner Watchdog

- **Live Per-Machine & Miner Uptime**: Displays host uptime and active miner session uptime across Fleet cards, Worker Control headers, and `Machine` system cards in all 8 Hub languages.
- **Autonomous 24/7 Miner Watchdog**: Continuously supervises active workloads outside 10-minute OC trials, Auto-Tune sweeps, active driver switches, and manual/tariff pauses — automatically restarting crashed miners, `0 H/s` stalls (`45 s` default after `90 s` post-start warmup), low-hashrate degradation (`< 50%` of observed peak hashrate), or optional new NVIDIA Xid faults, governed by a `300 s` cooldown and `4 restarts/hour` anti-loop circuit breaker (with optional bare-metal host reboot escalation and Hub/Telegram `watchdog_relance` events).

---

## `v2.0.64` — Prominent Unofficial `nvdriver` Transparency Badges & `nvdriver 0.4.1` Low-Power RTX 50xx Tuning

- **Explicit Unofficial Driver Warnings Across Hub UI (8 Languages)**: Clearly marks **`nvdriver` (`nvidia_rs.ko`)** everywhere in the Hub UI — Fleet cards, Worker headers, `Machine → Drivers` selector & callout banner, Driver Cache table, and switch confirmation modal — as an **Unofficial Third-Party Community Open-Source Experimental Driver** (neither provided, certified, nor supported by NVIDIA Corporation), keeping **Official NVIDIA (default · recommended)** clearly badged.
- **Single-Pass Low-Power `nvdriver 0.4.1` Sysfs Tuning (`essaim-agent`)**: Integrates `mem_clk_max_map` (`810 MHz` GDDR7 `P5` VRAM lock), live PCIe `Gen 1` link retraining (`force_pcie_gen_map`), `V/F` core lock (`gpc_clk_lock`), and native R620 `nvidia-smi -pl` power-limit translation across RTX 50-Series Blackwell (`GB202`–`GB207`) and Turing–Ada GPUs (reducing dual RTX 5080 VRAM+PCIe standby power by **`-59.3%`**, reaching `459.24 TH/s` @ `386–389 W` or Eco `422.56 TH/s` @ `332.1 W` / `1.27 TH/s/W`).

---

## `v2.0.63` — Bare-Metal USB Rootfs Disconnect Detection, Kernel `SysRq`/`reboot(2)` Emergency Fallback & GitHub Reachability Diagnostics

### Hardware Resilience & Remote Recovery
- **Bare-Metal USB Rootfs Offline Detection & RAM State Cache**: Detects mid-run USB flash drive / root filesystem disconnects (`/etc/os-release` or `/var/lib/essaim-agent` I/O errors) while retaining the last valid `state.json`, `image` version, and installed miner index in RAM. Surfaces a critical **System USB / disk offline** badge, red dashboard banner (8 languages), deduplicated `disque_hors_ligne` Hub event, and Telegram alert instead of misleading *"No active workload"* or *"Miner not installed"* prompts.
- **RAM Kernel `SysRq` + `reboot(2)` Remote Power Fallback**: When a bare-metal Linux worker's root USB drive drops offline and `systemd-run` / `systemctl` cannot execute from disk, remote **Reboot PC** and manual **Power Off** commands automatically fall back to in-memory kernel sync + Magic SysRq (`/proc/sysrq-trigger` `s`, `u`, `b`/`o`) and direct `reboot(2)` syscall so rigs remain remotely rebootable from the Hub.
- **Accurate GitHub Miner Reachability Diagnostics**: Blocks miner installation attempts cleanly when `rootfs_error` is active and distinguishes local DNS/TLS/network reachability failures from actual `HTTP 404` missing releases on GitHub.

---

## `v2.0.62` — Driver Reboot Miner Restart Fix, Clock-Skew Normalization & Full Responsive Hub UI

### Reliability & Fleet Telemetry
- **Planned-Reboot GPU Driver Switch Fix**: Fixed miner launch deferral after planned reboots when hot-switching NVIDIA kernel modules (`nvdriver` <-> official NVIDIA), reloading driver runtime nodes/services and clearing `REBOOT` phase before restarting mining units into the 10-minute supervised trial or rollback.
- **Agent Clock-Skew Normalization**: Hub poller automatically compensates when a worker host clock drifts beyond `120 s`, normalizing `control.events` timestamps, OC trial countdowns, and `driver.job` times to Hub time while clamping legacy future events during maintenance.

### Hub UI, 8-Language i18n & Synchronization
- **Responsive Hub Redesign & Hub OTA Check Polish**: Unified *Machine*, *Domotique / Smart Plugs*, *Remote Access (Tailscale)*, *License*, and *Overclock Profiles* layouts across Desktop, Tablet (`<=860px`), and Mobile (`<=600px`), fixed truncated action columns, Tailscale `undefined` badge interpolation, aligned driver selector controls, cleared stale OTA result badges, surfaced read-only check timestamps, and synced header version badges immediately after updates.
- **Complete 8-Language UI & Image Version Sync**: Full French/English/Spanish/German/Italian/Portuguese/Chinese/Indonesian coverage and accurate per-image version/SHA-256 sync tracking.

---

## `v2.0.61` — Optional Unofficial `nvdriver 0.4.0` Kernel Channel, 1-Click Hub OTA & 8-Language Windows Launcher

- **Unofficial Community Open-Source `nvdriver 0.4.0` (`nvidia_rs.ko`) Channel**: Third-party experimental open-source kernel module (non-NVIDIA; Official NVIDIA remains default & recommended) hot-switchable alongside official NVIDIA open kernel modules (`Settings → Drivers` & rig `Machine` tab) with a **`4-step` live switch tracker**, **`10-minute` supervised trial**, and automatic rollback. Exposes live Linux `hwmon` **GDDR7 VRAM junction temperature** (`58–64 °C` under RTX 5080 load), GPU hotspot, and **`12V-2x6` / `12VHPWR` per-pin & rail currents** (automatic overload fault above **`9.8 A` per pin**); supports direct per-BDF OC sysfs maps; auto-loads on unbound pre-Turing **Maxwell / Pascal / Volta** GPUs (`GTX 9xx`/`10xx`, `P102–P106`, `Tesla P4/P40/P100/V100`, `CMP 100-210`) rejected by `nvidia-kernel-open`; and achieved **`457.05 TH/s`** on `wildrig/pearlhash` on dual **RTX 5080 (`GB203`)** (`100.00%` parity vs `nvidia.ko`, `18.3 W` total `P8` idle, ~75 ms load + `3.27 s` GSP-RM boot, `0` Xid).
- **1-Click Signed Bucket OTA**: Self-hosted Hubs verify Ed25519 manifests (`SHA256SUMS.sig`) and upgrade container/appliance binaries and worker images directly from the Hub UI.
- **8-Language Windows Launcher (`essaim-agent.exe`)**: Automatic Windows locale detection, live in-app language switcher, and bilingual PE `VERSIONINFO`.

---

## `v2.0.60` — Windows WSL2 Host Power Management (`S4` 0 W Hibernate & ACPI Wake Timer), Tailscale CGNAT & HiDPI Tray Launcher

### Windows WSL2 Host Power Control (Opt-in & Isolated)
- **Opt-in Host Power Authorization**: Added *“Allow Essaim to hibernate or power off this PC”* (*« Autoriser l'Essaim à mettre en veille ou éteindre ce PC »*) checkbox in `essaim-agent.exe`.
- **Isolated `0700` Host Bridge**: Executes authorized power transitions across a `0700 root:root` isolated host bridge while keeping `/etc/wsl.conf` `interop = false` and `automount = false` intact so third-party closed-source mining binaries never access Windows drives (`C:\`) or Windows executables.
- **0 W `S4` Hibernate for Tariff Guard & Wake Tests**:
  - Cleanly pauses GPU miners before sleeping to protect WSL2 CUDA (`/dev/dxg`) across suspend/resume cycles.
  - Preserves open Windows applications and the active user session at **0 W** wall draw; mining resumes automatically behind the Windows lock screen upon wake-up without storing any Windows password.
  - Wakes automatically via **Wake-on-LAN (WoL)** AND/OR a native **Windows ACPI hardware wake timer** (waking the PC at off-peak hours even on Wi-Fi desktops or motherboards without Ethernet WoL).
- **20-Second Cancellable On-Screen Countdown**: Displayed on the Windows desktop before any remote hibernate, poweroff, or reboot. Clicking *Cancel* keeps the PC running for desktop use while keeping the miner paused for Tariff Guard.
- **Tariff Guard `Force power off (no WoL)` on Windows WSL2**: `poweroff_force` now also works on authorized Windows WSL2 workers and **never switches Shelly smart plugs**.

### Tailscale CGNAT & Windows Launcher UX
- **End-to-End Tailscale CGNAT (`100.64.0.0/10`)**: Supported across Windows WSL2 setup, worker firewall rules, Hub worker registration, and launcher discovery for zero-port remote workers.
- **Native HiDPI & System Tray Mode**: Full HiDPI scaling (`125%`–`200%` 4K displays) and single-instance System Tray behavior (closing the launcher folds to the Windows notification tray while running; double-clicking or re-launching focuses the existing window).
- **Readiness Diagnostics & AV Hygiene**: Passive launcher update indicator, read-only Windows Fast Startup / Hibernate / Ethernet WoL diagnostics, signed PE `VERSIONINFO` metadata, and gentle rate-limited LAN Hub discovery.

---

## `v2.0.59` — Tariff Guard `Force power off (no WoL)` Without Smart Plugs

- **Per-Rig `Force power off (no WoL)` (`poweroff_force`)**: Added to *Red Days & Tariff Guard* for rigs on Wi-Fi, non-WoL NICs, or untested BIOS WoL.
- **Pure Software Shutdown (Zero Shelly Switching)**: Calls `/v1/poweroff` (`require_wake: false`) without ever cutting or toggling Shelly smart plugs (neither on shutdown nor on resume), schedules the motherboard **RTC wake alarm** (`/sys/class/rtc/rtc0/wakealarm`) whenever supported by hardware, and preserves HTTP `409` protection while a 10-minute supervised overclock `trial` is running.
- **Safe Default Preserved**: The standard *Power off machine* Tariff Guard action retains mandatory verified Wake-on-LAN so unattended rigs are never powered down without a confirmed wake path.

---

## `v2.0.58` — USB GRUB Hardware Diagnostics (Memtest86+ 7.20, Diag & Safe Rescue), GPU Boot Hardening & Auto-Tune v2.1

### Built-in USB GRUB Diagnostics & GPU Boot Hardening
- **GRUB Diagnostic & Recovery Menu (`essaim.img.xz`)**: Bundled **Memtest86+ 7.20** (UEFI RAM testing with zero extra USB stick), **Diagnostic Mode** (`essaim.diag=1` auto-running `essaim-diag` on console/SSH for PCIe topology, NVIDIA/AMD GPUs, USB/xHCI controllers, NVMe SMART, sensors, network, and memory without starting miners), **Safe Rescue Mode** (`essaim.safe=1` clean SSH boot without loading NVIDIA/AMD GPU drivers or miners), and **Verbose Boot Mode**.
- **GPU Boot Hardening**: Added transient early-boot NVML retry cache, explicit `nvidia-modprobe` before custom-miner sandbox launch, PCIe ASPM disabled by default, and deferred miner startup while a hot GPU driver switch is in progress.

### Algorithm-Adaptive GPU Auto-Tune v2.1
- **Automatic Workload Classification**:
  - **`CoreBound`** (`pearlhash`, `alephium`, `radiant`, `sha3x`, `pyrinhash`, `blake3`, etc.): pre-locks NVIDIA VRAM live to **`810 MHz`** *before* sweeping core clocks so power and thermal telemetry match production, and saves `mem_clock: 810` in the generated OC profile.
  - **`MemoryBound` DAG** (`kawpow`, `firopow`, `autolykos2`, `etchash`, `ethash`, `fishhash`, `karlsenhashv2`, `octopus`, etc.): never locks memory low; sweeps `+mem_offset` carefully while monitoring VRAM temperature.
  - **`Hybrid` / Custom** (`nexapow`, `flux`, `xelishashv3`, etc.): optimizes core clock lock + core offset while leaving memory clocks untouched.
- **Convergence & Plateau Guards**: Adaptive moving-average window waits for slow-averaging miners (such as `WildRig`) to stabilize after large clock jumps, paired with a 2-step anti-false-plateau guard.

---

## `v2.0.57` — Full AMD Radeon RDNA 1–4 & Mixed NVIDIA + AMD Rigs

- **Out-of-the-Box AMD Radeon Support (`essaim.img.xz`)**: Bundled `firmware-amd-graphics` and unlocked AMD OverDrive in GRUB (`amdgpu.ppfeaturemask=0xffffffff`) for Radeon RX 5000 / 6000 / 7000 / 9000 GPUs, with automatic Ryzen AM5 integrated iGPU exclusion and 1-click hot ROCm OpenCL userspace switching (`essaim-rocm-compat`).
- **Plug-and-Play Mixed NVIDIA + AMD Rigs**: Per-slot OpenCL ICD / CUDA / ROCm environment isolation and automatic GPU device-index translation (`WildRig`, `SRBMiner`, `lolMiner`, `BzMiner`, `Rigel`) so NVIDIA and AMD workloads run side-by-side on the same bare-metal Linux rig with independent per-card OC and telemetry.

---

## Earlier Milestones (`v2.0.55` – `v2.0.56`)

- **`v2.0.56`**: Expanded native Linux RGB/PWM hardware matrix (ASUS Aura 17 PIDs, MSI Mystic Light & `nct6683`, ASRock Polychrome, DeepCool Digital, USB fan hubs), 45-second `systemd` shutdown/reboot watchdog (`ShutdownWatchdogSec=45s` against `Xid 79` PCIe bus hangs), and AM5 + RTX 50-Series multi-GPU BIOS stability guide.
- **`v2.0.55`**: Multi-worker shared Shelly smart plugs & meters (`N:M` proportional wall-watt split with zero double-counting, synchronized Graceful Off, deduplicated Telegram alerts), NVIDIA RTX 50-Series Blackwell **PEARL FP8 (PIP-3)** readiness (~400 MH/s on dual RTX 5080) with 1-click HiveOS / PoWSniper import, and 8 Hub UI languages (`FR, EN, ES, DE, IT, PT, ZH, ID`).
