# Meshtastic 硬件模块配置指南

## 支持的 LoRa 模块类型

Meshtastic 支持以下 LoRa 芯片：

### 1. **SX126x 系列**（推荐）
- **SX1262**：最常用，支持 868/915 MHz，输出功率最高 22 dBm
- **SX1268**：类似 SX1262，但频率范围不同（410-810 MHz）

**常见模块**：
- Waveshare SX1262 LoRa HAT（当前配置）
- Ebyte E22-900M30S / E22-400M33S
- RAK Wireless RAK4631

**配置示例**：
```yaml
Lora:
  Module: sx1262
  DIO2_AS_RF_SWITCH: true      # 使用 DIO2 作为 RF 开关
  DIO3_TCXO_VOLTAGE: false     # 或 1.8 / 3.3（如果使用 TCXO）
  SX126X_MAX_POWER: 22         # 最大输出功率（dBm）
  spidev: spidev3.0            # SPI 设备路径
  CS:                          # 片选引脚
    pin: 24
    gpiochip: 4
    line: 6
  Busy:                        # 忙碌引脚
    pin: 38
    gpiochip: 3
    line: 26
  Reset:                       # 复位引脚
    pin: 12
    gpiochip: 3
    line: 23
  IRQ:                         # 中断引脚
    pin: 36
    gpiochip: 3
    line: 29
```

### 2. **RF95/SX127x 系列**（旧款）
- **RF95 (SX1276/SX1278)**：较老的芯片，功耗较高

**常见模块**：
- Adafruit RFM95W LoRa Radio
- HopeRF RFM95/96/97/98

**配置示例**：
```yaml
Lora:
  Module: RF95
  Reset: 25
  CS: 7
  IRQ: 22
```

### 3. **LR1121**（新款，支持 2.4GHz）
- 支持 Sub-GHz 和 2.4 GHz 双频段
- 内置 GNSS 扫描功能

**配置示例**：
```yaml
Lora:
  Module: lr1121
  CS: 0
  IRQ: 6
  Reset: 2
  Busy: 4
  DIO3_TCXO_VOLTAGE: 1.8
```

### 4. **SX1280**（2.4 GHz）
- 专用于 2.4 GHz ISM 频段
- 短距离、高速率

**配置示例**：
```yaml
Lora:
  Module: sx1280
  CS: 21
  IRQ: 16
  Busy: 20
  Reset: 18
```

---

## 支持的 GNSS 模块类型

Meshtastic 通过 **NMEA 协议**与 GNSS 模块通信，支持几乎所有输出 NMEA 格式的 GNSS 模块：

### 常见 GNSS 芯片
- **u-blox 系列**：NEO-6M, NEO-7M, NEO-8M, NEO-M9N（推荐）
- **Quectel 系列**：L76, L80, L86, LC29H
- **MediaTek 系列**：MT3333, MT3339
- **Atgm336h**：国产低成本方案

### GNSS 配置
GNSS 配置非常简单，只需指定串口路径：

```yaml
GPS:
  SerialPath: /dev/ttyS7    # UART7 对应 /dev/ttyS7
```

**波特率**：大多数 GNSS 模块默认使用 **9600 baud**，Meshtastic 会自动检测。

---

## 如何更换模块

### 方法 1：修改主配置文件（推荐）

编辑 `/etc/meshtasticd/config.yaml`：

```bash
# 在设备上执行
vi /etc/meshtasticd/config.yaml
```

修改 `Lora` 部分，更改 `Module` 类型和引脚配置。

### 方法 2：使用配置片段（模块化）

Meshtastic 支持配置目录机制：

1. **可用配置**：`/etc/meshtasticd/available.d/`（预定义配置模板）
2. **激活配置**：`/etc/meshtasticd/config.d/`（实际生效的配置）

**激活某个配置**：
```bash
# 查看可用配置
ls /etc/meshtasticd/available.d/

# 激活 Waveshare SX1262 配置
ln -s /etc/meshtasticd/available.d/lora-waveshare-sxxx.yaml \
      /etc/meshtasticd/config.d/lora.yaml

# 重启服务
systemctl restart meshtasticd
```

### 方法 3：在 Buildroot 中预配置

修改 `buildroot-external/board/rockchips/rk3566_orangepi3b/rootfs-overlay/etc/meshtasticd/config.yaml`，然后重新编译镜像。

---

## 引脚配置说明

### Orange Pi 3B 的 GPIO 编号

Orange Pi 3B 使用 **多个 GPIO chip**，需要指定：
- `pin`：物理引脚编号（40-pin header）
- `gpiochip`：GPIO 控制器编号（通常是 3 或 4）
- `line`：GPIO 控制器内的线路编号

**查看 GPIO chip 映射**：
```bash
gpioinfo
```

### Waveshare SX1262 HAT 引脚映射

| 功能 | 物理引脚 | GPIO Chip | Line | 说明 |
|------|---------|-----------|------|------|
| SPI3 MOSI | 19 | 4 | - | SPI 数据输出 |
| SPI3 MISO | 21 | 4 | - | SPI 数据输入 |
| SPI3 SCK | 23 | 4 | - | SPI 时钟 |
| SPI3 CS | 24 | 4 | 6 | 片选 |
| DIO1 (IRQ) | 36 | 3 | 29 | 中断 |
| BUSY | 38 | 3 | 26 | 忙碌信号 |
| RESET | 12 | 3 | 23 | 复位 |
| UART7 TX | 15 | - | - | GNSS 数据接收 |
| UART7 RX | 16 | - | - | GNSS 数据发送 |

---

## 常见问题

### Q1: 如何知道我的模块是什么型号？

**A**: 查看模块丝印或产品说明。常见标识：
- `SX1262` / `SX1268` → SX126x 系列
- `RFM95` / `RFM96` → RF95 系列
- `E22-900M30S` → SX1262（Ebyte）
- `E22-400M33S` → SX1268（Ebyte）

### Q2: 更换模块后需要重新编译吗？

**A**: **不需要**。只需修改配置文件 `/etc/meshtasticd/config.yaml`，然后重启服务：
```bash
systemctl restart meshtasticd
```

### Q3: 如何验证模块是否正常工作？

**A**: 查看日志：
```bash
journalctl -u meshtasticd -f
```

成功初始化会显示：
```
INFO  | SX126x init result 0
INFO  | Set radio: region=UNSET, name=LongFast, config=0, ch=19, power=30
```

失败会显示：
```
WARN  | No sx1262 radio
INFO  | SX126x init result -2
```

### Q4: GNSS 模块不工作怎么办？

**A**: 检查：
1. 串口路径是否正确：`ls /dev/ttyS*`
2. 串口权限：`chmod 666 /dev/ttyS7`
3. GNSS 模块是否有天线
4. 查看 NMEA 数据：`cat /dev/ttyS7`（应该看到 `$GPGGA` 等数据）

### Q5: 可以同时使用多个 LoRa 模块吗？

**A**: 理论上可以，但 Meshtastic 当前版本只支持单个 LoRa 模块。

---

## 推荐配置

### 入门级（低成本）
- **LoRa**: Adafruit RFM95W (SX1276) - ~$20
- **GNSS**: u-blox NEO-6M - ~$10

### 标准配置（当前）
- **LoRa**: Waveshare SX1262 HAT - ~$30
- **GNSS**: u-blox NEO-M8N - ~$15

### 高级配置
- **LoRa**: LR1121 模块（双频段 + 内置 GNSS 扫描）- ~$50
- **GNSS**: u-blox NEO-M9N（多星系统）- ~$25

---

## 参考资料

- [Meshtastic 官方硬件文档](https://meshtastic.org/docs/hardware/)
- [Meshtastic Linux 配置](https://meshtastic.org/docs/development/linux/)
- [RadioLib 支持的模块](https://github.com/jgromes/RadioLib)
- 配置示例：`/etc/meshtasticd/available.d/`

---

**版本**: 1.0 | **更新**: 2026-03-10
