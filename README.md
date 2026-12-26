<p align="center">
  <img src="app/assets/nekodrop.png" width="116" alt="Windows AirDrop — logo Signal Pane">
</p>

<h1 align="center">Windows AirDrop</h1>

<p align="center">
  <b>AirDrop native di Windows menggunakan kartu Wi-Fi bawaan sambil tetap terhubung ke internet —<br>plus OPPO Share, Xiaomi Share, Google Quick Share, Huawei Share, LocalSend, dan relay lintas ekosistem.</b><br>
  Tanpa dongle USB, tanpa mematikan Secure Boot, tanpa VM Linux, dan tanpa perlu Mac.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-2D63E8?style=flat-square">
  <img alt="UI" src="https://img.shields.io/badge/UI-Rust%20%2B%20GPUI-BF4B2B?style=flat-square">
  <img alt="Tema" src="https://img.shields.io/badge/tema-13%20bawaan-1B7A54?style=flat-square">
  <a href="https://github.com/YudaHasibuan/windows-airdrop/releases/tag/v3.6.8"><img alt="Rilis" src="https://img.shields.io/badge/rilis-v3.6.8-EE964B?style=flat-square"></a>
  <img alt="Lisensi" src="https://img.shields.io/badge/lisensi-GPL--2.0-1F1E1C?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/YudaHasibuan/windows-airdrop/releases/download/v3.6.8/nekodrop-3.6.8-setup.exe"><b>Unduh Installer v3.6.8</b></a> ·
  <a href="#keunggulan-utama">Keunggulan</a> ·
  <a href="#tema-bawaan">Tema</a> ·
  <a href="#protokol-yang-didukung">Protokol</a> ·
  <a href="#kompatibilitas-kartu-wi-fi">Kartu Wi-Fi</a> ·
  <a href="#panduan-cepat">Panduan Cepat</a> ·
  <a href="#pemecahan-masalah">Pemecahan Masalah</a> ·
  <a href="#kredit--lisensi">Kredit &amp; Lisensi</a>
</p>

---

> [!TIP]
> **Rilis Terbaru:** Installer **`v3.6.8`** (`nekodrop-3.6.8-setup.exe`, ~23,1 MB) tersedia di **[Halaman Releases](https://github.com/YudaHasibuan/windows-airdrop/releases/tag/v3.6.8)**. Karena installer ini belum memakai sertifikat *code signing*, jika muncul layar biru **Windows SmartScreen**, cukup klik **More info → Run anyway** lalu izinkan prompt **Administrator (UAC)**.

---

## Keunggulan Utama

- **Identitas Visual Signal Pane** — Desain ikon geometris baru yang konsisten di SVG, PNG (`512×512`, `150×150`), `.ico` Windows multi-ukuran (`16`–`256`), ikon System Tray (`Waiting` / `↓ Receiving` / `↑ Sending`), header & halaman About GPUI, serta ikon WebView.
- **Sistem Tema Hangat & Ramah** — Hadir dengan **4 tema baru terverifikasi WCAG AA** yang nyaman dipakai harian (**Warm Daylight**, **Terracotta Desk**, **Fresh Meadow**, dan **Warm Evening**), melengkapi 9 tema bawaan lainnya.
- **Aplikasi Desktop Native Rust + GPUI** — Antarmuka cepat berbasis akselerasi GPU tanpa beban WebView untuk tampilan Radar, Grid, dan List, lengkap dengan menu klik kanan File Explorer, System Tray, dan *drag-and-drop*.
- **Tetap Online Saat Menggunakan AirDrop** — Mode *Concurrent* menjaga koneksi Wi-Fi router tetap aktif pada kartu bawaan yang didukung sambil mengirim/menerima file langsung dari iPhone, iPad, dan Mac.
- **Hub Multi-Protokol** — Satu jendela rapi untuk **AirDrop**, **OPPO Share (MTA v1/v2)**, **Xiaomi Share**, **Google Quick Share**, **Huawei Share**, dan **LocalSend**.
- **Relay Lintas Ekosistem** — Teruskan file yang masuk secara otomatis antar perangkat dari ekosistem berbeda menggunakan aturan *relay*.
- **Stack Radio User-Mode yang Aman** — Tidak perlu mematikan Secure Boot atau mengaktifkan *test-signing*, serta mendukung pengembalian driver ke Windows Wi-Fi asli kapan saja.

---

## Identitas Brand Signal Pane

<p align="center">
  <img src="docs/images/logo-showcase.png" width="100%" alt="Logo Signal Pane pada 4 tema hangat dan berbagai skala ikon Windows (16px hingga Tray)">
</p>

## Tema Bawaan

<p align="center">
  <img src="docs/images/themes-showcase.png" width="100%" alt="Pratinjau tema Warm Daylight, Terracotta Desk, Fresh Meadow, dan Warm Evening untuk Windows AirDrop">
</p>

Ganti tema kapan saja melalui **Settings → General**. Keempat tema baru dirancang bersih, hangat, mudah dipindai, dan lolos uji **kontras WCAG AA** (`≥ 4,5:1` untuk teks isi dan tombol utama):

| Tema | Mode | Permukaan | Aksen | Kontras (`Teks/Kartu` · `Tombol`) | Karakter |
|---|---|---|---|---|---|
| **Warm Daylight** | Terang | `#FAF8F5` | `#2D63E8` | `16.66:1` · `5.17:1` | Krem hangat bersih dengan aksen biru kobalt yang akrab |
| **Terracotta Desk** | Terang | `#F7F2EC` | `#BF4B2B` | `16.37:1` · `4.93:1` | Nuansa linen hangat dengan aksen *terracotta coral* |
| **Fresh Meadow** | Terang | `#F3F7F4` | `#1B7A54` | `16.00:1` · `5.31:1` | Putih-sage segar dengan aksen hijau botani yang ringan |
| **Warm Evening** | Gelap | `#1E1D1B` | `#EE964B` | `13.02:1` · `7.72:1` | Mode gelap *graphite* hangat dengan aksen aprikot-amber lembut |

Kamu juga tetap bisa memilih 9 tema bawaan lainnya (`Same as Windows`, `Colourful`, `Blue`, `Indigo`, `Teal`, `Rose`, `Ink manga`, `Comic`, dan `macOS Glass`) atau memasang paket `.nekotheme` kustom cukup dengan menyeretnya ke **Settings → General**.

> Panduan membuat dan memvalidasi paket tema `.nekotheme`: [docs/THEMES.md](docs/THEMES.md)

---

## Protokol yang Didukung

| Protokol | Perangkat Tujuan | Jalur Koneksi | Catatan |
|---|---|---|---|
| **Apple AirDrop** | iPhone · iPad · Mac | AWDL (IPv6) + BLE wake | Mode *Concurrent*, *On-Demand*, atau khusus AirDrop |
| **OPPO Share** | OPPO · OnePlus · realme | MTA v1/v2 (BLE + LAN / Wi-Fi Direct) | Kredensial Wi-Fi Direct nyata di mode *On-Demand* |
| **Xiaomi Share** | Xiaomi · Redmi · HyperOS | LAN / Lyra | Mendukung penguncian adaptor lewat `XiaomiInterface` |
| **Google Quick Share** | Pixel · Samsung · Android | mDNS · UKEY2 (LAN) | Berjalan di Wi-Fi / Ethernet Windows standar |
| **Huawei Share** | Huawei · HarmonyOS | CoAP · DFile (LAN) | Berjalan di proses terpisah (GPL-3.0) |
| **LocalSend** | Windows · macOS · Linux · Ponsel | mTLS · Port `53317` | Berfungsi tanpa driver khusus AirDrop |

> Di PC tanpa kartu Wi-Fi AirDrop yang didukung, aplikasi tetap bisa dipasang dengan Wi-Fi bawaan Windows dan langsung mendukung **LocalSend**, **Quick Share**, **OPPO Share**, **Xiaomi Share**, serta **Huawei Share**.

---

## Kompatibilitas Kartu Wi-Fi

Backend radio *user-mode* mendukung berbagai adaptor pilihan dari:
- **Intel** — `AX200`, `AX201`, `AX203`, `AX210`, `AX211`, `AC 9560`, `BE200`, `BE201`, `BE211` *(cek catatan tiap revisi)*
- **MediaTek** — `MT7902`, `MT7920`, `MT7921`, `MT7922`, `MT7925`, `MT7927`
- **Realtek** — `RTL8852BE`, `RTL8852CE`, `RTL8822CE`, `RTL8922AE`, serta adaptor USB tertentu (`RTL8832CU`, `RTL8821CU`)
- **Qualcomm** — dukungan eksperimental *On-Demand* untuk `WCN7850 / FastConnect 7800`

Periksa PCI/USB Hardware ID lengkap dan mode yang didukung di [docs/COMPATIBILITY.md](docs/COMPATIBILITY.md) dan [docs/CARDS.md](docs/CARDS.md).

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

> **Catatan:** Tabel kartu di atas disinkronkan otomatis oleh `scripts/card_docs.py` agar selalu akurat dengan manifest driver & hasil uji lapangan.

---

## Arsitektur

- **Klien Desktop (`rust/crates/nekodrop-gpui`)** — Antarmuka native Rust + GPUI (`nekodrop.exe`) tanpa beban rendering WebView.
- **Engine Inti & Protokol (`rust/crates/nekodrop-*`)** — Engine transfer bersama, host protokol multi-call (`nekodrop-engine.exe`), worker terpisah Huawei Share, CLI, serta server MCP opsional.
- **Lapisan Tema & Aset (`app/assets/`, `app/client/Themes/`)** — Ikon vektor/bitmap **Signal Pane** dan 13 definisi `.nekotheme` bawaan yang digunakan bersama oleh GPUI maupun Tauri/WebView2 (`ui/`).
- **Layanan Sistem & Stack Radio (`driver/`, `*radio/`)** — `NekoDropService` mengelola kepemilikan adaptor, pergantian mode *concurrent*/*on-demand*, *watchdog*, dan pemulihan aman ke driver asli Windows.
- **Sistem Plugin (`sdk/`, `plugins/`)** — Modul pihak ketiga di dalam *sandbox* melalui `nekodrop-plugin-host.exe` dengan izin yang diatur lewat manifest.

> Pembahasan mendalam: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [docs/HOW-IT-WORKS.md](docs/HOW-IT-WORKS.md)

---

## Struktur Proyek

```text
windows-airdrop/
├── app/
│   ├── assets/                 # Ikon Signal Pane SVG, PNG (512/150), ICO multi-ukuran & tray
│   └── client/Themes/          # 13 tema .nekotheme bawaan (termasuk 4 tema hangat baru)
├── rust/crates/
│   ├── nekodrop-gpui/          # Antarmuka desktop utama native Rust + GPUI
│   ├── nekodrop-desktop/       # Runtime Tauri / WebView2 & loader tema bersama
│   ├── nekodrop-core/          # Pengaturan, riwayat, lokalisasi, manajemen modul
│   ├── nekodrop-transfer/      # Penulisan atomik, cek ruang disk & pelacakan progres
│   ├── nekodrop-win-shell/     # System Tray, notifikasi toast, hotkey, integrasi Explorer
│   ├── nekodrop-service/       # Windows Service pengelola kartu Wi-Fi & radio
│   └── nekodrop-{airdrop,mta,mtav1,xiaomi,quickshare,localsend,huaweishare}/
├── ui/                         # Frontend opsional Vite + TypeScript untuk Tauri
├── driver/ & *radio/           # Backend radio user-mode (Intel/MediaTek/Realtek/Qualcomm)
├── installer/                  # Skrip installer Inno Setup 6 (nama tampilan Windows AirDrop)
└── docs/                       # Panduan kompatibilitas, arsitektur, tema, plugin & dukungan
```

---

## Panduan Cepat

1. **Kebutuhan Sistem:** Windows 10 (build 19041+) atau Windows 11 x64.
2. **Pasang Aplikasi:** Unduh dan jalankan **`nekodrop-3.6.8-setup.exe`** dari [Releases](https://github.com/YudaHasibuan/windows-airdrop/releases/tag/v3.6.8). Jika muncul peringatan SmartScreen, klik **More info → Run anyway**.
3. **Pilih Mode Koneksi:**
   - **Concurrent** — AirDrop & Wi-Fi internet aktif bersamaan pada kartu yang didukung.
   - **On-Demand** — Memakai Wi-Fi Windows normal dan beralih hanya saat transfer berlangsung.
   - **Dedicated AirDrop** — Mengkhususkan satu kartu Wi-Fi kedua khusus untuk AirDrop (untuk PC ber-LAN atau dual-Wi-Fi).
   - **Wi-Fi Windows** — Lewati pengambilalihan driver AirDrop dan gunakan protokol LAN (`LocalSend`, `Quick Share`, `OPPO`, `Xiaomi`, `Huawei`).
4. **Pilih Tema:** Buka **Settings → General**, lalu pilih **Warm Daylight**, **Terracotta Desk**, **Fresh Meadow**, atau **Warm Evening**.
5. **Kirim File:** Seret file langsung ke perangkat di tampilan Radar/Grid/List, tempel dari clipboard (`Ctrl+V`), atau klik kanan file di File Explorer.

> Panduan lengkap: [docs/USAGE.md](docs/USAGE.md) · Tipe file yang didukung: [docs/FILE-TYPES.md](docs/FILE-TYPES.md)

---

## Build & Verifikasi

Agar tidak membebani penyimpanan lokal (folder `rust/target` bisa melebihi 12 GB), proses kompilasi, pengujian, dan pembuatan installer direkomendasikan berjalan lewat **GitHub Actions**:

- **Workflow Verify** (`.github/workflows/verify.yml`) — Menjalankan unit test workspace, selftest, validasi tabel kartu, dan pemeriksaan versi.
- **Workflow Build** (`.github/workflows/build.yml`) — Membangun `nekodrop-gpui`, engine protokol, helper Apple ID, serta installer Inno Setup.
- **Workflow Release** (`.github/workflows/release.yml`) — Hanya berjalan saat dijalankan manual (`workflow_dispatch`) atau saat tag `v*` di-push, sehingga push biasa ke `main` tidak memicu rilis tak terduga.

### Validasi Lokal Ringan (Tanpa Build Rust)

- **Cek kompatibilitas kartu Wi-Fi** (hanya butuh Python 3.10+):
  ```powershell
  .\dev.ps1 card
  ```
- **Uji tabel kartu & fixture dokumentasi:**
  ```powershell
  .\dev.ps1 test
  python -X utf8 scripts/card_docs.py
  ```
- **Typecheck frontend WebView2** (opsional, butuh Node.js):
  ```powershell
  npm --prefix ui install
  npm --prefix ui run typecheck
  ```

---

## Pemecahan Masalah

- **Mengembalikan Wi-Fi Windows dengan cepat:** Jalankan pintasan Start Menu **Windows AirDrop - restore Windows Wi-Fi** (`restore.cmd`) untuk menyerahkan kembali kartu Wi-Fi ke driver asli.
- **Membuat laporan diagnostik aman (disamarkan):** Buka **About & Updates → Report a bug** atau jalankan **Windows AirDrop - diagnostic report** (`report.cmd`).
- **Kendala umum & solusi:** Lihat [docs/SUPPORT.md](docs/SUPPORT.md).

---

## Kredit & Lisensi

- **Proyek Upstream:** **Windows AirDrop** merupakan fork kustomisasi UI/UX dan identitas visual berbasis proyek open-source **[zheznanohana/nekodrop](https://github.com/zheznanohana/nekodrop)** — lihat [docs/CREDITS.md](docs/CREDITS.md) dan [CHANGELOG.md](CHANGELOG.md) untuk daftar kontributor upstream, riset protokol, dan pemberitahuan pihak ketiga.
- **Kustomisasi di Fork Ini:** Identitas tampilan **Windows AirDrop**, rangkaian ikon **Signal Pane** (aplikasi + tray multi-state), serta 4 tema bawaan hangat & ramah (**Warm Daylight**, **Terracotta Desk**, **Fresh Meadow**, **Warm Evening**).
- **Lisensi:** Didistribusikan di bawah **GPL-2.0** ([LICENSE](LICENSE)), dengan [pengecualian penautan GPUI](docs/GPUI.md#gplv2-linking-exception) untuk klien desktop. Huawei Share (`nekodrop-huaweishare`) tetap berjalan sebagai proses terpisah berlisensi GPL-3.0. Seluruh lisensi pihak ketiga tetap berlaku sebagaimana mestinya.

### Penafian (Disclaimer)

- **Windows AirDrop** adalah proyek fork open-source independen dan **tidak** berafiliasi dengan, disponsori oleh, atau didukung oleh Apple Inc., Microsoft Corporation, Google, OPPO, Xiaomi, Huawei, Intel, MediaTek, Realtek, maupun Qualcomm.
- **Windows**, **AirDrop**, **iPhone**, **iPad**, **Mac**, **Quick Share**, **OPPO Share**, **Xiaomi Share**, **Huawei Share**, dan **LocalSend** adalah merek dagang dari pemiliknya masing-masing dan digunakan semata-mata untuk menjelaskan interoperabilitas.
- Perangkat lunak ini disediakan **"APA ADANYA" ("AS IS")** tanpa jaminan dalam bentuk apa pun di bawah GPL-2.0. Pengguna bertanggung jawab mematuhi regulasi setempat saat mengoperasikan perangkat keras nirkabel.
