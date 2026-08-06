# AIC8800 WiFi/BT 集成指南 — Buildroot 外部包从零构建

本文记录为 Radxa Rock 3C 在 HAOS 中集成 AIC8800D80 无线芯片（WiFi + 蓝牙）的完整过程，涵盖从调研、包创建、补丁、defconfig 配置到服务部署的每一个步骤。

**前置假设**：读者熟悉 Buildroot 的基本概念（`BR2_EXTERNAL`、`defconfig`、`kernel-module` 宏），但不了解 AIC8800 芯片及其驱动结构。

---

## 一、背景与调研

### 1.1 芯片型号确认

Rock 3C 板载的无线芯片为 **AIC8800D80**，通过两条相互独立的总线提供 WiFi 和蓝牙功能：

| 功能 | 接口 | 内核视角 |
|------|------|----------|
| WiFi | SDIO（`sdmmc1`，即 `mmc2`） | 驱动匹配 VID/PID `0xC8A1:0x0082`，加载 KO 模块 |
| 蓝牙 | UART（`uart1`，地址 `fe650000`） | HCI over UART，需用户空间 `hciattach` 初始化 |

两条路径完全解耦：**WiFi 编译为内核模块，蓝牙不需要内核模块，仅需用户空间工具**。这一架构决定了后续的实现方式。

### 1.2 WiFi 硬件路径：SDIO → DTS 节点 → `wlan0`

WiFi 通过 SDIO 控制器枚举，内核 DTS 中负责它的节点为 `sdmmc1`（别名 `mmc2`）。

查看上游内核 DTS（`arch/arm64/boot/dts/rockchip/rk3566-rock-3c.dts`）：

```dts
/* 电源时序控制节点 */
sdio_pwrseq: sdio-pwrseq {
    compatible = "mmc-pwrseq-simple";
    clocks = <&rk809 1>;
    clock-names = "ext_clock";
    pinctrl-names = "default";
    pinctrl-0 = <&wifi_reg_on_h>;
    post-power-on-delay-ms = <100>;
    power-off-delay-us = <5000000>;
    reset-gpios = <&gpio0 RK_PC0 GPIO_ACTIVE_LOW>;
};

/* WiFi SDIO 控制器 */
&sdmmc1 {
    bus-width = <4>;
    cap-sd-highspeed;
    cap-sdio-irq;
    keep-power-in-suspend;
    mmc-pwrseq = <&sdio_pwrseq>;      /* 引用上面的电源时序 */
    non-removable;
    pinctrl-names = "default";
    pinctrl-0 = <&sdmmc1_bus4 &sdmmc1_clk &sdmmc1_cmd>;
    sd-uhs-sdr104;
    vmmc-supply = <&vcc3v3_sys>;
    vqmmc-supply = <&vcca1v8_pmu>;
    status = "okay";                   /* 已启用 */
};
```

**结论**：上游 DTS 中 `sdmmc1` 已正确配置并 `status = "okay"`，**无需修改 DTS**。内核加载 `aic8800_fdrv.ko` 后，驱动匹配 SDIO 设备，`wlan0` 自动出现。

### 1.3 BT 硬件路径：UART1 → DTS 节点 → `hciattach` → `hci0`

蓝牙走 `uart1`（物理地址 `fe650000`），支持 CTS/RTS 硬件流控。上游 DTS：

```dts
&uart1 {
    pinctrl-names = "default";
    pinctrl-0 = <&uart1m0_ctsn &uart1m0_rtsn &uart1m0_xfer>;
    status = "okay";    /* 已启用，含 CTS/RTS */
};
```

`uart1` 在用户空间出现为 `/dev/ttyS1`，波特率设定为 **1.5 Mbaud**。UART 准备好后，必须由用户空间运行 `hciattach` 将其注册为 HCI 设备，才会出现 `hci0`。

**结论**：DTS 同样无需修改，但蓝牙需要额外的用户空间服务（第五章详述）。

### 1.4 驱动仓库来源与参考实现

- **驱动仓库**：[radxa-pkg/aic8800](https://github.com/radxa-pkg/aic8800)，由 Radxa 维护，针对 RK3566 板子打包。
- **参考实现**：Armbian 对 Rock 3C 的支持，确认了使用 `hciattach -r`（HCI reset 模式）初始化蓝牙的正确方法，而**不使用** `bt_test` 工具（该工具依赖私有二进制，与 HAOS 目标不符）。
- **固件来源**：驱动仓库 `src/SDIO/driver_fw/fw/aic8800D80/` 目录包含 WiFi 所需的全部固件文件，通过构建钩子安装到 `/lib/firmware/aic8800D80/`。蓝牙无需单独固件文件。

---

## 二、创建 Buildroot 外部包

包目录位于 `buildroot-external/package/aic8800/`，包含以下文件：

```
buildroot-external/package/aic8800/
├── Config.in
├── aic8800.mk
├── aic-bluetooth            ← BT 初始化脚本模板（含 @UART_DEV@ @BAUD@ 占位符）
├── aic-bluetooth.service   ← systemd service 模板（含 @UART_DEV@ @UART_DEV_UNIT@ 占位符）
├── 70-aic-bluetooth.preset ← systemd preset，声明服务默认启用
├── 0001-fix-sdio-firmware-path.patch
├── 0002-fix-sdio-fall-through.patch
├── 0003-fix-lower-debug-log-level.patch
└── 0004-fix-missing-vmalloc-include.patch
```

补丁文件将在第三章详述，本章聚焦包定义本身。

### 2.1 `Config.in`：包选项设计

```kconfig
config BR2_PACKAGE_AIC8800
    bool "aic8800"
    depends on BR2_LINUX_KERNEL
    help
      AIC8800 WiFi/BT driver for SDIO interface.
      Rock 3C uses AIC8800D80 variant.

      https://github.com/radxa-pkg/aic8800

if BR2_PACKAGE_AIC8800

config BR2_PACKAGE_AIC8800_SDIO
    bool "SDIO support"
    default y
    help
      Enable SDIO interface support for AIC8800 WiFi.

config BR2_PACKAGE_AIC8800_FIRMWARE
    bool "Install firmware files"
    default y
    help
      Install AIC8800D80 firmware files to /lib/firmware/aic8800D80.

config BR2_PACKAGE_AIC8800_BT
    bool "Bluetooth HCI UART service"
    default n
    help
      Install aic-bluetooth systemd service to initialize AIC8800
      Bluetooth over UART using hciattach (-r reset then re-attach).

      Requires bluez5_utils (hciattach) to be present in the system.

if BR2_PACKAGE_AIC8800_BT

config BR2_PACKAGE_AIC8800_BT_UART_DEV
    string "UART device"
    default "/dev/ttyS1"
    help
      UART device node for Bluetooth HCI.
      Rock 3C: /dev/ttyS1 (uart1, fe650000, with CTS/RTS)

config BR2_PACKAGE_AIC8800_BT_BAUD
    string "UART baudrate"
    default "1500000"
    help
      UART baudrate for Bluetooth HCI. AIC8800D80 uses 1500000.

endif # BR2_PACKAGE_AIC8800_BT

endif # BR2_PACKAGE_AIC8800
```

设计要点：
- 主包 `BR2_PACKAGE_AIC8800` 依赖 `BR2_LINUX_KERNEL`，因为它是内核模块。
- `SDIO` 和 `FIRMWARE` 作为子选项，均默认启用，保留关闭的可能性（如测试时只需驱动不需固件）。
- `BR2_PACKAGE_AIC8800_BT` 默认关闭，通过 defconfig/menuconfig 按需启用，UART 设备和波特率以字符串选项暴露，使同一个包可服务于 UART 引脚不同的板子（如第二块使用 AIC8800D80 的板子可能是 `/dev/ttyS3`）。

### 2.2 `aic8800.mk`：核心构建逻辑

```makefile
AIC8800_VERSION = 445a655fc5fb8deb3f0a558e39c8f9da295c0831
AIC8800_SITE = $(call github,radxa-pkg,aic8800,$(AIC8800_VERSION))
AIC8800_LICENSE = GPL-3.0
AIC8800_LICENSE_FILES = LICENSE

AIC8800_MODULE_SUBDIRS = src/SDIO/driver_fw/driver/aic8800

AIC8800_MODULE_MAKE_OPTS = \
    CONFIG_AIC_WLAN_SUPPORT=m \
    CONFIG_AIC8800_WLAN_SUPPORT=m \
    CONFIG_SDIO_SUPPORT=y

# --- WiFi 固件 ---
ifeq ($(BR2_PACKAGE_AIC8800_FIRMWARE),y)
define AIC8800_INSTALL_FIRMWARE
    mkdir -p $(TARGET_DIR)/lib/firmware/aic8800D80
    cp -r $(@D)/src/SDIO/driver_fw/fw/aic8800D80/* \
        $(TARGET_DIR)/lib/firmware/aic8800D80/
endef
AIC8800_POST_INSTALL_TARGET_HOOKS += AIC8800_INSTALL_FIRMWARE
endif

# --- 蓝牙 HCI 服务（板级参数由 Kconfig 注入）---
ifeq ($(BR2_PACKAGE_AIC8800_BT),y)
AIC8800_BT_UART_DEV  = $(call qstrip,$(BR2_PACKAGE_AIC8800_BT_UART_DEV))
AIC8800_BT_BAUD      = $(call qstrip,$(BR2_PACKAGE_AIC8800_BT_BAUD))
# /dev/ttyS1 → dev-ttyS1.device（systemd 设备单元名）
AIC8800_BT_UART_UNIT = $(subst /,-,$(AIC8800_BT_UART_DEV:/%=%)).device

define AIC8800_INSTALL_BT
    $(INSTALL) -D -m 0755 $(BR2_EXTERNAL_HAOS_PATH)/package/aic8800/aic-bluetooth \
        $(TARGET_DIR)/usr/libexec/aic-bluetooth
    $(SED) 's|@UART_DEV@|$(AIC8800_BT_UART_DEV)|g' \
        $(TARGET_DIR)/usr/libexec/aic-bluetooth
    $(SED) 's|@BAUD@|$(AIC8800_BT_BAUD)|g' \
        $(TARGET_DIR)/usr/libexec/aic-bluetooth
    $(INSTALL) -D -m 0644 $(BR2_EXTERNAL_HAOS_PATH)/package/aic8800/aic-bluetooth.service \
        $(TARGET_DIR)/usr/lib/systemd/system/aic-bluetooth.service
    $(SED) 's|@UART_DEV@|$(AIC8800_BT_UART_DEV)|g' \
        $(TARGET_DIR)/usr/lib/systemd/system/aic-bluetooth.service
    $(SED) 's|@UART_DEV_UNIT@|$(AIC8800_BT_UART_UNIT)|g' \
        $(TARGET_DIR)/usr/lib/systemd/system/aic-bluetooth.service
    $(INSTALL) -D -m 0644 $(BR2_EXTERNAL_HAOS_PATH)/package/aic8800/70-aic-bluetooth.preset \
        $(TARGET_DIR)/usr/lib/systemd/system-preset/70-aic-bluetooth.preset
endef
AIC8800_POST_INSTALL_TARGET_HOOKS += AIC8800_INSTALL_BT
endif

$(eval $(kernel-module))
$(eval $(generic-package))
```

关键设计决策：

**`AIC8800_MODULE_SUBDIRS`**：驱动仓库包含多种接口（USB、SDIO、PCIe）的子目录，只需指向 SDIO 路径，避免编译无关代码。Buildroot 的 `kernel-module` 宏会在该子目录内执行 `make modules`。

**`kernel-module` + `generic-package` 双宏**：`kernel-module` 处理内核模块的编译与安装（`make modules_install`），`generic-package` 提供标准的下载、解压、打补丁等框架。两者需同时调用。

**`AIC8800_INSTALL_FIRMWARE` hook**：固件文件不通过 `make modules_install` 安装，而是通过 `POST_INSTALL_TARGET_HOOKS` 在模块安装完成后执行自定义拷贝。目标路径 `/lib/firmware/aic8800D80/` 必须与第三章补丁 0001 中修正的固件路径完全一致。

**`AIC8800_INSTALL_BT` hook**：蓝牙服务文件以模板形式存放在包目录中（含 `@UART_DEV@`、`@BAUD@`、`@UART_DEV_UNIT@` 占位符），安装时通过 `$(SED)` 就地替换为 Kconfig 配置的实际值。`AIC8800_BT_UART_UNIT` 的计算将 `/dev/ttyS1` 转换为 systemd 设备单元语法 `dev-ttyS1.device`（去掉前导 `/`，内部 `/` 替换为 `-`）。

### 2.3 注册到 BR2_EXTERNAL

在 HAOS 项目中，外部包通过两个文件注册：

**`buildroot-external/external.mk`**（自动发现，无需手动修改）：
```makefile
include $(sort $(wildcard $(BR2_EXTERNAL_HAOS_PATH)/package/*/*.mk))
```
只要 `.mk` 文件放在正确目录，构建系统自动包含它。

**`buildroot-external/Config.in`**（需手动追加一行）：
```kconfig
source "$BR2_EXTERNAL_HAOS_PATH/package/aic8800/Config.in"
```
这使得 `BR2_PACKAGE_AIC8800` 等配置项在 `menuconfig` 和 `defconfig` 中可见。

---

## 三、补丁集

驱动仓库源码面向 Android/Radxa 原厂系统开发，直接用于 HAOS 的 Linux 6.12 内核时有四处问题需要修正。补丁命名遵循 Buildroot 惯例（`NNNN-description.patch`），均位于包目录下，构建时自动应用。

### 3.1 `0001-fix-sdio-firmware-path.patch`：固件路径修正

**问题**：驱动源码中固件加载路径硬编码为 Android 风格的 `/vendor/etc/firmware`，在 HAOS 的标准 Linux 文件系统中该目录不存在。

**修改**（`src/SDIO/driver_fw/driver/aic8800/aic8800_bsp/Makefile`）：
```diff
-CONFIG_AIC_FW_PATH = "/vendor/etc/firmware"
-#CONFIG_AIC_FW_PATH = "/lib/firmware/aic8800D80"
+#CONFIG_AIC_FW_PATH = "/vendor/etc/firmware"
+CONFIG_AIC_FW_PATH = "/lib/firmware/aic8800D80"
```

此路径与 `aic8800.mk` 中 `AIC8800_INSTALL_FIRMWARE` hook 的目标路径保持一致——固件安装到哪，驱动就从哪加载。

### 3.2 `0002-fix-sdio-fall-through.patch`：隐式 fallthrough 警告

**问题**：Linux 6.12 内核使用 `-Wimplicit-fallthrough` 并将其升级为错误，驱动中有 3 处 `switch-case` 的 `// no break` 注释不被编译器识别为合法的 fallthrough 标记，导致编译失败。

**修改**（`rwnx_main.c`，三处）：
```diff
 // no break
+__attribute__((__fallthrough__));
 case NL80211_IFTYPE_AP:
```

`__attribute__((__fallthrough__))` 是 C 标准兼容的注解，优于 GCC 专属的 `/* fallthrough */` 注释形式。

### 3.3 `0003-fix-lower-debug-log-level.patch`：日志级别降低

**问题**：驱动默认将调试级别设置为全量输出（`LOGERROR|LOGINFO|LOGDEBUG|LOGTRACE`），导致内核日志被大量驱动调试信息淹没，严重影响系统可用性。

**修改**（`aic_bsp_main.c` 和 `rwnx_main.c`）：
```diff
-int aicwf_dbg_level_bsp = LOGERROR|LOGINFO|LOGDEBUG|LOGTRACE;
+int aicwf_dbg_level_bsp = LOGERROR;

-int aicwf_dbg_level = LOGERROR|LOGINFO|LOGDEBUG|LOGTRACE|LOGFW;
+int aicwf_dbg_level = LOGERROR;
```

生产环境只保留错误级别日志，需要调试时可在运行时通过 `aicwf_dbg_level` 模块参数动态调整。

### 3.4 `0004-fix-missing-vmalloc-include.patch`：缺失头文件

**问题**：Linux 6.x 将部分头文件拆分重组，`vmalloc.h` 不再被其他头文件隐式包含，导致编译时 `vmalloc`/`vfree` 函数未声明。

**修改**（`aic8800d80n_compat.c`）：
```diff
 #include "aic8800d80n_compat.h"
+#include <linux/vmalloc.h>
 #include "aic_bsp_export.h"
```

---

## 四、defconfig 集成

在板级 `defconfig` 中启用第二章定义的包配置项，使其纳入构建目标。

编辑 `buildroot-external/configs/rk3566_rock3c_defconfig`，追加六行：

```kconfig
BR2_PACKAGE_AIC8800=y
BR2_PACKAGE_AIC8800_SDIO=y
BR2_PACKAGE_AIC8800_FIRMWARE=y
BR2_PACKAGE_AIC8800_BT=y
BR2_PACKAGE_AIC8800_BT_UART_DEV="/dev/ttyS1"
BR2_PACKAGE_AIC8800_BT_BAUD="1500000"
```

各行作用：
- `BR2_PACKAGE_AIC8800=y`：触发驱动模块编译（依赖 `BR2_LINUX_KERNEL`）
- `BR2_PACKAGE_AIC8800_SDIO=y`：向 `AIC8800_MODULE_MAKE_OPTS` 传入 `SDIO` 相关编译标志
- `BR2_PACKAGE_AIC8800_FIRMWARE=y`：触发 `AIC8800_INSTALL_FIRMWARE` hook，将固件拷贝到目标文件系统
- `BR2_PACKAGE_AIC8800_BT=y`：触发 `AIC8800_INSTALL_BT` hook，安装模板并替换占位符
- `BR2_PACKAGE_AIC8800_BT_UART_DEV` / `BR2_PACKAGE_AIC8800_BT_BAUD`：Rock 3C 的 UART 参数，注入到模板中

> **注意**：`BR2_PACKAGE_AIC8800_SDIO` 虽然在 `Config.in` 中默认为 `y`，仍需显式写入 `defconfig`，否则 `make rk3566_rock3c-savedefconfig` 在精简 defconfig 时会将其丢弃，导致下次重新配置时行为不一致。同理，带默认值的字符串选项也需显式写入。

---

## 五、蓝牙 HCI 服务集成

WiFi 在内核模块加载后由内核自主完成初始化，无需用户空间介入。蓝牙则不同：虽然 DTS 中 `uart1` 节点存在，内核本身并不知道 UART 上连接的是 HCI 蓝牙控制器，需要用户空间程序通过 `hciattach` 将 `/dev/ttyS1` 注册为 HCI 设备。

### 5.1 方案选型

调研了两种初始化方式：

| 方式 | 工具 | 问题 |
|------|------|------|
| `bt_test` | AIC 私有工具 | 闭源二进制，与 HAOS 交叉编译流程不兼容 |
| `hciattach -r` | 标准 `bluez-utils` | 开源，Armbian Rock 3C 验证可用 |

选择 `hciattach` 方案。AIC8800D80 的蓝牙控制器上电后需要先通过 `hciattach -r` 执行一次 HCI reset，再重新以普通模式 attach，才能正常工作（直接 attach 不 reset 会导致 `hci0` 出现但无法使用）。

`hciattach` 由 Buildroot 内置的 `bluez5_utils` 包提供，HAOS 的 `generic_aarch64_defconfig` 基础配置已包含该包，rock3c 继承后无需额外声明。

### 5.2 实现层选择：package 层而非 board 层

蓝牙初始化涉及两个板级参数（UART 设备节点、波特率），它们在不同板子上可能不同，但**初始化逻辑本身与芯片绑定，不与特定板子绑定**。因此采用与 `pi-bluetooth` 类似的方案：将服务文件作为模板置于 `package/aic8800/` 中，UART 参数通过 Kconfig 配置项注入，在构建时由 `.mk` 文件完成替换。

这样，未来第二块使用 AIC8800D80 的板子只需在其 `defconfig` 中声明正确的 UART 设备，无需修改任何 package 代码，也无需复制 board overlay 文件。

### 5.3 模板文件：`aic-bluetooth`

存放于 `buildroot-external/package/aic8800/aic-bluetooth`，包含 `@UART_DEV@` 和 `@BAUD@` 占位符，构建时由 `AIC8800_INSTALL_BT` hook 通过 `$(SED)` 替换为 defconfig 中配置的实际值：

```sh
#!/bin/sh
UART_DEV="@UART_DEV@"   # 替换为 BR2_PACKAGE_AIC8800_BT_UART_DEV
BAUD="@BAUD@"           # 替换为 BR2_PACKAGE_AIC8800_BT_BAUD

if [ ! -c "${UART_DEV}" ]; then
    echo "aic-bluetooth: ${UART_DEV} not found, exiting"
    exit 1
fi

# 步骤一：带 HCI reset 标志的 attach（-r），完成后终止该进程
hciattach -n -r -s "${BAUD}" "${UART_DEV}" any "${BAUD}" flow nosleep \
    >/dev/null 2>&1 &
RESET_PID=$!
sleep 2
kill "${RESET_PID}" 2>/dev/null
wait "${RESET_PID}" 2>/dev/null
sleep 1

# 步骤二：正常 attach（exec 替换 shell，让 systemd 直接追踪 hciattach 的 PID）
exec hciattach -n -s "${BAUD}" "${UART_DEV}" any "${BAUD}" flow nosleep
```

`-n` 标志（不 fork 到后台）使 `hciattach` 保持前台运行，这是 `Type=simple` 服务正确追踪进程生命周期的前提。

### 5.4 模板文件：`aic-bluetooth.service`

存放于 `buildroot-external/package/aic8800/aic-bluetooth.service`，同样含占位符。`@UART_DEV_UNIT@` 由 `.mk` 中的 make 变量计算得出（`/dev/ttyS1` → `dev-ttyS1.device`）：

```ini
[Unit]
Description=AIC8800 Bluetooth HCI attach
After=@UART_DEV_UNIT@
ConditionPathExists=@UART_DEV@

[Service]
Type=simple
ExecStart=/usr/libexec/aic-bluetooth
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

- `After=@UART_DEV_UNIT@`：声明对 UART 设备节点的启动顺序依赖，确保设备就绪后再执行脚本。
- `ConditionPathExists=@UART_DEV@`：若设备节点不存在则静默跳过，避免无必要的 failure 日志。

### 5.5 `70-aic-bluetooth.preset`：自动 enable

```
enable aic-bluetooth.service
```

systemd 在首次启动时读取 preset 文件，决定服务是否自动启用。不依赖 `.mk` 文件中的 `systemctl enable` 调用，符合 HAOS rootfs（SquashFS 只读挂载）的设计约束。

---

## 六、构建与验证

### 6.1 清理与编译

如果此前已成功编译过其他目标，切换到 rock3c 之前需清理：

```bash
# 进入构建容器
./scripts/enter.sh

# 清理（切换目标时必须执行）
make distclean

# 配置并构建
make rk3566_rock3c
```

若只修改了 `buildroot-external/` 中已有包的内容（如 `.mk` 文件或补丁），无需 `distclean`，可以强制重建特定包：

```bash
make aic8800-dirclean
make aic8800
make
```

### 6.2 产物检查

构建完成后，验证关键文件是否进入目标文件系统：

```bash
# WiFi 内核模块
find output/target/lib/modules -name "aic8800*.ko" 2>/dev/null

# WiFi 固件
ls output/target/lib/firmware/aic8800D80/

# 蓝牙服务文件
ls output/target/usr/lib/systemd/system/aic-bluetooth.service
ls output/target/usr/libexec/aic-bluetooth
ls output/target/usr/lib/systemd/system-preset/70-aic-bluetooth.preset
```

### 6.3 RAUC OTA 升级

编译产物 `output/images/haos_rk3566-rock3c-<version>.raucb` 通过 RAUC 在线升级部署到设备。由于文件较大，不能直接用 `rauc install http://...`（有大小限制），需先下载到 `/mnt/data/`：

在开发机上启动临时 HTTP 服务：
```bash
cd output/images
python3 -m http.server 8080
```

在设备串口终端执行：
```bash
# 下载升级包（替换为实际 IP 和版本号）
curl -o /mnt/data/haos_rk3566-rock3c-17.1.raucb http://<dev_machine_ip>:8080/haos_rk3566-rock3c-17.1.raucb

# 安装
rauc install /mnt/data/haos_rk3566-rock3c-17.1.raucb

# 清理并重启
rm /mnt/data/haos_rk3566-rock3c-17.1.raucb
reboot
```

### 6.4 重启后 WiFi 验证

```bash
# 确认模块已加载
lsmod | grep aic8800

# 确认 wlan0 接口存在
ip link show wlan0

# 查看固件加载日志（可选）
dmesg | grep -i "aicwf\|aic8800\|wlan"
```

正常输出：`wlan0` 显示 MAC 地址（`94:ba:06:49:89:c8` 为 Rock 3C 示例），状态为 `UP`。

### 6.5 重启后蓝牙验证

```bash
# 确认服务已启动并运行
systemctl status aic-bluetooth

# 确认 hci0 设备存在
hciconfig hci0

# 查看服务日志
journalctl -u aic-bluetooth --no-pager
```

`systemctl status` 应显示 `active (running)`；`hciconfig hci0` 应显示类似：

```
hci0:   Type: Primary  Bus: UART
        BD Address: XX:XX:XX:XX:XX:XX  ACL MTU: 1021:8  SCO MTU: 255:12
        UP RUNNING
```

若服务启动失败，优先检查 `journalctl -u aic-bluetooth` 的错误信息，常见问题为 `/dev/ttyS1` 不存在或权限不足。
