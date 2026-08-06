# HAOS 容器镜像独立化流程

> 记录日期：2026-02-23
> 目标：使 Orange Pi 3B 使用自有 machine name `orangepi3b`，摆脱对 HA 官方容器 registry 的依赖
> 计划书：`~/.claude/plans/steady-dazzling-goblet.md`

---

## 背景

HAOS 构建和运行时依赖 HA 官方两个基础设施：
- `version.home-assistant.io` — 版本信息 JSON + AppArmor profile
- `ghcr.io/home-assistant/` — 容器镜像 registry

当 machine name 设为 `orangepi3b`（官方不存在的类型）时，构建时拉取镜像失败，运行时 Supervisor 查询版本 KeyError。

核心洞察：同架构 Core 镜像功能完全相同（仅 label 不同），不需要从源码编译，retag 即可。

---

## 总体架构

```
[lovely-him GitHub 账户]
├── operating-system (已有 fork)     ← HAOS 构建，8 处 URL 替换
├── version (fork, GitHub Pages)     ← 替代 version.home-assistant.io
├── hassio-supervisor-custom (新建)  ← 3 行 Dockerfile 包装 Supervisor
└── ha-core-mirror (新建)            ← CI retag Core 镜像
```

依赖关系：
- `version` 提供版本信息，被 HAOS 构建时和 Supervisor 运行时读取
- `ha-core-mirror` 提供 Core 镜像，被 HAOS 构建时打包和 Supervisor 运行时拉取
- `hassio-supervisor-custom` 提供改版 Supervisor，将其版本查询 URL 指向自有端点
- 5 个插件镜像（dns/audio/cli/multicast/observer）继续用 HA 官方，按 `{arch}` 区分，通用

---

## Phase 0.1：版本端点

**仓库**：`https://github.com/lovely-him/version`
**分支**：`main_him`
**端点**：`https://lovely-him.github.io/version/stable.json`

### 原理

HAOS 构建时和 Supervisor 运行时都会从 `version.home-assistant.io` 获取版本信息 JSON 和 AppArmor profile。通过 Fork 官方 `version` 仓库并启用 GitHub Pages，可以用 `lovely-him.github.io/version/` 替代官方端点。GitHub Pages 项目站点的 URL 格式为 `https://<用户名>.github.io/<仓库名>/`，仓库名 `version` 成为路径的一部分。

### 操作步骤

1. Fork `home-assistant/version` 到 `lovely-him/version`，克隆到本地，创建 `main_him` 分支
2. 修改 `stable.json`：
   - `homeassistant` 字段添加 `"orangepi3b": "2026.2.3"`
   - `hassos` 字段添加 `"orangepi3b": "17.1"`
   - `images.core` 改为 `ghcr.io/lovely-him/{machine}-homeassistant`
   - `images.supervisor` 改为 `ghcr.io/lovely-him/{arch}-hassio-supervisor`
   - 其余 5 个插件镜像保持 `ghcr.io/home-assistant/` 不变
3. 添加 `.nojekyll` 空文件（禁用 Jekyll，确保 JSON 文件正常服务）
4. 提交推送，GitHub Settings → Pages → 选择 `main_him` 分支

### 验证

```bash
curl -s https://lovely-him.github.io/version/stable.json | jq '.homeassistant.orangepi3b'
# 应返回 "2026.2.3"
```

### 后续维护

`stable.json` 中的版本号需要随 Core 和 Supervisor 更新同步修改。`apparmor_stable.txt` 和 `apparmor.txt` 沿用上游内容（通用，极少变化），必要时手动同步。

---

## Phase 0.2：Core 镜像 retag

**仓库**：`https://github.com/lovely-him/ha-core-mirror`
**分支**：`main_him`
**目标**：将 HA 官方的 aarch64 Core 镜像复制到自有 registry，改名为 `orangepi3b-homeassistant`。

### 原理

同架构的 Core 镜像功能完全相同（仅 label 不同），不需要从源码编译。用 `skopeo copy` 直接从 HA 官方 registry 复制到自己的 registry，相当于"改名转存"。

### 操作步骤

1. 在 GitHub 上创建空仓库 `ha-core-mirror`（不勾选 README，空仓库首次 push 的分支自动成为默认分支），克隆到本地，创建 `main_him` 分支

> **关于 ghcr.io 包可见性**：ghcr.io 上的容器包（package）可见性与 GitHub 仓库可见性是独立的。即使仓库是 Private，GitHub Actions 推送的包也可能默认为 Public。可在 `https://github.com/lovely-him?tab=packages` 查看和管理包的可见性。对于 HAOS 场景，包需要设为 Public Supervisor 才能无认证拉取镜像。

2. 创建 `.github/workflows/mirror.yml`，核心逻辑：
   - 手动触发（`workflow_dispatch`），输入要镜像的版本号
   - 用 `skopeo copy` 将 `ghcr.io/home-assistant/odroid-m1-homeassistant:{version}` 复制到 `ghcr.io/lovely-him/orangepi3b-homeassistant:{version}`
   - 可选同时复制 `landingpage` tag

3. 提交推送，在 Actions 页面手动运行 workflow

注意事项：
- `workflow_dispatch` 的 inputs 必须显式声明 `type` 字段（如 `type: string`），否则 GitHub 不会在 Actions 页面显示该 workflow
- workflow 使用 `secrets.GITHUB_TOKEN` 登录 ghcr.io，需要 `permissions: packages: write`
- 不需要额外配置 Personal Access Token，`GITHUB_TOKEN` 自动具备推送到同账户 ghcr.io 的权限

### 已镜像的镜像

| 镜像 | 用途 |
|------|------|
| `ghcr.io/lovely-him/orangepi3b-homeassistant:2026.2.3` | Core 正式版，运行时由 Supervisor 拉取 |
| `ghcr.io/lovely-him/orangepi3b-homeassistant:landingpage` | 构建时打包进 data 分区的占位镜像 |

### 后续维护

HA 发布新 Core 版本时（约每月一次），手动运行 workflow 填入新版本号即可。同时需要更新 `version` 仓库 `stable.json` 中 `homeassistant.orangepi3b` 的版本号。

---

## Phase 0.3：Supervisor 包装镜像

**仓库**：`https://github.com/lovely-him/hassio-supervisor-custom`
**分支**：`main_him`
**目标**：修改 Supervisor 的版本查询 URL，使其从自有端点获取更新信息。

### 原理

Supervisor 运行时会从 `version.home-assistant.io` 查询版本信息和镜像地址。通过一个 3 行 Dockerfile 包装官方镜像，用 `sed` 将 URL 替换为自有端点，无需 fork 整个 Supervisor 源码。构建时需要 QEMU 交叉编译，因为官方 Supervisor 镜像是 arm64 架构，而 GitHub Actions runner 是 x86_64。

### 操作步骤

1. 在 GitHub 上创建空仓库 `hassio-supervisor-custom`（不勾选 README），克隆到本地，创建 `main_him` 分支

2. 创建 `Dockerfile`：

```dockerfile
ARG SUPERVISOR_VERSION=2026.02.2
FROM ghcr.io/home-assistant/aarch64-hassio-supervisor:${SUPERVISOR_VERSION}
RUN sed -i 's|https://version.home-assistant.io/|https://lovely-him.github.io/version/|g' \
    /usr/src/supervisor/supervisor/const.py
```

- `ARG SUPERVISOR_VERSION` 允许构建时指定版本，方便后续升级
- `sed` 替换 Supervisor 源码中硬编码的版本查询 URL

3. 创建 `.github/workflows/build.yml`，核心逻辑：
   - 手动触发（`workflow_dispatch`），输入 Supervisor 版本号
   - 使用 Docker Buildx + QEMU 交叉编译 `linux/arm64` 平台镜像
   - 推送到 `ghcr.io/lovely-him/aarch64-hassio-supervisor`，同时打版本 tag 和 `latest` tag

4. 提交推送，在 Actions 页面手动运行 workflow

注意事项：
- `workflow_dispatch` 的 inputs 必须显式声明 `type` 字段（如 `type: string`），否则 workflow 不会出现在 Actions 页面
- `permissions` 块中指定任何一个权限后，其余权限全部变为 `none`。因此必须同时声明 `contents: read`（checkout 需要）和 `packages: write`（推送镜像需要），缺少 `contents: read` 会导致 workflow 无法通过验证而不显示在 Actions 页面
- QEMU 模拟 arm64 较慢（约 1-2 分钟），但无需自备 arm64 runner

### 已构建的镜像

| 镜像 | 用途 |
|------|------|
| `ghcr.io/lovely-him/aarch64-hassio-supervisor:2026.02.2` | 指定版本的改版 Supervisor |
| `ghcr.io/lovely-him/aarch64-hassio-supervisor:latest` | 最新版改版 Supervisor |

### 后续维护

HA 发布新 Supervisor 版本时（约每月一次），手动运行 workflow 填入新版本号即可。同时需要更新 `version` 仓库 `stable.json` 中 `supervisor` 的版本号。

---

## Phase 1：HAOS 代码修改（共 8 处）

所有路径相对于 `buildroot-external/`。

### 1.1 Machine name 改为 orangepi3b

文件：`board/rockchips/rk3566_orangepi3b/meta:11`
```
SUPERVISOR_MACHINE=odroid-m1  →  SUPERVISOR_MACHINE=orangepi3b
```

文件：`configs/rk3566_orangepi3b_defconfig:164`
```
BR2_PACKAGE_HASSIO_MACHINE="odroid-m1"  →  BR2_PACKAGE_HASSIO_MACHINE="orangepi3b"
```

### 1.2 构建时版本端点

文件：`package/hassio/hassio.mk:12`
```makefile
HASSIO_VERSION_URL = "https://version.home-assistant.io/"
→
HASSIO_VERSION_URL = "https://lovely-him.github.io/version/"
```

### 1.3 构建时 AppArmor 来源

文件：`package/hassio/create-data-partition.sh:12`
```bash
APPARMOR_URL="https://version.home-assistant.io/apparmor_${channel}.txt"
→
APPARMOR_URL="https://lovely-him.github.io/version/apparmor_${channel}.txt"
```

### 1.4 运行时 Supervisor 镜像来源

文件：`rootfs-overlay/usr/sbin/haos-supervisor:16`
```bash
SUPERVISOR_IMAGE="ghcr.io/home-assistant/${SUPERVISOR_ARCH}-hassio-supervisor"
→
SUPERVISOR_IMAGE="ghcr.io/lovely-him/${SUPERVISOR_ARCH}-hassio-supervisor"
```

文件：`rootfs-overlay/usr/sbin/haos-supervisor:51`
```bash
https://version.home-assistant.io/stable.json
→
https://lovely-him.github.io/version/stable.json
```

### 1.5 运行时 AppArmor 来源

文件：`rootfs-overlay/usr/libexec/haos-apparmor:4`
```bash
APPARMOR_URL="https://version.home-assistant.io/apparmor.txt"
→
APPARMOR_URL="https://lovely-him.github.io/version/apparmor.txt"
```

### 1.6 构建时 Supervisor 镜像 tag

文件：`package/hassio/dind-import-containers.sh:23`
```bash
docker tag "${supervisor}" "ghcr.io/home-assistant/${arch}-hassio-supervisor:latest"
→
docker tag "${supervisor}" "ghcr.io/lovely-him/${arch}-hassio-supervisor:latest"
```

---

## 不需要改动的部分

- `os-agent`、`tempio`：构建时从 Go 源码编译，不依赖 registry
- 5 个插件镜像：按 `{arch}` 区分，所有 aarch64 通用
- `NetworkManager.conf` 连通性检查 URL：功能无关
