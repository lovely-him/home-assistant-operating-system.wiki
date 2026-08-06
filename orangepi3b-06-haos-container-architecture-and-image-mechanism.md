# HAOS 容器架构与镜像机制

> 记录日期：2026-02-22
> 基于 HAOS 17.1 源码分析
> 前置阅读：5_haos-add-new-board.md

---

## 1. HAOS 中的两类"容器"

HAOS 构建和运行过程中涉及两种完全不同的"容器"，容易混淆。

### 1.1 构建容器（编译环境）

仓库根目录的 `Dockerfile` 定义了一个 Debian Bullseye 容器，内含交叉编译所需的工具链：

```
Dockerfile → docker build -t hassos:local .
scripts/enter.sh → docker run ... hassos:local bash
```

这个容器的作用是提供一致的编译环境（make、gcc、skopeo、jq 等），与目标硬件无关。所有开发板共用同一个构建容器。`scripts/enter.sh` 将仓库目录挂载到容器内的 `/build`，编译产物通过 volume 映射写回宿主机。

### 1.2 应用容器镜像（运行时组件）

构建过程中，`hassio.mk` 调用 `fetch-container-image.sh` 通过 skopeo 从 ghcr.io 下载 Home Assistant 的应用层容器镜像，打包进最终的磁盘镜像。这些容器在目标设备上由 Docker 引擎加载运行。

`hassio.mk:21` 定义了需要拉取的镜像列表：

```makefile
HASSIO_CONTAINER_IMAGES_ARCH = supervisor dns audio cli multicast observer core
```

### 1.3 rootfs 的来源

rootfs 既不来自构建容器，也不来自应用容器。它由 Buildroot 从源码交叉编译生成，包含 Linux 内核、systemd、Docker 引擎、RAUC 等系统组件。rootfs 不依赖任何预编译镜像。

---

## 2. Docker 与 Supervisor 基础概念

### 2.1 Docker 容器的定位

Docker 容器是一种轻量级隔离环境，与已有技术的对比：

| 技术 | 隔离范围 | 共享内核 | 启动速度 |
|------|---------|---------|---------|
| conda 环境 | Python 包和依赖 | 是 | 即时 |
| Docker 容器 | 文件系统、进程、网络 | 是 | 秒级 |
| VM 虚拟机 | 整个操作系统 | 否（模拟硬件） | 分钟级 |

Docker 容器与宿主机共享同一个 Linux 内核，但拥有独立的文件系统和进程空间。

### 2.2 HAOS 运行时架构

设备启动后的层次结构：

```
硬件（Orange Pi 3B / RPI / x86 等）
└── Linux 内核 + 设备树
    └── systemd
        └── Docker 引擎
            ├── Supervisor 容器  ← 管理所有其他容器
            ├── Core 容器        ← Home Assistant 主程序（Python）
            ├── DNS 容器         ← 域名解析服务
            ├── Audio 容器       ← 音频服务
            ├── CLI 容器         ← 命令行工具
            ├── Observer 容器    ← 健康检查
            ├── Multicast 容器   ← mDNS 服务
            └── Add-on 容器们    ← 用户安装的扩展
```

### 2.3 Supervisor 的角色

Supervisor 是 HAOS 的核心管理程序，由 `hassos-supervisor` 脚本（`rootfs-overlay/usr/sbin/hassos-supervisor`）启动。它的职责：

- 下载、更新、启动、停止其他容器（包括 Core）
- 管理用户安装的 Add-on
- 处理备份和 OTA 更新
- 向 Home Assistant 报告系统信息（机器类型、架构等）

Supervisor 本身也是一个 Docker 容器，通过挂载 `/run/docker.sock` 获得管理其他容器的能力。

### 2.4 为什么所有功能都在容器里

HAOS 的 rootfs 使用 SquashFS 只读文件系统。系统层极度精简，核心职责只有一个：运行 Docker。所有"有用的功能"都在容器内运行，这样 OS 层和应用层可以独立更新，应用层的任何问题不会损坏系统。

---

## 3. 容器镜像的命名与架构依赖

### 3.1 镜像名模板

`hassio.mk:12` 定义了版本信息的来源 URL：

```makefile
HASSIO_VERSION_URL = "https://version.home-assistant.io/"
```

构建时从该 URL 下载 `stable.json`（或 `beta.json`/`dev.json`），其中 `images` 字段定义了所有镜像的命名模板：

```json
{
  "images": {
    "core": "ghcr.io/home-assistant/{machine}-homeassistant",
    "supervisor": "ghcr.io/home-assistant/{arch}-hassio-supervisor",
    "cli": "ghcr.io/home-assistant/{arch}-hassio-cli",
    "audio": "ghcr.io/home-assistant/{arch}-hassio-audio",
    "dns": "ghcr.io/home-assistant/{arch}-hassio-dns",
    "observer": "ghcr.io/home-assistant/{arch}-hassio-observer",
    "multicast": "ghcr.io/home-assistant/{arch}-hassio-multicast"
  }
}
```

`fetch-container-image.sh:34-36` 通过 jq 将 `{arch}` 和 `{machine}` 替换为实际值。

### 3.2 两种命名模式

| 镜像类型 | 命名模式 | 区分维度 | 示例 |
|---------|---------|---------|------|
| Supervisor/DNS/Audio/CLI/Observer/Multicast | `{arch}-hassio-*` | CPU 架构 | `aarch64-hassio-supervisor` |
| Core | `{machine}-homeassistant` | 机器类型 | `odroid-m1-homeassistant` |

所有 aarch64 开发板共享同一套 Supervisor/DNS/Audio 等镜像。只有 Core 镜像按机器类型区分。

### 3.3 同架构不同 machine 的 Core 镜像差异

通过 skopeo 对比 `odroid-m1`、`odroid-c4`、`raspberrypi4-64` 的 landingpage 镜像，layer digest 不同，但差异仅来自镜像元数据中的 label：

```
io.hass.machine: odroid-m1    ← 唯一的区别
io.hass.arch: aarch64          ← 相同
io.hass.type: landingpage      ← 相同
```

Core 的 Dockerfile（`home-assistant/core` 仓库）使用 `ARG BUILD_FROM` / `FROM ${BUILD_FROM}` 参数化基础镜像，同架构下基础镜像相同，Python 代码完全相同。不同 machine 的 Core 镜像在功能上没有任何差异。

### 3.4 官方支持的机器类型

`https://version.home-assistant.io/stable.json` 的 `hassos` 字段列出了所有官方支持的机器类型：

```
generic-aarch64, generic-x86-64, green, khadas-vim3,
odroid-c2, odroid-c4, odroid-m1, odroid-m1s, odroid-n2,
ova, rpi3-64, rpi4-64, rpi5-64, yellow
```

只有这些机器类型在 ghcr.io 上有对应的 Core 镜像。新板子如果使用不在此列表中的 machine name，拉取会失败。

---

## 4. Machine Type 的双阶段配置

Machine type 在构建时和运行时分别由不同的配置项控制，作用于不同阶段。

### 4.1 构建时：BR2_PACKAGE_HASSIO_MACHINE

定义在 defconfig 文件中（如 `orangepi3b_defconfig:164`）。

作用：`hassio.mk:33` 将此值传给 `fetch-container-image.sh` 的 `$2` 参数，用于替换镜像名模板中的 `{machine}` 占位符，从 ghcr.io 拉取容器镜像。

```makefile
# hassio.mk:31-34
$(foreach image,$(HASSIO_CONTAINER_IMAGES_ARCH),\
    $(BR2_EXTERNAL_HASSOS_PATH)/package/hassio/fetch-container-image.sh \
        $(BR2_PACKAGE_HASSIO_ARCH) $(BR2_PACKAGE_HASSIO_MACHINE) ...
```

### 4.2 运行时：SUPERVISOR_MACHINE

定义在板级 `meta` 文件中（如 `board/rockchips/rk3566_orangepi3b/meta:11`）。

传递路径：

```
meta 文件
  → post-build.sh:34 写入 /usr/lib/os-release
    → hassos-supervisor:9 通过 `. /etc/os-release` 读取
      → hassos-supervisor:114 作为环境变量传给 Supervisor 容器
        → Supervisor 用此值决定下载哪个 Core 镜像
```

具体代码链路：

1. `post-build.sh:34`：`echo "SUPERVISOR_MACHINE=${SUPERVISOR_MACHINE}"` 写入 os-release
2. `hassos-supervisor:9`：`. /etc/os-release` 加载变量
3. `hassos-supervisor:114`：`-e SUPERVISOR_MACHINE=${SUPERVISOR_MACHINE}` 传入容器

### 4.3 两者不一致时的后果

| BR2_PACKAGE_HASSIO_MACHINE | SUPERVISOR_MACHINE | 构建 | 运行时 |
|---------------------------|-------------------|------|--------|
| `odroid-m1`（已有） | `odroid-m1`（已有） | 通过 | 正常 |
| `odroid-m1`（已有） | `orangepi3b`（不存在） | 通过 | Supervisor 下载 Core 失败 |
| `orangepi3b`（不存在） | `odroid-m1`（已有） | 构建失败（403） | — |

对于未注册的新板子，两个值都应设为已有的兼容机器类型。

### 4.4 两个阶段拉取的是同一个镜像吗

是同一个镜像仓库，但 tag 不同。以 Core 镜像为例：

| 阶段 | 拉取主体 | 镜像名 | tag | 大小 |
|------|---------|--------|-----|------|
| 构建时 | `fetch-container-image.sh`（skopeo） | `ghcr.io/home-assistant/odroid-m1-homeassistant` | `landingpage` | 极小（几 MB） |
| 运行时 | Supervisor 容器（docker pull） | `ghcr.io/home-assistant/odroid-m1-homeassistant` | `2025.2.0`（举例） | 数百 MB |

`BR2_PACKAGE_HASSIO_MACHINE` 和 `SUPERVISOR_MACHINE` 控制的是同一个镜像仓库名中的 `{machine}` 字段，只是在不同阶段、由不同程序使用。正常情况下两者必须一致。

---

## 5. 容器镜像的运行时加载

### 5.1 构建时：7 个镜像全部打包进 data 分区

`hassio.mk` 构建阶段通过 `fetch-container-image.sh` 拉取全部 7 个镜像（supervisor、dns、audio、cli、multicast、observer、core），保存为 OCI tar 文件。随后 `create-data-partition.sh` 创建 data.ext4 分区，在其中启动一个 Docker-in-Docker 容器，由 `dind-import-containers.sh` 将所有 tar 通过 `docker load` 导入 Docker 存储。

因此，首次启动时这 7 个镜像已经存在于本地 Docker 中，不需要联网即可运行（Core 除外，见 5.2）。

### 5.2 Core：构建时打包 landingpage，运行时替换为完整版

`hassio.mk:24-25` 在下载 `version.json` 后，强制将 core 版本覆盖为 `"landingpage"`：

```makefile
curl -s $(HASSIO_VERSION_URL)$(HASSIO_VERSION_CHANNEL)".json" \
    | jq '.core = "landingpage"' > $(@D)/version.json
```

landingpage 是一个极小的 Go 程序（源码在 `home-assistant/landingpage` 仓库），基于 `scratch` 空镜像构建，仅提供一个引导页面告知用户系统正在初始化。

这样设计的原因：
- 控制镜像体积：避免将数百 MB 的 Core 打包进 SD 卡镜像
- 版本新鲜度：Core 每月发布新版本，打包进 OS 镜像会导致用户拿到过时版本
- 更新解耦：OS 通过 RAUC 更新，Core 通过 Supervisor 独立更新

### 5.3 首次启动时 Core 的下载流程

设备首次启动后：

1. systemd 启动 Docker 引擎
2. `hassos-supervisor` 脚本启动 Supervisor 容器（构建时已打包）
3. Supervisor 读取 `SUPERVISOR_MACHINE` 环境变量
4. Supervisor 访问 `version.home-assistant.io` 获取最新 Core 版本号
5. Supervisor 拉取 `ghcr.io/home-assistant/{machine}-homeassistant:{version}`
6. Core 容器启动，用户可以访问 Home Assistant 界面

### 5.4 其他 6 个镜像的运行时行为

| 镜像 | 首次启动 | 后续更新 | 管理者 |
|------|---------|---------|--------|
| Supervisor | 直接使用构建时打包的版本 | `hassos-supervisor` 脚本检查 `updater.json` 并拉取新版本 | OS 层脚本 |
| DNS/Audio/CLI/Multicast/Observer | 直接使用构建时打包的版本 | Supervisor 定期检查 `version.home-assistant.io`，发现新版本时拉取更新 | Supervisor |
| Core | landingpage 被立即替换 | 同上，由 Supervisor 管理 | Supervisor |

Supervisor 比较特殊：它不由自己管理，而是由 `hassos-supervisor` 脚本（`rootfs-overlay/usr/sbin/hassos-supervisor:42-67`）管理。脚本在每次启动时检查镜像是否存在，缺失时从 `updater.json` 读取版本号并 `docker pull`。

其余 5 个插件镜像（dns、audio、cli、multicast、observer）首次启动时不会被重新拉取，直接使用构建时打包的版本运行。只有当 Supervisor 在后续的定期更新检查中发现有新版本时，才会拉取替换。

### 5.5 自定义拉取源的可行性

**构建时**改源简单：修改 `hassio.mk:12` 的 `HASSIO_VERSION_URL`，或在 `jq` 处理步骤中替换 `images` 字段的 registry 地址。

**运行时**改源需要额外工作：Supervisor 在运行时独立访问 `version.home-assistant.io` 和 `ghcr.io`，这部分逻辑在 `home-assistant/supervisor` 仓库的代码中，不在 HAOS 仓库内。需要配置 Supervisor 使用自定义的 version URL 和 registry 地址。

对于添加新板子的场景，不需要改源。将 `BR2_PACKAGE_HASSIO_MACHINE` 和 `SUPERVISOR_MACHINE` 都设为已有的兼容机器类型（如同架构的 `odroid-m1`），即可正常构建和运行。

---

**文档结束**

> 本文档基于 2026-02-22 会话中对 HAOS 17.1 容器架构的讨论整理。
