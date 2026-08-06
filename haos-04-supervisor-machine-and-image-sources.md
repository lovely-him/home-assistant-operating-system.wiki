# SUPERVISOR_MACHINE 与容器镜像源

## 1. 问题描述

him fork 为 Orange Pi 3B 注册了独立的机器类型 `SUPERVISOR_MACHINE=orangepi3b`。由于 Home Assistant 官方容器仓库（`ghcr.io/home-assistant/`）不存在 `orangepi3b-homeassistant` 镜像，必须自行构建并托管对应的容器镜像。当前方案是将 core 和 supervisor 镜像托管在 `ghcr.io/lovely-him/`，并通过自定义版本服务器指向这些镜像。

本笔记分析这一机制的完整链路，以及一种更省事的替代方案。

## 2. 机制说明

SUPERVISOR_MACHINE 的值从构建到运行经过以下链路：

```
板级 meta 文件
  ↓ (post-build.sh:34 写入)
/usr/lib/os-release
  ↓ (hassos-supervisor:9 加载)
环境变量 SUPERVISOR_MACHINE
  ↓ (hassos-supervisor:114 传入容器)
Supervisor 容器
  ↓ (查询 version.json)
确定要拉取的 Core 镜像名
```

### 构建时：fetch-container-image.sh

`fetch-container-image.sh` 从 version.json 的 `images` 字段读取镜像模板，进行变量替换（`fetch-container-image.sh:34-37`）：

```bash
image_name=$(jq -e -r --arg image_json_name "${image_json_name}" \
    --arg arch "${arch}" --arg machine "${machine}" \
    '.images[$image_json_name] | sub("{arch}"; $arch) | sub("{machine}"; $machine)' \
    < "${version_json}")
```

当前 version.json（`lovely-him.github.io/version/stable.json`）中的 `images` 字段：

| 镜像 | 模板 | 替换变量 |
|------|------|----------|
| core | `ghcr.io/lovely-him/{machine}-homeassistant` | `{machine}` → orangepi3b |
| supervisor | `ghcr.io/lovely-him/{arch}-hassio-supervisor` | `{arch}` → aarch64 |
| cli | `ghcr.io/home-assistant/{arch}-hassio-cli` | `{arch}` → aarch64 |
| audio | `ghcr.io/home-assistant/{arch}-hassio-audio` | `{arch}` → aarch64 |
| dns | `ghcr.io/home-assistant/{arch}-hassio-dns` | `{arch}` → aarch64 |
| observer | `ghcr.io/home-assistant/{arch}-hassio-observer` | `{arch}` → aarch64 |
| multicast | `ghcr.io/home-assistant/{arch}-hassio-multicast` | `{arch}` → aarch64 |

只有 core 和 supervisor 指向 `ghcr.io/lovely-him/`，其余 5 个插件仍使用官方源。

### 运行时：hassos-supervisor

`hassos-supervisor:16` 硬编码了 supervisor 镜像地址：

```bash
SUPERVISOR_IMAGE="ghcr.io/lovely-him/${SUPERVISOR_ARCH}-hassio-supervisor"
```

`hassos-supervisor:114` 将 `SUPERVISOR_MACHINE` 作为环境变量传入 Supervisor 容器：

```bash
-e SUPERVISOR_MACHINE=${SUPERVISOR_MACHINE} \
```

Supervisor 容器启动后，根据 `SUPERVISOR_MACHINE` 的值从 version.json 查找对应的 Core 版本和镜像地址。

## 3. 当前方案：自定义机器类型 + 自定义镜像源

当前 him fork 的完整配置：

| 配置项 | 值 |
|--------|-----|
| `SUPERVISOR_MACHINE` | `orangepi3b`（板级 meta 文件） |
| `SUPERVISOR_ARCH` | `aarch64`（板级 meta 文件） |
| 版本服务器 | `lovely-him.github.io/version/`（hassio.mk:12） |
| Core 镜像 | `ghcr.io/lovely-him/orangepi3b-homeassistant`（version.json） |
| Supervisor 镜像 | `ghcr.io/lovely-him/aarch64-hassio-supervisor`（version.json + hassos-supervisor:16） |
| 插件镜像 | `ghcr.io/home-assistant/aarch64-hassio-*`（version.json，官方源） |

维护负担：

- 需要在 `ghcr.io/lovely-him/` 构建并发布 `orangepi3b-homeassistant` 镜像（每次 HA Core 发版都需同步）
- 需要在 `ghcr.io/lovely-him/` 构建并发布 `aarch64-hassio-supervisor` 镜像（每次 Supervisor 发版都需同步）
- 需要维护 `lovely-him.github.io/version/stable.json` 中的版本号和镜像模板

具体涉及的文件改动已在笔记 2（第 3.2-3.5 节）中记录，此处不重复。

## 4. 替代方案：使用 qemuarm-64 通用类型

Home Assistant supervised-installer 官方文档明确说明：`qemuarm-64` 是 "use this for any aarch64 machine" 的通用类型。HAOS 自身的 `generic-aarch64` 板级也使用 `SUPERVISOR_MACHINE=qemuarm-64`（见 `buildroot-external/board/arm-uefi/generic-aarch64/meta`）。

如果将 `SUPERVISOR_MACHINE` 改为 `qemuarm-64`，并将 version.json 的镜像模板改回官方源：

| 配置项 | 当前值 | 替代值 |
|--------|--------|--------|
| `SUPERVISOR_MACHINE` | `orangepi3b` | `qemuarm-64` |
| version.json `images.core` | `ghcr.io/lovely-him/{machine}-homeassistant` | `ghcr.io/home-assistant/{machine}-homeassistant` |
| version.json `images.supervisor` | `ghcr.io/lovely-him/{arch}-hassio-supervisor` | `ghcr.io/home-assistant/{arch}-hassio-supervisor` |
| hassos-supervisor:16 | `ghcr.io/lovely-him/...` | `ghcr.io/home-assistant/...` |
| dind-import-containers.sh:23 | `ghcr.io/lovely-him/...` | `ghcr.io/home-assistant/...` |
| hassos-supervisor:51 | `lovely-him.github.io/version/...` | `version.home-assistant.io/...`（或保留自定义） |

替代方案下的镜像拉取结果：

- Core：`ghcr.io/home-assistant/qemuarm-64-homeassistant:2026.2.3` — 官方已有，无需自建
- Supervisor：`ghcr.io/home-assistant/aarch64-hassio-supervisor` — 官方已有，无需自建
- 插件：不变，本来就是官方源

维护负担降为零：不再需要构建、发布或同步任何自定义容器镜像。

## 5. 方案对比

| 维度 | 当前方案（orangepi3b + lovely-him） | 替代方案（qemuarm-64 + 官方源） |
|------|--------------------------------------|----------------------------------|
| 镜像维护 | 每次 Core/Supervisor 发版需同步构建 | 无需维护，直接使用官方镜像 |
| 版本服务器 | 需维护 version.json 的版本号和镜像模板 | 可直接使用 `version.home-assistant.io`，或保留自定义服务器仅修改模板 |
| 硬件识别 | Supervisor 精确识别为 orangepi3b | Supervisor 识别为 qemuarm-64（通用 aarch64） |
| 板级专属功能 | 未来如有 orangepi3b 专属功能可正确匹配 | 无法匹配板级专属功能（目前不存在） |
| Core 预装 | 需要自建镜像才能预装 | 可直接从官方拉取预装，hassio.mk 的 `HASSIO_CORE_FULL` 逻辑不受影响 |
| 代码改动量 | 需修改 5 个文件（见笔记 2 第 3.2-3.5 节） | 仅需修改 meta 文件 + 还原笔记 2 中的 5 处改动 |

## 6. 需改动的文件清单（如切换到替代方案）

1. `buildroot-external/board/rockchips/rk3566_orangepi3b/meta` — `SUPERVISOR_MACHINE=orangepi3b` 改为 `SUPERVISOR_MACHINE=qemuarm-64`
2. `buildroot-external/rootfs-overlay/usr/sbin/hassos-supervisor:16` — 还原为 `ghcr.io/home-assistant/`
3. `buildroot-external/rootfs-overlay/usr/sbin/hassos-supervisor:51` — 还原为 `version.home-assistant.io`（或保留自定义版本服务器）
4. `buildroot-external/package/hassio/dind-import-containers.sh:23` — 还原为 `ghcr.io/home-assistant/`
5. `buildroot-external/package/hassio/hassio.mk:12` — 还原为 `version.home-assistant.io`（或保留）
6. `buildroot-external/package/hassio/create-data-partition.sh:12` — 还原为 `version.home-assistant.io`（或保留）
7. `buildroot-external/rootfs-overlay/usr/libexec/hassos-apparmor:4` — 还原为 `version.home-assistant.io`（或保留）
8. `lovely-him.github.io/version/stable.json` — `images.core` 和 `images.supervisor` 模板改回 `ghcr.io/home-assistant/`

其中第 2-7 项的改动详情见笔记 2 第 3.2-3.5 节，此处仅列出需还原的文件。

注意：版本服务器（hassio.mk:12、hassos-supervisor:51、create-data-partition.sh:12、hassos-apparmor:4）可以选择保留自定义地址 `lovely-him.github.io/version/`，用于控制更新节奏。此时只需修改 version.json 中的镜像模板，不需要还原这 4 处 URL。
