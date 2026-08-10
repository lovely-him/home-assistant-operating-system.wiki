# Loop 设备笔记

> 分类：宿主机 / 通用 Linux 知识
> 场景：在 Linux 宿主机上挂载镜像（.img / .iso）验证、Snap 包等

## 1. 什么是 loop 设备

Linux 内核提供的一种机制：**把普通文件当作块设备（`/dev/loopX`）来使用**。
常见用途：挂载 ISO / 磁盘镜像、Snap 包挂载（squashfs）、虚拟机磁盘文件等。

## 2. 三种状态

### 2.1 活跃（Active）—— 真实占用

- **定义**：已绑定后备文件（backing file），正在被挂载或由进程占用。
- **判断**：
  - `losetup -a` 列出所有活跃 loop
  - `lsblk -f` 能看到（有挂载点）
  - `/sys/block/loopX/loop/backing_file` 内容非空
- **影响**：占用对应磁盘文件；内核资源开销极小。

### 2.2 空闲（Idle / Free）—— 节点存在但未占用

- **定义**：设备节点（`/dev/loopX`）存在，但**未绑定任何文件**。
- **判断**：`losetup -a` 中不出现；`backing_file` 为空。
- **关键**：**`/dev/loop*` 节点数量 ≠ 占用数量**。
  - 节点编号**不连续 / 跳号是正常现象**：旧占用释放后编号不会回收压缩。
  - 空闲节点**不占任何资源**，看到跳号**无需处理**。

### 2.3 耗尽（Exhausted）—— 无空闲可用

- **定义**：所有可用的 loop 设备都已被占用，找不到空闲节点。
- **后果（重点）**：
  - `losetup -f` 报错：`could not find any free loop device`
  - `mount -o loop xxx.img /mnt` 报错：`failed to setup loop device: No space left on device`
  - 受影响场景：
    - 挂载 `.img` / `.iso` 验证镜像（刷机 / 构建流程受阻）
    - Snap 安装 / 更新新包（依赖 loop 挂载镜像）
    - 部分使用 loop 后端的 Docker / 虚拟机配置
- **恢复**：
  - 释放占用：`sudo losetup -d /dev/loopX`（单个）或 `sudo losetup -D`（全部）
  - 提高上限（若 `max_loop` 被设为有限值）：
    `echo "options loop max_loop=64" | sudo tee /etc/modprobe.d/loop.conf`

## 3. 检查命令速查

| 需求 | 命令 |
|------|------|
| 活跃 loop（真实占用） | `losetup -a` |
| 有挂载的 loop | `lsblk -f` |
| 查看某个 loop 绑定文件 | `cat /sys/block/loopX/loop/backing_file` |
| 设备节点总数（**含空闲，勿用它判断占用**） | `ls /dev/loop*` |
| 统计活跃数量 | `losetup -a \| wc -l` |

## 4. 要点提醒

- 判断"占用"**只看活跃**（`losetup -a`），不要用节点编号或 `lsblk` 跳号判断。
- 临时挂载用完及时 `losetup -d` 释放，避免耗尽。
- Snap 旧版本可能堆积导致 loop 被占，定期检查：
  `snap list --all | grep 已禁用`
