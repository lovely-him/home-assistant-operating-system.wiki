# 第九章：构建脚本解析

**前置阅读**：第八章介绍了 genimage 如何将文件拼装为磁盘镜像；本章聚焦于 genimage **之前**和**之后**发生的事情——两个 Buildroot 钩子脚本如何将原始根文件系统调整为 HAOS 专属的系统配置。

---

## 9.1 Buildroot 脚本钩子机制

Buildroot 在构建末期提供了两个钩子点，通过 defconfig 中的配置项指定要执行的脚本：

```kconfig
# rock3c_defconfig 中的配置（第三章已列出）
BR2_ROOTFS_POST_BUILD_SCRIPT="${BR2_EXTERNAL_HASSOS_PATH}/scripts/post-build.sh"
BR2_ROOTFS_POST_IMAGE_SCRIPT="${BR2_EXTERNAL_HASSOS_PATH}/scripts/post-image.sh"
BR2_ROOTFS_POST_SCRIPT_ARGS="${BR2_EXTERNAL_HASSOS_PATH}/board/rockchips/rk3566_rock3c ${BR2_EXTERNAL_HASSOS_PATH}/board/rockchips/rk3566_rock3c/hassos-hook.sh"
```

两个脚本的**触发时机**不同：

| 脚本 | 触发时机 | 可操作对象 |
|---|---|---|
| `post-build.sh` | 所有软件包安装完毕，文件系统镜像**生成前** | `TARGET_DIR`（根文件系统目录树） |
| `post-image.sh` | 所有文件系统镜像生成后 | `BINARIES_DIR`（输出镜像目录） |

`BR2_ROOTFS_POST_SCRIPT_ARGS` 提供的参数 `$2 = BOARD_DIR`（板级目录），`$3 = HOOK_FILE`（板级钩子脚本路径）。

---

## 9.2 脚本库结构

三个主脚本都通过 `source`（`. 文件`）共享以下库脚本：

```
buildroot-external/scripts/
├── post-build.sh         ← 主脚本（Buildroot 直接调用）
├── post-image.sh         ← 主脚本（Buildroot 直接调用）
├── hdd-image.sh          ← 磁盘镜像生成（第八章已讲，post-image.sh source）
├── rootfs-layer.sh       ← 根文件系统修整函数（post-build.sh source）
├── name.sh               ← 命名和路径函数（两者都 source）
└── rauc.sh               ← RAUC 签名配置（post-build.sh source）

buildroot-external/board/rockchips/rk3566_rock3c/
└── hassos-hook.sh        ← 板级钩子（post-image.sh 运行时 source）
```

所有函数都以 `source` 方式加载，而不是子进程调用，因此函数能直接读写父脚本中已导出的环境变量（如 `$TARGET_DIR`、`$BINARIES_DIR`、`$HOST_DIR`），无需重复传参。

---

## 9.3 `post-build.sh` 完整流程

Buildroot 调用方式：
```bash
${BR2_EXTERNAL_HASSOS_PATH}/scripts/post-build.sh \
    "${TARGET_DIR}" \
    "${BR2_EXTERNAL_HASSOS_PATH}/board/rockchips/rk3566_rock3c" \
    "${BR2_EXTERNAL_HASSOS_PATH}/board/rockchips/rk3566_rock3c/hassos-hook.sh"
```

### 9.3.1 环境初始化

```bash
. "${BR2_EXTERNAL_HASSOS_PATH}/meta"    # 加载全局版本变量
. "${BOARD_DIR}/meta"                   # 加载板级参数
```

合并加载后，脚本可以使用：
- `VERSION_MAJOR=17`、`VERSION_MINOR=1`（来自全局 meta）
- `BOARD_ID=rock3c`、`SUPERVISOR_MACHINE=qemuarm-64`（来自板级 meta）
- `HASSOS_NAME="Home Assistant OS"`、`HASSOS_ID="haos"`（来自全局 meta）
- `DEPLOYMENT="production"`（来自全局 meta）

### 9.3.2 `fix_rootfs()`：清理无用内容

`rootfs-layer.sh` 中的 `fix_rootfs()` 函数执行一系列根文件系统清理操作：

**删除 SysV init 残留**：
```bash
rm -rf "${TARGET_DIR:?}/etc/init.d"
rm -rf "${TARGET_DIR:?}/etc/network"
rm -rf "${TARGET_DIR:?}/etc/X11"
rm -rf "${TARGET_DIR:?}/etc/xdg"
```
Buildroot 生成 systemd 系统，但某些软件包会安装 SysV init 脚本，HAOS 不使用 SysV，全部删除。

**删除不需要的根目录**：
```bash
rm -rf "${TARGET_DIR:?}/media"
rm -rf "${TARGET_DIR:?}/srv"
rm -rf "${TARGET_DIR:?}/opt"
```

**禁用 `systemd-update-done.service`**：
```bash
rm -f "${TARGET_DIR}/usr/lib/systemd/system/sysinit.target.wants/systemd-update-done.service"
```
该服务依赖可写的 `/var` 和 `/etc`，但 HAOS 根分区是 EROFS 只读的，运行此服务会报错。

**修复 MAC 地址策略**：
```bash
sed -i "s/MACAddressPolicy=persistent/MACAddressPolicy=none/g" \
    "${TARGET_DIR}/usr/lib/systemd/network/99-default.link"
```
`persistent` 策略需要 NVRAM 或其他持久化存储，嵌入式系统上不可靠。改为 `none` 让 MAC 地址由驱动程序决定。

**启用 `systemd-resolved` DNS 解析**：
```bash
sed -i '/^hosts:/ {/resolve/! s/files/resolve [!UNAVAIL=return] files/}' \
    "${TARGET_DIR}/etc/nsswitch.conf"
```
修改 `/etc/nsswitch.conf` 的 `hosts` 行，插入 `resolve [!UNAVAIL=return]` 使系统优先通过 systemd-resolved 进行 DNS 查询。

**清理 GRUB 用户空间工具**：
```bash
find "${TARGET_DIR}"/usr/{,s}bin -name "grub-*" -not -name "grub-editenv" -delete
rm -rf "${TARGET_DIR}/etc/grub.d"
rm -rf "${TARGET_DIR}/usr/lib/grub"
```
HAOS Rock3C 使用 U-Boot 而非 GRUB，但 Buildroot 通过某些软件包可能安装了 GRUB 用户空间工具，全部删除（只保留 `grub-editenv`，某些工具链需要它）。

### 9.3.3 符号链接：可写的只读系统

根文件系统是 EROFS 只读分区，但有些文件必须在运行时可更改：

```bash
function setup_localtime() {
    ln -fs /mnt/overlay/etc/localtime "${TARGET_DIR}/etc/localtime"
}

function setup_vconsole() {
    ln -fs /mnt/overlay/etc/vconsole.conf "${TARGET_DIR}/etc/vconsole.conf"
}
```

`/mnt/overlay/` 是 `hassos-overlay` 分区的挂载点（ext4 可写），通过在只读根文件系统中创建指向此处的符号链接，用户设置时区（修改 `/etc/localtime`）时，实际上写入的是 overlay 分区，不影响只读根文件系统。

同理：
```bash
function install_tini_docker() {
    ln -fs /usr/bin/tini "${TARGET_DIR}/usr/bin/docker-init"
}
```
`tini` 是 Docker 的 init 进程，通过符号链接 `docker-init → tini` 满足 `docker run --init` 的需要。

### 9.3.4 生成 `/usr/lib/os-release`

```bash
(
    echo "NAME=\"${HASSOS_NAME}\""
    echo "VERSION=\"$(hassos_version) (${BOARD_NAME})\""
    echo "ID=${HASSOS_ID}"
    echo "VERSION_ID=$(hassos_version)"
    echo "PRETTY_NAME=\"${HASSOS_NAME} $(hassos_version)\""
    echo "CPE_NAME=cpe:2.3:o:home-assistant:${HASSOS_ID}:$(hassos_version):*:${DEPLOYMENT}:*:*:*:${BOARD_ID}:*"
    echo "VARIANT=\"${HASSOS_NAME} ${BOARD_NAME}\""
    echo "VARIANT_ID=${BOARD_ID}"
    echo "SUPERVISOR_MACHINE=${SUPERVISOR_MACHINE}"
    echo "SUPERVISOR_ARCH=${SUPERVISOR_ARCH}"
) > "${TARGET_DIR}/usr/lib/os-release"
```

对于 rock3c 版本 17.1，生成结果如下：

```ini
NAME="Home Assistant OS"
VERSION="17.1 (Radxa ROCK 3C)"
ID=haos
VERSION_ID=17.1
PRETTY_NAME="Home Assistant OS 17.1"
CPE_NAME=cpe:2.3:o:home-assistant:haos:17.1:*:production:*:*:*:rock3c:*
HOME_URL=https://www.home-assistant.io/
VARIANT="Home Assistant OS Radxa ROCK 3C"
VARIANT_ID=rock3c
SUPERVISOR_MACHINE=qemuarm-64
SUPERVISOR_ARCH=aarch64
```

`hassos_version()` 函数定义在 `name.sh`，根据 `VERSION_SUFFIX` 是否为空拼接版本号：当前为 `"17.1"`。

**`SUPERVISOR_MACHINE=qemuarm-64`** 这一项值得细看：Home Assistant Supervisor 通过读取这个字段来决定下载哪种架构的 Docker 镜像。Rock3C 是 aarch64，QEMU ARM64 镜像可以在上面直接运行（不是虚拟化），因此使用 `qemuarm-64` 作为 machine ID 来复用这一套已经充分测试的镜像。

### 9.3.5 生成 `/etc/machine-info`

```bash
(
    echo "CHASSIS=${CHASSIS}"
    echo "DEPLOYMENT=${DEPLOYMENT}"
) > "${TARGET_DIR}/etc/machine-info"
```

输出：
```ini
CHASSIS=embedded
DEPLOYMENT=production
```

`CHASSIS=embedded` 告知 systemd 这是嵌入式设备，影响 `hostnamectl` 的设备类型显示。`DEPLOYMENT=production` 决定 RAUC 证书的选择（见下一节）。

### 9.3.6 RAUC 初始化：`prepare_rauc_signing()`

```bash
function prepare_rauc_signing() {
    local key="/build/key.pem"
    local cert="/build/cert.pem"

    if [ ! -f "${key}" ]; then
        echo "Generating a self-signed certificate for development"
        "${BR2_EXTERNAL_HASSOS_PATH}"/scripts/generate-signing-key.sh "${cert}" "${key}"
    fi
}
```

RAUC 要求 OTA 包必须用证书签名。如果构建环境中没有 `/build/key.pem`（正式发布构建会预置这个文件），则自动生成一个自签名证书用于开发构建。这确保即使是开发者首次构建也能正常生成可验证的 OTA 包，无需手工配置证书。

### 9.3.7 RAUC 配置：`write_rauc_config()`

```bash
function write_rauc_config() {
    mkdir -p "${TARGET_DIR}/etc/rauc"
    local ota_compatible
    ota_compatible="$(hassos_rauc_compatible)"   # = "haos-rock3c"
    export ota_compatible
    export BOOTLOADER PARTITION_TABLE_TYPE BOOT_SPL
    (
        "${HOST_DIR}/bin/tempio" \
            -template "${BR2_EXTERNAL_HASSOS_PATH}/ota/system.conf.gtpl"
    ) > "${TARGET_DIR}/etc/rauc/system.conf"
}
```

`tempio` 是 HAOS 专用的 Go 模板渲染工具，将模板文件 `system.conf.gtpl` 与当前环境变量结合，生成最终的 `/etc/rauc/system.conf`。变量 `ota_compatible = "haos-rock3c"` 是 RAUC 的兼容性标识符，OTA 包的 manifest 中也声明相同字符串，RAUC 在安装时检查两者是否匹配以防止跨机型安装。

### 9.3.8 RAUC 证书：`install_rauc_certs()`

```bash
function install_rauc_certs() {
    if [ "${DEPLOYMENT}" == "development" ]; then
        cp "${BR2_EXTERNAL_HASSOS_PATH}/ota/dev-ca.pem" "${TARGET_DIR}/etc/rauc/keyring.pem"
    else
        cp "${BR2_EXTERNAL_HASSOS_PATH}/ota/rel-ca.pem" "${TARGET_DIR}/etc/rauc/keyring.pem"
    fi
    # 如果使用自签名证书，也将其追加到 keyring
    if ! openssl verify -CAfile "...dev-ca.pem" -no-CApath "${cert}"; then
        openssl x509 -in "${cert}" -text >> "${TARGET_DIR}/etc/rauc/keyring.pem"
    fi
}
```

- `DEPLOYMENT=production` → 使用 `rel-ca.pem`（正式发布证书）
- `DEPLOYMENT=development` → 使用 `dev-ca.pem`（包含开发和发布双证书）
- 自签名证书（开发构建）追加到 keyring，确保自己生成的 OTA 包能通过验证

### 9.3.9 引导加载程序配置：`install_bootloader_config()`

```bash
function install_bootloader_config() {
    if [ "${BOOTLOADER}" == "uboot" ]; then
        echo -e "/dev/disk/by-partlabel/hassos-bootstate\t0x0000\t${BOOT_ENV_SIZE}" \
            > "${TARGET_DIR}/etc/fw_env.config"
    fi
}
```

`/etc/fw_env.config` 是 `fw_printenv`/`fw_setenv` 工具的配置文件，告知工具在哪个设备和偏移处读写 U-Boot 环境变量。对 rock3c：

```
/dev/disk/by-partlabel/hassos-bootstate    0x0000    0x8000
```

- 设备：`hassos-bootstate` 分区（通过 partlabel 查找，与具体 `/dev/mmcblk0pX` 设备号解耦）
- 偏移：`0x0000`（分区起始）
- 大小：`0x8000`（32768 字节 = 32KB）

HAOS 启动后，`hassio-supervisor` 通过调用 `fw_printenv/fw_setenv` 来读写 OTA 引导状态，而不是直接调用 `mmc` 命令。

### 9.3.10 `systemctl preset-all`

```bash
"${HOST_DIR}/bin/systemctl" --root="${TARGET_DIR}" preset-all
```

Buildroot 构建时将 `systemctl` 安装到宿主机 `HOST_DIR/bin`。`--root` 参数让它操作目标根文件系统（而非宿主机系统）。

`preset-all` 根据 `/usr/lib/systemd/system-preset/*.preset` 文件中的规则，批量启用（`enable`）或禁用（`disable`）服务的开机自启。无需逐个调用 `systemctl enable xxx.service`，统一由 preset 文件声明式管理。

---

## 9.4 `post-image.sh` 流程

在所有文件系统镜像（rootfs.erofs、Image 等）生成后，Buildroot 调用 `post-image.sh`。

### 9.4.1 完整脚本内容

```bash
#!/bin/bash
set -e

SCRIPT_DIR=${BR2_EXTERNAL_HASSOS_PATH}/scripts
BOARD_DIR=${2}
HOOK_FILE=${3}

. "${BR2_EXTERNAL_HASSOS_PATH}/meta"
. "${BOARD_DIR}/meta"

. "${SCRIPT_DIR}/hdd-image.sh"
. "${SCRIPT_DIR}/rootfs-layer.sh"
. "${SCRIPT_DIR}/name.sh"
. "${SCRIPT_DIR}/rauc.sh"
. "${HOOK_FILE}"            # source board-specific hooks

# Cleanup
rm -rf "$(path_boot_dir)"    # 清空 output/images/boot/
mkdir -p "$(path_boot_dir)"

# Hook pre image build stuff
hassos_pre_image             # 来自 hassos-hook.sh

# Disk & OTA
create_disk_image            # 来自 hdd-image.sh

# Hook post image build stuff
hassos_post_image            # 来自 hassos-hook.sh
```

### 9.4.2 `hassos_pre_image()`：填充 boot 目录

```bash
function hassos_pre_image() {
    local BOOT_DATA="$(path_boot_dir)"   # = output/images/boot/

    cp "${BINARIES_DIR}/boot.scr" "${BOOT_DATA}/boot.scr"  # 引导脚本
    cp "${BINARIES_DIR}"/*.dtb "${BOOT_DATA}/"              # 设备树（rk3566-rock-3c.dtb）
    cp "${BOARD_DIR}/boot-env.txt" "${BOOT_DATA}/haos-config.txt"  # 用户配置（空文件）
    cp "${BOARD_DIR}/cmdline.txt" "${BOOT_DATA}/cmdline.txt"        # 内核命令行
}
```

此函数收集 boot 所需的所有文件到 `output/images/boot/` 目录。随后 `create_disk_image()` 中的第一次 genimage 运行会从这个目录读取文件填充 `boot.vfat`：

| 文件 | 来源 | 说明 |
|---|---|---|
| `boot.scr` | `output/images/`（由 mkimage 生成） | U-Boot 引导脚本二进制 |
| `rk3566-rock-3c.dtb` | `output/images/`（内核编译产物） | 设备树二进制 |
| `haos-config.txt` | `board/rockchips/rk3566_rock3c/boot-env.txt`（空文件） | 用户 U-Boot 配置覆盖区 |
| `cmdline.txt` | `board/rockchips/rk3566_rock3c/cmdline.txt` | 内核命令行参数 |

`boot-env.txt` 是空文件，但在用户端可以通过串口进入 U-Boot 将自定义内核参数写入此文件（U-Boot 脚本中有 `fatload ... haos-config.txt; env import` 逻辑，详见第五章）。

### 9.4.3 `hassos_post_image()`：压缩最终镜像

```bash
function hassos_post_image() {
    convert_disk_image_xz
}
```

`convert_disk_image_xz` 定义在 `hdd-image.sh` 中，使用 `xz` 对完整的磁盘镜像进行 LZMA2 高比例压缩：

```
haos_rock3c-17.1.img     → 约 3GB（完整磁盘镜像，主要是未用空间）
haos_rock3c-17.1.img.xz  → 约 1.1GB（xz 压缩后）
```

xz 压缩比极高的原因：3GB 磁盘中 data 分区（2GB）和 system1 分区（256MB 空）包含大量全零扇区，xz 对这类重复模式压缩率接近 100%。

---

## 9.5 变量流向图

以下展示关键变量从定义到使用的完整流向：

```
buildroot-external/meta
  └─ VERSION_MAJOR=17, VERSION_MINOR=1, HASSOS_ID="haos", DEPLOYMENT="production"
        │
        ├─→ hassos_version() = "17.1"
        │       └─→ IMAGE_NAME = "output/images/haos_rock3c-17.1"
        │       └─→ os-release: VERSION_ID=17.1
        │
        └─→ DEPLOYMENT="production"
                └─→ install_rauc_certs() → 使用 rel-ca.pem

board/rockchips/rk3566_rock3c/meta
  └─ BOARD_ID=rock3c, BOARD_NAME="Radxa ROCK 3C", BOOT_SPL=true,
     BOOT_SPL_SIZE=16M, BOOT_ENV_SIZE=0x8000, DISK_SIZE=3G,
     SUPERVISOR_MACHINE=qemuarm-64
        │
        ├─→ os-release: VARIANT_ID=rock3c, SUPERVISOR_MACHINE=qemuarm-64
        ├─→ fw_env.config: 0x8000 环境大小
        ├─→ genimage: DISK_SIZE=3G, BOOT_SPL_SIZE=16M
        └─→ RAUC compatible: "haos-rock3c"
```

---

## 9.6 `set -e` 的意义

三个主脚本和所有库脚本都以 `set -e` 开头：

```bash
#!/bin/bash
set -e
```

这意味着任何命令返回非零退出码，脚本立即终止，Buildroot 将报告构建失败。这防止了部分配置写入失败但构建继续的情况（如证书生成失败但继续生成 RAUC 包，会产生签名损坏的 OTA 包）。

---

## 9.7 小结

三层脚本协作模型：

```
post-build.sh（Buildroot → FS 镜像生成前）
  ├─ fix_rootfs()            清理无用目录/文件，修复配置
  ├─ 符号链接可写文件         localtime, vconsole.conf
  ├─ 写入 os-release          系统标识，HA Supervisor 读取
  ├─ 写入 machine-info        设备类型，systemd 读取
  ├─ prepare_rauc_signing()  自动生成开发证书
  ├─ write_rauc_config()     tempio 渲染 system.conf
  ├─ install_rauc_certs()    按 DEPLOYMENT 选择证书
  ├─ install_bootloader_config() 写入 fw_env.config
  └─ systemctl preset-all    批量启用/禁用服务

post-image.sh（Buildroot → 所有 FS 镜像生成后）
  ├─ hassos_pre_image()      收集 boot 文件到 boot/ 目录
  ├─ create_disk_image()     两阶段 genimage 生成磁盘镜像 + RAUC 包
  └─ hassos_post_image()     xz 压缩最终磁盘镜像
```

移植新板卡时，只需要修改 `hassos-hook.sh` 中的两个函数：`hassos_pre_image()` 控制哪些文件进入 boot 分区，`hassos_post_image()` 控制最终镜像的格式（xz、gz、ova 等），通用构建逻辑不需要改动。

---

**下一章**：[第十章：RAUC OTA 更新机制](rock3c-10-rauc-ota) — 解析 RAUC 框架如何实现安全的 A/B 分区在线更新，以及 `system.conf.gtpl` 和 `manifest.raucm.gtpl` 的完整语义。
