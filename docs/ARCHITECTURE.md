# System Architecture — Essaim OS

Technical overview of how **Essaim Hub**, **Essaim Agent**, **SQLite WAL storage**, **Ed25519 licensing**, and **remote access** work together on a local network. *(Essaim OS is proprietary, closed-source native compiled software distributed as Ed25519-signed binaries and disk images via [essaimos.com](https://essaimos.com).)*

---

## High-Level Topology

```mermaid
flowchart LR
    subgraph LAN["Private Local Network (RFC 1918 & Tailscale 100.64.0.0/10)"]
        Hub["essaim-hub (Native · :8420)\nSQLite WAL · Poller · Tariffs · Telegram"]
        Rig1["Bare-Metal Linux USB Rig\nessaim-agent (Native · :8421)\nNVML · AMD · RGB · 62DA · liquidctl"]
        Rig2["Windows PC (WSL2)\nessaim-agent.exe (HiDPI Tray + 0700 Bridge)\nS4 Hibernate · ACPI Wake · essaim-agent"]
        Asic["Solo / CGMiner ASIC\nBitaxe · NerdQAxe · Avalon Nano 3"]
        Shelly["Shelly Smart Plug / Meter\nGen1 REST · Gen2/3/4 RPC\n(1:1 or N:M shared rigs)"]
        Hub <-->|"Bearer Auth JSON"| Rig1
        Hub <-->|"Bearer Auth JSON"| Rig2
        Hub <-->|"HTTP / CGMiner TCP"| Asic
        Hub <-->|"HTTP Basic / Digest SHA-256"| Shelly
    end
    Phone["Android App (embedded Tailscale tsnet)"] -.->|"WireGuard P2P · 0 open ports"| Hub
    TG["Private Telegram Bot"] <-->|"Outbound getUpdates only"| Hub
```

---

## Core Components

### 1. `essaim-hub` (Local Fleet Orchestrator, Native Compiled + SQLite WAL)
- **Single compiled binary** serving both the REST API (`/api/*`) and the embedded zero-dependency SPA web interface on TCP `:8420` (available in 8 languages: FR, EN, ES, DE, IT, PT, ZH, ID), accepting worker registrations over private RFC 1918 LAN and **Tailscale CGNAT (`100.64.0.0/10`)** (`v2.0.60+`).
- **SD-Card-Friendly SQLite WAL**: Every polling cycle batches all worker metrics, per-device 48h GPU/CPU histories, Shelly wall-power readings (including exact proportional N:M shared-plug allocation with zero double-counting), workload histories, and events into **one single SQLite transaction**, with gapless 5-minute rollups (90-day retention) and 1-click full `.db` backup & verified restore.
- **Smart Energy Engine**: Evaluates fixed rates, HC/HP, global 2/3-tier TOU, France EDF Tempo, and live Spot APIs (`Octopus Agile`, `REE PVPC`, `aWATTar`, `Tibber`) hour-by-hour against recorded wall/GPU energy, triggering automatic pause, Windows WSL2 **`S4` 0 W Hibernate + native ACPI hardware wake timer** (`v2.0.60+`), verified Wake-on-LAN, Shelly relay wake-up, or per-rig **`Force power off (no WoL)`** (`poweroff_force`, `v2.0.59+` on bare-metal Linux and `v2.0.60+` on authorized Windows WSL2 — pure software shutdown with `require_wake: false`, Linux motherboard RTC wake alarm `/sys/class/rtc/rtc0/wakealarm` when supported, zero Shelly relay switching on shutdown or resume, and `409` active OC `trial` protection, while the default `Power off machine` action retains mandatory verified WoL).
- **Multi-Worker Shelly Safety & Alert Dedup**: A single Shelly plug or circuit meter can be assigned to multiple rigs (`shelly_plug_rigs` N:M join table). Graceful Off sends `/v1/poweroff` to every online linked worker and waits for all of them to go offline and drop below the cutoff threshold before switching the relay off; Telegram alerts for shared plugs are deduplicated to one notification per event.
- **Zero-Touch Reflash Relink**: Recognizes reflashed USB worker keys by IP or MAC and lets operators re-associate them without losing historical charts, overclock profiles, schedules, or Shelly bindings.

### 2. `essaim-agent` (Worker Daemon, Native Compiled)
- Runs on bare-metal minimal Debian USB rigs (`:8421`) and Windows WSL2 workers.
- **Multi-Workload Profiles & Per-Model Batch OC**: Up to 4 concurrent workloads per rig (GPU dual/split mining + CPU mining), indexed consistently by `CUDA_DEVICE_ORDER=PCI_BUS_ID`, with per-device 48h charts and grouped per-model overclocking.
- **10-Minute Supervised OC Trial & Per-GPU Rollback**: When tuning changes only card OC settings, a failing card (NVIDIA Xid, stuck GPU, miner crash, or >10% hashrate loss) rolls back individually while healthy GPUs continue mining uninterrupted.
- **Algorithm-Adaptive GPU Auto-Tune v2.1 (`v2.0.58+`)**: Automatically classifies workloads into `CoreBound` (`pearlhash`, `alephium`, `radiant`, `sha3x`, `pyrinhash`, `blake3`, etc. — pre-locks NVIDIA VRAM to `810 MHz` live before sweeping and saves `mem_clock: 810`), `MemoryBound` DAG (`kawpow`, `firopow`, `autolykos2`, `etchash`, `ethash`, `fishhash`, `karlsenhashv2`, `octopus`, etc. — sweeps `+mem_offset` while monitoring VRAM temperature without low memory lock), or `Hybrid` / custom (`nexapow`, `flux`, `xelishashv3`, etc. — core + offset only, memory untouched). Uses adaptive moving-average convergence (for slow-averaging miners like `WildRig`) and a 2-step anti-false-plateau guard, saving named OC profiles directly to the Hub for `balanced`, `eco`, or `max` objectives.
- **Built-in Boot Diagnostics, Safe Rescue & GPU Boot Hardening (`v2.0.58+`)**: Bare-metal USB GRUB menu bundles **Memtest86+ 7.20** (UEFI RAM test), **Diagnostic Mode** (`essaim.diag=1` auto-running `essaim-diag` for PCIe/GPU/USB-xHCI/NVMe SMART/sensors/network/memory without miners), **Safe Rescue Mode** (`essaim.safe=1`, clean SSH without loading NVIDIA/AMD drivers or miners), and **Verbose Boot Mode**. Boot hardening includes transient early-boot NVML retry cache, `nvidia-modprobe` before sandbox launch, PCIe ASPM disabled, and deferred mining during active driver switches.
- **`12V-2x6` / `12VHPWR` Power Connector Telemetry & Safety (`v2.0.69+`)**: Whenever supported by GPU hardware, `essaim-agent` polls native `PMGR` connector shunts (RTX 50 Blackwell) or Linux `hwmon` 6-pin rail sensors (`nvdriver` / Ada), evaluates PCI-SIG / ATX 3.1 warning/critical limits (`42 A` / `48 A`, `8.8 A` / `9.5 A` per pin, `< 11.55 V` / `< 11.40 V`), stores `rail_12v_a` and `rail_12v_v` in SQLite `device_samples`, and emits deduplicated Hub events and Telegram `alerte_12v2x6` alerts.
- **Hot GPU Driver Switching & Optional Unofficial `nvdriver` Kernel Channel**: Dedicated state machine (`essaim-driver-switch`) swaps precompiled **Official NVIDIA** open kernel modules (default & recommended), AMD ROCm OpenCL packages, or the optional **unofficial third-party community open-source `nvdriver` (`0.4.0` – `0.5.1`, `nvidia_rs.ko`, non-NVIDIA experimental)** channel fetched and SHA-256-verified by the Hub (with `0.5.1` rebased on upstream `0.5.0` plus merged PR [#3325](https://github.com/nvdriver/nvdriver/pull/3325)), featuring prominent unofficial UI warnings (`v2.0.64+`), a `4-step` live switch tracker, `10-minute` supervised stability trial, automatic rollback, and automatic miner restoration (`load_driver_runtime` + `start_miners`) after planned reboots (`v2.0.62+`). On `nvdriver`, `essaim-agent` reads live `hwmon` GDDR7 VRAM junction temperature, GPU hotspot, and `12V-2x6` per-pin current (`>9.8 A` pin overload fault), applies single-pass low-power per-BDF OC & PCIe sysfs maps (`mem_clk_max_map`, `force_pcie_gen_map`, `gpc_clk_max_map`, `gpc_clk_offset_map`, `mem_clk_offset_map`), and auto-loads for unbound pre-Turing Maxwell/Pascal/Volta GPUs.
- **One-Click Signed Hub OTA & Clock-Skew Resilience (`v2.0.61+` / `v2.0.62+`)**: Hub self-updates directly from the Web UI against Ed25519-signed release manifests in `dl.essaimos.com` (`ota_filename`, read-only update check timestamp with stale result clearing, and automatic rollback if post-update health checks fail). Fleet polling normalizes worker timestamps when an agent's wall clock drifts by more than `120 s`.
- **Windows WSL2 Isolated Host Power Bridge & HiDPI Tray Launcher (`v2.0.60+`)**: On Windows 10/11, `essaim-agent.exe` runs as a single-instance HiDPI (`125%`–`200%`) System Tray launcher (with signed PE `VERSIONINFO`, passive update indicator, read-only Fast Startup / Hibernate / Ethernet WoL diagnostics, gentle rate-limited LAN discovery, and Tailscale `100.64.0.0/10` setup). When *“Allow Essaim to hibernate or power off this PC”* is opted into, commands traverse a `0700 root:root` isolated host bridge while `/etc/wsl.conf` keeps `interop = false` and `automount = false` enforced so closed-source miners never access Windows drives or executables. Before `S4` 0 W Hibernate, shutdown, or reboot, the agent cleanly pauses GPU miners (protecting WSL2 CUDA `/dev/dxg`), shows a **20-second cancellable desktop countdown** (Cancel keeps the PC awake while keeping miners paused for Tariff Guard), schedules the native **Windows ACPI hardware wake timer** (alongside WoL), and resumes mining behind the Windows lock screen upon wake-up without storing any Windows password.
- **Custom Miner Sandbox & Tailscale Firewall Rules**: Third-party miners run in isolated Linux namespaces with `nftables` blocking private LAN and loopback targets, while worker control-plane firewall rules allow authenticated Hub traffic from private RFC 1918 subnets and Tailscale CGNAT (`100.64.0.0/10`).
- **Native Hardware Chassis Loop**: Direct built-in native control of PWM case fans, RGB controllers (Gigabyte/AORUS RTX 50 `I2C 0x75`, ITE `IT5711`, Wraith Prism, ASUS Aura, `/sys/class/leds`), XPG 62DA displays (`125f:7601`), and zero-overhead sysfs-gated `liquidctl` AIO bridge.

### 3. Resilient Ed25519 Licensing & Signed OTA
- The 1st GPU/CPU worker per Hub and micro Solo ASICs run free with no account.
- Paid Worker-Day packs issue **Ed25519-signed tokens** bound to the Hub's hardware `box_id`, valid offline for **10 days** during internet outages.
- Hub and agent OTA updates verify Ed25519 manifests and SHA-256 checksums before applying, with automatic rollback if the updated binary fails health checks.
