# RAUC 在线升级操作手册

> 日期：2026-03-28
> 适用：HAOS 全板（Rock 3C、DK602、Orange Pi 3B、X88Pro13 等）
> RAUC 版本：1.13（`buildroot/package/rauc/rauc.mk`）

## 1. 概述

RAUC 使用 A/B 双槽位机制进行 OTA 升级。升级写入非活跃槽位，重启后切换到新槽位。如果新系统启动失败，自动回滚到旧槽位。

**升级方式对比**：

| 方式 | 传输速度 | 前提条件 | 适用场景 |
|------|----------|----------|----------|
| HTTP 服务器 | 快（< 1 分钟） | 设备有网络连接 | 推荐，日常开发 |
| SD 卡 | 慢（35-60 秒） | SD 卡插槽可用 | 备选，无网络时 |

## 2. 前提条件

### 2.1 构建产物

构建完成后在 `output/images/` 下生成：

| 文件 | 用途 |
|------|------|
| `haos_<board>-<ver>.img.xz` | 全量刷机镜像 |
| `haos_<board>-<ver>.raucb` | OTA 升级包（约187MB，含 boot、kernel、rootfs、spl） |

### 2.2 签名验证

`.raucb` 包经 `/build/key.pem` 签名，设备端使用 `/etc/rauc/keyring.pem` 验证。开发构建使用 `buildroot-external/ota/dev-ca.pem` 签名，设备 keyring 包含 dev-ca，验证自动通过。

**签名验证依赖系统时间**。如果设备时间早于证书签发时间，验证失败并报错 `certificate is not yet valid`。

### 2.3 串口连接

设备串口通过 USB-UART 连接到开发机（`/dev/ttyUSB0`，1500000 波特率）。HAOS 的 Dropbear SSH 默认未启动，OTA 操作全程通过串口执行。

### 2.4 设备时间检查

升级前检查设备时间：

```bash
# 串口执行
date
```

如果时间不正确，手动同步：

```bash
# 设置为当前时间（UTC）
date -s '2026-03-28 09:14:00'
```

## 3. 方式 A：HTTP 服务器升级（推荐）

### 3.1 网络配置

设备与开发机在同一子网。HAOS 有线网口名为 `end0`（非 `eth0`）。

```bash
# 串口执行，获取设备 IP
ip -4 addr show end0 | grep inet
```

### 3.2 启动 HTTP 服务

```bash
# 开发机执行
cd output/images
python3 -m http.server 8080 --bind <开发机IP>
```

### 3.3 下载并安装

通过串口执行。分两步：先 `curl` 下载，再 `rauc install`。

**不能直接 `rauc install http://...`**：RAUC 1.13 网络模式下载大文件会报 `Maximum file size exceeded`。

```bash
# 下载到 data 分区（约 50GB 可用）
curl -o /mnt/data/haos_<board>-<ver>.raucb http://<开发机IP>:8080/haos_<board>-<ver>.raucb

# 安装（约 30 秒）
rauc install /mnt/data/haos_<board>-<ver>.raucb

# 清理并重启
rm /mnt/data/haos_<board>-<ver>.raucb
reboot
```

`rauc install` 输出进度信息：

```
0% Installing
10% Determining slot states done.
20% Verifying signature done.
40% Updating slots
55% Copying image to boot.0 done.
70% Copying image to kernel.1 done.
84% Copying image to rootfs.1 done.
99% Copying image to spl.0 done.
100% Installing done.
Installing `/mnt/data/haos_<board>-<ver>.raucb` succeeded
```

## 4. 方式 B：SD 卡升级（备选）

### 4.1 SD 卡要求

- 文件系统：FAT32 或 exFAT
- 最小容量：200MB+
- 速度等级：Class 10 或 UHS-I（推荐）

### 4.2 SD 卡功能检查

插入 SD 卡前，检查设备 SD 卡控制器：

```bash
# 串口执行
ls -l /sys/class/mmc_host/
```

应显示 `mmc0`（eMMC）、`mmc1`（SD 卡插槽）、`mmc2`（SDIO WiFi）。

### 4.3 准备 SD 卡

在开发机上将升级包复制到 SD 卡：

```bash
# 开发机执行
cp output/images/haos_<board>-<ver>.raucb /media/<sd-card>/
```

### 4.4 插入并挂载

插入 SD 卡到设备，通过串口检查识别状态：

```bash
# 串口执行
dmesg | tail -10
ls -l /dev/mmcblk*
```

应显示 `/dev/mmcblk1` 和 `/dev/mmcblk1p1`。

挂载 SD 卡：

```bash
# 挂载到已存在的可写目录
mount /dev/mmcblk1p1 /mnt/data/supervisor/media

# 验证文件
ls -lh /mnt/data/supervisor/media/
```

### 4.5 执行升级

```bash
# 安装（35-60 秒，可能出现 SD 卡超时警告，正常现象）
rauc install /mnt/data/supervisor/media/haos_<board>-<ver>.raucb

# 卸载并重启
umount /mnt/data/supervisor/media
reboot
```

升级过程中可能出现 `mmc_host mmc1: Timeout` 警告，这是 SD 卡速度较慢导致的，不影响升级结果。

## 5. 重启与验证

### 5.1 重启过程

设备重启需要 3-4 分钟。HAOS 启动时会等待网络相关服务（时间同步、DNS 解析）超时，这是正常现象。

### 5.2 启动状态检查

通过串口代理技能定期发送回车，检查启动状态：

```bash
# 每 30 秒发送一次回车，观察返回内容
# 如果返回启动日志（systemd 服务信息），说明仍在启动
# 如果返回登录提示符（homeassistant login:）或命令行提示符（#），说明启动完成
```

启动日志示例（仍在启动）：

```
[*] A start job is running for Wait Until Kernel Time Synchronized (3min 10s / 3min 12s)
```

启动完成示例：

```
homeassistant login:
```

或已登录：

```
#
```

### 5.3 验证升级结果

登录后执行：

```bash
# 检查系统版本
uname -a
cat /etc/os-release

# 检查 RAUC 状态
rauc status | head -20
```

确认以下内容：

1. 内核版本与构建时间匹配
2. `Booted from` 已切换到另一槽位（如之前 A 现在 B）
3. `Activated` 指向新槽位

### 5.4 RAUC 状态解读

```
=== System Info ===
Compatible:  haos-rk3566_dk602
Booted from: kernel.1 (B)        ← 当前启动的槽位

=== Bootloader ===
Activated: kernel.1 (B)          ← 下次启动的槽位

=== Slot States ===
o [kernel.0] (/dev/disk/by-partlabel/hassos-kernel0, raw, inactive)
    bootname: A
    boot status: good
  [rootfs.0] (/dev/disk/by-partlabel/hassos-system0, raw, inactive)

x [kernel.1] (/dev/disk/by-partlabel/hassos-kernel1, raw, booted)
    bootname: B
    boot status: good
  [rootfs.1] (/dev/disk/by-partlabel/hassos-system1, raw, active)
```

标记说明：

| 标记 | 含义 |
|------|------|
| `x` | 已激活（Activated），下次启动使用此槽位 |
| `o` | 当前启动（Booted） |
| 无标记 | 非活跃 |

### 5.5 A/B 槽位机制

| 槽位 | 分区标签 | 内容 |
|------|----------|------|
| boot.0 | `hassos-boot` | 共享 boot 分区（boot.scr、DTB、haos-config.txt） |
| spl.0 | `hassos-boot` | SPL 区域（U-Boot rockchip.bin） |
| kernel.0 (A) | `hassos-kernel0` | 内核镜像 |
| rootfs.0 (A) | `hassos-system0` | 根文件系统（erofs） |
| kernel.1 (B) | `hassos-kernel1` | 内核镜像 |
| rootfs.1 (B) | `hassos-system1` | 根文件系统（erofs） |

`rauc install` 写入当前非启动的槽位（如当前从 A 启动，则写入 B）。boot 和 spl 为共享槽位，每次都更新。

## 6. 故障排查

### 6.1 通用问题

| 现象 | 解决 |
|------|------|
| `certificate is not yet valid` | 设备时间早于证书签发时间，执行 `date -s '2026-03-28 09:14:00'` 同步时间 |
| `rauc install` 报签名验证失败 | 确认构建时使用的证书：开发构建用 dev-ca，生产构建用 rel-ca |
| 升级后无法启动 | RAUC 自动回滚到旧槽位，检查 `rauc status` 确认当前槽位 |

### 6.2 HTTP 方式问题

| 现象 | 解决 |
|------|------|
| `Maximum file size exceeded` | 不能直接 `rauc install http://...`，先 `curl` 下载到 `/mnt/data/`，再本地 `rauc install` |
| SSH `Connection refused` | Dropbear 要求 `/root/.ssh/authorized_keys` 存在才启动，使用串口操作 |
| `ip addr show eth0` 无结果 | HAOS 有线网口名为 `end0`，使用 `ip addr show end0` |

### 6.3 SD 卡方式问题

| 现象 | 解决 |
|------|------|
| 设备未识别 SD 卡 | 检查 `dmesg \| tail -20`，确认 `mmc1: new ... card` 日志 |
| 挂载失败 | 确认 SD 卡格式为 FAT32 或 exFAT，尝试 `mount /dev/mmcblk1 /mnt/data/supervisor/media`（无分区表） |
| `mmc_host mmc1: Timeout` 警告 | SD 卡速度较慢导致，不影响升级结果 |
| `Read-only file system` | HAOS 根分区只读，挂载到 `/mnt/data/supervisor/media` 等可写目录 |

### 6.4 启动问题

| 现象 | 解决 |
|------|------|
| 重启后长时间无响应 | 等待网络服务超时（3-4 分钟），定期发送回车检查状态 |
| 启动卡在 `A start job is running` | 正常现象，等待服务超时后会继续启动 |
| 无法登录 | 确认串口波特率 1500000，尝试发送多个回车唤醒终端 |

---

**版本**: 2.0 | **更新**: 2026-03-28 | **变更**: 添加 SD 卡升级方式、时间同步检查、重启状态检查方法
