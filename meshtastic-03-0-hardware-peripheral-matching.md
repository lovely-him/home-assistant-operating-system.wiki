# 阶段三：硬件分析与引脚映射

## 1. Meshtastic 硬件外设需求

### 1.1 必需外设

根据 [Meshtastic Linux Native 文档](https://meshtastic.org/docs/hardware/devices/linux-native-hardware/)，Meshtastic 需要以下硬件接口：

#### LoRa 无线模块（必需）
- **接口类型**: SPI 或 USB
- **支持芯片**: SX1262, SX1268, SX1276, SX1278 等
- **必需引脚**:
  - SPI 接口: MOSI, MISO, SCK, CS
  - 控制引脚: RESET, BUSY, DIO1 (IRQ)
  - RF 开关控制: RXEN, TXEN (可选，部分模块使用 DIO2 自动控制)

#### GPIO 访问权限
- 需要 root 权限或具有 GPIO/SPI 访问权限的用户

### 1.2 可选外设

- **GNSS/GPS 模块**: 通过 UART 或 I²C 接口
- **显示屏**: I²C 接口 (OLED/LCD)
- **按钮**: GPIO 输入
- **蜂鸣器**: GPIO PWM 输出

### 1.3 硬件兼容性说明

**SX1262 芯片支持**: Meshtastic 完全支持 SX1262/SX1268 等 LoRa 芯片
- 通信方式: 标准 4 线 SPI + 控制引脚（RESET/BUSY/DIO1）
- 配置方式: 通过 config.yaml 正确映射引脚即可使用
- 注意: 不同厂商的 HAT 板可能引脚布局不同，需要根据实际硬件调整配置

**Waveshare SX1262 HAT 已知问题**:
- **缺少温控晶振（TCXO）**: 该模块未采用温控晶振，存在温度漂移问题
- **影响**: 长文本和长时间通信可能出现校验错误，导致接收失败
- **适用场景**:
  - ✅ 短期实验测试完全可用
  - ❌ 不推荐用于生产环境或长时间运行
- **参考**: [YouTube 视频说明](https://www.youtube.com/watch?v=PND1GlMSrEM)

## 2. 香橙派 3B v2.1 40 针引脚定义

### 2.1 40 针引脚对照表

| Pin | 功能 | Pin | 功能 |
|-----|------|-----|------|
| 1 | **3.3V** | 2 | **5V** |
| 3 | GPIO4_B4 (I2C2_SDA_M1) | 4 | **5V** |
| 5 | GPIO4_B5 (I2C2_SCL_M1) | 6 | **GND** |
| 7 | GPIO4_C3 (PWM15_IR_M1) | 8 | GPIO0_D1 (**UART2_TX_M0**) |
| 9 | **GND** | 10 | GPIO0_D0 (**UART2_RX_M0**) |
| 11 | GPIO3_C6 | 12 | GPIO3_C7 |
| 13 | GPIO4_A0 | 14 | **GND** |
| 15 | GPIO4_A2 (UART7_TX_M2) | 16 | GPIO4_A3 (UART7_RX_M2) |
| 17 | **3.3V** | 18 | GPIO4_A1 |
| 19 | GPIO4_B2 (I2C4_SDA_M0, **SPI3_MOSI_M0**) | 20 | **GND** |
| 21 | GPIO4_B0 (**SPI3_MISO_M0**) | 22 | GPIO4_A4 (UART9_TX_M2) |
| 23 | GPIO4_B3 (I2C4_SCL_M0, **SPI3_CLK_M0**) | 24 | GPIO4_A6 (**SPI3_CS0_M0**) |
| 25 | **GND** | 26 | GPIO4_A7 (SPI3_CS1_M0) |
| 27 | GPIO1_A0 (UART3_RX_M0, I2C3_SDA_M0) | 28 | GPIO1_A1 (I2C3_SCL_M0, UART3_TX_M0) |
| 29 | GPIO4_A5 (UART9_RX_M2) | 30 | **GND** |
| 31 | GPIO3_D4 (PWM11_IR_M1) | 32 | GPIO4_C0 |
| 33 | GPIO3_D7 | 34 | **GND** |
| 35 | GPIO3_D0 | 36 | GPIO3_D5 |
| 37 | GPIO3_D3 | 38 | GPIO3_D2 |
| 39 | **GND** | 40 | GPIO3_D1 |

### 2.2 RK3566 GPIO 编号计算

香橙派 3B 使用 Rockchip RK3566 芯片，每个 GPIO 组对应一个 gpiochip 设备（GPIO0→gpiochip0, GPIO3→gpiochip3, GPIO4→gpiochip4）。

#### 绝对 GPIO 编号（sysfs 使用）

**公式**: `GPIO 编号 = 组号 × 32 + 端口偏移 × 8 + 引脚偏移`

其中：
- 组号: GPIO0=0, GPIO1=1, GPIO2=2, GPIO3=3, GPIO4=4
- 端口: A=0, B=1, C=2, D=3
- 引脚偏移: 0-7

**示例**:
- GPIO4_B2 → 4×32 + 1×8 + 2 = **138**
- GPIO4_A6 → 4×32 + 0×8 + 6 = **134**
- GPIO3_D4 → 3×32 + 3×8 + 4 = **124**

#### gpiochip 内相对偏移（meshtasticd 实际使用）

meshtasticd 通过 libgpiod 操作 GPIO，配置中的 `line` 字段是 gpiochip 内的相对偏移，不是绝对 GPIO 编号。

**公式**: `line = 端口偏移 × 8 + 引脚偏移`（即绝对编号去掉 `组号 × 32` 部分）

**示例**:
- GPIO4_A6 → gpiochip=4, line = 0×8 + 6 = **6**（不是 134）
- GPIO3_C7 → gpiochip=3, line = 2×8 + 7 = **23**（不是 119）
- GPIO3_D2 → gpiochip=3, line = 3×8 + 2 = **26**（不是 122）
- GPIO3_D5 → gpiochip=3, line = 3×8 + 5 = **29**（不是 125）

**参考**: meshtasticd 源码 `PortduinoGlue.cpp` 中 `readGPIOFromYaml()` 函数，`line` 默认值为 `pin`，`gpiochip` 默认值为 Lora 段的 `gpiochip` 字段。每个引脚可独立指定 `gpiochip` 和 `line`。

## 3. Waveshare SX1262 LoRaWAN HAT 引脚定义

基于 [Waveshare Wiki](https://www.waveshare.com/wiki/SX1262_XXXM_LoRaWAN/GNSS_HAT) 和官方例程验证的引脚定义。

### 3.1 40 针引脚使用情况

**注意**: Waveshare HAT 原始设计中 CS 引脚连接到 pin 40（树莓派 BCM 21），而非 pin 24。为适配香橙派 3B 的 SPI3_CS0_M0（pin 24），已手动飞线将 CS 从 pin 40 调整到 pin 24。下表为调整后的实际接线。

| Pin | 左侧功能 | 右侧功能 | Pin |
|-----|---------|---------|-----|
| 1 | | **5V** | 2 |
| 3 | | **5V** | 4 |
| 5 | | **GND** | 6 |
| 7 | | **RXD** (GNSS) | 8 |
| 9 | **GND** | **TXD** (GNSS) | 10 |
| 11 | | **RST** | 12 |
| 13 | | **GND** | 14 |
| 15 | | | 16 |
| 17 | | | 18 |
| 19 | **MOSI** | **GND** | 20 |
| 21 | **MISO** | | 22 |
| 23 | **CLK** | **CS** *(飞线调整)* | 24 |
| 25 | **GND** | | 26 |
| 27 | | | 28 |
| 29 | | **GND** | 30 |
| 31 | **DIO4** | | 32 |
| 33 | | **GND** | 34 |
| 35 | | **DIO1** | 36 |
| 37 | | **BUSY** | 38 |
| 39 | **GND** | ~~CS (原始)~~ | 40 |

### 3.2 LoRa 模块关键引脚（基于官方例程验证）

根据 Waveshare 官方 Python 和 C++ 例程，HAT 在树莓派上使用的 BCM 引脚：

| 功能 | 树莓派 BCM | 物理引脚 | 说明 |
|------|-----------|---------|------|
| **CS** | BCM 8 (默认 SPI0_CE0) | 24 | SPI 片选 |
| **CLK** | BCM 11 (SPI0_CLK) | 23 | SPI 时钟 |
| **MOSI** | BCM 10 (SPI0_MOSI) | 19 | SPI 主出从入 |
| **MISO** | BCM 9 (SPI0_MISO) | 21 | SPI 主入从出 |
| **RESET** | BCM 18 | 12 | 复位引脚 |
| **BUSY** | BCM 20 | 38 | 状态引脚 |
| **DIO1** | BCM 16 | 36 | 中断引脚 |
| **DIO4 (TXEN)** | BCM 6 | 31 | 发射使能（可选）|

**验证来源**:
- Python 例程: `resetPin=18, busyPin=20, irqPin=16, txenPin=6`
- C++ 例程: `LORA_RST_PIN=18, LORA_BUSY_PIN=20, LORA_DIO1_PIN=16`
- 两个例程都使用 `setDio2RfSwitch()` 自动控制 RF 开关

### 3.3 GNSS 模块引脚（可选）

| 功能 | 物理引脚 | BCM 编号 | 说明 |
|------|---------|---------|------|
| **TXD** | 10 | BCM 15 | UART 发送 |
| **RXD** | 8 | BCM 14 | UART 接收 |

> **注意**: HAT 原始 GNSS 引脚 (Pin 8/10) 对应树莓派 UART0，在香橙派 3B 上对应 UART2 (ttyS2)，但 UART2 已被用作串口控制台 (`console=ttyS2,1500000n8`)。因此需要将 HAT 的 TXD/RXD 飞线改接到 Pin 15/16，对应 UART7_TX_M2/UART7_RX_M2。详见 §4 映射表。

### 3.4 控制引脚说明

- **RESET**: 复位引脚（拉低 100us 复位，正常运行时保持高电平）
- **BUSY**: 状态引脚（低=空闲/就绪，高=忙碌/无法访问寄存器）
- **DIO1**: 中断输出引脚（用于各种 SX1262 状态中断）
- **DIO4**: 发射使能引脚（可选，部分配置使用 DIO2 自动控制）

### 3.5 技术规格
- 工作电压: 3.3V (逻辑), 5V (供电)
- SPI 最大速度: 18MHz
- 接口: 标准 40 针 GPIO 排针
- RF 开关: 内置，通过 DIO2 自动控制

## 4. Waveshare SX1262 HAT 到香橙派 3B v2.1 引脚映射

根据 Waveshare HAT 的引脚定义和香橙派 3B v2.1 的 40 针布局，完整映射如下：

| 功能 | HAT 原始引脚 | 实际接线引脚 | 香橙派 GPIO | gpiochip | line | 说明 |
|------|-------------|-------------|------------|----------|------|------|
| **SPI MOSI** | 19 | 19 | GPIO4_B2 | 4 | 10 | SPI3_MOSI_M0 |
| **SPI MISO** | 21 | 21 | GPIO4_B0 | 4 | 8 | SPI3_MISO_M0 |
| **SPI CLK** | 23 | 23 | GPIO4_B3 | 4 | 11 | SPI3_CLK_M0 |
| **SPI CS** | 40 | 24 *(飞线)* | GPIO4_A6 | 4 | 6 | SPI3_CS0_M0 |
| **RESET** | 12 | 12 | GPIO3_C7 | 3 | 23 | 复位引脚 |
| **BUSY** | 38 | 38 | GPIO3_D2 | 3 | 26 | 状态引脚 |
| **DIO1 (IRQ)** | 36 | 36 | GPIO3_D5 | 3 | 29 | 中断引脚 |
| **DIO4** | 31 | 31 | GPIO3_D4 | 3 | 28 | 发射使能（可选）|
| **GNSS TXD** | 10 | 15 *(飞线)* | GPIO4_A2 | - | - | UART7_TX_M2（原 Pin 10 为 UART2，已被串口控制台占用）|
| **GNSS RXD** | 8 | 16 *(飞线)* | GPIO4_A3 | - | - | UART7_RX_M2（原 Pin 8 为 UART2，已被串口控制台占用）|
| **5V** | 2, 4 | 2, 4 | 5V | - | - | 电源 |
| **GND** | 6,9,14,20,25,30,34,39 | 对应 | GND | - | - | 地 |

**line 计算验证**（gpiochip 内相对偏移 = 端口×8 + 引脚）:
- GPIO4_B2: 1×8 + 2 = 10 ✓
- GPIO4_B0: 1×8 + 0 = 8 ✓
- GPIO4_B3: 1×8 + 3 = 11 ✓
- GPIO4_A6: 0×8 + 6 = 6 ✓
- GPIO3_C7: 2×8 + 7 = 23 ✓
- GPIO3_D2: 3×8 + 2 = 26 ✓
- GPIO3_D5: 3×8 + 5 = 29 ✓
- GPIO3_D4: 3×8 + 4 = 28 ✓

## 5. 关键配置参数说明

### 5.1 DIO2_AS_RF_SWITCH
- Waveshare SX1262 HAT 使用 DIO2 控制 RF 开关
- 需要设置 `DIO2_AS_RF_SWITCH: true`

### 5.2 DIO3_TCXO_VOLTAGE
- 如果模块使用 TCXO（温补晶振），需要启用
- **Waveshare SX1262 HAT**: 该模块**没有 TCXO**，应设置为 `false`
- 其他带 TCXO 的模块: 设置 `DIO3_TCXO_VOLTAGE: true`

### 5.3 SX126X_MAX_POWER
- 发射功率设置（单位: dBm）
- 中国地区: 22 dBm
- 欧盟地区: 18 dBm（考虑天线增益）

## 6. 参考资料

- [Meshtastic Linux Native Hardware](https://meshtastic.org/docs/hardware/devices/linux-native-hardware/)
- [Orange Pi 3B Pinout](https://pinout.ai/orange-pi-3b)
- [Waveshare SX1262 Wiki](https://www.waveshare.com/wiki/SX1262_XXXM_LoRaWAN/GNSS_HAT)
- [Orange Pi Zero 3 + E22-900M30S 配置案例](https://slomkowski.eu/meshtastic-and-meshcore-on-orange-pi-zero-3-with-e22-900m30s/)
- [Rockchip GPIO 控制文档](https://docs.forlinx.net/rockchip/rk-development-manual/Interfaces/BSP/GPIO/OK3568_4_19_206_Buildroot_Controlling_GPIO_via_sysfs.html)
- [Meshtastic 配置示例仓库](https://forge.hackers.town/drwho/Meshtastic-Exploiteers-Hacker-Pager/src/branch/master/bin/config-dist.yaml)
