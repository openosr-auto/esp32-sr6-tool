# CraftyHandy ESP32 SR6 Tool

> Website: [craftyhandy.com](https://craftyhandy.com/) | Email: openosr@gmail.com
> Web Tool: [ESP32 SR6 Tool](https://openosr-auto.github.io/esp32-sr6-tool/)

---

## 🇬🇧 English

### Introduction

Browser-based ESP32 SR6 / OSR2 calibration and debugging tool with firmware flashing, servo calibration, temperature protection, speed tuning, WiFi configuration, WebSocket remote control, Bluetooth name management, and multilingual UI.

**No software installation required** — works with Chrome/Edge browser only.

The firmware supports the full TCode v0.4 protocol, including the `I` / `S` / `G` smooth-motion terms and the `<` `>` `<>` easing modifiers.

### Firmware Versions

| Firmware | File | Description |
|----------|------|-------------|
| **Default (NTC 10K 3435)** | `SR6_ESP32-WIFI-BLE-10K-TC04.bin` | Default shipping version, for NTC sensor PCB (10K 3435), auto-pause on overheat + LED alert |
| **With NTC (5K 3470)** | `SR6_ESP32-WIFI-BLE-5K-TC04.bin` | For NTC sensor PCB (5K 3470), otherwise identical to the default |
| **Without NTC** | `SR6_ESP32-WIFI-BLE-NONTC-TC04.bin` | For legacy users without NTC hardware, pure motion control |
| **OSR2 (without NTC)** | `OSR2_ESP32-WIFI-BLE-NONTC-TC04.bin` | OSR2 three-axis kinematics, no temperature protection |

Naming: `<model>_ESP32-WIFI-BLE-<temp>-<TCode version>`, where `TC04` means TCode v0.4.

All four variants share the same EEPROM layout, so flashing between them preserves calibration values, temperature settings, speed multipliers, Bluetooth name, and WiFi credentials.

### Flashing

Download the `.bin` that matches your hardware and write it with the web tool's **Flash** tab: connect the device, select the file, then write it at start address `0x00`. No Arduino IDE or additional software is required.

### Web Tool (`index.html`)

#### Tabs

| Tab | Function |
|-----|----------|
| **Flash** | Connect ESP32, select .bin, erase/write firmware, reboot |
| **Calibration** | SR6 / OSR2 mode switch, servo zero adjustment, temp protection, speed tuning, TCode test sliders, funscript player |
| **Network** | Serial connection, WiFi config, Bluetooth name, WebSocket remote TCode control, funscript remote play |

#### Workflow

**First time (flashing)**

1. Open the web tool in **Chrome/Edge**
2. "Flash" tab → Connect device → Select .bin → Write → Disconnect

**Calibration**

1. "Calibration" tab → Connect serial → Read/Write zero, temp, speed values
2. Use TCode sliders or funscript for testing

**WiFi & Remote Control**

1. "Network" tab → Connect serial
2. Enter SSID/password → Write → **Power cycle completely (unplug USB, then reconnect) — ESP32 only loads new WiFi config on cold boot**
3. Once connected, enter ESP32 IP → Connect → Use sliders/presets/funscript

> SSID and password are stored exactly as entered and are case-sensitive.

### Pin Mapping

| Servo | GPIO |
|-------|------|
| LowerLeft | 15 |
| UpperLeft | 2 |
| LowerRight | 13 |
| UpperRight | 12 |
| LeftPitch | 4 |
| RightPitch | 14 |
| Twist | 27 |
| Valve | 25 |
| TwistFeedback | 26 |
| Vibe0 | 18 |
| Vibe1 | 19 |
| Lube (optional) | 23 |
| NTC (temp version) | 34 |
| Alarm LED (temp version) | 32 |

The OSR2 variant only drives GPIO15 and GPIO13 (stroke and roll) plus GPIO4 (pitch); GPIO2, 12, and 14 are held at their zero position.

### Firmware Commands

#### Standard TCode commands

| Command | Function | Example |
|---------|----------|---------|
| `D0` | Query firmware version | — |
| `D1` | Query TCode version | returns `TCode v0.4` |
| `D2` | List registered axes and ranges | — |
| `L0`–`L2` / `R0`–`R2` | Linear / rotation axes | `L05000` / `R07500` |
| `V0`–`V1` | Vibration channels | `V05000` |
| `A0`–`A1` | Valve / suction | `A05000` |
| `DSTOP` | Emergency stop | — |

The `I` (interval), `S` (speed), and `G` (gradient) parameters and the `<` `>` `<>` easing modifiers are supported, e.g. `L09999I2000<>`.

#### Extended commands (CraftyHandy)

| Command | Function | Format |
|---------|----------|--------|
| `D3` / `$Z` | Read/Write calibration | `$Z1500,1500,1500,1500,1500,1500` |
| `D4` / `$T` | Temperature settings (NTC only) | `$T60.0,3.0` |
| `D5` / `$S` | Speed multiplier | `$S1.0,1.0,1.0,1.0,1.0,1.0` |
| `D6` / `$B` | Bluetooth name | `$BMyDevice` |
| `D7` / `$W` | WiFi config | `$WMySSID,MyPassword` |
| `$W0` | Turn WiFi off and erase credentials | `$W0` |

> The non-NTC version returns `TEMP: N/A` for `D4`, and `TEMP: N/A (no NTC)` for `$T` without writing to EEPROM.

> The `$S` multiplier applies to the main-arm and pitch servos; the OSR2 variant writes PWM directly and is not affected.

### Language Support

Language switcher in the top-right corner supports **中文 / English / 日本語 / 한국어**.

### Bluetooth Name Persistence

Changing the Bluetooth name via `$B` saves to EEPROM automatically. The name persists across power cycles. Only letters, digits, hyphens, and underscores are allowed, 1–30 characters, case-sensitive.

### WiFi Persistence

WiFi credentials saved via `$W` are stored in EEPROM. **A full power cycle (unplug USB / disconnect power) is required** — ESP32 only reads saved credentials at cold boot. Pressing reset alone does not reload the configuration.

### NTC Temperature Protection (NTC versions)

- Temperature checked every second
- Over threshold → auto-pause all motion + LED alarm blink
- Back below "threshold − hysteresis" → auto-resume motion
- **Sensor fault protection**: readings outside −10 °C to 120 °C are treated as sensor faults and skip protection logic, preventing false triggers

The non-NTC version performs no temperature sensing and does not drive the alarm LED.

### WebSocket Remote Control

When ESP32 connects to WiFi, a WebSocket server starts on port 81. The web tool sends TCode commands via WebSocket for low-latency wireless control:

- Manual TCode command input
- 6-axis real-time sliders
- Preset action buttons (home, zero, scan)
- Funscript remote playback (original speed / 100ms / 200ms / 500ms speed adjustment)

Classic Bluetooth SPP is also available, so desktop players such as MultiFunPlayer can connect directly.

### Changelog

**v3.0** — Full TCode v0.4 support (`I` / `S` / `G` smooth-motion terms and easing modifiers); new OSR2 firmware variant; servo refresh rates aligned with the reference defaults.

---

## 🇨🇳 中文

### 简介

基于浏览器的 ESP32 SR6 / OSR2 调平与调试工具，支持固件烧录、舵机校准、温度保护、速度微调、WiFi 配网、WebSocket 远程控制、蓝牙名称修改、多语言界面等功能。

**特色**：所有功能均通过网页操作，无需安装任何软件（仅需 Chrome/Edge 浏览器）。

固件完整支持 TCode v0.4 协议，包括 `I` / `S` / `G` 平滑指令和 `<` `>` `<>` 缓动修饰符。

### 固件版本

| 固件 | 文件 | 说明 |
|------|------|------|
| **默认版（NTC 10K 3435）** | `SR6_ESP32-WIFI-BLE-10K-TC04.bin` | 默认出货版本，配备 NTC 温控 PCB (10K 3435)，超温自动暂停 + LED 报警 |
| **带温控版（NTC 5K 3470）** | `SR6_ESP32-WIFI-BLE-5K-TC04.bin` | 配备 NTC 温控 PCB (5K 3470)，其余与默认版相同 |
| **无温控版** | `SR6_ESP32-WIFI-BLE-NONTC-TC04.bin` | 无 NTC 硬件的老用户使用，纯运动控制 |
| **OSR2 版（无温控）** | `OSR2_ESP32-WIFI-BLE-NONTC-TC04.bin` | OSR2 三轴运动学，无温控硬件 |

命名规则：`<机型>_ESP32-WIFI-BLE-<温控>-<TCode 版本>`，`TC04` 表示 TCode v0.4。

四个版本共用同一套 EEPROM 布局，互相刷写不会丢失校准值、温度设置、速度系数、蓝牙名称和 WiFi 配置。

### 烧录

下载与硬件对应的 `.bin`，用网页工具的**烧录**标签写入：连接设备 → 选择文件 → 起始地址 `0x00` → 写入。无需 Arduino IDE 或其他软件。

### 网页工具（`index.html`）

#### 标签页说明

| 标签 | 功能 |
|------|------|
| **烧录** | 连接 ESP32、选择 .bin 固件、擦除 Flash、写入固件、重启设备 |
| **校准** | SR6(6轴) / OSR2(3轴) 模式切换、舵机调平值 ±10 微调、温度保护设置、速度系数调节、TCode 测试动作、funscript 脚本播放 |
| **网络设置** | 串口连接管理、WiFi SSID/密码配置、蓝牙名称修改、WiFi 远程 TCode 控制（WebSocket）、funscript 远程播放 |

#### 使用流程

**首次使用（固件烧录）**

1. 用 **Chrome/Edge** 浏览器打开网页工具
2. 点击「烧录」标签 → 连接设备 → 选择 .bin → 写入固件 → 断开

**舵机校准**

1. 点击「校准」标签 → 连接串口 → 读取/写入调平值、温度、速度参数
2. 用 TCode 滑块或 funscript 进行动作测试

**WiFi 配网 & 远程控制**

1. 点击「网络设置」标签 → 串口连接
2. 在 WiFi 配置区输入 SSID/密码 → 点写入 → **必须完全断电（拔掉 USB）再重新上电，ESP32 才会加载新配置并连接 WiFi**
3. ESP32 重启连接路由器后，在下方输入 IP 地址 → 点连接
4. 连接成功后即可通过滑块、预设按钮、funscript 远程驱动设备

> SSID 与密码按输入原样保存，区分大小写。

### 引脚映射

| 舵机 | GPIO |
|------|------|
| LowerLeft | 15 |
| UpperLeft | 2 |
| LowerRight | 13 |
| UpperRight | 12 |
| LeftPitch | 4 |
| RightPitch | 14 |
| Twist | 27 |
| Valve | 25 |
| TwistFeedback | 26 |
| Vibe0 | 18 |
| Vibe1 | 19 |
| Lube (选配) | 23 |
| NTC (温控版) | 34 |
| Alarm LED (温控版) | 32 |

OSR2 版本只驱动 GPIO15、13（行程与横滚）和 GPIO4（俯仰），2、12、14 固定输出零位。

### 固件命令

#### 标准 TCode 命令

| 命令 | 功能 | 示例 |
|------|------|------|
| `D0` | 查询固件版本 | — |
| `D1` | 查询 TCode 版本 | 返回 `TCode v0.4` |
| `D2` | 列出已注册轴与限位 | — |
| `L0`–`L2` / `R0`–`R2` | 线性轴 / 旋转轴控制 | `L05000` / `R07500` |
| `V0`–`V1` | 震动通道 | `V05000` |
| `A0`–`A1` | 阀门 / 吸附 | `A05000` |
| `DSTOP` | 紧急停止 | — |

支持 `I`（时间间隔）、`S`（速度）、`G`（渐变）参数以及 `<` `>` `<>` 缓动修饰符，例如 `L09999I2000<>`。

#### 扩展命令（CraftyHandy）

| 命令 | 功能 | 格式 |
|------|------|------|
| `D3` / `$Z` | 调平值读写 | `$Z1500,1500,1500,1500,1500,1500` |
| `D4` / `$T` | 温度设置（仅 NTC 版） | `$T60.0,3.0` |
| `D5` / `$S` | 速度系数 | `$S1.0,1.0,1.0,1.0,1.0,1.0` |
| `D6` / `$B` | 蓝牙名称 | `$BMyDevice` |
| `D7` / `$W` | WiFi 配置 | `$WMySSID,MyPassword` |
| `$W0` | 关闭 WiFi 并清除凭据 | `$W0` |

> 无温控版发送 `D4` 返回 `TEMP: N/A`；发送 `$T` 返回 `TEMP: N/A (no NTC)`，不写入 EEPROM。

> `$S` 速度系数作用于主臂与俯仰舵机；OSR2 版本直接输出 PWM，不受该系数影响。

### 多语言支持

页面右上角语言切换器支持 **中文 / English / 日本語 / 한국어** 四语界面。

### 蓝牙名称持久化

通过 `$B` 命令修改蓝牙名称后，固件自动保存到 EEPROM，断电重启后仍保持。名称仅支持字母、数字、连字符和下划线，长度 1–30 个字符，区分大小写。

### WiFi 配置持久化

通过 `$W` 命令保存 WiFi SSID/密码到 EEPROM，断电后不丢失。**必须完全断电（拔掉 USB / 断开电源）重新上电后**，ESP32 才会从 EEPROM 读取配置并自动连接 WiFi。仅按复位键（RST）不会加载新配置。

### NTC 温度保护（温控版）

- 每秒检测一次 NTC 温度
- 超过设定阈值 → 自动暂停所有运动 + LED 闪烁报警
- 温度下降回「阈值 − 回差」以下 → 自动恢复运动
- **传感器异常保护**：NTC 开路/短路时读取到无效温度（超出 −10 °C ~ 120 °C 范围），自动跳过保护逻辑，不会误触暂停

无温控版本不进行温度检测，也不会驱动报警灯。

### WebSocket 远程控制

ESP32 连接 WiFi 后自动启动 WebSocket 服务器（端口 81）。网页通过 WebSocket 发送 TCode 命令，实现低延迟无线控制。支持：

- 手动 TCode 命令输入
- 6 轴实时滑块
- 预设动作按钮（归位、归零、扫描）
- Funscript 远程播放（支持原速 / 100ms / 200ms / 500ms 速度调节）

同时保留经典蓝牙 SPP，可与 MultiFunPlayer 等桌面播放器配合使用。

### 版本记录

**v3.0** — 完整支持 TCode v0.4（`I` / `S` / `G` 平滑指令与缓动修饰符）；新增 OSR2 固件变体；舵机刷新率与参考默认值对齐。
