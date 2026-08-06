# 第 03 章：rk3528a_rock2a_defconfig 与 green_defconfig 对比

`rk3528a_rock2a_defconfig` 以 `green_defconfig` 为模板复制后修改。本章按功能分组列出所有改动行及原因。相同的行不再赘述。

---

## 板级路径类

| 配置项 | green | rock2a | 说明 |
|--------|-------|--------|------|
| `BR2_GLOBAL_PATCH_DIR` | `...patches ...board/nabucasa/green/patches` | `...patches ...board/rockchips/rk3528a_rock2a/patches` | 板级补丁目录，rock2a 有 14 个内核补丁 |
| `BR2_ROOTFS_POST_SCRIPT_ARGS` | `board/nabucasa/green ...haos-hook.sh` | `board/rockchips/rk3528a_rock2a ...haos-hook.sh` | 脚本参数中的板级目录路径 |
| `BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES` | `...green/kernel.config` | `...rock2a/kernel.config` | 板级内核配置片段 |
| `BR2_PACKAGE_HOST_UBOOT_TOOLS_BOOT_SCRIPT_SOURCE` | `...green/uboot-boot.ush` | `...rock2a/uboot-boot.ush` | A/B 启动脚本源文件 |
| `BR2_TARGET_UBOOT_CONFIG_FRAGMENT_FILES` | `...green/uboot.config` | `...rock2a/uboot.config` | U-Boot 额外配置片段 |

---

## 内核版本与 DTS

| 配置项 | green | rock2a | 说明 |
|--------|-------|--------|------|
| `BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE` | `"6.12.67"` | `"6.18.13"` | 6.18 是最新稳定版，RK3528 USB PHY 支持在 6.18 中更完整；6.12 缺少 `rk3528-usb2phy` 驱动 |
| `BR2_LINUX_KERNEL_INTREE_DTS_NAME` | `"rockchip/rk3566-ha-green"` | `"rockchip/rk3528-rock-2a"` | rk3528-rock-2a.dts 在 6.18 主线内核中已存在（6.12 没有），直接使用 in-tree DTS |

> 使用 `BR2_LINUX_KERNEL_INTREE_DTS_NAME` 而非 `BR2_LINUX_KERNEL_CUSTOM_DTS_PATH` 表明 DTS 来自主线内核，不需要外部 DTS 文件，这是移植的第一优先级选择。

---

## U-Boot

| 配置项 | green | rock2a | 说明 |
|--------|-------|--------|------|
| `BR2_TARGET_UBOOT_CUSTOM_VERSION_VALUE` | `"2025.01"` | `"2025.07"` | RK3528 的 `generic-rk3528` defconfig 在 2025.07 中已稳定，2025.01 没有经过充分测试 |
| `BR2_TARGET_UBOOT_BOARD_DEFCONFIG` | `"green"` | `"generic-rk3528"` | green 有专属 U-Boot defconfig（含 HA Green 特有 PMIC 支持），RK3528 通用 defconfig 单独维护 |

---

## Rockchip 二进制 Blobs（ATF + DDR TPL）

| 配置项 | green | rock2a | 说明 |
|--------|-------|--------|------|
| `BR2_PACKAGE_ROCKCHIP_BLOBS_VERSION` | `b4558da0...` | `74213af1...` | 不同版本的 rkbin 仓库 commit，rock2a 使用更新的版本以获取 RK3528 的 BL31 v1.20 |
| `BR2_PACKAGE_ROCKCHIP_BLOBS_ATF` | `bin/rk35/rk3568_bl31_v1.43.elf` | `bin/rk35/rk3528_bl31_v1.20.elf` | **SoC 不同，ATF 完全不同。** green 用 RK3568 的 BL31，rock2a 用 RK3528 专属 BL31 |
| `BR2_PACKAGE_ROCKCHIP_BLOBS_TPL` | `bin/rk35/rk3566_ddr_1056MHz_v1.18.bin` | `bin/rk35/rk3528_ddr_1056MHz_v1.11.bin` | **SoC 不同，DDR 初始化 TPL 完全不同。** 频率和版本均不同 |

这两个 blob 文件路径是移植时最核心的 SoC 特定参数，无法从 green 继承，必须查找 RK3528 对应版本。参考来源：已验证可用的 `rk3528_tvbox_x88pro13` 板级配置。

DDR 频率说明：rock2a 实测 LPDDR4 运行在 1056MHz（从 19:32 日志 TPL 输出可见 `change to: 1056MHz(final freq)`），与 `rk3528_ddr_1056MHz_v1.11.bin` 文件名一致。

---

## 监督器（Supervisor）和 OS Agent

| 配置项 | green | rock2a | 说明 |
|--------|-------|--------|------|
| `BR2_PACKAGE_HASSIO_MACHINE` | `"green"` | `"qemuarm-64"` | green 是官方产品有专属 Supervisor image；rock2a 用通用 aarch64 image |
| `BR2_PACKAGE_OS_AGENT_BOARD` | `"Green"` | `"Rock2A"` | os-agent 上报给 Supervisor 的板子名称，这个字符串会出现在 HA UI 的系统信息中 |

---

## WiFi / 蓝牙驱动包

green 使用通用的 `linux-firmware` 包（含多款 WiFi 芯片固件），rock2a 移除了所有通用 linux_firmware 包，改为使用 AIC8800 专属包：

**green 中有，rock2a 中删除：**
```
BR2_PACKAGE_LINUX_FIRMWARE=y
BR2_PACKAGE_LINUX_FIRMWARE_MEDIATEK_MT7921_BT=y
BR2_PACKAGE_LINUX_FIRMWARE_MEDIATEK_MT7922_BT=y
BR2_PACKAGE_LINUX_FIRMWARE_QUALCOMM_6174A_BT=y
# ... 共约 25 行 linux_firmware 选项
BR2_PACKAGE_RTL8812AU_AIRCRACK_NG=y
BR2_PACKAGE_RTL8821CU=y
BR2_PACKAGE_RTL88X2BU=y
```

**rock2a 中新增：**
```
BR2_PACKAGE_AIC8800=y
# BR2_PACKAGE_AIC8800_SDIO is not set
BR2_PACKAGE_AIC8800_USB=y
BR2_PACKAGE_AIC8800_FIRMWARE=y
# BR2_PACKAGE_AIC8800_BT is not set
```

`BR2_PACKAGE_AIC8800_USB=y` 是扩展 aic8800 包后新增的选项（仅存在于本仓库，不在上游），详见第 06 章。`BR2_PACKAGE_AIC8800_BT` 是 SDIO 模式下通过 UART 初始化蓝牙的选项，USB 模式不需要（蓝牙通过 USB HCI `aic_btusb` 模块自动初始化）。

---

## 其他包差异

| 配置项 | green | rock2a | 原因 |
|--------|-------|--------|------|
| `BR2_PACKAGE_V4L2LOOPBACK` | `y` | 未设置 | green 的 Coral AI 加速器（Gasket 驱动）相关，rock2a 无此硬件 |
| `BR2_PACKAGE_GASKET` | `y` | `# not set` | 同上，Google Coral TPU 驱动 |
| `BR2_PACKAGE_MTD` | `y` | 未设置 | green 有 SPI NOR Flash，rock2a 没有 |
| `BR2_PACKAGE_RPI_RF_MOD` | `y` | 未设置 | green 板上有 433MHz RF 模块，rock2a 无此硬件 |

---

## defconfig 中不变的部分

以下配置与 green 完全相同，代表 HAOS 所有 RK 系列板子的共同基线：

- 工具链：`BR2_aarch64=y`，`BR2_TOOLCHAIN_BUILDROOT_CXX=y`，LTO，SSP
- 缓存目录：`/cache/dl`，`/cache/cc`
- 基础系统：hostname=homeassistant，systemd，只读根文件系统
- rootfs overlay：`rootfs-overlay/`
- 内核基础配置：`kernel-arm64-rockchip.config` + 4 个通用片段（haos/docker/device-support/device-support-wireless）
- 大部分用户空间包：busybox、网络工具、Docker、RAUC、systemd 组件等
- 镜像格式：EROFS（LZ4HC level 12）
- U-Boot 打包格式：`u-boot-rockchip.bin`
- Host 工具：genimage、dosfstools、mtools 等
