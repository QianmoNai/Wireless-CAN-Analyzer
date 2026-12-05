<p align="center">
  <strong>English</strong> |
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="docs/assets/hero.svg" alt="CAN Scope: an ESP32-S3 CAN and UART analyzer with an on-board screen and Android, Windows, and Linux clients" width="100%">
</p>

<h1 align="center">Wireless CAN Analyzer</h1>

<p align="center">
  <strong>CAN Scope · Watch CAN and UART traffic on the device screen, a phone, or a computer.</strong><br>
  ESP32-S3 firmware · Android app · Windows / Linux desktop · on-board screen
</p>

<p align="center">
  <a href="#hardware"><img src="https://img.shields.io/badge/Hardware-ESP32--S3-65e6cb?style=flat-square&amp;labelColor=17212f" alt="ESP32-S3"></a>
  <a href="#connections"><img src="https://img.shields.io/badge/Connect-BLE_%7C_Wi--Fi_%7C_USB-88baff?style=flat-square&amp;labelColor=17212f" alt="BLE, Wi-Fi, and USB"></a>
  <a href="docs/DUAL_CAN.md"><img src="https://img.shields.io/badge/Bridge-ESP--NOW-f4cf72?style=flat-square&amp;labelColor=17212f" alt="ESP-NOW bridge"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-ccd6e0?style=flat-square&amp;labelColor=17212f" alt="GPL-3.0-only"></a>
</p>

<p align="center">
  <a href="#what-it-is">What it is</a> ·
  <a href="#preview">Preview</a> ·
  <a href="#connections">Connections</a> ·
  <a href="#download">Download</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#build">Build</a> ·
  <a href="#documentation">Documentation</a> ·
  <a href="README.zh-CN.md"><strong>简体中文</strong></a>
</p>

**CAN Scope** is a CAN / UART debug tool for robots and embedded boards. This repository is the ESP32-S3 project: firmware, an Android app, and a Windows / Linux desktop, with a local ST7789 screen and three keys. A later ESP32-C5 board with no display is a separate tree, [Wireless-CAN-Analyzer-v2](https://github.com/QianmoNai/Wireless-CAN-Analyzer-v2).

The clients show raw frames, decoded motor and IMU feedback, and live curves. They can also carry an external microcontroller’s UART byte stream. The on-board screen shows status and settings. Two analyzers can form an ESP-NOW bridge and forward CAN or UART with no phone or PC attached.

[中文总览](README.zh-CN.md) · topic guides are indexed in both languages in [docs/README.md](docs/README.md). Most guides under `docs/` are Chinese. [Protocol](docs/PROTOCOL.md) and [BLE stress](docs/BLE-STRESS.md) are already in English.

<a id="what-it-is"></a>

## What it is

One analyzer uses one link at a time (Bluetooth LE, Wi-Fi, native USB, or ESP-NOW device A / B) and one data type, CAN or UART. A CAN bridge joins two separate buses. It does not extend bit-level arbitration or ACK timing.

| Piece | Where | Current source version | Role |
| --- | --- | --- | --- |
| Firmware | [`firmware/`](firmware/) | **1.24.9** on ESP32-S3 | Analyzer. Default IDF target is `esp32s3`. Classic ESP32 still builds |
| Android | [`android/`](android/) | **1.21.16** (`versionCode` 56, package `dev.qianmo.canview`) | Phone client. Android 8.0+ (`minSdk` 26). BLE and Wi-Fi. No USB host path |
| Desktop | [`desktop/`](desktop/README.md) | **1.2.24** | Windows 10/11 x64 and Linux client. Python 3.12 and Qt. Reuses the Android WebView pages and adds USB plus one-shot CAN send |
| Bench fixture | [`fixtures/stm32-h723/`](fixtures/stm32-h723/README.md) | — | STM32H723 classic-CAN motor / IMU **simulator** for hardware tests. Not a product client |
| Hardware notes | [`hardware/`](hardware/README.md) | — | Wiring for the ESP32-S3 Mini, SN65HVD230, and ST7789 panel |

The same version numbers are in the published suite [suite-2026.11.08-r1](docs/releases/suite-2026.11.08-r1.md). A separate Wi-Fi transmit experiment lives in [`firmware/tests/wifi_txtest/`](firmware/tests/wifi_txtest/README.md). It is a bench image, not the product firmware, and it has no CAN path.

<a id="preview"></a>

## Interface preview

Screenshots use simulated data. Desktop images are the Linux app. Android images are the app WebView pages rendered in a browser. The panel image is produced by the firmware drawing code.

### Desktop: channels, status, and live curves

![CAN Scope on Linux: channels, device status, and temperature cards, using simulated data](desktop/preview-overview.png)

<details>
<summary>Motor curves and the CAN frame view</summary>

![Motor detail and live curves, simulated data](desktop/preview-detail.png)

![CAN frame monitor and a single send, simulated data](desktop/preview-live.png)

</details>

### Android: device overview and detail

<table>
  <tr>
    <td align="center" width="50%"><strong>Several channels</strong></td>
    <td align="center" width="50%"><strong>Parameters and curves</strong></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/assets/app-overview.png" width="280" alt="Android device overview, simulated data"></td>
    <td align="center"><img src="docs/assets/app-detail.png" width="280" alt="Android detail curves, simulated data"></td>
  </tr>
</table>

<details>
<summary>On-board screen and keys</summary>

<p align="center">
  <img src="docs/local-panel-preview.png" width="600" alt="ST7789 Chinese overview and settings pages drawn by the firmware, using simulated data">
</p>

The Chinese overview and settings pages support four orientations, brightness, sound, link mode, and CAN / UART. Settings are kept across power loss. The screen shows status and counters. Raw frames stay on the app or the desktop.

</details>

<a id="features"></a>

## What the clients do

| Area | Behavior in the current tree |
| --- | --- |
| Several analyzers | Android’s home summarizes every channel. Desktop keeps up to four channel pages. Each channel stores its own connection, motors, and history. Import accepts 1–4 channels |
| CAN | RX / TX, CAN ID filter, TX failure reasons, device-side frame rates, and an estimated bus load. Desktop can send one classic CAN frame (standard or extended, data or remote, DLC 0–8). Submit success is not CAN success; an unknown result is not retried |
| Motors and IMU | DJI and Damiao feedback, including temperature where the protocol has it. Damiao DM-IMU-L1 acceleration, rate, attitude, and quaternion. GM3510 keeps some fields as raw values |
| Curves | Per-device detail, fullscreen curves, and sample windows. Damiao feedback polling is off until enabled, 1–1000 Hz, default 100 Hz, and is not restored after disconnect |
| UART | HEX or UTF-8, optional newline, pause, and clear. Eight baud rates, default 115200 8N1. The UART page can plot VOFA+ FireWater text and JustFloat locally. See [UART](docs/UART.md) |
| Settings and logs | Import and export channel and motor configuration. Desktop can export the CAN records it still holds as CSV. RX and TX history are capped at 10000 records each |
| On the board | ST7789 Chinese UI, three keys, four orientations, PWM backlight, four sound levels, and a link LED |
| Remote settings | Over an existing connection, read or save **link mode**, **CAN vs UART**, and the **UART baud**. Native USB can enter USB mode without using the keys |

Decoded families and ranges are listed in [motor catalog](docs/MOTOR_CATALOG.md), [motor protocols](docs/MOTOR_PROTOCOLS.md), and [DM-IMU-L1](docs/DM_IMU_L1.md). The catalog includes DJI C620/M3508, C610/M2006, GM6020, and GM3510, plus Damiao presets (DM4310 and others) and a custom Damiao range. The current UI monitors feedback and can start Damiao status polling. It does not provide a motor-motion screen. Board keys do not command motion. Desktop one-shot send can carry any classic payload, including a motor command.

<a id="connections"></a>

## Connection and data modes

| Mode | Android | Desktop | How you select it |
| --- | :---: | :---: | --- |
| **Bluetooth LE** | Yes | Yes | GATT. One host at a time. The first Wi-Fi provision asks for the six-digit code on the screen |
| **Wi-Fi LAN** | Yes | Yes | Provision the 2.4 GHz STA from an authenticated BLE session, then select Wi-Fi on the device and in the client. Traffic uses TLS 1.2 on TCP 32323, with the certificate fingerprint pinned and a token. UDP 32323 is discovery only |
| **Native USB** | — | Yes | USB Serial/JTAG on GPIO19 / 20. Desktop only. The same USB session carries CAN or UART data after HELLO. No pairing |
| **ESP-NOW bridge** | No host | No host | Two boards, roles A and B. Forwards classic CAN or UART. Both ends must use the same data type |

Screen colors follow the link: BLE blue, Wi-Fi purple, USB red, device A green, device B yellow. From firmware 1.24.1 the center key cycles **BLE → Wi-Fi → USB → device A → device B**. See [USB](docs/USB.md) and [ESP-NOW](docs/DUAL_CAN.md).

LAN TLS 1.2, the pinned fingerprint, and the token are the trust check. Passwords are not written into page storage, exported configuration, or logs. Use the link on a network you trust. See [Wi-Fi](docs/WIFI.md).

### Keys

| Action | Result |
| --- | --- |
| Short-press the center key (BT2, GPIO2) on the overview | Open settings |
| Short-press BT2 on link, data, baud, or sound | Cycle that row. Link order is above. Data toggles CAN / UART. Sound is off → low → mid → high. Baud is one of the eight rates |
| Short-press BT2 on brightness or orientation | Enter or leave edit |
| Short-press BT1 / BT3 (GPIO1 / GPIO7) | On the overview, open settings. In the list, move between rows. In orientation edit, BT1 turns clockwise and BT3 counter-clockwise through 0° / 90° / 180° / 270°. Brightness direction follows the screen rotation; see [local panel](docs/LOCAL_PANEL.md) |
| Long-press BT2 for about 0.65 s | Leave edit, or return to the overview |

Settings are written to NVS about 1.5 s after they stop changing.

### Remote settings vs the screen

Command `0x19` reads or writes the same NVS settings the screen uses: link mode, CAN / UART, and the eight UART baud rates. Field rules are in [protocol](docs/PROTOCOL.md#persistent-remote-settings-firmware-1242).

From the desktop, before a data session, the USB management command can enter USB without the keys:

```bash
desktop/.venv/bin/python scripts/serial-settings.py --port /dev/ttyACM0 --mode usb --data uart --baud 115200
```

Omit `--mode`, `--data`, and `--baud` to query only. Close any program that already holds the port. See [USB](docs/USB.md).

CAN arbitration bitrate (125 / 250 / 500 / 1000 kbit/s) is a separate control and applies only in CAN mode. The controller starts at 1 Mbit/s. The bitrate change is volatile and does not configure a motor. This firmware is classic CAN only. It does not implement CAN FD.

<a id="download"></a>

## Download and run

### Published suite

**[Latest full suite →](https://github.com/QianmoNai/Wireless-CAN-Analyzer/releases/tag/suite-2026.11.08-r1)** · [Gitee download](https://gitee.com/qianmonai/Wireless-CAN-Analyzer/releases/suite-2026.11.08-r1)

That suite is firmware **1.24.9**, Android **1.21.16**, and Desktop **1.2.24** (Windows / Linux x64). The source tree is at the same version numbers. Notes: [suite-2026.11.08-r1](docs/releases/suite-2026.11.08-r1.md).

GitHub has the full attachments. Gitee hosts the firmware, APK, source, and checksums. The Gitee attachment quota is full, so the desktop packages are reached from the same-version GitHub links on the release page. Older releases stay listed. Check `SHA256SUMS` before you install. Components are versioned separately.

Android needs Android 8.0+. Windows is Windows 10 / 11 x64. The Linux desktop package is built on Ubuntu 24.04. After a full unpack, run `CAN-Scope` or `CAN-Scope.exe`. The packaged desktop app does not need a separate Python install. Firmware is for this project’s ESP32-S3 with 4 MB flash. Flash it with the `README.txt` in the package, and do not full-chip erase if you need saved Wi-Fi and settings.

The repository is public. The APK uses a development signature. The Windows executable is not code-signed. If a replacement is signed differently, export the configuration before you uninstall the old app. A passing build and the automated tests do not by themselves prove range, sustained throughput, or every board combination.

This suite includes the long-history and detail-batch work, Android TLS reads in blocks, the actual query-rate display, the app drop-count refresh, the dual-link session-key cache, and a limited retry only for an explicit arbitration failure. Firmware 1.24.9 also counts delivery failures after a USB or LAN accept and shortens the USB CRC work. That does not raise the lossless-rate claim. Android 1.21.16 shows the settings-page version from the installed package instead of a fixed string.

The release firmware leaves the experimental dual-link 6 Mbps PHY off. A bidirectional 200 frame/s pass on the bench came from a separate 6 Mbps image. On the default PHY, destination CAN delivery still timed out in that check. Default-PHY dual delivery, wireless drops under high load, and occasional Wi-Fi timeouts remain open. See [CAN high load](docs/CAN_HIGH_LOAD.md) and [performance notes](docs/PERFORMANCE.md). The previous suite (firmware 1.24.8, Android 1.21.15, Desktop 1.2.24) is [suite-2026.11.06-r2](docs/releases/suite-2026.11.06-r2.md).

### Run the current source

```bash
git clone git@github.com:QianmoNai/Wireless-CAN-Analyzer.git
cd Wireless-CAN-Analyzer
```

The desktop app from source needs **Python 3.12** (64-bit is the recommended build).

- **Linux:** from the repository root, `bash desktop/start.sh`
- **Windows:** install Python, add it to `PATH`, then run `desktop/start.bat`

The script creates `desktop/.venv` and installs dependencies on first launch. Linux graphics libraries, BlueZ, and serial-port permissions are in [desktop → run from source](desktop/README.md#从源码运行).

On a push to `main`, the desktop workflow builds on Ubuntu 24.04 and Windows and uploads the packages to that run’s release draft (`desktop-build-<run id>`). Pull requests only build and test. A draft is not a published suite. See [desktop packaging](desktop/README.md#打包) and [release requirements](docs/RELEASING.md).

<a id="quick-start"></a>

## Quick start

1. **Hardware.** ESP32-S3, an SN65HVD230 (or another 3.3 V CAN transceiver), and firmware from this tree. Wire CANH / CANL, share ground, and fit termination at the bus ends.
2. **Client.** Install the Android app, or run the desktop app on Windows or Linux. New behavior needs a matching client and firmware.
3. **Link.** Select the link on the device screen, then pick the same entry in the client. BLE or desktop USB is the simplest first connection.
4. **Data.** In CAN mode, set the arbitration bitrate to match the bus and add motors or the IMU. In UART mode, cross TX/RX at 3.3 V TTL, share ground, and choose the same baud.
5. **Look.** Open device detail for curves, or the raw CAN / UART view. Damiao polling stays off until you enable it. The IMU streams on its own.

```text
Motor / IMU ── CAN transceiver ─┐                ┌── BLE ───── Android / Desktop
                                ├── ESP32-S3 ────┼── Wi-Fi ─── Android / Desktop
External MCU ── 3.3 V UART ─────┘       │        └── USB ───── Desktop
                                 screen + keys
```

| Goal | Next step |
| --- | --- |
| Bluetooth | Device in BLE mode (blue). Scan and connect. Disconnect the other host first |
| LAN | Connect over BLE, save a 2.4 GHz network under device settings → Wi-Fi, then switch the device and the client to Wi-Fi. [Wi-Fi](docs/WIFI.md) |
| USB to a PC | Device in USB mode (red), or the USB management command. Plug the native USB port (GPIO19 / 20). Scan serial ports on the desktop. [USB](docs/USB.md) |
| External UART | Select UART and the baud, cross TX/RX, common ground. [UART](docs/UART.md) |
| Bridge with no host | On each screen, choose A or B and confirm the six-digit pairing code. [Pairing](docs/DUAL_CAN.md) |

<a id="hardware"></a>

## Hardware

Target: **ESP32-S3 Mini + SN65HVD230 + 1.47 inch ST7789 (172 × 320)**, three keys, and a 3 V active buzzer. Default CAN bitrate **1 Mbit/s**. Flash size used by the build is **4 MB**. PSRAM is not required. The pinout matches [local panel](docs/LOCAL_PANEL.md) and [`can_demo.c`](firmware/main/can_demo.c) / the panel GPIO table. Schematic and PCB sources are not in this repository.

| Function | ESP32-S3 GPIO | Connects to |
| --- | --- | --- |
| CAN TX / RX | **4 / 5** | SN65HVD230 CTX / CRX. The module uses 3.3 V |
| External UART TX / RX | **43 / 44** | External MCU RX / TX, 3.3 V TTL, common ground |
| Native USB D− / D+ | **19 / 20** | Native USB. Independent of GPIO43 / 44 |
| BT1 / BT2 / BT3 | **1 / 2 / 7** | Other side to GND, internal pull-up |
| Link LED (green) | **3** | 1 kΩ to the LED anode, cathode to GND. GPIO3 also has a 10 kΩ pulldown |
| Backlight PWM | **6** | Backlight MOSFET gate |
| LCD RESET / D-C / CS | **8 / 9 / 10** | Panel reset, command, chip select |
| LCD MOSI / SCLK | **11 / 12** | SPI data and clock |
| Active buzzer | **13** | Buzzer MOSFET gate |

Both CAN sockets are on the same bus, with opposite pin order: CN6 pins 1 / 2 are CANH / CANL, and CN5 is CANL / CANH. Wire by signal name. The default panel offset and color order match a common 172×320 ST7789; confirm them on the glass you have. Power, panel options, and the full key map are in [hardware notes](hardware/README.md) and [local panel](docs/LOCAL_PANEL.md).

A classic ESP32 build is `CAN_IDF_TARGET=esp32 bash firmware/idf.sh build`. It uses GPIO21 / 22 and does not enable the local screen. The board this repository is written and checked against is the ESP32-S3.

<a id="build"></a>

## Build from source

Run these from the repository root. Desktop launch is under [Download and run](#download). Packaging is in [desktop packaging](desktop/README.md#打包).

<details>
<summary><strong>ESP32-S3 firmware · ESP-IDF v6.0.2</strong></summary>

Install and export ESP-IDF, then replace the serial path:

```bash
source /path/to/esp-idf/export.sh
bash firmware/idf.sh build
bash firmware/idf.sh -p /dev/ttyACM0 -b 115200 flash
bash firmware/idf.sh -p /dev/ttyACM0 monitor
```

- Target is ESP32-S3, 4 MB flash, no PSRAM. Screen offset and color order are in `bash firmware/idf.sh menuconfig`.
- The default build directory is `${XDG_CACHE_HOME:-$HOME/.cache}/can-scope-firmware/<path-hash>/esp32s3`. If that cache path is not ASCII, the script falls back to `/tmp/can-scope-$UID`. Set `CAN_IDF_BUILD_DIR` to an ASCII path if you need a fixed directory. Do not run two builds in the same directory.
- The first move off an in-tree build keeps `firmware/build/esp32s3.sdkconfig`. A normal upgrade does not full-chip erase, so NVS stays. Moving off an old partition layout needs that partition table. See [Wi-Fi build notes](docs/WIFI.md#构建与升级).
- Application, NimBLE, bootloader, and app-console logs are off by default. The chip ROM may still print boot text. An old `sdkconfig` does not pick up new defaults. Check them in `menuconfig`, or use a new build directory.
- Opening `firmware/` in an IDE does not run `idf.sh`. If the project path is not ASCII, point the build directory and `compile_commands` at the same ASCII path. A path that is non-ASCII after symlink resolution counts too.
- Flash an image built for the chip you have. An ESP32-S3 image and a classic ESP32 image use different pins and a different build.

</details>

<details>
<summary><strong>Android app · JDK 17 + Android SDK 35</strong></summary>

JDK 17, Android SDK Platform 35, Build Tools 35.0.0, and Python 3. The build script does not use Gradle.

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
bash android/build.sh
```

Output: `android/dist/CAN-Scope-debug.apk`. The script keeps a development keystore under the user directory. That keystore is not in git. The default cache is `${XDG_CACHE_HOME:-$HOME/.cache}/can-scope-android/<path-hash>`. Set `CAN_ANDROID_BUILD_DIR` to override it. Each build clears old class / dex output and replaces the APK only after signature verification.

</details>

<a id="layout"></a>

## Repository layout

```text
firmware/            ESP-IDF firmware (default ESP32-S3; classic ESP32 still builds)
  main/              Firmware sources
  tests/wifi_txtest/ Separate Wi-Fi transmit experiment
android/             Android app. WebView assets in app/src/main/assets/ are shared with the desktop
desktop/             Windows / Linux client (Python + Qt)
  can_scope/         Desktop Python package, including the one-shot CAN send panel
tests/               Host C tests, Android Java tests, shared WebView tests
scripts/             Host-test entry, hardware benches, provisioning helpers
fixtures/stm32-h723/ STM32H723 classic-CAN motor / IMU simulator
hardware/            Wiring notes
docs/                Topic guides. Index: docs/README.md
```

`build/`, `dist/`, and `sdkconfig` are gitignored.

<a id="documentation"></a>

## Documentation

| | |
| --- | --- |
| This page | English overview, shown by GitHub by default |
| [README.zh-CN.md](README.zh-CN.md) | Same overview in Chinese |
| [docs/README.md](docs/README.md) | Index of every topic guide, in English and Chinese |

| Topic | Guide |
| --- | --- |
| Desktop install, connect, package | [desktop/README.md](desktop/README.md) |
| BLE provisioning and LAN | [docs/WIFI.md](docs/WIFI.md) · [terminal provisioner](docs/WIFI_PROVISION.md) |
| USB and remote settings | [docs/USB.md](docs/USB.md) |
| External UART, including VOFA+ plots | [docs/UART.md](docs/UART.md) |
| ESP-NOW A/B bridge | [docs/DUAL_CAN.md](docs/DUAL_CAN.md) |
| Wiring, on-board panel, link LED | [hardware](hardware/README.md) · [local panel](docs/LOCAL_PANEL.md) · [status LED](docs/STATUS_LED.md) |
| Packets, subscriptions, settings fields | [docs/PROTOCOL.md](docs/PROTOCOL.md) |
| Motors and IMU | [protocols](docs/MOTOR_PROTOCOLS.md) · [catalog](docs/MOTOR_CATALOG.md) · [DM-IMU-L1](docs/DM_IMU_L1.md) |
| Tests, performance, release checks | [tests](tests/README.md) · [performance](docs/PERFORMANCE.md) · [validation](docs/VALIDATION.md) |
| Dependencies and release checklist | [dependencies](docs/DEPENDENCIES.md) · [releasing](docs/RELEASING.md) |

<a id="limits"></a>

## Limits

- **Classic CAN.** Standard or extended, data or remote. No CAN FD. The controller participates in bus ACK. It is not a listen-only interface. The two sockets are one bus.
- **Motion.** Motor screens monitor feedback and can start Damiao status polling. Desktop can also send one manual classic frame, and that payload can be a motor command. The app has no motor-motion screen. Board keys do not command motion. Older pulse fields are described in [protocol](docs/PROTOCOL.md) and [motor protocols](docs/MOTOR_PROTOCOLS.md).
- **Records.** Poll rate and UART baud are configuration values, not a promise of end-to-end throughput. Under load the device can drop frames or bytes. The UI and CSV keep a bounded history.
- **Load estimate.** `LOAD EST.` omits bit stuffing, error frames, and failed transmit attempts. It is not a measured bus duty cycle.
- **Bridge.** ESP-NOW forwards frames or bytes. It does not extend CAN arbitration or ACK timing. Range and throughput depend on the site. The 6 Mbps PHY is an explicit build option and is off in the release firmware.
- **What tests prove.** Host tests, UI previews, and package builds check software. They do not by themselves prove BLE, Wi-Fi, USB, the screen, or a live motor bus. Bench procedures are under [tests](tests/README.md) and [docs](docs/README.md).

<a id="develop"></a>

## Develop

Host tests need a C compiler, OpenSSL headers, Python, Node.js, Playwright’s browser, and JDK 17. They use stubs, simulated data, or a local loopback server. They do not open real CAN or BLE hardware. Setup and the exact commands are in [tests/README.md](tests/README.md). After `desktop/start.sh` has created the virtualenv, the usual entry points are:

```bash
PATH="$PWD/desktop/.venv/bin:$PATH" bash scripts/test-host.sh
desktop/.venv/bin/python -m unittest discover -s desktop/tests -v
```

Issues and pull requests are welcome. Include firmware and client versions, OS, link mode, device, CAN or UART rate, and steps. Remove passwords and credentials from logs.

- [Issues](https://github.com/QianmoNai/Wireless-CAN-Analyzer/issues)
- [Pull requests](https://github.com/QianmoNai/Wireless-CAN-Analyzer/pulls)

## License

[GNU GPL v3.0](LICENSE) · `GPL-3.0-only` · Copyright © 2026 QianmoNai.

The embedded Chinese bitmap glyphs are a subset under [SIL OFL 1.1](firmware/fonts/OFL-SourceHanSans.txt). Source and how they were generated: [font notes](firmware/fonts/README.md). Other dependencies and protocol references keep their own licenses. This project is not affiliated with DJI, Damiao, or Espressif. Those names are used only to identify devices the decoders understand.

---

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="docs/README.md">Doc index</a> ·
  <a href="https://github.com/QianmoNai/Wireless-CAN-Analyzer">GitHub</a> ·
  <a href="https://gitee.com/qianmonai/Wireless-CAN-Analyzer">Gitee</a> ·
  <a href="https://github.com/QianmoNai/Wireless-CAN-Analyzer/releases">Releases</a> ·
  <a href="https://github.com/QianmoNai/Wireless-CAN-Analyzer-v2">v2 repository</a>
</p>
