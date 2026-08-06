# 第 02 章：从 green 板级文件出发的改动

移植第一步是直接复制 `buildroot-external/board/nabucasa/green/` 下的所有文件到 `buildroot-external/board/rockchips/rk3528a_rock2a/`，再逐文件修改。本章记录每个文件的对比结果：哪些可以原样保留，哪些必须修改，以及修改原因。

---

## 文件一览

| 文件 | 结论 | 修改性质 |
|------|------|---------|
| `meta` | **必须修改** | 4 个字段不同，新增 2 个字段 |
| `cmdline.txt` | **必须修改** | 串口名 + earlycon 地址 + 追加参数 |
| `uboot-boot.ush` | **必须修改** | 移除 Green 专属按钮逻辑，修改 DTB 文件名 |
| `hassos-hook.sh` | **原样复用** | 内容完全通用 |
| `image-spl-spl.cfg` | **原样复用** | 内容完全通用 |
| `partition-spl-spl.cfg` | **必须修改** | 新增 uboot 分区描述 |
| `uboot.config` | **原样复用** | green 本身就是空文件 |
| `boot-env.txt` | **原样复用** | green 本身就是空文件 |
| `kernel.config` | **必须重写** | SoC 完全不同，无可复用内容 |

---

## meta

**green:**
```
BOARD_ID=green
BOARD_NAME="Home Assistant Green"
CHASSIS=embedded
BOOTLOADER=uboot
KERNEL_FILE=Image
PARTITION_TABLE_TYPE=hybrid
BOOT_SIZE=16M
BOOT_SPL=true
BOOT_SPL_SIZE=16M
BOOT_ENV_SIZE=0x8000
SUPERVISOR_MACHINE=green
SUPERVISOR_ARCH=aarch64
```

**rock2a:**
```
BOARD_ID=rock2a
BOARD_NAME="Radxa ROCK 2A"
CHASSIS=embedded
BOOTLOADER=uboot
KERNEL_FILE=Image
PARTITION_TABLE_TYPE=hybrid
BOOT_SIZE=16M
BOOT_SPL=true
BOOT_SPL_SIZE=16M
BOOT_ENV_SIZE=0x8000
DISK_SIZE=3G                   ← 新增
SUPERVISOR_MACHINE=qemuarm-64  ← 从 green 改
SUPERVISOR_ARCH=aarch64
```

改动点：
- `BOARD_ID` / `BOARD_NAME`：标识信息，改为 rock2a
- `SUPERVISOR_MACHINE`：green 是官方产品有专属 Supervisor image（`green`），rock2a 没有专属 image，用通用的 `qemuarm-64`（aarch64 架构的通用 ARM 机器标识）
- `DISK_SIZE=3G`：`genimage.cfg` 默认值为 **2G**（`${DISK_SIZE:-2G}`）。rock2a 配置了 `HASSIO_CORE_FULL=y`，构建时预装完整 HA Core 镜像（aarch64 约 750MB+），总产物体积超出默认 2G 上限，因此显式声明 3G

---

## cmdline.txt

**green:**
```
console=ttyS2,1500000n8 console=tty0
```

**rock2a:**
```
console=tty0 console=ttyS0,1500000n8 loglevel=7 earlycon=uart8250,mmio32,0xff9f0000 clk_ignore_unused pd_ignore_unused
```

改动点：

**1. 串口名从 `ttyS2` 改为 `ttyS0`**

这是 Rockchip BSP 内核与主线内核的命名分歧。Radxa 官方文档和 RadxaOS 将调试串口称为 UART2（`ttyFIQ0` / `ttyS2`），但主线内核按物理基地址顺序编号：`0xff9f0000` 这个控制器在主线中是 `uart0`，对应 `ttyS0`。详见 `haos-14-rockchip-uart-naming-confusion`。green 的 RK3566 调试串口恰好是 `ttyS2`，RK3528 不同。

**2. 新增 `earlycon=uart8250,mmio32,0xff9f0000`**

提前在内核启动早期开启 UART 输出，物理地址 `0xff9f0000` 是 RK3528 的调试串口基地址，是硬件事实，与命名无关。

**3. 新增 `clk_ignore_unused pd_ignore_unused`**

防止内核在启动阶段关掉"看起来未被使用"的时钟和电源域，避免 RK3528 在外设初始化完成前因电源域被关掉导致崩溃。这在 RK3528 主线支持尚不完整时是常用的安全选项。

**4. console 顺序决定 `/dev/console` 指向**

Linux 内核规则：**最后一个 `console=` 参数决定 `/dev/console` 的指向**。systemd 的启动状态信息只输出到 `/dev/console`，不会广播到所有 console。

若 `tty0` 排在最后 → `/dev/console` 指向 HDMI → UART 串口看不到任何 systemd 输出（服务启动进度全部消失，直到 getty 出现才恢复）。`ttyS0` 必须排在最后，使 `/dev/console` 指向 UART，串口才能看到完整启动日志。此问题首次在 OrangePi 3B 移植时发现，见 `haos-01-serial-log-display-fix`。

---

## uboot-boot.ush

两处实质改动：

**1. 移除 Green 专属的硬件复位按钮检测逻辑**

green 的脚本中有一段通过 I2C 读取 PMIC 寄存器检测按钮长按状态的代码（`i2c dev 0 / check_btn_pressed`），这是 HA Green 特有的硬件功能（板上有一颗 I2C PMIC 控制的开机/复位键）。ROCK 2A 没有此硬件，保留这段代码会让 U-Boot 尝试访问不存在的 I2C 设备，造成延时甚至报错。

green（删除的部分，约 20 行）：
```bash
i2c dev 0
setenv check_btn_pressed ' \
    i2c read 0x20 0xf0.1 1 ${loadaddr}; \
    ...'
setenv counter 0
while test ${counter} -lt 2; do
  ...
done
```

rock2a（移除全部按钮检测代码）。

**2. `fdtfile` 值不同**

```bash
# green:
ha_version="rk3566-ha-green.dtb"
setenv fdtfile $ha_version

# rock2a:
setenv fdtfile rk3528-rock-2a.dtb
```

**3. `part start` 查找 env 分区的方式**

green 使用硬编码分区号 `6`：
```bash
part start ${devtype} ${devnum} 6 dev_env
```

rock2a 使用分区标签名 `hassos-bootstate`：
```bash
part start ${devtype} ${devnum} hassos-bootstate mmc_env
```

两种方式都能找到同一个分区，标签名方式更清晰，分区号方式依赖固定布局。

**4. `bootargs_hassos` 中 `rootwait` 位置**

green 把 `rootwait` 放在 `bootargs_hassos` 里，rock2a 省略。`rootwait` 用于等待 MMC 设备就绪；从 SD 卡启动时 U-Boot 在加载内核前已与 SD 卡完成通信，内核启动时设备已就绪，`rootwait` 不是必须的。

---

## hassos-hook.sh

**完全相同，原样复用。**

```bash
function hassos_pre_image() {
    local BOOT_DATA="$(path_boot_dir)"
    cp "${BINARIES_DIR}/boot.scr" "${BOOT_DATA}/boot.scr"
    cp "${BINARIES_DIR}"/*.dtb "${BOOT_DATA}/"
    cp "${BOARD_DIR}/boot-env.txt" "${BOOT_DATA}/haos-config.txt"
    cp "${BOARD_DIR}/cmdline.txt" "${BOOT_DATA}/cmdline.txt"
}
function hassos_post_image() {
    convert_disk_image_xz
}
```

这是标准 U-Boot + SD/eMMC 板子的通用钩子，逻辑无需改动。

---

## image-spl-spl.cfg

**完全相同，原样复用。**

```
image spl.img {
    size = ${BOOT_SPL_SIZE}
    hdimage { partition-table-type = "none"; fill = "yes"; }
    partition uboot { offset = 32k; image = "u-boot-rockchip.bin"; }
}
```

所有 Rockchip SPL 方案均把 `u-boot-rockchip.bin` 写在 32K 偏移处，这是 RK iDB header 格式要求。

---

## partition-spl-spl.cfg

**green:**
```
partition spl {
    size = ${BOOT_SPL_SIZE}
    image = "spl.img"
    in-partition-table = "no"
    offset = 0
    holes = {"(0; 17k)"}
}
```

**rock2a:**
```
partition spl {
    size = ${BOOT_SPL_SIZE}
    image = "spl.img"
    in-partition-table = "no"
    offset = 0
    holes = {"(0; 17k)", "(8M; 16M)"}    ← 新增第二段 hole
}

partition uboot {                          ← 新增 uboot 分区描述
    size = 8M
    offset = 8M
    partition-type-uuid = "e3c9e316-0b5c-4db8-817d-f92df00215ae"
    # no image here - already contains data from spl.img
}
```

改动原因：rock2a 的 `BOOT_SPL_SIZE=16M` 分区实际上要划出一个 8M 的 U-Boot 区，`hdd-image.sh` 脚本中有对应的 `_fix_disk_spl_gpt` 函数处理。`holes` 中增加 `(8M; 16M)` 是为了告诉 genimage 不要在 8M 到 16M 范围内填充，该范围的数据已经在 `spl.img` 里了。

---

## kernel.config

green 的内容（RK3566 驱动）：
```
CONFIG_THERMAL_GOV_BANG_BANG=y
CONFIG_SENSORS_GPIO_FAN=y
CONFIG_KEYBOARD_GPIO=y
CONFIG_KEYBOARD_GPIO_POLLED=y
CONFIG_MMC_SDHCI_OF_DWCMSHC=y
# CONFIG_RTC_DRV_RK808 is not set
# CONFIG_DW_WATCHDOG is not set
```

rock2a 需要完全重写（RK3528 驱动）：
```
# CONFIG_CPU_FREQ_DEFAULT_GOV_ONDEMAND is not set
CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE=y
CONFIG_THERMAL_GOV_BANG_BANG=y
CONFIG_KEYBOARD_GPIO=y
CONFIG_MMC_SDHCI_OF_DWCMSHC=y
# CONFIG_DW_WATCHDOG is not set
# RK3528 GMAC 以太网
CONFIG_DWMAC_ROCKCHIP=y
CONFIG_STMMAC_ETH=y
# RK3528 USB（DWC3 + Inno USB2 PHY）
CONFIG_USB_XHCI_HCD=y
CONFIG_USB_XHCI_PLATFORM=y
CONFIG_USB_DWC3=y
CONFIG_USB_DWC3_HOST=y
CONFIG_USB_DWC3_OF_SIMPLE=y
CONFIG_PHY_ROCKCHIP_INNO_USB2=y
# RK3528 I2C
CONFIG_I2C_RK3X=y
# GPIO LED
CONFIG_LEDS_GPIO=y
CONFIG_LEDS_TRIGGER_DEFAULT_ON=y
# Docker iptables-nft（6.18+ 需要显式开启）
CONFIG_NETFILTER_XT_NAT=y
CONFIG_NETFILTER_XT_TARGET_MASQUERADE=y
CONFIG_NETFILTER_XT_TARGET_REDIRECT=y
```

这个文件是在 `kernel/v6.12.y/kernel-arm64-rockchip.config`（基础大配置）之上叠加的板级片段，只需要写 RK3528 特有的或需要调整的选项。green 里的 `SENSORS_GPIO_FAN` 和 `KEYBOARD_GPIO_POLLED` 是 HA Green 特有硬件需要的，rock2a 不用。新增的 USB 和以太网驱动项是基础配置里没有的，必须在这里补充。
