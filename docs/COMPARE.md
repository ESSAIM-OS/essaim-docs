# Essaim OS vs HiveOS, RaveOS, minerstat & SimpleMining

An objective technical and cost comparison between **Essaim OS** and major cloud-managed cryptocurrency mining operating systems.

---

## Feature & Architecture Comparison

| Feature | **Essaim OS** | **HiveOS** | **RaveOS** | **minerstat** | **SimpleMining (SMOS)** |
|---|---|---|---|---|---|
| **Architecture** | **100% Self-Hosted LAN Hub (Native Compiled)** | Cloud-dependent SaaS | Cloud-dependent SaaS | Cloud-dependent SaaS | Cloud-dependent SaaS |
| **License / Distribution** | **Closed-source (proprietary)**, signed local binaries (`essaimos.com`) | Closed-source SaaS | Closed-source SaaS | Closed-source SaaS | Closed-source SaaS |
| **Works if Cloud / Internet is Down** | **Yes** (LAN Hub + 10-day offline Ed25519 token) | Partial (no dashboard / control) | Partial (no dashboard / control) | Partial (no dashboard / control) | Partial (no dashboard / control) |
| **Hub Footprint** | ~20–30 MB RAM (Raspberry Pi, Docker, NAS, VM) | Cloud only | Cloud only | Cloud only | Cloud only |
| **Free Tier** | **1 GPU/CPU rig free forever** + **unlimited micro Solo ASICs** | 1–4 rigs (pool restrictions apply on 2–4) | 1 rig free | 1 worker free | None (trial only) |
| **Paid Cost per Rig / Month** | **$1 / month** (billed per active Worker-Day) | $0.50 / GPU, up to $3 / month | $2 / month | ~$2 / month | $2 / month |
| **Windows Mining (No Dual-Boot)** | **Yes (isolated WSL2 + HiDPI tray launcher, 0 W `S4` Hibernate & native ACPI wake timer)** | No (Linux USB only) | No (Linux USB only) | Yes (Windows client) | No (Linux USB only) |
| **Per-GPU Xid Fault Isolation** | **Yes** (per `PCI_BUS_ID`, healthy GPUs keep mining) | Rig-wide watchdog reboot | Rig-wide watchdog reboot | Rig-wide actions | Rig-wide reboot |
| **Supervised OC Trial, Batch OC & Auto-Tune** | **Yes** (10-min trial, per-model Batch OC & algorithm-adaptive Auto-Tune v2.1) | Manual / external scripts | Manual | Manual / ClockTune | Manual |
| **PEARL FP8 (PIP-3) & RTX 50 Blackwell** | **Native open-kernel NVIDIA** (dual RTX 5080 ~400 MH/s / 200 MH/s/GPU, 1-click HiveOS/PoWSniper import) | Partial / manual | Partial | Partial | Partial |
| **Hot Driver & Optional Unofficial `nvdriver`** | **Official NVIDIA (default) + optional third-party unofficial open-source `nvdriver` (`nvidia_rs.ko`)** (GDDR7/`12V-2x6` `hwmon`, `810 MHz` GDDR7/PCIe Gen 1 low-power tuning, pre-Turing GTX/Volta fallback, 10-min auto-rollback) | Official NVIDIA only | Fixed image driver | Limited | Limited |
| **Global Smart Electricity Tariffs** | **Native** (EDF Tempo, HC/HP, TOU, Octopus Agile, PVPC, aWATTar, Tibber + auto-pause, WoL, Windows 0 W `S4` Hibernate/ACPI & Linux/WSL2 `Force power off` no-WoL/RTC) | Manual flat kWh rate | Manual flat kWh rate | Basic electricity cost | None |
| **Local Shelly Smart Plugs (Gen1–4)** | **Native LAN** (single or multi-worker shared prorata wall W/kWh, synchronized Graceful Off, Hardware Hard Reboot) | Third-party / manual | No | No | No |
| **Solo Micro ASICs (Bitaxe / NerdQAxe / Avalon Nano 3)** | **Native LAN** (free, AxeOS tuning, Best Diff, Block alerts) | Limited / ASIC Hub | No | Limited | No |
| **Native Linux RGB, Displays & AIOs** | **Built-in Native** (RTX 50 Blackwell `0x75`, Gigabyte IT5711, Wraith Prism, XPG 62DA, `liquidctl`) | No | No | No | No |
| **Zero-Port Remote Access** | **Embedded Tailscale Android App + Tailscale CGNAT (`100.64.0.0/10`) Workers + Private Telegram Bot** | Cloud web / app | Cloud web / app | Cloud web / app | Cloud web |
| **Self-Updating Control Plane & Multi-Lang** | **1-click Ed25519-signed Hub OTA** + **8-language Hub & Windows Launcher** (auto-detected OS locale) + auto-rollback | SaaS (EN-focused) | SaaS (EN/RU) | SaaS (Multi) | SaaS (EN) |
| **Custom Miner Sandboxing** | **Yes** (Linux namespaces + `nftables` LAN isolation & WSL2 `interop=false` / `automount=false`) | Runs as root | Runs as root | Standard process | Runs as root |

---

## Monthly Fleet Cost Comparison (Active GPU/CPU Rigs)

*Assuming 6+ GPUs per rig and any pool of your choice (no forced dev-fee pool lock-in). HiveOS charges $0.50 per GPU, up to $3 per rig, so it is cheaper with a single GPU per rig:*

| Active GPU/CPU Rigs | **Essaim OS** | **HiveOS** ($3/rig, 6+ GPUs) | **RaveOS / SMOS** ($2/rig) | **Annual Savings vs HiveOS** |
|---:|---:|---:|---:|---:|
| **1 rig** (+ Solo ASICs) | **$0 / mo** | $0 / mo | $0–$2 / mo | $0 |
| **3 rigs** | **$2 / mo** | $9 / mo | $4–$6 / mo | **$84 / yr** |
| **5 rigs** | **$4 / mo** | $15 / mo | $8–$10 / mo | **$132 / yr** |
| **10 rigs** | **$9 / mo** | $30 / mo | $18–$20 / mo | **$252 / yr** |
| **25 rigs** | **$24 / mo** | $75 / mo | $48–$50 / mo | **$612 / yr** |

> On Essaim OS, credits are deducted in **Worker-Days** only on days an additional worker actually mines — if your farm pauses during expensive electricity hours or summer heat, you pay nothing for idle days.

Try the interactive cost simulator and live 5-GPU dashboard demo at [**essaimos.com/en/compare**](https://essaimos.com/en/compare) and [**essaimos.com/en/demo**](https://essaimos.com/en/demo).
