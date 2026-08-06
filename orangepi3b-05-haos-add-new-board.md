# HAOS 添加新设备支持指南 — 以 Orange Pi 3B 为例

> 记录日期：2026-02-22
> 目标设备：Orange Pi 3B (RK3566) v2.1
> 参考模板：ODROID-M1S (同为 RK3566)
> HAOS 版本：17.1

---

## 1. 前置知识

### 1.1 HAOS 架构

HAOS 本身是一个轻量级 Linux 系统，核心组件通过 Docker 容器运行：

```
┌──────────────────────────────────────────────────┐
│  Home Assistant OS (Buildroot 构建)               │
│  - Linux 内核 + 设备树                            │
│  - U-Boot / GRUB 引导                            │
│  - systemd + Docker 引擎                         │
│  - RAUC OTA 更新                                 │
├──────────────────────────────────────────────────┤
│  Docker 容器 (构建时从 ghcr.io 拉取预编译镜像)     │
│  ┌────────────┐ ┌──────────┐ ┌────────────────┐  │
│  │ Supervisor │ │ Core     │ │ DNS/Audio/CLI  │  │
│  │ (管理器)   │ │ (HA主程序)│ │ (辅助服务)     │  │
│  └────────────┘ └──────────┘ └────────────────┘  │
└──────────────────────────────────────────────────┘
```

构建 HAOS 镜像时，`hassio.mk` 调用 `fetch-container-image.sh` 通过 `skopeo` 从 GitHub Container Registry 下载这些预编译容器镜像，打包进最终的系统镜像。用户首次启动时无需联网下载。

### 1.2 机器类型与容器镜像的关系

容器镜像分两类命名方式（定义在 `https://version.home-assistant.io/stable.json` 的 `images` 字段）：

| 镜像 | 命名模式 | 示例 |
|------|---------|------|
| Core (homeassistant) | `{machine}-homeassistant` | `odroid-m1-homeassistant` |
| Supervisor/DNS/Audio/CLI/Observer/Multicast | `{arch}-hassio-*` | `aarch64-hassio-supervisor` |

只有 Core 镜像按机器类型区分，其他组件按 CPU 架构共享。

这意味着：新板子不一定需要自己的 Core 镜像。只要硬件兼容（同架构），可以复用已有机器类型的镜像。例如 ODROID-M1S 的 defconfig 中 `BR2_PACKAGE_HASSIO_MACHINE="odroid-m1"`，复用了 ODROID-M1 的 Core 镜像。

### 1.3 选择参考模板的原则

优先选择同 SoC 的已有板子作为模板。同 SoC 意味着：
- 内核配置基本相同
- U-Boot 引导流程相同
- Rockchip blobs（DDR 初始化、ATF）相同
- 分区布局和 SPL 写入方式相同

Orange Pi 3B 使用 RK3566，与 ODROID-M1S 相同，因此以 ODROID-M1S 为模板。

---

## 2. 实施步骤

### 2.1 创建板级目录及文件

路径：`buildroot-external/board/<厂商>/<板子>/`（本例为 `buildroot-external/board/rockchips/rk3566_orangepi3b/`）

需要创建以下文件：

**meta** — 板级元数据，供构建脚本读取：

```
BOARD_ID=orangepi3b
BOARD_NAME="Xunlong Orange Pi 3B"
CHASSIS=embedded
BOOTLOADER=uboot
KERNEL_FILE=Image
PARTITION_TABLE_TYPE=hybrid
BOOT_SIZE=16M
BOOT_SPL=true
BOOT_SPL_SIZE=16M
BOOT_ENV_SIZE=0x8000
SUPERVISOR_MACHINE=orangepi3b
SUPERVISOR_ARCH=aarch64
```

各字段含义：
- `BOARD_ID` / `BOARD_NAME`：板子标识和显示名称
- `BOOTLOADER`：引导程序类型（`uboot` 或 `grub`）
- `KERNEL_FILE`：内核文件名（ARM64 为 `Image`）
- `PARTITION_TABLE_TYPE`：分区表类型（`hybrid` 表示 GPT + MBR 混合）
- `BOOT_SPL` / `BOOT_SPL_SIZE`：是否使用 SPL 引导及其分区大小
- `BOOT_ENV_SIZE`：U-Boot 环境变量存储大小
- `SUPERVISOR_MACHINE` / `SUPERVISOR_ARCH`：传递给 Home Assistant Supervisor 的机器标识和架构

**haos-hook.sh** — 构建钩子脚本，定义 `haos_pre_image` 和 `haos_post_image` 两个函数：

```bash
#!/bin/bash
# shellcheck disable=SC2155

function haos_pre_image() {
    local BOOT_DATA="$(path_boot_dir)"

    cp "${BINARIES_DIR}/boot.scr" "${BOOT_DATA}/boot.scr"
    cp "${BINARIES_DIR}"/*.dtb "${BOOT_DATA}/"

    cp "${BOARD_DIR}/boot-env.txt" "${BOOT_DATA}/haos-config.txt"
    cp "${BOARD_DIR}/cmdline.txt" "${BOOT_DATA}/cmdline.txt"
}

function haos_post_image() {
    convert_disk_image_xz
}
```

- `haos_pre_image`：将 boot.scr、设备树、配置文件复制到 boot 分区
- `haos_post_image`：将最终磁盘镜像压缩为 xz 格式

**kernel.config** — 内核配置片段，补充板级特定的内核选项：

```
# CONFIG_CPU_FREQ_DEFAULT_GOV_ONDEMAND is not set
CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE=y

CONFIG_THERMAL_GOV_BANG_BANG=y
CONFIG_SENSORS_GPIO_FAN=y

CONFIG_KEYBOARD_GPIO=y
CONFIG_KEYBOARD_GPIO_POLLED=y

CONFIG_MMC_SDHCI_OF_DWCMSHC=y

# CONFIG_DW_WATCHDOG is not set
```

此文件作为内核配置片段（fragment），叠加在基础 Rockchip 内核配置之上。

**uboot-boot.ush** — U-Boot 启动脚本，关键修改点是设备树文件名：

```
setenv fdtfile rk3566-orangepi-3b-v2.1.dtb
```

其余逻辑（A/B 分区切换、RAUC slot 选择、DT overlay 加载）与模板相同。

**cmdline.txt** — 内核命令行额外参数：

```
console=tty0
```

**以下文件直接从模板复制，无需修改：**

| 文件 | 用途 |
|------|------|
| `image-spl-spl.cfg` | genimage 配置：SPL 镜像布局（U-Boot 写入偏移 32K） |
| `partition-spl-spl.cfg` | genimage 配置：SPL 分区定义 |
| `uboot.config` | U-Boot 配置片段（空文件，无额外配置） |
| `boot-env.txt` | 用户可编辑的启动环境变量（空文件，复制为 `haos-config.txt`） |

**还需创建一个空的 `patches/` 目录**，因为 defconfig 中 `BR2_GLOBAL_PATCH_DIR` 引用了它：

```bash
mkdir -p buildroot-external/board/rockchips/rk3566_orangepi3b/patches
```

### 2.2 创建 defconfig

路径：`buildroot-external/configs/rk3566_orangepi3b_defconfig`

以 `odroid_m1s_defconfig` 为基础，需要修改的配置项：

| 配置项 | 模板值 (ODROID-M1S) | 新值 (Orange Pi 3B) |
|--------|---------------------|---------------------|
| `BR2_GLOBAL_PATCH_DIR` | `.../board/hardkernel/odroid-m1s/patches` | `.../board/rockchips/rk3566_orangepi3b/patches` |
| `BR2_ROOTFS_POST_SCRIPT_ARGS` | `.../board/hardkernel/odroid-m1s ...` | `.../board/rockchips/rk3566_orangepi3b ...` |
| `BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES` | `.../board/hardkernel/odroid-m1s/kernel.config` | `.../board/rockchips/rk3566_orangepi3b/kernel.config` |
| `BR2_LINUX_KERNEL_INTREE_DTS_NAME` | `rockchip/rk3566-odroid-m1s` | `rockchip/rk3566-orangepi-3b-v2.1` |
| `BR2_TARGET_UBOOT_BOARD_DEFCONFIG` | `odroid-m1s-rk3566` | `orangepi-3b-rk3566` |
| `BR2_TARGET_UBOOT_CONFIG_FRAGMENT_FILES` | `.../board/hardkernel/odroid-m1s/uboot.config` | `.../board/rockchips/rk3566_orangepi3b/uboot.config` |
| `BR2_PACKAGE_HOST_UBOOT_TOOLS_BOOT_SCRIPT_SOURCE` | `.../board/hardkernel/odroid-m1s/uboot-boot.ush` | `.../board/rockchips/rk3566_orangepi3b/uboot-boot.ush` |
| `BR2_PACKAGE_HASSIO_MACHINE` | `odroid-m1` | `odroid-m1`（复用，见 1.2 节） |
| `BR2_PACKAGE_OS_AGENT_BOARD` | `OdroidM1S` | `OrangePi3B` |

其余配置项（内核版本、软件包列表、Rockchip blobs 等）保持不变。

设备树名称和 U-Boot defconfig 名称需要确认主线内核和 U-Boot 中确实存在对应文件：
- Linux: `arch/arm64/boot/dts/rockchip/rk3566-orangepi-3b-v2.1.dts`
- U-Boot: `configs/orangepi-3b-rk3566_defconfig`

### 2.3 更新 CI 矩阵

在 `.github/workflows/matrix.json` 中添加条目：

```json
{
  "id": "orangepi3b",
  "defconfig": "orangepi3b",
  "architecture": "aarch64",
  "label": "board/rockchips"
}
```

### 2.4 构建与验证

```bash
# 容器内编译
./scripts/enter.sh
make rk3566_orangepi3b

# 或宿主机直接编译（需已配置好环境）
make rk3566_orangepi3b
```

构建产物（位于 `output/images/`）：
- `haos_rk3566-orangepi3b-17.1.img.xz` — xz 压缩磁盘镜像，使用 balenaEtcher 烧录 SD 卡
- `haos_rk3566-orangepi3b-17.1.raucb` — RAUC OTA 更新包

---

## 3. 踩坑记录

### 3.1 patches 目录不存在导致构建失败

**错误信息**：
```
package/pkg-generic.mk:247: *** BR2_GLOBAL_PATCH_DIR contains nonexistent directory
/build/buildroot-external/board/rockchips/rk3566_orangepi3b/patches.  Stop.
```

**原因**：defconfig 中 `BR2_GLOBAL_PATCH_DIR` 引用了 `board/rockchips/rk3566_orangepi3b/patches`，Buildroot 要求该目录必须存在，即使为空。

**解决**：创建空目录 `mkdir -p buildroot-external/board/rockchips/rk3566_orangepi3b/patches`。

### 3.2 宿主机与容器 output 目录不兼容

**错误信息**：
```
/build/output/build/buildroot-config/conf: /lib/x86_64-linux-gnu/libc.so.6:
version `GLIBC_2.33' not found
```

**原因**：之前在宿主机上编译过其他目标（如 rpi5_64），`output/` 目录中残留的二进制文件依赖宿主机的 glibc 版本（2.33+），而 Docker 构建容器基于 Debian Bullseye，glibc 版本较低，无法加载这些二进制。

**解决**：切换编译方式前执行 `make distclean` 清理 output 目录。

### 3.3 新机器类型无对应容器镜像

**错误信息**：
```
FATA[0000] Error parsing image name
"docker://ghcr.io/home-assistant/orangepi3b-homeassistant:landingpage":
Requesting bear token: invalid status code from registry 403 (Forbidden)
```

**原因**：构建过程中 `fetch-container-image.sh` 使用 `BR2_PACKAGE_HASSIO_MACHINE` 的值拼接 Core 镜像名称。`orangepi3b-homeassistant` 在 ghcr.io 上不存在，因为 Home Assistant 官方尚未为此机器类型构建镜像。

**解决**：将 `BR2_PACKAGE_HASSIO_MACHINE` 设为已有的兼容机器类型（如 `odroid-m1`）。正式提交上游前，需先向 `home-assistant/supervisor` 仓库注册新机器类型。

---

## 4. 上游提交清单

向 HAOS 上游提交需要涉及多个仓库，建议按以下顺序：

| 顺序 | 仓库 | 提交内容 |
|------|------|----------|
| 1 | `home-assistant/supervisor` | 注册 `orangepi3b` 机器类型 |
| 2 | `home-assistant/version` | 在 `hassos` 列表中添加 `orangepi3b` |
| 3 | `home-assistant/operating-system` | 板级目录 + defconfig + CI 矩阵 |

顺序 1 和 2 完成后，官方 CI 会为新机器类型构建 Core 容器镜像，此时才能将 `BR2_PACKAGE_HASSIO_MACHINE` 改为 `orangepi3b`。在此之前，复用 `odroid-m1` 不影响功能。

---

**文档结束**

> 本文档记录了 2026-02-22 为 HAOS 17.1 添加 Orange Pi 3B 支持的完整过程。
