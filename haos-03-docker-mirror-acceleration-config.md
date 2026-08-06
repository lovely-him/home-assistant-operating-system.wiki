# Docker 镜像加速配置

## 1. 问题描述

Docker Hub（docker.io）在国内直接访问受限，拉取容器镜像时频繁超时或失败。HAOS 的 Supervisor 及插件容器虽然托管在 ghcr.io（不受此影响），但用户在 HA 中安装第三方 Add-on 或自定义容器时，仍会从 Docker Hub 拉取镜像。

## 2. 涉及文件

唯一修改的文件：

```
buildroot-external/rootfs-overlay/etc/docker/daemon.json
```

该文件在构建时通过 rootfs-overlay 机制直接覆盖到目标系统的 `/etc/docker/daemon.json`，Docker daemon 启动时自动加载。

## 3. 修改内容

原版（HAOS upstream）：

```json
{
    "log-driver": "journald",
    "log-opts": {
        "tag": "{{.Name}}"
    },
    "data-root": "/mnt/data/docker",
    "bip": "172.30.232.1/23"
}
```

修改后：

```json
{
    "log-driver": "journald",
    "log-opts": {
        "tag": "{{.Name}}"
    },
    "data-root": "/mnt/data/docker",
    "bip": "172.30.232.1/23",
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

仅新增了 `registry-mirrors` 字段，其余配置项未改动。

## 4. 工作原理

Docker daemon 的 `registry-mirrors` 是 Docker Hub 的拉取代理（pull-through cache）。工作流程：

1. 用户执行 `docker pull nginx`（等价于 `docker pull docker.io/library/nginx`）
2. Docker daemon 按 `registry-mirrors` 列表顺序依次尝试从镜像站拉取
3. 如果某个镜像站返回成功，使用该站的数据
4. 如果所有镜像站都失败，回退到 Docker Hub 官方源（docker.io）

作用范围限制：`registry-mirrors` **仅对 Docker Hub（docker.io）生效**。以下仓库不受影响：

| 仓库 | 是否受 registry-mirrors 影响 | 说明 |
|------|------------------------------|------|
| docker.io | ✅ 是 | 唯一受影响的仓库 |
| ghcr.io | ❌ 否 | HA 的 core/supervisor/插件镜像托管于此 |
| quay.io | ❌ 否 | 部分第三方镜像 |
| 其他私有仓库 | ❌ 否 | — |

因此，`registry-mirrors` 与笔记 4 中讨论的 ghcr.io 镜像源替换是两套完全独立的机制，互不影响。

## 5. 注意事项

- 公共镜像站随时会下线或变更域名，需定期检查可用性
- 镜像站列表的顺序决定尝试优先级，Docker daemon 按顺序逐一尝试
- 所有镜像站都失败时自动回退到 Docker Hub 官方源，不会导致完全无法拉取
- 该配置在系统构建时写入，运行时修改需要重启 Docker daemon 才能生效
