# 第 06 章：AIC8800 USB 接口支持

## 背景

ROCK 2A 使用 **AIC Semiconductor AIC8800D80** WiFi/BT 组合芯片，通过 **USB 接口**连接到 SoC（USB VID/PID：`a69c:8d81`）。

`buildroot-external/package/aic8800` 是本仓库已有的包，原本仅支持 **SDIO 接口**（Radxa ROCK 3C 使用）。移植 ROCK 2A 需要为该包添加 USB 接口支持。

这是移植过程中改动最复杂的软件部分，经历了多次构建失败与修复。

---

## 上游驱动仓库结构

AIC8800 驱动源码位于：[https://github.com/radxa-pkg/aic8800](https://github.com/radxa-pkg/aic8800)  
使用 commit：`445a655fc5fb8deb3f0a558e39c8f9da295c0831`

```
src/
├── SDIO/
│   └── driver_fw/
│       ├── driver/
│       │   └── aic8800/          # SDIO 驱动源码根目录（Makefile 在此）
│       └── fw/
│           └── aic8800D80/       # SDIO 固件文件
└── USB/
    └── driver_fw/
        ├── drivers/
        │   ├── aic8800/          # USB WiFi 驱动根目录（Makefile 在此）
        │   │   ├── aic_load_fw/  # 固件加载模块（产生 aic_load_fw.ko）
        │   │   └── aic8800_fdrv/ # WiFi 主驱动（产生 aic8800_fdrv.ko）
        │   └── aic_btusb/        # USB 蓝牙驱动（产生 aic_btusb.ko）
        └── fw/
            └── aic8800D80/       # USB 固件文件
```

SDIO 驱动结构相对简单，`SDIO/driver_fw/driver/aic8800/` 是一个单一 Buildroot `kernel-module`。USB 驱动则更复杂：WiFi 侧是 **两层目录**——父目录 Makefile 负责同时编译 `aic_load_fw` 和 `aic8800_fdrv`，蓝牙侧是独立的 `aic_btusb` 目录。

---

## Config.in 修改

新增两个配置选项：

```kconfig
config BR2_PACKAGE_AIC8800_USB
    bool "USB support"
    default n
    help
      Enable USB interface support for AIC8800 WiFi/BT.
      Rock 2A uses AIC8800D80 via USB (ID a69c:8d81).
      In USB mode, Bluetooth uses aic_btusb kernel module (USB HCI),
      no UART hciattach service is needed.
```

对应的 help 文字也更新，说明 USB 和 SDIO 分别用于哪块板子。

在 `rk3528a_rock2a_defconfig` 中启用：
```
BR2_PACKAGE_AIC8800=y
# BR2_PACKAGE_AIC8800_SDIO is not set
BR2_PACKAGE_AIC8800_USB=y
BR2_PACKAGE_AIC8800_FIRMWARE=y
# BR2_PACKAGE_AIC8800_BT is not set
```

`BR2_PACKAGE_AIC8800_BT` 在 USB 模式下**不需要**：蓝牙通过 USB HCI（标准 Bluetooth USB Class）工作，`aic_btusb` 模块加载后 BlueZ 直接识别，无需 `hciattach` 初始化。

---

## aic8800.mk 核心修改

### USB 模块子目录配置

```makefile
ifeq ($(BR2_PACKAGE_AIC8800_USB),y)
AIC8800_MODULE_SUBDIRS += \
    src/USB/driver_fw/drivers/aic8800 \
    src/USB/driver_fw/drivers/aic_btusb
endif
```

两个关键点：
1. `src/USB/driver_fw/drivers/aic8800`（**不是** `...aic8800/aic8800_fdrv`）：这是包含父级 Makefile 的目录，该 Makefile 会同时编译 `aic_load_fw` 和 `aic8800_fdrv`
2. `src/USB/driver_fw/drivers/aic_btusb`：独立的蓝牙模块目录

### USB 固件安装

```makefile
ifeq ($(BR2_PACKAGE_AIC8800_FIRMWARE),y)
ifeq ($(BR2_PACKAGE_AIC8800_USB),y)
define AIC8800_INSTALL_FIRMWARE
    mkdir -p $(TARGET_DIR)/lib/firmware/aic8800D80
    cp -r $(@D)/src/USB/driver_fw/fw/aic8800D80/* $(TARGET_DIR)/lib/firmware/aic8800D80/
endef
else
define AIC8800_INSTALL_FIRMWARE
    mkdir -p $(TARGET_DIR)/lib/firmware/aic8800D80
    cp -r $(@D)/src/SDIO/driver_fw/fw/aic8800D80/* $(TARGET_DIR)/lib/firmware/aic8800D80/
endef
endif
AIC8800_POST_INSTALL_TARGET_HOOKS += AIC8800_INSTALL_FIRMWARE
endif
```

USB 和 SDIO 的固件目录路径不同：
- USB：`src/USB/driver_fw/fw/aic8800D80/`
- SDIO：`src/SDIO/driver_fw/fw/aic8800D80/`

两者安装到相同的目标路径 `/lib/firmware/aic8800D80/`，固件文件名可能相同但内容有差异，因此通过 `ifeq` 选择正确来源。

---

## 驱动补丁

aic8800 包目录下有 5 个补丁文件，编号 0001–0005：

| 补丁 | 目标 | 说明 |
|------|------|------|
| 0001 | SDIO 固件路径 | 修复 SDIO 固件相对路径问题 |
| 0002 | SDIO fall-through | 修复 switch-case fall-through 警告（导致编译错误） |
| 0003 | 调试日志级别 | 降低驱动噪声日志级别 |
| 0004 | vmalloc include | 缺少 `#include <linux/vmalloc.h>` 导致编译警告 |
| **0005** | **USB get_tx_power 签名** | **修复 kernel 6.17+ API 变更（移植新增）** |

补丁 **0005** 是本次移植专门添加的：

```diff
/* rwnx_main.c */
static int rwnx_cfg80211_get_tx_power(struct wiphy *wiphy,
#if LINUX_VERSION_CODE >= KERNEL_VERSION(3, 8, 0)
    struct wireless_dev *wdev,
#endif
+#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 17, 0)
+int radio_idx, unsigned int link_id,
+#endif
    int *mbm)
```

Linux 6.17 将 `cfg80211_ops.get_tx_power` 的函数签名从 `(wiphy, wdev, mbm)` 改为 `(wiphy, wdev, radio_idx, link_id, mbm)`（支持多无线接口）。AIC8800 上游驱动未跟进此变更，编译时出现以下错误：

```
error: initialization of 'int (*)(struct wiphy *, struct wireless_dev *, int *)' 
       from incompatible pointer type ...
```

修复采用 `LINUX_VERSION_CODE >= KERNEL_VERSION(6, 17, 0)` 条件编译，保持对旧内核的兼容。

---

## 构建过程：错误与修复

### 错误 1：MODULE_SUBDIRS 路径错误（16:28 日志）

**错误现象**：
```
make: *** No rule to make target '...src/USB/driver_fw/drivers/aic8800/aic8800_fdrv/Makefile'
```

**原因**：最初设置的 MODULE_SUBDIRS 指向 `aic8800_fdrv` 叶子目录，该目录没有独立的 Makefile（由父目录 Makefile 通过 obj-m 包含）。

**修复**：改为指向父目录 `src/USB/driver_fw/drivers/aic8800`，其 Makefile 会编译：
- `aic_load_fw`（固件加载器，提供 `get_adap_test`、`get_userconfig_txpwr_idx` 等符号）
- `aic8800_fdrv`（WiFi 主驱动，依赖 aic_load_fw 导出的符号）

### 错误 2：Undefined symbols at modpost（16:31 日志）

**错误现象**：
```
ERROR: modpost: "get_adap_test" [aic8800_fdrv.ko] undefined!
ERROR: modpost: "get_userconfig_txpwr_idx" [aic8800_fdrv.ko] undefined!
ERROR: modpost: "get_adap_info" [aic8800_fdrv.ko] undefined!
... (共 8 个符号)
```

**原因**：与错误 1 同根——`aic_load_fw` 模块没有被编译，这些符号不存在于构建目录中，模块符号检查（modpost）失败。

**修复**：使用父目录后，`aic_load_fw` 和 `aic8800_fdrv` 在同一次 `make` 调用中编译，模块间符号依赖自动解决。

### 错误 3：ifeq 在 define 内部（Fix 4，21:42 日志）

**错误现象**：
```
/bin/sh: syntax error near unexpected token 'y,y'
make[2]: *** [... AIC8800_INSTALL_FIRMWARE] Error 2
```

**原因**：最初的写法将 `ifeq` 放在 `define` 块内部：
```makefile
# 错误写法
define AIC8800_INSTALL_FIRMWARE
ifeq ($(BR2_PACKAGE_AIC8800_USB),y)   # ← 这里的 ifeq 被 bash 展开，而非 make
    cp -r $(@D)/src/USB/...
else
    cp -r $(@D)/src/SDIO/...
endif
endef
```
Buildroot 的 `$(eval ...)` 宏会展开 `define` 块，当 hook 执行时，内容通过 shell 执行。bash 不知道 `ifeq` 之类的 make 语法，报错 `unexpected token 'y,y'`（即 `ifeq(y,y)` 被 bash 当作命令解析）。

**修复**：将 `ifeq` 移到 `define` 外层，定义两个独立的 `AIC8800_INSTALL_FIRMWARE` define（Make 允许在同一 ifeq/else 分支内各定义一个同名 define）：
```makefile
ifeq ($(BR2_PACKAGE_AIC8800_USB),y)
define AIC8800_INSTALL_FIRMWARE
    cp -r $(@D)/src/USB/...
endef
else
define AIC8800_INSTALL_FIRMWARE
    cp -r $(@D)/src/SDIO/...
endef
endif
```

**经验**：Buildroot 中 `define ... endef` 块内的所有内容最终通过 `/bin/sh` 执行，不能含有 make 特有语法（`ifeq`、`ifdef`、`$(call ...)` 等）。make 条件语句只能在 `define` 外层使用。

---

## 运行时行为

HAOS 启动时，kernel 自动通过 udev/modules.dep 加载 USB 驱动：

```
# 模块加载顺序（/etc/modules.d/ 或自动 udev）
aic_load_fw  → 固件加载器，探测 USB 设备 a69c:8d81
aic8800_fdrv → WiFi cfg80211 驱动，注册 wlan0 接口
aic_btusb    → Bluetooth USB HCI 驱动，注册 hci0
```

固件文件安装路径：`/lib/firmware/aic8800D80/`

WiFi 连接后，`wlan0` 接口由 NetworkManager（HAOS 使用的网络管理器）管理，通过 HAOS UI 的 Settings > System > Network 配置。蓝牙接口 `hci0` 由 BlueZ 管理，通过 `ha bluetooth` 服务集成到 HA。
