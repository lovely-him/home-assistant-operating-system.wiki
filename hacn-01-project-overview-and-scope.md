# 01 - 项目概述与对比范围

## 1.1 两个仓库的定位

| 维度 | operating-system (him fork) | HAOS-CN |
|------|---------------------------|---------|
| 基础 | 基于官方 home-assistant/operating-system | 基于官方 home-assistant/operating-system |
| 定位 | 个人维护 fork，已有自定义版本服务器等修改 | 中国社区 fork，"极速版"，面向中国用户网络优化 |
| 维护方式 | 手动维护 | 每月27日 GitHub Actions 自动构建 |
| 构建脚本 | 仓库内可见 | 大量修改由外部私有脚本 `desmond-dong/haos-cn-scripts` 实现，仓库中不可见 |

## 1.2 关键发现：仓库可见 vs 外部脚本

HAOS-CN 的 README 宣传了大量优化功能，但经过仓库文件逐一对比，**绝大多数修改并不在仓库代码中**：

### 仓库中可见的定制（3 类）

1. **`daemon.json`** — Docker 镜像源列表（12 个中国镜像）
2. **`hassos-cli`** — 替换为含 HACS 自动安装 + 连通性检测 + 赞助信息的版本
3. **3 个板级支持** — Sonoff iHost、Panther X2、OrangePi CM4（含 defconfig、补丁、固件包）

### 仓库中不可见、由外部构建脚本实现的修改

根据 README 描述，以下功能在仓库代码中**找不到对应实现**：

- NTP 时间同步服务器迁移至国内节点
- 默认时区设置为 `Asia/Shanghai`
- 版本检测服务迁移至国内节点
- OTA 升级服务迁移至国内节点
- 系统网络检查迁移至国内节点
- 后台自动错误报告服务迁移至国内节点
- 移除官方加载项源，替换为国内优化源
- 终端页面添加服务器赞助信息声明

> 这些修改很可能在 GitHub Actions 构建流程中通过 `desmond-dong/haos-cn-scripts` 注入。README 中也明确提到"隐藏构建过程包含服务器的相关信息，防止恶意引用"。

## 1.3 仓库结构对比

### operating-system `buildroot-external/` 目录

```
board/          → arm-uefi, hardkernel, khadas, nabucasa, orangepi, pc, raspberrypi
bootloader/     → 引导加载器配置
configs/        → 官方板级 defconfig（通过 Glob 搜索在 output/ 中）
genimage/       → 磁盘镜像生成配置
kernel/v6.12.y/ → 内核版本配置片段
ota/            → RAUC OTA 配置模板
package/        → 20+ 自定义包（hassio, os-agent, gasket, hailo 等）
patches/        → grub2, libglib2, linux, rauc, systemd, uboot, uboot-tools
rootfs-overlay/ → 系统覆盖文件（90+ 文件）
scripts/        → 构建脚本（post-build.sh, post-image.sh 等）
```

### HAOS-CN `buildroot-external/` 目录

```
board/          → orangepi/orangepi-cm4, panther/x2, sonoff/ihost（仅 3 个新板级）
configs/        → ihost_defconfig, orangepi_cm4_defconfig, panther_x2_defconfig
kernel/         → hassos.config, docker.config, device-support.config（3 个片段）
package/        → ap6236_firmware, ap6256_firmware, matter（仅 3 个新包）
rootfs-overlay/ → etc/docker/daemon.json, usr/sbin/hassos-cli（仅 2 个文件）
```

> HAOS-CN 没有 `bootloader/`、`genimage/`、`ota/`、`patches/`、`scripts/` 目录。这些由上游官方仓库提供，HAOS-CN 仅叠加增量内容。

## 1.4 对比方法论

本系列文档的对比原则：

1. **以实际文件为准**：只分析仓库中可见的代码差异，不猜测外部脚本行为
2. **标注可见性**：每项差异明确标注"仓库可见"或"外部脚本实现（仓库不可见）"
3. **去重边界**：每个主题只在一个章节详细分析，其他章节仅引用
4. **以 him fork 为基准**：对比时以 `operating-system` 当前状态为基准，评估 HAOS-CN 的增量价值

## 1.5 him fork 已有的定制

在对比前需注意，`operating-system` (him fork) 已经包含以下自定义修改：

- `hassio.mk` 中 `HASSIO_VERSION_URL` 已改为 `https://lovely-him.github.io/version/`
- `create-data-partition.sh` 中 `APPARMOR_URL` 已改为 `https://lovely-him.github.io/version/apparmor_${channel}.txt`
- `daemon.json` 已包含 6 个中国 Docker 镜像源
- 新增 Orange Pi 3B 板级支持（`feat(orangepi3b)` 提交）
