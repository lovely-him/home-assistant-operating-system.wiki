# USB 接口测试方法

> 记录日期：2026-03-25  
> 适用系统：HAOS（Home Assistant Operating System）  
> 文档定位：通用 USB 接口验证方法，适用于任何运行 HAOS 的嵌入式板级设备  

---

## 1. 前提条件

### 1.1 串口访问环境

本文档的所有操作通过串口终端在目标设备上执行。串口连接的建立方式参见：

- 技能文档：`.claude/skills/serial-terminal/SKILL.md`
- 设备配置文件：`.claude/skills/serial-terminal/devices/<board>.yaml`

本文档不重复描述串口连接流程，默认读者已可通过串口进入目标设备的 shell 提示符。

### 1.2 系统工具要求

目标设备需具备以下命令（HAOS 默认满足）：

| 命令 | 所属工具 | HAOS 是否默认可用 |
|------|---------|----------------|
| `lsusb` | usbutils | ✅ |
| `lsblk` | util-linux | ✅ |
| `dmesg` | kmod / kernel | ✅ |

### 1.3 测试设备要求

- 准备 **1 个 USB 设备**，在各口之间轮流插拔
- **使用同一个设备逐口测试**，而非每口用不同设备——这是控制变量原则，排除设备本身差异对结果的干扰
- 测试设备类型不限（USB 存储、CDC ACM 串口设备、HUB 等均可），但需确认所用设备类型，因为不同类型设备产生的内核事件和设备节点有所不同（详见第 4 节）

---

## 2. 测试命令速查

本节只说明各命令的用途和推荐用法，不涉及如何判断结果（判读标准见第 4 节）。

### 2.1 lsusb — 枚举 USB 总线及设备

```bash
lsusb
```

输出当前所有 USB 总线（Bus）以及连接的设备。每行格式为：

```
Bus <N> Device <M>: ID <vendorId>:<productId> <描述>
```

- 无外接设备时，只显示各 Host Controller 自身（`1d6b:0001/0002/0003`）
- 有外接设备时，新增对应行

### 2.2 lsblk — 检查块设备

```bash
lsblk
```

显示系统中所有块设备（磁盘、分区）及挂载点。

- USB 存储设备（U 盘、移动硬盘）插入后会新增 `sdX` 条目
- 非存储类 USB 设备（串口、HID 等）不会产生块设备，`lsblk` 输出无变化——**无变化本身即为预期结果，需记录以佐证设备类型判断正确**

### 2.3 dmesg — 内核热插拔事件

推荐过滤命令，只看 USB 相关事件：

```bash
dmesg | grep -E "usb|ttyACM|cdc_acm|scsi|sd[a-z]" | tail -30
```

- `usb`：覆盖设备枚举、connect/disconnect 事件
- `ttyACM|cdc_acm`：CDC ACM 串口类设备驱动绑定
- `scsi|sd[a-z]`：USB 存储设备驱动绑定

> **注意**：`dmesg | tail -N` 在设备长时间运行后可能混入旧事件。推荐在建立基线时记录最后一行的时间戳（见第 3.1 节），后续只关注该时间点之后的行。

---

## 3. 标准测试流程

### 3.1 建立空载基线

确保所有 USB 口均为空载（无任何外接设备），执行以下三条命令并**完整保存输出**：

```bash
lsusb
lsblk
dmesg | grep -E "usb|ttyACM|cdc_acm|scsi|sd[a-z]" | tail -5
```

同时记录当前 dmesg 的最后一行时间戳，格式为 `[<秒数>.<微秒>]`，例如 `[1430.656998]`。后续所有 dmesg 事件只关注时间戳大于此值的行。

基线的作用：
- `lsusb` 基线确认控制器数量和类型，用于对比发现新增设备
- `lsblk` 基线记录现有块设备，用于对比是否新增存储节点
- dmesg 时间戳标记测试起点，避免旧事件干扰

### 3.2 逐口测试循环

对每个 USB 口，按以下顺序执行：

**步骤 1 — 插入设备**

将测试设备插入当前待测 USB 口，等待约 2 秒让系统完成枚举。

**步骤 2 — 执行检查命令序列**

```bash
lsusb
lsblk
dmesg | grep -E "usb|ttyACM|cdc_acm|scsi|sd[a-z]" | tail -20
```

三条命令均需执行，输出与基线对比（判读标准见第 4 节）。

**步骤 3 — 拔出设备**

拔出设备后，执行：

```bash
dmesg | grep "disconnect" | tail -5
```

确认出现 `USB disconnect` 事件，对应刚才插入的设备编号。

**步骤 4 — 移至下一个口**

重复步骤 1～3，直到所有口测试完毕。

### 3.3 恢复基线确认

所有口测试完成、所有设备拔出后，重新执行：

```bash
lsusb
```

输出应与 3.1 节的空载基线完全一致（行数相同、无残留设备条目），确认系统状态复原。

---

## 4. 结果判读标准

### 4.1 设备识别成功

**判断依据（满足以下全部）**：
- `lsusb` 输出新增一行，包含正确的 `idVendor:idProduct` 和设备描述
- dmesg 出现 `New USB device found` 行，且 `idVendor/idProduct` 与 `lsusb` 一致
- dmesg 中**没有持续性错误**（如 `device not accepting address` 多次循环而无后续成功）

**正常现象（不视为失败）**：
- xHCI 控制器的首次枚举出现 `Device not responding to setup address` + `WARN: invalid context state`，随后自动重试并成功——这是 xHCI slot/context 状态机的正常重试行为，不代表硬件故障
- OHCI 控制器通常直接一次枚举成功（Full-Speed 设备与 OHCI 原生兼容），若出现上述重试则需注意

### 4.2 驱动绑定成功

根据设备类型，确认对应驱动的绑定日志：

| 设备类型 | 预期 dmesg 关键字 | 产生的设备节点 |
|---------|-----------------|-------------|
| CDC ACM 串口（如 ZBT-2）| `cdc_acm X-Y:1.0: ttyACMN: USB ACM device` | `/dev/ttyACMN` |
| USB 存储（U 盘） | `scsi ... Attached SCSI removable disk` | `/dev/sdX` |
| USB HID（键鼠） | `input: ... as /devices/.../input/inputN` | `/dev/inputN` |

驱动绑定成功是功能可用的必要条件，仅设备识别而无驱动绑定视为不完整。

### 4.3 块设备变化判读

- **USB 存储设备**：`lsblk` 应新增 `sdX` 条目，确认有正确的容量和分区（如有）
- **非存储类设备**：`lsblk` 输出与基线**完全相同**，无变化即为预期结果，说明设备类型判断正确

### 4.4 拔出事件确认

- dmesg 应出现 `USB disconnect, device number N`，且设备编号（`N`）与插入时一致
- 拔出后 `lsusb` 不再显示该设备条目

---

## 5. 板级测试记录模板

为新板级执行测试后，复制以下模板填写，另存为本节的一个子章节或单独文档（参考第 6 节示例格式）。

### 5.1 测试环境信息

| 项目 | 内容 |
|------|------|
| 板级名称 | |
| SoC 型号 | |
| HAOS 版本 | |
| 内核版本 | |
| 测试日期 | |
| 测试设备 | （厂商、型号、idVendor:idProduct） |
| 设备类型 | （CDC ACM / 存储 / HID / 其他） |

### 5.2 空载基线

```
# lsusb 基线输出（粘贴完整输出）

# dmesg 基线时间戳（最后一行的 [秒数] 值）
基线时间戳：[          ]
```

### 5.3 逐口测试结果

| USB口编号 | Bus | 控制器类型 | lsusb 新增条目 | 驱动绑定节点 | lsblk 变化 | 拔出事件 | 结论 |
|----------|-----|-----------|--------------|------------|----------|---------|------|
| 口 1 | | | | | | | |
| 口 2 | | | | | | | |
| 口 3 | | | | | | | |
| 口 4 | | | | | | | |
| 口 N | | | | | | | |

**结论说明**：

- ✅ 正常：识别成功 + 驱动绑定成功 + 拔出事件正常
- ⚠️ 警告：识别成功但有异常重试或延迟，需备注
- ❌ 失败：未出现新增 lsusb 条目，或驱动绑定失败

### 5.4 总体结论

```
测试通过口数：__ / __
xHCI 口：口编号 ______
OHCI 口：口编号 ______
EHCI 口：口编号 ______
备注：
```

---

## 6. 示例：Radxa ROCK 3C

本节为按第 5 节模板填写的完整测试记录，供参考。

### 6.1 测试环境信息

| 项目 | 内容 |
|------|------|
| 板级名称 | Radxa ROCK 3C |
| SoC 型号 | Rockchip RK3566 |
| HAOS 版本 | 17.1 |
| 内核版本 | Linux 6.12.67-haos |
| 测试日期 | 2026-03-25 |
| 测试设备 | Nabu Casa ZBT-2（`303a:831a`） |
| 设备类型 | CDC ACM 串口（Zigbee/Thread 协调器） |

### 6.2 空载基线

```
Bus 005 Device 001: ID 1d6b:0002 Linux 6.12.67-haos ehci_hcd EHCI Host Controller
Bus 003 Device 001: ID 1d6b:0002 Linux 6.12.67-haos ehci_hcd EHCI Host Controller
Bus 001 Device 001: ID 1d6b:0002 Linux 6.12.67-haos xhci-hcd xHCI Host Controller
Bus 006 Device 001: ID 1d6b:0002 Linux 6.12.67-haos xhci-hcd xHCI Host Controller
Bus 004 Device 001: ID 1d6b:0001 Linux 6.12.67-haos ohci_hcd Generic Platform OHCI controller
Bus 002 Device 001: ID 1d6b:0001 Linux 6.12.67-haos ohci_hcd Generic Platform OHCI controller
Bus 007 Device 001: ID 1d6b:0003 Linux 6.12.67-haos xhci-hcd xHCI Host Controller

基线时间戳：[1431.237026]
```

共 7 个 Host Controller：3×xHCI + 2×EHCI + 2×OHCI。

### 6.3 逐口测试结果

| USB口 | Bus | 控制器类型 | lsusb 新增条目 | 驱动绑定节点 | lsblk 变化 | 拔出事件 | 结论 |
|-------|-----|-----------|--------------|------------|----------|---------|------|
| 口 1 | Bus 001 | xHCI | `303a:831a Nabu Casa ZBT-2` | `/dev/ttyACM0` | 无（预期） | ✅ `usb 1-1: USB disconnect` | ✅ |
| 口 2 | Bus 006 | xHCI | `303a:831a Nabu Casa ZBT-2` | `/dev/ttyACM0` | 无（预期） | ✅ `usb 6-1: USB disconnect` | ✅ |
| 口 3 | Bus 002 | OHCI | `303a:831a Nabu Casa ZBT-2` | `/dev/ttyACM0` | 无（预期） | ✅ `usb 2-1: USB disconnect` | ✅ |
| 口 4 | Bus 004 | OHCI | `303a:831a Nabu Casa ZBT-2` | `/dev/ttyACM0` | 无（预期） | ✅ `usb 4-1: USB disconnect` | ✅ |

**备注**：
- 口1、口2（xHCI）枚举时出现一次 `Device not responding to setup address` 后自动重试成功，属正常现象（见第 4.1 节）
- 口3、口4（OHCI）枚举直接一次成功，无重试

### 6.4 总体结论

```
测试通过口数：4 / 4
xHCI 口：口1（Bus 001）、口2（Bus 006）
OHCI 口：口3（Bus 002）、口4（Bus 004）
EHCI 口：无实体外接口（Bus 003、005 为内部控制器）
备注：4 个 USB 口全部正常，热插拔事件响应正确，cdc_acm 驱动自动加载/卸载无异常
```





