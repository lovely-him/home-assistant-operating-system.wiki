# HAOS Rock3C 移植入门系列教程 — 总目录

> 记录日期：2026-03-24  
> 目标设备：Radxa ROCK 3C (RK3566)  
> HAOS 版本：17.1 / Linux 6.12.67  
> 仓库分支：operating-system-rock3c  

---

## 系列简介

本系列以 **Radxa ROCK 3C** 的 Home Assistant OS 移植为主线，通过逐文件阅读源码的方式，系统地讲解嵌入式 Linux 发行版的移植原理。每一章聚焦一个具体问题，章节之间相互引用但不重复描述同一概念。

读完本系列后，你将能够独立理解（并参照完成）以下工作：
- 从 defconfig 开始，理解一个 Buildroot 嵌入式项目的全貌
- 读懂 Rockchip 平台的启动链与 U-Boot 脚本
- 读懂 Linux 设备树源文件
- 理解内核配置碎片的组织方式
- 理解磁盘分区镜像的生成流程
- 理解 RAUC OTA 双槽更新机制
- 从零编写一个 Buildroot 自定义内核模块包
- 完成构建、烧录、以及以太网 / USB / WiFi / 蓝牙功能验证

---

## 章节导航

| 编号 | 文件 | 核心问题 | 主要源码文件 |
|------|------|---------|------------|
| 01 | [01_haos_and_rock3c_overview.md](rock3c-01-haos-and-rock3c-overview) | HAOS 架构是什么？Rock3C 有哪些硬件？移植要完成什么目标？ | `buildroot-external/meta` |
| 02 | [02_buildroot_br2_external.md](rock3c-02-buildroot-br2-external) | Buildroot 如何工作？BR2_EXTERNAL 目录规范是什么？各子目录职责是什么？ | `external.desc`, `external.mk`, `Config.in` |
| 03 | [03_defconfig_analysis.md](rock3c-03-defconfig-analysis) | `rk3566_rock3c_defconfig` 每一组选项是什么意思？ | `configs/rk3566_rock3c_defconfig` |
| 04 | [04_rk3566_boot_chain.md](rock3c-04-rk3566-boot-chain) | RK3566 从上电到 U-Boot 经历了哪些阶段？`u-boot-rockchip.bin` 是如何构成的？ | `board/rockchips/rk3566_rock3c/image-spl-spl.cfg`, `partition-spl-spl.cfg` |
| 05 | [05_uboot_boot_script.md](rock3c-05-uboot-boot-script) | U-Boot 启动脚本如何实现 A/B 槽位切换？ | `board/rockchips/rk3566_rock3c/uboot-boot.ush`, `bootloader/uboot.config` |
| 06 | [06_device_tree.md](rock3c-06-device-tree) | 设备树是什么？`rk3566-rock-3c.dts` 中哪些节点决定了以太网 / WiFi / 蓝牙 / USB？ | `arch/arm64/boot/dts/rockchip/rk3566-rock-3c.dts` |
| 07 | [07_kernel_config_fragments.md](rock3c-07-kernel-config-fragments) | 六个内核配置碎片各管什么？叠加顺序如何影响结果？ | `kernel/v6.18.y/*.config`, `board/rockchips/rk3566_rock3c/kernel.config` |
| 08 | [08_partition_layout_genimage.md](rock3c-08-partition-layout-genimage) | 3GB 镜像的 9 个分区各存什么？genimage 配置文件如何嵌套？ | `genimage/*.cfg`, `scripts/hdd-image.sh` |
| 09 | [09_build_scripts.md](rock3c-09-build-scripts) | `post-build.sh` / `post-image.sh` / `haos-hook.sh` 三层脚本各做什么？ | `scripts/post-build.sh`, `scripts/post-image.sh`, `board/rockchips/rk3566_rock3c/haos-hook.sh` |
| 10 | [10_rauc_ota.md](rock3c-10-rauc-ota) | RAUC OTA bundle 里有什么？OTA 时 U-Boot 如何切槽？ | `ota/system.conf.gtpl`, `ota/manifest.raucm.gtpl`, `ota/rauc-hook` |
| 11 | [11_custom_package_aic8800.md](rock3c-11-custom-package-aic8800) | 如何从零写一个 Buildroot 自定义内核模块包？补丁机制如何工作？ | `package/aic8800/Config.in`, `package/aic8800/aic8800.mk`, `0001~0004.patch` |
| 12 | [12_build_flash_verify.md](rock3c-12-build-flash-verify) | 如何编译、烧录，以及验证以太网 / USB / WiFi / 蓝牙 / HAOS Web UI？ | — |

---

## 阅读顺序建议

```
01 → 02 → 03
              ↗ 04 → 05 ↘
                          → 08 → 09 → 10 → 12
              ↘ 06 → 07 ↗            ↗
                               11 ↗
```

**最短路径**（只看主线）：01 → 02 → 03 → 04 → 05 → 08 → 09 → 12  
**完整路径**（推荐）：按编号 01→12 顺序阅读

---

## 硬件准备清单

| 物品 | 用途 |
|------|------|
| Radxa ROCK 3C 开发板 | 目标硬件 |
| microSD 卡（≥8GB，Class 10） | 系统存储介质 |
| USB-TTL 串口适配器（3.3V） | 调试串口（UART2：1500000bps） |
| 网线 + 路由器 | 以太网测试 |
| USB Type-A 设备（U盘等） | USB 功能测试 |
| 运行 Linux 的 PC + Docker | 构建环境 |

Rock3C 调试串口引脚（40Pin GPIO，详见第12章）：
- Pin 8 → TX（UART2_TX）  
- Pin 10 → RX（UART2_RX）  
- Pin 6 → GND  

---

## 术语速查表

| 术语 | 说明 | 详述章节 |
|------|------|---------|
| **HAOS** | Home Assistant Operating System，本项目构建的嵌入式 Linux 系统 | 第01章 |
| **Buildroot** | 嵌入式 Linux 构建系统，通过 Makefile + Kconfig 自动化交叉编译 | 第02章 |
| **BR2_EXTERNAL** | Buildroot 外部扩展机制，允许在 `buildroot/` 子模块外添加板级配置和包 | 第02章 |
| **defconfig** | Buildroot 精简配置文件，只保存非默认值；用 `make rk3566_rock3c` 等目标加载 | 第03章 |
| **SPL** | Secondary Program Loader，U-Boot 第一级引导，负责初始化 DRAM 并加载 U-Boot proper | 第04章 |
| **ATF BL31** | ARM Trusted Firmware BL31，在 EL3 安全异常级别运行，提供 PSCI 电源管理服务 | 第04章 |
| **u-boot-rockchip.bin** | Rockchip 打包格式，包含 TPL + SPL + ATF + U-Boot proper 的组合镜像 | 第04章 |
| **A/B 槽位** | 双系统分区（kernel0/system0 和 kernel1/system1），OTA 更新写入非活动槽，故障自动回滚 | 第05章、第10章 |
| **DTB** | Device Tree Blob，设备树二进制文件，内核启动时由 U-Boot 传入 | 第06章 |
| **DTBO** | Device Tree Blob Overlay，设备树叠加文件，运行时动态修改 DTB | 第06章 |
| **RAUC** | Robust Auto-Update Controller，嵌入式 OTA 框架，管理 A/B 槽更新与回滚 | 第10章 |
| **EROFS** | Enhanced Read-Only File System，高压缩比只读文件系统，用于根分区 | 第07章、第08章 |
| **genimage** | 磁盘镜像生成工具，按 `.cfg` 配置文件组装分区和文件系统 | 第08章 |
| **AIC8800D80** | 芯海科技 WiFi 6 + 蓝牙 5.0 组合芯片，Rock3C 板载，SDIO 接口（WiFi）+ UART（BT） | 第06章、第11章 |
| **kernel-module** | Buildroot 内核模块包的特殊构建宏，自动处理内核源码依赖 | 第11章 |
| **ZRAM** | 内存压缩设备，HAOS 用作临时文件系统（替代 tmpfs）减少实际内存用量 | 第07章 |
