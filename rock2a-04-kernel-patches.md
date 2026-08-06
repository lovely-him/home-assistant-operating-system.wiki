# 第 04 章：内核补丁详解

rock2a 在 `buildroot-external/board/rockchips/rk3528a_rock2a/patches/linux/` 目录下共有 **14 个**内核补丁（编号 0002–0015，跳过 0001）。可分为三组：

| 组 | 补丁编号 | 来源 | 功能 |
|----|----------|------|------|
| A：USB2 PHY 主线化 | 0002–0006 | Jonas Karlman | 让 `phy-rockchip-inno-usb2` 驱动支持 RK3528 |
| B：USB DTS 节点 | 0007–0012 | Jonas Karlman | 在 rk3528.dtsi 及各板 DTS 中添加 USB 节点 |
| C：HAOS 专用修复 | 0013–0015 | HAOS 自研 | 电源域、以太网 PHY 复位、USB3 及 WiFi 电源 |

这些补丁均已提交给上游或正在评审，未来 linux-stable 或 linux-next 合并后可逐步移除。

---

## A 组：USB2 PHY 驱动支持（主线化预补丁）

内核 6.18 主线中 `phy-rockchip-inno-usb2` 驱动已支持多款 Rockchip SoC，但尚未包含 RK3528 的完整支持。以下 5 个补丁为 Jonas Karlman 的 PR 系列，预计合入 6.19：

### 0002 — dt-bindings: Require GRF for RK3568/RV1108

```
phy: rockchip,inno-usb2phy: Require GRF for RK3568/RV1108
```

**作者**：Jonas Karlman  
**问题**：RK3568 和 RV1108 的 USB2 PHY 寄存器位于独立的 USB-GRF，而不在主 GRF 中。但绑定文件未强制要求 `rockchip,usbgrf` 属性，导致文档和验证不一致。  
**改动**：在 YAML binding 中为 RK3568/RV1108 添加 `rockchip,usbgrf` 必需属性约束；对其他 SoC 明确禁用 usbgrf。  
**为什么 RK3528 需要它**：这是后续 RK3528 binding 重构的逻辑前提——先厘清哪些 SoC 用 usbgrf、哪些直接用 grf，再统一处理。

---

### 0003 — phy: Simplify rockchip,usbgrf handling

```
phy: rockchip: inno-usb2: Simplify rockchip,usbgrf handling
```

**作者**：Jonas Karlman  
**问题**：驱动中对 `grf` 和 `usbgrf` 的区分逻辑复杂（ifelse 多次），增加了添加新 SoC 的难度。  
**改动**：在 probe 阶段统一决定实际使用哪个 regmap（若有 `rockchip,usbgrf` 则用它，否则用 `grf`），后续代码只需引用统一的 `grf` 指针。同时加入 `of_property_present()` 检查，为 RK3528（无需 usbgrf）奠定基础。  
**关键影响**：此补丁使 RK3528 驱动的注册成为可能——RK3528 不提供 `rockchip,usbgrf`，也不需要它。

---

### 0004 — dt-bindings: Add compatible for RK3528 usb2phy

```
dt-bindings: phy: rockchip,inno-usb2phy: Add compatible for RK3528
```

**作者**：Jonas Karlman  
**改动**：在 `rockchip,inno-usb2phy.yaml` 的 compatible 枚举中新增 `rockchip,rk3528-usb2phy`。说明 RK3528 的 USB2 PHY 与 RK3568 相似但只有两个时钟（`phyclk`、`ref_clk`），而 RK3568 有三个。  
**依赖**：需要 0003 先简化了驱动结构。

---

### 0005 — phy: Add clkout_ctl_phy support

```
phy: rockchip: inno-usb2: Add clkout_ctl_phy support
```

**作者**：Jonas Karlman  
**问题**：在 RK3568 等 SoC 上，480MHz 时钟开关（`clkout_ctl`）的寄存器在 USB-GRF 地址空间。但 RK3528 和 RK3506 的这个寄存器位于 PHY 自身的地址空间（而非 GRF）。  
**改动**：新增 `clkout_ctl_phy` 字段（`struct usb2phy_reg`），在驱动的使能/禁用时钟代码中先检查 `clkout_ctl_phy` 是否有效，优先使用它。  
**为什么重要**：如果不处理，RK3528 的 480MHz 时钟不能被驱动正确控制，USB 设备无法枚举。

---

### 0006 — phy: Add support for RK3528

```
phy: rockchip: inno-usb2: Add support for RK3528
```

**作者**：Jonas Karlman（基于 Jianwei Zheng 的 vendor kernel 代码）  
**改动**：添加 `rk3528_usb2phy_cfg` 结构体，包含：
- OTG 端口和 Host 端口的 PHY 寄存器位字段
- PHY 调优（tuning）回调，实现三项优化：
  1. 挂起模式下关闭差分接收器以节省功耗
  2. HS 眼图高度设置为 400mV（默认 450mV，降低可改善 EMI）
  3. OTG 端口（连接 DWC3）使用 TX 驱动的 linestate，改善长电缆 FS/LS 设备兼容性

将 `"rockchip,rk3528-usb2phy"` 注册到驱动的 of_match_table。

**结果**：此补丁应用后，内核能够探测和初始化 RK3528 上的 USB2 PHY。

---

## B 组：USB DTS 节点（主线化预补丁）

### 0007 — dt-bindings: Add compatible for RK3528 DWC3

**改动**：在 `rockchip,dwc3.yaml` 中添加 `rockchip,rk3528-dwc3` compatible。  
**原因**：主线 DTS 中 rk3528.dtsi 的 DWC3 节点使用的是通用 `snps,dwc3`，此补丁允许它也接受 Rockchip RK3528 专属 compatible，便于未来区分行为。

---

### 0008 — arm64: dts: Add USB nodes for RK3528

**改动**：向 `arch/arm64/boot/dts/rockchip/rk3528.dtsi` 添加以下节点（共 76 行）：
- `usb_host0_xhci`（`fe500000`）：DWC3 USB3 控制器，默认 disabled（无 phys，不同板子使用不同 PHY）
- `usb_host0_ehci`（`fe800000`）：EHCI USB2 控制器
- `usb_host0_ohci`（`fe840000`）：OHCI USB2 控制器
- `u2phy`（`ff3e0000`）：USB2 PHY，带 `u2phy_otg` 和 `u2phy_host` 两个子节点，`compatible = "rockchip,rk3528-usb2phy"`

**重要**：此补丁在 6.18 主线 rk3528.dtsi 中**不存在**，rock2a 的 USB 功能完全依赖此补丁。没有这些节点，内核无法找到 USB 控制器和 PHY。

补丁注释中特别说明："DWC3 节点不包含默认 phys，因为在当前和待支持的板子中，只有 ROCK 2A 能使用 USB3；其他板子用 NanEng Combo PHY 走 PCIe 而非 USB3。"这解释了为什么 DWC3 的 PHY 配置放在板级 DTS（0015）而非 dtsi 中。

---

### 0009 — Enable USB 2.0 on Radxa E20C

**改动**：修改 `rk3528-radxa-e20c.dts`，新增 5V USB 电源调节器节点、pinctrl 节点，并 enable `u2phy`、`u2phy_host`、`u2phy_otg`、`usb_host0_ehci`、`usb_host0_ohci`。  
**与 rock2a 关系**：使系列补丁完整，确保 E20C DTS 和 rock2a DTS 采用一致的方式启用 USB。

---

### 0010 — Enable USB 2.0 on Radxa ROCK 2A/2F

**改动**：修改 `rk3528-rock-2.dtsi`（被 rock-2a.dts 和 rock-2f.dts 共同 include），新增：
```dts
&u2phy { status = "okay"; }
&u2phy_host { status = "okay"; }
&usb_host0_ehci { status = "okay"; }
```
对于 rock-2f.dts 还额外启用 OTG 端口。

**rock2a 的 USB2 HOST 依赖此补丁**：ROCK 2A 的三个 USB2 Type-A 口经由板载 USB Hub 连接到 EHCI 控制器。没有此补丁，USB2 HOST 口功能全部失效（包括连接 AIC8800 WiFi/BT 芯片的内部 USB hub）。

---

### 0011 — Enable USB 2.0 on ArmSoM Sige1  
### 0012 — Enable USB 2.0 on NanoPi Zero2

**作用**：与 0009/0010 目的相同，针对不同板子。rock2a 不直接依赖，但它们是完整补丁系列的一部分，一并携带可保持系列完整性、便于提交上游。

---

## C 组：HAOS 专用修复补丁

以下三个补丁由 HAOS 自研，针对 ROCK 2A 移植中遇到的具体问题。Author 字段为 `HAOS Builder`，将来视上游进展决定是否投递。

---

### 0013 — pmdomain: Set RK3528 domains always-on

**根因**：Rockchip BL31（ARM 可信固件）v1.20 在运行时电源域转换时会访问某些 QoS 寄存器。但这些寄存器需要电源域处于 powered-on 状态才能访问——形成了循环依赖。当内核尝试关闭电源域时，BL31 在 EL3 调用 SMC 过程中触发 SError（Async Abort），导致系统挂起。

**现象**：不加此补丁时，HAOS 在 Docker 启动、网络初始化等时机随机挂起，内核日志有 `SError Interrupt on CPU0, code 0xbf000002`（Implementation Defined，来自 ATF）。

**修复**：在 `drivers/pmdomain/rockchip/pm-domains.c` 中，识别 `rockchip,rk3528-power-controller` 节点下的所有电源域，对其设置 `GENPD_FLAG_ALWAYS_ON`，不再允许内核执行 power-off 操作：
```c
if (of_device_is_compatible(node->parent, "rockchip,rk3528-power-controller"))
    pd->genpd.flags |= GENPD_FLAG_ALWAYS_ON;
```

**影响**：RK3528 的所有电源域常开，功耗略有增加，但保证了系统稳定性。这是已知的、可接受的 BL31 v1.20 跳过 power domain 关闭的权宜方案。

---

### 0014 — rk3528-rock-2a: fix gmac1 phy reset timing

**根因**：以太网 PHY（RTL8211F）通过 GPIO4_PC2 引脚进行硬件复位。主线 DTS `rk3528-rock-2a.dts` 将此 GPIO 定义在 MDIO 总线下的 `phy@1` 子节点中（使用 `reset-gpios` 属性）。PHY 节点的 `reset-gpios` 由 PHY 框架在 `phy_connect()` 时触发，但此时 stmmac 驱动已经通过 `__mdiobus_register()` 完成了 MDIO 总线扫描。扫描时 PHY 尚未完成复位，ID 寄存器读取失败，导致以下错误：

```
rk_gmac-dwmac ffbe0000.ethernet end0: cannot attach to PHY (error: -ENODEV)
```

**修复**：将复位 GPIO 从 `phy@1` 节点移到 `&gmac1` 节点，改用 `snps,reset-gpios` / `snps,reset-delays-us` 属性：
```dts
&gmac1 {
    snps,reset-gpios = <&gpio4 RK_PC2 GPIO_ACTIVE_LOW>;
    snps,reset-delays-us = <0 20000 100000>;
    ...
};
```
`snps,reset-*` 属性由 stmmac 驱动处理，在调用 `stmmac_mdio_register()` → `mdiobus_register()` **之前**（在 `stmmac_hw_init()` 阶段）就执行 GPIO 复位序列，确保 PHY 在 MDIO 扫描时已就绪。

**延时参数**：
- `0`：assert 后立即等待
- `20000µs`：PHY 保持复位的最短时间（20ms）
- `100000µs`：deassert 后等待 PHY 稳定的时间（100ms）

**效果**：应用此补丁后，内核日志出现 `rk_gmac-dwmac ffbe0000.ethernet end0: PHY [stmmac-0:01] driver [RTL8211F...]`，以太网正常工作。

---

### 0015 — rk3528-rock-2a: enable USB 3.0 and WiFi power

这是一个多功能补丁，解决了两个独立但相关的问题：

**问题 1：USB 3.0 Type-A 口不工作**

主线 rk3528-rock-2a.dts 中 DWC3 控制器默认 disabled（由 rk3528.dtsi 中 0008 补丁添加的节点继承，status 默认 "disabled"）。修复：
```dts
&usb_host0_xhci {
    dr_mode = "host";
    phys = <&u2phy_otg>;
    phy-names = "usb2-phy";
    status = "okay";
};

&u2phy_otg {
    vbus-supply = <&vcc5v0_usb30_otg>;
    status = "okay";
};
```
注意：DWC3 的 `phys` 指向 `u2phy_otg`（USB2 PHY 的 OTG 端口），因为此时 USB 3.0 上使用的是 USB2 信号（NanEng Combo PHY 未用于 USB3）。

**问题 2：AIC8800D80 WiFi/BT 不上电**

ROCK 2A 的 WiFi 芯片 AIC8800D80 通过内部 USB Hub 连接。WiFi 芯片由 `vcc_wifi` 固定稳压器供电。主线 DTS 中该 regulator 没有 `regulator-always-on`，系统启动后不保证上电，导致内部 USB Hub 上看不到 AIC8800 设备（`lsusb` 没有 AIC8800 VID/PID）。修复：
```dts
&vcc_wifi {
    regulator-always-on;
    regulator-boot-on;
};
```

**效果**：应用此补丁后，系统启动时 `vcc_wifi` 立即上电，AIC8800D80 出现在 USB 总线，驱动模块加载后 `wlan0` 接口可用。
