# 第05章：U-Boot 启动脚本与 A/B 槽位

> **前置阅读**：[第04章](rock3c-04-rk3566-boot-chain) — 了解 U-Boot 在启动链中的位置  
> **下一章**：[06_device_tree.md](rock3c-06-device-tree)

---

## 1. 启动脚本的文件格式

U-Boot 不能直接执行文本脚本，需要先编译为二进制格式。这个过程由 `mkimage` 工具完成：

```
uboot-boot.ush（纯文本，U-Boot 脚本语法）
    ↓  mkimage -A arm64 -T script -C none
boot.scr（二进制格式，含校验头）
→ 安装到 boot.vfat 分区根目录
```

这个转换在 Buildroot 构建时自动进行，由 defconfig 中的两行配置驱动：

```kconfig
BR2_PACKAGE_HOST_UBOOT_TOOLS_BOOT_SCRIPT=y
BR2_PACKAGE_HOST_UBOOT_TOOLS_BOOT_SCRIPT_SOURCE="$(BR2_EXTERNAL_HASSOS_PATH)/board/rockchips/rk3566_rock3c/uboot-boot.ush"
```

---

## 2. U-Boot 通用配置片段

在解析启动脚本前，先看 `bootloader/uboot.config`。这是所有使用 U-Boot 的板子共享的配置片段，叠加在 U-Boot 的 `rock-3c-rk3566_defconfig` 之上：

```kconfig
# CONFIG_LOCALVERSION_AUTO is not set   ← 不自动追加 git hash 到版本号
CONFIG_DISTRO_DEFAULTS=y               ← 启用 U-Boot distro 启动默认行为
# CONFIG_EXPERT is not set
# CONFIG_DISPLAY_CPUINFO is not set     ← 关闭 CPU 信息打印（加快启动）
# CONFIG_DISPLAY_BOARDINFO is not set   ← 关闭板信息打印（加快启动）
CONFIG_BOOTDELAY=-2                    ← 不等待用户输入，直接执行 boot 命令
CONFIG_SYS_PROMPT="HAOS> "            ← 串口提示符（调试用）
# CONFIG_ISO_PARTITION is not set
CONFIG_EFI_PARTITION=y                 ← 启用 EFI/GPT 分区表支持
CONFIG_FS_EXT4=y                       ← 支持读取 ext4（data 分区）
CONFIG_FS_FAT=y                        ← 支持读取 FAT32（boot 分区）
CONFIG_FS_SQUASHFS=y                   ← 支持挂载 squashfs（内核分区）
# CONFIG_ENV_IS_IN_FAT is not set       ← 不把 U-Boot 环境存在 FAT 分区
# CONFIG_ENV_IS_IN_EXT4 is not set      ← 不把 U-Boot 环境存在 ext4 分区
CONFIG_ENV_IS_NOWHERE=y                ← U-Boot 环境不持久化（HAOS 自己管理）
# CONFIG_EFI_LOADER is not set          ← 关闭 UEFI 启动管理器（不需要）
CONFIG_CMD_SETEXPR=y                   ← 启用 setexpr 命令（数值运算，脚本用）
CONFIG_CMD_FILEENV=y                   ← 启用 fileenv 命令（从文件读取环境变量）
CONFIG_CMD_SQUASHFS=y                  ← 启用 sqfsls/sqfsload 命令
CONFIG_LZO=y                          ← 支持 LZO 解压（squashfs）
# CONFIG_DFU is not set                 ← 关闭 DFU 更新模式
```

**关键点**：`CONFIG_ENV_IS_NOWHERE=y` 意味着 U-Boot 的 `saveenv` 命令什么都不做。HAOS 不依赖 U-Boot 自身的环境存储，而是通过 `hassos-bootstate` 分区（裸块读写）保存 A/B 状态。

---

## 3. `uboot-boot.ush` 完整逐行解析

下面按执行顺序分段解析完整的启动脚本。

### 3.1 定位 bootstate 分区并读取 A/B 状态

```sh
part start ${devtype} ${devnum} hassos-bootstate mmc_env
${devtype} dev ${devnum}
```

- `devtype` 和 `devnum` 由 U-Boot distro-defaults 框架在找到可启动设备后自动设置（如 `mmc 1`）
- `part start ... hassos-bootstate mmc_env`：找到名为 `hassos-bootstate` 的分区，把它的起始扇区号存入变量 `mmc_env`

```sh
setenv loadbootstate " \
    echo 'loading env...'; \
    ${devtype} read ${ramdisk_addr_r} ${mmc_env} 0x40; \
    env import -c ${ramdisk_addr_r} 0x8000;"
```

- `${devtype} read ... ${mmc_env} 0x40`：从 `mmc_env` 扇区读取 0x40 = 64 个扇区（= 32KB）到内存
- `env import -c ... 0x8000`：将这 32KB 数据解析为 U-Boot 环境变量（带 CRC 校验）

```sh
setenv storebootstate " \
    echo 'storing env...'; \
    env export -c -s 0x8000 ${ramdisk_addr_r} BOOT_ORDER BOOT_A_LEFT BOOT_B_LEFT MACHINE_ID; \
    ${devtype} write ${ramdisk_addr_r} ${mmc_env} 0x40;"
```

- `env export -c -s 0x8000`：仅导出 4 个变量（`BOOT_ORDER`/`BOOT_A_LEFT`/`BOOT_B_LEFT`/`MACHINE_ID`），带 CRC，写入 32KB 缓冲区
- `${devtype} write ...`：把缓冲区写回 `hassos-bootstate` 分区

> 这就是为什么 defconfig 中需要 `BOOT_ENV_SIZE=0x8000`（meta 文件）—— 它决定了 bootstate 分区的逻辑大小。

### 3.2 初始化默认值

```sh
run loadbootstate
test -n "${BOOT_ORDER}" || setenv BOOT_ORDER "A B"
test -n "${BOOT_A_LEFT}" || setenv BOOT_A_LEFT 3
test -n "${BOOT_B_LEFT}" || setenv BOOT_B_LEFT 3
```

从磁盘加载状态后，如果第一次启动（变量为空），设置默认值：优先尝试槽 A，每个槽最多尝试 3 次。

```sh
test -n "${MACHINE_ID}" || setenv BOOT_CONDITION "systemd.condition-first-boot=true"
```

如果 `MACHINE_ID` 为空（首次启动），向内核传入 `systemd.condition-first-boot=true` 参数，使 systemd 知道这是初次启动（触发 `ConditionFirstBoot=yes` 的服务单元执行）。

### 3.3 构造内核命令行参数

```sh
setenv bootargs_hassos "zram.enabled=1 zram.num_devices=3 systemd.machine_id=${MACHINE_ID} fsck.repair=yes ${BOOT_CONDITION}"
```

这是所有槽位共享的内核参数：
- `zram.enabled=1 zram.num_devices=3`：启用 ZRAM，创建 3 个设备（/dev/zram0~2，分别用于 swap/tmp/log）
- `systemd.machine_id=${MACHINE_ID}`：告诉 systemd 使用这个预设的机器 ID（保持升级后 ID 不变）
- `fsck.repair=yes`：fsck 遇到文件系统错误时自动修复（而非报错退出）

```sh
setenv bootargs_a "root=PARTUUID=8d3d53e3-6d49-4c38-8349-aff6859e82fd ro rootwait"
setenv bootargs_b "root=PARTUUID=a3ec664e-32ce-4665-95ea-7ae90ce9aa20 ro rootwait"
```

两个槽位各自的 root 分区由 **PARTUUID** 唯一标识（而不用 `/dev/mmcblk1p5` 这样的随机设备名）。这两个 UUID 与 `genimage/partitions-os-hybrid.cfg` 中 `hassos-system0` 和 `hassos-system1` 的 `partition-uuid` 完全一致。

### 3.4 读取用户自定义参数

```sh
part number ${devtype} ${devnum} hassos-boot boot_partnum

if test -e ${devtype} ${devnum}:${boot_partnum} haos-config.txt; then
  fatload ${devtype} ${devnum}:${boot_partnum} ${ramdisk_addr_r} haos-config.txt
  env import -t ${ramdisk_addr_r} ${filesize}
fi
```

从 boot 分区的 `haos-config.txt` 读取用户自定义 U-Boot 环境变量（如自定义 `overlays`）。`board/rockchips/rk3566_rock3c/boot-env.txt` 是这个文件的模板，默认为空。

### 3.5 读取内核 cmdline 追加参数

```sh
fileenv ${devtype} ${devnum}:${boot_partnum} ${ramdisk_addr_r} cmdline.txt cmdline
```

`fileenv` 命令（需要 `CONFIG_CMD_FILEENV=y`）从 FAT 分区读取 `cmdline.txt` 文件内容，存入 `cmdline` 变量。

`board/rockchips/rk3566_rock3c/cmdline.txt` 的内容是：

```
console=tty0 console=ttyS2,1500000n8 loglevel=7 earlycon=uart8250,mmio32,0xfe660000
```

- `console=tty0`：内核日志同时输出到显示器
- `console=ttyS2,1500000n8`：内核日志输出到 UART2（即调试串口），1.5 Mbaud，8N1
- `loglevel=7`：日志级别调试（最详细）
- `earlycon=uart8250,mmio32,0xfe660000`：在 serial 驱动加载前就开始输出（earlycon），地址 `0xfe660000` 是 RK3566 UART2 的物理地址

### 3.6 加载设备树

```sh
setenv fdtfile rk3566-rock-3c.dtb
echo "Loading standard device tree ${fdtfile}"
fatload ${devtype} ${devnum}:${boot_partnum} ${fdt_addr_r} ${fdtfile}
fdt addr ${fdt_addr_r}
```

从 boot 分区（FAT32）加载 `rk3566-rock-3c.dtb` 到 `fdt_addr_r` 内存地址，并将当前 FDT 工作地址设为该地址。

### 3.7 加载设备树 overlay

```sh
fdt resize 65536
for overlay_file in ${overlays}; do
  if fatload ${devtype} ${devnum}:${boot_partnum} ${ramdisk_addr_r} overlays/${overlay_file}.dtbo; then
    echo "Applying kernel provided DT overlay ${overlay_file}.dtbo"
    fdt apply ${ramdisk_addr_r} || setenv overlay_error "true"
  fi
done
if test "${overlay_error}" = "true"; then
  echo "Error applying DT overlays, restoring original DT"
  fatload ${devtype} ${devnum}:${boot_partnum} ${fdt_addr_r} ${fdtfile}
fi
```

如果用户在 `haos-config.txt` 中设置了 `overlays=xxx yyy`，则依次从 `boot/overlays/` 目录加载 `.dtbo` 并 `fdt apply`。任一 overlay 应用失败时，重新加载原始 DTB（错误恢复）。

### 3.8 A/B 槽位选择与内核加载

```sh
setenv bootargs
for BOOT_SLOT in "${BOOT_ORDER}"; do
  if test "x${bootargs}" != "x"; then
    # skip remaining slots
  elif test "x${BOOT_SLOT}" = "xA"; then
    if test ${BOOT_A_LEFT} -gt 0; then
      setexpr BOOT_A_LEFT ${BOOT_A_LEFT} - 1
      echo "Trying to boot slot A, ${BOOT_A_LEFT} attempts remaining. Loading kernel ..."
      part number ${devtype} ${devnum} hassos-kernel0 kernel_partnum
      if load ${devtype} ${devnum}:${kernel_partnum} ${kernel_addr_r} Image; then
          setenv bootargs "${bootargs_hassos} ${bootargs_a} rauc.slot=A ${cmdline}"
      fi
    fi
  elif test "x${BOOT_SLOT}" = "xB"; then
    # 类似 A 槽的逻辑，使用 hassos-kernel1 和 bootargs_b
  fi
done
```

关键逻辑：
1. 遍历 `BOOT_ORDER`（初始值为 `"A B"`，即先 A 后 B）
2. 对于每个槽，检查剩余尝试次数（`BOOT_A_LEFT > 0`）
3. 如果满足，将尝试次数减 1（`BOOT_A_LEFT - 1`），尝试从对应内核分区加载 `Image`
4. **加载成功才设置 `bootargs`**（加载失败则 `bootargs` 保持为空，继续尝试下一个槽）
5. `rauc.slot=A` 或 `rauc.slot=B` 告诉内核当前运行在哪个槽（RAUC 读取此参数）

### 3.9 启动或重置

```sh
if test -n "${bootargs}"; then
  run storebootstate        # 写回更新后的计数器
else
  echo "No valid slot found, resetting tries to 3"
  setenv BOOT_A_LEFT 3
  setenv BOOT_B_LEFT 3
  run storebootstate
  reset                     # 重置计数器并重启（防止永久变砖）
fi

echo "Starting kernel"
booti ${kernel_addr_r} - ${fdt_addr_r}  # '-' 表示无 initrd
```

`booti`：引导 AArch64 Linux 内核（`Image` 格式）。第一个参数是内核在内存中的地址，第三个参数是 DTB 地址。

---

## 4. A/B 槽位状态机

```
正常运行（槽 A 活动）：
  BOOT_ORDER="A B"
  BOOT_A_LEFT=3   ← 每次成功启动后 systemd 会调用 RAUC 将此重置为 3
  BOOT_B_LEFT=3

OTA 更新后（RAUC 将内容写入槽 B，并修改 bootstate）：
  BOOT_ORDER="B A"  ← RAUC 切换优先槽
  BOOT_A_LEFT=3
  BOOT_B_LEFT=3

槽 B 三次启动均异常（systemd 未能重置计数器）：
  BOOT_ORDER="B A"
  BOOT_B_LEFT=0     ← 耗尽
  → U-Boot 切到槽 A 继续启动（回滚）

两个槽都耗尽：
  BOOT_A_LEFT=0, BOOT_B_LEFT=0
  → U-Boot 重置两者为 3 并 reset（防止永久无法启动）
```

**与 RAUC 的分工**：U-Boot 只负责在尝试计数不为零时加载对应内核，并递减计数。RAUC/systemd 负责在系统成功启动并运行稳定后，将活动槽的计数重置为 3。这一重置逻辑在第10章详述。

---

> **下一章**：[第06章 — 设备树原理与 Rock3C DTS 解析](rock3c-06-device-tree)
