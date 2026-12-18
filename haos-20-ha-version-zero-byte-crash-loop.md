# HAOS 首次开机断电 → .HA_VERSION 0 字节 → Core 崩溃循环

> 日期：2026-12-18
> 板卡：KICKPI K11C（RK3566），HAOS 18.5（core 镜像）
> 定位：解释「全新烧录后只有 4357 正常、8123/80 打不开」的第二种原因——首启写配置时被断电打断，`.HA_VERSION` 被截成 0 字节，Core 之后每次启动即崩溃
> 本文边界：**不讲** Supervisor 自更新阻塞（见 `haos-19`）、**不讲** 容器镜像预热（见 `haos-15`）、**不讲** Core 容器缺失的一般诊断（见 `haos-11`）。

## 1. 现象与结论

全新烧录板卡、无网络开机后：

| 检查项 | 结果 |
|---|---|
| `http://<ip>:4357/`（Observer） | 正常 |
| `:80` / `:8123`（Core） | 无监听 |
| `docker ps` 中 `homeassistant` | `Up xx 秒` 不断归零（反复重启） |
| `docker logs homeassistant` | 尾部为版本号比较异常（见 §3.2） |

同一现象在 `haos-19` 里也出现过（Supervisor 自更新被网络卡住），但两者无关：本问题的 `journalctl | grep hassio_supervisor` **没有** `Update Supervisor` / `Downloading docker image` 等行，Supervisor 启动阶段正常。

**结论**：首次开机时 HA Core 正在 `/mnt/data/supervisor/homeassistant/` 下生成配置，此刻断电；`.HA_VERSION` 写入方式是「先截断再写」（见 §2.2），被打断后留下 **0 字节**。此后每次开机，`process_ha_config_upgrade` 读到空版本号直接抛异常 → Core exit 1 → 永远起不来。

## 2. 机理（HA Core 源码）

### 2.1 空 `.HA_VERSION` 为什么致命

`homeassistant/config.py` 的 `process_ha_config_upgrade`（dev 分支 line 313 附近）：

```python
try:
    with open(version_path, encoding="utf8") as inp:
        conf_version = previous_version = inp.readline().strip()
except FileNotFoundError:
    conf_version = "0.7.7"

if conf_version == __version__:
    return None

_LOGGER.info("Upgrading configuration directory from %s to %s", conf_version, __version__)

version_obj = AwesomeVersion(conf_version)

if version_obj < AwesomeVersion("0.92"):
    ...
```

- 文件为空 → `conf_version = ""` → `AwesomeVersion("")` = `unknown` → 与 `0.92` 比较抛 `AwesomeVersionCompareException: Can't compare <unknown > and <SimpleVer 0.92>` → 启动中断，退出码 1
- 正常情况（文件不存在）会走 `FileNotFoundError` 兜底 `0.7.7`，不会失败

### 2.2 0 字节是怎么来的

同函数末尾：

```python
with open(version_path, "w", encoding="utf8") as outp:
    outp.write(__version__)
```

`"w"` 模式先截断文件再写；在「截断」与「写完」之间断电 → 文件 0 字节。一次完整启动后该文件应为 9 字节（`2026.12.1`，见 §3.4 对照）。

### 2.3 其它 0 字节 `.storage/*` 为何无害

`.storage/core.uuid`、`hassio.auto_update`、`http.auth` 也同为 0 字节（见 §3.3）。HA 的 Store 加载时报 `Unrecoverable error decoding storage ... zero-length, empty document`，把文件改名为 `.corrupt.<时间戳>` 备份后继续启动，不致命；**只有 `.HA_VERSION` 会让启动直接失败**。

### 2.4 为什么 mtime 是 2025-06-25

无网络 → 无 NTP；系统时钟从 systemd clock-epoch 起算（本镜像为 `2025-06-25 17:17:43`），所有 boot 的 journal 起始时间都相同。因此断点写入的文件 mtime 显示 `2025-06-25 17:19`（= 开机约 90 秒处），并非真的 2025 年生成。

## 3. 现场证据（两块板一致）

### 3.1 时间线

- 两块板 `.HA_VERSION` 均为 0 字节、mtime 均为 `Jun 25 17:19`
- `journalctl --list-boots`（板 A）显示当日 17:17–17:31 共 4 次 boot，第一次 boot 的 LAST ENTRY 为 `17:19:17`（即开机约 1 分 34 秒即断电）——与 17:19 的 mtime 吻合
- Core 日志：`Ended unfinished session (id=1 from 2025-06-25 17:19:13.522223)` —— 会话 17:19:13 开始，4 秒后 boot 结束（断电）

### 3.2 Core 崩溃日志

```
  File "/usr/src/homeassistant/homeassistant/config.py", line 313, in process_ha_config_upgrade
    if version_obj < AwesomeVersion("0.92"):
awesomeversion.exceptions.AwesomeVersionCompareException: Can't compare <unknown > and <SimpleVer 0.92>
[17:31:24] INFO: Home Assistant Core finish process exit code 1
```

### 3.3 `.storage/` 里的其它 0 字节文件

```
-rw------- 1748  auth
-rw-------    0  core.uuid
-rw-r--r--    0  hassio.auto_update
-rw-------  549  http
-rw-r--r--    0  http.auth
```

### 3.4 排除镜像

烧录方式 `rkdeveloptool wl 0 <img>`（`scripts/haos-k11c.sh:376`）为整盘写入 → 板上 data 分区内容 = 镜像内容。提取 `release/haos_rk3566_k11c-18.5-core.img` 第 9 分区（起始扇区 1425408，10590208 扇区）用 `debugfs` 查看（命令见 §4.5）：

- `/` → `lost+found`、`docker`、`.docker-use-containerd-snapshotter`、`supervisor`
- `/supervisor` → `apparmor`、`updater.json`（内容 `{"channel": "stable"}`）
- `/supervisor/homeassistant` → **不存在**（`File not found`）

→ 镜像内没有 `.HA_VERSION` 和 `.storage/`，它们是首次开机时运行时生成的；**镜像本身不是原因**。

对照：正常工作的板子 `.HA_VERSION` 为 9 字节（`2026.12.1`）。

## 4. 诊断命令（板上）

### 4.1 看 `.HA_VERSION`

```sh
ls -la /mnt/data/supervisor/homeassistant/.HA_VERSION
od -c /mnt/data/supervisor/homeassistant/.HA_VERSION | head -3
```

`size 0` / `od` 只输出 `0000000` → 就是本问题。

### 4.2 看 Core 崩溃日志

```sh
docker logs --tail 30 homeassistant 2>&1 | tail -20
```

含 `AwesomeVersionCompareException: Can't compare <unknown > and <SimpleVer 0.92>` 与 `process exit code 1`（§3.2）。

### 4.3 看是否 crash-loop

```sh
docker ps -a --format '{{.Names}} {{.Status}}' | grep homeassistant
```

`Up` 秒数反复归零（每次启动十几秒就退出）。

### 4.4 看其它 0 字节文件

```sh
ls -la /mnt/data/supervisor/homeassistant/.storage/
```

0 字节文件不致命，仅作同一次断电的旁证（§2.3）。

### 4.5 复查镜像（§3.4 结论的复现）

```sh
dd if=release/haos_rk3566_k11c-18.5-core.img of=/tmp/data9.img bs=1M skip=696 count=5171
debugfs -R 'ls -l /supervisor' /tmp/data9.img
```

预期只有 `apparmor` 和 `updater.json`。

## 5. 修复与验证

1. 写入当前 Core 版本（版本号取自 `ha core info` 的 `version`）：
   ```sh
   echo 2026.12.1 > /mnt/data/supervisor/homeassistant/.HA_VERSION
   wc -c /mnt/data/supervisor/homeassistant/.HA_VERSION   # 10（含换行）
   ```
2. 重启 Core：`ha core restart` 可能返回 `Error: Supervisor is not ready to perform this operation`（Supervisor 尚在 setup 阶段），此时由 Supervisor / s6 自动重新拉起 Core，无需额外操作。
3. 验证：
   ```sh
   ss -ltn | grep -E ':(80|8123) '
   docker ps -a --format '{{.Names}} {{.Status}}' | grep homeassistant
   ```
   应出现 `0.0.0.0:80` / `0.0.0.0:8123` LISTEN，`homeassistant` 状态稳定为 `Up`。

两块板均已用上述步骤恢复（写入后约 50–60 秒内端口出现）。

**避免方式（事实）**：首次开机后、在 `ss -ltn` 出现 `:80` / `:8123` 之前断电，`.HA_VERSION` 的截断写入窗口被打断就会留下 0 字节。就绪前可用串口 `docker ps` / `docker logs hassio_supervisor` 观察进度。
