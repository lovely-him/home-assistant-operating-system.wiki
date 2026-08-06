# HAOS 宿主机根级别 SSH 访问指南

## 核心区别

- Add-on（Terminal & SSH / Advanced SSH）→ 连接到 Docker 容器内，端口 22
- HAOS 调试 SSH → 连接到宿主机根系统（和串口终端一样的级别），端口 **22222**

## 启用方法

HAOS 内置了 `dropbear` SSH 服务，监听端口 22222，但需要提供 SSH 公钥才会激活。

### 方法一：通过 USB 驱动器（官方推荐）

1. 准备一个 USB 驱动器，创建一个分区并标记卷标为 `CONFIG`（大小写敏感，格式 FAT/ext4/NTFS 均可）
2. 在分区根目录创建文件 `authorized_keys`（无扩展名），写入 SSH 公钥（如 `id_ed25519.pub` 的内容）
3. 将 USB 插入 Orange Pi 3B，然后通过串口执行 `ha os import` 或直接重启设备
4. 重启后即可连接：

```bash
ssh root@<设备IP> -p 22222
```

### 方法二：通过 Advanced SSH Add-on 一键启用（无需 USB）

如果已经安装了 Advanced SSH & Web Terminal Add-on，可以在其终端中执行：

```bash
# 先确认启动分区设备名，Orange Pi 3B 用 eMMC/SD 卡通常是 /dev/mmcblk0p1 或 /dev/mmcblk1p1
# 通过串口先用 lsblk 确认一下

BOOT_PART=/dev/mmcblk0p1
cat /data/.ssh/authorized_keys | sudo docker exec -i homeassistant bash -c \
  "mkdir -p /mnt/temp && mount $BOOT_PART /mnt/temp && mkdir -p /mnt/temp/CONFIG && cat >| /mnt/temp/CONFIG/authorized_keys && umount /mnt/temp && rmdir /mnt/temp"
```

然后重启：

```bash
ha host reboot
```

重启后用 `ssh root@<IP> -p 22222` 连接。

### 方法三：通过串口直接启动（临时）

在串口终端里直接执行：

```bash
systemctl start dropbear
```

这会立即启动 SSH 服务在 22222 端口，但重启后失效。要持久化还是需要用上面的 `authorized_keys` 方式。

## 注意事项

- 端口是 **22222**，不是 22
- 只支持密钥认证，不支持密码
- 连接后在宿主机根系统，和串口终端完全一样的权限级别
- `authorized_keys` 文件必须用 POSIX 换行符（LF），不能用 Windows 的 CRLF

## 连接后常用命令

```bash
# 查看 supervisor 日志
journalctl -f -u hassos-supervisor.service
docker logs hassio_supervisor

# 查看 Home Assistant 日志
docker logs homeassistant

# 进入 Home Assistant 容器
docker exec -it homeassistant /bin/bash
```

## 参考链接

- [Debugging the Home Assistant Operating System (官方文档)](https://developers.home-assistant.io/docs/operating-system/debugging/)
- [Easy one-liner to enable SSH in HAOS core](https://community.home-assistant.io/t/easy-one-liner-to-enable-getting-an-ssh-shell-in-haos-core-itself-not-the-container/978867)
- [HOWTO: Access the HAOS host over SSH](https://community.home-assistant.io/t/howto-how-to-access-the-home-assistant-os-host-itself-over-ssh/263352)
