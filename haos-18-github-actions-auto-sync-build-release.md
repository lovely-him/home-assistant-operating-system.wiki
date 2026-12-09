# HAOS 上游自动同步、构建与发布流水线

> 日期：2026-12-09
> 板卡：KICKPI K11C（RK3566），fork 分支 `him/rk3566_k11c`
> 定位：把「上游更新 → 手工同步 → 手工构建 → 手工发布」改为 GitHub Actions 全自动，并解决由此引入的签名、缓存、环境三类问题。
> 本文边界：**不讲** `rauc install` 的具体操作（见 `haos-12-rauc-online-upgrade-manual`），**不讲** RAUC `system.conf` 与版本服务器机制（见 `hacn-03-ota-and-version-update-system`）。

## 1. 目标与边界

### 1.1 自动化要解决的三个手工环节

| 手工环节 | 原本做法 | 自动化后 |
|---|---|---|
| 跟随上游 | `git fetch upstream && rebase` 手动执行 | `sync` job 定时检查并 rebase |
| 出固件 | 本地 `make` 1–2 小时 | `build` job 云端并行构建 core/std |
| 发版本 | 手动建 tag 和 Release、上传 2 GB 资产 | `publish` job 构建成功即自动发布 |

### 1.2 明确不做的事

- **不改造 Supervisor 的「操作系统更新」入口**。Supervisor 只认 `version.home-assistant.io`，其中没有 `rk3566_k11c` 条目，所以 HA 界面永远不会提示本 fork 的 OS 更新——这是既有事实，本文不试图绕过。
- **不追求构建可复现**。时间戳、ext4 UUID、RAUC 签名时间都会让产物哈希每次不同，属正常现象。

## 2. 整体架构

### 2.1 三阶段时序

```
定时 UTC 03:00 ──┐
手动 workflow_dispatch ──┤
                         ↓
                    ┌─────────┐
                    │  sync   │  连续失败检查 → fetch upstream → 快进 fork main
                    │         │  → rebase 个人分支 → 推送临时分支
                    └────┬────┘
                         ↓
              ┌──────────┴──────────┐
              ↓                     ↓
        ┌───────────┐         ┌───────────┐
        │ build(core)│        │ build(std) │   并行，各自独立 runner
        └─────┬─────┘         └─────┬─────┘
              └──────────┬──────────┘
                         ↓ 两者都成功才继续
                    ┌─────────┐
                    │ publish │  下载产物 → 快进主分支 → 打 tag → 建 Release
                    └─────────┘
```

### 2.2 远程与分支的角色

| 名称 | 指向 | 角色 |
|---|---|---|
| `origin` | 自己的 fork | **唯一写入目标** |
| `upstream` | `home-assistant/operating-system` | 只 `fetch`，从不 `push` |
| `him/rk3566_k11c` | — | 主分支，同时是仓库**默认分支** |
| `fork-sync-test` | — | 临时验证分支，构建成功后才被采纳 |

> 默认分支必须是 `him/rk3566_k11c`。GitHub 的 `schedule` 事件**只在默认分支的 workflow 文件上触发**，`workflow_dispatch` 的手动入口也只列默认分支上的 workflow——若默认分支停留在 `main`，本流水线既不显示也不运行。

### 2.3 为什么必须「先临时分支、构建成功后再快进」

若直接把 rebase 结果推送到主分支，一旦构建失败，主分支就停在了一个**从未验证过的提交**上，且 rebase 已重写历史（`--force-with-lease`）。

因此流程拆成：`rebase → fork-sync-test → 构建 → 成功才快进 him/rk3566_k11c`。构建失败时主分支**完全不变**，代价只是多一次临时分支推送。

## 3. 各阶段行为

### 3.1 sync

1. **连续失败检查**（见第 7 章）
2. `git fetch upstream main`，用 `git rev-list --count HEAD..upstream/main` 判断是否有新提交
3. 把 fork 的 `main` 快进到 `upstream/main`（普通 `push`，非 fast-forward 会被拒绝并跳过，绝不强推）
4. `git rebase upstream/main`
5. 版本号从 `buildroot-external/meta` 读出
6. `git push origin HEAD:fork-sync-test --force`

冲突即在第 4 步失败，后续 job 全部跳过。

### 3.2 build

`matrix.variant = [core, std]`，两个 job 并行，唯一差异是 `HASSIO_CORE_FULL=y|n`。

构建前有两项环境修正（全部只在容器内生效，不修改仓库子模块）：

- 从 Secrets 还原 RAUC 签名密钥（第 5 章）
- 把 buildroot 硬编码的 `GOPROXY=direct` 改为 Go 官方代理（第 6.2 节）

ccache 通过 `actions/cache` 保存在 `/mnt/cache/cc`，仅 core 变体负责保存，std 通过 `restore-keys` 前缀命中。

### 3.3 publish

1. 下载 `haos-*` 全部 artifact
2. 重命名：`haos_rk3566_k11c-<版本>-core.img.xz` / `-std.img.xz` / `.raucb`
3. 生成 `haos-signing-cert.pem`（从 Secret 还原，见第 4.3 节）
4. `git reset --hard origin/fork-sync-test` 后 `push --force-with-lease` 到 `him/rk3566_k11c`
5. `git tag -a`（**需要 committer 身份**，见第 6.3 节）
6. `gh release create`

## 4. 版本号与发布产物

### 4.1 版本号的来源与约束

`buildroot-external/meta` 的 `VERSION_MAJOR` / `VERSION_MINOR` / `VERSION_SUFFIX` 由 `haos_version()` 拼成完整版本号，同时决定三处产物：

| 位置 | 取值 |
|---|---|
| 镜像文件名 | `haos_rk3566_k11c-18.5.img.xz` |
| RAUC bundle 内的版本字段 | `18.5` |
| Git tag / Release tag | `18.5` |

`VERSION_SUFFIX` **保持为空**，与上游一致。fork 的区分依靠镜像名里的板卡 ID（`rk3566_k11c`）和 Release 标题，不靠版本号——Release 建在自己的 fork 仓库里，tag 命名空间本来就是独立的。

上游 `build.yaml` 有一条校验：`meta` 拼出的版本必须与 tag 完全相同，否则直接失败。所以 tag 不是自由命名的。早期用 `k11c/18.5` 作 tag 撞在这条上，**正确做法是把 tag 改成 `18.5`，而不是给 meta 加后缀**。

#### 为什么不能自定义后缀

曾把 `VERSION_SUFFIX` 设为 `"k11c"` 得到 `18.5.k11c`，格式看着合理，却会破坏 Supervisor：

```
AwesomeVersionCompareException: Can't compare <unknown 18.5.k11c> and <CalVer 10.2>
  at supervisor/host/manager.py:134   self.sys_os.version >= AwesomeVersion("10.2")
```

`/etc/os-release` 的 `VERSION` 由 Supervisor 用 `awesomeversion` 解析。第三段非数字会被判为 `UNKNOWN`，与 `CalVer` 比较时直接抛异常。实测单次开机产生 **377 次**该异常，并伴随 addon 启动失败。

| 版本号 | 识别为 | 可用 |
|---|---|---|
| `18.5` / `18.5.1` / `18.6` | CALVER | ✅ |
| `18.5.1-k11c` | SEMVER | ✅ |
| `18.5.k11c` / `18.5-k11c` | **UNKNOWN** | ❌ |

结论：版本号要么保持 `MAJOR.MINOR`，要么用 `MAJOR.MINOR.PATCH-后缀`；**不能在 `MINOR` 后面直接接非数字**。

### 4.2 Release 资产构成

| 资产 | 用途 |
|---|---|
| `*-core.img.xz` | 预载 Core 的完整镜像，首启免联网 |
| `*-std.img.xz` | 不含 Core，首启拉取镜像 |
| `*.raucb` | OTA 升级包，仅含系统分区 |
| `haos-signing-cert.pem` | 板端一次性迁移用（第 5.4 节），**不含私钥** |

### 4.3 为什么证书要跟着 Release 发布

证书是公钥部分，公开无妨，且别人拿到也无法伪造签名。它的价值在于：当板子运行的是「用另一套密钥构建的镜像」时，需要把它 `bind mount` 到板子的 keyring 位置才能完成一次迁移性安装。

## 5. 签名密钥的固定

### 5.1 问题：每次构建随机密钥

buildroot 的 `rauc.sh` 在 `/build/key.pem` 不存在时会现场生成一对**全新的自签名密钥**：

```bash
if [ ! -f "${key}" ]; then
    generate-signing-key.sh "${cert}" "${key}"
fi
```

镜像会把当次生成的 `cert.pem` 追加进 `/etc/rauc/keyring.pem`。于是每次构建：

| 构建 | 镜像 keyring | raucb 签名密钥 |
|---|---|---|
| #5 | 证书 A | 密钥 A |
| #6 | 证书 B | 密钥 B |

**跨版本 OTA 必然失败**：板子运行 #5 的镜像（只信任 A），去装 #6 的 raucb（B 签名），验签不通过。

### 5.2 为什么命令行绕不过

RAUC 1.13 的 `install` 命令选项表如下（`src/main.c` 源码事实）：

```c
static GOptionEntry entries_install[] = {
    {"ignore-compatible", ...},
    {"ignore-version-limit", ...},
    {"transaction-id", ...},
    {"progress", ...},
    {0}
};
```

`--no-verify` 与 `--signing-keyring` **只属于 `bundle` / `resign` / `replace` / `convert`**，`install` 没有。安装时只能使用 `system.conf` 里 `[keyring] path=/etc/rauc/keyring.pem`。

而 `/etc` 位于只读 SquashFS 上，HAOS 的 overlay 机制（`/mnt/overlay` + `*.mount`）只对少量白名单目录（`etc/systemd/timesyncd.conf.d`、`etc/usb_modeswitch.d` 等）做 bind mount，`/etc/rauc/` 不在其中。

结论：**只能让「镜像信任的证书」与「raucb 的签名密钥」长期保持一致。**

### 5.3 解决方案：固定密钥存 Secrets

1. 一次性生成密钥对：`buildroot-external/scripts/generate-signing-key.sh cert.pem key.pem`（RSA 4096，10 年有效期）
2. 证书与私钥分别存入仓库 Secrets：`HASSOS_CERT_PEM` / `HASSOS_KEY_PEM`
3. CI 构建前从 Secret 还原到仓库根目录（即容器内的 `/build/cert.pem`、`/build/key.pem`），此时 `rauc.sh` 检测到文件已存在，不再生成

> **Secrets 只写不可读**：GitHub API 无法取回值，Actions 仅在运行时解密并注入环境变量。因此私钥必须有独立的本地/离线备份，**丢失即无法再签新固件**（只能换新密钥并重走一次迁移）。

### 5.4 板端一次性迁移

板子若运行的是「用其它密钥构建的镜像」，需要临时让它信任新证书：

```bash
cd /mnt/data
V=18.5
B=https://github.com/<owner>/<repo>/releases/download/$V
curl -LO $B/haos_rk3566_k11c-$V.raucb
curl -LO $B/haos-signing-cert.pem
mount --bind /mnt/data/haos-signing-cert.pem /etc/rauc/keyring.pem
rauc install --ignore-version-limit /mnt/data/haos_rk3566_k11c-$V.raucb
reboot
```

- `mount --bind` 只对本次安装有效，重启即失效；重启进入新镜像后其 keyring 就是固定证书，**此后不再需要任何手工操作**
- `--ignore-version-limit` 在「新旧版本号相同」时必需（例如用固定密钥重发同名版本），否则 RAUC 以「版本不高于当前」拒绝
- 与 `haos-12` 的关系：那里讲的是**常规升级**流程；这里是**换密钥后的特例**，两者操作相似但前提不同

### 5.5 本地构建的等价机制

GitHub Secrets **无法被本地构建读取**。但 `rauc.sh` 检查的是仓库根目录的 `/build/key.pem`，所以本地只要在该位置提供固定密钥即可：

```bash
ln -sf <密钥目录>/cert.pem cert.pem
ln -sf <密钥目录>/key.pem  key.pem
```

`.gitignore` 已含 `*.pem`，不会误提交。若仓库根没有 `key.pem`，本地构建会生成新的随机密钥——此时本地镜像只能配本地当次构建的 raucb，与 CI 产物互不兼容。

## 6. CI 环境适配踩坑

### 6.1 内核源码指向本地缓存路径

`rk3566_k11c_defconfig` 原本是：

```makefile
BR2_LINUX_KERNEL_CUSTOM_TARBALL_LOCATION="file:///cache/kernel-kickpi-k11c-6.1.141.tar.gz"
```

`/cache` 是本地 `enter.sh` 挂载 `~/hassos-cache` 的产物，CI runner 上不存在该文件，于是回落去 `sources.buildroot.net` 找——那是 buildroot 的公共镜像，不可能有厂商私有内核，直接 404。

修复：把内核包归档到 GitHub Release，defconfig 改为 HTTPS 地址。buildroot 下载后会缓存到 `BR2_DL_DIR`（本仓库配置为 `/cache/dl`）。本地为避免重复下载，可把已有文件复制到 `~/hassos-cache/dl/`（文件名保持一致即可命中）。

### 6.2 `gopkg.in` 502 导致 Go 依赖随机失败

buildroot 对**所有 Go 包**硬编码了直连：

```makefile
$(2)_DL_ENV += \
        $$(HOST_GO_COMMON_ENV) \
        GOPROXY=direct \
        $$($(2)_GO_ENV)
```

`gopkg.in/yaml.v3?go-get=1` 偶发 502 时，`go mod download` 整体失败，构建在 `host-tempio` 的下载阶段就终止。因为 `GOPROXY=direct` 写死在 Makefile 里，环境变量覆盖无效。

症状特征：**同一批次的 core 成功、std 失败**（或反之）。两者代码完全相同，差异只来自外部请求的随机性，不是代码问题。

修复：构建前在容器内替换该行（仅运行时生效，不提交子模块改动）：

```bash
sed -i 's|GOPROXY=direct|GOPROXY=https://proxy.golang.org,direct|' \
  buildroot/package/pkg-golang.mk
```

### 6.3 annotated tag 需要 committer 身份

`git tag -a` 会创建 tag 对象，必须知道 committer。CI checkout 出来的工作区没有 `user.name` / `user.email`，报：

```
Committer identity unknown
fatal: empty ident name (for <runner@...>) not allowed
```

exit code **128**。注意 `git push`、`git reset --hard` 都不需要身份，所以会一路跑到最后一步才失败。

修复：在 publish job 里显式配置：

```bash
git config user.name  "github-actions[bot]"
git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
```

### 6.4 fork 仓库可能禁用了 Issues

最初的失败保护设计是「开 Issue + 打标签记为暂停」。若仓库关闭了 Issues 功能，创建会得到：

```
Issues has been disabled in this repository.  (status 410)
```

于是「失败通知」job 自己也失败了。最终改为不依赖 Issue 的方案（第 7 章），同时移除了 `issues: write` 权限。

### 6.5 Node.js 20 弃用警告

`actions/checkout@v4`、`actions/github-script@v7` 等浮动标签指向 Node 20 实现，GitHub 会提示：

```
Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24
```

上游所有 workflow 都用**完整 SHA 锁定**更新的版本。新 workflow 对齐上游写法后警告消失，同时顺带满足供应链安全要求：

| action | 版本 |
|---|---|
| `actions/checkout` | v7.0.1 |
| `actions/github-script` | v9.0.0 |
| `actions/cache` | v6.1.0 |
| `actions/upload-artifact` | v7.0.2 |
| `actions/download-artifact` | v8.0.2 |

## 7. 失败保护与人工介入

### 7.1 连续失败自动暂停

不依赖 Issue、标签或任何外部存储，直接查询本 workflow 的历史运行结果：

```javascript
const res = await github.rest.actions.listWorkflowRuns({
  owner, repo, workflow_id: 'upstream-sync.yaml',
  status: 'completed', per_page: 20,
});
let streak = 0;
for (const r of res.data.workflow_runs) {
  if (r.conclusion === 'failure') streak++;
  else break;              // 遇到非失败即中断计数
}
const paused = streak >= 3;
```

当前运行尚未完成，不在 `completed` 列表中，因此不会把自己算进去。

### 7.2 恢复与强制运行

- **手动触发（`workflow_dispatch`）永远跳过暂停检查**，同时作为恢复手段：一旦成功，历史中的连续失败计数自然归零
- 想立即重建而不等上游更新：勾选 `force_build`

### 7.3 按 job 定位故障

| 失败位置 | 典型原因 | 排查方向 |
|---|---|---|
| `sync` | rebase 冲突 | 本地解冲突后 push 到 `him/rk3566_k11c` |
| `build` (下载阶段) | 外部依赖不可达（内核包、Go 模块） | 见 6.1 / 6.2 |
| `build` (编译阶段) | 上游变更导致的不兼容 | 本地复现后修补丁 |
| `publish` | git 身份、权限、tag 冲突 | 见 6.3 |

## 8. 操作速查

```bash
R=lovely-him/home-assistant-operating-system

# 手动触发一次完整流水线（强制构建）
gh workflow run upstream-sync.yaml --repo "$R" --ref him/rk3566_k11c -f force_build=true

# 查看最近的运行
gh run list --repo "$R" --limit 5

# 查看某次运行的各 job 状态
gh api "repos/$R/actions/runs/<run-id>/jobs" \
  --jq '.jobs[] | "\(.name)\t\(.conclusion // .status)"'

# 查看某次运行产出的 artifact
gh api "repos/$R/actions/runs/<run-id>/artifacts" \
  --jq '.artifacts[] | "\(.name)\t\((.size_in_bytes/1048576)|floor)MB\t过期:\(.expires_at)"'

# 查看 Release 资产
gh release view <tag> --repo "$R" --json assets -q '.assets[] | "\(.name)\t\(.size)"'

# 删除一个错误的 Release（含 tag）
gh release delete <tag> --repo "$R" --yes --cleanup-tag

# 更新签名密钥（慎用：会使所有在用镜像失去兼容，需重走 5.4 迁移）
gh secret set HASSOS_CERT_PEM --repo "$R" < cert.pem
gh secret set HASSOS_KEY_PEM  --repo "$R" < key.pem
```

> 注意 `gh run view --log-failed` 在日志很大时会因分页器卡住，宜改用 `gh api .../jobs/<id>/logs` 重定向到文件后再检索。
