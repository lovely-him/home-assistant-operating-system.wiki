# 第十一章：AIC8800 自定义 Buildroot 软件包

**前置阅读**：第七章说明了 AIC8800 不在主线内核中（因此不在 `device-support-wireless.config` 片段中）；第六章解释了 DTS 中 `sdmmc1` 如何为 WiFi 芯片提供 SDIO 接口。本章解释如何将 AIC8800 树外驱动封装为 Buildroot 标准软件包。

---

## 11.1 为什么 AIC8800 需要自定义软件包？

AIC8800D80 是艾为半导体（AICSemi）的专有 WiFi 6 + BT 5 组合芯片，其 Linux 驱动尚未并入 Linux 内核主线。这种驱动称为**树外（out-of-tree）内核模块**：

- **树内驱动**：代码在 Linux 内核源码树中，通过内核 `Kconfig`/`.config` 控制是否编译（如第七章的 `brcmfmac`）
- **树外驱动**：代码在独立仓库，需要针对已构建的内核头文件进行编译，安装到 `/lib/modules/<kver>/extra/` 目录

Buildroot 支持既构建普通用户空间程序（generic-package），又构建树外内核模块（kernel-module）的"混合软件包"。`aic8800.mk` 正是利用了这一机制。

---

## 11.2 软件包文件结构

```
buildroot-external/package/aic8800/
├── Config.in               ← Kconfig 配置文件（用户可见选项）
├── aic8800.mk              ← 构建规则（Buildroot Make 语法）
├── aic-bluetooth           ← BT 初始化脚本模板（@PLACEHOLDER@ 待替换）
├── aic-bluetooth.service   ← systemd 服务描述符模板
├── 70-aic-bluetooth.preset ← systemd preset 文件（自动 enable 服务）
├── 0001-fix-sdio-firmware-path.patch
├── 0002-fix-sdio-fall-through.patch
├── 0003-fix-lower-debug-log-level.patch
└── 0004-fix-missing-vmalloc-include.patch
```

Buildroot 要求软件包的 `Config.in` 和 `xxx.mk` 文件名必须与软件包目录名匹配（`aic8800`），这是 Buildroot 的命名约定。

---

## 11.3 `Config.in`：Kconfig 配置选项

```kconfig
config BR2_PACKAGE_AIC8800
    bool "aic8800"
    depends on BR2_LINUX_KERNEL    # 只有启用内核构建时才显示此选项
    help
      AIC8800 WiFi/BT driver for SDIO interface.
      ...

if BR2_PACKAGE_AIC8800

config BR2_PACKAGE_AIC8800_SDIO
    bool "SDIO support"
    default y

config BR2_PACKAGE_AIC8800_FIRMWARE
    bool "Install firmware files"
    default y

config BR2_PACKAGE_AIC8800_BT
    bool "Bluetooth HCI UART service"
    default n

if BR2_PACKAGE_AIC8800_BT

config BR2_PACKAGE_AIC8800_BT_UART_DEV
    string "UART device"
    default "/dev/ttyS1"

config BR2_PACKAGE_AIC8800_BT_BAUD
    string "UART baudrate"
    default "1500000"

endif # BR2_PACKAGE_AIC8800_BT
endif # BR2_PACKAGE_AIC8800
```

`Config.in` 中定义的选项会出现在 `make menuconfig` 界面的 "Target packages" 菜单中。`depends on BR2_LINUX_KERNEL` 确保只有在内核构建被启用时，这个 WiFi 驱动才可选（树外模块必须依赖已构建的内核）。

在 `rk3566_rock3c_defconfig` 中（第三章已展示）：
```kconfig
BR2_PACKAGE_AIC8800=y
BR2_PACKAGE_AIC8800_SDIO=y
BR2_PACKAGE_AIC8800_FIRMWARE=y
BR2_PACKAGE_AIC8800_BT=y
BR2_PACKAGE_AIC8800_BT_UART_DEV="/dev/ttyS1"
BR2_PACKAGE_AIC8800_BT_BAUD="1500000"
```

---

## 11.4 `aic8800.mk`：构建规则解析

### 11.4.1 基本元数据

```makefile
AIC8800_VERSION = 445a655fc5fb8deb3f0a558e39c8f9da295c0831
AIC8800_SITE = $(call github,radxa-pkg,aic8800,$(AIC8800_VERSION))
AIC8800_LICENSE = GPL-3.0
AIC8800_LICENSE_FILES = LICENSE
```

- `AIC8800_VERSION`：GitHub 提交哈希（固定到具体 commit，确保构建可重现性）
- `$(call github,radxa-pkg,aic8800,...)` 是 Buildroot 宏，展开为 `https://github.com/radxa-pkg/aic8800/archive/<sha>.tar.gz`
- 使用 commit hash 而不是 tag 的原因：tag 可能被重新指向，commit hash 是不可变的引用，保证每次构建下载的源码完全一致

### 11.4.2 内核模块构建参数

```makefile
AIC8800_MODULE_SUBDIRS = src/SDIO/driver_fw/driver/aic8800
AIC8800_MODULE_MAKE_OPTS = \
    CONFIG_AIC_WLAN_SUPPORT=m \
    CONFIG_AIC8800_WLAN_SUPPORT=m \
    CONFIG_SDIO_SUPPORT=y
```

`AIC8800_MODULE_SUBDIRS` 告知 Buildroot 的 `kernel-module` 宏：只在这个子目录下运行 `make modules`（而不是整个源码树）。AIC8800 仓库包含多个接口的驱动（USB、SDIO、PCIe），这里只编译 SDIO 接口的驱动。

`AIC8800_MODULE_MAKE_OPTS` 中的变量作为 `make` 命令行参数传递，等价于在内核模块的 Makefile 中设置这些 `CONFIG_` 变量：

| 选项 | 值 | 含义 |
|---|---|---|
| `CONFIG_AIC_WLAN_SUPPORT` | `m` | 将 AIC 通用 WLAN 层编译为模块 |
| `CONFIG_AIC8800_WLAN_SUPPORT` | `m` | 将 AIC8800 具体型号支持编译为模块 |
| `CONFIG_SDIO_SUPPORT` | `y` | 启用 SDIO 总线接口（非 USB/PCIe） |

### 11.4.3 `$(eval $(kernel-module))` 宏

```makefile
$(eval $(kernel-module))
$(eval $(generic-package))
```

**两个宏必须都调用**，顺序固定（先 `kernel-module`，后 `generic-package`）：

1. **`kernel-module`**：为 `AIC8800_MODULE_SUBDIRS` 中的目录添加构建规则，在交叉编译时执行：
   ```bash
   make -C <linux-build-dir> \
       M=<aic8800-source>/src/SDIO/driver_fw/driver/aic8800 \
       CROSS_COMPILE=aarch64-buildroot-linux-gnu- \
       CONFIG_AIC_WLAN_SUPPORT=m ... modules
   
   make -C <linux-build-dir> M=... modules_install INSTALL_MOD_PATH=<target-dir>
   ```
   这正是标准的树外内核模块构建方式（`M=` 指定模块目录，`-C` 指定内核源码）。

2. **`generic-package`**：处理所有非模块部分——下载源码、应用补丁、执行自定义钩子（如固件安装、BT 服务安装）。

### 11.4.4 固件安装钩子

```makefile
ifeq ($(BR2_PACKAGE_AIC8800_FIRMWARE),y)
define AIC8800_INSTALL_FIRMWARE
    mkdir -p $(TARGET_DIR)/lib/firmware/aic8800D80
    cp -r $(@D)/src/SDIO/driver_fw/fw/aic8800D80/* \
        $(TARGET_DIR)/lib/firmware/aic8800D80/
endef
AIC8800_POST_INSTALL_TARGET_HOOKS += AIC8800_INSTALL_FIRMWARE
endif
```

AIC8800D80 需要固件文件（`.bin` 格式）在驱动插入时由内核固件加载器加载。固件文件**包含在 AIC8800 源码仓库的 `fw/` 目录中**（而不是单独仓库），构建时直接从下载的源码包复制到目标根文件系统的 `/lib/firmware/aic8800D80/`。

`$(@D)` 是 Buildroot 内置变量，展开为软件包源码的解压目录（通常是 `output/build/aic8800-<version>/`）。

### 11.4.5 蓝牙服务安装钩子

```makefile
ifeq ($(BR2_PACKAGE_AIC8800_BT),y)
AIC8800_BT_UART_DEV = $(call qstrip,$(BR2_PACKAGE_AIC8800_BT_UART_DEV))
AIC8800_BT_BAUD     = $(call qstrip,$(BR2_PACKAGE_AIC8800_BT_BAUD))
# /dev/ttyS1 → dev-ttyS1.device （去掉开头的 /，将 / 替换为 -）
AIC8800_BT_UART_UNIT = $(subst /,-,$(AIC8800_BT_UART_DEV:/%=%)).device

define AIC8800_INSTALL_BT
    $(INSTALL) -D -m 0755 .../aic-bluetooth  $(TARGET_DIR)/usr/libexec/aic-bluetooth
    $(SED) 's|@UART_DEV@|$(AIC8800_BT_UART_DEV)|g'  $(TARGET_DIR)/usr/libexec/aic-bluetooth
    $(SED) 's|@BAUD@|$(AIC8800_BT_BAUD)|g'          $(TARGET_DIR)/usr/libexec/aic-bluetooth
    $(INSTALL) -D -m 0644 .../aic-bluetooth.service  $(TARGET_DIR)/usr/lib/systemd/system/aic-bluetooth.service
    $(SED) 's|@UART_DEV@|$(AIC8800_BT_UART_DEV)|g'  ...aic-bluetooth.service
    $(SED) 's|@UART_DEV_UNIT@|$(AIC8800_BT_UART_UNIT)|g' ...aic-bluetooth.service
    $(INSTALL) -D -m 0644 .../70-aic-bluetooth.preset \
        $(TARGET_DIR)/usr/lib/systemd/system-preset/70-aic-bluetooth.preset
endef
AIC8800_POST_INSTALL_TARGET_HOOKS += AIC8800_INSTALL_BT
endif
```

**模板替换机制**：`aic-bluetooth` 脚本和 `aic-bluetooth.service` 中使用 `@PLACEHOLDER@` 占位符，构建时通过 `$(SED)` 替换为 defconfig 中配置的实际值：

对 rock3c（`BR2_PACKAGE_AIC8800_BT_UART_DEV="/dev/ttyS1"`, `BR2_PACKAGE_AIC8800_BT_BAUD="1500000"`）：

| 占位符 | 替换值 |计算来源 |
|---|---|---|
| `@UART_DEV@` | `/dev/ttyS1` | `BR2_PACKAGE_AIC8800_BT_UART_DEV` |
| `@BAUD@` | `1500000` | `BR2_PACKAGE_AIC8800_BT_BAUD` |
| `@UART_DEV_UNIT@` | `dev-ttyS1.device` | `/dev/ttyS1` → `dev-ttyS1.device`（makefile subst） |

`AIC8800_BT_UART_UNIT` 的计算方式（字符串变换）：
```makefile
$(AIC8800_BT_UART_DEV:/%=%)  # 去掉开头的 /："/dev/ttyS1" → "dev/ttyS1"
$(subst /,-,...)              # 将 / 替换为 -："dev/ttyS1" → "dev-ttyS1"
...device                     # 追加 .device："dev-ttyS1.device"
```

这个 unit 名（`dev-ttyS1.device`）是 systemd 设备 unit 的标准命名格式，用于服务的 `After=` 依赖，确保 UART 设备节点出现后才启动 BT 服务。

---

## 11.5 四个补丁详解

Buildroot 在构建前按文件名数字顺序自动应用 `package/aic8800/0001-*.patch` 等补丁文件：

### 补丁 1：修复 SDIO 固件路径

```diff
-CONFIG_AIC_FW_PATH = "/vendor/etc/firmware"
+CONFIG_AIC_FW_PATH = "/lib/firmware/aic8800D80"
```

AIC8800 原始代码使用 Android 的固件路径 `/vendor/etc/firmware`，Linux 标准路径是 `/lib/firmware/`。这个补丁修改驱动 Makefile 使固件路径符合 Linux FHS（文件系统层次结构标准）规范。不应用此补丁，WiFi 驱动加载时会因找不到固件文件而失败。

### 补丁 2：补全 switch 语句 fallthrough 标注

```diff
+__attribute__((__fallthrough__));
 case NL80211_IFTYPE_AP:
```

Linux 6.x 内核启用了 `-Wimplicit-fallthrough` 编译器警告（GCC 7+），对没有明确标注 "// fallthrough" 或 `__attribute__((fallthrough))` 的 `switch-case` 穿越视为错误（因为内核配置了 `-Werror`）。不应用此补丁，编译时报错：`error: this statement may fall through [-Werror=implicit-fallthrough]`。

### 补丁 3：降低默认调试日志级别

```diff
-int aicwf_dbg_level_bsp = LOGERROR|LOGINFO|LOGDEBUG|LOGTRACE;
+int aicwf_dbg_level_bsp = LOGERROR;
-int aicwf_dbg_level = LOGERROR|LOGINFO|LOGDEBUG|LOGTRACE|LOGFW;
+int aicwf_dbg_level = LOGERROR;
```

原始驱动代码默认启用所有调试日志（INFO + DEBUG + TRACE + FW），在生产系统上会向 `dmesg`/`journalctl` 产生大量日志，影响系统性能和日志可读性。改为只输出 ERROR 级别日志，与 HAOS 生产系统的静默风格一致。

### 补丁 4：添加缺失的头文件包含

```diff
 #include "aic8800d80n_compat.h"
+#include <linux/vmalloc.h>
```

`vmalloc()` 函数的声明在 Linux 6.x 中不再通过间接包含自动暴露，需要显式包含 `<linux/vmalloc.h>`。不应用此补丁，编译报错：`error: implicit declaration of function 'vmalloc'`。这是内核 API 演进导致的兼容性问题，树外驱动需要手动修复。

---

## 11.6 蓝牙初始化：`aic-bluetooth` 脚本

AIC8800D80 的蓝牙通过 UART1（HCI UART 协议）与主机通信，需要 `hciattach` 工具建立 HCI 接口。脚本（替换占位符后）内容：

```sh
UART_DEV="/dev/ttyS1"
BAUD="1500000"

# 检查 UART 设备是否存在
if [ ! -c "${UART_DEV}" ]; then
    echo "aic-bluetooth: /dev/ttyS1 not found, exiting"
    exit 1
fi

# 步骤 1：带 -r 参数的 hciattach，执行 HCI 硬件重置
hciattach -n -r -s "${BAUD}" "${UART_DEV}" any "${BAUD}" flow nosleep >/dev/null 2>&1 &
RESET_PID=$!
sleep 2
kill "${RESET_PID}" 2>/dev/null
wait "${RESET_PID}" 2>/dev/null
sleep 1

# 步骤 2：正常 attach，exec 替换 shell 使 systemd 直接跟踪进程
exec hciattach -n -s "${BAUD}" "${UART_DEV}" any "${BAUD}" flow nosleep
```

**两步初始化的原因**：

第一步使用 `-r` 参数（带重置）运行 `hciattach` 2 秒后杀掉，目的是发送 HCI Reset 命令让 AIC8800 的 BT 控制器完成芯片内部初始化。这是 AIC8800D80 的特殊要求——UART 附加前需要先做一次软件复位，否则 BT 控制器处于未知状态。

第二步用 `-n`（非守护进程模式）正常 attach，`exec` 替换脚本进程使 systemd 可以通过 PID 直接跟踪 `hciattach`。

参数解析：
- `-n`：不 daemonize（fork），进程在前台运行
- `-s "${BAUD}"`：设置串口初始波特率
- `any`：自动检测 HCI 类型（H4/H5/BCSP/LL）
- `flow`：启用硬件流控（CTS/RTS，对应 DTS 中 `uart1-cts-pins`）
- `nosleep`：禁止 UART 进入睡眠模式

### systemd 服务单元（aic-bluetooth.service）

替换占位符后的服务文件：

```ini
[Unit]
Description=AIC8800 Bluetooth HCI attach
After=dev-ttyS1.device
ConditionPathExists=/dev/ttyS1

[Service]
Type=simple
ExecStart=/usr/libexec/aic-bluetooth
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

- `After=dev-ttyS1.device`：等待 UART1 设备节点 `/dev/ttyS1` 出现后再启动（内核加载 UART 驱动后 udev 创建设备节点，systemd 将其表示为 `dev-ttyS1.device` unit）
- `ConditionPathExists=/dev/ttyS1`：如果设备节点不存在（某些配置下 UART1 may be disabled），跳过服务启动而不是失败
- `Restart=on-failure`：hciattach 异常退出时自动重启（最多等待 5 秒）

### systemd preset（70-aic-bluetooth.preset）

```
enable aic-bluetooth.service
```

这个单行文件安装到 `/usr/lib/systemd/system-preset/70-aic-bluetooth.preset`。`post-build.sh` 最后调用的 `systemctl preset-all` 会读取这个文件，自动创建服务的 enable 符号链接，等价于手动运行 `systemctl enable aic-bluetooth.service`。

文件名 `70-` 的数字前缀控制 preset 文件的读取优先级（数字越小优先级越高）：如果有全局 preset 文件说 `disable aic-bluetooth.service`，且文件名前缀小于 70，则禁用决策优先。

---

## 11.7 构建产出

软件包构建完成后，在目标根文件系统中产生以下文件：

```
# 内核模块
/lib/modules/6.12.67-haos/extra/aic8800_bsp.ko
/lib/modules/6.12.67-haos/extra/aic8800_fdrv.ko

# 固件文件（AIC8800D80 变体）
/lib/firmware/aic8800D80/
├── fmacfw.bin          ← 主 WiFi 固件
├── fmacfw_rf.bin       ← RF 校准固件
├── fw_adid.bin
├── fw_patable.bin
└── ...

# BT 服务
/usr/libexec/aic-bluetooth                          ← 初始化脚本（已替换占位符）
/usr/lib/systemd/system/aic-bluetooth.service       ← 服务文件（已替换占位符）
/usr/lib/systemd/system-preset/70-aic-bluetooth.preset
```

系统启动时：
1. 内核通过 udev/modprobe 或 `modules.dep` 自动加载 `aic8800_bsp.ko` 和 `aic8800_fdrv.ko`
2. 驱动从 `/lib/firmware/aic8800D80/` 加载固件（由第七章内核配置 `CONFIG_FW_LOADER=y` 支持）
3. `sdmmc1` SDIO 接口枚举 AIC8800D80 设备，WiFi 接口（`wlan0`）出现
4. `aic-bluetooth.service` 在 `dev-ttyS1.device` 出现后启动，通过 UART1 建立 HCI 接口，蓝牙设备（`hci0`）出现

---

## 11.8 小结

AIC8800 软件包演示了 Buildroot 自定义软件包的完整实践：

```
Config.in：
  └─ 5 个 Kconfig 选项 → 控制构建行为（SDIO/固件/BT/UART/波特率）

aic8800.mk：
  ├─ kernel-module：交叉编译树外模块（M= 机制）
  ├─ generic-package：处理下载/解压/打补丁/自定义安装钩子
  ├─ FIRMWARE 钩子：复制固件到 /lib/firmware/
  └─ BT 钩子：替换模板变量 → 安装脚本 + 服务文件 + preset

4 个补丁：
  ├─ 0001：Android 固件路径 → Linux 标准路径
  ├─ 0002：内核 -Werror=implicit-fallthrough 兼容
  ├─ 0003：生产系统关闭调试日志
  └─ 0004：Linux 6.x 头文件包含变化
```

移植到其他使用 AIC8800 系列芯片的板卡（如 AIC8800D 非 D80 变体）时，只需修改 defconfig 中的 `BR2_PACKAGE_AIC8800_BT_UART_DEV` 和 `BR2_PACKAGE_AIC8800_BT_BAUD`，软件包本身无需修改。

---

**下一章**：[第十二章：构建、烧录与功能验证](rock3c-12-build-flash-verify) — 从头完成一次完整构建，将镜像写入 SD 卡，通过串口连接验证以太网、USB、WiFi 和蓝牙的工作状态。
