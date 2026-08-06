# DK602 RK3566 设备树电源 Regulator 调试记录

> 日期：2026-03-27  
> 平台：DK602 平板 (RK3566 + RK809 PMIC + TCS4525 CPU Buck)  
> 系统：Home Assistant OS 17.1 (Linux 6.12.67, U-Boot 2025.01)

## 1. 背景

DK602 是一款基于 RK3566 的平板设备，电源管理由以下芯片组成：

- **RK809** — 主 PMIC，提供 DCDC1-5、LDO1-9、SWITCH1-2 共 16 路输出
- **TCS4525** — CPU 独立 Buck（FAN53555 兼容），i2c0 @ 0x1c

DTS 的初始版本基于 RK3566 公版模板（Orange Pi 3B 等参考设计）修改而成，并非来自 DK602 硬件原理图。这导致多处 regulator 的名称、电压范围和供电拓扑与实际硬件不匹配。

烧录 HAOS 后，系统表现为**反复重启**，无法进入 systemd 阶段。经过三轮诊断迭代，最终定位并修复了三个层层递进的电源配置错误。

## 2. 调试方法论：Vendor DTB 作为硬件真值

### 2.1 核心思路

原厂 Android 固件能在同一块硬件上正常运行，说明其 DTB 中的 regulator 配置**与硬件完全匹配**。当我们没有原理图时，vendor DTB 就是最可靠的硬件参考。

### 2.2 导出方式

通过 ADB 从运行中的 Android 系统导出：

```bash
adb pull /sys/firmware/fdt /tmp/dk602.dtb          # 二进制 DTB (188,544 bytes)
dtc -I dtb -O dts /tmp/dk602.dtb > dk602_vendor.dts # 反编译为可读文本
```

该文件已备份至 `fdt/dk602_vendor.dts`（8,579 行 / 223,966 字节）。

**附件下载：**
- [dk602_new_vendor.dts](attachments/dk602/dk602_new_vendor.dts)（反编译设备树源码）
- [dk602_new_vendor.dtb](attachments/dk602/dk602_new_vendor.dtb)（原始二进制 DTB）

### 2.3 阅读技巧

反编译的 vendor DTB 中，数值以十六进制显示，常见转换：

| 十六进制 | 十进制 | 含义 |
|----------|--------|------|
| `0x7a120` | 500,000 | 500mV (regulator min) |
| `0xdbba0` | 900,000 | 900mV (init voltage) |
| `0x149970` | 1,350,000 | 1.35V (regulator max) |
| `0x1b7740` | 1,800,000 | 1.8V |
| `0x2dc6c0` | 3,000,000 | 3.0V |
| `0x325aa0` | 3,300,000 | 3.3V |
| `0x4c4b40` | 5,000,000 | 5.0V |
| `0x1771` | 6,001 | ramp-delay 6001µs/V |

### 2.4 对比策略

将编译输出的 DTB 也反编译，与 vendor DTB 逐项对比 regulator 节点：

```bash
dtc -I dtb -O dts output/images/rk3566-dk602.dtb 2>/dev/null | grep -A 15 'DCDC_REG4'
```

重点比对：`regulator-name`、`min/max-microvolt`、`regulator-initial-mode`、`regulator-state-mem` 中的 `on/off-in-suspend`。

## 3. 三个电源问题及修复

以下三个问题按**发现顺序**排列。每个问题修复后，系统才能走得更远，从而暴露下一个问题。

### 3.1 DCDC_REG5 `regulator-initial-mode` 导致 PMIC 驱动整体 probe 失败

**现象**（日志 `2026-03-27 08:06:05.log`，2185 行，含多次重启循环）：

```
rk808-regulator rk808-regulator.2.auto: error -EINVAL: failed to register 4 regulator
```

内核 RK809 regulator 驱动在注册第 4 个 regulator 时返回 `-EINVAL`，导致**整个驱动 probe 失败**。所有 16 路输出均不可用 → SD 卡/eMMC 无供电 → 根文件系统挂载失败 → 无限重启。

**根因**：

DTS 中 DCDC_REG5 包含 `regulator-initial-mode = <0x2>`：

```dts
vcc_1v8: DCDC_REG5 {
    ...
    regulator-initial-mode = <0x2>;  /* ← 这一行 */
};
```

RK809 的 DCDC5 是一个简单 LDO，硬件上**不支持 PWM/Auto 模式切换**。内核 `rk808-regulator.c` 中 DCDC5 的 `rk_ops` 没有注册 `set_mode` 回调。当 regulator framework 解析到 `regulator-initial-mode` 时尝试调用 `set_mode`，返回 `-EINVAL`。

**Vendor DTB 对比**：DCDC_REG5 无 `regulator-initial-mode` 属性。DCDC1-4 有。

**修复**：删除 DCDC_REG5 的 `regulator-initial-mode = <0x2>`。

### 3.2 DCDC_REG4 功能映射错误——系统启动瞬间崩溃

**现象**（日志 `2026-03-27 08:52:53.log`，1004 行，含两次重启）：

```
vcc_3v3_pmu: Bringing 500000uV into 3300000-3300000uV
```

此消息之后立即重启，无任何后续内核输出。

**根因**：

| 项目 | 我们的 DTS | Vendor DTB |
|------|-----------|------------|
| DCDC_REG4 名称 | `vcc_3v3_pmu` | `vdd_npu` |
| 电压范围 | 3.3V 固定 | 0.5V - 1.35V 可调 |
| 当前硬件电压 | ~0.5V（NPU 空闲态） | — |

内核读到当前电压 0.5V，试图拉升到 3.3V。DCDC4 物理上是一个 0.5-1.35V 输出的 Buck，无法输出 3.3V。PMIC 触发过压/过流保护，硬件关机。

**附带修正**（同一轮修复中一并处理）：

- DCDC_REG1/2 添加 `regulator-init-microvolt = <900000>`（与 vendor 一致）
- DCDC_REG2 添加 `regulator-always-on` + `regulator-boot-on`
- LDO_REG4 电压从 3.3V 改为 3.0V（`0x2dc6c0`）
- `pmu_io_domains` 引用修正：`pmuio1` 删除、`pmuio2` 改为 `&vcc3v3_pmu`（LDO_REG6）、`vccio4/6` 改为 `&vcc_3v3`

**修复**：将 DCDC_REG4 重定义为 `vdd_npu`（0.5-1.35V，init 0.9V，suspend-off）。

### 3.3 PMIC 输入供电链错误——IO Domain 拒绝加载

**现象**（日志 `2026-03-27 09:20:40.log`，系统已能完整启动至登录）：

```
rockchip-iodomain fdc20000.syscon:io-domains: 5000000 uV is too high. May damage SoC!
rockchip-iodomain fdc20000.syscon:io-domains: probe with driver rockchip-iodomain failed with error -22
```

IO Domain 驱动查询 `vccio4/5/6/7` 供电电压时，沿 regulator 供电链向上追溯得到 5V，触发保护拒绝加载。

**根因**：

RK809 的 SWITCH_REG 是**无源直通开关**，输出电压 = 输入电压。供电链追溯如下：

```
iodomain vccio4-supply → SWITCH_REG1 → vcc9-supply → ???
```

| 项目 | 我们的 DTS | Vendor DTB |
|------|-----------|------------|
| vcc1~9-supply | `&vcc_sys`（5V） | `&vcc3v3_sys`（3.3V） |
| SWITCH_REG1 输出 | 5V（直通） | 3.3V（直通） |

Vendor DTB 中 PMIC 的输入源是一个 `vcc3v3_sys` 固定稳压器（3.3V），而非系统 5V。

**修复**：
1. 新增 `vcc3v3_sys` 固定稳压器节点（3.3V，`vin-supply = <&vcc_sys>`）
2. PMIC vcc1~9-supply 全部改为 `&vcc3v3_sys`

## 4. 经验教训

### 规则 1：PMIC 每一路输出的功能必须与硬件一致

Regulator 的 `regulator-name` 和电压范围不是"起个名字"，而是告诉内核这路输出**物理上能做什么**。名称错误 → 电压范围错误 → 内核强行设定超出范围的电压 → 硬件保护关机。

### 规则 2：SWITCH 类型 regulator 的电压取决于输入源

SWITCH_REG 没有自己的电压设定能力，是纯开关。内核通过 `vin-supply` 链条向上追溯获取电压值。如果链条顶端的固定稳压器电压标注错误（如 5V vs 3.3V），所有下游 consumer 看到的电压都是错的。

### 规则 3：`regulator-initial-mode` 不能盲目复制

不是所有 DCDC 通道都支持 PWM/Auto 模式切换。RK809 的 DCDC5 硬件上不支持，添加此属性会导致整个 PMIC 驱动 probe 失败——不仅仅是 DCDC5 一路，而是**所有 16 路输出全部不可用**。

### 规则 4：没有原理图时，vendor DTB 是最可靠的参考

从运行中的原厂系统导出 `/sys/firmware/fdt`，反编译后逐项对比，可以发现几乎所有 regulator 配置错误。这比猜测或搜索公版设计要可靠得多。

### 规则 5：电源问题具有级联遮蔽效应

三个问题按严重程度递减：probe 失败 → 电压越限崩溃 → IO domain 拒绝加载。前一个问题修复后，系统才能走得更远，暴露下一个问题。因此**每次只能修一层，重启验证后再诊断下一层**。

## 附录 A：修复前后关键日志对比

### A.1 问题 3.1 — PMIC 驱动 probe 失败

**修复前**（`2026-03-27 08:06:05.log`，2185 行，多次重启循环）：
```
[    0.617528] rk808-regulator rk808-regulator.2.auto: error -EINVAL: failed to register 4 regulator
...
[    3.292292] Waiting for root device PARTUUID=8d3d53e3-...
              （根文件系统永远找不到，反复重启）
```

**修复后**（`2026-03-27 08:52:53.log`）：
```
[    0.517579] fan53555-regulator 0-001c: FAN53555 Option[12] Rev[15] Detected!
              （PMIC 驱动 probe 成功，无 -EINVAL 错误）
              （但随后触发 3.2 的崩溃）
```

### A.2 问题 3.2 — 电压越限崩溃

**修复前**（`2026-03-27 08:52:53.log`，1004 行，含两次重启）：
```
[    0.579536] vcc_3v3_pmu: Bringing 500000uV into 3300000-3300000uV
              （此行之后立即重启，无后续输出）
```

**修复后**（`2026-03-27 09:20:40.log`）：
```
[    0.613500] vdda0v9_image: Bringing 600000uV into 900000-900000uV
[    0.627794] vccio_acodec: Bringing 3300000uV into 3000000-3000000uV
[    0.650432] vcca1v8_image: Bringing 600000uV into 1800000-1800000uV
[    0.667259] input: rk805 pwrkey as /devices/.../input/input0
              （所有 regulator 正常 bring-up，系统继续启动）
              （但触发 3.3 的 iodomain 报错）
```

### A.3 问题 3.3 — IO Domain 拒绝加载

**修复前**（`2026-03-27 09:20:40.log`）：
```
[    0.847249] rockchip-iodomain fdc20000.syscon:io-domains: 5000000 uV is too high. May damage SoC!
[    0.848249] rockchip-iodomain fdc20000.syscon:io-domains: probe with driver rockchip-iodomain failed with error -22
```

**修复后**（`2026-03-27 09:41:29.log`）：
```
              （无任何 iodomain 相关错误信息，驱动正常加载）
```

## 附录 B：RK809 Regulator 完整对照表

以下为 vendor DTB 与最终修复后 DTS 的逐项对比。

| Regulator | Vendor DTB name | Vendor 电压范围 | 我们最终 DTS | initial-mode | suspend 状态 |
|-----------|----------------|----------------|-------------|-------------|-------------|
| DCDC_REG1 | vdd_logic | 0.5V - 1.35V, init 0.9V | vdd_logic | 0x2 (PWM) | off |
| DCDC_REG2 | vdd_gpu | 0.5V - 1.35V, init 0.9V | vdd_gpu | 0x2 (PWM) | off |
| DCDC_REG3 | vcc_ddr | 无 min/max（由 DDR 控制器管理） | vcc_ddr | 0x2 (PWM) | on |
| DCDC_REG4 | **vdd_npu** | **0.5V - 1.35V**, init 0.9V | vdd_npu | 0x2 (PWM) | off |
| DCDC_REG5 | vcc_1v8 | 1.8V 固定 | vcc_1v8 | **无** | off |
| LDO_REG1 | vdda0v9_image | 0.9V 固定 | vdda0v9_image | — | off |
| LDO_REG2 | vdda_0v9 | 0.9V 固定 | vdda_0v9 | — | off |
| LDO_REG3 | vdda0v9_pmu | 0.9V 固定 | vdda0v9_pmu | — | on (0.9V) |
| LDO_REG4 | vccio_acodec | **3.0V** 固定 | vccio_acodec | — | off |
| LDO_REG5 | vccio_sd | 1.8V - 3.3V | vccio_sd | — | off |
| LDO_REG6 | vcc3v3_pmu | 3.3V 固定 | vcc3v3_pmu | — | on (3.3V) |
| LDO_REG7 | vcca_1v8 | 1.8V 固定 | vcca_1v8 | — | off |
| LDO_REG8 | vcca1v8_pmu | 1.8V 固定 | vcca1v8_pmu | — | on (1.8V) |
| LDO_REG9 | vcca1v8_image | 1.8V 固定 | vcca1v8_image | — | off |
| SWITCH_REG1 | vcc_3v3 | 无电压设定（直通） | vcc_3v3 | — | off |
| SWITCH_REG2 | vcc3v3_sd | 无电压设定（直通） | vcc3v3_sd | — | off |

### 供电链拓扑

```
DC 输入 (USB-C/Battery)
  └─ vcc_sys (5V, regulator-fixed)
       ├─ vcc3v3_sys (3.3V, regulator-fixed, vin-supply = vcc_sys)
       │    └─ RK809 PMIC (vcc1~9-supply = vcc3v3_sys)
       │         ├─ DCDC1~5, LDO1~9, SWITCH1~2 (16 路输出)
       │         └─ SWITCH_REG1 (vcc_3v3, 3.3V 直通)
       │              └─ IO Domain: vccio4, vccio5, vccio6, vccio7
       └─ TCS4525 (vdd_cpu, 0.7V-1.39V, vin-supply = vcc_sys)
```

### pmu_io_domains 供电映射

| IO Domain | Vendor DTB phandle | 对应 Regulator | 电压 |
|-----------|-------------------|---------------|------|
| pmuio2 | 0x30 | LDO_REG6 (vcc3v3_pmu) | 3.3V |
| vccio1 | 0x31 | LDO_REG4 (vccio_acodec) | 3.0V |
| vccio3 | 0x32 | LDO_REG5 (vccio_sd) | 1.8V-3.3V |
| vccio4 | 0x33 | SWITCH_REG1 (vcc_3v3) | 3.3V |
| vccio5 | 0x33 | SWITCH_REG1 (vcc_3v3) | 3.3V |
| vccio6 | 0x33 | SWITCH_REG1 (vcc_3v3) | 3.3V |
| vccio7 | 0x33 | SWITCH_REG1 (vcc_3v3) | 3.3V |

