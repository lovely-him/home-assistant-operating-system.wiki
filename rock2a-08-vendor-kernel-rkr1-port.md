# 第 08 章：vendor 内核（rkr1）移植 — HAOS 自定义内核 PoC

> 与 `rock2a-03/04/07` 的关系：那三篇记录**主线 6.18** 版 rock2a（默认内核）。本篇是独立的**换内核方向**——把 HAOS 的内核替换为 Radxa vendor 内核 `linux-6.1-stan-rkr1`，验证"HAOS 可自定义更换内核"的能力（与添加 board 包/package 同级的扩展机制）。
> 相关：`haos-15`（容器镜像预热解决首启慢，通用方案）。

---

## 1. 移植目标与约束

**目标**：PoC —— 验证 HAOS 可以把默认主线内核（6.18）替换为任意自定义内核，且**零改动公共文件**（隔离原则），如同"添加自己的 board 板级包和 package 软件包"一样扩展。

**约束**：
- 只**新增**文件（defconfig、fragment、board 目录、补丁目录），不改任何官方文件
- U-Boot **不换**：保持主线 2026.04 `generic-rk3528` + rockchip-blobs（ATF BL31 + DDR init）
- 内核来源选官方 BSP：`radxa/kernel` 的 `linux-6.1-stan-rkr1`（`radxa-repo-bsp/linux/rk2312/fork.conf` 确认：`BSP_BRANCH=linux-6.1-stan-rkr1`、`BSP_DEFCONFIG=rockchip_linux_defconfig`）

## 2. 新增文件清单

| 路径 | 内容 |
|------|------|
| `buildroot-external/configs/rk3528a_rock2a_rkr1_defconfig` | 移植目标配置 |
| `buildroot-external/kernel/v6.1.y.rkr1/` | 4 个 fragment（haos / docker / device-support / device-support-wireless） |
| `buildroot-external/board/rockchips/rk3528a_rock2a_rkr1/` | 板级文件（boot-env、cmdline、haos-hook、kernel.config、meta、partition/spl cfg、uboot.config 等），无内核补丁 |
| `buildroot-external/patches_rkr1/` | rkr1 构建环境的包补丁集（8 个非 linux 包） |

## 3. defconfig 关键点

```makefile
# 内核来源：github archive tarball（不用 git clone，仓库太大）
BR2_LINUX_KERNEL_CUSTOM_TARBALL=y
BR2_LINUX_KERNEL_CUSTOM_TARBALL_LOCATION="https://github.com/radxa/kernel/archive/refs/heads/linux-6.1-stan-rkr1.tar.gz"

# vendor defconfig 为基础
BR2_LINUX_KERNEL_USE_DEFCONFIG=y
BR2_LINUX_KERNEL_DEFCONFIG="rockchip_linux"

# 内核头文件系列声明：vendor 是 6.1（默认 6.12 会报版本检查错误）
BR2_PACKAGE_HOST_LINUX_HEADERS_CUSTOM_6_1=y

# 补丁目录只指向 rkr1 专用（避免应用官方 6.18 补丁）
BR2_GLOBAL_PATCH_DIR="$(BR2_EXTERNAL_HAOS_PATH)/patches_rkr1"

# DTS 用 vendor 内核内置的 rk3528-rock-2a
BR2_LINUX_KERNEL_INTREE_DTS_NAME="rockchip/rk3528-rock-2a"
```

## 4. fragment 适配（6.18 → 6.1）

`rockchip_linux_defconfig` 默认**未开** HAOS 必需项（AppArmor/LSM、EROFS、CGROUPS 等），由 fragment 补齐。6.18 fragment 移植到 6.1 的差异：

| fragment | 差异 |
|----------|------|
| `haos.config` | 3 处：删 `# CONFIG_MODULE_COMPRESS is not set`；删 `CONFIG_IPV6_REACHABILITY_PROBE=y`；`CONFIG_ZRAM_BACKEND_LZ4` → `CONFIG_ZRAM_DEF_COMP_LZ4`（6.1 的选项名不同） |
| `haos.config` | **新增 `# CONFIG_WERROR is not set`**（GCC 13 兼容，见踩坑 4） |
| `device-support-wireless.config` | 剔除 8 个 RTW88 子项（6.1 无 `CONFIG_RTW88_*` 系列） |
| `docker.config` / `device-support.config` | 无缺失，原样可用 |

## 5. 补丁隔离（patches_rkr1）

**为什么隔离**：官方 `buildroot-external/patches/linux/` 的补丁是 **6.18 专用**（0001 IPv6 reachability、0002 stmmac），应用到 vendor 6.1 会 hunk 失败。而 `BR2_GLOBAL_PATCH_DIR` 按目录整包引用、无法排除子目录 → 需要独立补丁集。

**结构**（与官方 `patches/` 同级，语义对应"6.1 系列补丁集"，可跨 radxa 板复用）：

```
buildroot-external/
├── patches/        # 主线 6.18 系列（官方，不动）
└── patches_rkr1/   # rkr1 6.1 系列（8 个非 linux 包补丁）
    ├── docker-engine/   network-manager/   rauc/
    ├── grub2/  libglib2/   systemd/(8)   uboot/   uboot-tools/
```

不含 `linux/`（内核直接用 vendor 源码，无额外内核补丁）。

## 6. 构建踩坑序列（6 个）

1. **git clone 内核太慢**（3.4GB+ 且易断）→ 改 `CUSTOM_TARBALL` 用 github archive（234MB）。`BR2_KERNEL_HEADERS_AS_KERNEL=y` 时 linux-headers 复用 `dl/linux/` 缓存，**只下载一次**。

2. **官方 6.18 补丁打不上 vendor 6.1**（`net/ipv6/route.c:2273` hunk FAILED）→ 补丁隔离（见第 5 章）。清理残留：`rm -rf output/<t>/build/linux-headers-custom`。

3. **linux-headers 版本检查失败**（`expected 6.12.x, got 6.1.x`）→ `BR2_PACKAGE_HOST_LINUX_HEADERS_CUSTOM_6_1=y`（声明 6.1 系列；无包依赖 6.12，降级安全）。

4. **GCC 13 `-Werror=enum-int-mismatch` 硬错误**：vendor cif 驱动 enum/int 声明不一致。Radxa 官方 SDK 用 GCC 10.2（debian:bullseye 容器）无此警告；HAOS 用 GCC 13.4 + 内核默认 `CONFIG_WERROR=y` → 错误。**修复**：fragment 加 `# CONFIG_WERROR is not set`（而非逐个 patch vendor 驱动）。

5. **容器挂载 data.ext4 loop 失败**（`failed to setup loop device`）：宿主 loop 节点被 snap 占满（13/16），容器内无 udev 无法自动建节点。**修复**：`for i in {14..40}; do [ -e /dev/loop$i ] || sudo mknod -m 660 /dev/loop$i b 7 $i; done` 预创建节点。

6. **core 镜像首启慢/失败**（containerd 重解压 604MB / UtimesNanoAt）→ 构建期预热方案，详见 `haos-15`。**注意**：改 `dind-import-containers.sh` 后必须 `make O=output/<t> hassio-dirclean` 强制重建，否则不生效。

## 7. 真机验证

| 项目 | 结果 |
|------|------|
| 内核 | `6.1.43-haos`（`uname -r` 确认） |
| 板型 | Radxa ROCK 2A（正确识别） |
| WiFi | AIC8800 正常连接 |
| 容器 | Supervisor / Core / audio / cli / dns / multicast / observer 全部正常 |
| Web | 8123 onboarding 正常；4357 observer 健康页 |
| 首启速度 | 预热后开机→Core RUNNING ~2 分钟（原 ~7 分钟，见 haos-15） |

## 8. 相关笔记

- `rock2a-03`：主线 defconfig 对比（本篇是换内核方向，主线细节见该篇）
- `rock2a-04`：主线 14 个内核补丁（vendor 内核无需此类补丁）
- `rock2a-07`：主线构建烧录验证
- `haos-15`：容器镜像预热（首启慢通用方案，本移植中首次验证）
