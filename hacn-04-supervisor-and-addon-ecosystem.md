# 04 - Supervisor 与插件生态

本章分析机器类型映射、插件源替换、HACS 自动安装及容器拉取相关的差异。

## 4.1 机器类型映射（SUPERVISOR_MACHINE）

HAOS-CN 的 3 个新板级使用了现有的 `SUPERVISOR_MACHINE` 映射，而非注册新的机器类型：

| HAOS-CN 板级 | BOARD_ID | SUPERVISOR_MACHINE | SUPERVISOR_ARCH | 映射策略 |
|-------------|----------|-------------------|-----------------|---------|
| Sonoff iHost | ihost | `tinker` | armv7 | 复用 ASUS Tinkerboard 的机器类型 |
| Panther X2 | panther-x2 | `green` | aarch64 | 复用 Home Assistant Green 的机器类型 |
| OrangePi CM4 | orangepi-cm4 | `qemuarm-64` | aarch64 | 复用 QEMU ARM64 的机器类型 |

### 映射策略分析

这种"借用"现有机器类型的做法意味着：
- Supervisor 会拉取对应机器类型的容器镜像（如 iHost 拉取 tinker 的镜像）
- 不需要在 Supervisor 端注册新的机器类型
- 可能导致硬件特定功能不匹配（如 GPIO 映射、硬件检测）
- 对于通用功能（Core、Add-ons）影响不大

> him fork 的 Orange Pi 3B 也采用了类似策略，可参考此模式。

## 4.2 插件源替换

**状态**：仓库不可见 ❌

HAOS-CN README 明确列出了插件源替换：

- ❌ 移除官方加载项源（home-assistant/addons）
- ❌ 移除官方社区源（hassio-addons/repository）
- ❌ 移除 Music Assistant 源
- ❌ 移除 ESP Home 源
- ✅ 添加国内优化源（gitee.com/desmond_GT/hassio-addons）

但此修改在 HAOS-CN 仓库中**完全不可见**。插件源配置通常在 Supervisor 的 `updater.json` 或启动配置中设置，推测由外部构建脚本在 `create-data-partition.sh` 阶段注入。

## 4.3 HACS 自动安装

**文件路径**：`buildroot-external/rootfs-overlay/usr/sbin/hassos-cli`（HAOS-CN 版本）

**状态**：仓库可见 ✅

HAOS-CN 的 `hassos-cli` 中包含 HACS 自动安装逻辑：

```sh
hacs() {
    echo "Installing HACS China..."
    local hacs_dir="/mnt/data/supervisor/homeassistant/custom_components/hacs/"
    local hacs_url="https://ota.hasscn.top/hacs.zip"
    mkdir -p "$hacs_dir"
    rm -rf "$hacs_dir"/*

    if curl --retry 5 --retry-connrefused -C - -L -o "${hacs_dir}hacs.zip" "$hacs_url"; then
        cd "$hacs_dir" && unzip -oq hacs.zip && rm -f hacs.zip
        docker restart homeassistant
        echo "HACS installed successfully!"
    else
        echo "[ERROR] Failed to download HACS package."
    fi
}

# 触发条件：网络可达 AND HACS 未安装
if curl -fs --max-time 3 https://version.hasscn.top/online.txt >/dev/null 2>&1 && \
   [ ! -f /mnt/data/supervisor/homeassistant/custom_components/hacs/base.py ]; then
    hacs >/dev/null 2>&1 &
fi
```

### 安装流程分析

1. **前置条件**：`version.hasscn.top/online.txt` 可达（连通性检测，详见第 02 章）
2. **安装条件**：`/mnt/data/supervisor/homeassistant/custom_components/hacs/base.py` 不存在
3. **安装方式**：从 `ota.hasscn.top/hacs.zip` 下载 HACS 中国版压缩包
4. **后处理**：解压后重启 homeassistant 容器
5. **执行方式**：后台异步执行（`&`），不阻塞 CLI 启动

### 安全性考量

- 从第三方服务器下载并直接解压到 custom_components 目录
- 没有校验文件完整性（无 checksum/签名验证）
- 自动重启 homeassistant 容器可能影响正在运行的自动化
- 每次登录 CLI 都会检测，但只在 HACS 未安装时触发

## 4.4 容器拉取与镜像加速

**状态**：部分仓库可见 ⚠️

容器拉取加速涉及两个层面：

### 构建时拉取（fetch-container-image.sh）

由 `hassio.mk` 中的 `HASSIO_VERSION_URL` 决定镜像源。him fork 已指向自定义版本服务器（详见第 03 章），此处不再重复。

### 运行时拉取（daemon.json）

Docker daemon 的 `registry-mirrors` 配置影响运行时的容器拉取速度。详见第 02 章的 Docker 镜像源分析。

### HAOS-CN 的额外加速

README 提到"镜像拉取服务迁移至国内腾讯BGP节点"，推测外部脚本可能：
- 修改 `version.json` 中的镜像仓库地址
- 或在 `daemon.json` 中添加特定的 registry mirror

## 4.5 本章小结

| Supervisor/插件组件 | 仓库可见性 | him fork 现状 | 可参考价值 |
|-------------------|-----------|--------------|-----------|
| 机器类型映射 | ✅ 可见 | 已有类似模式 | 中：可参考映射策略 |
| 插件源替换 | ❌ 不可见 | 使用官方源 | 无法参考（外部脚本） |
| HACS 自动安装 | ✅ 可见 | 无 | 低：依赖第三方服务器，安全性存疑 |
| 容器拉取加速 | 部分可见 | 已有自定义版本服务器 + Docker 镜像 | 低：已有方案 |
