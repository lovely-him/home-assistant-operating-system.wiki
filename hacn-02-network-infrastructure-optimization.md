# 02 - 网络基础设施优化

本章分析 HAOS-CN 在网络基础设施方面的修改，聚焦仓库中可见的变更。

## 2.1 Docker 镜像源（daemon.json）

**文件路径**：`buildroot-external/rootfs-overlay/etc/docker/daemon.json`

**状态**：仓库可见 ✅

### operating-system（him fork）当前配置

```json
{
    "registry-mirrors": [
        "https://docker.1panel.live",
        "https://docker.1ms.run",
        "https://docker.m.daocloud.io",
        "https://hub.rat.dev",
        "https://proxy.vvvv.ee",
        "https://registry.cyou"
    ]
}
```

### HAOS-CN 配置

```json
{
    "registry-mirrors": [
        "https://docker.1panel.live",
        "https://docker.1ms.run",
        "https://dytt.online",
        "https://docker-0.unsee.tech",
        "https://lispy.org",
        "https://docker.xiaogenban1993.com",
        "https://666860.xyz",
        "https://hub.rat.dev",
        "https://docker.m.daocloud.io",
        "https://demo.52013120.xyz",
        "https://proxy.vvvv.ee",
        "https://registry.cyou"
    ]
}
```

### 差异分析

两者共享的基础配置完全一致（`log-driver`、`data-root`、`bip`）。

| 镜像地址 | him fork | HAOS-CN | 说明 |
|----------|----------|---------|------|
| docker.1panel.live | ✅ | ✅ | 共有 |
| docker.1ms.run | ✅ | ✅ | 共有 |
| docker.m.daocloud.io | ✅ | ✅ | 共有 |
| hub.rat.dev | ✅ | ✅ | 共有 |
| proxy.vvvv.ee | ✅ | ✅ | 共有 |
| registry.cyou | ✅ | ✅ | 共有 |
| dytt.online | ❌ | ✅ | HAOS-CN 独有 |
| docker-0.unsee.tech | ❌ | ✅ | HAOS-CN 独有 |
| lispy.org | ❌ | ✅ | HAOS-CN 独有 |
| docker.xiaogenban1993.com | ❌ | ✅ | HAOS-CN 独有 |
| 666860.xyz | ❌ | ✅ | HAOS-CN 独有 |
| demo.52013120.xyz | ❌ | ✅ | HAOS-CN 独有 |

HAOS-CN 多出 6 个镜像源，作为额外的 fallback。这些镜像源的稳定性和可用性需要独立验证。

## 2.2 连通性检测

**状态**：部分仓库可见 ⚠️

### operating-system 的连通性检测

在 `rootfs-overlay/etc/NetworkManager/NetworkManager.conf` 中配置：

```ini
[connectivity]
uri=http://checkonline.home-assistant.io/online.txt
interval=600
```

使用官方 Home Assistant 的在线检测端点，每 600 秒检测一次。

### HAOS-CN 的连通性检测

HAOS-CN 仓库中的 `hassos-cli` 包含一行连通性检测：

```sh
if curl -fs --max-time 3 https://version.hasscn.top/online.txt >/dev/null 2>&1 && ...
```

这是 HACS 安装的前置条件检测（详见第 04 章），不是系统级连通性检测。

HAOS-CN README 提到"系统网络检查迁移至国内腾讯BGP节点"，但 `NetworkManager.conf` 的修改在仓库中**不可见**，推测由外部构建脚本实现。

### 对比结论

| 检测类型 | him fork | HAOS-CN 仓库可见 | HAOS-CN 外部脚本 |
|---------|----------|-----------------|-----------------|
| NetworkManager connectivity | checkonline.home-assistant.io | 未修改 | 可能替换为国内节点 |
| hassos-cli 中的检测 | 无 | version.hasscn.top（HACS 前置） | — |

## 2.3 NTP 时间同步

**状态**：仓库不可见 ❌

### operating-system 当前配置

`rootfs-overlay/etc/systemd/timesyncd.conf`：

```ini
[Time]
FallbackNTP=time.cloudflare.com
ConnectionRetrySec=10
```

### HAOS-CN 仓库

HAOS-CN 仓库中**没有** `timesyncd.conf` 文件。README 提到"时间同步服务器迁移至国内公共节点"，但此修改由外部构建脚本实现。

## 2.4 DNS 解析

**状态**：仓库不可见 ❌

### operating-system 当前配置

`rootfs-overlay/etc/systemd/resolved.conf`：

```ini
[Resolve]
DNSSEC=no
DNSOverTLS=no
DNSStubListener=no
```

FallbackDNS 保持默认注释状态（Cloudflare + Google）。

### HAOS-CN 仓库

HAOS-CN 仓库中**没有** `resolved.conf` 文件，未对 DNS 做任何仓库可见的修改。

## 2.5 本章小结

| 网络组件 | 仓库可见性 | him fork 现状 | 可参考价值 |
|---------|-----------|--------------|-----------|
| Docker 镜像源 | ✅ 可见 | 已有 6 个镜像 | 低：可选择性补充个别镜像 |
| 连通性检测（NM） | ❌ 不可见 | 使用官方端点 | 无法参考（外部脚本） |
| 连通性检测（CLI） | ✅ 可见 | 无 | 中：作为 HACS 安装前置条件 |
| NTP | ❌ 不可见 | time.cloudflare.com | 无法参考（外部脚本） |
| DNS | ❌ 不可见 | 默认配置 | 无法参考（未修改） |
