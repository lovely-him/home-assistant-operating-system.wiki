# Meshtastic 集成到 HAOS 流程计划

## 1. 项目概述

### 目标
在 Orange Pi 3B 运行的 Home Assistant OS 上集成 Meshtastic，实现 LoRa mesh 组网和 GNSS 定位功能。

### 硬件配置
- 主板：Orange Pi 3B (Rockchip RK3566)
- 扩展板：Waveshare SX1262 LoRaWAN/GNSS HAT
- 接口：SX1262 使用 SPI 接口，L76K GNSS 使用 UART 接口

### 预期结果
HAOS 系统层运行 meshtasticd 守护进程，直接控制 LoRa 硬件，可选通过 Home Assistant 集成插件实现可视化管理。

## 2. 技术架构

### Meshtastic 技术栈
Meshtastic 固件（C++/Arduino）→ Portduino 框架（Arduino API for Linux）→ PlatformIO 构建 → meshtasticd（Linux 可执行文件）。Portduino 让原本为 ESP32 编写的代码可以在 Linux 上运行。

### Buildroot 包管理
HAOS 基于 Buildroot 构建，所有软件在构建时编译进系统镜像。需要在 `buildroot-external/package/` 创建包定义，通过 PlatformIO 编译 meshtasticd，并处理系统依赖（libgpiod、yaml-cpp 等）。

### 与 OpenWrt 实现对比
OpenWrt 已有完整的 meshtasticd 包实现，使用相同的 `env:buildroot` 编译环境。OpenWrt 的 Makefile 可作为创建 Buildroot 包的参考，两者包管理概念相似但语法不同。

## 3. 实施流程

### 3.1 阶段一：硬件验证（推荐在 Armbian 上测试）

**目标**：验证 Waveshare SX1262 HAT 在 Orange Pi 3B 上的硬件兼容性。

**步骤**：
1. 在 Orange Pi 3B 上安装标准 Linux（Armbian/Ubuntu）
2. 启用 SPI 和 GPIO，手动配置设备树
3. 确认引脚映射（树莓派引脚 → Orange Pi 3B 引脚）
4. 手动编译运行 meshtasticd 测试硬件通信

**关键验证点**：SPI 设备可见（`/dev/spidev0.0`），meshtasticd 能识别 SX1262 芯片。

### 3.2 阶段二：软件编译与打包

**目标**：创建 Buildroot 包定义，实现自动化编译。

**步骤**：
1. 在 `buildroot-external/package/meshtastic/` 创建包定义文件（Config.in、meshtastic.mk、meshtastic.hash）
2. 修改 Dockerfile 添加 python3-pip，使用系统 Python 安装 PlatformIO，配置运行时依赖（libgpiod、yaml-cpp、bluez、libuv 等）
3. 编写构建规则：使用 PlatformIO 执行 `pio run -e buildroot`
4. 安装二进制文件到 `/usr/bin/meshtasticd` 和配置文件到 `/etc/meshtasticd/`

**参考**：OpenWrt 的 `meshtastic/openwrt` 仓库中的 Makefile。

### 3.3 阶段三：系统集成

**目标**：将 meshtasticd 完整集成到 HAOS 系统。

**步骤**：
1. 内核配置：在 `buildroot-external/board/rockchips/rk3566_orangepi3b/kernel.config` 启用 SPI/GPIO/I2C 驱动
2. 设备树配置：创建 Device Tree Overlay 定义 SX1262 的硬件连接（SPI 总线、CS/RESET/BUSY/DIO1 引脚）
3. 硬件配置：编写 `/etc/meshtasticd/config.yaml` 指定引脚映射和硬件参数
4. 服务管理：创建 systemd 服务文件或 init 脚本，配置自动启动和权限

**关键文件**：设备树覆盖层（.dts）、硬件配置文件（config.yaml）、服务文件（meshtasticd.service）。

## 4. 关键技术挑战

### 引脚映射转换
Waveshare HAT 基于树莓派引脚设计，Orange Pi 3B 虽然物理兼容但 GPIO 编号完全不同。需要查阅 Orange Pi 3B 引脚图和 RK3566 数据手册，将物理引脚号转换为正确的 GPIO 编号。

### 设备树编写
需要编写 Device Tree Overlay 定义 SPI 设备和 GPIO 引脚，这需要了解 Rockchip 设备树语法和 SPI 子系统配置。可参考其他 LoRa HAT 的设备树实现。

### SPI 权限配置
meshtasticd 需要访问 `/dev/spidev0.0`，需要配置 udev 规则或以 root 权限运行。建议通过 udev 规则将 SPI 设备权限授予特定用户组。

## 5. 后续扩展

### Home Assistant 集成
meshtasticd 启用 TCP 服务器后，可使用 `meshtastic/home-assistant` 集成插件连接，实现在 Home Assistant 中管理 Meshtastic 网络、查看节点、发送消息和自动化。

### GNSS 功能配置
Waveshare HAT 的 L76K GNSS 模块通过 UART 接口连接，需要额外配置串口和 GNSS 驱动，meshtasticd 可读取位置信息用于节点定位。

## 6. 参考资料

### 官方仓库
- [meshtastic/firmware](https://github.com/meshtastic/firmware) - Meshtastic 固件主仓库，包含所有平台支持
- [meshtastic/framework-portduino](https://github.com/meshtastic/framework-portduino) - Portduino 框架（Arduino API for Linux）
- [platformio/platform-native](https://github.com/platformio/platform-native) - PlatformIO native 平台定义
- [meshtastic/openwrt](https://github.com/meshtastic/openwrt) - OpenWrt 包定义（重要参考）
- [meshtastic/home-assistant](https://github.com/meshtastic/home-assistant) - Home Assistant 集成插件

### 官方文档
- [Meshtastic on Linux-Native Devices](https://meshtastic.org/docs/hardware/devices/linux-native-hardware/) - Linux 原生设备支持说明
- [Linux Development Guide](https://meshtastic.org/docs/development/linux/) - Linux 开发指南
- [Meshtastic on OpenWrt](https://meshtastic.org/docs/hardware/devices/openwrt/) - OpenWrt 安装文档

### Buildroot 和 PlatformIO 文档
- [Buildroot Manual](https://buildroot.org/downloads/manual/manual.html) - Buildroot 官方手册
  - [Chapter 18: Adding new packages](https://buildroot.org/downloads/manual/manual.html#adding-packages) - 添加新包
  - [Chapter 19: Package-specific make targets](https://buildroot.org/downloads/manual/manual.html#package-make-targets) - 包构建命令
- [PlatformIO Documentation](https://docs.platformio.org/) - PlatformIO 官方文档
  - [Environment Variables](https://docs.platformio.org/en/latest/envvars.html) - 环境变量配置
  - [Native Platform](https://docs.platformio.org/en/latest/platforms/native.html) - Native 平台说明
- [OpenWrt Packages - meshtasticd](https://github.com/openwrt/packages/tree/master/net/meshtasticd) - OpenWrt 包实现（重要参考）

### 硬件资料
- [Waveshare SX1262 LoRaWAN/GNSS HAT Wiki](https://www.waveshare.com/wiki/SX1262_XXXM_LoRaWAN/GNSS_HAT) - 硬件接口和引脚定义
- [Orange Pi 3B Documentation](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-3B.html) - 主板规格和引脚图
- [Rockchip RK3566 Datasheet](https://rockchip.fr/RK3566%20datasheet) - SoC 技术文档

### 社区资源
- [Meshtastic Discourse](https://meshtastic.discourse.group/) - 官方论坛
- [OpenWrt Discussion #3](https://github.com/meshtastic/openwrt/discussions/3) - OpenWRT One 安装讨论
- [OpenWrt Discussion #4](https://github.com/meshtastic/openwrt/discussions/4) - 树莓派 + SPI LoRa 模块讨论

---

**文档版本**：v1.1
**创建日期**：2026-03-07
**最后更新**：2026-03-07
**更新内容**：
- 修正 platform-native 仓库链接（meshtastic → platformio）
- 补充 Buildroot 和 PlatformIO 官方文档
- 添加 OpenWrt packages 仓库链接
- 明确包名使用 `meshtastic`（与上游仓库名一致），生成二进制 `meshtasticd`
- 简化阶段二步骤描述（移除 host-platformio，实际使用系统 Python + pip）
