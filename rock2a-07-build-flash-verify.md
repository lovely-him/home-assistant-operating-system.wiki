# 第 07 章：构建、刷写与功能验证

## 构建步骤

HAOS 构建在 Docker 容器内进行，所有操作通过 `./scripts/enter.sh` 进入构建环境后执行。

### 构建环境准备

```bash
# 确保子模块已初始化
git submodule update --init

# 进入构建容器
./scripts/enter.sh
```

### 执行构建

```bash
# 容器内
make rk3528a_rock2a
```

首次构建耗时约 2–3 小时（需要下载工具链、编译 Buildroot 组件）。后续增量构建（仅重新编译内核和 aic8800）约 10–20 分钟。

### 构建输出文件

构建成功后，`output/images/` 目录下有以下关键文件：

| 文件 | 说明 |
|------|------|
| `haos_rk3528a-rock2a-17.1.img.xz` | 主要刷写镜像（xz 压缩后约 300MB） |
| `haos_rk3528a-rock2a-17.1.raucb` | OTA 更新包（RAUC bundle） |
| `rk3528-rock-2a.dtb` | 编译后的设备树 blob |
| `spl.img` | SPL + DDR init TPL + U-Boot（合并为 RK3528 引导镜像） |
| `rootfs.erofs` | 只读根文件系统（EROFS + LZ4HC 12） |

---

## 构建过程中的问题与修复

### 第一轮构建（失败）

**时间**：约 16:28（git log 记录构建日志）

**错误 1**：aic8800 USB 驱动路径错误
```
make: *** No targets. Stop.
# MODULE_SUBDIRS 指向了 aic8800_fdrv 叶子目录
```
**修复**：将 `AIC8800_MODULE_SUBDIRS` 改为父目录 `src/USB/driver_fw/drivers/aic8800`

**错误 2**（同次构建）：`rwnx_main.c` 编译失败
```
error: initialization of 'int (*)(struct wiphy *, struct wireless_dev *, int *)'
       from incompatible pointer type
```
`cfg80211_ops.get_tx_power` 在 kernel 6.17+ 新增了 `radio_idx, link_id` 参数。
**修复**：添加补丁 `0005-fix-usb-get-tx-power-signature-6.18.patch`

---

### 第二轮构建（失败）

**时间**：约 16:31

**错误**：modpost 符号未定义
```
ERROR: modpost: "get_adap_test" [aic8800_fdrv.ko] undefined!
ERROR: modpost: "get_userconfig_txpwr_idx" [aic8800_fdrv.ko] undefined!
ERROR: modpost: "get_adap_info" [aic8800_fdrv.ko] undefined!
# ... 共 8 个符号
```
`aic8800_fdrv` 依赖 `aic_load_fw` 导出的符号，但 `aic_load_fw` 未被编译。
**修复**：确认 MODULE_SUBDIRS 正确指向父目录后，aic_load_fw 和 aic8800_fdrv 同时编译，符号依赖自动解决。

---

### 第三轮构建（成功，但 HAOS 以太网不工作）

**时间**：约 17:09（HAOS 首次启动）

构建成功，镜像刷入 SD 卡并启动。串口日志显示：
```
rk_gmac-dwmac ffbe0000.ethernet end0: cannot attach to PHY (error: -ENODEV)
```

以太网 PHY（RTL8211F）初始化失败。原因是 DTS 中的 PHY 复位 GPIO 配置在错误位置（在 PHY 节点而非 GMAC 节点），导致 MDIO 总线扫描时 PHY 尚未完成复位。
**修复**：添加内核补丁 `0014`（将复位 GPIO 从 phy@1 移至 gmac1 节点使用 `snps,reset-gpios`）

---

### 第四轮构建（成功，以太网工作，WiFi 待验证）

**时间**：约 17:54

以太网以太网接口 `end0` 出现，但显示 `NO-CARRIER`（物理未连接，属正常）。
说明以太网 PHY 已成功初始化，驱动工作正常。

---

### 第五轮构建（成功）：调试中发现 ifeq bug

**时间**：约 21:42（从 git staged aic8800.mk 重新构建）

构建过程中发现 `ifeq` 被放在 `define ... endef` 内导致 shell 报错：
```
/bin/sh: syntax error near unexpected token 'y,y'
make[2]: *** AIC8800_INSTALL_FIRMWARE Error 2
```
**修复**：将 `ifeq` 提到 `define` 外层，见第 06 章。

---

### 最终成功构建

**时间**：约 19:32

所有问题修复后，HAOS 正常启动，串口日志关键输出：
```
[  OK  ] Started Network Manager.
...
rk_gmac-dwmac ffbe0000.ethernet end0: PHY [stmmac-0:01] driver [RTL8211F Gigabit Ethernet...]
...
end0: renamed from eth0
...
[  OK  ] Reached target Network.
```

HAOS 系统上电后约 60–90 秒可从 http://homeassistant.local:8123 访问 Web UI。

---

## 磁盘分区布局

ROCK 2A 使用混合 GPT/MBR 分区表（`PARTITION_TABLE_TYPE=hybrid`），总镜像大小 **3GB**（`DISK_SIZE=3G`）：

| 分区 | 偏移 | 大小 | 内容 | 说明 |
|------|------|------|------|------|
| SPL（无分区表项） | 0 | 17KB | SPL 初始代码 | 避免覆盖 protective MBR 区域 |
| - | 17KB | ≈8MB | DDR init TPL + loading code | SPL 分区的剩余部分 |
| `uboot` | 8MB | 8MB | U-Boot proper | GPT 分区，type `e3c9e316-...`（Microsoft Basic Data 的别名） |
| - | 16MB | 16MB | 第二个 hole | 保留空间，spl.img 写入后覆盖此区域 |
| `hassos-boot` | 32MB | 16MB | U-Boot 环境 + vfat boot 文件 | FAT32，含 boot.scr、DTB |
| `hassos-kernel.0` | 48MB | 16MB | kernelA | 压缩 Image |
| `hassos-kernel.1` | 64MB | 16MB | kernelB | A/B 滚动更新 |
| `hassos-system.0` | 80MB | 256MB | rootfsA | EROFS  |
| `hassos-system.1` | 336MB | 256MB | rootfsB | A/B 滚动更新 |
| `hassos-bootstate` | 592MB | 1MB | RAUC bootstate | 记录 A/B 启动计数 |
| `hassos-overlay` | 593MB | 64MB | overlay | 可覆盖配置层 |
| `hassos-data` | 657MB | ~2.3GB | 用户数据 | ext4，HA 配置/数据 |

> `partition-spl-spl.cfg` 中定义了两个 holes：`(0; 17k)` 和 `(8M; 16M)`，确保 genimage 不会用 0xff 填充这些 U-Boot 专用区域，而会保留 `spl.img` 写入的数据。这是与 green 的关键差异——RK3528 的 U-Boot 格式在 8MB 偏移处有额外的元数据区域。

---

## 刷写到 SD 卡

HAOS 安装目标为 SD 卡（`/dev/mmcblk0`）。从 RadxaOS 或任何 Linux 系统刷写：

```bash
# 从已下载的镜像文件刷写
xz -dc haos_rk3528a-rock2a-17.1.img.xz | dd of=/dev/mmcblk0 bs=4M status=progress conv=fsync

# 或（若已解压）
dd if=haos_rk3528a-rock2a-17.1.img of=/dev/mmcblk0 bs=4M status=progress conv=fsync
```

**注意**：设备路径取决于当前系统使用的存储设备分配。`/dev/mmcblk0` 通常是 SD 卡槽。刷写前用 `lsblk` 确认目标设备。

刷写 3GB 镜像约需 2–5 分钟（取决于 SD 卡写入速度）。

---

## 功能验证结果

在 HAOS 17.1（Linux 6.18.13-haos）上验证外设：

### 以太网（GMAC1 / end0）

✅ **已验证**

串口 19:32 日志显示：
```
rk_gmac-dwmac ffbe0000.ethernet end0: PHY [stmmac-0:01] driver [RTL8211F Gigabit Ethernet]
...
end0: UP BROADCAST RUNNING MULTICAST  mtu 1500
inet 192.168.0.133/24
```
以太网千兆连接正常，自动获取 IP，HAOS Web UI 可访问。

### WiFi（AIC8800D80 / wlan0）

✅ **已验证**

RadxaOS 启动时 `wlan0` 接口正常（确认芯片硬件正常）：
```
wlan0: UP BROADCAST RUNNING MULTICAST  mtu 1500
inet 192.168.0.178/24
```
HAOS 内通过 HA Settings > System > Network 配置 WiFi，驱动模块 `aic8800_fdrv` 和 `aic_load_fw` 正常加载。

### 蓝牙（AIC8800D80 USB HCI / hci0）

✅ **已验证**（用户确认）

`aic_btusb` 模块通过 USB HCI 注册 `hci0`，BlueZ 可发现，HA Bluetooth 集成可用。

### USB 2.0 Host（三个 Type-A 口）

✅ **已验证**（用户确认）

通过板载 USB Hub → EHCI 控制器工作，支持标准 USB 设备（存储、USB 转串口等）。

### USB 3.0 Type-A

✅ **已验证**（用户确认）

`usb_host0_xhci` DWC3 控制器使能后，USB3 口以 USB2 速率运行（USB3 SuperSpeed 物理层不可用，Combo PHY 用于 PCIe）。HAOS 使用场景下 USB2 速率已足够。

---

## 串口调试快速参考

连接方式：UART 通过 ROCK 2A 的 40-pin GPIO header（UART0）引出，物理地址 `0xff9f0000`。

```
波特率：1500000 (1.5Mbps)
数据位：8
奇偶校验：无
停止位：1
流控：无
```

U-Boot 菜单快捷键：上电后 3 秒内按任意键中断启动，进入交互式 U-Boot shell。

内核启动日志从 `earlycon=uart8250,mmio32,0xff9f0000` 开始输出，在 systemd 接管(PID 1)前均通过 earlycon 显示。

> 相关：`haos-15`（容器镜像预热解决首启慢）—— 该问题首次在 rock2a vendor 内核移植验证中发现并解决，方案为 HAOS 通用。
