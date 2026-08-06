# 第七章：内核配置片段机制

**前置阅读**：第六章已介绍设备树如何告知内核硬件拓扑；本章解释内核**驱动程序**是否被编译进内核——两者是独立的控制层面。

---

## 7.1 为什么不用一个巨型 .config？

Linux 内核配置有数千个选项。如果把所有支持平台和功能的配置都写进一个文件，会带来两个问题：

1. **维护困难**：Rockchip 基础配置、HAOS 安全功能、Docker 容器支持，本来属于不同关注点，混在一起难以区分谁负责哪部分。
2. **板间复用差**：如果添加新板卡（如 rock4c），它可以复用除板级选项之外的所有片段，无需重复编写相同内容。

**解决方案**：将配置拆分为多个"片段"（fragment），由构建系统按顺序叠加合并。这就是 `merge_config.sh` 机制。

---

## 7.2 `merge_config.sh` 工作原理

`merge_config.sh` 是 Linux 内核源码树自带的工具，位于 `scripts/kconfig/merge_config.sh`。其核心逻辑：

```
merge_config.sh base.config fragment1.config fragment2.config ...
```

**合并规则**：
- 后面的片段可以覆盖前面片段中的同名选项
- 如果某选项在前面片段中是 `y`，在后面片段中是 `# CONFIG_XXX is not set`，后者获胜
- 最终输出一份完整的 `.config`，然后再运行 `make olddefconfig` 补全所有未明确指定的选项的默认值

**一个简化演示**：

```
# fragment_a.config
CONFIG_CPU_FREQ_DEFAULT_GOV_ONDEMAND=y

# fragment_b.config
# CONFIG_CPU_FREQ_DEFAULT_GOV_ONDEMAND is not set
CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE=y
```

合并后结果：`CPU_FREQ_DEFAULT_GOV_PERFORMANCE=y`，前者被覆盖。

这正是 rock3c `board/rockchips/rk3566_rock3c/kernel.config` 中的做法（详见 7.6 节）。

---

## 7.3 Buildroot 如何调用片段合并

在 `rock3c_defconfig` 中有两处相关配置（第三章已展示完整 defconfig）：

```kconfig
BR2_LINUX_KERNEL_CONFIG_USING_FRAGMENT_FILES=y
BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES="\
    $(BR2_EXTERNAL_HASSOS_PATH)/kernel/v6.12.y/kernel-arm64-rockchip.config \
    $(BR2_EXTERNAL_HASSOS_PATH)/kernel/v6.12.y/hassos.config \
    $(BR2_EXTERNAL_HASSOS_PATH)/kernel/v6.12.y/docker.config \
    $(BR2_EXTERNAL_HASSOS_PATH)/kernel/v6.12.y/device-support.config \
    $(BR2_EXTERNAL_HASSOS_PATH)/kernel/v6.12.y/device-support-wireless.config \
    $(BR2_EXTERNAL_HASSOS_PATH)/board/rockchips/rk3566_rock3c/kernel.config"
```

Buildroot 的 `linux.mk` 在配置阶段：

1. 先用第一个片段生成初始 `.config`
2. 再依次用 `merge_config.sh` 叠加后续每个片段
3. 最后运行 `make olddefconfig` 填充默认值

**`$(BR2_EXTERNAL_HASSOS_PATH)` 变量**由 `buildroot-external/external.desc` 中 `name: HASSOS` 派生（第二章有详细说明），展开为 `buildroot-external/` 的绝对路径。

片段的**顺序决定优先级**：越靠后的片段优先级越高。因此板级片段 `board/rockchips/rk3566_rock3c/kernel.config` 放在最后，确保板级选项最终生效。

---

## 7.4 片段一：`kernel-arm64-rockchip.config`

**文件位置**：`buildroot-external/kernel/v6.12.y/kernel-arm64-rockchip.config`  
**职责**：建立 aarch64 + Rockchip 平台的基础驱动集

### 架构与平台

```kconfig
CONFIG_ARCH_ROCKCHIP=y     # 启用 Rockchip SoC 驱动框架
CONFIG_ARCH_SUNXI=y        # 同时支持全志（共用此片段）
CONFIG_ARCH_TEGRA=y        # 同时支持 Tegra（共用此片段）
CONFIG_ARM64_VA_BITS_48=y  # 48 位虚拟地址空间
CONFIG_COMPAT=y            # 支持运行 32 位 ARM 程序
```

`CONFIG_ARCH_ROCKCHIP=y` 是核心开关，它会使能 `drivers/soc/rockchip/`、`drivers/clk/rockchip/`、`drivers/pinctrl/rockchip/` 等目录下的所有 Rockchip 专用驱动。不开启此项，RK3566 的时钟树、引脚控制、电源管理均无法工作。

### CPU 调频基础

```kconfig
CONFIG_CPU_FREQ=y
CONFIG_CPU_FREQ_DEFAULT_GOV_ONDEMAND=y   # 默认按需调频
CONFIG_CPU_FREQ_GOV_POWERSAVE=y
CONFIG_CPU_FREQ_GOV_SCHEDUTIL=y
CONFIG_CPUFREQ_DT=y                       # 从设备树读取频率表
```

这里将调频默认策略设定为 `ondemand`（按需），但板级片段会覆盖为 `performance`（见 7.6 节，有具体原因说明）。

### 调度与实时性

```kconfig
CONFIG_PREEMPT=y           # 完全可抢占内核
CONFIG_NR_CPUS=8           # 最多支持 8 核（RK3566 是 4 核，预留余量）
CONFIG_HZ_100=y            # 定时器 100Hz，降低调度开销
CONFIG_SCHED_MC=y          # 多核调度优化
CONFIG_SCHED_CLUSTER=y     # 大小核感知调度
```

`CONFIG_PREEMPT=y` 使调度延迟更低，对响应式家庭自动化系统有益。

### BPF 支持

```kconfig
CONFIG_BPF_SYSCALL=y
CONFIG_BPF_JIT=y
```

BPF（Berkeley Packet Filter）是 Docker 网络过滤和系统调用审计的基础，与 docker.config 中的网络过滤共同工作。

---

## 7.5 片段二：`hassos.config`

**文件位置**：`buildroot-external/kernel/v6.12.y/hassos.config`  
**职责**：定义 HAOS 操作系统层面的核心特性

### 版本标识

```kconfig
CONFIG_LOCALVERSION="-haos"
```

这将影响 `uname -r` 的输出，使其显示为 `6.12.67-haos` 而非纯版本号。HAOS 构建脚本在 `post-build.sh` 中会检查内核版本字符串。

### 根文件系统与压缩

```kconfig
CONFIG_EROFS_FS=y
CONFIG_EROFS_FS_ZIP_LZMA=y  # EROFS 支持 LZMA 解压（对应 genimage 的 LZ4HC 压缩）
CONFIG_SQUASHFS=y
CONFIG_SQUASHFS_LZ4=y
CONFIG_EXT4_FS=y
CONFIG_VFAT_FS=y
```

EROFS 是 HAOS 的只读根分区文件系统（`system0`/`system1` 分区）。`CONFIG_EROFS_FS=y` 是内核必须编译进去的选项，否则根本无法挂载根分区，系统不能启动。

### 内存压缩

```kconfig
CONFIG_ZRAM=y
CONFIG_ZRAM_BACKEND_LZ4=y   # ZRAM 使用 LZ4 算法
CONFIG_ZSWAP=y
CONFIG_ZSWAP_DEFAULT_ON=y
CONFIG_ZSWAP_COMPRESSOR_DEFAULT_LZ4=y
CONFIG_ZSMALLOC=y
```

HAOS 采用 ZRAM 作为临时文件系统（`/tmp`、写时复制层），用压缩内存代替 swap 分区。Rock3C 搭载 LPDDR4 内存，LZ4 算法压缩/解压速度远快于内存带宽，实际可用内存会增加。

### 内存页面回收

```kconfig
CONFIG_LRU_GEN=y
CONFIG_LRU_GEN_ENABLED=y    # 默认启用多代 LRU
```

Multi-Gen LRU（MGLRU）是 Linux 5.18 引入的新一代页面回收算法，对工作负载集中、内存受限设备（如嵌入式 SBC）的内存利用率提升明显，Google 已在 Android 中大量使用。

### 安全：AppArmor

```kconfig
CONFIG_SECURITY=y
CONFIG_SECURITY_APPARMOR=y
CONFIG_DEFAULT_SECURITY_APPARMOR=y
CONFIG_LSM="apparmor"
CONFIG_AUDIT=y
CONFIG_SECCOMP=y
CONFIG_SECCOMP_FILTER=y
```

AppArmor 是 HAOS 的主要 MAC（强制访问控制）机制，用于限制 Home Assistant 各进程的权限。`CONFIG_DEFAULT_SECURITY_APPARMOR=y` 确保内核启动时默认激活 AppArmor，无需额外内核参数。

### dm-verity 完整性校验

```kconfig
CONFIG_DM_VERITY=y
```

`dm-verity` 为只读块设备提供哈希树完整性验证，确保根文件系统在运行时不被篡改，是 HAOS 安全模型的重要组成部分。

---

## 7.6 片段三：`docker.config`

**文件位置**：`buildroot-external/kernel/v6.12.y/docker.config`  
**职责**：为 Docker 容器引擎提供所需的内核特性

### 控制组（cgroups）

```kconfig
CONFIG_CGROUPS=y
CONFIG_MEMCG=y              # 内存控制组
CONFIG_BLK_CGROUP=y         # 块设备 I/O 控制组
CONFIG_CGROUP_SCHED=y       # CPU 调度控制组
CONFIG_CGROUP_PIDS=y        # 进程数量限制
CONFIG_CGROUP_FREEZER=y     # 进程冻结（docker pause）
CONFIG_CGROUP_DEVICE=y      # 设备访问控制
CONFIG_CPUSETS=y            # CPU 集合绑定（docker --cpuset-cpus）
CONFIG_BLK_DEV_THROTTLING=y # 磁盘 I/O 限速
```

Docker 使用 cgroups v1/v2 实现容器资源隔离。每个 `--memory` / `--cpus` 参数背后都是一个 cgroups 写操作。

### 命名空间（namespace）

```kconfig
CONFIG_NAMESPACES=y
CONFIG_USER_NS=y   # 用户命名空间（rootless 容器前提）
CONFIG_PID_NS=y    # PID 命名空间（容器内 PID 1 隔离）
CONFIG_IPC_NS=y    # IPC 命名空间
CONFIG_UTS_NS=y    # 主机名隔离
```

命名空间是 Docker 进程隔离的基石，每个容器看到的是一个独立的 PID 树、网络接口和主机名。

### 网络过滤

```kconfig
CONFIG_NETFILTER=y
CONFIG_NF_CONNTRACK=y       # 连接跟踪（NAT 基础）
CONFIG_NF_NAT=y             # 网络地址转换（docker -p 端口映射）
CONFIG_IP_NF_TARGET_MASQUERADE=y  # 容器访问外网 MASQUERADE
CONFIG_VETH=y               # 虚拟以太网对（容器网卡）
CONFIG_BRIDGE=y             # 网桥（docker0 bridging）
CONFIG_OVERLAY_FS=y         # OverlayFS（容器分层文件系统）
```

`CONFIG_VETH=y` + `CONFIG_BRIDGE=y` + `CONFIG_NF_NAT=y` 是 `docker run -p 8123:8123` 这类端口映射的完整依赖链。

### 覆盖文件系统

```kconfig
CONFIG_OVERLAY_FS=y
# CONFIG_OVERLAY_FS_METACOPY is not set
# CONFIG_OVERLAY_FS_REDIRECT_DIR is not set
```

OverlayFS 是 Docker 默认存储驱动的基础，容器对文件的写操作透明地叠加在只读镜像层之上，不修改镜像本身。

---

## 7.7 片段四：`device-support.config`

**文件位置**：`buildroot-external/kernel/v6.12.y/device-support.config`  
**职责**：通用 USB 设备和蓝牙 HCI 支持

### USB Gadget

```kconfig
CONFIG_USB_GADGET=y
```

USB Gadget 允许 Rock3C 的 USB Type-C 口在特定条件下作为 USB 设备（而非 Host）工作，这用于 USB OTG 调试场景。

### USB 串口适配器

```kconfig
CONFIG_USB_SERIAL=y
CONFIG_USB_SERIAL_CP210X=m    # Silicon Labs CP210x（常见于 Zigbee/Z-Wave USB 棒）
CONFIG_USB_SERIAL_FTDI_SIO=m  # FTDI FT232（大量 IoT 串口模块）
CONFIG_USB_SERIAL_PL2303=m    # Prolific PL2303
CONFIG_USB_SERIAL_CH341=m     # WCH CH340/CH341（国产常见芯片）
```

HAOS 的核心使用场景之一是接 Zigbee 协调器 USB 棒（如 ConBee II、SkyConnect）。这些驱动编译为模块（`=m`）而非内建（`=y`），系统启动后按需加载。

### USB 网络适配器

```kconfig
CONFIG_USB_RTL8152=m   # Realtek RTL8152/8153（USB 百兆/千兆）
CONFIG_USB_LAN78XX=m   # Microchip LAN7800（USB 3.0 千兆）
CONFIG_USB_USBNET=m    # 通用 USB 网络框架
CONFIG_USB_NET_CDCETHER=m   # CDC ECM/EEM（Linux 虚拟网卡标准）
```

用户可通过 USB OTG 扩展连接 USB 网卡。

### 蓝牙 HCI 层

```kconfig
CONFIG_SERIAL_DEV_BUS=y      # 串行设备总线（BT over UART 的基础设施）

CONFIG_BT_HCIBTUSB=m         # USB BT 适配器通用驱动
CONFIG_BT_HCIBTUSB_BCM=y     # Broadcom USB BT 支持
CONFIG_BT_HCIBTUSB_RTL=y     # Realtek USB BT 支持
CONFIG_BT_HCIUART=m          # UART BT 驱动框架
CONFIG_BT_HCIUART_BCM=y      # Broadcom UART BT
CONFIG_BT_HCIUART_RTL=y      # Realtek UART BT
CONFIG_BT_HCIUART_QCA=y      # Qualcomm UART BT
CONFIG_BT_HCIBTSDIO=m        # SDIO BT（通用）
```

`CONFIG_BT_HCIUART=m` 是 AIC8800 蓝牙的必要条件——AIC8800 的 BT 通过 UART1（`/dev/ttyS1`）以 HCI 协议与主机通信，`hciattach` 命令会加载并绑定此模块。

> **注意**：AIC8800 本身的 BT 固件初始化和 HCI 连接由 `aic-bluetooth.service` 服务（第十一章详细说明）完成，仅依赖标准 HCI UART 框架，不需要独立的 AIC 特定内核 BT 模块。

---

## 7.8 片段五：`device-support-wireless.config`

**文件位置**：`buildroot-external/kernel/v6.12.y/device-support-wireless.config`  
**职责**：主流 USB/SDIO WiFi 芯片驱动

```kconfig
# Atheros
CONFIG_ATH10K=m
CONFIG_ATH10K_SDIO=m
CONFIG_ATH10K_USB=m

# Broadcom
CONFIG_BRCMFMAC=m
CONFIG_BRCMFMAC_USB=y

# Mediatek
CONFIG_MT7921S=m    # MT7921 SDIO
CONFIG_MT7921U=m    # MT7921 USB

# Ralink
CONFIG_RT2800USB=m
CONFIG_RT2X00=m

# Realtek
CONFIG_RTL8XXXU=m
CONFIG_RTL8192EU=m
CONFIG_RTL8188EU=m
```

片段注释明确说明：**不包含 PCI/PCIe WiFi 驱动**，需要另一片段。Rock3C 无 PCIe WiFi，因此只使用本片段。

**AIC8800 不在此片段中**：这是关键区别。AIC8800（`aic8800_fdrv.ko`）是**树外（out-of-tree）内核模块**，由 `buildroot-external/package/aic8800/` 自定义软件包编译和安装，而不是主线内核代码。此片段中的驱动全部是主线内核包含的驱动。

---

## 7.9 片段六：`board/rockchips/rk3566_rock3c/kernel.config`（板级覆盖）

**文件位置**：`buildroot-external/board/rockchips/rk3566_rock3c/kernel.config`  
**职责**：最高优先级的 Rock3C 板级特化配置，覆盖前五个片段中的冲突项

完整内容：

```kconfig
# CONFIG_CPU_FREQ_DEFAULT_GOV_ONDEMAND is not set
CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE=y

CONFIG_THERMAL_GOV_BANG_BANG=y
CONFIG_SENSORS_GPIO_FAN=y

CONFIG_KEYBOARD_GPIO=y
CONFIG_KEYBOARD_GPIO_POLLED=y

CONFIG_MMC_SDHCI_OF_DWCMSHC=y

# CONFIG_DW_WATCHDOG is not set
```

### 7.9.1 CPU 调频策略覆盖

前面两个片段（`kernel-arm64-rockchip.config` 和 `hassos.config`）均设置了：
```kconfig
CONFIG_CPU_FREQ_DEFAULT_GOV_ONDEMAND=y
```

板级片段明确禁用并覆盖为：
```kconfig
# CONFIG_CPU_FREQ_DEFAULT_GOV_ONDEMAND is not set
CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE=y
```

**原因**：HAOS 是个人家庭服务器操作系统，用户期望自动化规则和 Webhook 响应延迟最小。`ondemand` 调频策略在突发负载时有数十毫秒的频率爬升延迟，而 `performance` 策略保持 CPU 始终运行在最高频率（RK3566 最高 1.8 GHz），以牺牲少量待机功耗换取更低的响应延迟。Rock3C 有散热片设计，热设计裕量允许持续满频运行。

### 7.9.2 热管理配置

```kconfig
CONFIG_THERMAL_GOV_BANG_BANG=y   # Bang-bang 温控策略（简单阈值开关控制）
CONFIG_SENSORS_GPIO_FAN=y        # GPIO 控制风扇传感器
```

这两项为板载风扇控制做准备。Rock3C 可选配 GPIO 风扇，这两个选项使内核具备通过 GPIO 引脚控制风扇转速的能力。

### 7.9.3 GPIO 按键

```kconfig
CONFIG_KEYBOARD_GPIO=y
CONFIG_KEYBOARD_GPIO_POLLED=y
```

Rock3C 板载 Recovery 按钮通过 GPIO 连接，需要 GPIO 键盘驱动捕获按键事件。`POLLED` 变体用于没有中断能力的 GPIO 引脚。

### 7.9.4 关键驱动：`CONFIG_MMC_SDHCI_OF_DWCMSHC=y`

**这是整个板级配置中最关键的一行。**

RK3566 内部有三个 MMC 控制器：
- `mmc0`（`sdmmc0`）：SD 卡槽，使用 `dwmmc` 通用 Rockchip 驱动
- `mmc1`（`sdmmc1`）：AIC8800 WiFi SDIO 接口，使用 **Synopsys DWC MSHC** 控制器
- `mmc2`（`sdmmc2`）：eMMC，使用 `dwmmc`

`sdmmc1` 连接 AIC8800 系 WiFi 芯片的对应 RK3566 SDIO 控制器，其硬件型号是 `Synopsys Designware Mobile Storage Host Controller`（DWC MSHC），对应的 Linux 驱动是 `CONFIG_MMC_SDHCI_OF_DWCMSHC`。

从第六章的设备树可以验证：
```dts
/* rk356x.dtsi 中 sdmmc1 的 compatible */
sdmmc1: mmc@fe2c0000 {
    compatible = "rockchip,rk3568-dw-mshc", "rockchip,rk3288-dw-mshc";
    ...
};
```

驱动与 `compatible` 的对应关系：
- `rockchip,rk3568-dw-mshc` → 由 `CONFIG_MMC_SDHCI_OF_DWCMSHC=y` 对应驱动 `drivers/mmc/host/sdhci-of-dwcmshc.c` 处理

**若不加此配置**：
- 前五个片段中均**没有启用** `CONFIG_MMC_SDHCI_OF_DWCMSHC`
- 内核启动时 `sdmmc1` 设备节点无法 probe 到合适的驱动
- AIC8800 通过 SDIO 连接到 `sdmmc1`，SDIO 不初始化，WiFi 芯片无法枚举
- 结果：系统启动正常，但 WiFi 完全不工作，且无任何明显错误提示

这正是板卡移植过程中最常见的"隐形 bug"：硬件供电正常，DTS 配置正确，但对应控制器的驱动未编译进内核。

### 7.9.5 禁用看门狗

```kconfig
# CONFIG_DW_WATCHDOG is not set
```

默认片段中 `CONFIG_DW_WATCHDOG=y`（Synopsys DesignWare 看门狗）会被启用。禁用它的原因：HAOS 有自己的进程守护和 OTA 回滚机制，不希望硬件看门狗在系统繁忙时误触发强制重启。

---

## 7.10 合并顺序与选项总览

以下表格展示关键选项在各片段之间的覆盖关系（`✓` = 启用，`✗` = 禁用，`-` = 未提及，**粗体**为最终生效值）：

| 配置选项 | rockchip | hassos | docker | device-support | wireless | board（最终） |
|---|---|---|---|---|---|---|
| `CPU_FREQ_DEFAULT_GOV_ONDEMAND` | ✓ | ✓ | - | - | - | **✗** |
| `CPU_FREQ_DEFAULT_GOV_PERFORMANCE` | - | - | - | - | - | **✓** |
| `EROFS_FS` | - | ✓ | - | - | - | **✓** |
| `OVERLAY_FS` | - | - | ✓ | - | - | **✓** |
| `BT_HCIUART` | - | - | - | =m | - | **=m** |
| `MMC_SDHCI_OF_DWCMSHC` | - | - | - | - | - | **✓** |
| `DW_WATCHDOG` | ✓（隐式）| - | - | - | - | **✗** |
| `SECURITY_APPARMOR` | - | ✓ | - | - | - | **✓** |
| `LOCALVERSION` | - | "-haos" | - | - | - | **"-haos"** |

---

## 7.11 验证：查看最终内核配置

编译完成后，终态 `.config` 保存在：

```
output/build/linux-6.12.67/.config
```

可用以下命令验证关键选项是否按预期生效：

```bash
# 确认 MMC 驱动启用
grep MMC_SDHCI_OF_DWCMSHC output/build/linux-6.12.67/.config
# 期望输出: CONFIG_MMC_SDHCI_OF_DWCMSHC=y

# 确认 performance 调频生效
grep CPU_FREQ_DEFAULT_GOV output/build/linux-6.12.67/.config
# 期望输出:
# # CONFIG_CPU_FREQ_DEFAULT_GOV_ONDEMAND is not set
# CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE=y

# 确认 AppArmor 安全模块
grep "DEFAULT_SECURITY_APPARMOR\|LSM=" output/build/linux-6.12.67/.config
# 期望输出:
# CONFIG_DEFAULT_SECURITY_APPARMOR=y
# CONFIG_LSM="apparmor"
```

---

## 7.12 小结

rock3c 内核由 **6 个片段叠加**配置，形成清晰的职责层次：

```
kernel-arm64-rockchip.config   → 平台基础（Rockchip 驱动、ARM64 架构）
         ↓
hassos.config                  → OS 特性（EROFS、ZRAM、AppArmor、LRU_GEN）
         ↓
docker.config                  → 容器支持（cgroups、namespaces、netfilter、OverlayFS）
         ↓
device-support.config          → 外设支持（USB、蓝牙 HCI UART/SDIO/USB）
         ↓
device-support-wireless.config → WiFi 驱动（主线驱动，不含 AIC8800）
         ↓
board/rockchips/rk3566_rock3c/kernel.config  → 板级覆盖（性能调频、MMC_SDHCI_OF_DWCMSHC、禁用看门狗）
```

**移植新板卡时的最小工作量**：只需创建 `board/<vendor>/<board>/kernel.config`，启用该板卡特有的控制器驱动，其余片段全部复用。AIC8800 树外模块的编译和安装则由独立的 Buildroot 软件包处理（第十一章）。

---

**下一章**：[第八章：分区布局与 genimage 配置](rock3c-08-partition-layout-genimage) — 解析磁盘镜像的 9 个分区、Hybrid MBR+GPT 结构，以及 genimage 模板嵌套机制。
