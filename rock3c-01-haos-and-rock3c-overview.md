# 第01章：HAOS 架构与 Rock3C 硬件概述

> **前置阅读**：无  
> **下一章**：[02_buildroot_br2_external.md](rock3c-02-buildroot-br2-external)

---

## 1. Home Assistant OS 是什么

Home Assistant OS（简称 HAOS）是 [Home Assistant](https://www.home-assistant.io/) 项目提供的官方操作系统。它本身是一个精简的嵌入式 Linux 发行版，打包了运行 Home Assistant 所需的全部环境。用户不需要自己安装 Docker 或配置 Linux，直接把 HAOS 镜像烧录到 SD 卡或 eMMC，上电即可通过浏览器访问 Home Assistant。

HAOS 的核心设计目标是：
- **只读根文件系统**：系统分区使用 EROFS 只读挂载，防止意外损坏
- **双槽 OTA 无损升级**：通过 RAUC 框架管理 A/B 双槽，升级过程不中断当前运行
- **容器化应用层**：所有 Home Assistant 组件（Core、Supervisor、DNS 等）在 Docker 容器内运行，与底层 OS 解耦

---

## 2. HAOS 系统层次结构

HAOS 运行时的层次结构如下：

```
┌──────────────────────────────────────────────────────────┐
│  Layer 5：容器应用层                                      │
│  ┌──────────────┐  ┌──────────┐  ┌─────────────────────┐ │
│  │  Supervisor  │  │   Core   │  │  DNS/Audio/CLI/…    │ │
│  │  (管理协调)   │  │ (HA主程序) │  │  (辅助服务容器)     │ │
│  └──────────────┘  └──────────┘  └─────────────────────┘ │
├──────────────────────────────────────────────────────────┤
│  Layer 4：容器引擎层                                      │
│  Docker Engine（在 Layer 3 的 OS 上运行）                 │
├──────────────────────────────────────────────────────────┤
│  Layer 3：OS 用户空间层                                   │
│  systemd + NetworkManager + BlueZ + WPA Supplicant + RAUC │
│  AppArmor + D-Bus + dropbear + ZRAM                       │
├──────────────────────────────────────────────────────────┤
│  Layer 2：内核层                                          │
│  Linux 6.12.67（含 RK3566 驱动、以太网、USB、AIC8800 模块）│
├──────────────────────────────────────────────────────────┤
│  Layer 1：引导层                                          │
│  U-Boot 2025.01（rock-3c-rk3566）                        │
│  ATF BL31 + TPL/SPL（Rockchip 专用启动链）               │
└──────────────────────────────────────────────────────────┘
                  ↓ 运行在
         Radxa ROCK 3C 硬件（RK3566 SoC）
```

Layer 4 和 Layer 5 的所有容器镜像由 Buildroot 构建时通过 `skopeo` 从 GitHub Container Registry 预先拉取，打包进最终的系统镜像。用户首次启动时无需联网下载这些容器。

---

## 3. Radxa ROCK 3C 硬件规格

Radxa ROCK 3C 是 Radxa 基于 Rockchip RK3566 SoC 推出的单板计算机。

### 3.1 核心硬件

| 组件 | 规格 |
|------|------|
| **SoC** | Rockchip RK3566 |
| **CPU** | 4× ARM Cortex-A55 @ 最高 1.8GHz |
| **GPU** | Mali-G52 EE（非 HAOS 关注点） |
| **RAM** | 1GB / 2GB / 4GB LPDDR4 |
| **存储** | microSD（板载 microSD 槽）+ eMMC（可选焊接模块）+ SPI NOR Flash（存储 SPI bootloader） |

### 3.2 网络与无线

| 组件 | 规格 | Linux 驱动 |
|------|------|-----------|
| **以太网** | 千兆以太网，RK3566 内置 GMAC1 + RTL8211F PHY | `stmmac`（内核内置）|
| **WiFi** | AIC8800D80，SDIO 2.0 接口（板载） | `aic8800_fdrv.ko`（树外模块）|
| **蓝牙** | AIC8800D80，UART1（含 CTS/RTS 硬件流控） | `hciattach` 用户空间工具初始化 |

### 3.3 接口

| 接口 | 规格 |
|------|------|
| **USB** | 2× USB 3.0 Type-A（usb_host0/1_xhci） + 1× USB 2.0 Type-C OTG |
| **视频** | HDMI 2.0（RK3566 内置 VOP，非 HAOS 关注点）|
| **摄像头** | 2× MIPI CSI（非 HAOS 关注点）|
| **扩展** | 40Pin GPIO + PCIe 2.0 1Lane（M.2 接口）|
| **调试串口** | UART2（40Pin 引脚，TX=Pin8 / RX=Pin10 / GND=Pin6，波特率 1500000bps）|

> HAOS 关注的功能子集：以太网、USB（主机模式）、WiFi、蓝牙、调试串口。其他接口（HDMI、摄像头、I2S 音频）在 HAOS 镜像中不需要特别处理。

---

## 4. 移植目标功能清单

| 功能 | 实现方式 | 涉及章节 |
|------|---------|---------|
| **以太网** | DTS 中 `gmac1` 节点已配置 + `stmmac` 驱动随内核编译 | 第06章 |
| **USB 主机** | DTS 中 `usb_host*_xhci` 节点已配置 + `xhci` 驱动随内核编译 | 第06章 |
| **WiFi（AIC8800）** | 自定义 Buildroot 包 + `aic8800_fdrv.ko` 内核模块 + 固件文件 | 第11章 |
| **蓝牙（AIC8800）** | UART1 by DTS + `hciattach` UART 服务 `aic-bluetooth.service` | 第06章、第11章 |
| **调试串口** | DTS 中 `chosen { stdout-path = "serial2:1500000n8"; }` + `cmdline.txt` 设定 earlycon | 第06章 |
| **OTA 升级** | RAUC 双槽 A/B + U-Boot 引导脚本读写槽位状态 | 第05章、第10章 |

---

## 5. 移植工作涉及的文件清单

移植 Rock3C 新增或修改了以下文件（后续章节将逐一展开）：

```
buildroot-external/
├── configs/
│   └── rk3566_rock3c_defconfig              ← (第03章) 构建配置入口
├── board/
│   └── radxa/rock3c/
│       ├── meta                      ← (第03章) 板级元数据
│       ├── kernel.config             ← (第07章) 板级内核配置碎片
│       ├── uboot-boot.ush            ← (第05章) U-Boot 启动脚本源文件
│       ├── uboot.config              ← (第05章) 板级 U-Boot 配置碎片（空）
│       ├── boot-env.txt              ← (第05章) 用户可修改的启动参数模板
│       ├── cmdline.txt               ← (第05章) 内核命令行（earlycon/console）
│       ├── haos-hook.sh            ← (第09章) 镜像构建前后钩子函数
│       ├── image-spl-spl.cfg         ← (第04章、第08章) SPL 镜像内容
│       └── partition-spl-spl.cfg     ← (第04章、第08章) SPL 分区布局
└── package/
    └── aic8800/                      ← (第11章) AIC8800 WiFi/BT 驱动包
```

公共文件（所有板子共享，了解参数来源）：

```
buildroot-external/
├── meta                              ← HAOS 版本号定义（17.1）
├── kernel/v6.18.y/*.config           ← (第07章) 内核配置碎片
├── bootloader/uboot.config           ← (第05章) U-Boot 通用配置碎片
├── genimage/*.cfg                    ← (第08章) 磁盘镜像模板
├── ota/system.conf.gtpl              ← (第10章) RAUC 系统配置模板
├── ota/manifest.raucm.gtpl           ← (第10章) RAUC bundle 清单模板
├── scripts/post-build.sh             ← (第09章) rootfs 构建后处理脚本
└── scripts/post-image.sh             ← (第09章) 镜像生成脚本
```

---

## 6. 构建产物

执行 `make rk3566_rock3c` 完成后，产物位于 `output/images/`：

```
output/images/
├── haos_rk3566-rock3c-17.1.img.xz    ← 完整磁盘镜像（xz 压缩，烧录用）
├── haos_rk3566-rock3c-17.1.raucb     ← RAUC OTA bundle（在线升级用）
├── boot.vfat                  ← boot 分区文件系统镜像
├── spl.img                    ← U-Boot SPL 组合镜像
├── kernel.img                 ← 内核 squashfs 镜像
├── rootfs.img → rootfs.erofs  ← EROFS 根文件系统
└── rk3566-rock-3c.dtb         ← 编译后的设备树二进制
```

完整磁盘镜像大小为 **3GB**（由 `board/rockchips/rk3566_rock3c/meta` 中 `DISK_SIZE=3G` 决定），压缩后（xz）约 300~400MB。

---

> **下一章**：[第02章 — Buildroot 与 BR2_EXTERNAL 机制](rock3c-02-buildroot-br2-external)
