# HAOS 新烧录板卡 8123 打不开：Supervisor 开机自更新阻塞 Core 启动

> 日期：2026-12-18
> 板卡：KICKPI K11C（RK3566），HAOS 18.5（core 镜像）
> 定位：解释「全新烧录开机后只有 4357 正常、8123/80 长时间打不开」的根因——Supervisor 开机自更新被网络拖住
> 本文边界：**不讲** Core 镜像预装与 landingpage 机制（见 `haos-02`）、**不讲** containerd 镜像预热（见 `haos-15`）、**不讲** Core 容器缺失的一般诊断（见 `haos-11`）。

## 1. 现象与结论

现场：2026-12-18，192.168.8.226，全新烧录 core 镜像、有线网。

| 检查项 | 结果 |
|---|---|
| `http://<ip>:4357/`（Observer） | 200：Supervisor Connected / Supported / Healthy |
| `http://<ip>:8123/`、`http://<ip>/`（80） | 连接失败 |
| 22222（SSH） | 关闭——全新烧录无 `authorized_keys`，dropbear 不启动（属正常） |

同批烧录的多块板卡表现一致。

**结论**：不是 Core 故障，也不需要任何干预。开机时 Supervisor 在启动 Core **之前**先做一次自更新（默认开启）；镜像内 Supervisor 2026.12.0 落后于 `version.home-assistant.io/stable.json` 的 2026.12.4，而本网络访问 ghcr 镜像层 CDN 的连接读超时（183 s）或缓慢成功（~9 分钟）——更新阶段没走完，Core 不会启动。`hassio_observer` 容器起来得早（不依赖更新），所以看到的是「4357 正常、8123 不通」。

## 2. Supervisor 自更新机制（上游源码）

> 依据 `home-assistant/supervisor` main 分支源码；板上 2026.12.4 的日志字符串与源码一一对应。

### 2.1 开机触发点（`supervisor/core.py`，CoreSys.setup）

```python
await self.sys_updater.reload()          # 拉 version.home-assistant.io/stable.json

if self.sys_supervisor.need_update and self.sys_updater.auto_update:
    ...
    if task := await self.sys_supervisor.update():
        await task
        return                           # 更新任务结束前不会继续启动 Core
```

- `need_update`（`supervisor/supervisor.py:105`）：`self.version < self.latest_version`
- 更新失败时抛 `SupervisorUpdateError`，被调用方 `suppress(HassioError)` 吞掉 → 继续往下启动 Core（"失败后立刻拉起 Core"成立，耗时全在"等失败"上）

### 2.2 update() 的三步（`supervisor/supervisor.py:217`）

1. `update_apparmor()`：GET `https://version.home-assistant.io/apparmor_stable.txt`，失败抛 `Abort update because of an issue with AppArmor: ...`
2. `instance.install(version, image)` → docker pull，日志 `Downloading docker image ghcr.io/home-assistant/aarch64-hassio-supervisor with tag ...`；`DockerError`（如 `failed to copy: read tcp ...:443: read: connection timed out`）→ 记 `update_failed` issue 并抛 `Update of Supervisor failed: ...`
3. 成功 → `sys_create_task(sys_core.stop())` → 以新版本重启 Supervisor 容器；再次进入 boot 流程时 `need_update=False`，直接启动 Core

### 2.3 运行期也会触发（`supervisor/updater.py:111`）

```python
if self.sys_core.state == CoreState.RUNNING and self.sys_supervisor.need_update:
    await self.sys_supervisor.auto_update_supervisor()
```

`supervisor_auto_update` 作业的 `conditions` 含 `JobCondition.AUTO_UPDATE`，`auto_update=false` 时被拒。

### 2.4 手动更新入口（与自动并存）

| 入口 | 说明 |
|---|---|
| API `POST /supervisor/update`（`supervisor/api/supervisor.py:255`） | 无可用更新时返回 `No supervisor update available - <version>`；有则调 `sys_supervisor.update()` 并等待结果 |
| CLI `ha supervisor update` | 同上 API |
| Web UI 更新面板（Settings → System → Updates 的 Supervisor 条目「更新」按钮） | 前端调同一 API |

即上游**同时**提供自动（默认开）与手动两种方式，并非"只能开机自动拉"。

### 2.5 两个开关

| 开关 | 默认 | 定义 / 存储 | 效果 |
|---|---|---|---|
| `auto_update` | `true`（`validate.py:203` `vol.Optional(ATTR_AUTO_UPDATE, default=True)`） | 存 `/mnt/data/supervisor/updater.json` 的 `"auto_update"`；改：`ha supervisor options --auto-update=false`（`api/supervisor.py:223`） | 见 §2.1 条件与 §2.3 作业条件；false 时开机不进更新分支、运行期自动更新也不触发，仍可在 UI 手动更新（§2.4） |
| `need_update` | — | `supervisor.py:105` 比较 `version < latest_version`；latest 来自 `stable.json` | 是否有更新可做 |

## 3. 现场时间线与三种网络形态（实测）

### 3.1 当日 boot 记录（`journalctl --list-boots`）

03:32–04:05 之间 5 次 boot（部分只存活 1–2 分钟）——每次重启都会让「取版本 → 自更新 → 启动 Core」从头再来：

| boot | 时间 (UTC) | 网络 | 结局 |
|---|---|---|---|
| -4 | 03:32:01 – 03:34:16 | 无网 | 2 分钟内被重启，未到 Core |
| -3 | ~03:34:20 – 03:40:57 | 无网 | §3.2 的 AppArmor abort 快路径 |
| -2 | ~03:41 – 03:43:50 | 无网 | `Start Home Assistant Core` 03:43:03，随后板子又被重启 |
| -1 | 03:47:38 – 04:04:50 | 半通 | pull 183 s 超时 → 03:51:24 启动 Core → 03:53–54 就绪（实测 200） |
| 0 | 04:05:32 – （当前） | 半通 | pull 成功（~9 min）→ 04:15:51 启动 Core → 正常 |

### 3.2 三个典型 boot 的日志（UTC）

**boot -3：完全无网（快速 abort）**

```
03:34:26.924 WARNING  Can't fetch Whoami data ... [DNS server returned general failure]
03:34:32.748 INFO     Fetching AppArmor profile https://version.home-assistant.io/apparmor_stable.txt
03:34:41.897 ERROR    Can't fetch AppArmor profile ... [DNS server returned general failure]
03:34:41.898 CRITICAL Abort update because of an issue with AppArmor: ...
03:34:42.151 INFO     Start Home Assistant Core
```

**boot -1：半通（AppArmor 通，docker pull 超时）**

```
03:48:17.309 INFO     Update Supervisor to version 2026.12.4
03:48:20.908 INFO     Downloading docker image ghcr.io/home-assistant/aarch64-hassio-supervisor with tag 2026.12.4.
03:51:23.740 ERROR    failed to copy: read tcp 192.168.8.226:47648->185.199.111.154:443: read: connection timed out
03:51:23.741 INFO     Create new issue update_failed - supervisor / 2026.12.4
03:51:23.742 CRITICAL Update of Supervisor failed: failed to copy: ...
03:51:23.926 INFO     Start Home Assistant Core
03:51:24.128 INFO     Starting homeassistant
```

**boot 0：半通但 pull 最终成功（~9 分钟）**

```
04:05:32        开机
04:15:37        新 supervisor 容器（2026.12.4）启动
04:15:41.612    [supervisor.docker.supervisor] Attaching to Supervisor ... version 2026.12.4
04:15:42.028    [supervisor.docker.manager] Cleanup images: ['...hassio-supervisor:2026.12.0']
04:15:51.140    [supervisor.core] Start Home Assistant Core
```

之后 `ha supervisor info`：`version 2026.12.4 == version_latest`，`update_available: false`。

### 3.3 网络形态 → 耗时对照

| 网络形态 | 更新流程走到哪 | Supervisor 启动 → `Start Home Assistant Core` |
|---|---|---|
| 完全无网络 | AppArmor fetch DNS 失败（~9–10 s）→ abort（§2.2 第 1 步） | ~16–25 秒（boot -3/-2） |
| 半通（version 域可达，ghcr blob CDN 不通） | docker pull 183 s 超时 → failed（§2.2 第 2 步） | ~3 分钟（boot -1） |
| 半通但 pull 成功 | docker pull ~9 分钟 → 新版本重启（§2.2 第 3 步） | ~10 分钟（boot 0） |
| 无更新（version == latest） | 不进更新分支（§2.1） | 不经过更新阶段 |

**为什么「等很久也不成功」**：当日 03:32–04:05 之间板子被重启 5 次（§3.1），每次重启重置整个流程；另有几次 boot 只活几十秒到 2 分钟，根本到不了 `Start Home Assistant Core`。

## 4. 诊断命令（板上执行）

> `journalctl -b` 能查到 Supervisor 容器被重建之前的日志（HAOS 的 docker 用 journald 日志驱动）。

### 4.1 容器状态

```sh
docker ps -a --format '{{.Names}} {{.Status}}'
```

没有 `homeassistant`（或 `Exited`）而 `hassio_observer` 在跑 → Core 未被拉起。

### 4.2 更新阶段走到哪（核心证据）

```sh
journalctl -b --no-pager | grep hassio_supervisor | grep -E 'Update Supervisor|Downloading docker image|failed to copy|Update of Supervisor failed|Abort update|Start Home Assistant Core|Still waiting' | tail -10
```

| 看到的行 | 含义 |
|---|---|
| `Update Supervisor to version X` → `Downloading docker image ...`，后面没新行 | 正卡在 docker pull（等超时） |
| `failed to copy: read tcp ...:443: read: connection timed out` + `Update of Supervisor failed` | pull 超时失败（本次 183 s） |
| `Abort update because of an issue with AppArmor: ... DNS server returned general failure` | 无网络快失败（~10 s） |
| `Start Home Assistant Core` / `Still waiting for Home Assistant Core to start...` | 更新阶段已结束，Core 正在启动（正常还需 1.5–2.5 分钟） |
| 没有 `Update Supervisor` 字样 | 无更新，未进更新流程 |

### 4.3 是否有更新可做

```sh
ha supervisor info --raw-json | tr ',' '\n' | grep -E 'version|update_available|auto_update'
```

`version` < `version_latest` 且 `update_available: true` → 开机会进自更新。

### 4.4 卡了多久

```sh
docker logs --tail 3 hassio_supervisor; date -u
```

最后一行是 `Downloading docker image...` 且时间距当前 >1 分钟 → 正在等 TCP 超时。

### 4.5 网络分段（区分「完全无网」与「半通」）

```sh
curl -sI -m 5 https://version.home-assistant.io/stable.json | head -1
curl -sI -m 5 https://ghcr.io/v2/ | head -1
curl -sI -m 5 https://pkg-containers.githubusercontent.com/ | head -1
```

前两个 200/401、第三个超时 → 半通（走向 §3.3 第 2/3 档）。

### 4.6 一句话速查

```sh
docker ps -a --format '{{.Names}} {{.Status}}' | grep -E 'homeassistant|supervisor'; docker logs --tail 3 hassio_supervisor
```

只缺 `homeassistant` + 最后一行是 `Downloading docker image` → 正在等 Supervisor 拉取/下载。

## 5. 两个开关的归属

| 内容 | 在哪 | 事实 |
|---|---|---|
| 判断逻辑与默认值 | **supervisor 仓库**（随 `ghcr.io/home-assistant/aarch64-hassio-supervisor` 镜像分发） | 见 §2；本 OS 仓库不包含这些代码 |
| 镜像内 supervisor 版本 | **本仓库** `buildroot-external/package/hassio/hassio.mk` | `HASSIO_VERSION_URL=https://version.home-assistant.io/`、`HASSIO_VERSION_CHANNEL=stable`；`HASSIO_CONFIGURE_CMDS` 构建时 `curl stable.json \| jq ... > version.json`；`HASSIO_BUILD_CMDS` 对 `HASSIO_CONTAINER_IMAGES_ARCH = supervisor dns audio cli multicast observer core` 逐个执行 `fetch-container-image.sh`。镜像内 tag = **构建当时** `stable.json` 的 `supervisor` 字段（本 18.5 core 镜像为 2026.12.0） |
| `updater.json` 种子 | **本仓库** `buildroot-external/package/hassio/create-data-partition.sh` | 构建 data.ext4 时执行 `jq -n --arg channel "${channel}" '{"channel": $channel}' > ${data_dir}/supervisor/updater.json`——只写 `channel`，无 `auto_update` → 加载时按 schema 补默认 `true`（§2.5） |
| 运行期实际文件 | 板子 `/mnt/data/supervisor/updater.json` | 开机后内容含 `"channel":"stable","auto_update":true,"supervisor":"2026.12.4","homeassistant":"2026.12.2",...` |
| HA Core 仓库 | — | 与这两个开关无关 |

## 6. 附：8123 → :80 重定向

即便 Core 已就绪，访问 `:8123` 也会被重定向：板上 `/mnt/data/supervisor/homeassistant/.storage/http` 的 `server_port` 为 `80`（文件 mtime 2025-06-25）。

```text
curl -I http://192.168.8.226:8123/  → 307 Temporary Redirect
                                      Location: http://192.168.8.226/
curl -sL http://192.168.8.226/      → 200，<title>Home Assistant</title>（onboarding.html）
ss -ltnp：python3 同时监听 :80 与 :8123
```

因此「打不开 8123」有两层独立原因：Core 未启动（§1–§3）与真实入口是不带端口的 `http://<ip>/`（本节）。
