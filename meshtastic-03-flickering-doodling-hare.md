# 阶段三：系统集成实施计划

## Context

Orange Pi 3B + Waveshare SX1262 HAT 的 Meshtastic 集成已完成阶段一（x86 编译验证）和阶段二（Buildroot 包开发）。阶段三需要完成系统级集成：RK3566 的 SPI3 默认禁用，需要通过设备树覆盖层启用；内核需要 SPI_SPIDEV 驱动；meshtasticd 需要正确的 GPIO 引脚映射配置。

硬件引脚映射详见 `3_0_hardware_peripheral_matching.md` §4。

## 需修改/创建的文件总览

| 操作 | 文件路径 |
|------|---------|
| 修改 | `buildroot-external/board/rockchips/rk3566_orangepi3b/kernel.config` |
| 创建 | `buildroot-external/board/rockchips/rk3566_orangepi3b/patches/linux/0001-arm64-dts-rockchip-orangepi-3b-Enable-SPI3-and-UART7-for-Meshtastic.patch` |
| 修改 | `buildroot-external/configs/rk3566_orangepi3b_defconfig` |
| 创建 | `buildroot-external/board/rockchips/rk3566_orangepi3b/rootfs-overlay/etc/meshtasticd/config.yaml` |

---

## Step 1: 内核配置 — 启用 SPI_SPIDEV

**文件**: `buildroot-external/board/rockchips/rk3566_orangepi3b/kernel.config`

共享 rockchip 内核配置 (`kernel-arm64-rockchip.config`) 中 `CONFIG_SPI_SPIDEV=m`（模块）。由于 HAOS 使用 SquashFS 只读根分区，模块自动加载可能不可靠。在板级 kernel.config fragment 中覆盖为内建：

```
CONFIG_SPI_SPIDEV=y
```

追加到现有内容末尾即可，Buildroot 的 config fragment 机制会用后面的值覆盖前面的。

---

## Step 2: 内核 DTS 补丁 — 启用 SPI3 和 UART7

### 2a. 创建板级 patches 目录和 Linux 内核补丁

**创建**: `buildroot-external/board/rockchips/rk3566_orangepi3b/patches/linux/0001-arm64-dts-rockchip-orangepi-3b-Enable-SPI3-and-UART7-for-Meshtastic.patch`

RK3566 的 `rk356x.dtsi` 中 SPI3 节点（地址 0xfe640000）和 UART7 节点（地址 0xfe6b0000）默认 `status = "disabled"`。通过内核 DTS 补丁直接修改 `rk3566-orangepi-3b-v2.1.dts`，启用这两个外设。

补丁内容参考 `board/rk3528_tvbox_x88pro13/patches/linux/` 的格式，使用标准 git patch 格式。补丁会在 Buildroot 编译内核时自动应用。

**说明**:
- `compatible = "rohm,dh2228fv"` — 内核 6.12 的 spidev 驱动不接受 `linux,spidev`，使用此兼容字符串是社区通用做法
- `spi-max-frequency = 10MHz` — 保守值，Waveshare HAT 支持最高 18MHz，可后续调优
- `pinctrl-0` 引用 `rk3568-pinctrl.dtsi` 中已定义的 SPI3_M0 和 UART7_M2 引脚组
- UART7 注释说明了 GNSS 引脚从 Pin 8/10 (UART2) 飞线至 Pin 15/16 (UART7_M2) 的原因

### 2b. 修改 defconfig 添加板级 patch 目录

**修改**: `buildroot-external/configs/rk3566_orangepi3b_defconfig`

在 `BR2_GLOBAL_PATCH_DIR` 中添加板级 patches 目录：

```
BR2_GLOBAL_PATCH_DIR="$(BR2_EXTERNAL_HAOS_PATH)/patches $(BR2_EXTERNAL_HAOS_PATH)/board/rockchips/rk3566_orangepi3b/patches"
```

Buildroot 会在编译 Linux 内核时自动应用 `board/rockchips/rk3566_orangepi3b/patches/linux/` 目录下的所有 `.patch` 文件。这种方式相比 DT overlay 的优势：
- 无需运行时加载 overlay，SPI3 和 UART7 在内核启动时即可用
- 无需 `haos-config.txt` 配置，避免 RAUC OTA 覆盖配置文件的问题
- 板级硬件配置与软件包解耦，符合 Buildroot 架构设计

---

## Step 3: config.yaml — meshtasticd 引脚映射配置

**创建**: `buildroot-external/board/rockchips/rk3566_orangepi3b/rootfs-overlay/etc/meshtasticd/config.yaml`

引脚映射基于 `3_0_hardware_peripheral_matching.md` §4 的最终映射表。

```yaml
Lora:
  Module: sx1262
  DIO2_AS_RF_SWITCH: true
  DIO3_TCXO_VOLTAGE: false
  SX126X_MAX_POWER: 22
  spidev: spidev3.0
  CS:
    pin: 24
    gpiochip: 4
    line: 6
  Busy:
    pin: 38
    gpiochip: 3
    line: 26
  Reset:
    pin: 12
    gpiochip: 3
    line: 23
  IRQ:
    pin: 36
    gpiochip: 3
    line: 29

GPS:
  SerialPath: /dev/ttyS7
  # BaudRate 默认 9600，可省略

Webserver:
  Port: 443
  RootPath: /usr/share/meshtasticd/web
```

**配置说明**:
- `spidev` 字段不含 `/dev/` 前缀，meshtasticd (Portduino) 会自动拼接 `/dev/` 路径
- `pin` 为物理引脚编号，`gpiochip` 指定 GPIO 控制器编号，`line` 为 chip 内偏移（非全局 GPIO 编号）
- `DIO2_AS_RF_SWITCH: true` — Waveshare HAT 使用 DIO2 控制 RF 开关
- `DIO3_TCXO_VOLTAGE: false` — 该 HAT 不使用 TCXO
- `SX126X_MAX_POWER: 22` — 最大发射功率 22dBm
- `GPS.SerialPath: /dev/ttyS7` — UART7 (Pin 15/16)，HAT 原始 GNSS 引脚 (Pin 8/10) 飞线至此

### 踩坑记录：硬件验证中发现的两个关键问题

**问题 1: spidev 路径重复**

meshtasticd 的 Portduino 层会在 `spidev` 值前自动拼接 `/dev/`。如果配置写 `/dev/spidev3.0`，实际打开的路径变成 `/dev//dev/spidev3.0`，导致 `errno=2 (ENOENT)`。日志表现为：
```
Portduino critical error: Failed to open posix file /dev//dev/spidev3.0, errno=2
No hardware spi chip found...
```

**问题 2: gpiochip 必须显式指定**

RK3566 的 GPIO 分布在 5 个独立的 gpiochip 上（每个 32 线）。meshtasticd 默认使用 `gpiochip0`（源码 `PortduinoGlue.cpp:556`，`lora_default_gpiochip` 默认值为 0）。如果不指定 `gpiochip` 字段，所有 GPIO 操作都会发到 gpiochip0，导致 SEGV 段错误。日志表现为：
```
Initializing GPIO24 on chip gpiochip0
meshtasticd.service: Main process exited, code=dumped, status=11/SEGV
```

正确做法是在每个 GPIO 引脚配置中显式指定 `gpiochip` 和 chip 内 `line` 偏移。配置解析逻辑见源码 `PortduinoGlue.cpp:readGPIOFromYaml()`：
```cpp
destPin.pin = sourceNode["pin"].as<int>(pinDefault);
destPin.line = sourceNode["line"].as<int>(destPin.pin);
destPin.gpiochip = sourceNode["gpiochip"].as<int>(portduino_config.lora_default_gpiochip);
```

---

## Step 4: systemd 服务（无需修改）

当前 `meshtasticd.service` 配置已满足需求：
- `User=root` — 有权访问 /dev/spidev* 和 /dev/gpiochip*
- `ProtectSystem=strict` + `ReadWritePaths=/var/lib/meshtasticd /etc/meshtasticd` — 不影响 /dev 访问
- `DevicePolicy` 默认为 `auto`，允许所有设备访问

---

## 验证方案

### 编译验证
```bash
# 进入构建环境
./scripts/enter.sh

# 清理并重新编译 meshtastic 包
make rk3566_orangepi3b-config
make meshtastic-dirclean
make meshtastic-rebuild

# 检查产物
ls -l output/images/meshtastic-sx1262-orangepi3b.dtbo
ls -l output/target/usr/sbin/meshtasticd
ls -l output/target/etc/meshtasticd/config.yaml
```

### 运行时验证
```bash
# 1. 检查 SPI 设备
ls -l /dev/spidev3.0

# 2. 检查 GPIO 控制器
gpiodetect
gpioinfo gpiochip3    # GPIO3 bank (RESET/BUSY/IRQ)
gpioinfo gpiochip4    # GPIO4 bank (CS/SPI pins)

# 3. 检查设备树是否生效
cat /proc/device-tree/spi@fe640000/status    # 应为 "okay"
cat /proc/device-tree/serial@fe6b0000/status  # UART7，应为 "okay"

# 4. 检查 meshtasticd 服务
systemctl status meshtasticd
journalctl -u meshtasticd -f

# 5. 验证 GPIO 初始化日志应显示正确的 gpiochip：
#   Initializing GPIO24 on chip gpiochip4
#   Initializing GPIO36 on chip gpiochip3
#   Initializing GPIO38 on chip gpiochip3
#   Initializing GPIO12 on chip gpiochip3
```

### SPI 通信测试
```bash
# 使用 spidev_test 测试 SPI
spidev_test -D /dev/spidev3.0 -s 2000000
```

### GPIO 手动验证
```bash
# libgpiod 方式（与 meshtasticd 使用相同接口）
gpioget gpiochip3 26    # BUSY (GPIO3_D2)
gpioget gpiochip3 23    # RESET (GPIO3_C7)
gpioget gpiochip3 29    # IRQ (GPIO3_D5)

# sysfs 方式（使用绝对 GPIO 编号）
echo 122 > /sys/class/gpio/export    # BUSY = GPIO3_D2 = 3×32+3×8+2
cat /sys/class/gpio/gpio122/direction
echo 122 > /sys/class/gpio/unexport
```

### 常见问题

1. **初始化失败**: 检查 SPI 设备是否存在，GPIO 权限是否正确
2. **无法发送/接收**: 检查天线是否连接，频率是否正确
3. **CRC 错误**: 温度漂移问题（TCXO 缺失），短时间测试可忽略
4. **功率过高**: 欧洲地区建议使用 +18 dBm
