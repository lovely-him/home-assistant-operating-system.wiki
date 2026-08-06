# 03 - OTA 与版本更新系统

本章分析版本服务器、RAUC OTA 更新、hassio 包构建流程及构建频道相关的差异。

## 3.1 版本服务器（hassio.mk）

**文件路径**：`buildroot-external/package/hassio/hassio.mk`

**状态**：him fork 已自定义 ✅

### operating-system（him fork）当前配置

```makefile
HASSIO_VERSION_URL = "https://lovely-him.github.io/version/"
```

构建时从此 URL 拉取 `stable.json` / `beta.json` / `dev.json`，获取各组件版本号和容器镜像信息。

### HAOS-CN 仓库

HAOS-CN 仓库中**没有** `hassio.mk` 文件。README 提到"版本检测服务迁移至国内腾讯BGP节点"，此修改由外部构建脚本实现。

### 对比结论

him fork 已经将版本服务器指向自己的 GitHub Pages（`lovely-him.github.io/version/`），无需参考 HAOS-CN。

## 3.2 AppArmor 配置下载（create-data-partition.sh）

**文件路径**：`buildroot-external/package/hassio/create-data-partition.sh`

**状态**：him fork 已自定义 ✅

### operating-system（him fork）当前配置

```bash
APPARMOR_URL="https://lovely-him.github.io/version/apparmor_${channel}.txt"
```

构建数据分区时从此 URL 下载 AppArmor 配置文件。

### HAOS-CN 仓库

HAOS-CN 仓库中**没有** `create-data-partition.sh` 文件，此文件来自上游。

### 对比结论

him fork 已自定义，无需参考。

## 3.3 RAUC OTA 配置

**文件路径**：`buildroot-external/ota/system.conf.gtpl`

**状态**：两者无差异

### operating-system 当前配置

```ini
[system]
compatible={{ env "ota_compatible" }}
mountprefix=/run/rauc
statusfile=/mnt/boot/rauc.db
bootloader={{ env "BOOTLOADER" }}

[keyring]
path=/etc/rauc/keyring.pem

[slot.boot.0]
device=/dev/disk/by-partlabel/hassos-boot
...
```

标准 RAUC 双分区 A/B 更新方案，使用 Go 模板根据环境变量生成配置。

### HAOS-CN 仓库

HAOS-CN 仓库中**没有** `ota/` 目录。OTA 更新服务器的替换（README 提到"OTA升级服务迁移至国内腾讯BGP节点"）由外部构建脚本实现，可能修改的是 RAUC 的更新检查 URL 而非此配置文件。

## 3.4 构建频道（Config.in）

**文件路径**：`buildroot-external/package/hassio/Config.in`

**状态**：两者无差异

```
config BR2_PACKAGE_HASSIO_CHANNEL_STABLE
    bool "Stable"
config BR2_PACKAGE_HASSIO_CHANNEL_BETA
    bool "Beta"
config BR2_PACKAGE_HASSIO_CHANNEL_DEV
    bool "Dev"
```

HAOS-CN 仓库中没有修改此文件。三个频道的选择机制与上游一致。

## 3.5 容器镜像拉取（fetch-container-image.sh）

**文件路径**：`buildroot-external/package/hassio/fetch-container-image.sh`

**状态**：两者无差异

此脚本负责在构建时通过 `skopeo` 拉取容器镜像（supervisor、dns、audio、cli、multicast、observer、core）。关键流程：

1. 从 `version.json` 读取镜像名和版本号
2. 通过 `skopeo inspect` 获取 digest
3. 通过 `skopeo copy` 下载为 OCI archive
4. 使用文件锁避免并发竞争

HAOS-CN 仓库中没有修改此脚本。README 提到"镜像拉取服务迁移至国内腾讯BGP节点"，推测外部脚本可能修改了 `version.json` 中的镜像仓库地址（如将 `ghcr.io` 替换为国内镜像）。

## 3.6 hassio.mk 构建流程详解

him fork 的 `hassio.mk` 完整构建流程：

```
HASSIO_CORE_FULL = y  →  构建时预拉取完整 Core 镜像（首次启动无需网络）

CONFIGURE:
  curl version_url/channel.json → 设置 .core 为实际版本（非 landingpage）

BUILD:
  foreach image in (supervisor dns audio cli multicast observer core):
    fetch-container-image.sh → 下载容器镜像到 images/

INSTALL_IMAGES:
  create-data-partition.sh → 创建 data.ext4 分区，导入容器镜像
```

HAOS-CN 的 defconfig 中均包含 `BR2_PACKAGE_HASSIO=y`，使用相同的构建流程。

## 3.7 本章小结

| OTA/版本组件 | 仓库可见性 | him fork 现状 | 可参考价值 |
|-------------|-----------|--------------|-----------|
| 版本服务器 URL | ❌ 不可见 | 已自定义（lovely-him.github.io） | 无需参考 |
| AppArmor URL | ❌ 不可见 | 已自定义（lovely-him.github.io） | 无需参考 |
| RAUC OTA 配置 | ❌ 不可见 | 使用上游模板 | 无法参考（外部脚本） |
| 构建频道 | — | 与上游一致 | 无差异 |
| 容器镜像拉取 | ❌ 不可见 | 使用上游脚本 | 无法参考（外部脚本） |
