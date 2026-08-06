# 第 05 章：Device Tree 结构与补丁分析

ROCK 2A 使用的设备树（Device Tree Source）文件完全来自主线内核——**不使用外部 DTS 文件，也不使用 `BR2_LINUX_KERNEL_CUSTOM_DTS_PATH`**。这是移植过程中能够实现的一大优点，说明 mainline 内核 6.18 已经足够成熟地支持 Radxa ROCK 2A 硬件。对于常见外设，只需通过补丁修复少数遗漏和 Bug 即可。

---

## DTS 文件树结构

```
arch/arm64/boot/dts/rockchip/
├── rk3528.dtsi              # SoC 级节点（CPU、内存控制器、时钟、GMAC、UART 等）
├── rk3528-rock-2.dtsi       # ROCK 2A 和 ROCK 2F 的共享板级节点（WiFi、USB2 HOST、LED、eMMC 等）
└── rk3528-rock-2a.dts       # ROCK 2A 专属节点（以太网 PHY、USB3 OTG、LED 颜色）
```

`rk3528a_rock2a_defconfig` 中设置 `BR2_LINUX_KERNEL_INTREE_DTS_NAME="rockchip/rk3528-rock-2a"`，Buildroot 在构建时直接从内核源码树中取该文件。

---

## rk3528-rock-2a.dts（应用补丁后）完整解读

### 包含关系
```dts
#include "rk3528-rock-2.dtsi"
```
大多数基础设施（电源调节器、eMMC、SD 卡、WiFi GPIO、USB2 HOST 5V 电源）在 dtsi 中定义，rock-2a.dts 仅覆盖特有节点。

### ROCK 2A 专属节点（rock-2a.dts 新定义）

| 节点 | 功能 | 关键属性 |
|------|------|----------|
| `vcc5v0_usb30_otg` | USB3 OTG 端口 5V 电源 | GPIO1_PC3 控制 enable-active-high |
| `&gmac1` | 千兆以太网 | RTL8211F PHY，rgmii-id 模式，snps,reset-gpios=GPIO4_PC2（0014 补丁新增） |
| `&mdio1 > phy@1` | 以太网 PHY | reg=1，compatible="ethernet-phy-ieee802.3-c22"（0014 补丁移除了其中的 reset-gpios） |
| `&leds` | LED 节点 | 绿色 LED，GPIO3_PC1，default-state=on |
| `&u2phy_otg` | USB2 OTG PHY 端口 | vbus-supply=vcc5v0_usb30_otg（0015 补丁新增） |
| `&usb_host0_xhci` | USB3 DWC3 控制器 | dr_mode=host，phys=u2phy_otg（0015 补丁新增） |
| `&vcc_wifi` | WiFi 电源调节器覆盖 | regulator-always-on, regulator-boot-on（0015 补丁新增） |

---

## rk3528-rock-2.dtsi 中定义的共享硬件

这个文件被 rock-2a.dts 和 rock-2f.dts 共同 include，定义了两块板子共有的硬件：

### WiFi (AIC8800D80)
```dts
vcc_wifi: regulator-3v3-vcc-wifi {
    compatible = "regulator-fixed";
    gpios = <&gpio0 RK_PC1 GPIO_ACTIVE_HIGH>;  /* 允许 GPIO 控制电源 */
    regulator-name = "vcc_wifi";
    regulator-min-microvolt = <3300000>;
    regulator-max-microvolt = <3300000>;
};
```
此 regulator **原本没有** `regulator-always-on` 和 `regulator-boot-on`。这意味着在内核启动时 WiFi 电源不确定是否上电。0015 补丁通过在 rock-2a.dts 中覆盖该节点，追加了这两个属性。

### USB2 HOST
```dts
vcc5v0_usb20: regulator-5v0-vcc-usb20 {
    gpios = <&gpio0 RK_PA5 GPIO_ACTIVE_HIGH>;
    regulator-name = "vcc5v0_usb20";
};

&u2phy    { status = "okay"; }
&u2phy_host { phy-supply = <&vcc5v0_usb20>; status = "okay"; }
&usb_host0_ehci { status = "okay"; }
```
这些节点由 0010 补丁添加（原主线 rk3528-rock-2.dtsi 中没有）。ROCK 2A 的三个 USB2 Type-A 口经由板载 USB Hub（USB 2.0 Hub 芯片）连接 EHCI 控制器。

---

## 以太网（GMAC1）详解

GMAC1 IP 地址 `ffbe0000.ethernet`，使用 stmmac 驱动（`rk_gmac-dwmac`）。

**接口配置**：
- 接口模式：`rgmii-id`（板级 RGMII 信号 + 内部 ID 延时）
- PHY 型号：Realtek RTL8211F（MDIO 地址 1）
- 以太网接口名：`end0`（systemd 命名）

**PHY 复位时序**（0014 补丁修复的核心问题）：

初始 DTS（主线 6.18）：
```dts
/* 仅在 phy@1 节点内 */
mdio1 > phy@1 {
    reset-gpios = <&gpio4 RK_PC2 GPIO_ACTIVE_LOW>;
    reset-assert-us = <20000>;
    reset-deassert-us = <100000>;
};
```

修复后（0014 补丁）：
```dts
/* 移至 gmac1 节点，使用 snps,* 属性 */
&gmac1 {
    snps,reset-gpios = <&gpio4 RK_PC2 GPIO_ACTIVE_LOW>;
    snps,reset-delays-us = <0 20000 100000>;
};
/* phy@1 节点中的 reset 属性全部删除 */
```

时序关键点：`snps,reset-*` 属性由 stmmac 驱动在注册 MDIO bus 之前处理，确保 PHY 在总线扫描时已完成复位并稳定。

---

## USB 子系统设备树结构

ROCK 2A 有三组 USB 口，对应三套控制器：

```
USB 硬件                    控制器节点             PHY 节点
─────────────────────────────────────────────────────────────────
3× USB2 Type-A HOST       usb_host0_ehci        u2phy_host
  (经 USB2 Hub)            (0010 补丁 enable)    (dtsi enable)
─────────────────────────────────────────────────────────────────
1× USB3 Type-A            usb_host0_xhci (DWC3) u2phy_otg
  (HOST 模式)              (0015 补丁 enable)    (0015 补丁 enable)
─────────────────────────────────────────────────────────────────
内部 USB Hub → AIC8800     走 USB2 Hub 到 EHCI   u2phy_host
  (WiFi/BT)
```

> **注意**：DWC3 控制器（USB3 Type-A 口）使用的 PHY 是 `u2phy_otg`（OTG 端口的 USB2 PHY），而非 USB3 SupeSpeed PHY。这是因为 ROCK 2A 虽有 USB3 Type-A 接口，但 NanEng Combo PHY 被用于 PCIe（M.2 槽），USB3 SuperSpeed 通道实际不可用。实际运行时 USB3 口以 USB2 速率工作，对 HAOS 使用场景影响可忽略。

---

## UART（串口调试）

ROCK 2A 的调试串口物理地址为 `0xff9f0000`，对应主线内核设备 `uart0`，tty 名称 `ttyS0`（波特率 1500000）。

主线内核与 BSP 内核的命名区别：

| 内核 | 设备地址 | tty 名 | DTS 节点 |
|------|----------|--------|----------|
| 主线（6.18） | `0xff9f0000` | `ttyS0` | `uart0: serial@ff9f0000` |
| BSP（vendor） | `0xff9f0000` | `ttyFIQ0` / `ttyS2` | 私有驱动 `serial8250_fiq` |

`cmdline.txt` 中配置：
```
console=tty0 console=ttyS0,1500000n8 earlycon=uart8250,mmio32,0xff9f0000
```

同一物理 UART 在 BSP 文档中被称为 `ttyFIQ0` 或 `ttyS2`，但在主线内核中是 `ttyS0`。详见 [14_Rockchip-UART命名混淆问题.md](haos-14-rockchip-uart-naming-confusion)。

---

## 关键设备地址速查

| 设备 | 物理地址 | 驱动 |
|------|----------|------|
| UART0（调试串口） | `0xff9f0000` | 8250 |
| GMAC1（千兆网口） | `0xffbe0000` | stmmac/rk_gmac-dwmac |
| EHCI USB2 | `0xfe800000` | EHCI host |
| OHCI USB2 | `0xfe840000` | OHCI host |
| DWC3 USB3 | `0xfe500000` | DWC3/xhci |
| USB2 PHY | `0xff3e0000` | phy-rockchip-inno-usb2 |
