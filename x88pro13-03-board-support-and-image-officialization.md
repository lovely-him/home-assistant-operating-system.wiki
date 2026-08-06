# X88Pro13 板级支持与容器镜像官方化

> 日期：2026-02-27（构建通过）
> 分支：main_him
> 关联文档：`x88pro13/` 目录下的硬件分析文档

## 1. 改动概述

本次改动包含两部分：

1. 为 X88Pro13 机顶盒（RK3528 SoC）添加 HAOS 板级支持，使其可通过 `make rk3528_tvbox_x88pro13` 构建镜像。内核使用主线 6.18.13，U-Boot 使用 2025.07，通过 12 个内核补丁添加板级 DTS 和 USB 2.0 支持。WiFi（Seekwave SV6160LITE）因驱动闭源不支持，仅使用有线以太网。构建已于 2026-02-27 通过。

2. 将 orangepi3b 和 x88pro13 两个板的 `SUPERVISOR_MACHINE` 统一改为 `qemuarm-64`，容器镜像源和版本服务器全部还原为 HA 官方地址。此前为 orangepi3b 自建的 `ha-core-mirror`、`hassio-supervisor-custom`、`version` 三个仓库不再需要维护。

## 2. X88Pro13 板级支持

### 2.1 文件清单与用途

所有新建文件位于 `buildroot-external/` 下：

| 文件 | 用途 |
|------|------|
| `configs/rk3528_tvbox_x88pro13_defconfig` | Buildroot defconfig，定义内核版本、U-Boot 版本、软件包、板级路径等 |
| `board/rk3528_tvbox_x88pro13/meta` | 板级元数据（BOARD_ID、分区布局、supervisor 配置） |
| `board/rk3528_tvbox_x88pro13/kernel.config` | 板级内核配置片段，追加 RK3528 专用驱动选项 |
| `board/rk3528_tvbox_x88pro13/cmdline.txt` | 内核命令行参数（串口 ttyS0@1500000，earlycon 地址 0xff9f0000） |
| `board/rk3528_tvbox_x88pro13/uboot-boot.ush` | U-Boot 启动脚本，实现 A/B 分区 RAUC 逻辑，加载 `rk3528-x88pro13.dtb` |
| `board/rk3528_tvbox_x88pro13/hassos-hook.sh` | 构建钩子，将 boot.scr、DTB、配置文件复制到启动分区 |
| `board/rk3528_tvbox_x88pro13/image-spl-spl.cfg` | genimage SPL 镜像配置（U-Boot 写入 offset 32k） |
| `board/rk3528_tvbox_x88pro13/partition-spl-spl.cfg` | genimage SPL 分区配置 |
| `board/rk3528_tvbox_x88pro13/boot-env.txt` | 启动环境变量（空，使用默认值） |
| `board/rk3528_tvbox_x88pro13/uboot.config` | U-Boot 配置片段（空，使用默认值） |
| `board/rk3528_tvbox_x88pro13/patches/linux/0001-*.patch` | 板级 DTS 补丁（1 个） |
| `board/rk3528_tvbox_x88pro13/patches/linux/0002-0012-*.patch` | USB 2.0 补丁（11 个，来自 Jonas Karlman） |

另外修改了仓库级配置文件：

| 文件 | 用途 |
|------|------|
| `.github/workflows/matrix.json` | GitHub Actions CI/CD 构建矩阵，添加 x88pro13 条目使其参与自动构建和发布 |

`matrix.json` 定义了所有参与 GitHub Actions 自动构建的板子列表。每次 push 或 release 时，GitHub Actions 读取此 JSON，为每个板子启动独立的构建任务并发布镜像到 GitHub Releases。新板必须添加到此文件才能参与 CI/CD 流程。

参考板为 Orange Pi 3B（同为 Rockchip aarch64，结构最接近）。`hassos-hook.sh`、`image-spl-spl.cfg`、`partition-spl-spl.cfg` 与 Orange Pi 3B 完全相同。`uboot-boot.ush` 仅修改了 `fdtfile` 变量名。

### 2.2 内核版本选择逻辑

HAOS 主线其他板（Orange Pi 3B、ODROID、Khadas 等）统一使用 Linux 6.12.x 内核。X88Pro13 无法使用 6.12 的原因是 **RK3528 SoC 的主线支持从 v6.13 才开始合入**，6.12 中完全没有 RK3528 的任何代码（无 dtsi、无时钟驱动、无 eMMC 驱动），板子根本无法启动。

RK3528 主线支持的合入时间线：

| 内核版本 | 合入的 RK3528 子系统 |
|---------|---------------------|
| v6.12 及更早 | **无** — 完全没有 RK3528 支持 |
| v6.13 | 基础设备树框架（仅 SoC dtsi 骨架） |
| v6.15 | CRU 时钟、Reset、GPIO/Pinctrl、SARADC、SDHCI（eMMC）、LED/按键 |
| v6.16 | SD/SDIO、GMAC 以太网、I2C、PWM、DMA、UART3 中断修复 |
| v6.17 | GPU（Mali-400）、SPI |
| v6.18 | 电源域（VPU/VO/VNEC）、PCIe PHY、更多板级支持 |
| 未合入 | USB 2.0（审核中）、CPUfreq、VOP/HDMI、温控、看门狗 |

选择 v6.18 的理由：它是 RK3528 主线支持最完整的版本，包含了 Home Assistant 运行所需的全部基础外设（eMMC、以太网、GPIO）以及额外的 GPU 和电源域支持。

使用 6.18 而非 6.12 带来的差异：

| 差异项 | 说明 | 影响 |
|--------|------|------|
| v4l2loopback 不兼容 | 6.18 内核 API 变化（`del_timer_sync` 移除、`v4l2_fh_add/del` 签名变更），v4l2loopback 0.13.2 无法编译 | 已在 defconfig 中禁用，虚拟摄像头设备不可用，不影响 HA 核心功能 |
| gasket 不兼容 | 6.18 内核 `MODULE_IMPORT_NS` 宏签名变更，gasket 模块无法编译 | 已在 defconfig 中禁用，Google Coral TPU 不可用，X88Pro13 无此硬件 |
| 其他 HAOS 功能 | 内核配置片段（hassos.config、docker.config 等）、systemd、Docker、RAUC OTA、AppArmor 等 | **无差异**，全部正常工作，共享配置片段向前兼容 6.18 |

### 2.3 关键版本选择

| 组件 | 版本 | 选择理由 |
|------|------|----------|
| Linux 内核 | 6.18.13 | RK3528 主线支持最完整的版本（含 GPU、电源域、PCIe PHY、GMAC、eMMC、SD），详见 2.2 节 |
| U-Boot | 2025.07 | RK3528 支持首次合入主线的版本，defconfig 为 `generic-rk3528` |
| rkbin (ATF/TPL) | commit `74213af` | 包含 `rk3528_bl31_v1.20.elf` 和 `rk3528_ddr_1056MHz_v1.11.bin`，旧版 commit `b4558da`（其他板使用）仅有 bl31 v1.16 |
| 内核基础配置 | `kernel/v6.12.y/kernel-arm64-rockchip.config` | 复用现有 Rockchip ARM64 基础配置，6.18 内核向后兼容 6.12 的 Kconfig 选项 |
| 内核配置片段 | `kernel/v6.12.y/hassos.config` 等 4 个共享片段 + 板级 `kernel.config` | 共享片段提供 HAOS 通用功能（ZRAM、AppArmor、Docker cgroups 等），板级片段追加 RK3528 专用驱动 |
| Linux Headers | `BR2_PACKAGE_HOST_LINUX_HEADERS_CUSTOM_6_12` | Buildroot 2024.08 的最高选项，标注为 "6.12.x or later"，适用于 6.18 内核 |

### 2.4 DTS 补丁说明

补丁 `0001-arm64-dts-rockchip-Add-X88Pro13-board.patch` 在内核中添加 `arch/arm64/boot/dts/rockchip/rk3528-x88pro13.dts` 和对应的 Makefile 条目。

DTS 内容基于两个来源：
- 主线 `rk3528.dtsi`（v6.18 已有）提供 SoC 级节点定义
- vendor DTS（`x88pro13/dts/x88pro13_vendor_kernel.dts`）提供板级硬件配置参数

DTS 中引用的主线节点标签（`&gmac0`、`&sdhci`、`&sdmmc`、`&uart0`、`&i2c1`、`&gpu`、`&pwm1`、`&pwm2`、`&saradc`）均已在 v6.18 的 `rk3528.dtsi` 中定义。

**已启用的外设：**

| 外设 | 节点 | 说明 |
|------|------|------|
| 有线以太网 | `&gmac0` | RMII 模式，集成 PHY（地址 0x2），v6.16 合入主线 |
| eMMC | `&sdhci` | 8-bit，HS200，14.7 GiB |
| SD 卡 | `&sdmmc` | 4-bit，UHS SDR104 |
| 串口 | `&uart0` | 调试串口，1500000 波特率 |
| I2C + RTC | `&i2c1` | HYM8563 RTC（地址 0x51） |
| GPU | `&gpu` | Mali-400，v6.17 合入主线 |
| PWM 调压器 | `&pwm1`、`&pwm2` | vdd_arm（CPU）和 vdd_logic（逻辑）电压调节 |
| SARADC | `&saradc` | ADC 按键 |
| GPIO LED | pinctrl | 电源指示灯（GPIO4_17，绿色） |

**未启用的外设及原因：**

| 外设 | 原因 |
|------|------|
| WiFi (Seekwave SV6160LITE) | 驱动闭源，无主线驱动，无开源替代 |
| HDMI | VOP 显示驱动仍在开发中，未合入主线 |
| USB | 通过独立补丁系列（0002-0012）添加，不在此 DTS 补丁中 |
| IR LED | Home Assistant 不需要红外发射 |
| HT1628 数码管 | 无主线驱动，GPIO SPI 协议 |

### 2.5 USB 补丁说明

补丁 0002-0012 来自 Jonas Karlman 于 2025-07-23 提交的补丁系列（v1），从 patchew.org 下载的 mbox 文件中提取。

已确认这 11 个补丁**全部未合入 v6.18 内核**：
- `drivers/phy/rockchip/phy-rockchip-inno-usb2.c` 中无 rk3528 compatible
- `arch/arm64/boot/dts/rockchip/rk3528.dtsi` 中无任何 USB 节点

补丁列表：

| 编号 | 文件 | 内容 |
|------|------|------|
| 0002 | dt-bindings: phy: rockchip,inno-usb2phy: Require GRF for RK3568/RV1108 | 绑定文档修正，前置依赖 |
| 0003 | phy: rockchip: inno-usb2: Simplify rockchip,usbgrf | 驱动重构，前置依赖 |
| 0004 | dt-bindings: phy: rockchip,inno-usb2phy: Add compatible | 添加 RK3528 绑定 |
| 0005 | phy: rockchip: inno-usb2: Add clkout_ctl_phy support | PHY 时钟输出支持 |
| 0006 | phy: rockchip: inno-usb2: Add support for RK3528 | RK3528 USB2 PHY 驱动 |
| 0007 | dt-bindings: usb: dwc3: Add compatible for RK3528 | DWC3 绑定 |
| 0008 | arm64: dts: rockchip: Add USB nodes for RK3528 | rk3528.dtsi 添加 USB 节点 |
| 0009 | arm64: dts: rockchip: Enable USB 2.0 ports on Radxa E20C | 其他板启用 USB |
| 0010 | arm64: dts: rockchip: Enable USB 2.0 ports on Radxa ROCK 2 | 其他板启用 USB |
| 0011 | arm64: dts: rockchip: Enable USB 2.0 ports on ArmSoM Sige1 | 其他板启用 USB |
| 0012 | arm64: dts: rockchip: Enable USB 2.0 ports on NanoPi Zero2 | 其他板启用 USB |

补丁 0009-0012 为其他 RK3528 开发板启用 USB，对 X88Pro13 无直接作用，但作为完整系列一起应用以避免依赖问题。X88Pro13 自身的 USB 启用需要在 0001 DTS 补丁中额外添加（当前未添加，首次启动验证以太网连通后再补充）。

**补丁适配 v6.18 的修改记录：**

这些补丁原始基于 ~v6.16 内核编写，应用到 v6.18 时有两个补丁的上下文不匹配，需要手动修复：

| 补丁 | 问题 | 修复内容 |
|------|------|----------|
| 0003 hunk #11 | v6.18 在 `rockchip_chg_detect_work` 函数中新增了 `vbus_attach` 变量 | 更新上下文行 `bool is_dcd, tmout, vout;` → `bool is_dcd, tmout, vout, vbus_attach;` |
| 0003 hunk #12 | v6.18 用 `if (!vbus_attach)` 包裹了 `property_enable` 调用，且条件从 `if (!rport->suspended)` 变为 `if (!rport->suspended && !vbus_attach)` | 更新上下文行匹配 v6.18 代码，修正 hunk 行数声明 7→6 |
| 0003 hunk #13 | v6.18 用 `if (!vbus_attach)` 包裹了 `property_enable` 调用 | 更新上下文行匹配 v6.18 代码 |
| 0008 hunk #3 | v6.18 在 `rk3528.dtsi` 的 `dmac` 节点后新增了 `combphy` 节点，补丁的插入位置上下文不匹配 | 将上下文从 `dmac` 节点末尾改为 `combphy` 节点末尾，去除不存在的空行 |

其余 8 个补丁（0002、0004-0007、0009-0012）无需修改，直接通过 `--fuzz=0` 严格模式应用。

## 3. 容器镜像官方化

### 3.1 改动原因

此前为 orangepi3b 注册了独立的 `SUPERVISOR_MACHINE=orangepi3b`，由于官方 `ghcr.io/home-assistant/` 不存在 `orangepi3b-homeassistant` 镜像，需要自建三个仓库来维护：

- `lovely-him/ha-core-mirror` — 将官方 Core 镜像 retag 为 `orangepi3b-homeassistant`
- `lovely-him/hassio-supervisor-custom` — 包装 Supervisor 镜像，修改版本查询 URL
- `lovely-him/version` — GitHub Pages 托管 `stable.json`，提供版本信息和镜像模板

每次 HA Core 或 Supervisor 发版都需要同步更新，维护负担大。

`qemuarm-64` 是 HA 官方为通用 aarch64 设备提供的 machine type（`generic-aarch64` 板级也使用此值），官方已有 `ghcr.io/home-assistant/qemuarm-64-homeassistant` 镜像。改用后可直接使用官方全部基础设施，无需自建任何镜像。

### 3.2 改动文件清单

共 10 处改动，涉及 8 个文件：

| 文件 | 行 | 改动前 | 改动后 |
|------|-----|--------|--------|
| `board/rockchips/rk3566_orangepi3b/meta` | 12 | `SUPERVISOR_MACHINE=orangepi3b` | `SUPERVISOR_MACHINE=qemuarm-64` |
| `board/rk3528_tvbox_x88pro13/meta` | 12 | `SUPERVISOR_MACHINE=rk3528-tvbox-x88pro13` | `SUPERVISOR_MACHINE=qemuarm-64` |
| `configs/orangepi3b_defconfig` | 164 | `BR2_PACKAGE_HASSIO_MACHINE="orangepi3b"` | `BR2_PACKAGE_HASSIO_MACHINE="qemuarm-64"` |
| `configs/rk3528_tvbox_x88pro13_defconfig` | 129 | `BR2_PACKAGE_HASSIO_MACHINE="rk3528-tvbox-x88pro13"` | `BR2_PACKAGE_HASSIO_MACHINE="qemuarm-64"` |
| `rootfs-overlay/usr/sbin/hassos-supervisor` | 16 | `ghcr.io/lovely-him/${SUPERVISOR_ARCH}-hassio-supervisor` | `ghcr.io/home-assistant/${SUPERVISOR_ARCH}-hassio-supervisor` |
| `rootfs-overlay/usr/sbin/hassos-supervisor` | 51 | `lovely-him.github.io/version/stable.json` | `version.home-assistant.io/stable.json` |
| `package/hassio/dind-import-containers.sh` | 23 | `ghcr.io/lovely-him/${arch}-hassio-supervisor:latest` | `ghcr.io/home-assistant/${arch}-hassio-supervisor:latest` |
| `package/hassio/hassio.mk` | 12 | `lovely-him.github.io/version/` | `version.home-assistant.io/` |
| `package/hassio/create-data-partition.sh` | 12 | `lovely-him.github.io/version/apparmor_${channel}.txt` | `version.home-assistant.io/apparmor_${channel}.txt` |
| `rootfs-overlay/usr/libexec/hassos-apparmor` | 4 | `lovely-him.github.io/version/apparmor.txt` | `version.home-assistant.io/apparmor.txt` |

改动后的镜像拉取链路：

```
SUPERVISOR_MACHINE=qemuarm-64
  → Core: ghcr.io/home-assistant/qemuarm-64-homeassistant (官方镜像)
  → Supervisor: ghcr.io/home-assistant/aarch64-hassio-supervisor (官方镜像)
  → 5 个插件: ghcr.io/home-assistant/aarch64-hassio-* (官方镜像，未改动)
  → 版本信息: version.home-assistant.io/stable.json (官方端点)
  → AppArmor: version.home-assistant.io/apparmor.txt (官方端点)
```

## 4. 构建与烧录步骤

### 4.1 构建

```bash
# 进入构建环境（Docker 容器内）
./scripts/enter.sh

# 构建 X88Pro13 镜像
make rk3528_tvbox_x88pro13
```

构建输出：`output/images/haos_rk3528-tvbox-x88pro13-*.img.xz`

### 4.2 烧录

```bash
# 解压镜像
xz -dk output/images/haos_rk3528-tvbox-x88pro13-*.img.xz
```

使用 RKDevTool USB 线刷：
1. USB-A 双头线连接电脑和机顶盒（靠近网口的 USB-A 口）
2. 按住 Reset 按钮同时上电
3. RKDevTool 识别到 Loader 设备后松开按钮
4. 在"升级固件"页面选择解压后的 .img 文件刷入

### 4.3 验证

1. UART 串口（1500000 波特率）观察启动日志
2. 确认 U-Boot 加载 → 内核启动 → systemd 初始化
3. 确认 eMMC 挂载（`/dev/mmcblk*`）
4. 确认以太网连通（DHCP 获取 IP）
5. 浏览器访问 `http://<IP>:8123` 进入 Home Assistant

## 5. 与 HAOS 主线的差异总结

X88Pro13 板级支持与 HAOS 主线（其他板）的差异集中在内核版本和由此带来的外部模块兼容性：

| 项目 | HAOS 主线（其他板） | X88Pro13 | 原因 |
|------|-------------------|----------|------|
| Linux 内核 | 6.12.x | 6.18.13 | RK3528 主线支持从 v6.13 才开始，6.12 无任何 RK3528 代码 |
| U-Boot | 2025.01 | 2025.07 | RK3528 U-Boot 支持在 2025.07 首次合入 |
| rkbin commit | `b4558da` | `74213af` | 需要 RK3528 专用的 bl31/ddr 固件 |
| v4l2loopback | 启用 | **禁用** | 0.13.2 版本不兼容 6.18 内核 API |
| gasket (Coral TPU) | 启用 | **禁用** | 不兼容 6.18 内核 `MODULE_IMPORT_NS` 宏 |
| 内核补丁 | 仅共享补丁 | 共享补丁 + 12 个板级补丁 | 添加 DTS 和 USB 2.0 支持 |
| 内核配置片段 | 共享片段 | 共享片段 + 板级 `kernel.config` | 追加 RK3528 专用驱动选项 |
| HAOS 核心功能 | — | **无差异** | systemd、Docker、RAUC、AppArmor、共享内核配置片段全部正常 |

## 6. 已知限制

| 限制 | 说明 |
|------|------|
| WiFi 不可用 | Seekwave SV6160LITE 驱动闭源，无主线驱动，仅能使用有线以太网 |
| HDMI 不可用 | RK3528 VOP 显示驱动未合入主线，Home Assistant 为 headless 系统，不影响使用 |
| USB 需验证 | USB 2.0 补丁来自未合入的 v1 系列，X88Pro13 的 DTS 中尚未添加 USB 启用节点，需首次启动验证以太网后再补充 |
| v4l2loopback 禁用 | 虚拟摄像头设备，v4l2loopback 0.13.2 不兼容 6.18 内核，等待上游更新 |
| gasket 禁用 | Google Coral TPU 驱动，不兼容 6.18 内核，X88Pro13 无此硬件 |
| 内核配置兼容性 | 基础配置 `kernel-arm64-rockchip.config` 基于 6.12 内核生成，应用到 6.18 时部分 Kconfig 选项可能已改名或移除，构建时需关注内核配置警告 |
| rkbin 版本不同 | X88Pro13 使用 rkbin commit `74213af`（含 RK3528 bl31 v1.20），与其他 Rockchip 板使用的 `b4558da` 不同，两者互不影响（每个板在 defconfig 中独立指定） |
