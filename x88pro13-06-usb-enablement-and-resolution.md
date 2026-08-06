# X88Pro13 USB 功能启用与问题解决

> 日期：2026-03-04
> 板型：X88Pro13 TV Box (RK3528)
> 内核版本：Linux 6.18.13

## 1. 问题背景

X88Pro13 TV Box 基于 Rockchip RK3528 SoC，板载两个 USB Type-A 接口。初始状态下，USB 功能未启用，需要通过内核配置和设备树配置来启用 USB host 功能。

### 硬件配置

**USB 口 1（4 引脚）**：
- 物理位置：烧录口/OTG 口
- 引脚：VCC, D-, D+, GND（无 ID 引脚）
- 控制器：DWC3/xHCI (fe500000.usb)
- PHY：u2phy_otg (Rockchip Inno USB2 PHY)

**USB 口 2（9 引脚）**：
- 物理位置：标准 USB 口
- 控制器：EHCI (ff100000.usb) + OHCI (ff140000.usb)
- PHY：u2phy_host

### 目标

启用两个 USB 口作为 host 模式，支持连接 U 盘、键盘等 USB 设备。

## 2. 硬件分析

### 2.1 USB 控制器对比

| 特性 | USB 口 1 (DWC3/xHCI) | USB 口 2 (EHCI/OHCI) |
|------|---------------------|---------------------|
| **控制器地址** | fe500000.usb | ff100000.usb / ff140000.usb |
| **控制器类型** | DWC3 (Dual-Role) | EHCI (USB 2.0) + OHCI (USB 1.1) |
| **PHY** | u2phy_otg | u2phy_host |
| **支持模式** | Host / Device / OTG | Host only |
| **USB 速度** | High-speed (480 Mbps) | High-speed (480 Mbps) / Full-speed (12 Mbps) |
| **引脚数** | 4 (无 ID 引脚) | 9 |

### 2.2 DWC3 控制器特性

DWC3 (DesignWare USB3) 是 Synopsys 的 USB 控制器 IP，支持：
- **Dual-Role Device (DRD)**：可配置为 host、device 或 OTG 模式
- **dr_mode 配置选项**：
  - `host`：固定 host 模式
  - `peripheral`：固定 device 模式
  - `otg`：OTG 模式（需要 ID 引脚或软件 Role Switch）

### 2.3 4 引脚 USB 的限制

USB 口 1 只有 4 个引脚（VCC/D-/D+/GND），缺少 ID 引脚：
- **标准 OTG**：需要 5 引脚（包含 ID 引脚）来自动检测角色
- **4 引脚方案**：
  - 可以通过软件 Role Switch 手动切换角色
  - 或者固定配置为 host 或 device 模式
  - 无法通过硬件自动检测和切换角色

## 3. 遇到的问题

### 3.1 问题现象

**USB 口 1（DWC3）无法识别设备**：
- 插入 U 盘后无任何反应
- `lsusb` 命令看不到设备
- `dmesg` 无设备插入日志

**USB 口 2（EHCI/OHCI）正常工作**：
- 可以正常识别 U 盘
- 设备出现在 Bus 003（EHCI）

### 3.2 问题分析

通过串口调试和内核日志分析，发现：

**根本原因**：USB 口 1 的 PHY 和控制器未在设备树中启用。

**具体表现**：
1. `u2phy_otg` PHY 节点未启用（`status = "disabled"`）
2. `usb_host0_xhci` 控制器节点未配置
3. 内核日志中没有 DWC3 控制器的初始化信息

**为什么 USB 口 2 能工作**：
- EHCI/OHCI 控制器在上游 RK3528 设备树中已有基本配置
- 只需要在板级 DTS 中启用即可（`status = "okay"`）

## 4. 解决方案

### 4.1 内核配置调整 (kernel.config)

在 `buildroot-external/board/rk3528_tvbox_x88pro13/kernel.config` 中添加必要的驱动支持：

```diff
 # RK3528 USB (DWC3 + Inno USB2 PHY)
+CONFIG_USB_XHCI_HCD=y
+CONFIG_USB_XHCI_PLATFORM=y
 CONFIG_USB_DWC3=y
+CONFIG_USB_DWC3_DUAL_ROLE=y
 CONFIG_USB_DWC3_OF_SIMPLE=y
 CONFIG_PHY_ROCKCHIP_INNO_USB2=y
+# USB Gadget support for OTG
+CONFIG_USB_GADGET=y
+CONFIG_USB_CONFIGFS=y
+CONFIG_USB_CONFIGFS_MASS_STORAGE=y
```

**配置说明**：

| 配置项 | 作用 | 为什么需要 |
|--------|------|-----------|
| `CONFIG_USB_XHCI_HCD` | xHCI 主机控制器驱动 | DWC3 工作在 host 模式时需要 xHCI 驱动 |
| `CONFIG_USB_XHCI_PLATFORM` | 平台设备 xHCI 支持 | RK3528 的 DWC3 是平台设备，不是 PCI 设备 |
| `CONFIG_USB_DWC3_DUAL_ROLE` | DWC3 双角色支持 | 启用 DRD 功能，支持 host/device 模式切换 |
| `CONFIG_USB_GADGET` | USB Gadget 框架 | 为将来可能的 device 模式预留支持 |
| `CONFIG_USB_CONFIGFS` | ConfigFS Gadget | 通过 ConfigFS 配置 USB Gadget 功能 |
| `CONFIG_USB_CONFIGFS_MASS_STORAGE` | Mass Storage Gadget | 支持将设备作为 USB 存储设备 |

**注意**：虽然启用了 Gadget 相关配置，但当前 DTS 配置为固定 host 模式，这些配置为将来可能的需求预留。

### 4.2 设备树配置 (DTS)

在 `buildroot-external/board/rk3528_tvbox_x88pro13/patches/linux/0001-arm64-dts-rockchip-Add-X88Pro13-board.patch` 中添加：

#### 4.2.1 启用 USB2 PHY OTG 端口

```dts
&u2phy_otg {
	status = "okay";
};
```

**说明**：
- `u2phy_otg` 是 Rockchip Inno USB2 PHY 的 OTG 端口
- 必须启用 PHY 才能让 USB 控制器正常工作
- PHY 负责 USB 信号的物理层处理

#### 4.2.2 配置 DWC3/xHCI 控制器

```dts
&usb_host0_xhci {
	dr_mode = "host";
	maximum-speed = "high-speed";
	phys = <&u2phy_otg>;
	phy-names = "usb2-phy";
	status = "okay";
};
```

**配置说明**：

| 属性 | 值 | 说明 |
|------|-----|------|
| `dr_mode` | `"host"` | 固定为 host 模式，不使用 OTG 动态切换 |
| `maximum-speed` | `"high-speed"` | 限制为 USB 2.0 高速模式（480 Mbps） |
| `phys` | `<&u2phy_otg>` | 指定使用的 PHY |
| `phy-names` | `"usb2-phy"` | PHY 的名称标识 |
| `status` | `"okay"` | 启用该控制器 |

### 4.3 为什么选择固定 host 模式

**技术原因**：
1. **硬件限制**：USB 口 1 只有 4 个引脚，没有 ID 引脚
2. **使用场景**：主要用途是连接 U 盘、键盘等外设，不需要 device 模式
3. **简化配置**：固定 host 模式避免了 Role Switch 和 extcon 同步的复杂性

**放弃的方案**：
- 最初尝试使用 USB Role Switch 实现动态切换
- 遇到问题：DWC3 Role Switch 不会更新 Rockchip PHY 的 extcon 状态
- PHY 的 OTG 状态机依赖 extcon 状态，导致 PHY 运行充电器检测而非 host 模式
- 解决该问题需要修改内核驱动，复杂度高

**最终方案**：
- 将 `dr_mode` 设置为 `"host"`，DWC3 直接工作在 host 模式
- PHY 不运行充电器检测，直接进入 host 状态
- 简单可靠，满足实际使用需求

## 5. 验证结果

### 5.1 系统信息

```bash
# uname -a
Linux homeassistant 6.18.13-haos #1 SMP PREEMPT Wed Mar  4 04:19:13 UTC 2026 aarch64 HAOS
```

### 5.2 USB 控制器状态

```bash
# lsusb
Bus 003 Device 001: ID 1d6b:0002 Linux 6.18.13-haos ehci_hcd EHCI Host Controller
Bus 001 Device 001: ID 1d6b:0002 Linux 6.18.13-haos xhci-hcd xHCI Host Controller
Bus 004 Device 001: ID 1d6b:0001 Linux 6.18.13-haos ohci_hcd Generic Platform OHCI controller
Bus 002 Device 001: ID 1d6b:0003 Linux 6.18.13-haos xhci-hcd xHCI Host Controller
```

**说明**：
- **Bus 001/002**：xHCI 控制器（USB 口 1，DWC3）
- **Bus 003**：EHCI 控制器（USB 口 2）
- **Bus 004**：OHCI 控制器（USB 口 2，低速设备）

### 5.3 USB 设备识别测试

#### 测试 1：USB 口 1（DWC3/xHCI）

```bash
# 插入 Kingston DataTraveler 3.0 U 盘
# dmesg | tail -10
[  341.365818] usb 1-1: new high-speed USB device number 2 using xhci-hcd
[  341.523873] usb 1-1: New USB device found, idVendor=0951, idProduct=1666
[  341.523904] usb 1-1: Product: DataTraveler 3.0
[  341.523917] usb 1-1: Manufacturer: Kingston
[  341.525382] usb-storage 1-1:1.0: USB Mass Storage device detected
[  341.526431] scsi host0: usb-storage 1-1:1.0

# lsusb
Bus 001 Device 003: ID 0951:1666 Kingston DataTraveler 3.0

# ls -la /dev/sd*
brw-rw----    1 root     disk        8,   0 Jun 25 17:23 /dev/sda
brw-rw----    1 root     disk        8,   1 Jun 25 17:23 /dev/sda1
```

**结果**：✅ 正常识别，工作在 high-speed 模式（480 Mbps）

#### 测试 2：USB 口 2（EHCI）

```bash
# 将 U 盘插入 USB 口 2
# dmesg | tail -5
[  653.155767] usb 3-1: new high-speed USB device number 2 using ehci-platform
[  653.331113] usb 3-1: New USB device found, idVendor=0951, idProduct=1666
[  653.333207] usb-storage 3-1:1.0: USB Mass Storage device detected

# lsusb
Bus 003 Device 002: ID 0951:1666 Kingston DataTraveler 3.0
```

**结果**：✅ 正常识别，工作在 high-speed 模式（480 Mbps）

### 5.4 热插拔测试

从内核日志可以看到完整的热插拔过程：

```
[  341.365818] usb 1-1: new high-speed USB device number 2 using xhci-hcd
[  348.079392] usb 1-1: USB disconnect, device number 2
[  365.995799] usb 1-1: new high-speed USB device number 3 using xhci-hcd
```

**结果**：✅ 热插拔功能正常

### 5.5 功能验证总结

| 功能 | USB 口 1 (xHCI) | USB 口 2 (EHCI) | 状态 |
|------|----------------|----------------|------|
| 设备识别 | ✅ | ✅ | 正常 |
| 热插拔 | ✅ | ✅ | 正常 |
| 块设备创建 | ✅ | ✅ | 正常 |
| USB 2.0 高速 | ✅ (480 Mbps) | ✅ (480 Mbps) | 正常 |
| Mass Storage | ✅ | ✅ | 正常 |

## 6. 技术说明

### 6.1 关于 OTG 功能

**当前配置**：
- USB 口 1 配置为固定 host 模式（`dr_mode = "host"`）
- 不支持动态角色切换

**如果需要 device 模式**：

可以将 USB 口 1 配置为固定 device 模式，让 PC 通过 USB 读取 X88Pro13 的存储：

```dts
&usb_host0_xhci {
	dr_mode = "peripheral";  // 改为 device 模式
	maximum-speed = "high-speed";
	phys = <&u2phy_otg>;
	phy-names = "usb2-phy";
	status = "okay";
};
```

然后通过 ConfigFS 配置 USB Mass Storage Gadget：

```bash
# 挂载 configfs
mount -t configfs none /sys/kernel/config

# 创建 gadget
cd /sys/kernel/config/usb_gadget
mkdir g1
cd g1

# 配置设备描述符
echo 0x1d6b > idVendor   # Linux Foundation
echo 0x0104 > idProduct  # Multifunction Composite Gadget
mkdir strings/0x409
echo "0123456789" > strings/0x409/serialnumber
echo "X88Pro13" > strings/0x409/manufacturer
echo "Mass Storage" > strings/0x409/product

# 配置 Mass Storage 功能
mkdir functions/mass_storage.0
echo /dev/mmcblk0p1 > functions/mass_storage.0/lun.0/file

# 创建配置
mkdir configs/c.1
ln -s functions/mass_storage.0 configs/c.1/

# 绑定到 UDC
ls /sys/class/udc > UDC
```

**限制**：
- 固定 device 模式后，USB 口 1 无法连接 U 盘等设备
- 需要在 host 和 device 模式之间选择一个

### 6.2 为什么不使用动态 OTG

**硬件限制**：
- USB 口 1 只有 4 个引脚，没有 ID 引脚
- 无法通过硬件自动检测 OTG 角色

**软件方案的复杂性**：
- 可以使用 USB Role Switch 手动切换角色
- 但 Rockchip PHY 的 OTG 状态机依赖 extcon 框架
- DWC3 Role Switch 不会自动更新 PHY 的 extcon 状态
- 需要修改内核驱动来同步 Role Switch 和 extcon

**实际需求**：
- X88Pro13 主要用途是作为 Home Assistant 服务器
- USB 口主要用于连接外设（U 盘、键盘等）
- 不需要频繁切换 host/device 模式
- 固定 host 模式满足实际使用需求

### 6.3 USB 口 2 的特性

**9 引脚接口**：
- 可能是 USB 3.0 Micro-B（9 针）或特殊扩展接口
- 但控制器是 EHCI/OHCI，只支持 USB 2.0/1.1
- 额外的引脚可能用于电源或其他信号

**只支持 host 模式**：
- EHCI/OHCI 是纯 host 控制器
- 硬件不支持 device 模式
- 无法让 PC 通过 USB 口 2 读取 X88Pro13 的存储

### 6.4 总结

通过启用 USB2 PHY 和配置 DWC3 控制器为固定 host 模式，成功启用了 X88Pro13 的两个 USB 口。当前配置：

- ✅ 两个 USB 口都工作在 host 模式
- ✅ 支持 USB 2.0 高速设备（480 Mbps）
- ✅ 支持热插拔
- ✅ 配置简单可靠

如果将来需要 device 模式，可以修改 DTS 配置并使用 USB Gadget 框架，但需要在 host 和 device 模式之间做出选择。
