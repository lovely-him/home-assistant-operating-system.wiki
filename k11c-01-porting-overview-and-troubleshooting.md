# K11C (RK3566) 移植 Home Assistant OS 完整记录

> 创建：2026-09-03
> 板卡：KICKPI K11C（RK3566）
> 内核：KICKPI SDK kernel 6.1.141（HAOS 本地构建，rkr1 模式）
> 目标：为 HAOS 添加 K11C 板级支持，并打通 NPU / 串口 / 网络 / WiFi / 蓝牙

## 1. 阅读指引与去重说明

### 本文边界

本文是 **K11C 板级移植的复盘笔记**，只记录本次移植中 K11C **特有**的发现、根因与可复用避坑经验。内容聚焦“增量”，避免与既有 wiki 重复：

| 已有主题（不在此重复展开） | 位置 |
|---|---|
| RK3566 基础移植（defconfig / U-Boot / dts / 分区 / genimage / RAUC）| `rock3c-03~10` 系列 |
| 自定义包开发（kernel-module 方式范例）| `rock3c-11-custom-package-aic8800` |
| RK 设备烧录通用操作 | `haos-06-rockchip-device-flashing-guide` |
| 通用 HAOS / Buildroot 概念 | `haos-*`、`hacn-*` 系列 |

### 状态矩阵（已配置 ≠ 已验证）

| 功能 | 已配置 | 已验证 | 备注 |
|---|---|---|---|
| 最小引导 + NPU | ✅ | ✅ | NPU panic 已修复（见 §4）|
| 串口 ttyS2 | ✅ | ✅ | 1500000 |
| 以太网 gmac1 + MAE0621A | ✅ | ✅ | end1，曾用于有线 RAUC OTA |
| WiFi（SEEKWAVE）| ✅ | ✅ | 源编译；扫描/连接正常 |
| 蓝牙（skwbt）| ✅ | ✅ | hci0 SDIO HCI5.4；扫描正常 |
| HDMI / 音频 / USB | ✅ | ✅ | 3 声卡、USB 正常枚举 |
| RTC 断电走时 | ✅ | ⬜ | hym8563 已注册 rtc0 |
| SD 卡 | ✅ | ⬜ | 未插卡实测 |
| 蓝牙配对 / A2DP / HA 集成层 | — | ⬜ | 仅验证扫描，非阻塞 |

## 2. K11C 板卡硬件事实（实测/源码确认）

| 项 | 值 |
|---|---|
| SoC | RK3566 |
| model / compatible | `rockchip,rk3566-kickpi-k11c-linux` |
| WiFi 模块 | **SKW6621 = SEEKWAVE SWT6621S**（SDIO `1ffe:6621`，丝印 VS6621SR80）|
| 蓝牙 | 同芯片集成，走同一 SDIO LOOPCHECK（hci0 Bus: SDIO）|
| 以太网 | gmac1 RGMII + **MAE0621A** PHY（早期误记 RTL8211F，已修正）|
| PMIC | RK809 (i2c0 0x20)；CPU 稳压 FAN53555 (0x1c) |
| RTC | hym8563 (i2c) |
| 调试串口 | ttyS2 @ 1500000 |
| 显示 | HDMI + LCD |

> 芯片识别教训：dts 里 `wifi_chip_type = ap6255` 只是**模板默认**，不代表真实芯片。必须用 SDIO 枚举 ID / 真机日志实证。

## 3. 移植阶段总览

| 阶段 | 内容 | 结果 |
|---|---|---|
| P1 | 最小可引导 + NPU | ✅ 2026-09-02 |
| P2 | 串口 / 有线网络 | ✅ |
| P3 | WiFi / 蓝牙 | ✅ 2026-09-03（本笔记核心）|
| P4 | 外设 | 🟡 核心已验，RTC/SD 待补 |

基础脚手架（defconfig、board 目录、U-Boot 2026.04 + `u-boot-rockchip.bin`、genimage 分区、RAUC A/B）与 `rock3c` 同法，不重复；以下只讲 K11C 特有根因。

## 4. 关键专题 1：NPU panic（PMIC 电压）

### 现象
内核启动约 6.9s NPU 电源域 panic：
```
failed to get ack on domain 'npu', val=0x4e
Kernel panic: panic_on_set_idle set
```
→ 重启循环。

### 排查排除链（已试无效，避免重复踩）
- 内核 config、dts/dtb（md5 与 SDK 一致）→ 排除
- U-Boot 板配置（orangepi-3b → evb-rk3568）→ 排除
- BL31/DDR 版本（v1.43→v1.46 / v1.18→v1.25）→ 排除

### 根因
**U-Boot 对 PMIC 的隐式初始化差异**（用 SDK 镜像烧录对比确证）：
- SDK 的厂商 U-Boot 会初始化 RK809 PMIC 并设 `vdd_npu init 900000 uV`
- HAOS 的主线 U-Boot 2026.04 **不初始化 PMIC**
- 而内核 dts 里 vdd_npu 带 `regulator-boot-on` → 内核信任 bootloader、不主动设电压 → vdd_npu 停在 RK809 硬件默认 **0.5V** → NPU 上电失败

### 修复
`kernel-patches/0001-fix-vdd-gpu-npu-voltage.patch`：dts 中 vdd_gpu/vdd_npu 去掉 `regulator-boot-on` 且 min/max 固定 `900000uV`，让内核 regulator 的 apply_uV 主动设 0.9V。
验证日志：`vdd_npu: Bringing 500000uV into 900000-900000uV` → NPU 正常。

### 泛化诊断思路（可复用）
1. `regulator-boot-on` 是**内核与 bootloader 的契约**：bootloader 必须先设好该电压。厂商内核 + 主线 U-Boot 混用时契约常被破坏。
2. 这类“bootloader 隐式行为”问题，**对比真机 SDK 镜像日志**是最快确证手段。
3. 排查“内核信任 bootloader”类问题，优先查 dts `regulator-boot-on` / `regulator-always-on` 与目标电压。

## 5. 关键专题 2：SEEKWAVE WiFi + 蓝牙（源编译方案）

### 5.1 芯片识别纠错
- dts 写 `ap6255`（Broadcom）→ 内核 bcmdhd 被加载 → 读 vendor=0xffff（SEEKWAVE 不响应 Broadcom 协议）→ 无 wlan0。
- **实证**：SDIO 枚举 vendor=0x1ffe device=0x6621 = **SEEKWAVE SWT6621S**（SV6160LITE）；SDK 芯片表 `SeekwaveS vs6621s 1ffe:6621 swt6621s_wifi.ko`。
- 处置：kernel.config 禁 `CONFIG_BCMDHD`，dts `wireless-wlan` 保持 disabled（`kernel-patches/0002`）。

### 5.2 为什么必须“源码编译”（ABI 教训）
- 预编译 SDK `.ko`（vermagic `6.1.141 SMP mod_unload`）与 HAOS 内核（`6.1.141 SMP preempt`）**看似同版本实则 ABI 不一致**：
  - `__cond_resched` 符号缺失 → 需 `CONFIG_PREEMPT_DYNAMIC`
  - 即使符号补齐，insmod 仍导致 **mod_sysfs_setup Oops / 内存破坏**（内核直接崩）
- **结论**：外设驱动必须用目标内核源码编译（vermagic/ABI 精确匹配），不要复用预编译 .ko。
- 源码编译方式 = **对齐 SDK post-wifibt.sh**：`make -C <kernel> M=skw6621s CONFIG_SKW6621S=y ...`。

### 5.3 HAOS 集成（package/seekwave-skw6621s）
- 打包 SDK `external/rkwifibt/drivers/skw6621s` 源为 `seekwave-skw6621s-1.1.0.tar.gz`，用 `kernel-module` 机制 + HAOS 内核编译。
- 产物：`skw_sdio_lite.ko`（芯片 boot）+ `swt6621s_wifi.ko`（WiFi netdev）+ `skwbt.ko`（蓝牙 hci0）。
- 固件入 `/lib/firmware`：`SWT6621S_*`（WiFi）+ `sv6160lite.nvbin`（蓝牙 NV，37B）。
- 加载链（`seekwave-wifi.service`，Before=NetworkManager）：
  ```
  insmod skw_sdio_lite.ko → insmod swt6621s_wifi.ko → (等 wlan0)
  → modprobe bluetooth → insmod skwbt.ko → (等 hci0) → hciconfig hci0 up
  ```
  - 顺序关键：skw_sdio_lite 先启动芯片（含 BT 协处理器 LOOPCHECK 通道并创建 `btseekwave` platform device），skwbt 注册同名 platform driver 后自动 bind（**无符号依赖**，pdata 函数指针耦合）。
  - `skwbt.ko` depends `bluetooth.ko`（HAOS 内核 CONFIG_BT=m）→ 需先 modprobe bluetooth。
  - 编译 skwbt 需传 **`CONFIG_SKW_BT=m`**（这是下文 SDK 缺陷的根源）。

### 5.4 发现并修复厂商 SDK 缺陷（蓝牙）
- **现象**：SDK Ubuntu 6.1 烧录后无 hci0（`bluetoothctl list` 空、无 skwbt 模块）。
- **根因（源码级定位）**：SDK `device/rockchip/common/scripts/post-wifibt.sh` 编 skw6621s 时只传 `CONFIG_SKW6621S=y`，**漏传 `CONFIG_SKW_BT=m`** → 6.1 固件永远不产 skwbt.ko；板上 `skwbt_sdio.ko` 是 5.10 残留（vermagic 不匹配，无法加载）；`wifibt-init.sh` 的 `try_insmod skwbt` 因找不到 `skwbt.ko` 而静默跳过。
- **修复**：post-wifibt.sh 构建行加 `CONFIG_SKW_BT=m` → 重建 SDK Ubuntu → 启动自动加载 skwbt、hci0 UP。
- **SDK 金标准验证**：`bluetoothctl scan on` 扫到 40+ 设备（Nanoleaf / Meshtastic / Tuya 等）→ **证明芯片蓝牙硬件/固件完全正常**。

### 5.5 HAOS 侧正式集成与验证
- `.mk` 加 `CONFIG_SKW_BT=m` + 安装 `skwbt.ko` + `sv6160lite.nvbin`；service 扩展蓝牙段。
- **注意**：改 buildroot package 的 `.mk` 后，普通增量全量构建**不会**重跑该包 → 必须 `make <pkg>-rebuild` 或 `-dirclean`（见附录 A.2）。
- 正式镜像验证：开机自动 hci0 UP，`bluetoothctl devices` 81 个（含 Nanoleaf / Meshtastic），RSSI 实时更新。

### 5.6 WiFi/蓝牙验证方法避坑（重点）

1. **bluetoothctl 判断“扫不到”要看 `devices` 缓存，不是 `[NEW]`**
   - 设备已在缓存时，scan 只产生 `[CHG] RSSI` 更新，**永不出现 `[NEW]`**。
   - 只看 `[NEW]` 会把“无新设备”误判成“扫不到”（本项目实际踩过，导致误判 bluetoothd 5.85 兼容问题）。
   - 正确指标：`bluetoothctl devices` 数量 + scan 期间 `[CHG]` RSSI 在变。

2. **hcitool 原生 LE scan 不可用 ≠ 芯片坏**
   - `hcitool lescan` / 手动 `LE Set Scan Parameters` 返回 `Command Disallowed (0x0C)`——**SDK 与 HAOS 两个环境一致**，是 chip 固件的固有限制（只读 `Read Local Supported Commands` 也被拒）。
   - 但 bluetoothd/MGMT 的 **extended scan 正常工作**（hcidump 可见 0x2041/0x2042 成功 + 大量 adv report）。
   - 结论：**测扫描用 `bluetoothctl`，不要用 `hcitool`**。

3. **rfkill block 不影响 skw SDIO 蓝牙**
   - 实验：`echo 0 > /sys/class/rfkill/rfkill0/state`（block）后扫描仍发现设备——只改软件状态，不影响 RF。
   - 排查蓝牙问题可先排除 rfkill。

4. **hcidump 对 LE adv report 的解析可能错标**（标成 Remote Name Req Complete），看原始字节更可靠。

## 6. 一页速查（排坑索引）

| 症状 | 结论 / 处置 | 详见 |
|---|---|---|
| NPU panic（电源域 ack）| bootloader 未设 PMIC 电压 → dts 固定 900mV | §4 |
| 无 wlan0，bcmdhd vendor=0xffff | 芯片是 SEEKWAVE 非 Broadcom → 禁 bcmdhd + 用 SEEKWAVE 驱动 | §5.1 |
| 预编译 .ko insmod 崩内核 | ABI 不匹配 → 目标内核源编译 | §5.2 |
| SDK 6.1 无 hci0 | SDK post-wifibt.sh 漏 `CONFIG_SKW_BT` | §5.4 |
| bluetoothctl scan 无 `[NEW]` | 查 `devices` 缓存（可能已缓存）| §5.6 |
| `hcitool lescan` I/O error | chip 固件限制，用 bluetoothctl | §5.6 |
| 蓝牙被 rfkill block | 对 skw 无实际影响 | §5.6 |
| 改 .mk 后镜像没更新 | buildroot 增量不重跑该包 → `-rebuild` | 附录 A.2 |
| SDK 容器 fakeroot 报 lib 缺失 | 挂载路径与 output 硬编码不一致 | 附录 A.1 |

## 附录 A：构建 / 烧录额外知识

### A.1 SDK 容器挂载路径必须与 output 硬编码一致
Rockchip SDK 的 buildroot host 工具（如 fakeroot wrapper）会**硬编码构建时的容器路径**（如 `/work/linux-kernel-6.1/.../host`）。换挂载方式后这些路径失效：
- 报错示例：`fakeroot: preload library 'libfakeroot.so' not found`（库其实存在，是路径不对）。
- 修复：`docker/run.sh` 的挂载目录必须与上次构建一致（本项目 = 挂 `KICKPI-K11C` 到 `/work`，使容器内路径 = `/work/linux-kernel-6.1/rk-linux6.1-2026060914/rk-linux6.1-2026060914`）。
- 判断方法：看 `output/*/host/bin/fakeroot` 里 `FAKEROOT_PREFIX` 的硬编码前缀。

### A.2 buildroot 改 `.mk` 后要强制重建该包
- 现象：改了 package 的 `.mk`，跑完整增量 `make` 后产物（模块/service/固件）没更新。
- 原因：buildroot 对已构建包不会因 `.mk` 变化自动重跑 INSTALL hook。
- 处置：`make <pkg>-rebuild`（重编重装），必要时 `-dirclean`，然后重新打包镜像。

### A.3 MiniLoaderAll 的角色澄清（SDK vs HAOS）
- **SDK**：MiniLoaderAll 是引导必需件。它**不是简单从 rkbin 复制**，而是 U-Boot 构建期由 `rkbin/tools/boot_merger` 按 `rkbin/RKBOOT/RK3566MINIALL.ini` 把 DDR bin（`rk3566_ddr_1056MHz_v1.25.bin`）+ SPL（`rk356x_spl_v1.14.bin`）**打包生成**（命名 `v1.25.114` = DDR v1.25 + SPL v1.14），产物在 `u-boot/rk356x_spl_loader_v1.25.114.bin`；`output/update/Image/MiniLoaderAll.bin` 只是指向它的符号链接。
- **HAOS**：构建**不含** boot_merger 打包步骤——HAOS 用**主线 U-Boot 2026.04** 生成 `u-boot-rockchip.bin`（TPL+SPL+U-Boot 一体，BL31 经 `rockchip-blobs` 包从 rkbin 取 `rk3568_bl31_v*.elf`），由 genimage 放进磁盘 spl 区域（`spl.img`，32k 偏移）。
- **结论**：HAOS 引导不依赖 MiniLoaderAll；随板卡存放的 MiniLoaderAll 仅供 Rockchip 烧录工具（`upgrade_tool uf` / RKDevTool）使用，**不参与 HAOS 镜像构建**（无任何 .cfg/.mk 引用）。

### A.4 其它备忘
- SDK Ubuntu 用户 `kickpi` 的 sudo 密码 = `kickpi`（非 root）。
- 固件内 `SWT6621S_NV_SDIO.bin` / `SEEKWAVE_NV_SWT6621S.bin` 加载失败(-2) 无害：SDK 同样缺失，芯片用默认校准。
- 当前正式 HAOS 镜像构建命令：`./scripts/enter.sh make O=output/rk3566_k11c rk3566_k11c`（容器内挂 `/build`）。
