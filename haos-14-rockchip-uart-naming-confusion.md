# Rockchip UART 命名混淆：BSP 内核 vs 主线内核

适用：RK3528 / ROCK 2A，主线内核 6.x

---

## 问题现象

Radxa 官方 wiki（40-pin GPIO 表）标注：

| 物理引脚 | 功能标注 |
|---|---|
| pin 8 (GPIO4_D0) | UART2_TX_M0 |
| pin 10 (GPIO4_C7) | UART2_RX_M0 |

但主线内核 `rk3528-pinctrl.dtsi` 中，同一组引脚被定义为：

```
uart0m0_xfer: uart0m0-xfer {
    /* uart0_rx_m0 */ <4 RK_PC7 1 ...>
    /* uart0_tx_m0 */ <4 RK_PD0 1 ...>
}
```

文档说 UART2，内核说 UART0，但物理引脚是同一个。

---

## 根本原因

Rockchip BSP 内核使用 **fiq-debugger** 机制，将 `0xff9f0000`（主线的 uart0）这个控制器接管为 FIQ 中断调试接口，对外暴露为 `ttyFIQ0`，**不纳入普通 UART 编号序列**。

结果是 BSP 内核从 `0xffa00000` 开始重新计数，这个地址在 BSP 里是 UART2，而主线里是 uart2——两套编号整体错位了一位。

Radxa wiki 使用的是 BSP 的叫法，而主线内核按物理地址严格顺序编号，两者对不上。

---

## RK3528 UART 编号对照表

| 物理基地址 | BSP / Radxa 文档名称 | 主线内核名称 | 备注 |
|---|---|---|---|
| `0xff9f0000` | UART2（ttyFIQ0） | **uart0 / ttyS0** | 调试串口，你接的这组引脚 |
| `0xffa00000` | — | uart2 / ttyS2 | BSP 也叫 UART2，但是不同地址 |
| `0xffa08000` | — | uart3 / ttyS3 | |

> **关键**：遇到 UART 编号冲突时，以**物理基地址**为唯一锚点，不以名称判断。

---

## 本项目修复结论

发现 `rk3528-rock-2a.dts` 和 `cmdline.txt` 均沿用了 BSP 命名（uart2 / ttyS2），
但 `earlycon` 地址已经填写了正确的 `0xff9f0000`，说明原作者知道物理地址，只是上层未同步。

修复：将 DTS 的 `stdout-path`、`aliases`、UART 使能节点，以及 cmdline 的 `console=`，
全部从 `uart2 / ttyS2` 改为 `uart0 / ttyS0`。
