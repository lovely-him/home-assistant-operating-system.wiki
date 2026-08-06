# 06 板级支持与固件包

## 概述

HAOS-CN 新增了 3 个官方 HAOS 不支持的板级目标，这是该仓库最具实质性的贡献。三块板均基于 Rockchip SoC，使用 Linux 6.12.63 内核。

| 板级 | SoC | 架构 | SUPERVISOR_MACHINE | 备注 |
|------|-----|------|-------------------|------|
| Sonoff iHost | RV1126 | armv7 (Cortex-A7) | `tinker` | 唯一 32 位板，借用 ASUS Tinkerboard |
| Panther X2 | RK3566 | aarch64 (Cortex-A55) | `green` | 借用 Home Assistant Green |
| OrangePi CM4 | RK3566 | aarch64 (Cortex-A55) | `qemuarm-64` | 使用官方通用 aarch64 类型 |

> **注意**：三块板均借用了已有的 `SUPERVISOR_MACHINE` 类型，未向 Home Assistant 上游注册独立机器类型。其中 `qemuarm-64` 是 Home Assistant supervised-installer 官方推荐的 aarch64 通用类型（"use this for any aarch64 machine"），HAOS 自身的 `generic-aarch64` 板级也使用此类型。因此 OrangePi CM4 的选择是合理的；而 Panther X2 借用 `green`（特定硬件）和 Sonoff iHost 借用 `tinker`（特定硬件）则存在一定风险，可能受到对应机器类型专属逻辑的影响。

## 6.1 Sonoff iHost (RV1126)

### defconfig 关键配置

```
# 架构
BR2_arm=y
BR2_cortex_a7=y
BR2_ARM_FPU_NEON_VFPV4=y

# 内核
BR2_LINUX_KERNEL_CUSTOM_VERSION=y
BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE="6.12.63"
BR2_LINUX_KERNEL_DEFCONFIG="rv1126"
BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES="... kernel-rockchip.config"

# 引导
BR2_TARGET_UBOOT_CUSTOM_VERSION_VALUE="2024.01"
BR2_TARGET_UBOOT_BOARD_DEFCONFIG="rv1126-sonoff-ihost"

# 文件系统
BR2_TARGET_ROOTFS_EROFS=y  # 使用 EROFS 而非 SquashFS

# 特殊包
BR2_PACKAGE_MATTER=y       # Matter/Thread 支持
BR2_PACKAGE_ALSA_UTILS=y   # 音频支持
```

### meta 文件

```
SUPERVISOR_MACHINE=tinker
SUPERVISOR_ARCH=armv7
```

借用 ASUS Tinker Board 的机器类型。RV1126 是 armv7 架构，HAOS 官方已无 armv7 板级支持。

### 内核配置

iHost 使用两层内核配置：
- `kernel.config`（5 行）：基础 fragment，启用 `CONFIG_ARCH_ROCKCHIP`、`CONFIG_CPU_V7`、`CONFIG_SMP`
- `kernel-rockchip.config`（367 行）：完整的 RV1126 SoC 配置

`kernel-rockchip.config` 关键内容：
- RV1126 SoC 支持：`CONFIG_ROCKCHIP_IODOMAIN`、`CONFIG_ROCKCHIP_SARADC`
- GPIO/Pinctrl：`CONFIG_PINCTRL_RK805`、`CONFIG_GPIO_ROCKCHIP`
- 存储：`CONFIG_MMC_DW`、`CONFIG_MMC_DW_ROCKCHIP`
- USB：`CONFIG_USB_DWC2`、`CONFIG_PHY_ROCKCHIP_INNO_USB2`
- 音频：`CONFIG_SND_SOC_ROCKCHIP`、`CONFIG_SND_SOC_ES8311`
- 网络：`CONFIG_STMMAC_ETH`、`CONFIG_DWMAC_ROCKCHIP`
- 安全：`CONFIG_CRYPTO_DEV_ROCKCHIP2`
- 显示：全部禁用（`# CONFIG_DRM is not set`）— iHost 无显示输出

### 补丁清单（12 个）

**Linux 补丁（4 个）**：
1. `0001-ARM-dts-rv1126-Add-Sonoff-iHost-device-tree.patch` — 设备树
2. `0002-ARM-dts-rv1126-Add-Sonoff-iHost-WiFi-Bluetooth.patch` — WiFi/BT
3. `0003-ARM-dts-rv1126-Add-Sonoff-iHost-audio-support.patch` — 音频
4. `0004-ARM-dts-rv1126-Add-Sonoff-iHost-Zigbee-module.patch` — Zigbee

**U-Boot 补丁（8 个）**：
1. `0001-board-rockchip-Add-Sonoff-iHost-board-support.patch`
2. `0002-configs-Add-rv1126-sonoff-ihost-defconfig.patch`
3. `0003-dts-Add-rv1126-sonoff-ihost-device-tree.patch`
4. `0004-rockchip-rv1126-Add-DDR-init-support.patch`
5. `0005-rockchip-rv1126-Add-TPL-SPL-support.patch`
6. `0006-rockchip-rv1126-Add-clock-driver.patch`
7. `0007-rockchip-rv1126-Add-pinctrl-driver.patch`
8. `0008-rockchip-rv1126-Add-MMC-driver.patch`

> 这是工作量最大的板级支持，需要从零添加 RV1126 的 U-Boot 支持。

### 特殊包：Matter

```makefile
# matter.mk
MATTER_INSTALL_TARGET_CMDS:
  $(INSTALL) -m 0755 tee-supplicant $(TARGET_DIR)/usr/sbin/
  $(INSTALL) -m 0755 matter_storage $(TARGET_DIR)/usr/bin/
```

提供 TEE（可信执行环境）supplicant 和 Matter 存储服务，用于 Thread/Matter 协议支持。二进制文件预编译存放在包目录中。

### 板级 rootfs-overlay

```
sonoff/ihost/rootfs-overlay/
├── usr/share/data/tee          # TEE 固件数据
├── usr/sbin/set-audio.sh       # 音频初始化脚本
├── etc/systemd/system/audio-setup.service  # 音频 systemd 服务
└── etc/udev/rules.d/99-ch34x.rules        # CH34x USB 串口规则
```

### hassos-hook.sh

```bash
hassos_pre_image() {
    # 标准 Rockchip 镜像生成前处理
}
hassos_post_image() {
    # 标准 Rockchip 镜像生成后处理
}
disk_size_fixup() {
    # iHost 特有：调整磁盘大小
}
data_size_fixup() {
    # iHost 特有：调整数据分区大小
}
```

iHost 是唯一有 `disk_size_fixup` 和 `data_size_fixup` 的板级，可能因为 RV1126 设备存储空间有限。

## 6.2 Panther X2 (RK3566)

### defconfig 关键配置

```
# 架构
BR2_aarch64=y
BR2_cortex_a55=y

# 内核
BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE="6.12.63"
BR2_LINUX_KERNEL_DEFCONFIG="rockchip64"

# 引导
BR2_TARGET_UBOOT_CUSTOM_VERSION_VALUE="2024.01"
BR2_TARGET_UBOOT_BOARD_DEFCONFIG="panther-x2-rk3566"

# 特殊包
BR2_PACKAGE_AP6236_FIRMWARE=y   # BCM43430 WiFi 固件
BR2_PACKAGE_GASKET=y            # Google Coral TPU
BR2_PACKAGE_RTL88X2BU=y         # Realtek USB WiFi
BR2_PACKAGE_ROCKCHIP_BLOBS=y    # Rockchip 二进制固件
```

### meta 文件

```
SUPERVISOR_MACHINE=green
SUPERVISOR_ARCH=aarch64
```

借用 Home Assistant Green 的机器类型。

### 内核配置

`kernel.config`（约 50 行 fragment）：
- RK3566 SoC 基础支持
- GPIO fan 控制：`CONFIG_SENSORS_GPIO_FAN=y`
- Rockchip 标准外设（MMC、USB、以太网、PCIe）

### 补丁（1 个）

**Linux**：
1. `0001-arm64-dts-rockchip-Add-Panther-X2-device-tree.patch`

无 U-Boot 补丁 — 说明 U-Boot 2024.01 已原生支持 Panther X2 或使用了通用 RK3566 配置。

### 固件包：AP6236

```makefile
# ap6236-firmware.mk
AP6236_FIRMWARE_VERSION = main
AP6236_FIRMWARE_SITE = https://github.com/ophub/firmware/trunk/brcm
AP6236_FIRMWARE_SITE_METHOD = svn
```

从 GitHub ophub/firmware 仓库下载 BCM43430 WiFi/BT 固件，安装到 `/lib/firmware/brcm/`。

## 6.3 OrangePi CM4 (RK3566)

### defconfig 关键配置

```
# 架构 — 与 Panther X2 相同
BR2_aarch64=y
BR2_cortex_a55=y

# 内核
BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE="6.12.63"
BR2_LINUX_KERNEL_DEFCONFIG="rockchip64"

# 引导
BR2_TARGET_UBOOT_CUSTOM_VERSION_VALUE="2024.01"
BR2_TARGET_UBOOT_BOARD_DEFCONFIG="orangepi-cm4-rk3566"

# 特殊包
BR2_PACKAGE_AP6256_FIRMWARE=y   # BCM43456 WiFi 固件（不同于 Panther 的 AP6236）
BR2_PACKAGE_GASKET=y
BR2_PACKAGE_RTL88X2BU=y
BR2_PACKAGE_ROCKCHIP_BLOBS=y
```

### meta 文件

```
SUPERVISOR_MACHINE=qemuarm-64
SUPERVISOR_ARCH=aarch64
```

使用 `qemuarm-64` — 这实际上是 Home Assistant 官方推荐的 aarch64 通用机器类型（supervised-installer 文档："use this for any aarch64 machine"），HAOS 自身的 `generic-aarch64` 板级也使用此类型。三块板中这是最合理的借用选择。

### 内核配置

与 Panther X2 几乎相同，唯一差异：
- 无 `CONFIG_SENSORS_GPIO_FAN`（OrangePi CM4 无风扇接口）

### 补丁（5 个）

**Linux（3 个）**：
1. `0001-arm64-dts-rockchip-Add-OrangePi-CM4-device-tree.patch`
2. `0002-arm64-dts-rockchip-Add-OrangePi-CM4-WiFi-BT.patch`
3. `0003-arm64-dts-rockchip-Add-OrangePi-CM4-USB3.patch`

**U-Boot（2 个）**：
1. `0001-board-rockchip-Add-OrangePi-CM4-board-support.patch`
2. `0002-configs-Add-orangepi-cm4-rk3566-defconfig.patch`

### 固件包：AP6256

```makefile
# ap6256-firmware.mk
AP6256_FIRMWARE_SITE = $(BR2_EXTERNAL_HASSOS_PATH)/package/ap6256-firmware/firmware
AP6256_FIRMWARE_SITE_METHOD = local
```

BCM43456 WiFi/BT 固件，本地存放（非远程下载）。安装到 `/lib/firmware/brcm/`。

## 6.4 三板对比总结

| 维度 | Sonoff iHost | Panther X2 | OrangePi CM4 |
|------|-------------|------------|---------------|
| SoC | RV1126 | RK3566 | RK3566 |
| 架构 | armv7 | aarch64 | aarch64 |
| 内核补丁 | 4 | 1 | 3 |
| U-Boot 补丁 | 8 | 0 | 2 |
| 总补丁数 | 12 | 1 | 5 |
| WiFi 固件 | 无（板载） | AP6236 (BCM43430) | AP6256 (BCM43456) |
| 特殊功能 | Matter/TEE, 音频, Zigbee | Coral TPU | Coral TPU |
| rootfs 类型 | EROFS | SquashFS | SquashFS |
| 借用机器类型 | tinker | green | qemuarm-64 |
| 移植难度 | 高 | 低 | 中 |

## 6.5 与 him fork 已有板级的关系

him fork 已新增 `orangepi3b` 板级支持（见最近提交 `1055ffbbb`）。OrangePi 3B 同样基于 RK3566，与 HAOS-CN 的 Panther X2 和 OrangePi CM4 共享：
- 相同的 SoC 平台和内核基础配置
- 类似的外设驱动需求（Rockchip MMC、USB、以太网）
- 可能复用的 WiFi 固件包（如 AP6256）

值得注意的是，him fork 的 orangepi3b 采用了更正规的方式：`SUPERVISOR_MACHINE=orangepi3b`，向 Supervisor 上游注册了独立机器类型，而非借用现有类型。这使得 Supervisor 能精确识别硬件，未来如有板级专属功能也能正确匹配。

HAOS-CN 的 RK3566 板级补丁和固件包可作为 him fork 扩展更多 RK3566 设备的参考。

## 6.6 HAOS-CN 与上游内核配置差异

HAOS-CN 的 `kernel/hassos.config`、`kernel/docker.config`、`kernel/device-support.config` 三个全局 fragment 与上游 HAOS 完全一致，无修改。所有内核定制均在板级 `kernel.config` 和 `kernel-rockchip.config` 中完成。
