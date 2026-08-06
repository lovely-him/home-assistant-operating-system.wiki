# DFAMTB156 移植总览

> 更新时间：2026-03-24
> 目标：整理 DFAMTB156 板级移植的已确认事实，作为后续定位启动问题和补齐功能的统一基线。

## 1. 文档范围

本文档只覆盖以下内容：

- 原机硬件与存储布局事实。
- 当前 HAOS 板级实现已经落地到源码中的内容。
- 当前镜像在真实设备上的启动实测结果。
- 与既有移植经验之间已经确认的复用关系和差异项。

本文档不覆盖以下内容：

- 启动失败原因推断。
- 尚未验证的修复方案。
- 通用 Buildroot 或 HAOS 基础知识的重复讲解。

相关通用背景可直接参考：

- [orangepi3b-05-haos-add-new-board](orangepi3b-05-haos-add-new-board)
- [x88pro13-03-board-support-and-image-officialization](x88pro13-03-board-support-and-image-officialization)
- [meshtastic-02-buildroot-package-development](meshtastic-02-buildroot-package-development)

## 2. 原机设备事实

以下信息来自原机备份记录和原厂运行状态采集，描述的是 DFAMTB156 在 Android 11 出厂系统下的客观状态。

### 2.1 基础硬件信息

| 项目 | 已确认事实 |
|------|-------------|
| 产品型号 | DFAMTB156 |
| SoC | RK3566 |
| 固件版本 | Daely_RK3566102825_V10 |
| Android 版本 | 11 |
| 原厂内核 | Linux 4.19.232 |
| 设备树 compatible | `rockchip,rk3566-rk817-tablet`, `rockchip,rk3566` |
| 设备树 model | `Rockchip RK3566 RK817 TABLET LP4X Board` |
| PMIC | RK817 |
| 降压器 | TCS4525 |
| eMMC 容量 | 29.1 GiB |
| eMMC 块设备 | `/dev/block/mmcblk2` |

### 2.2 原机分区布局

原机使用 GPT 分区表，分区总数为 15，并使用 Android 11 的 dynamic super 机制。

| 分区 | 作用 | 事实 |
|------|------|------|
| uboot | 引导程序 | 独立分区 |
| trust | ARM Trusted Firmware | 独立分区 |
| boot | Android boot 镜像 | 独立分区 |
| recovery | 恢复环境 | 独立分区 |
| super | 动态分区容器 | 包含 system/vendor/odm |
| userdata | 用户数据 | 约 25.8 GiB |

这意味着原机量产镜像的启动布局，与 HAOS 的 hybrid + A/B 布局不是同一个模型，后续所有启动链对照都必须以此为前提。

### 2.3 原机设备树验证结论

备份记录中已对原始 DTB 与设备运行时的 `/proc/device-tree/` 做过逐项核对，至少以下节点信息一致：

- compatible
- model
- GPU
- HDMI
- DSI
- eMMC 控制器
- USB2 PHY
- PMIC 与 TCS4525

这部分结论说明原机提取出来的设备树数据可作为本次移植比对基线使用。

## 3. HAOS 目标实现

本节只描述当前已经进入仓库源码的实现，不把“已经配置”误写成“已经验证”。

### 3.1 板级元数据

板级元数据定义在 `buildroot-external/board/rk3566_dfamtb156/meta`，当前已确认内容如下：

| 项目 | 当前值 |
|------|--------|
| BOARD_ID | `rk3566_dfamtb156` |
| BOARD_NAME | `DFAMTB156 (RK3566)` |
| BOOTLOADER | `uboot` |
| KERNEL_FILE | `Image` |
| PARTITION_TABLE_TYPE | `hybrid` |
| BOOT_SIZE | `16M` |
| BOOT_SPL | `true` |
| BOOT_SPL_SIZE | `16M` |
| BOOT_ENV_SIZE | `0x8000` |
| DISK_SIZE | `3G` |
| SUPERVISOR_MACHINE | `qemuarm-64` |
| SUPERVISOR_ARCH | `aarch64` |

这里定义的是 HAOS 目标镜像的启动与分区模型，不是原机 Android 的量产布局。

### 3.2 Buildroot 与内核入口

主 defconfig 位于 `buildroot-external/configs/rk3566_dfamtb156_defconfig`，当前已确认的关键入口如下：

| 项目 | 当前值或实现 |
|------|---------------|
| 内核版本 | `6.12.67` |
| 内核基配置 | `kernel/v6.12.y/kernel-arm64-rockchip.config` |
| 额外内核片段 | `hassos.config`、`docker.config`、`device-support.config`、`device-support-wireless.config`、`board/rk3566_dfamtb156/kernel.config` |
| DTS 来源 | `BR2_LINUX_KERNEL_CUSTOM_DTS_PATH` 指向 `board/rk3566_dfamtb156/rk3566-dfamtb156.dts` |
| U-Boot 版本 | `2025.01` |
| U-Boot defconfig | `orangepi-3b-rk3566` |
| Boot script 来源 | `board/rk3566_dfamtb156/uboot-boot.ush` |
| Rockchip BL31 | `rk3568_bl31_v1.43.elf` |
| Rockchip TPL | `rk3566_ddr_1056MHz_v1.18.bin` |

### 3.3 串口与设备树

当前串口输出和设备树入口已经被显式定义：

| 项目 | 当前实现 |
|------|-----------|
| 控制台串口 | `ttyS2,1500000n8` |
| earlycon | `uart8250,mmio32,0xfe660000` |
| DTS model | `DFAMTB156 RK3566 Tablet` |
| DTS compatible | `dfamtb156,rk3566-tablet`, `rockchip,rk3566` |
| chosen/stdout-path | `serial2:1500000n8` |

当前自定义 DTS 明确包含了以下基础对象：

- RK3566 基础 dtsi 引入。
- 内存节点。
- 固定电源节点。
- I2C0 上的 TCS4525 与 RK817。
- CPU 供电关联。

旧笔记中写到“设备树仅保留 CPU、内存、eMMC、USB、UART、PMIC 等基础支持”，这一点与当前 DTS 的裁剪方向一致，但文档中以仓库中的 DTS 文件为准。

### 3.4 启动脚本与 A/B 根分区

`buildroot-external/board/rk3566_dfamtb156/uboot-boot.ush` 已经定义了 HAOS 的启动脚本逻辑，当前已确认事实如下：

| 项目 | 当前实现 |
|------|-----------|
| bootstate 载入方式 | 从分区 6 读取环境块到内存，再 `env import` |
| A/B 启动顺序 | `BOOT_ORDER` 默认 `A B` |
| slot A 根分区 | `root=PARTUUID=8d3d53e3-6d49-4c38-8349-aff6859e82fd ro` |
| slot B 根分区 | `root=PARTUUID=a3ec664e-32ce-4665-95ea-7ae90ce9aa20 ro` |
| boot 分区查找 | 通过 `part number ... hassos-boot` 查找 |
| 内核文件名 | `Image` |
| dtb 文件名 | `rk3566-dfamtb156.dtb` |

这说明当前镜像的启动目标已经是标准 HAOS A/B 流程，而不是 Android 原机的 boot/recovery/super 逻辑。

### 3.5 额外内核片段与软件包状态

`buildroot-external/board/rk3566_dfamtb156/kernel.config` 当前额外启用了或调整了以下配置：

- CPU governor 默认值切到 `performance`。
- 启用 `CONFIG_THERMAL_GOV_BANG_BANG`。
- 启用 GPIO 键盘支持。
- 启用 `CONFIG_MMC_SDHCI_OF_DWCMSHC`。
- 关闭 `CONFIG_DW_WATCHDOG`。

defconfig 中还已经启用了以下与无线或外设相关的包项：

- `BR2_PACKAGE_AIC8800`
- `BR2_PACKAGE_AIC8800_SDIO`
- `BR2_PACKAGE_AIC8800_FIRMWARE`
- `BR2_PACKAGE_RTL8812AU_AIRCRACK_NG`
- `BR2_PACKAGE_RTL8821CU`
- `BR2_PACKAGE_RTL88X2BU`
- `BR2_PACKAGE_LINUX_FIRMWARE`

这些条目只能说明软件包选择已经写入 defconfig，不能直接说明对应硬件在设备上已经完成验证。

## 4. 与既有移植经验的关系

本节只记录 dfamtb156 已经确认的复用关系和差异项，不重复讲通用流程。

### 4.1 与 orangepi3b 的复用点

| 项目 | 已确认事实 |
|------|-------------|
| SoC 族系 | 同属 RK3566 系列 |
| 内核主线版本 | 当前同为 `6.12.67` |
| 串口路径 | 当前都使用 UART2 作为早期输出入口 |
| U-Boot defconfig | dfamtb156 当前直接继承 `orangepi-3b-rk3566` |

### 4.2 与 orangepi3b 的差异点

| 项目 | 已确认事实 |
|------|-------------|
| 板级目录组织 | dfamtb156 直接放在 `board/rk3566_dfamtb156/`，未使用厂商子目录 |
| DTS 来源 | dfamtb156 当前使用自定义 DTS 文件，而不是直接引用主线 intree DTS 名称 |
| Supervisor machine | 当前配置为 `qemuarm-64`，不是独立 machine 标识 |

### 4.3 与 x88pro13 的差异点

| 项目 | 已确认事实 |
|------|-------------|
| SoC | x88pro13 为 RK3528，dfamtb156 为 RK3566 |
| 板级支持方式 | x88pro13 主要依赖补丁堆叠，dfamtb156 当前主要依赖自定义板级目录与自定义 DTS |
| 内核版本 | x88pro13 当前文档围绕 6.18，dfamtb156 当前实现为 6.12.67 |

### 4.4 与 meshtastic 文档的关系

meshtastic 文档中的 Buildroot 包开发方法仍可作为后续补包参考，但本目录不再重复其模板与命令说明。

## 5. 当前启动实测结果

当前实测基于 [log/2026-03-24 11:25:01.log](log/2026-03-24%2011:25:01.log)。本节只记录日志中已经出现的阶段性事实。

### 5.1 启动链阶段

| 阶段 | 日志事实 | 当前结论 |
|------|----------|----------|
| DDR 初始化 | DDR 训练完成，最终频率为 `1056MHz` | 已通过 |
| U-Boot SPL | 从 MMC 启动，配置和镜像 hash 校验均为 `OK` | 已通过 |
| BL31 / ATF | 进入 BL31，出现 OPTEE 未提供告警，但继续执行 | 已通过到 EL3 退出 |
| U-Boot 主程序 | 检测到 `DRAM: 4 GiB`，可读取内核和 dtb，执行 `Starting kernel` | 已通过 |
| Linux 内核早期启动 | 内核版本、machine model、earlycon、SMP bring-up 等信息均已输出 | 已进入内核 |
| Linux 驱动初始化 | 可见 GPIO、DMA、串口、zram、USB host 等初始化日志 | 已进入驱动初始化阶段 |

### 5.2 日志中的板型与设备树身份

同一次启动日志中可以同时看到两个事实：

- U-Boot 阶段打印的 `Model` 为 `Xunlong Orange Pi 3B v1.1`。
- Linux 内核阶段打印的 `Machine model` 为 `DFAMTB156 RK3566 Tablet`。

这与当前源码实现一致：U-Boot defconfig 继承了 orangepi3b，而 Linux 侧使用的是 dfamtb156 自定义 DTS。

### 5.3 日志中已出现的关键告警或异常现象

以下内容已经出现在日志中，是否影响最终启动需要后续单独验证；本节只保留原始现象。

| 日志现象 | 当前事实 |
|----------|----------|
| `WARNING: No OPTEE provided by BL2 boot loader` | BL31 继续执行，随后进入 U-Boot |
| `ERROR:   Error initializing runtime service opteed_fast` | 未阻止后续 U-Boot 和 Linux 启动日志出现 |
| `regulator@40: read error for register: 0x3!` | U-Boot 随后继续完成设备枚举与启动 |
| `Card did not respond to voltage select! : -110` | 发生在扫描 `mmc@fe2b0000.bootdev` 时，后续从 `mmc@fe310000.bootdev` 继续启动 |
| `## Error: bad CRC, import failed` | 随后继续读取 dtb、kernel 并进入 `Starting kernel` |

### 5.4 当前观测边界

当前日志的最后一条可见记录为：

`[    0.479437] ohci-platform fd8c0000.usb: new USB bus registered, assigned bus number 4`

在该日志文件中，未看到以下阶段的输出：

- 根文件系统挂载成功。
- systemd 用户空间启动。
- RAUC slot 切换结果。
- Home Assistant 相关服务启动。

因此，当前文档能确认的观测边界仅到 Linux 内核早期驱动初始化阶段。

## 6. 当前状态矩阵

下表用来区分“已经进入源码配置”和“已经在设备上验证”的边界。

| 项目 | 已配置 | 已验证 | 证据 |
|------|--------|--------|------|
| 板级目录与 defconfig | 是 | 是 | 源码存在且镜像已构建启动 |
| 串口 earlycon 输出 | 是 | 是 | `cmdline.txt` 与启动日志 |
| 自定义 dfamtb156 DTS 被加载 | 是 | 是 | U-Boot 读取 `rk3566-dfamtb156.dtb`，内核打印 dfamtb156 model |
| DDR 初始化 | 是 | 是 | 启动日志 |
| SPL 校验与加载 | 是 | 是 | 启动日志 |
| U-Boot 主程序启动 | 是 | 是 | 启动日志 |
| A/B 启动脚本逻辑 | 是 | 部分 | U-Boot 脚本已执行并打印 `Trying to boot slot A` |
| slot A 根分区可用 | 是 | 否 | 日志未出现根文件系统挂载成功 |
| slot B 根分区可用 | 是 | 否 | 当前日志未覆盖 |
| Supervisor machine 配置 | 是 | 否 | 仅见源码配置 |
| AIC8800 相关包选择 | 是 | 否 | 仅见 defconfig 条目 |
| 其他无线驱动包选择 | 是 | 否 | 仅见 defconfig 条目 |
| WiFi/BT 功能 | 未知 | 否 | 当前日志未覆盖 |
| 以太网功能 | 未知 | 否 | 当前日志未见链路或驱动完成日志 |
| 显示输出 | 未知 | 否 | 当前日志未覆盖用户空间或 DRM 完整启动信息 |

## 7. 后续文档维护原则

后续如果继续更新本文件，应遵守以下顺序：

1. 先补充可回溯到源码或日志的新事实。
2. 再更新状态矩阵中的“已验证”列。
3. 需要记录排障推理时，另开调试文档，不在本文件中混入假设。

这样可以保证本文件始终保持为“事实总览”，而不是“调试过程混合体”。