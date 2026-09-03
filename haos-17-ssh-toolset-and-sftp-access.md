# HAOS 根系统 SSH 工具集扩展与跨平台文件访问

> 日期：2026-09-03
> 板卡：KICKPI K11C（RK3566），HAOS 自编译（rkr1 模式，kernel 6.1.141）
> 定位：`haos-10-host-ssh-access-guide` 的**深化续篇**——在其"最小 dropbear 登录"之上，补全 SSH 工具集（openssh）并打通 SFTP / 跨平台文件访问。
> 适用范围：openssh 集成方法与工具链结论对**任何 HAOS 板通用**；defconfig 文件名与板卡实测为 K11C。

## 1. 背景与决策

### 1.1 起点

HAOS 官方已内置 dropbear SSH（端口 22222，仅公钥，`authorized_keys` 驱动），启用与登录方法见 `haos-10-host-ssh-access-guide`，此处不重复。本笔记解决的是 dropbear 体系暴露出的**能力缺口**。

### 1.2 真实缺口盘点

| 缺口 | 影响 | 严重度 |
|---|---|---|
| **SFTP 子系统缺失**（`/usr/libexec/sftp-server`） | Remote FS / SSHFS / `sftp` 客户端连入全部失败 | 主因（本次要解决的） |
| openssh 工具族缺失（`ssh-keygen` 全功能、`ssh-copy-id`、`ssh-keyscan`、sftp 客户端） | 日常偶用 | "一步到位"附带 |
| `sshd`(22) 标准服务 | 习惯/兼容 | 仅保留二进制，不启用 |

> 澄清：VS Code **Remote-SSH** 完整可用 ≠ openssh 能解决。Remote-SSH 卡在的是 VS Code server 的运行时依赖（`node`/`ldd`/`getconf`/`gzip`/`wget`），openssh 不提供，属另一件事。

### 1.3 关键事实（决策依据，均实测/源码确认）

1. **dropbear 2026.91 无内置 sftp-server**：源码内无任何 sftp 源文件 / Makefile 目标 / configure 选项。其 SFTP 子系统通过 exec 外部程序实现，路径编译期固定为 `/usr/libexec/sftp-server`（板卡报错 `sh: /usr/libexec/sftp-server: not found` 为证）。
2. **buildroot openssh.mk**：`sftp-server` 二进制只在 `BR2_PACKAGE_OPENSSH_SERVER=y` 时安装，目标路径正是 `/usr/libexec/sftp-server`（与 dropbear 期望一致）。
3. **HAOS 原本未选 openssh**（`BR2_PACKAGE_OPENSSH is not set`）：`/usr/bin/ssh`、`/usr/bin/scp` 都是 dropbear 的 symlink。

### 1.4 三方案对比与决策

| 方案 | 代价 | 缺点 |
|---|---|---|
| A. 自建包只编 `sftp-server`（~200KB） | 镜像最小 | **自维护**新包；openssh 版本/CVE 要自己跟进 |
| B. 依赖 buildroot openssh 包后拷贝其产物 | 实施快 | 触发 openssh 完整 install，带进 `/etc/ssh/{moduli 541KB, sshd_config, ssh_config}` + pam 杂质，不够干净 |
| C. **直接启用 openssh 包（Client+Server+KeyUtils）** | ~5–8MB | 无（走 buildroot 官方包，CVE 自动跟随） |

**决策：选 C**——用户接受 ~5–8MB 容量，换取"一步到位、零自维护、标准 buildroot 包"。

## 2. 构建改动与副作用（方法，任何板可套用）

### 2.1 defconfig 改动

在 `buildroot-external/configs/<board>_defconfig` 的 dropbear 行后追加（例：`rk3566_k11c_defconfig`）：

```
BR2_PACKAGE_OPENSSH=y
BR2_PACKAGE_OPENSSH_CLIENT=y
BR2_PACKAGE_OPENSSH_SERVER=y
BR2_PACKAGE_OPENSSH_KEY_UTILS=y
```

依赖自动带入（均已选中）：`openssl`、`zlib`、`linux-pam`、`libxcrypt`、`audit`。`OPENSSH_SANDBOX` 默认 y（seccomp），无需写。

### 2.2 ⚠️ 关键坑：必须 `<pkg>-dirclean`

包若**已构建过**，只改 defconfig 再全量构建，buildroot **不会重装新子组件**（`sshd`/`sftp-server` 由 POST_INSTALL hook 安装，install 已完成则不重跑）。必须强制 openssh 按新选项完整重编重装。

```bash
# 在工程根（HAOS 用 docker：./scripts/enter.sh 前缀）
make O=output/<board> <board>-config    # 刷新 .config（顶层 Makefile 的 %-config 目标）
make O=output/<board> openssh-dirclean  # ← 关键：删 build 目录，强制重编重装
make O=output/<board> <board>           # 全量打包
```

> 直接 `make <board>` 会先刷新 config 再全量，但**不会**替你 dirclean openssh——顺序必须如上。

### 2.3 副作用清单与处理

| 副作用 | 结论 |
|---|---|
| `/usr/bin/ssh`、`scp` symlink 被 openssh 真二进制覆盖 | 预期内；dropbear 客户端仍可用 `dbclient`；新 openssh `scp` 默认走 SFTP 协议 → 正好复用新装的 `sftp-server`，自洽 |
| `sshd.service` 装入但**不 enable**（无 `.wants` symlink） | 22 端口不监听、无冲突 |
| `systemctl is-enabled sshd` 显示 `enabled` | **元数据假象**（无 symlink/preset 匹配时 systemd 的评估结果；`dropbear` 同样显示 enabled）。以"无监听 22、进程未运行"为准 |
| `/etc/pam.d/sshd` 最终为 dropbear 版（dropbear 后装覆盖 openssh 版） | dropbear 公钥 `-s` 模式不触发 PAM，无影响 |
| 新增 `sshd` 系统用户 + `/var/empty` | 无害 |
| 镜像 +~5–8MB（含 `moduli` 541KB） | 决策已接受 |
| `audit` 编入（`--with-audit`） | `sshd` 不运行则零影响 |

## 3. 板卡验证清单（一次性结论）

| 验证项 | 期望 | 实测 |
|---|---|---|
| `/usr/libexec/sftp-server`、`/usr/sbin/sshd`、`/usr/bin/{ssh,scp,sftp,ssh-keygen,ssh-copy-id,ssh-keyscan}` | 存在 | ✅ |
| `ss -tlnp \| grep ':22 '` | 无监听 | ✅（仅 22222 dropbear） |
| `systemctl is-active dropbear` | active | ✅ |
| 宿主 `sftp`/`scp`（SFTP 协议）连 22222 | 上传/读写正常 | ✅ |
| `ssh-keygen -t ed25519` 自测 | 成功 | ✅ |
| WiFi(wlan0)/蓝牙(hci0)/docker/haos-agent | 无回归 | ✅ |

## 4. OTA 升级：仅列本文特有的坑

通用 OTA 流程（HTTP/SD 传包、`rauc install`、签名验证）见 `haos-12-rauc-online-upgrade-manual`，不重复。本次特有的三点：

1. **传包必须 `scp -O`**：升级前板卡还是旧系统（无 `sftp-server`），宿主新版 openssh `scp` 默认走 SFTP 协议会失败 → 用 `-O` 强制 legacy SCP 协议：
   ```bash
   scp -O -P 22222 -i ~/.ssh/<key> haos_<board>-<ver>.raucb root@<IP>:/mnt/data/
   ```
2. **重启后 `rauc status` 短暂显示旧槽位 booted**：systemd 起来后自动更新为 `kernel.1 (B) booted`。别在刚重启时误判"没切过去"，用 mount 确认真实运行分区：
   ```bash
   mount | grep ' / '      # 看 erofs 实际挂的是 system0 还是 system1
   rauc status             # 等一会再看 booted 槽位
   ```
3. 确认新槽位 `booted`、旧槽位 `inactive` 后再算成功（不会下次重启回滚）。

> 因 `authorized_keys` 已配好，全程可走 SSH 通道操作，无需串口。

## 5. 跨平台文件访问实战

### 5.1 分层验证方法论：命令行 sftp 直连 = 金标准

板卡 dropbear 带 `-s`（**禁用密码登录**，实测 `dropbear -R -E -p 22222 -s`），任何工具都只能公钥认证。因此排查"工具连不上"时，**先用命令行 sftp 直连隔离问题层**（不经任何插件/驱动层）：

```powershell
# Windows 内置 OpenSSH；无密钥先生成
if (-not (Test-Path "$env:USERPROFILE\.ssh\id_ed25519")) {
    ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\id_ed25519" -N '""'
}
# 直连验证（公钥需已上板）
echo "pwd
ls /mnt/data
bye" | sftp -P 22222 -i "$env:USERPROFILE\.ssh\id_ed25519" -o StrictHostKeyChecking=no root@<IP>
```

判断：

| 结果 | 结论 | 下一步 |
|---|---|---|
| 能 ls | **服务端完全正常** | 问题 100% 在工具配置层 |
| `Permission denied` | 密钥未配对 | 查公钥是否上板/私钥是否对应 |
| `Connection refused`/超时 | 网络/端口 | 查连通性 |

### 5.2 公钥分发（多客户端）

- `authorized_keys` 持久化于 `/root/.ssh`（bind mount 到 overlay），**追加即生效**（dropbear 每次认证实时读文件），无需重启。
- 首次启用（CONFIG 分区）方法见 `haos-10`；运行中追加新客户端直接：

```bash
echo '<公钥内容>' >> /root/.ssh/authorized_keys
```

- 多客户端各一把，互不干扰。注意 dropbear `-s` 禁密码 → **只能走公钥**，Windows 端也必须有私钥。

### 5.3 Remote FS（liximomo.remotefs，VS Code 内 SFTP）

配置写入**运行该扩展的那台机器**的用户 settings.json（`remotefs.remote`）：

```jsonc
"remotefs.remote": {
    "k11c": {
        "scheme": "sftp",
        "host": "<IP>",
        "port": 22222,
        "username": "root",
        "privateKeyPath": "C:/Users/<user>/.ssh/id_ed25519",  // ← 本机绝对路径!
        "rootPath": "/mnt/data"
    }
}
```

踩坑记录：

1. **`privateKeyPath` 必须是运行 Remote FS 的机器上的路径**。在 Windows 上写 Linux 路径 `/home/him/...` 会被解析成 `D:\home\him\...` → 日志报 `ENOENT ... open 'D:\home\him\.ssh\k11c-haos'`。路径用**正斜杠**省去 JSON 转义。
2. **老 ssh2 库(0.8.2) 对 ed25519 OPENSSH 新格式私钥的兼容风险**：该扩展 2021 年后未更新，若改对路径后仍报认证类错误，改配一把**无口令 RSA** 私钥（公钥加板上）。

### 5.4 SSHFS-Win 挂网络盘（Windows 资源管理器盘符）

前置：安装 WinFsp + SSHFS-Win。UNC 语法：

```
\\sshfs[.r|.k|.kr]\<user>@<host>[!<port>][\<path>]
```

| 前缀 | 认证 | 路径基准 |
|---|---|---|
| `sshfs` / `sshfs.r` | **密码** | home / 根目录 |
| `sshfs.k` / `sshfs.kr` | **密钥**（`%USERPROFILE%\.ssh` 下私钥） | home / 根目录 |

正确命令（`!` 指定非标端口）：

```
net use X: \\sshfs.kr\root@<IP>!22222\mnt /persistent:no
```

踩坑对照表：

| 报错 | 根因 |
|---|---|
| 提示"密码无效"/系统错误 5 拒绝访问 | ①没带 `!22222` → 默认连 22（无监听）；②用 `.r` 密码前缀 → dropbear `-s` 拒密码 |
| 系统错误 67 找不到网络名 | 用 `.kr` 但**无配对私钥**（公钥未上板或私钥未就位）——本案例实际根因 |

使用注意：`/persistent:no` 重启后需重挂；闲置超时可用官方 `ServerAliveInterval.reg` 保活；卸载 `net use X: /delete`。

### 5.5 工具对比小结

| 工具 | 形态 | 运行环境 | 适用 |
|---|---|---|---|
| SSHFS-Win | 资源管理器盘符 | Windows | 日常文件浏览/拷贝 |
| Remote FS (liximomo) | VS Code 内挂载 | 随 VS Code 所在机器 | 在编辑器里直接改板卡文件 |
| 命令行 `sftp`/`scp` | CLI | 任意 | 脚本/最小验证 |

## 6. 安全与运维备注

- **`sshd`(22) 二进制保留但未启用**，无新增监听端口，攻击面不变。
- HAOS rootfs 只读 → **运行时 `systemctl enable sshd` 不持久**。将来真要启用 22，需在构建期加 preset enable 并刷机。
- `authorized_keys` 现含多把公钥（Linux 宿主 + Windows 各一），按需增删即可。

## 相关文档索引

- `haos-10-host-ssh-access-guide`：dropbear 22222 首次启用与连接（本文不重复）
- `haos-12-rauc-online-upgrade-manual`：RAUC OTA 通用流程
- `haos-05-buildroot-clean-and-rebuild-mechanism`：buildroot 清理/重建通用机制
- `k11c-01-porting-overview-and-troubleshooting`：K11C 移植总览（SSH 属其 P 阶段外扩）
