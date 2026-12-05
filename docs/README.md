# Documentation

[English overview](../README.md) · [中文总览](../README.zh-CN.md)

GitHub shows [README.md](../README.md) by default. This directory keeps the existing topic guides. The English table is the map; open a file for the full text. Most guides are Chinese. [PROTOCOL.md](PROTOCOL.md) and [BLE-STRESS.md](BLE-STRESS.md) are English.

Desktop usage stays in [desktop/README.md](../desktop/README.md). Android build steps are in the root overview. There is no separate Android README.

## English map

### Hardware and on-board UI

| Guide | What it covers |
| --- | --- |
| [LOCAL_PANEL.md](LOCAL_PANEL.md) | ST7789 screen, three keys, orientations, backlight, and buzzer |
| [STATUS_LED.md](STATUS_LED.md) | GPIO3 link LED |
| [DUAL_CAN.md](DUAL_CAN.md) | Two-device ESP-NOW bridge for classic CAN or UART |
| [../hardware/README.md](../hardware/README.md) | ESP32-S3 Mini, SN65HVD230, and connector pin order |

### Links

| Guide | What it covers |
| --- | --- |
| [WIFI.md](WIFI.md) | BLE secure provisioning and the TLS 1.2 LAN session |
| [WIFI_PROVISION.md](WIFI_PROVISION.md) | Linux terminal provisioner for a fixed bench target. The general path is the in-app Wi-Fi page |
| [../scripts/wifi-hotspot.md](../scripts/wifi-hotspot.md) | Temporary host hotspot used by an old bench |
| [USB.md](USB.md) | Native USB, remote settings command `0x19`, and USB pairing of two boards |
| [UART.md](UART.md) | External 3.3 V UART, the byte view, and VOFA+ FireWater / JustFloat plots |

### Protocol

| Guide | What it covers |
| --- | --- |
| [PROTOCOL.md](PROTOCOL.md) | 20-byte packets, subscriptions, and the settings command. English |
| [MOTOR_PROTOCOLS.md](MOTOR_PROTOCOLS.md) | Feedback monitoring, polling, and older command fields |
| [MOTOR_CATALOG.md](MOTOR_CATALOG.md) | Motor models and decode ranges |
| [DM_IMU_L1.md](DM_IMU_L1.md) | Damiao DM-IMU-L1 CAN monitoring |

### Benches and stress tests

Host commands: [tests/README.md](../tests/README.md).

| Guide | What it covers |
| --- | --- |
| [AUTONOMOUS_TESTING.md](AUTONOMOUS_TESTING.md) | CAN-mode bench that runs without a person at the keyboard |
| [CAN_HIGH_LOAD.md](CAN_HIGH_LOAD.md) | High CAN load: how it was measured, and the limits |
| [BLE-STRESS.md](BLE-STRESS.md) | BLE stress runs and diagnostics. English |
| [SERIAL_STRESS.md](SERIAL_STRESS.md) | Repeatable USB / UART stress |
| [VALIDATION.md](VALIDATION.md) | Checks recorded for the first source release |
| [../fixtures/stm32-h723/README.md](../fixtures/stm32-h723/README.md) | STM32H723 classic-CAN motor / IMU simulator |
| [../firmware/tests/wifi_txtest/README.md](../firmware/tests/wifi_txtest/README.md) | Separate Wi-Fi transmit image. Not the product firmware |

### Performance notes and Wi-Fi UART measurements

| Guide | What it covers |
| --- | --- |
| [PERFORMANCE.md](PERFORMANCE.md) | Performance changes and the measurement log |
| [WIFI_UART_DIAGNOSTICS.md](WIFI_UART_DIAGNOSTICS.md) | Layered Wi-Fi UART diagnostics (P0) and TCP_NODELAY (P1) |
| [WIFI_UART_DIAG_MEASUREMENT.md](WIFI_UART_DIAG_MEASUREMENT.md) | P0+P1 remeasure on hardware |
| [WIFI_UART_AB.md](WIFI_UART_AB.md) | P0-only versus P0+P1 |
| [WIFI_UART_P5.md](WIFI_UART_P5.md) | P5 single-factor comparison |

### Release and dependencies

| Guide | What it covers |
| --- | --- |
| [RELEASING.md](RELEASING.md) | What a full suite release must attach |
| [releases/](releases/) | Notes from past suite releases |
| [DEPENDENCIES.md](DEPENDENCIES.md) | Where toolchains and protocol references come from |
| [../firmware/fonts/README.md](../firmware/fonts/README.md) | Embedded panel glyphs and the SIL OFL subset |

### Images

`assets/` holds the root banner and the Android WebView previews (`assets/app-overview.png`, `assets/app-detail.png`). Desktop previews used by the root overview are `desktop/preview-*.png`. On-board panel stills, the animation, and `panel-page-timings.csv` are in this directory next to [LOCAL_PANEL.md](LOCAL_PANEL.md).

## 中文索引

本目录收录 CAN Scope（ESP32-S3，带本机屏幕）的专题说明。用户入门先看 [英文总览](../README.md) 或 [中文总览](../README.zh-CN.md)。桌面端使用说明在 [desktop/README.md](../desktop/README.md)。Android 的构建步骤写在根目录总览里，没有单独的 Android README。

多数文件为中文。[PROTOCOL.md](PROTOCOL.md) 与 [BLE-STRESS.md](BLE-STRESS.md) 原文为英文。

## 硬件与本机界面

| 文档 | 内容 |
| --- | --- |
| [LOCAL_PANEL.md](LOCAL_PANEL.md) | ST7789 屏幕、三键、方向、背光与蜂鸣器 |
| [STATUS_LED.md](STATUS_LED.md) | GPIO3 通信指示灯 |
| [DUAL_CAN.md](DUAL_CAN.md) | 两台设备 ESP-NOW 双机转发 |
| [../hardware/README.md](../hardware/README.md) | ESP32-S3 Mini、SN65HVD230 与插座引脚顺序 |

## 连接方式

| 文档 | 内容 |
| --- | --- |
| [WIFI.md](WIFI.md) | 蓝牙安全配网与 TLS 1.2 局域网 |
| [WIFI_PROVISION.md](WIFI_PROVISION.md) | Linux 终端配网。脚本面向固定台架目标；一般使用应用内 Wi-Fi 页 |
| [../scripts/wifi-hotspot.md](../scripts/wifi-hotspot.md) | 临时热点测试 |
| [USB.md](USB.md) | 原生 USB、远程设置命令 `0x19`，以及两台设备的 USB 配对 |
| [UART.md](UART.md) | 外部 3.3 V UART、字节视图，以及 VOFA+ FireWater / JustFloat 波形 |

## 协议

| 文档 | 内容 |
| --- | --- |
| [PROTOCOL.md](PROTOCOL.md) | 20 字节数据包、订阅与设置命令（英文） |
| [MOTOR_PROTOCOLS.md](MOTOR_PROTOCOLS.md) | 电机反馈监控、查询与历史命令字段 |
| [MOTOR_CATALOG.md](MOTOR_CATALOG.md) | 电机型号目录 |
| [DM_IMU_L1.md](DM_IMU_L1.md) | 达妙 DM-IMU-L1 CAN 监控 |

## 测试台架与压力测试

主机测试入口见 [tests/README.md](../tests/README.md)。

| 文档 | 内容 |
| --- | --- |
| [AUTONOMOUS_TESTING.md](AUTONOMOUS_TESTING.md) | CAN 模式自主测试台架 |
| [CAN_HIGH_LOAD.md](CAN_HIGH_LOAD.md) | CAN 高负载测试和使用边界 |
| [BLE-STRESS.md](BLE-STRESS.md) | BLE 传输压力测试与诊断（英文） |
| [SERIAL_STRESS.md](SERIAL_STRESS.md) | USB / UART 可重复压力测试 |
| [VALIDATION.md](VALIDATION.md) | 首次源码发布验证 |
| [../fixtures/stm32-h723/README.md](../fixtures/stm32-h723/README.md) | STM32H723 经典 CAN 电机 / IMU 模拟台架 |
| [../firmware/tests/wifi_txtest/README.md](../firmware/tests/wifi_txtest/README.md) | 独立 Wi-Fi 发射测试镜像，不是产品固件 |

## 性能与 Wi-Fi UART 测量记录

| 文档 | 内容 |
| --- | --- |
| [PERFORMANCE.md](PERFORMANCE.md) | 性能调整与测量总记录 |
| [WIFI_UART_DIAGNOSTICS.md](WIFI_UART_DIAGNOSTICS.md) | Wi-Fi UART 分层诊断（P0）与 TCP_NODELAY（P1） |
| [WIFI_UART_DIAG_MEASUREMENT.md](WIFI_UART_DIAG_MEASUREMENT.md) | P0＋P1 实体复测 |
| [WIFI_UART_AB.md](WIFI_UART_AB.md) | P0-only / P0＋P1 对照 |
| [WIFI_UART_P5.md](WIFI_UART_P5.md) | P5 单因素对照 |

## 发行与依赖

| 文档 | 内容 |
| --- | --- |
| [RELEASING.md](RELEASING.md) | Release 交付要求 |
| [releases/](releases/) | 历次套件发布说明 |
| [DEPENDENCIES.md](DEPENDENCIES.md) | 依赖与协议来源 |
| [../firmware/fonts/README.md](../firmware/fonts/README.md) | 本机屏幕字库与 SIL OFL 子集 |

## 图片资源

`assets/` 存放根目录横幅和 Android WebView 预览（`assets/app-overview.png`、`assets/app-detail.png`）。根目录总览使用的桌面截图在 `desktop/preview-*.png`。本机屏幕静图、动画和 `panel-page-timings.csv` 与 [LOCAL_PANEL.md](LOCAL_PANEL.md) 放在本目录。
