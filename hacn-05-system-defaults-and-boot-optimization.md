# 05 - 系统默认值与启动优化

本章对比 `hassos-cli` 的完整差异、时区设置、rootfs-overlay 差异及构建脚本。

## 5.1 hassos-cli 完整对比

**文件路径**：`buildroot-external/rootfs-overlay/usr/sbin/hassos-cli`

这是两个仓库中差异最大的单个文件。

### operating-system（him fork）版本 — 67 行

```sh
#!/bin/sh
# 功能：等待 hassio_cli 容器就绪，然后 exec 进入 CLI

run_shell() { exec /bin/ash -l; }
interrupt() { echo " cancelled"; systemctl reset-failed "ha-cli@*"; run_shell; }
emergency_shell() {
    # 打印详细的故障排查指引（docker ps、journalctl 等）
    run_shell
}

trap interrupt INT

printf "Waiting for the Home Assistant CLI to be ready..."

# 等待循环：180 秒超时，带动画效果
i=0
while [ ! "$(docker ps -q -f name=hassio_cli)" ]; do
    sleep 1
    # 每 4 秒清除一次点号动画
    i=$((i+1))
    if [ $i = 180 ]; then
        emergency_shell
    fi
done

docker container exec -ti hassio_cli /usr/bin/cli.sh

case $? in
  10)  run_shell ;;           # login 命令
  130) # Ctrl+C (SIGINT)
       printf "\nHome Assistant CLI has been interrupted.\n"
       systemctl reset-failed "ha-cli@*" ;;
  143) # SIGTERM（正常关机）
       printf "\nHome Assistant CLI has been terminated.\n"
       sleep 30 ;;
  *)   printf "\nHA CLI failed with error code: %s\n" "$?" ;;
esac
```

### HAOS-CN 版本 — 62 行

```sh
#!/bin/sh
# 功能：等待 CLI + HACS 后台安装 + 赞助信息

echo -e "OTA service kindly sponsored by Coolkit: \033[32mhttps://www.coolkit.cn/\033[0m"
echo -e "Official Website: \033[32mhttps://www.hasscn.top\033[0m"
echo -e "Home Assistant CLI not ready yet! Waiting..."

# 等待循环：600 秒超时，无动画
i=0
while [ ! "$(docker ps -q -f name=hassio_cli)" ]; do
    sleep 1
    i=$((i+1))
    if [ $i = 600 ]; then
        echo "[WARN] Home Assistant CLI not starting! Jump into emergency console..."
        exec /bin/ash -l
    fi
done

# HACS 自动安装（详见第 04 章）
hacs() { ... }
if curl -fs --max-time 3 https://version.hasscn.top/online.txt >/dev/null 2>&1 && \
   [ ! -f /mnt/data/supervisor/homeassistant/custom_components/hacs/base.py ]; then
    hacs >/dev/null 2>&1 &
fi

docker container exec -ti hassio_cli /usr/bin/cli.sh

case $? in
  10)  exec /bin/ash -l ;;
  143) echo ""; echo "Home Assistant CLI has been terminated."; sleep 30 ;;
  *)   echo "HA CLI failed with error code: $?" ;;
esac
```

### 逐项差异

| 特性 | him fork | HAOS-CN |
|------|----------|---------|
| 等待超时 | 180 秒 | 600 秒 |
| 等待动画 | 有（点号 + 清除） | 无 |
| 紧急 shell | 详细故障排查指引 | 简单警告 |
| SIGINT 处理 | `trap interrupt INT` + `systemctl reset-failed` | 无 |
| 退出码 130 处理 | 有（Ctrl+C） | 无 |
| 赞助信息 | 无 | 有（Coolkit + hasscn.top） |
| HACS 安装 | 无 | 有（后台异步） |
| 连通性检测 | 无 | 有（version.hasscn.top） |

### 评估

him fork 的版本在信号处理和用户体验方面更完善（动画、详细错误指引、SIGINT 处理）。HAOS-CN 版本的主要增量是 HACS 安装功能，但牺牲了信号处理的健壮性。

## 5.2 时区设置

**状态**：仓库不可见 ❌

### operating-system 的时区处理

在 `scripts/rootfs-layer.sh` 中：

```bash
function setup_localtime() {
    ln -fs /mnt/overlay/etc/localtime "${TARGET_DIR}/etc/localtime"
}
```

时区通过 overlay 分区持久化，用户可在运行时通过 Supervisor 修改。默认时区由 Buildroot 配置决定（通常为 UTC）。

### HAOS-CN 仓库

HAOS-CN 的 3 个 defconfig 中均**没有**设置 `BR2_TARGET_LOCALTIME` 或类似选项。README 提到"默认时区设置为 Asia/Shanghai"，此修改由外部构建脚本实现。

## 5.3 rootfs-overlay 差异

### operating-system rootfs-overlay（90+ 文件）

完整的系统覆盖层，包含：
- systemd 服务单元（docker-prepare、hassos-apparmor、hassos-data 等 30+ 个）
- 系统配置（NetworkManager、timesyncd、resolved、journald、logind 等）
- 挂载单元（mnt-boot、mnt-data、mnt-overlay、var-lib-docker 等）
- 辅助脚本（hassos-cli、hassos-config、hassos-supervisor、docker-prepare 等）
- sysctl 配置（网络、交换、打印等）
- udev 规则

### HAOS-CN rootfs-overlay（仅 2 个文件）

```
etc/docker/daemon.json      → Docker 镜像源配置
usr/sbin/hassos-cli          → CLI + HACS 安装脚本
```

HAOS-CN 的 rootfs-overlay 是纯增量叠加，不替换上游的任何其他文件。所有其他系统配置文件的修改（如 NTP、时区、连通性检测等）由外部构建脚本在构建时注入。

## 5.4 构建脚本（post-build.sh）

**文件路径**：`buildroot-external/scripts/post-build.sh`

### operating-system 版本

```bash
#!/bin/bash
set -e

. "${BR2_EXTERNAL_HASSOS_PATH}/meta"
. "${BOARD_DIR}/meta"

. "${SCRIPT_DIR}/rootfs-layer.sh"
. "${SCRIPT_DIR}/name.sh"
. "${SCRIPT_DIR}/rauc.sh"

fix_rootfs
install_tini_docker
setup_localtime
setup_vconsole

# 写入 os-release（含 SUPERVISOR_MACHINE、SUPERVISOR_ARCH）
# 写入 machine-info（含 CHASSIS、DEPLOYMENT）

# RAUC 配置
prepare_rauc_signing
write_rauc_config
install_rauc_certs
install_bootloader_config

# 修复 overlay presets
"${HOST_DIR}/bin/systemctl" --root="${TARGET_DIR}" preset-all
```

### HAOS-CN 仓库

HAOS-CN 仓库中**没有** `scripts/` 目录。使用上游的 `post-build.sh`。

但 HAOS-CN 的 ihost defconfig 中有一个特殊配置：

```
BR2_ROOTFS_POST_BUILD_SCRIPT="$(BR2_EXTERNAL_HASSOS_PATH)/scripts/post-build.sh $(BR2_EXTERNAL_HASSOS_PATH)/scripts/post-build.sh"
BR2_ROOTFS_OVERLAY="$(BR2_EXTERNAL_HASSOS_PATH)/rootfs-overlay $(BR2_EXTERNAL_HASSOS_PATH)/rootfs-overlay"
```

注意 `post-build.sh` 和 `rootfs-overlay` 被重复指定了两次，这看起来像是一个配置错误（可能是从其他板级复制时遗留的）。

## 5.5 本章小结

| 系统默认值组件 | 仓库可见性 | him fork 现状 | 可参考价值 |
|--------------|-----------|--------------|-----------|
| hassos-cli 等待逻辑 | ✅ 可见 | 更完善（信号处理、动画） | 低：him fork 版本更优 |
| hassos-cli HACS 安装 | ✅ 可见 | 无 | 低：依赖第三方服务器（详见第 04 章） |
| 时区设置 | ❌ 不可见 | UTC（用户可运行时修改） | 无法参考（外部脚本） |
| rootfs-overlay | ✅ 可见 | 完整（90+ 文件） | 低：HAOS-CN 仅 2 个文件 |
| post-build.sh | — | 使用上游脚本 | 无差异 |
