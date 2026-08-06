# HAOS ROCK 2A 移植系列教程 — 总目录

> 记录日期：2026-03-25  
> 目标设备：Radxa ROCK 2A（RK3528A）  
> HAOS 版本：17.1 / Linux 6.18.13  
> 仓库分支：operating-system-rock2a  

---

## 移植方法论

本次移植以 **`nabucasa/green`（Home Assistant Green）** 的板级文件为基准模板直接复制，再针对 RK3528A 的具体硬件差异逐一修改。这是官方推荐的方式：green 代表当前官方板级支持的最佳实践，从它出发可以最小化引入不必要的差异。

移植流程：
1. 串口连接 RadxaOS 采集硬件信息
2. 复制 green 板级目录和 defconfig 作为起点
3. 替换 SoC 特定参数（ATF/DDR/U-Boot defconfig/内核版本/DTS）
4. 针对 RK3528 补充内核补丁
5. 扩展 AIC8800 包以支持 USB 模式
6. 编译 → 烧录 → 串口调试 → 修复 → 重复

---

## 章节导航

| 编号 | 文件 | 核心内容 |
|------|------|---------|
| 01 | [01_hardware_info.md](rock2a-01-hardware-info) | 串口采集的硬件信息：SoC / 以太网 / WiFi / USB / 存储 |
| 02 | [02_green_baseline_diff.md](rock2a-02-green-baseline-diff) | 逐文件对比 green：哪些可直接复用，哪些必须修改 |
| 03 | [03_defconfig_diff.md](rock2a-03-defconfig-diff) | `rk3528a_rock2a_defconfig` vs `green_defconfig`：每一行改动及原因 |
| 04 | [04_kernel_patches.md](rock2a-04-kernel-patches) | 14 个内核补丁逐一解读：USB PHY 系列 + HAOS 自定义补丁 |
| 05 | [05_device_tree.md](rock2a-05-device-tree) | `rk3528-rock-2a.dts` 在主线的现状：以太网 / USB / WiFi 节点分析 |
| 06 | [06_aic8800_usb.md](rock2a-06-aic8800-usb) | AIC8800 从 SDIO 到 USB 模式的包扩展：Config.in / aic8800.mk 改动 |
| 07 | [07_build_flash_verify.md](rock2a-07-build-flash-verify) | 编译全过程（含 3 次构建失败记录）、烧录、各外设验证 |

---

## 关键硬件参数速查

| 项目 | 值 |
|------|----|
| SoC | Rockchip RK3528A，ARM Cortex-A53 × 4 |
| 内存 | 4GB LPDDR4 |
| 存储 | eMMC 58.2GB（`mmcblk1`） |
| 以太网 | GMAC1 `ethernet@ffbd0000`，PHY RTL8211F，RGMII |
| WiFi/BT | AIC8800D80，**USB 接口**（USB ID `a69c:8d81`） |
| USB 3.0 | DWC3 `dwc3@fe500000`，host 模式 |
| 调试串口 | `uart0`（`0xff9f0000`），主线内核为 `ttyS0`，波特率 1500000 |
| HAOS 镜像 | `haos_rk3528a-rock2a-17.1.img.xz` |

---

## 关键文件路径速查

```
buildroot-external/
├── configs/rk3528a_rock2a_defconfig
├── board/rockchips/rk3528a_rock2a/
│   ├── meta                         # 板级元数据
│   ├── boot-env.txt                 # haos-config.txt 内容（空）
│   ├── cmdline.txt                  # 内核命令行
│   ├── kernel.config                # RK3528 额外内核配置片段
│   ├── uboot.config                 # U-Boot 额外配置片段（空）
│   ├── uboot-boot.ush               # A/B 槽切换启动脚本
│   ├── haos-hook.sh               # post-image 钩子
│   ├── image-spl-spl.cfg            # SPL 镜像 genimage 配置
│   ├── partition-spl-spl.cfg        # SPL 分区 genimage 配置
│   └── patches/linux/               # 14 个内核补丁
└── package/aic8800/
    ├── Config.in                    # 新增 BR2_PACKAGE_AIC8800_USB 选项
    ├── aic8800.mk                   # 新增 USB 模块子目录和固件安装
    └── 0005-fix-usb-get-tx-power-signature-6.18.patch
```

---

## 构建 / 已验证外设状态

| 外设 | 状态 | 备注 |
|------|------|------|
| eMMC | ✅ | 系统正常从 eMMC 启动 |
| 以太网 | ✅ | `end0` UP，获得 IP（经补丁 0014 修复 PHY 复位） |
| USB 3.0 Host | ✅ | DWC3 host 模式（经补丁 0015 使能） |
| USB 2.0 Hub | ✅ | 内置 USB Hub，带 AIC8800 和外部 USB 口 |
| WiFi（AIC8800D80） | ✅ | `wlan0`，USB 驱动 `aic8800_fdrv` |
| 蓝牙（AIC8800D80） | ✅ | `hci0`，USB HCI 驱动 `aic_btusb` |
| Docker | ✅ | 容器引擎正常启动 |
| Supervisor | ✅ | `hassio` 网络接口正常 |
