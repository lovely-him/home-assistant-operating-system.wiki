# Waveshare SX1262 HAT 使用例程分析

## 1. 官方例程概述

Waveshare 提供了两套例程：
1. **Python 例程** (`Sx126x_lorawan_hat_code/python/lora/`)
2. **C++ 例程** (`rpi-lorawan/`) - 基于 RadioLib

## 2. 树莓派 BCM 引脚定义（官方例程使用）

### 2.1 Python 例程引脚配置

```python
# transmitter.py / receiver.py (Line 9-10)
busId = 0           # SPI 总线 0 (/dev/spidev0.0)
csId = 0            # CS 片选 0
resetPin = 18       # BCM 18 (物理引脚 12)
busyPin = 20        # BCM 20 (物理引脚 38)
irqPin = 16         # BCM 16 (物理引脚 36)
txenPin = 6         # BCM 6  (物理引脚 31)
rxenPin = -1        # 不使用（DIO2 自动控制）
```

**关键配置**:
```python
LoRa.setDio2RfSwitch()  # 使用 DIO2 作为 RF 开关控制
```

### 2.2 C++ 例程引脚配置

```cpp
// config.h (Line 5-11)
#define LORA_CS_PIN     21      // BCM 21 (物理引脚 40)
#define LORA_DIO1_PIN   16      // BCM 16 (物理引脚 36)
#define LORA_RST_PIN    18      // BCM 18 (物理引脚 12)
#define LORA_BUSY_PIN   20      // BCM 20 (物理引脚 38)

#define LORA_SPI_BUS    0       // SPI 总线 0
#define LORA_SPI_HZ     2000000 // 2 MHz
```

**关键配置**:
```cpp
radio.setDio2AsRfSwitch(true);  // 使用 DIO2 作为 RF 开关控制
```

### 2.3 引脚对比

| 功能 | Python 例程 BCM | C++ 例程 BCM | 物理引脚 | 说明 |
|------|----------------|-------------|---------|------|
| **CS** | 0 (默认) | 21 | 24 或 40 | 片选引脚 |
| **RESET** | 18 | 18 | 12 | 复位引脚 |
| **BUSY** | 20 | 20 | 38 | 状态引脚 |
| **DIO1 (IRQ)** | 16 | 16 | 36 | 中断引脚 |
| **TXEN** | 6 | - | 31 | 发射使能（可选）|
| **RXEN** | -1 | - | - | 不使用 |

**注意**:
- Python 例程使用 BCM 6 作为 TXEN
- C++ 例程不显式配置 TXEN，依赖 `setDio2AsRfSwitch(true)`
- 两个例程都使用 DIO2 自动控制 RF 开关

## 3. 树莓派 BCM 到物理引脚映射

树莓派使用 BCM (Broadcom) 编号系统：

| BCM 编号 | 物理引脚 | 功能 |
|---------|---------|------|
| BCM 0 | 27 | SPI0_CE0 (默认) |
| BCM 6 | 31 | GPIO6 |
| BCM 8 | 24 | SPI0_CE0 |
| BCM 16 | 36 | GPIO16 |
| BCM 18 | 12 | GPIO18 |
| BCM 20 | 38 | GPIO20 |
| BCM 21 | 40 | GPIO21 |

## 4. 初始化流程

### 4.1 Python 初始化流程

```python
from LoRaRF import SX126x

# 1. 创建 SX126x 对象
LoRa = SX126x()

# 2. 初始化（指定引脚）
busId = 0           # SPI 总线
csId = 0            # CS 引脚
resetPin = 18       # RESET 引脚
busyPin = 20        # BUSY 引脚
irqPin = 16         # IRQ 引脚
txenPin = 6         # TXEN 引脚（可选）
rxenPin = -1        # RXEN 引脚（不使用）

if not LoRa.begin(busId, csId, resetPin, busyPin, irqPin, txenPin, rxenPin):
    raise Exception("LoRa radio initialization failed")

# 3. 配置 DIO2 作为 RF 开关
LoRa.setDio2RfSwitch()

# 4. 设置频率
LoRa.setFrequency(868000000)  # 868 MHz (欧洲)

# 5. 设置发射功率
LoRa.setTxPower(22, LoRa.TX_POWER_SX1262)  # +22 dBm

# 6. 设置调制参数
sf = 7          # 扩频因子
bw = 125000     # 带宽 125 kHz
cr = 5          # 编码率 4/5
LoRa.setLoRaModulation(sf, bw, cr)

# 7. 设置数据包参数
headerType = LoRa.HEADER_EXPLICIT
preambleLength = 12
payloadLength = 15
crcType = True
LoRa.setLoRaPacket(headerType, preambleLength, payloadLength, crcType)

# 8. 设置同步字
LoRa.setSyncWord(0x3444)  # 公共网络
```

### 4.2 C++ 初始化流程

```cpp
#include "RadioLib.h"
#include "hal/RPi/PiHal.h"

// 1. 初始化 HAL
PiHal hal(LORA_SPI_BUS, LORA_SPI_HZ, 0, 0);

// 2. 创建 SX1262 对象
SX1262 radio = new Module(&hal, LORA_CS_PIN, LORA_DIO1_PIN,
                          LORA_RST_PIN, LORA_BUSY_PIN);

// 3. 初始化射频
int16_t state = radio.begin();
if (state != RADIOLIB_ERR_NONE) {
    printf("radio.begin failed: %d\n", state);
    return 1;
}

// 4. 配置 DIO2 作为 RF 开关
radio.setDio2AsRfSwitch(true);

// 5. 配置 LoRaWAN（如果使用 LoRaWAN）
extern const LoRaWANBand_t EU868;
LoRaWANNode node(&radio, &EU868);

// 6. OTAA 激活
uint64_t joinEUI = ...;
uint64_t devEUI = ...;
state = node.beginOTAA(joinEUI, devEUI, nullptr, LORAWAN_APP_KEY);
```

## 5. 收发示例

### 5.1 Python 发送

```python
# 准备消息
message = "Hello LoRa!"
messageList = [ord(c) for c in message]

# 开始数据包
LoRa.beginPacket()
LoRa.write(messageList, len(messageList))
LoRa.endPacket()

# 等待发送完成
LoRa.wait()

# 打印发送时间和数据速率
print(f"Transmit time: {LoRa.transmitTime():.2f} ms")
print(f"Data rate: {LoRa.dataRate():.2f} byte/s")
```

### 5.2 Python 接收

```python
# 请求接收
LoRa.request()

# 等待数据包
LoRa.wait()

# 读取消息
message = ""
while LoRa.available() > 0:
    message += chr(LoRa.read())

# 打印接收信息
print(f"Message: {message}")
print(f"RSSI: {LoRa.packetRssi():.2f} dBm")
print(f"SNR: {LoRa.snr():.2f} dB")
```

## 6. 参考资料

- [Waveshare SX1262 Wiki](https://www.waveshare.com/wiki/SX1262_XXXM_LoRaWAN/GNSS_HAT)
- [RadioLib 文档](https://github.com/jgromes/RadioLib)
- [LoRaRF Python 库](https://github.com/chandrawi/LoRaRF-Python)
- [Meshtastic Linux Native 文档](https://meshtastic.org/docs/hardware/devices/linux-native-hardware/)
