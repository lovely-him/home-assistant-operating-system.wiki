# 第03章：rk3566_rock3c_defconfig 完整解析

> **前置阅读**：[第01章](rock3c-01-haos-and-rock3c-overview)、[第02章](rock3c-02-buildroot-br2-external)  
> **下一章**：[04_rk3566_boot_chain.md](rock3c-04-rk3566-boot-chain)

---

## 1. defconfig 文件的作用与格式规则

`defconfig`（默认配置文件）是 Buildroot 配置的精简保存格式，只记录与默认值**不同**的选项。

- 运行 `make rk3566_rock3c` 时，Buildroot 先找 `configs/rk3566_rock3c_defconfig`，将其展开为完整的 `.config`（位于 `output/.config`）
- `.config` 中包含数千个选项，而 `defconfig` 只有大约 170 行，两者等价但 `defconfig` 可读性高出很多
- 格式：`选项名=值`（启用）或 `# 选项名 is not set`（明确禁用）

---

## 2. 完整 defconfig 分组解析

下面按功能分组，逐行解析 `buildroot-external/configs/rk3566_rock3c_defconfig` 的全部内容。

---

### A 组：架构与工具链

```kconfig
BR2_aarch64=y
BR2_PACKAGE_HOST_LINUX_HEADERS_CUSTOM_6_12=y
BR2_TOOLCHAIN_BUILDROOT_CXX=y
```

| 选项 | 含义 |
|------|------|
| `BR2_aarch64=y` | 目标架构为 ARM64（AArch64）。Buildroot 据此选择 `aarch64-buildroot-linux-gnu-` 交叉编译器前缀 |
| `HOST_LINUX_HEADERS_CUSTOM_6_12=y` | 使用 6.12 版本内核头文件构建 C 库（与 `BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE="6.12.67"` 保持一致） |
| `BR2_TOOLCHAIN_BUILDROOT_CXX=y` | 工具链包含 C++ 支持（Docker 等组件需要） |

---

### B 组：构建加速

```kconfig
BR2_DL_DIR="/cache/dl"
BR2_CCACHE=y
BR2_CCACHE_DIR="/cache/cc"
BR2_ENABLE_LTO=y
```

| 选项 | 含义 |
|------|------|
| `BR2_DL_DIR="/cache/dl"` | 源码下载缓存目录。Docker 构建环境将主机的 `~/hassos-cache/dl` 挂载到 `/cache/dl`，避免重复下载 |
| `BR2_CCACHE=y` | 启用 ccache。相同源文件的编译结果被缓存，重新构建时大幅加速 |
| `BR2_CCACHE_DIR="/cache/cc"` | ccache 目录（同样挂载自主机） |
| `BR2_ENABLE_LTO=y` | 启用链接时优化（Link Time Optimization），减小二进制体积 |

---

### C 组：安全加固

```kconfig
BR2_GLOBAL_PATCH_DIR="$(BR2_EXTERNAL_HAOS_PATH)/patches"
BR2_SSP_REGULAR=y
```

| 选项 | 含义 |
|------|------|
| `BR2_GLOBAL_PATCH_DIR` | 全局补丁目录。Buildroot 在构建每个包时，先在此目录查找同名补丁并自动应用 |
| `BR2_SSP_REGULAR=y` | 为所有用户空间程序启用 Stack Smashing Protector（gcc `-fstack-protector`），增强安全性 |

---

### D 组：系统基础

```kconfig
BR2_TARGET_GENERIC_HOSTNAME="homeassistant"
BR2_TARGET_GENERIC_ISSUE="Welcome to Home Assistant"
BR2_INIT_SYSTEMD=y
# BR2_TARGET_GENERIC_REMOUNT_ROOTFS_RW is not set
BR2_TARGET_LOCALTIME=""
BR2_ROOTFS_OVERLAY="$(BR2_EXTERNAL_HAOS_PATH)/rootfs-overlay"
```

| 选项 | 含义 |
|------|------|
| `HOSTNAME="homeassistant"` | 系统主机名，即 `homeassistant.local` mDNS 地址的来源 |
| `ISSUE="Welcome to Home Assistant"` | `/etc/issue` 文件内容（串口登录欢迎语） |
| `BR2_INIT_SYSTEMD=y` | 使用 systemd 作为 PID 1 init 系统（而非 busybox init） |
| `# REMOUNT_ROOTFS_RW is not set` | **关键**：不以可写方式重新挂载根文件系统，维持 EROFS 只读特性 |
| `BR2_TARGET_LOCALTIME=""` | 不设置时区（HAOS 通过 Home Assistant 用户界面配置时区） |
| `BR2_ROOTFS_OVERLAY` | 将 `rootfs-overlay/` 目录的文件树覆盖到最终的 `target/`（追加或替换文件） |

---

### E 组：构建脚本参数

```kconfig
BR2_ROOTFS_POST_BUILD_SCRIPT="$(BR2_EXTERNAL_HAOS_PATH)/scripts/post-build.sh"
BR2_ROOTFS_POST_IMAGE_SCRIPT="$(BR2_EXTERNAL_HAOS_PATH)/scripts/post-image.sh"
BR2_ROOTFS_POST_SCRIPT_ARGS="$(BR2_EXTERNAL_HAOS_PATH)/board/rockchips/rk3566_rock3c $(BR2_EXTERNAL_HAOS_PATH)/board/rockchips/rk3566_rock3c/haos-hook.sh"
```

| 选项 | 含义 |
|------|------|
| `POST_BUILD_SCRIPT` | rootfs 打包**前**运行，参数 `$1=TARGET_DIR`，`$2=board_dir`，`$3=hook_file` |
| `POST_IMAGE_SCRIPT` | rootfs 打包**后**运行（生成镜像文件），同样接收 `$2` 和 `$3` |
| `POST_SCRIPT_ARGS` | **向两个脚本传递的公共额外参数**，这里传入板级目录和钩子文件路径（脚本通过 `$2`、`$3` 读取） |

这三行共同决定了"编译产物如何变成最终的 `.img.xz` 镜像"，详见第09章。

---

### F 组：Linux 内核

```kconfig
BR2_LINUX_KERNEL=y
BR2_LINUX_KERNEL_CUSTOM_VERSION=y
BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE="6.12.67"
BR2_LINUX_KERNEL_USE_CUSTOM_CONFIG=y
BR2_LINUX_KERNEL_CUSTOM_CONFIG_FILE="$(BR2_EXTERNAL_HAOS_PATH)/kernel/v6.18.y/kernel-arm64-rockchip.config"
BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES="$(BR2_EXTERNAL_HAOS_PATH)/kernel/v6.18.y/haos.config \
  $(BR2_EXTERNAL_HAOS_PATH)/kernel/v6.18.y/docker.config \
  $(BR2_EXTERNAL_HAOS_PATH)/kernel/v6.18.y/device-support.config \
  $(BR2_EXTERNAL_HAOS_PATH)/kernel/v6.18.y/device-support-wireless.config \
  $(BR2_EXTERNAL_HAOS_PATH)/board/rockchips/rk3566_rock3c/kernel.config"
BR2_LINUX_KERNEL_LZ4=y
BR2_LINUX_KERNEL_DTS_SUPPORT=y
BR2_LINUX_KERNEL_INTREE_DTS_NAME="rockchip/rk3566-rock-3c"
BR2_LINUX_KERNEL_DTB_OVERLAY_SUPPORT=y
BR2_LINUX_KERNEL_NEEDS_HOST_OPENSSL=y
BR2_LINUX_KERNEL_NEEDS_HOST_LIBELF=y
```

| 选项 | 含义 |
|------|------|
| `CUSTOM_VERSION_VALUE="6.12.67"` | 固定内核版本，从 kernel.org 下载 |
| `CUSTOM_CONFIG_FILE` | 基础内核配置文件（Rockchip aarch64 平台基础） |
| `CONFIG_FRAGMENT_FILES` | **5个碎片**依次叠加在基础配置之上，后者覆盖前者（详见第07章） |
| `BR2_LINUX_KERNEL_LZ4=y` | 内核镜像使用 LZ4 压缩（`Image.lz4`），U-Boot 解压更快 |
| `INTREE_DTS_NAME="rockchip/rk3566-rock-3c"` | 使用内核源码树内的 DTS 文件（不需要另外提供），编译为 `rk3566-rock-3c.dtb` |
| `DTB_OVERLAY_SUPPORT=y` | 启用设备树 overlay 支持（允许运行时加载 `.dtbo` 修改硬件描述）|
| `NEEDS_HOST_OPENSSL/LIBELF` | 内核构建时主机侧需要的库（模块签名、BTF 等依赖）|

---

### G 组：基础工具软件包

```kconfig
BR2_PACKAGE_BUSYBOX_CONFIG="$(BR2_EXTERNAL_HAOS_PATH)/busybox.config"
BR2_PACKAGE_BUSYBOX_INDIVIDUAL_BINARIES=y
BR2_PACKAGE_V4L2LOOPBACK=y
BR2_PACKAGE_PIGZ=y
BR2_PACKAGE_JQ=y
BR2_PACKAGE_CIFS_UTILS=y
BR2_PACKAGE_DOSFSTOOLS=y
BR2_PACKAGE_DOSFSTOOLS_FSCK_FAT=y
BR2_PACKAGE_E2FSPROGS_E2IMAGE=y
BR2_PACKAGE_NFS_UTILS=y
# BR2_PACKAGE_NFS_UTILS_RPC_NFSD is not set
```

| 选项 | 含义 |
|------|------|
| `BUSYBOX_CONFIG` | 自定义 busybox 工具集选择，只保留 HAOS 需要的命令 |
| `BUSYBOX_INDIVIDUAL_BINARIES=y` | busybox 以独立二进制（而非 symlink）方式安装，与 systemd 更兼容 |
| `V4L2LOOPBACK` | 虚拟摄像头内核模块（HA Frigate 等插件需要）|
| `PIGZ` | 并行 gzip，加速镜像压缩 |
| `JQ` | JSON 命令行处理工具（HAOS 脚本使用）|
| `CIFS_UTILS` | SMB/CIFS 网络存储挂载支持 |
| `DOSFSTOOLS` + `FSCK_FAT` | FAT 文件系统创建与检查工具（boot 分区为 FAT32）|
| `NFS_UTILS`（不含 rpc-nfsd） | NFS 客户端支持（不做 NFS 服务器）|

---

### H 组：无线固件

```kconfig
BR2_PACKAGE_LINUX_FIRMWARE=y
BR2_PACKAGE_LINUX_FIRMWARE_MEDIATEK_MT7921_BT=y
# … 大量 linux-firmware 子包
BR2_PACKAGE_RTL8812AU_AIRCRACK_NG=y
BR2_PACKAGE_RTL8821CU=y
BR2_PACKAGE_USB_MODESWITCH_DATA=y
```

这一组启用了来自 `linux-firmware` 上游仓库的大量无线网卡固件文件，以及两个 Realtek USB WiFi 适配器的驱动模块。目的是让 HAOS 支持用户可能插入的各种 USB WiFi 适配器。

`USB_MODESWITCH_DATA` 支持"USB 模式切换"设备（如 4G 网卡初次插入时默认呈现为 USB Mass Storage，需要切换到调制解调器模式）。

> AIC8800 的固件不在 `linux-firmware` 包中，由专属的 `aic8800` 自定义包提供（第11章）。

---

### I 组：系统工具与网络栈

```kconfig
BR2_PACKAGE_CA_CERTIFICATES=y
BR2_PACKAGE_LIBCURL_CURL=y
BR2_PACKAGE_LIBDNET=y
BR2_PACKAGE_LIBCGROUP=y
BR2_PACKAGE_LIBCGROUP_TOOLS=y
BR2_PACKAGE_DBUS_BROKER=y
BR2_PACKAGE_GPTFDISK=y
BR2_PACKAGE_GPTFDISK_SGDISK=y
# BR2_PACKAGE_LVM2_STANDARD_INSTALL is not set
```

| 选项 | 含义 |
|------|------|
| `CA_CERTIFICATES` | 根证书，HTTPS 连接（OTA 下载等）的信任锚 |
| `LIBCURL_CURL` | HTTP/HTTPS 客户端工具，RAUC 网络更新依赖 |
| `LIBDNET` | 底层网络工具库 |
| `LIBCGROUP_TOOLS` | cgroup 命令行工具，Docker 依赖 |
| `DBUS_BROKER` | D-Bus 消息总线实现（比 dbus-daemon 更高效），Supervisor/RAUC/BlueZ 通过 D-Bus 通信 |
| `GPTFDISK_SGDISK` | GPT 分区表管理工具，RAUC 更新时需要操作分区 |

---

### J 组：蓝牙与网络软件包

```kconfig
BR2_PACKAGE_BLUEZ5_UTILS=y
BR2_PACKAGE_BLUEZ5_UTILS_CLIENT=y
BR2_PACKAGE_BLUEZ5_UTILS_TOOLS=y
BR2_PACKAGE_BLUEZ5_UTILS_DEPRECATED=y
BR2_PACKAGE_BLUEZ5_UTILS_PLUGINS_AUDIO=y
BR2_PACKAGE_BLUEZ5_UTILS_PLUGINS_HID=y
BR2_PACKAGE_DHCP=y
BR2_PACKAGE_DHCP_CLIENT=y
BR2_PACKAGE_DROPBEAR=y
BR2_PACKAGE_DROPBEAR_DISABLE_REVERSEDNS=y
# BR2_PACKAGE_IFUPDOWN_SCRIPTS is not set
BR2_PACKAGE_IPROUTE2=y
BR2_PACKAGE_IPTABLES_NFTABLES=y
BR2_PACKAGE_IPTABLES_NFTABLES_DEFAULT=y
BR2_PACKAGE_NETWORK_MANAGER=y
BR2_PACKAGE_NETWORK_MANAGER_CLI=y
BR2_PACKAGE_RPCBIND=y
BR2_PACKAGE_WIRELESS_REGDB=y
BR2_PACKAGE_WPA_SUPPLICANT=y
BR2_PACKAGE_WPA_SUPPLICANT_WEXT=y
BR2_PACKAGE_WPA_SUPPLICANT_AP_SUPPORT=y
BR2_PACKAGE_WPA_SUPPLICANT_WPA3=y
BR2_PACKAGE_WPA_SUPPLICANT_DBUS=y
BR2_PACKAGE_WPA_SUPPLICANT_DBUS_INTROSPECTION=y
```

| 选项 | 含义 |
|------|------|
| `BLUEZ5_UTILS_DEPRECATED=y` | 包含 `hciattach`（已被标记为 deprecated，但 AIC8800 蓝牙初始化仍依赖它）|
| `DHCP_CLIENT` | ISC DHCPv4 客户端 |
| `DROPBEAR` | 轻量级 SSH 服务器，提供 HAOS SSH 访问 |
| `DROPBEAR_DISABLE_REVERSEDNS` | 禁用反向 DNS 查询，加快 SSH 登录速度 |
| `# IFUPDOWN_SCRIPTS is not set` | 不使用传统 ifupdown 网络配置（由 NetworkManager 接管）|
| `NETWORK_MANAGER` + `CLI` | NetworkManager 及其命令行工具 `nmcli` |
| `IPTABLES_NFTABLES_DEFAULT` | 使用 nftables 作为防火墙后端（Docker 需要）|
| `WPA_SUPPLICANT_WPA3` | WiFi WPA3 认证支持 |
| `WPA_SUPPLICANT_DBUS` | wpa_supplicant 通过 D-Bus 暴露接口（NetworkManager 通过它控制 WiFi）|

---

### K 组：安全与容器

```kconfig
BR2_PACKAGE_APPARMOR=y
BR2_PACKAGE_APPARMOR_PROFILES=y
BR2_PACKAGE_TINI=y
BR2_PACKAGE_AUDIT=y
BR2_PACKAGE_DOCKER_CLI=y
BR2_PACKAGE_DOCKER_ENGINE=y
```

| 选项 | 含义 |
|------|------|
| `APPARMOR` + `PROFILES` | AppArmor MAC 安全模块及预定义策略（Docker 容器隔离依赖）|
| `TINI` | 轻量级容器 init（PID 1 进程回收）|
| `AUDIT` | Linux 审计子系统（AppArmor 日志依赖）|
| `DOCKER_CLI` + `DOCKER_ENGINE` | Docker 客户端工具与引擎 |

---

### L 组：OTA 更新

```kconfig
BR2_PACKAGE_RAUC=y
BR2_PACKAGE_RAUC_DBUS=y
BR2_PACKAGE_RAUC_NETWORK=y
```

| 选项 | 含义 |
|------|------|
| `RAUC` | RAUC OTA 框架本体 |
| `RAUC_DBUS` | RAUC 通过 D-Bus 暴露安装进度接口（Supervisor 通过此接口触发和监控更新）|
| `RAUC_NETWORK` | 允许 RAUC 直接从 HTTP URL 下载 `.raucb` bundle |

---

### M 组：systemd 功能选择

```kconfig
BR2_PACKAGE_SYSTEMD_JOURNAL_REMOTE=y
BR2_PACKAGE_SYSTEMD_COREDUMP=y
# BR2_PACKAGE_SYSTEMD_HWDB is not set
BR2_PACKAGE_SYSTEMD_LOCALED=y
BR2_PACKAGE_SYSTEMD_LOGIND=y
# BR2_PACKAGE_SYSTEMD_NETWORKD is not set
BR2_PACKAGE_SYSTEMD_RANDOMSEED=y
```

| 选项 | 含义 |
|------|------|
| `JOURNAL_REMOTE` | 远程日志接收服务 |
| `COREDUMP` | 核心转储服务 |
| `# HWDB is not set` | 不需要 udev-hwdb（嵌入式系统，硬件固定）|
| `LOCALED` + `LOGIND` | 区域设置和用户登录会话服务 |
| `# NETWORKD is not set` | 不使用 systemd-networkd（由 NetworkManager 管理网络）|
| `RANDOMSEED` | 随机数种子持久化（重启后恢复熵池）|

---

### N 组：工具命令

```kconfig
BR2_PACKAGE_UTIL_LINUX_LOGIN=y
BR2_PACKAGE_UTIL_LINUX_NOLOGIN=y
BR2_PACKAGE_UTIL_LINUX_PARTX=y
BR2_PACKAGE_UTIL_LINUX_ZRAMCTL=y
```

| 选项 | 含义 |
|------|------|
| `LOGIN` / `NOLOGIN` | util-linux 的登录相关命令 |
| `PARTX` | 从内核通知分区变更（RAUC 更新后刷新分区表）|
| `ZRAMCTL` | ZRAM 设备管理工具（HAOS 启动时创建 3 个 ZRAM 设备）|

---

### O 组：根文件系统格式

```kconfig
BR2_TARGET_ROOTFS_EROFS=y
BR2_TARGET_ROOTFS_EROFS_LZ4HC_LEVEL=12
BR2_TARGET_ROOTFS_EROFS_DEDUPE=y
BR2_TARGET_ROOTFS_EROFS_FRAGMENTS=y
BR2_TARGET_ROOTFS_EROFS_ZTAILPACKING=y
BR2_TARGET_ROOTFS_EROFS_PCLUSTERSIZE=262144
# BR2_TARGET_ROOTFS_TAR is not set
```

| 选项 | 含义 |
|------|------|
| `EROFS=y` | 根文件系统格式为 EROFS（Enhanced Read-Only File System）|
| `LZ4HC_LEVEL=12` | 使用 LZ4HC 级别 12 压缩（最高压缩比），减小 `system0` 分区的实际占用 |
| `DEDUPE=y` | 重复数据消除（相同内容的块只存储一份）|
| `FRAGMENTS=y` | 碎片打包（将多个小文件合并到同一个压缩块）|
| `ZTAILPACKING=y` | 尾部打包优化（文件末尾未对齐数据紧凑存储）|
| `PCLUSTERSIZE=262144` | 压缩簇大小 256KB（越大压缩比越高，但单文件访问延迟略增）|
| `# ROOTFS_TAR is not set` | 不生成 tar 格式的根文件系统（只生成 EROFS 镜像）|

---

### P 组：U-Boot

```kconfig
BR2_TARGET_UBOOT=y
BR2_TARGET_UBOOT_BUILD_SYSTEM_KCONFIG=y
BR2_TARGET_UBOOT_CUSTOM_VERSION=y
BR2_TARGET_UBOOT_CUSTOM_VERSION_VALUE="2025.01"
BR2_TARGET_UBOOT_BOARD_DEFCONFIG="rock-3c-rk3566"
BR2_TARGET_UBOOT_CONFIG_FRAGMENT_FILES="$(BR2_EXTERNAL_HAOS_PATH)/bootloader/uboot.config"
BR2_TARGET_UBOOT_NEEDS_PYLIBFDT=y
BR2_TARGET_UBOOT_NEEDS_PYELFTOOLS=y
BR2_TARGET_UBOOT_NEEDS_ATF_BL31=y
BR2_TARGET_UBOOT_NEEDS_ATF_BL31_ELF=y
BR2_TARGET_UBOOT_NEEDS_TPL=y
BR2_TARGET_UBOOT_FORMAT_CUSTOM=y
BR2_TARGET_UBOOT_FORMAT_CUSTOM_NAME="u-boot-rockchip.bin"
```

| 选项 | 含义 |
|------|------|
| `CUSTOM_VERSION_VALUE="2025.01"` | U-Boot 版本，从 u-boot.org 下载 |
| `BOARD_DEFCONFIG="rock-3c-rk3566"` | U-Boot 内置板级配置名称（`configs/rock-3c-rk3566_defconfig`），对应上游命名 |
| `CONFIG_FRAGMENT_FILES` | 在 U-Boot 基础 defconfig 上额外叠加 `bootloader/uboot.config`（HAOS 通用配置片段）|
| `NEEDS_ATF_BL31=y` | 构建 U-Boot 时需要 ARM Trusted Firmware BL31（提供 EL3 安全服务，Rockchip 必须）|
| `NEEDS_ATF_BL31_ELF=y` | BL31 以 ELF 格式提供给 U-Boot （SPL 阶段跳转用）|
| `NEEDS_TPL=y` | U-Boot 需要 TPL 阶段（Tiny Program Loader，Rockchip 用于 DRAM 初始化）|
| `FORMAT_CUSTOM_NAME="u-boot-rockchip.bin"` | 最终输出为 Rockchip 打包格式的组合镜像（详见第04章）|

---

### Q 组：主机工具

```kconfig
BR2_PACKAGE_HOST_DOSFSTOOLS=y
BR2_PACKAGE_HOST_E2FSPROGS=y
BR2_PACKAGE_HOST_GENIMAGE=y
BR2_PACKAGE_HOST_GPTFDISK=y
BR2_PACKAGE_HOST_MTOOLS=y
BR2_PACKAGE_HOST_RAUC=y
BR2_PACKAGE_HOST_UBOOT_TOOLS=y
BR2_PACKAGE_HOST_UBOOT_TOOLS_BOOT_SCRIPT=y
BR2_PACKAGE_HOST_UBOOT_TOOLS_BOOT_SCRIPT_SOURCE="$(BR2_EXTERNAL_HAOS_PATH)/board/rockchips/rk3566_rock3c/uboot-boot.ush"
```

`HOST_` 前缀表示这些工具在**开发机**（而非目标系统）上运行，用于生成最终镜像：

| 选项 | 用途 |
|------|------|
| `HOST_DOSFSTOOLS` | 在主机创建 boot.vfat（FAT32 分区镜像）|
| `HOST_E2FSPROGS` | 在主机创建 overlay.ext4 / data.ext4 |
| `HOST_GENIMAGE` | 调用 genimage 工具按模板组装磁盘镜像 |
| `HOST_GPTFDISK` | GPT 分区表操作 |
| `HOST_MTOOLS` | FAT 分区文件操作（向 boot.vfat 写入 boot.scr 等）|
| `HOST_RAUC` | 在主机签名打包 `.raucb` OTA bundle |
| `HOST_UBOOT_TOOLS_BOOT_SCRIPT` | 将 `.ush` 脚本编译为 U-Boot 可执行的 `boot.scr` 二进制格式 |
| `BOOT_SCRIPT_SOURCE` | 指定 `.ush` 脚本源文件路径（`board/rockchips/rk3566_rock3c/uboot-boot.ush`，详见第05章）|

---

### R 组：AIC8800 WiFi/BT 包

```kconfig
BR2_PACKAGE_AIC8800=y
BR2_PACKAGE_AIC8800_SDIO=y
BR2_PACKAGE_AIC8800_FIRMWARE=y
BR2_PACKAGE_AIC8800_BT=y
BR2_PACKAGE_AIC8800_BT_UART_DEV="/dev/ttyS1"
BR2_PACKAGE_AIC8800_BT_BAUD="1500000"
```

这6行是 rk3566_rock3c_defconfig 相对于其他 RK3566 板子（如 orangepi3b）的核心差异。它们启用了自定义 AIC8800 包，指定蓝牙使用 UART1（`/dev/ttyS1`）以 **1.5 Mbaud** 波特率初始化。详见第11章。

---

> **下一章**：[第04章 — RK3566 启动链原理](rock3c-04-rk3566-boot-chain)
