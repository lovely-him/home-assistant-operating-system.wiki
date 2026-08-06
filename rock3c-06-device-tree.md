# 第06章：设备树原理与 Rock3C DTS 解析

> **前置阅读**：[第03章](rock3c-03-defconfig-analysis) — 了解内核配置中 DTS 相关选项  
> **下一章**：[07_kernel_config_fragments.md](rock3c-07-kernel-config-fragments)

---

## 1. 设备树解决了什么问题

在早期 ARM Linux 内核中，每块开发板的硬件描述硬编码在 C 文件里（`arch/arm/mach-xxx/board-xxx.c`）。新板子要增加大量 C 代码才能合并进内核。为了解耦，Linux 从 2011 年开始全面采用 **设备树（Device Tree）** 机制：

- 硬件描述写在独立的 `.dts` 文本文件中
- 编译为二进制 `.dtb` 文件（Device Tree Blob）
- U-Boot 在启动时把 `.dtb` 的内存地址传给内核
- 内核解析 DTB 了解硬件拓扑，不再依赖硬编码

**类比**：如果内核代码是"通用驱动程序"，设备树就是"这块板的硬件说明书"。

---

## 2. DTS / DTB / DTBO 的区别

| 格式 | 全称 | 说明 |
|------|------|------|
| `.dts` | Device Tree Source | 人类可读的文本源文件（含 `#include` 引用） |
| `.dtsi` | Device Tree Source Include | 被多个 `.dts` 共享的片段（SoC 级描述） |
| `.dtb` | Device Tree Blob | 编译后的二进制文件，U-Boot 传给内核 |
| `.dtbo` | Device Tree Blob Overlay | 运行时动态叠加到 DTB 的补丁文件 |

编译过程：

```
rk356x.dtsi
    ↓ #include
rk3566.dtsi
    ↓ #include
rk3566-rock-3c.dts
    ↓  dtc 编译
rk3566-rock-3c.dtb   → 复制到 boot.vfat → U-Boot fatload → 传给内核
```

---

## 3. RK3566 设备树继承结构

Rock3C 的设备树遵循 Linux 内核的三层继承结构：

```
arch/arm64/boot/dts/rockchip/
├── rk356x.dtsi          ← 第一层：RK3568/RK3566 共有 IP 核描述
│                              (uart、mmc、usb、gmac、i2c、spi 等所有 SoC 外设)
├── rk3566.dtsi          ← 第二层：仅 RK3566 与 RK3568 的差异（只有 35 行）
│   └── #include "rk356x.dtsi"
└── rk3566-rock-3c.dts   ← 第三层：Rock3C 板级配置（外设使能 + GPIO + 稳压器）
    └── #include "rk3566.dtsi"
```

`rk3566.dtsi` 只有 35 行，实际硬件描述几乎全在 `rk356x.dtsi` 里。在 `rk356x.dtsi` 中，所有外设节点默认 `status = "disabled"`（关闭）。板级 `.dts` 文件的工作就是把需要的外设设为 `status = "okay"`（启用），并补充 GPIO / 供电 / 引脚复用等板级信息。

---

## 4. `rk3566-rock-3c.dts` 关键节点解析

### 4.1 文件头与别名

```dts
/dts-v1/;
#include <dt-bindings/gpio/gpio.h>
#include <dt-bindings/pinctrl/rockchip.h>
#include "rk3566.dtsi"

/ {
    model = "Radxa ROCK 3C";
    compatible = "radxa,rock-3c", "rockchip,rk3566";

    aliases {
        ethernet0 = &gmac1;   // 以太网接口别名，决定 eth0 的命名
        mmc0 = &sdhci;        // eMMC
        mmc1 = &sdmmc0;       // microSD 卡槽
        mmc2 = &sdmmc1;       // WiFi (AIC8800D80 SDIO 接口)
    };

    chosen: chosen {
        stdout-path = "serial2:1500000n8";  // 早期控制台：UART2，1.5Mbaud
    };
};
```

`compatible = "radxa,rock-3c", "rockchip,rk3566"` 是内核匹配板子驱动的依据。`stdout-path` 决定了内核 earlycon 默认控制台。

---

### 4.2 以太网（gmac1）

Rock3C 的千兆以太网由两部分组成：RK3566 内置的 GMAC1 MAC 层 + 外挂 RTL8211F PHY 芯片。

**PHY 节点**（在 MDIO 总线上）：

```dts
&mdio1 {
    rgmii_phy1: ethernet-phy@1 {
        compatible = "ethernet-phy-ieee802.3-c22";
        reg = <0x1>;                              // PHY 地址 1
        reset-assert-us = <20000>;
        reset-deassert-us = <100000>;
        reset-gpios = <&gpio3 RK_PC0 GPIO_ACTIVE_LOW>; // GPIO3_C0 控制 PHY 复位
    };
};
```

**MAC 节点**：

```dts
&gmac1 {
    assigned-clocks = <&cru SCLK_GMAC1_RX_TX>, <&cru SCLK_GMAC1>;
    assigned-clock-parents = <&cru SCLK_GMAC1_RGMII_SPEED>, <&gmac1_clkin>;
    clock_in_out = "input";                // 时钟由外部（125MHz 晶振）提供
    phy-handle = <&rgmii_phy1>;            // 引用上面的 PHY 节点
    phy-mode = "rgmii-id";                 // RGMII 接口，内部时延调整
    phy-supply = <&vcc_3v3>;
    pinctrl-names = "default";
    pinctrl-0 = <&gmac1m1_miim            // MDIO 管理接口
                 &gmac1m1_tx_bus2         // 发送数据
                 &gmac1m1_rx_bus2         // 接收数据
                 &gmac1m1_rgmii_clk       // 时钟
                 &gmac1m1_rgmii_bus       // RX/TX 4位总线
                 &gmac1m1_clkinout>;      // 参考时钟 GPIO
    status = "okay";
};
```

驱动：`stmmac`（`drivers/net/ethernet/stmicro/stmmac/`），完全在主线内核中，无需额外操作。Linux 启动后网络接口名为 `eth0`（由 `aliases { ethernet0 = &gmac1; }` 决定）。

---

### 4.3 WiFi（sdmmc1 + sdio_pwrseq）

AIC8800D80 的 WiFi 芯片通过 SDIO 总线连接到 RK3566 的 `sdmmc1` 控制器（别名 `mmc2`，物理地址 `0xfe2c0000`）。

**电源时序节点**（根节点下）：

```dts
sdio_pwrseq: sdio-pwrseq {
    compatible = "mmc-pwrseq-simple";
    clocks = <&rk809 1>;                    // 时钟来自 PMIC RK809 的第1路输出
    clock-names = "ext_clock";
    pinctrl-names = "default";
    pinctrl-0 = <&wifi_reg_on_h>;           // WiFi 使能 GPIO 的引脚复用
    post-power-on-delay-ms = <100>;         // 上电后等待 100ms
    power-off-delay-us = <5000000>;         // 关电前等待 5s（允许 WiFi 完全断电）
    reset-gpios = <&gpio0 RK_PC0 GPIO_ACTIVE_LOW>; // GPIO0_C0 复位引脚（低有效）
};
```

**SDIO 控制器节点**：

```dts
&sdmmc1 {
    bus-width = <4>;          // 4 位 SDIO 总线
    cap-sd-highspeed;          // 支持高速模式
    cap-sdio-irq;              // 支持 SDIO 中断（WiFi 驱动接收数据时需要）
    keep-power-in-suspend;     // 系统挂起时保持供电（保持 WiFi 连接）
    mmc-pwrseq = <&sdio_pwrseq>;  // 引用上面的电源时序
    non-removable;             // 非可插拔（板载芯片，不是可插拔 SD 卡）
    pinctrl-names = "default";
    pinctrl-0 = <&sdmmc1_bus4 &sdmmc1_clk &sdmmc1_cmd>;
    sd-uhs-sdr104;             // 支持高速 SDR104 模式（最高传输速率）
    vmmc-supply = <&vcc3v3_sys>;   // 主供电 3.3V
    vqmmc-supply = <&vcca1v8_pmu>; // 信号供电 1.8V
    status = "okay";
};
```

**驱动加载流程**：内核检测到 SDIO 总线上有设备 → `aic8800_fdrv.ko` 匹配（通过设备 ID）→ 加载驱动+固件 → 网卡 `wlan0` 出现。模块 `aic8800_fdrv.ko` 由第11章介绍的自定义包编译提供。

---

### 4.4 蓝牙（uart1）

AIC8800D80 的蓝牙部分通过 UART1 连接（物理地址 `0xfe650000`，别名 `serial1`，用户空间设备名 `/dev/ttyS1`）。

**rk356x.dtsi 中的原始定义**（默认关闭）：

```dts
uart1: serial@fe650000 {
    compatible = "rockchip,rk3568-uart", "snps,dw-apb-uart";
    reg = <0x0 0xfe650000 0x0 0x100>;
    interrupts = <GIC_SPI 117 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru SCLK_UART1>, <&cru PCLK_UART1>;
    clock-names = "baudclk", "apb_pclk";
    dmas = <&dmac0 2>, <&dmac0 3>;
    pinctrl-0 = <&uart1m0_xfer>;           // 默认只有 TX/RX 引脚
    pinctrl-names = "default";
    status = "disabled";                   // 默认关闭
};
```

**rk3566-rock-3c.dts 的覆盖**（启用并增加 CTS/RTS）：

```dts
&uart1 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart1m0_ctsn &uart1m0_rtsn &uart1m0_xfer>; // ← 增加 CTS/RTS
    status = "okay";  // ← 启用
};
```

相对于 dtsi 的改动只有两个：**增加了 CTS/RTS 硬件流控引脚**，**设置 status = "okay"**。硬件流控对 AIC8800D80 的 1.5 Mbaud 高速蓝牙通信至关重要——没有流控在高速下会丢数据。

---

### 4.5 USB（usb2phy + usbhost）

Rock3C 有 3 个 USB 端口：2× USB 3.0 Type-A + 1× USB 2.0 Type-C OTG。

```dts
// USB 3.0 Host Port 0（原理：USB 3.0 = USB 2.0(EHCI/XHCI) + SuperSpeed(combphy1)）
&combphy1 {     // USB 3.0 PHY
    status = "okay";
};
&usb2phy0 {     // USB 2.0 PHY（同一 port 的 USB 2.0 层）
    status = "okay";
};
&usb2phy0_host {
    phy-supply = <&vcc5v0_usb30_host>;   // 5V VBUS 供电
    status = "okay";
};
&usb2phy0_otg {
    phy-supply = <&vcc5v0_usb_otg>;      // OTG 5V 供电
    status = "okay";
};
&usb_host0_xhci {
    dr_mode = "host";   // 强制主机模式（不用 OTG 自动检测）
    status = "okay";
};

// USB 3.0 Host Port 1
&combphy2 { status = "okay"; };
&usb2phy1 { status = "okay"; };
&usb2phy1_host { phy-supply = <&vcc5v0_usb30_host>; status = "okay"; };
&usb_host1_xhci { status = "okay"; };
&usb_host1_ehci { status = "okay"; };
&usb_host1_ohci { status = "okay"; };
```

两个 USB 3.0 口都使用 `xhci` 控制器驱动，完全在主线内核中支持，插入设备后会通过 `udev` 规则自动处理。

---

### 4.6 调试串口（uart2/chosen）

```dts
chosen: chosen {
    stdout-path = "serial2:1500000n8";  // serial2 = uart2
};

&uart2 {
    status = "okay";  // 启用 uart2（最简配置，已有默认引脚复用）
};
```

UART2 的默认 `pinctrl-0 = <&uart2m0_xfer>` 在 `rk356x.dtsi` 中已经定义，板级 DTS 只需要 `status = "okay"` 即可。物理地址 `0xfe660000` 对应 `cmdline.txt` 中的 `earlycon=uart8250,mmio32,0xfe660000`。

---

## 5. DTB 的构建与部署

**构建**：Buildroot 在编译内核时，根据 `BR2_LINUX_KERNEL_INTREE_DTS_NAME="rockchip/rk3566-rock-3c"` 调用 `dtc` 编译器：

```
make ARCH=arm64 rockchip/rk3566-rock-3c.dtb
→ output/build/linux-6.12.67/arch/arm64/boot/dts/rockchip/rk3566-rock-3c.dtb
→ 复制到 output/images/rk3566-rock-3c.dtb
```

**部署到 boot 分区**：`board/rockchips/rk3566_rock3c/hassos-hook.sh` 中的 `hassos_pre_image()` 函数：

```sh
function hassos_pre_image() {
    local BOOT_DATA="$(path_boot_dir)"
    cp "${BINARIES_DIR}/boot.scr" "${BOOT_DATA}/boot.scr"
    cp "${BINARIES_DIR}"/*.dtb "${BOOT_DATA}/"          # ← 复制所有 dtb 到 boot 分区
    cp "${BOARD_DIR}/boot-env.txt" "${BOOT_DATA}/haos-config.txt"
    cp "${BOARD_DIR}/cmdline.txt" "${BOOT_DATA}/cmdline.txt"
}
```

**U-Boot 加载**：第05章 `uboot-boot.ush` 中 `fatload ... ${fdtfile}` 从 boot 分区加载 `rk3566-rock-3c.dtb` 并传给 `booti`。

---

## 6. 为什么不使用自定义 DTS

defconfig 使用 `BR2_LINUX_KERNEL_INTREE_DTS_NAME` 而不是 `BR2_LINUX_KERNEL_CUSTOM_DTS_PATH`，原因是：

1. **上游 DTS 已经完整**：`rk3566-rock-3c.dts` 是由 Radxa 提交并合并进 Linux 主线的，所有外设节点（以太网、USB、SDIO、UART）均正确配置
2. **随内核升级**：使用内树 DTS 时，DTS 会跟随内核版本同步更新，避免维护负担
3. **AIC8800 不需要修改 DTS**：WiFi 和蓝牙的 DTS 节点（`sdmmc1` 和 `uart1`）在上游 DTS 中已经正确配置并启用

---

> **下一章**：[第07章 — 内核配置碎片机制](rock3c-07-kernel-config-fragments)
