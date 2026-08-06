# X88Pro13 设备树提取分析

## 硬件概要

| 项目 | 值 |
|------|-----|
| SoC | Rockchip RK3528 (四核 Cortex-A53, ARM64) |
| 板型 | Rockchip RK3528 X88PRO DDR4 V10 Board |
| DTS compatible | `rockchip,rk3528-hugsun-x88pro-ddr4-v10`, `rockchip,rk3528` |
| 内存 | 2GB DDR3, 786MHz |
| 存储 | 14.7 GiB eMMC (mmcblk2), GPT 分区 |
| GPU | Mali-400 (Utgard) @ ff700000 |
| 原系统 | Android 13 (SDK 33), 内核 5.10.157+ |
| U-Boot | 2017.09 (Rockchip 定制, 2025-06-04) |
| 解锁状态 | UNLOCKED |

## 分区表 (来自 parameter.txt)

```
MACHINE: rk3528_box
TYPE: GPT

NO  Name            LBA Start    LBA Size     实际大小
01  security        0x00002000   0x00002000     4 MB
02  uboot           0x00004000   0x00002000     4 MB
03  trust           0x00006000   0x00002000     4 MB
04  misc            0x00008000   0x00002000     4 MB
05  dtbo            0x0000a000   0x00002000     4 MB
06  vbmeta          0x0000c000   0x00000800     1 MB
07  boot            0x0000c800   0x00020000    64 MB
08  recovery        0x0002c800   0x00030000    96 MB
09  backup          0x0005c800   0x000c0000   384 MB
10  cache           0x0011c800   0x000c0000   384 MB
11  metadata        0x001dc800   0x00008000    16 MB
12  baseparameter   0x001e4800   0x00000800     1 MB
13  super           0x001e5000   0x00800000  4.00 GB
14  userdata        0x009e5000   grow         剩余空间
```

注意: 此固件使用 Android 标准分区方案，没有传统 Rockchip 的 `resource` 分区。

## 设备树存储位置

DTB 不在独立分区中，而是嵌入在 boot.img 内核镜像的尾部。

- `dtbo` 分区 (05) 仅有 443 字节的 DTBO 头，几乎为空
- boot.img (07) 和 recovery.img (08) 各包含 3 份 DTB (2 个唯一版本)
- U-Boot (uboot.img) 包含 A/B 双副本，每份含 FIT header DTB + 板级 DTB

## 提取来源

从完整烧录固件解包提取:
```
X88PR_Rk3528_D4_LGX6621QF-S_100m_a13_20250904_r1(x88pro13 原生launcher).img
  → RKDevTool v3.15 解包 → Android/Image/boot.img
  → 搜索 FDT magic (0xd00dfeed) 提取 DTB
```

从 eMMC 直接导出的 boot 分区 (`ExportImage_boot_0x0000c800_0x00020000.img`) 无法提取 DTB，
原因是 eMMC 上 boot 分区仅前 7MB 有有效数据，7MB 之后全为 0xCC (未写入状态)，
而 DTB 位于 boot.img 的 33-39MB 区间。设备启动时 DTB 可能由 U-Boot 从 FIT image 动态加载。

## 提取结果

### 内核 DTB — 2 个唯一版本

| 版本 | MD5 | 大小 | 说明 |
|------|-----|------|------|
| 基础版 | `b67790fc60fbe28a630126094b51314e` | 100.6 KB | WiFi disabled, wireless-bluetooth disabled |
| 完整版 | `ed2e69e581fdcbaf95426175efffc1bd` | 101.0 KB | WiFi enabled, 实际使用的版本 |

两版本差异 (41 行):
- 完整版启用了 Seekwave SV6160LITE WiFi/BT 节点 (`seekwave,sv6160`, `seekwave,sv6160lite`)
- 完整版 SDIO max-frequency 从 200MHz 降到 150MHz
- 完整版启用了 wireless-bluetooth
- 完整版添加了 `sky-storage` (rockchip,hgs_vendor_storage) 节点
- 完整版 LED 默认状态为 off

分布:
- boot.img: 完整版 + 基础版 + 完整版
- recovery.img: 完整版 + 基础版 + 完整版 (与 boot 完全一致)

### U-Boot DTB — 2 个唯一版本

| 版本 | MD5 | 大小 | 说明 |
|------|-----|------|------|
| FIT header | `0bcd6221eeda5bbef0a072478575685a` | 2.5 KB | U-Boot FIT image 描述 |
| 板级 DTB | `9f1badedf642b0a9d4799e4955d4ff8c` | 6.8 KB | 通用 EVB 板 (`rockchip,rk3528-evb`) |

uboot.img 包含 A/B 两份副本，每份含 FIT header DTB + 板级 DTB。

### 固件直接提取 vs RKDevTool 解包

两种方式提取的 DTB 二进制完全一致 (MD5 全部吻合)。

## 与启动日志的一致性验证

完整版 DTB 与 UART 启动日志 17 个关键硬件地址全部匹配:

| 硬件 | 地址 | DTS 节点 | 匹配 |
|------|------|----------|------|
| eMMC SDHCI | ffbf0000 | `mmc@ffbf0000` | ✓ |
| SDIO/WiFi | ffc10000 | `mmc@ffc10000` | ✓ |
| SD 卡 | ffc30000 | `mmc@ffc30000` | ✓ |
| GMAC 以太网 | ffbd0000 | `ethernet@ffbd0000` | ✓ |
| HDMI | ff8d0000 | `hdmi@ff8d0000` | ✓ |
| VOP 显示 | ff840000 | `vop@ff840000` | ✓ |
| GPU Mali-400 | ff700000 | `gpu@ff700000` | ✓ |
| USB DWC3 | fe500000 | `dwc3@fe500000` | ✓ |
| USB2 PHY | ffdf0000 | `usb2-phy@ffdf0000` | ✓ |
| UART 串口 | ff9f0000 | `serial@ff9f0000` | ✓ |
| I2C (RTC) | ffa58000 | `i2c@ffa58000` | ✓ |
| TVE/CVBS | ff880000 | `tve@ff880000` | ✓ |
| Crypto | ffc40000 | `crypto@ffc40000` | ✓ |
| RGA | ff850000 | `rga@ff850000` | ✓ |
| PWM IR | ffa90000 | `pwm@ffa90000` | ✓ |
| Seekwave WiFi | SDIO | `seekwave,sv6160` / `seekwave,sv6160lite` | ✓ |
| HYM8563 RTC | I2C@0x51 | `hym8563@51` | ✓ |

## 关键外设信息 (从 DTS 和启动日志综合)

### WiFi/BT
- 芯片: Seekwave SV6160LITE
- 接口: SDIO 2.0 (通过 mmc@ffc10000)
- SDIO Vendor ID: 0x1ffe, Device ID: 0x6621
- 驱动: skwsdio (仅存在于 Rockchip vendor BSP 内核, 无主线驱动)
- 固件文件: SWT6621S_DRAM_SDIO.bin, SWT6621S_IRAM_SDIO.bin, SWT6621S_NV_SDIO.bin
- GPIO: reset=GPIO1_A6(38), host_wake_irq=GPIO1_A7(39)

### 蓝牙
- 通过 UART (uart2, ffa00000) 连接
- GPIO: reset=GPIO1_B9(49), wake_host_irq=GPIO1_C2(50), rts=GPIO1_B2(42)

### 以太网
- 控制器: rk_gmac-dwmac @ ffbd0000
- 100M 以太网 (从固件名 `100m` 可知)
- 时钟: input 模式

### 显示
- HDMI: DW HDMI v2.11a, Inno HDMI PHY2 @ ff8d0000
- CVBS/TVE: ff880000 (BT656 输出)
- VOP: ff840000, 2 个 VP (Video Port)

### USB
- DWC3 控制器 @ fe500000
- USB2 PHY @ ffdf0000 (2 端口: OTG + Host)
- 2 个 USB-A 物理接口

### LED 数码管
- HT1628 驱动 (GPIO SPI 模拟)
- GPIO: cs=GPIO4_A5(133), clk=GPIO4_A4(132), data=GPIO4_A6(134)

## 已保存的文件

```
x88pro13/
├── x88pro13_vendor_kernel.dtb    # 完整版内核 DTB (二进制, 101 KB)
├── x88pro13_vendor_kernel.dts    # 完整版内核 DTS (反编译源码, 4858 行, 120 KB)
├── x88pro13_uboot.dts            # U-Boot 板级 DTS (反编译源码, 358 行, 8.2 KB)
├── stage0_uart_StartupLog-1-常规.log   # 正常启动 UART 日志
├── stage0_uart_StartupLog-2-按键.log   # 按键启动 (Recovery) UART 日志
└── stage1_设备树提取分析.md       # 本文件
```
