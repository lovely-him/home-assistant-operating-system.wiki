# Core 镜像预装到 HAOS

## 1. 问题描述

原版 HAOS 首次启动时，Supervisor 发现 Core 镜像为 `landingpage`（一个几 MB 的占位页面），需要联网从容器仓库下载真正的 HA Core 镜像（aarch64 约 750MB+）。在网络条件差或无网络的环境下，首次启动无法完成 HA 初始化。

目标：构建时将完整 Core 镜像预装到 data 分区，首次启动无需联网即可运行 HA Core。

## 2. 原版机制

原版构建流程（`hassio.mk`）：

```makefile
# hassio.mk:22-25 (origin/dev)
HASSIO_CONTAINER_IMAGES_ARCH = supervisor dns audio cli multicast observer core

define HASSIO_CONFIGURE_CMDS
	curl -s $(HASSIO_VERSION_URL)$(HASSIO_VERSION_CHANNEL)".json" | jq '.core = "landingpage"' > $(@D)/version.json
endef
```

`jq '.core = "landingpage"'` 将 version.json 中的 core 版本强制覆盖为 `landingpage`。后续 `fetch-container-image.sh` 根据这个 version.json 拉取镜像时，core 拉到的就是 landingpage 占位镜像而非真正的 HA Core。

设计意图：landingpage 容器监听 8123 端口，在 Core 下载期间向用户显示"正在准备 Home Assistant"的等待页面。Core 下载完成后 Supervisor 自动替换 landingpage 为真正的 Core。这样做是为了减小镜像体积、加快烧录速度，代价是首次启动必须联网。

## 3. 改动清单

共修改 1 个文件（`hassio.mk`），其余 4 个文件的改动属于镜像源替换（`ghcr.io/home-assistant` → `ghcr.io/lovely-him`），与 Core 预装逻辑无关但在同一批次提交中，一并记录。

### 3.1 hassio.mk — 核心改动

文件路径：`buildroot-external/package/hassio/hassio.mk`

新增 `HASSIO_CORE_FULL` 开关，控制是否预装完整 Core：

```diff
 HASSIO_CONTAINER_IMAGES_ARCH = supervisor dns audio cli multicast observer core

+HASSIO_CORE_FULL = y
+
+ifeq ($(HASSIO_CORE_FULL),y)
+define HASSIO_CONFIGURE_CMDS
+	# Deploy full Core image so first boot doesn't need network to pull it
+	# Set .core to the actual version from .homeassistant.{machine} instead of "landingpage"
+	curl -s $(HASSIO_VERSION_URL)$(HASSIO_VERSION_CHANNEL)".json" | jq --arg machine "$(BR2_PACKAGE_HASSIO_MACHINE)" '.core = .homeassistant[$$machine]' > $(@D)/version.json
+endef
+else
 define HASSIO_CONFIGURE_CMDS
 	# Deploy only landing page for "core" by setting version to "landingpage"
 	curl -s $(HASSIO_VERSION_URL)$(HASSIO_VERSION_CHANNEL)".json" | jq '.core = "landingpage"' > $(@D)/version.json
 endef
+endif
```

关键变化：

- `HASSIO_CORE_FULL = y` 时，jq 从 `.homeassistant[machine]` 字段读取当前机器对应的真实 Core 版本号（如 `2025.2.0`），写入 version.json 的 `.core` 字段
- `HASSIO_CORE_FULL` 未设置或为 `n` 时，保持原版 landingpage 行为
- `$$machine` 中双 `$` 是 Makefile 语法，转义后传给 shell 为 `$machine`

后续 `HASSIO_BUILD_CMDS` 中的 `fetch-container-image.sh` 不需要修改，它读取 version.json 中的 core 版本号去拉取镜像，现在拉到的就是完整 Core。

### 3.2 haos-supervisor — 镜像源替换

文件路径：`buildroot-external/rootfs-overlay/usr/sbin/haos-supervisor`

```diff
# 第16行
-SUPERVISOR_IMAGE="ghcr.io/home-assistant/${SUPERVISOR_ARCH}-hassio-supervisor"
+SUPERVISOR_IMAGE="ghcr.io/lovely-him/${SUPERVISOR_ARCH}-hassio-supervisor"

# 第51行
-SUPERVISOR_VERSION="$(curl -s --location https://version.home-assistant.io/stable.json | jq -e -r '.supervisor')"
+SUPERVISOR_VERSION="$(curl -s --location https://lovely-him.github.io/version/stable.json | jq -e -r '.supervisor')"
```

### 3.3 dind-import-containers.sh — 镜像源替换

文件路径：`buildroot-external/package/hassio/dind-import-containers.sh`

```diff
# 第23行
-docker tag "${supervisor}" "ghcr.io/home-assistant/${arch}-hassio-supervisor:latest"
+docker tag "${supervisor}" "ghcr.io/lovely-him/${arch}-hassio-supervisor:latest"
```

### 3.4 create-data-partition.sh — 镜像源替换

文件路径：`buildroot-external/package/hassio/create-data-partition.sh`

```diff
# 第12行
-APPARMOR_URL="https://version.home-assistant.io/apparmor_${channel}.txt"
+APPARMOR_URL="https://lovely-him.github.io/version/apparmor_${channel}.txt"
```

### 3.5 haos-apparmor — 镜像源替换

文件路径：`buildroot-external/rootfs-overlay/usr/libexec/haos-apparmor`

```diff
# 第4行
-APPARMOR_URL="https://version.home-assistant.io/apparmor.txt"
+APPARMOR_URL="https://lovely-him.github.io/version/apparmor.txt"
```

## 4. 踩坑记录

### 4.1 data 分区大小是否需要增大

初始疑虑：原版 data 分区初始大小 1280M（`create-data-partition.sh:17`），加上完整 Core 镜像是否装不下？

结论：不需要增大。`haos-expand` 服务在首次启动时会将 data 分区扩展到存储设备的剩余空间，1280M 只是构建时的初始大小。构建阶段写入的所有容器镜像（supervisor + 6 个插件 + 完整 Core）在 1280M 内可以容纳，因为 OCI 镜像以 tar 包形式存储，经 Docker-in-Docker 导入后的实际占用在可控范围内。

### 4.2 Makefile 中 jq 的 `$$machine` 转义

第一次写 jq 命令时用了 `$machine`，Makefile 将其解释为空变量导致 jq 报错。Makefile 中引用 shell 变量必须用 `$$` 转义：

```makefile
# 错误：$machine 被 Makefile 吃掉
jq --arg machine "$(BR2_PACKAGE_HASSIO_MACHINE)" '.core = .homeassistant[$machine]'

# 正确：$$machine 转义后传给 shell 为 $machine
jq --arg machine "$(BR2_PACKAGE_HASSIO_MACHINE)" '.core = .homeassistant[$$machine]'
```

### 4.3 首次启动无 landingpage 等待页面

预装 Core 后，Supervisor 检测到 Core 镜像已存在，跳过 landingpage 直接启动 Core。Core 初始化期间（约 5 分钟）8123 端口无进程监听，浏览器显示"无法访问"。

这不是 bug：原版 HAOS 在 Core 下载完成后的每次重启也有同样的等待期，landingpage 只在首次下载期间出现过一次。预装方案的首次启动体验与原版的后续重启体验一致。

如需在 Core 初始化期间查看状态，可通过 observer 容器的 4357 端口访问：`http://<IP>:4357/`。

### 4.4 HASSIO_CONTAINER_IMAGES_ARCH 中 core 已包含

原版的 `HASSIO_CONTAINER_IMAGES_ARCH` 列表中已经包含 `core`，`fetch-container-image.sh` 本来就会拉取 core 镜像。区别仅在于 version.json 中 `.core` 的值是 `landingpage` 还是真实版本号。因此只需修改 `HASSIO_CONFIGURE_CMDS` 中的 jq 命令，不需要改动构建流程的其他部分。

## 5. 回退方法

将 `hassio.mk` 中的开关改为 `n`：

```makefile
HASSIO_CORE_FULL = n
```

或直接删除 `HASSIO_CORE_FULL` 相关的 `ifeq/else/endif` 块，恢复为原版的单一 `HASSIO_CONFIGURE_CMDS`。

重新构建即可。data 分区内容在构建时重新生成，不影响已部署设备的用户数据（已部署设备的 Core 镜像由 Supervisor 管理，与构建时的预装无关）。

> 相关：`haos-15`（容器镜像预热解决首启慢）—— 预装快照在运行时不被 containerd 完全信任的问题及构建期预热方案。
