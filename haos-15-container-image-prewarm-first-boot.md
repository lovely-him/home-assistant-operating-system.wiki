# HAOS 容器镜像预热：解决首启 Core 慢 / 失败

> 分类：HAOS 通用 / 构建流程
> 日期：2026-08-10
> 首次发现于：Radxa ROCK 2A（rk3528a）vendor 内核移植验证
> 相关：`haos-02`（Core 镜像预装）、`haos-11`（Core 容器启动失败分析）

## 1. 问题概述

**现象**：全新烧录后**首次开机**，Home Assistant Core 容器启动慢（3~7 分钟）甚至失败：

- 某次烧录：Supervisor 建 Core 容器报 `UtimesNanoAt ... no such file or directory` → 8123 打不开，需手动 `ha core start` 恢复
- 另一次烧录：不报错，但 Supervisor 在 `Attaching to homeassistant` 处卡 3~4 分钟（containerd 重解压 604MB 的 Core 镜像）
- **正常重启**：容器复用，1 分钟内 Core 就绪 → 确认问题只发生在"首次"（全新烧录后第一次开机）

**影响**：开箱首次使用体验差，且失败时用户无法访问 8123。

## 2. 根因分析

**预装机制**（背景见 `haos-02`）：

```
构建时：dind docker load 导入镜像 → containerd 快照写入 /mnt/data/docker → 随 data.ext4 打包进镜像
运行时：Docker 直接复用这套快照数据
```

**问题本质**：预置快照状态在打包/收缩（`resize2fs -M`）后**不被运行时 containerd 完全信任**（上游 `moby/moby#49473`、`containerd/containerd#8973`，尚未修复）→ 首次创建 Core 容器时判定"镜像未解包"→ **重新解压 604MB 镜像** → 慢，或解压 layer 时撞上目录状态不一致而报 `UtimesNanoAt ENOENT`（一次性，重试可过）。

**与硬件/移植无关**：同类问题在官方主线内核的 HAOS 上也出现（`home-assistant/operating-system#4385/#4790/#4917`），是官方预装机制 + containerd-snapshotter 这一组合在 17.x/18.x 时代的已知缺陷。

## 3. 解决方案：构建期预热

**文件**：`buildroot-external/package/hassio/dind-import-containers.sh`

**做法**：`docker load` 每个镜像后，立即 `docker create` + `docker rm` 强制完整解压（unpack）：

```sh
container_id=$(docker create "${image_name}")
docker rm "${container_id}" >/dev/null
```

- **用 `docker create` 而非 `docker run`**：create 触发完整解压但**不执行入口程序**，因此兼容 scratch 极简镜像（如 hassio-observer 无 `/bin/true`）
- 效果：把 604MB 的解压从**运行时**挪到**构建期**，运行时直接复用快照

## 4. 验证结果

全新烧录首次启动对比：

| 指标 | 修复前 | 修复后 |
|---|---|---|
| Starting 前 | 卡 3~4 分钟重解压 / 或 UtimesNanoAt 报错 | 无卡顿 |
| 开机 → Core RUNNING | ~7 分钟 | **~2 分钟** |
| UtimesNanoAt | 出现过 | 无 |
| 容器状态 | 需手动干预 | 全部自动正常 |

`data.ext4` 从 ~1.5G 增至 ~4.3G（预热把完整解压快照写入），属预期。

## 5. 关键经验

1. **Buildroot 不追踪构建脚本内容变化**：修改 `dind-import-containers.sh` 后必须 `make O=output/<target> hassio-dirclean` 强制重建 hassio 包，否则构建不会重新执行它（`data.ext4` 仍是旧的）
2. **验证预热生效**：构建日志搜 `Pre-warming (force unpack)`；或确认 `images/data.ext4` 时间戳为本次构建

## 6. 相关笔记

- `haos-02`：Core 镜像预装（本问题的背景机制）
- `haos-11`：Core 容器启动失败分析（同类故障的诊断方法）

---

## 附录：踩坑记录

1. **`docker run --entrypoint /bin/true` 在 scratch 镜像失败**
   初版用 `docker run --rm --entrypoint /bin/true`：7 个镜像成功，但 `hassio-observer`（scratch 极简镜像，仅 12.8MB、无 `/bin/true` 无 shell）报 `exec: "/bin/true": stat /bin/true: no such file or directory`。→ 改用 `docker create` + `docker rm`。

2. **platform warning 可忽略**
   构建机 amd64、预装镜像 arm64，`docker create` 会提示 `requested image's platform (linux/arm64) does not match ... (linux/amd64)`。因 create 不执行入口，仅 WARNING，无影响。

3. **hassio 脚本改动不触发重建（重复出现）**
   第一次改动后直接构建，`Pre-warming` 从未出现、`data.ext4` 时间戳未变。原因：Buildroot 的包 stamp 不依赖脚本内容。**必须 `hassio-dirclean`**。

4. **skopeo 下载大镜像时"无进度"是正常**
   `skopeo copy` 静默；且先下载 blobs 到临时目录、最后才打包生成 `.tar`。日志长时间无新内容时用 `docker exec <容器> stat -c '%s' /var/tmp/container_images_oci*/oci-put-blob*` 观察大小增长即可。

5. **`docker exec` 不经过 shell**
   调试时 `docker exec <容器> ls /var/tmp/container_images_oci*` 通配符不会展开而报错；需用完整路径或 `sh -c '...'`。
