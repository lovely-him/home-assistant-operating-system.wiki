# 第 01 章：ROCK 2A 硬件信息采集

采集日期：2026-03-25  
采集方式：串口连接 RadxaOS（`/dev/ttyUSB0`，1500000 baud）  
串口工具：`.claude/skills/serial-terminal` 技能脚本  

移植前必须先掌握硬件信息，用于后续判断：设备树哪些节点需要修改、哪些内核驱动需要启用、WiFi 走哪种总线接口等。

---

## SoC

| 项目 | 值 |
|------|----|
| 型号 | Rockchip **RK3528A** |
| 架构 | ARM64 Cortex-A53 × 4 |
| `compatible` 字段 | `radxa,rock-2a`、`radxa,rock-2`、`rockchip,rk3528a` |
| 内存 | 4GB（MemTotal: 4,017,000 kB） |

> `rockchip,rk3528a` 是 RK3528 的 A 版本变体，主线内核的 `rk3528.dtsi` 通过 `rockchip,rk3528` 匹配，RK3528A 向下兼容。

---

## 以太网

```
控制器：GMAC1（ethernet@ffbd0000）
compatible：rockchip,rk3528-gmac / snps,dwmac-4.20a
PHY 型号：RTL8211F（MDIO 地址 1）
PHY 模式：rgmii-rxid（禁用 SoC 内部 RX delay，由 PHY 处理）
TX delay：0x30
PHY 复位 GPIO：GPIO4_PC2（active-low）
```

**重点**：`rgmii-rxid` 模式下，`rx-internal-delay-ps` 必须为 0，TX delay 必须通过寄存器配置。PHY 复位 GPIO 的位置直接影响 MDIO 扫描是否能找到 PHY（见第 05 章和补丁 0014）。

---

## WiFi / 蓝牙

```
芯片：AIC8800D80（AICSemi）
总线接口：USB（非 SDIO）
  USB ID：a69c:8d81
  连接路径：USB EHCI Bus → 内置 Hub（1a40:0101）→ AIC8800D80
内核模块：
  aic8800_fdrv    （WiFi 主驱动）
  aic_load_fw     （固件加载）
  aic_btusb       （蓝牙 USB HCI）
蓝牙接口：hci0，Bus：USB，BD Address：88:00:01:00:01:AA
WiFi 接口：wlan0
固件路径（RadxaOS）：/lib/firmware/aic8800_fw/USB/aic8800D80/
电源控制：vcc_wifibt 调节器，GPIO4_PA4（active-high）
```

**关键差异（与 ROCK 3C 对比）**：ROCK 3C 的 AIC8800D80 走 SDIO 总线，使用 `aic8800_fdrv` 的 SDIO 版本驱动，蓝牙通过 UART（`hciattach`）初始化。ROCK 2A 走 USB，驱动和固件路径完全不同，蓝牙也走 USB HCI，不需要 `hciattach` 服务。

---

## USB

| 控制器 | 地址 | 类型 |
|--------|------|------|
| DWC3（USB 3.0） | `dwc3@fe500000` | `rockchip,rk3528-dwc3` |
| EHCI（USB 2.0） | `usb@ff100000` | `generic-ehci` |
| OHCI（USB 2.0） | `usb@ff140000` | `generic-ohci` |
| USB 2.0 PHY | `usb2phy@ffdf0000` | `rockchip,rk3528-usb2phy` |

USB 2.0 供电控制：
- Host 5V：GPIO0_PA1（active-high）
- OTG 5V：GPIO1_PC3（active-high）

**重点**：DWC3 和 USB2 PHY 在主线内核 6.18 的 `rk3528.dtsi` 中原本没有节点，需要通过补丁 0007~0008 添加。RK3528 USB2 PHY 的驱动支持也需要通过补丁 0002~0006 逐步铺垫。

---

## 存储

| 设备 | 控制器地址 | compatible | 说明 |
|------|-----------|-----------|------|
| eMMC | `mmc@ffbf0000` | `rockchip,rk3528-dwcmshc` | 58.2GB，HS400，bus-width=8 |
| SD 卡 | `mmc@ffc10000` | `rockchip,rk3528-dw-mshc` | bus-width=4，SDR104 |
| SDIO | `mmc@ffc30000` | `rockchip,rk3528-dw-mshc` | AIC8800 **不**走此总线 |

HAOS 安装目标：SD 卡（`/dev/mmcblk0`）

---

## 启动引导信息（RadxaOS 参考）

RadxaOS 使用的 U-Boot 和内核版本与 HAOS 完全不同，仅供了解引导方式：

```
U-Boot 版本：2017.09-60（Radxa 定制，非常旧）
内核版本：6.1.43-26-rk2312（Radxa 定制内核）
调试串口：ttyFIQ0,1500000n8（BSP 命名）
启动方式：extlinux

```

**重要说明**：RadxaOS 使用 BSP 内核，调试串口名为 `ttyFIQ0`，对外暴露为 `ttyS2`。主线内核（HAOS 使用）对同一物理串口（`0xff9f0000`）命名为 `uart0 / ttyS0`。这个命名差异在 HAOS 的调试串口配置中必须纠正（详见第 02 章 `cmdline.txt` 部分）。

---

## 电源管理

| 调节器 | 类型 | 控制范围 | 用途 |
|--------|------|----------|------|
| vdd_cpu | PWM1 | 746mV–1201mV | CPU 核心电压 |
| vdd_logic | PWM2 | 705mV–1006mV | GPU / 逻辑电压 |
| vcc_wifibt | regulator-fixed | on/off | AIC8800 电源，GPIO4_PA4 |

状态 LED：GPIO1_PA3，`heartbeat` 触发器

> vcc_wifibt 的 always-on 属性对 HAOS 移植至关重要：默认不是 always-on，导致 AIC8800 在内核启动时未上电，USB 总线上不出现设备。修复方式见补丁 0015。
