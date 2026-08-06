# OpenWrt meshtasticd 配置参考

## 1. OpenWrt meshtasticd 包概述

### 1.1 安装方式

根据 [Meshtastic OpenWrt 文档](https://meshtastic.org/docs/hardware/devices/openwrt/)：

**OpenWrt 24.10 (稳定版)**:
```bash
# 添加 Meshtastic 仓库
# 参考: https://openwrt.meshtastic.org/

# 安装核心包
opkg install meshtasticd

# 安装 Web 界面（可选）
opkg install meshtasticd-web
```

**OpenWrt SNAPSHOT**:
```bash
# 使用 apk 包管理器
apk add meshtasticd
apk add meshtasticd-web
```

### 1.2 系统要求

- **存储空间**: >2MB 可用闪存
- **硬件接口**: USB 端口或 SPI 接口
- **CPU 架构**: 支持所有 OpenWrt 支持的 CPU 架构
- **测试平台**: OpenWrt One, Raspberry Pi 3/4/5

### 1.3 服务管理

```bash
# 服务控制
/etc/init.d/meshtasticd status
/etc/init.d/meshtasticd start
/etc/init.d/meshtasticd stop
/etc/init.d/meshtasticd restart

# 查看日志
logread | grep meshtasticd
```

## 2. 配置文件结构

### 2.1 配置文件位置

根据 [Meshtastic Linux Native 文档](https://meshtastic.org/docs/hardware/devices/linux-native-hardware/)：

**主配置文件**:
- 默认位置: `/etc/meshtasticd/config.yaml`
- 命令行指定: `meshtasticd -c /path/to/config.yaml`
- 当前目录: `./config.yaml`

**优先级顺序**:
1. `-c/--config` 参数指定的配置文件（最高优先级）
2. 当前目录的 `config.yaml`
3. `/etc/meshtasticd/config.yaml`（默认）

**无线电预设配置**:
- 可用配置: `/etc/meshtasticd/available.d/`
- 启用配置: `/etc/meshtasticd/config.d/`

```bash
# 启用特定频段配置
cp /etc/meshtasticd/available.d/lora-MeshAdv-900M30S.yaml \
   /etc/meshtasticd/config.d/
```

**持久化数据**:
- 数据库文件: `/srv/meshtasticd/.portduino/default/prefs/`
- 包含设备配置、消息历史等

### 2.2 配置文件格式

Meshtasticd 使用 YAML 格式配置文件，主要包含以下部分：

```yaml
Lora:
  Module: <芯片型号>          # sx1262, sx1276 等
  DIO2_AS_RF_SWITCH: <bool>   # DIO2 控制 RF 开关
  DIO3_TCXO_VOLTAGE: <bool>   # TCXO 电压控制
  SX126X_MAX_POWER: <int>     # 最大发射功率 (dBm)
  spidev: <设备名>            # SPI 设备（不含 /dev/ 前缀）

  # 每个 GPIO 引脚可独立指定 gpiochip 和 line
  CS:
    pin: <物理引脚号>          # 标识用
    gpiochip: <gpiochip 编号>  # GPIO 控制器编号
    line: <gpiochip 内偏移>    # gpiochip 内相对偏移
  Busy: ...
  Reset: ...
  IRQ: ...

Webserver:
  Port: <端口号>
  RootPath: <Web 文件路径>

GPS:
  Enabled: <bool>
  SerialPath: <串口设备路径>
  BaudRate: <波特率>
```

GPIO 引脚配置的 `line` 字段含义及计算方式详见 `3_0_hardware_peripheral_matching.md` §2.2。

## 3. OpenWrt GPIO 访问方式

### 3.1 现代接口（libgpiod，推荐）

```bash
# 安装 gpiod-tools
opkg update
opkg install gpiod-tools

# 列出 GPIO 芯片
gpiodetect

# 列出指定 gpiochip 的线路
gpioinfo gpiochip4

# 读取 GPIO 状态（gpiochip + line 偏移）
gpioget gpiochip4 6

# 设置 GPIO 状态
gpioset gpiochip4 6=1
```

### 3.2 传统 sysfs 接口（已弃用，使用绝对 GPIO 编号）

```bash
# 导出 GPIO（绝对编号）
echo 134 > /sys/class/gpio/export

# 设置方向
echo out > /sys/class/gpio/gpio134/direction

# 设置值
echo 1 > /sys/class/gpio/gpio134/value

# 取消导出
echo 134 > /sys/class/gpio/unexport
```

### 3.3 GPIO 编号查找

```bash
# 查找 GPIO 基址
cat /sys/class/gpio/gpiochip*/base
cat /sys/class/gpio/gpiochip*/label

# 或使用 gpioinfo 查看完整信息
gpioinfo
```

### 3.4 SPI 设备验证

```bash
# 检查 SPI 设备
ls -l /dev/spidev*

# 安装 spi-tools 测试
opkg install spi-tools
spidev_test -D /dev/spidev3.0 -s 2000000
```

## 4. 与 Buildroot 的对比

| 对比项 | OpenWrt | Buildroot (HAOS) |
|--------|---------|-----------------|
| **配置文件** | `/etc/meshtasticd/config.yaml` | `/etc/meshtasticd/config.yaml` |
| **包管理** | opkg/apk 运行时安装 | 编译时集成，无运行时包管理 |
| **服务管理** | `/etc/init.d/meshtasticd` (procd) | systemd (`meshtasticd.service`) |
| **预设配置** | `available.d/` + `config.d/` 机制 | 编译时写入固定配置 |

## 5. 参考资料

- [Meshtastic on OpenWrt Routers](https://meshtastic.org/docs/hardware/devices/openwrt/)
- [Meshtastic on Linux-Native Devices](https://meshtastic.org/docs/hardware/devices/linux-native-hardware/)
- [OpenWrt GPIO Wiki](https://openwrt.org/docs/techref/hardware/port.gpio)
- [Meshtastic Config Examples](https://forge.hackers.town/drwho/Meshtastic-Exploiteers-Hacker-Pager/src/branch/master/bin/config-dist.yaml)
- [BananaPi R4 Config Example](https://forge.hackers.town/drwho/Meshtastic-Exploiteers-Hacker-Pager/src/branch/master/bin/config.d/OpenWRT/BananaPi-BPI-R4-sx1262.yaml)
- [OpenWrt Meshtastic Repository](https://openwrt.meshtastic.org/)
