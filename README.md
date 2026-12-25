<p align="center">
  <img src="app/assets/nekodrop.png" width="116" alt="Windows AirDrop — Signal Pane logo">
</p>

<h1 align="center">Windows AirDrop</h1>

<p align="center">
  <b>Native AirDrop on Windows using your built-in Wi-Fi card while staying online —<br>plus OPPO Share, Xiaomi Share, Google Quick Share, Huawei Share, LocalSend, and cross-ecosystem relay.</b><br>
  No USB dongle, no disabling Secure Boot, no Linux VM, and no Mac required.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-2D63E8?style=flat-square">
  <img alt="UI" src="https://img.shields.io/badge/UI-Rust%20%2B%20GPUI-BF4B2B?style=flat-square">
  <img alt="Themes" src="https://img.shields.io/badge/themes-13%20built--in-1B7A54?style=flat-square">
  <img alt="Status" src="https://img.shields.io/badge/status-pre--release%20(source%20only)-EE964B?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/license-GPL--2.0-1F1E1C?style=flat-square">
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#built-in-themes">Themes</a> ·
  <a href="#supported-protocols">Protocols</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#build--verification">Build &amp; CI</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#credits--license">Credits &amp; License</a>
</p>

---

> [!NOTE]
> **Development Status:** This repository is currently in active source customization (**no release has been published yet**). Automatic releases on push to `main` are disabled; installers are built only via manual workflow dispatch or when a `v*` tag is pushed.

> [!IMPORTANT]
> **Fork & Open-Source Attribution:** **Windows AirDrop** is a customized UI/UX and branding fork based on the open-source **[nekodrop](https://github.com/zheznanohana/nekodrop)** project (GPL-2.0, with GPUI linking exception). Core engines, radio backends, drivers, and internal protocols remain faithful to upstream so everything stays fast and reliable.

---

## Highlights

- **Signal Pane Visual Identity** — Redesigned geometric icon set across SVG, PNG (`512×512`, `150×150`), multi-size Windows `.ico` (`16` to `256`), System Tray states, GPUI header/About artwork, and WebView icons.
- **Warm & Friendly Theme System** — Ships with **4 new WCAG AA–verified themes** designed for comfortable, everyday use (**Warm Daylight**, **Terracotta Desk**, **Fresh Meadow**, and **Warm Evening**), alongside the 9 existing built-in themes.
- **Native Rust + GPUI Desktop Client** — Fast, GPU-accelerated Windows UI with Radar, Grid, and List views, Explorer context menu integration, System Tray controls, and drag-and-drop staging.
- **Stay Online While Using AirDrop** — Concurrent Wi-Fi mode keeps your router connection alive on supported built-in adapters while exchanging files directly with iPhone, iPad, and Mac.
- **Multi-Protocol Hub** — One clean desktop window for **AirDrop**, **OPPO Share (MTA v1/v2)**, **Xiaomi Share**, **Google Quick Share**, **Huawei Share**, and **LocalSend**.
- **Cross-Ecosystem Relay** — Forward incoming files automatically between devices across different ecosystems using rule-based relay.
- **Safe User-Mode Radio Stack** — No Secure Boot changes, no test-signing mode, and automatic driver hand-back to Windows Wi-Fi when restored or uninstalled.

---

## Signal Pane Brand Identity

<p align="center">
  <img src="docs/images/logo-showcase.png" width="100%" alt="Signal Pane logo across all 4 warm themes and Windows icon scales (16px to Tray)">
</p>

## Built-in Themes

<p align="center">
  <img src="docs/images/themes-showcase.png" width="100%" alt="Preview of Warm Daylight, Terracotta Desk, Fresh Meadow, and Warm Evening themes for Windows AirDrop">
</p>

Switch themes directly inside **Settings → General**. All four new themes are designed for approachable, clutter-free daily use and pass **WCAG AA contrast checks** (`≥ 4.5:1` for body text and primary buttons):

| Theme | Mode | Surface | Accent | Contrast (`Text/Card` · `Button`) | Character |
|---|---|---|---|---|---|
| **Warm Daylight** | Light | `#FAF8F5` | `#2D63E8` | `16.66:1` · `5.17:1` | Clean warm cream with crisp cobalt clarity |
| **Terracotta Desk** | Light | `#F7F2EC` | `#BF4B2B` | `16.37:1` · `4.93:1` | Cozy linen warmth with grounded terracotta coral |
| **Fresh Meadow** | Light | `#F3F7F4` | `#1B7A54` | `16.00:1` · `5.31:1` | Airy sage off-white with botanical emerald |
| **Warm Evening** | Dark | `#1E1D1B` | `#EE964B` | `13.02:1` · `7.72:1` | Soft warm graphite dark mode with amber accents |

You can also choose from the other 9 built-in themes (`Same as Windows`, `Colourful`, `Blue`, `Indigo`, `Teal`, `Rose`, `Ink manga`, `Comic`, and `macOS Glass`) or install custom `.nekotheme` packs by dragging them into **Settings → General**.

> See [docs/THEMES.md](docs/THEMES.md) for creating and validating custom `.nekotheme` packs.

---

## Supported Protocols

| Protocol | Target Devices | Transport | Notes |
|---|---|---|---|
| **Apple AirDrop** | iPhone · iPad · Mac | AWDL (IPv6) + BLE wake | Concurrent, On-Demand, or Dedicated AirDrop mode |
| **OPPO Share** | OPPO · OnePlus · realme | MTA v1/v2 (BLE + LAN / Wi-Fi Direct) | Real WFD credentials in On-Demand mode |
| **Xiaomi Share** | Xiaomi · Redmi · HyperOS | LAN / Lyra | Optional pinned adapter via `XiaomiInterface` |
| **Google Quick Share** | Pixel · Samsung · Android | mDNS · UKEY2 (LAN) | Works on standard Windows Wi-Fi / Ethernet |
| **Huawei Share** | Huawei · HarmonyOS | CoAP · DFile (LAN) | Runs in separate GPL-3.0 worker process |
| **LocalSend** | Windows · macOS · Linux · Mobile | mTLS · Port `53317` | Works without any special AirDrop driver |

> On PCs without a supported AirDrop Wi-Fi card, Windows AirDrop still installs cleanly with Windows-managed Wi-Fi and supports **LocalSend**, **Quick Share**, **OPPO Share**, **Xiaomi Share**, and **Huawei Share**.

---

## Hardware & Wi-Fi Card Compatibility

User-mode radio backends support selected adapters from:
- **Intel** — `AX200`, `AX201`, `AX203`, `AX210`, `AX211`, `AC 9560`, `BE200`, `BE201`, `BE211` (see notes per revision)
- **MediaTek** — `MT7902`, `MT7920`, `MT7921`, `MT7922`, `MT7925`, `MT7927`
- **Realtek** — `RTL8852BE`, `RTL8852CE`, `RTL8822CE`, `RTL8922AE`, plus selected USB adapters (`RTL8832CU`, `RTL8821CU`)
- **Qualcomm** — experimental On-Demand support for `WCN7850 / FastConnect 7800`

Check your exact PCI/USB hardware ID and supported mode in [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) and [docs/CARDS.md](docs/CARDS.md).

<!-- cards:begin -->
| Vendor | Backend | Cards | Modes | Tier |
|---|---|---|---|---|
| **Intel** | `iwxradio` | AX201 · Qu/QuZ<br><sub>8086:02F0 8086:06F0 8086:34F0 8086:3DF0 8086:4DF0 8086:43F0 8086:A0F0</sub> | Concurrent / On demand | <img src="docs/badges/tier-diamond.png" alt="Diamond" height="24"><br><sub>Common CNVi, not SoF/HR2.</sub> |
| **Intel** | `iwxradio` | AX200<br><sub>8086:2723</sub> | Concurrent / On demand | <img src="docs/badges/tier-diamond.png" alt="Diamond" height="24"><br><sub>Both concurrent race averages exceed 20 MB/s. TX / RX: 37.82 / 38.99 MB/s [#1](https://github.com/zheznanohana/nekodrop/issues/1) [#4](https://github.com/zheznanohana/nekodrop/issues/4)</sub> |
| **Intel** | `iwxradio` | AX210<br><sub>8086:2725</sub> | Concurrent / On demand | <img src="docs/badges/tier-platinum.png" alt="Platinum" height="24"><br><sub>The leaderboard groups AX210, AX211 and AX411. [#14](https://github.com/zheznanohana/nekodrop/issues/14) [#18](https://github.com/zheznanohana/nekodrop/issues/18)</sub> |
| **Intel** | `iwxradio` | AX211 · So<br><sub>8086:7AF0 8086:7A70 8086:51F0 8086:51F1 8086:54F0 8086:7F70</sub> | Concurrent / On demand | <img src="docs/badges/tier-diamond.png" alt="Diamond" height="24"><br><sub>Standard GF radio. Check subsystem and RF. [#9](https://github.com/zheznanohana/nekodrop/issues/9) [#133](https://github.com/zheznanohana/nekodrop/issues/133)</sub> |
| **Intel** | `iwxradio` | AX411 / Killer AX1690 · So<br><sub>8086:7AF0 8086:7A70 8086:51F0 8086:51F1 8086:54F0 8086:7F70</sub> | Concurrent / On demand | <img src="docs/badges/tier-platinum.png" alt="Platinum" height="24"><br><sub>GF4 radio. Family scores are not model scores. [#7](https://github.com/zheznanohana/nekodrop/issues/7)</sub> |
| **Intel** | `iwxradio` | AX203 / AX211 · Arrow Lake<br><sub>8086:7740</sub> | Concurrent / On demand | <img src="docs/badges/tier-platinum.png" alt="Platinum" height="24"><br><sub>HR / GF; see BE201 for FM boards. [#30](https://github.com/zheznanohana/nekodrop/issues/30)</sub> |
| **Intel** | `iwxradio` | AC 9560 / 9462 · Qu/QuZ<br><sub>8086:02F0 8086:06F0 8086:34F0 8086:3DF0 8086:4DF0 8086:43F0 8086:A0F0</sub> | Concurrent / On demand | <img src="docs/badges/tier-platinum.png" alt="Platinum" height="24"><br><sub>Supported CNVi platforms only, excluding A370 and 9DF0.</sub> |
| **Intel** | `iwxradio` | AX201 · SoF/HR2<br><sub>8086:7AF0 8086:7A70 · 00748086</sub> | Concurrent / On demand | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>00748086 only. Width limits on 44 / 149; no race RX. TX / RX: 54.86 / — MB/s</sub> |
| **Intel** | `iwxradio` | AX211 · Ma<br><sub>8086:7E40</sub> | Concurrent / On demand | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>Retest cross-channel speeds. #551 and #552 pending. [#246](https://github.com/zheznanohana/nekodrop/issues/246) [#549](https://github.com/zheznanohana/nekodrop/issues/549) [#551](https://github.com/zheznanohana/nekodrop/issues/551) [#552](https://github.com/zheznanohana/nekodrop/issues/552)</sub> |
| **Intel** | `iwxradio` | AX211 · Bz / GF<br><sub>8086:A840 · 00908086 00948086 00988086 009C8086</sub> | Concurrent / On demand | <img src="docs/badges/tier-bronze.png" alt="Bronze" height="24"><br><sub>Built in. Needs two-way evidence for this variant. [#383](https://github.com/zheznanohana/nekodrop/issues/383)</sub> |
| **Intel** | `iwxradio` | AX211 · Panther Lake GF<br><sub>8086:E440 · 00948086</sub> | Concurrent / On demand | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>GF subsystem; two-way test on one PC. [#428](https://github.com/zheznanohana/nekodrop/issues/428)</sub> |
| **Intel** | `iwxradio` | BE200<br><sub>8086:272B</sub> | Concurrent / On demand 🧪 | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>Experimental concurrent mode; retest cross-channel startup and recovery. [#438](https://github.com/zheznanohana/nekodrop/issues/438) [#439](https://github.com/zheznanohana/nekodrop/issues/439) [#528](https://github.com/zheznanohana/nekodrop/issues/528) [#617](https://github.com/zheznanohana/nekodrop/issues/617)</sub> |
| **Intel** | `iwxradio` | BE201 · FM<br><sub>8086:A840 8086:7740</sub> | Concurrent / On demand 🧪 | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>Exclude AX211 on A840. On 7740: 00E0 / 00E4 / 00E8 / 00EC (8086) only. [#540](https://github.com/zheznanohana/nekodrop/issues/540) [#656](https://github.com/zheznanohana/nekodrop/issues/656)</sub> |
| **Intel** | `iwxradio` | BE211 · Panther Lake WH<br><sub>8086:E440</sub> | Concurrent / On demand 🧪 | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>Excludes 00948086. Retest long concurrent sessions. TX / RX: 14.85 / 6.02 MB/s [#477](https://github.com/zheznanohana/nekodrop/issues/477) [#558](https://github.com/zheznanohana/nekodrop/issues/558) [#572](https://github.com/zheznanohana/nekodrop/issues/572)</sub> |
| **MediaTek** | `mtkradio` | MT7922 / AMD RZ616<br><sub>14C3:7922 14C3:0616 0B48:7922</sub> | Concurrent / On demand (5 GHz) | <img src="docs/badges/tier-diamond.png" alt="Diamond" height="24"><br><sub>Some systems report hand-back issues. Keep the OEM driver available. [#387](https://github.com/zheznanohana/nekodrop/issues/387) [#529](https://github.com/zheznanohana/nekodrop/issues/529) [#620](https://github.com/zheznanohana/nekodrop/issues/620)</sub> |
| **MediaTek** | `mtradio` | MT7925 / AMD RZ717<br><sub>14C3:7925 14C3:0717</sub> | Concurrent / On demand (5 GHz) | <img src="docs/badges/tier-diamond.png" alt="Diamond" height="24"><br><sub>MT7925 race values; tier based on prior tests, #547 pending. TX / RX: 40.25 / 14.85 MB/s [#547](https://github.com/zheznanohana/nekodrop/issues/547)</sub> |
| **MediaTek** | `mtradio` | MT7902<br><sub>14C3:7902</sub> | Concurrent / On demand (5 GHz) | <img src="docs/badges/tier-platinum.png" alt="Platinum" height="24"><br><sub>Concurrent mode requires 5 GHz. [#34](https://github.com/zheznanohana/nekodrop/issues/34) [#47](https://github.com/zheznanohana/nekodrop/issues/47)</sub> |
| **MediaTek** | `mtkradio` | MT7920<br><sub>14C3:7920</sub> | Concurrent / On demand (5 GHz) | <img src="docs/badges/tier-platinum.png" alt="Platinum" height="24"><br><sub>Two Acer Nitro two-way tests; 5 GHz concurrency and driver hand-back verified. [#490](https://github.com/zheznanohana/nekodrop/issues/490) [#505](https://github.com/zheznanohana/nekodrop/issues/505)</sub> |
| **MediaTek** | `mtkradio` | MT7921 / AMD RZ608<br><sub>14C3:7961 14C3:0608</sub> | On demand | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>7961: 41 TX / 49 RX MB/s in #643. Concurrent #644 not merged. [#623](https://github.com/zheznanohana/nekodrop/issues/623) [#643](https://github.com/zheznanohana/nekodrop/issues/643) [#644](https://github.com/zheznanohana/nekodrop/issues/644)</sub> |
| **MediaTek** | `mtradio` | MT7927 / AMD RZ738<br><sub>14C3:7927 14C3:6639 14C3:0738</sub> | On demand | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>Experimental, one two-way setup.</sub> |
| **Realtek** | `devourer` | RTL8852CE<br><sub>10EC:C852</sub> | On demand | <img src="docs/badges/tier-gold.png" alt="Gold" height="24"><br><sub>Two-way on-demand tests.</sub> |
| **Realtek** | `rtw89radio` | RTL8922AE<br><sub>10EC:8922</sub> | On demand | <img src="docs/badges/tier-gold.png" alt="Gold" height="24"><br><sub>22–33 MB/s. Does not include 892B. [#256](https://github.com/zheznanohana/nekodrop/issues/256)</sub> |
| **Realtek** | `rtw89radio` | RTL8922AE-VS<br><sub>10EC:892B</sub> | On demand | <img src="docs/badges/tier-bronze.png" alt="Bronze" height="24"><br><sub>Separate ID. Needs two-way and restore tests. [#533](https://github.com/zheznanohana/nekodrop/issues/533) [#534](https://github.com/zheznanohana/nekodrop/issues/534)</sub> |
| **Realtek** | `devourer` | RTL8852BE<br><sub>10EC:B852</sub> | On demand | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>B852: 32–40 MB/s both ways on one device; confirm B85B separately.</sub> |
| **Realtek** | `devourer` | RTL8852BE · B85B<br><sub>10EC:B85B</sub> | On demand | <img src="docs/badges/tier-bronze.png" alt="Bronze" height="24"><br><sub>Built-in ID. Retest this variant separately.</sub> |
| **Realtek** | `devourer` | RTL8822CE<br><sub>10EC:C822</sub> | On demand | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>One two-way setup. More samples needed.</sub> |
| **Realtek** | `devourer` | RTL8821CE<br><sub>10EC:C821</sub> | On demand | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>Two-way Mac transfer confirmed on 3.5.0 Stable. [#565](https://github.com/zheznanohana/nekodrop/issues/565)</sub> |
| **Realtek** | `devourer` | RTL8832CU / RTL8852CU · USB<br><sub>2357:0150</sub> | On demand · USB | <img src="docs/badges/tier-gold.png" alt="Gold" height="24"><br><sub>TP-Link, 200 MB both ways. [#531](https://github.com/zheznanohana/nekodrop/issues/531)</sub> |
| **Realtek** | `devourer` | RTL8821CU · USB<br><sub>0BDA:C820 · MI_02</sub> | On demand · USB | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>MI_02 only. Disable onboard MI_00 Bluetooth and use an external BLE adapter with peripheral support. [#525](https://github.com/zheznanohana/nekodrop/issues/525) [#599](https://github.com/zheznanohana/nekodrop/issues/599)</sub> |
| **Realtek** | `devourer` | RTL8811CU · USB<br><sub>0BDA:C811</sub> | On demand · USB | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>Wi-Fi only. Photos tested both ways; retest large files. [#614](https://github.com/zheznanohana/nekodrop/issues/614)</sub> |
| **Intel** | `iwmradio` | AC 9560 · Jefferson Peak<br><sub>8086:A370</sub> | On demand | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>Experimental on-demand, community two-way results, A370 only. [#653](https://github.com/zheznanohana/nekodrop/issues/653) [#659](https://github.com/zheznanohana/nekodrop/issues/659)</sub> |
| **Qualcomm** | `qcaradio` | WCN7850 · FastConnect 7800<br><sub>17CB:1107 · E0F7105B</sub> | On demand | <img src="docs/badges/tier-silver.png" alt="Silver" height="24"><br><sub>Automatic takeover restricted to verified E0F7105B (BDF: bus=pci,vendor=17cb,device=1107,subsystem-vendor=105b,subsystem-device=e0f7,qmi-chip-id=2,qmi-board-id=255); one-PC two-way (23.1 MiB/s RX / 30.8 MiB/s TX) and qcwlan restore. [#670](https://github.com/zheznanohana/nekodrop/issues/670)</sub> |

**[Adapter status & evidence ↗](https://nekodrop.studiozhe.com/cards/?lang=en)** · All supported cards / In progress / Not supported · 2026-12-22

TX / RX are top per-direction concurrent AirDrop race averages, not peaks. A dash means no result. Grouped models are not split. [Race](https://nekodrop.studiozhe.com/race/) · [Card Lab](docs/CARD-LAB.md)
<!-- cards:end -->

---

## Architecture

- **Desktop Client (`rust/crates/nekodrop-gpui`)** — Native Rust + GPUI interface (`nekodrop.exe`) with zero WebView overhead for rendering.
- **Core & Protocol Engines (`rust/crates/nekodrop-*`)** — Shared transfer engine, multi-call protocol host (`nekodrop-engine.exe`), separate Huawei Share worker, CLI, and optional MCP server.
- **Theme & Asset Layer (`app/assets/`, `app/client/Themes/`)** — Shared **Signal Pane** vector/bitmap icons and 13 built-in `.nekotheme` definitions consumed by both GPUI and Tauri/WebView2 (`ui/`).
- **System Service & Radio Stack (`driver/`, `*radio/`)** — `NekoDropService` manages adapter ownership, concurrent/on-demand switching, watchdogs, and safe rollback to stock Windows drivers.
- **Plugin System (`sdk/`, `plugins/`)** — Sandboxed third-party modules running via `nekodrop-plugin-host.exe` with manifest-enforced permissions.

> Deep dive: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md)

---

## Project Layout

```text
windows-airdrop/
├── app/
│   ├── assets/                 # Signal Pane SVG, PNG (512/150), multi-size ICO & tray icons
│   └── client/Themes/          # 13 built-in .nekotheme definitions (incl. 4 warm themes)
├── rust/crates/
│   ├── nekodrop-gpui/          # Primary native Rust + GPUI desktop UI
│   ├── nekodrop-desktop/       # Tauri / WebView2 desktop runtime & shared theme loader
│   ├── nekodrop-core/          # Settings, history, l10n, module management
│   ├── nekodrop-transfer/      # Shared atomic writes, space checks & progress tracking
│   ├── nekodrop-win-shell/     # System tray, toasts, hotkeys, Explorer integration
│   ├── nekodrop-service/       # Windows service managing Wi-Fi cards & radios
│   └── nekodrop-{airdrop,mta,mtav1,xiaomi,quickshare,localsend,huaweishare}/
├── ui/                         # Optional Vite + TypeScript frontend for Tauri
├── driver/ & *radio/           # User-mode radio backends (Intel/MediaTek/Realtek/Qualcomm)
├── installer/                  # Inno Setup 6 installer script (Windows AirDrop display branding)
└── docs/                       # Compatibility, architecture, themes, plugins & support guides
```

---

## Quick Start (When Ready to Use)

1. **System Requirements:** Windows 10 (build 19041+) or Windows 11 x64.
2. **Choose Your Mode:**
   - **Concurrent** — AirDrop + normal Wi-Fi online simultaneously on supported cards.
   - **On-Demand** — Uses Windows Wi-Fi normally and switches only during transfers.
   - **Dedicated AirDrop** — Reserves a secondary Wi-Fi card exclusively for AirDrop (for wired PCs or dual-card setups).
   - **Windows-managed Wi-Fi** — Skip AirDrop radio takeover and use LAN protocols (`LocalSend`, `Quick Share`, `OPPO`, `Xiaomi`, `Huawei`).
3. **Pick a Theme:** Open **Settings → General** and select **Warm Daylight**, **Terracotta Desk**, **Fresh Meadow**, or **Warm Evening**.
4. **Send Files:** Drag files onto a nearby device in Radar/Grid/List view, paste from clipboard (`Ctrl+V`), or right-click files in File Explorer.

> Full user manual: [docs/USAGE.md](docs/USAGE.md) · Supported file types: [docs/FILE-TYPES.md](docs/FILE-TYPES.md)

---

## Build & Verification

To avoid heavy local disk usage (`rust/target` can exceed 12 GB), **GitHub Actions** is the recommended way to compile, test, and package installers:

- **Verify workflow** (`.github/workflows/verify.yml`) — Runs workspace tests, self-tests, and version checks.
- **Build workflow** (`.github/workflows/build.yml`) — Builds `nekodrop-gpui`, protocol engines, radio backends, and the Inno Setup installer.
- **Release workflow** (`.github/workflows/release.yml`) — Configured to run **only manually** (`workflow_dispatch`) or when pushing a `v*` tag, so pushing to `main` never publishes a release unexpectedly.

### Local Theme / UI Preview & Validation

- **Validate Python/JSON theme assets** — Check `.nekotheme` syntax, unique IDs/orders, SVG XML, and WCAG AA contrast ratios with Python 3 + Pillow.
- **WebView2 UI typecheck** (optional, requires Node.js):
  ```powershell
  npm --prefix ui install
  npm --prefix ui run typecheck
  ```
- **Check Wi-Fi adapter compatibility** (Python 3.10+ only, no Rust build required):
  ```powershell
  .\dev.ps1 card
  ```

---

## Troubleshooting

- **Restore Windows Wi-Fi immediately:** Run the Start Menu entry **Windows AirDrop - restore Windows Wi-Fi** (`restore.cmd`), which hands the Wi-Fi card back to the vendor driver.
- **Generate a redacted diagnostic report:** Use **About & Updates → Report a bug** or run **Windows AirDrop - diagnostic report** (`report.cmd`).
- **Common issues & guides:** See [docs/SUPPORT.md](docs/SUPPORT.md).

---

## Credits & License

- **Upstream Project:** Based on **[zheznanohana/nekodrop](https://github.com/zheznanohana/nekodrop)** — see [docs/CREDITS.md](docs/CREDITS.md) and [CHANGELOG.md](CHANGELOG.md) for upstream contributors, protocol research, and third-party notices.
- **Customization in This Fork:** **Windows AirDrop** display branding, **Signal Pane** icon system, and the 4 warm & friendly built-in themes (**Warm Daylight**, **Terracotta Desk**, **Fresh Meadow**, **Warm Evening**).
- **License:** Distributed under **GPL-2.0** ([LICENSE](LICENSE)), with a [GPUI linking exception](docs/GPUI.md#gplv2-linking-exception) for the desktop client. Huawei Share (`nekodrop-huaweishare`) remains a separate GPL-3.0 worker process. All third-party licenses remain unchanged.

### Disclaimer

- **Windows AirDrop** is an independent open-source fork and is **not** affiliated with, sponsored by, or endorsed by Apple Inc., Microsoft Corporation, Google, OPPO, Xiaomi, Huawei, Intel, MediaTek, Realtek, or Qualcomm.
- **Windows**, **AirDrop**, **iPhone**, **iPad**, **Mac**, **Quick Share**, **OPPO Share**, **Xiaomi Share**, **Huawei Share**, and **LocalSend** are trademarks of their respective owners, used strictly to describe interoperability.
- Provided **"AS IS"** without warranty of any kind under GPL-2.0. Users remain responsible for complying with local regulations when operating wireless hardware.
