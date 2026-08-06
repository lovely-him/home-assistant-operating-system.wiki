# Home Assistant OS 编译实战记录

> 编译日期：2026-02-14
> 目标平台：Raspberry Pi 5 (64-bit)
> HAOS 版本：17.1
> 编译环境：Ubuntu 虚拟机

---

## 1. 项目概述

### 1.1 项目信息

**Home Assistant Operating System (HAOS)** 是一个基于 Buildroot 构建的 Linux 操作系统，专门为运行 Home Assistant 及其插件优化。

- **项目地址**: https://github.com/home-assistant/operating-system
- **构建系统**: Buildroot 2025.02.10
- **版本**: 17.1
- **特性**:
  - 轻量级、内存高效
  - 最小化 I/O 操作
  - 支持 OTA（Over The Air）更新
  - A/B 双系统分区设计
  - 使用 Docker 作为容器引擎

### 1.2 编译目标

- **目标硬件**: Raspberry Pi 5 (64-bit)
- **配置文件**: `rpi5_64_defconfig`
- **编译命令**: `make rpi5_64`
- **最终产物**:
  - `haos_rpi5-64-17.1.img.xz` - xz 压缩磁盘镜像（使用 balenaEtcher 烧录 SD 卡，支持直接烧录 `.img.xz` 或解压后的 `.img`）
  - `haos_rpi5-64-17.1.raucb` - RAUC 更新包（用于 OTA 更新）

### 1.3 编译环境

- **操作系统**: Ubuntu (Linux 6.8.0-90-generic)
- **架构**: x86_64
- **虚拟机**: VirtualBox/VMware
- **工作目录**: `/home/him/him/operating-system`

### 1.4 两种编译方式

HAOS 支持两种编译方式：

| 方式 | 命令 | 优点 | 缺点 |
|------|------|------|------|
| Docker 容器编译 | `./scripts/enter.sh` 然后 `make <target>` | 依赖预装好，环境一致，官方支持 | 需要 Docker，首次拉取镜像较慢 |
| 宿主机直接编译 | 直接 `make <target>` | 无需额外容器，编译速度可能更快 | 需要手动安装所有依赖、创建目录，非官方支持 |

**官方支持**：使用 `./scripts/enter.sh` 进入 Docker 构建容器。项目提供了完整的 `Dockerfile` 定义构建环境（基于 Debian Bullseye，预装所有工具链），这是官方维护和测试的标准流程。

**本文记录的是**：直接在宿主机上编译的方式。这种方式可行（因为 Buildroot 本身支持），但**非官方支持**——遇到环境相关问题官方不一定会处理。因此后续章节会遇到各种依赖缺失（jq、skopeo、docker）和目录权限问题（/cache、/build），这些在容器方式中不会出现。

如果你不想折腾环境配置，建议直接用容器方式：
```bash
./scripts/enter.sh
make rpi5_64
```

**重要警告：两种方式的 output 目录不兼容！**

宿主机编译和容器编译产生的 `output/` 目录中的二进制文件依赖不同版本的 glibc，**不能混用**。如果你之前在宿主机上编译过，然后进入容器编译（或反过来），会遇到类似错误：

```
/build/output/build/buildroot-config/conf: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.33' not found
```

**解决方法**：切换编译方式前，必须先清理 output 目录：
```bash
make distclean
```

**建议**：选定一种编译方式后就一直用那种，避免来回切换。

---

## 2. 编译时间线

本章按时间顺序记录编译过程中遇到的所有问题，每个问题包含：错误现象、根本原因、解决方案。

### 2.1 问题 1: Buildroot 子模块未初始化

**错误现象**:
```
make[1]: *** No rule to make target 'rpi5_64_defconfig'.  Stop.
```

**根本原因**: `buildroot` 目录为空，git 子模块未初始化。

**解决方案**:
```bash
git submodule update --init --recursive
```

**验证**: 检查 buildroot 目录是否包含文件，确认分支为 `2025.02.x-haos`。

---

### 2.2 问题 2: /cache 目录权限不足

**错误现象**:
```
mkdir: cannot create directory '/cache': Permission denied
mkdir: cannot create directory '/pkgconf': Permission denied
```

**根本原因**: 配置文件中 `BR2_DL_DIR="/cache/dl"` 和 `BR2_CCACHE_DIR="/cache/cc"` 指向根目录，需要 root 权限。

**解决方案**:
```bash
sudo mkdir -p /cache/dl /cache/cc
sudo chown -R $USER:$USER /cache
```

---

### 2.3 问题 3: Root 用户编译被拒绝

**错误现象**:
```
configure: error: you should not run configure as root
(set FORCE_UNSAFE_CONFIGURE=1 in environment to bypass this check)
```

**根本原因**: 使用 `sudo make` 或 root 用户编译，tar 的 configure 脚本明确拒绝。

**解决方案**:
```bash
# 1. 退出 root 用户
exit

# 2. 修复已创建文件的权限
sudo chown -R $USER:$USER ~/him/operating-system/output

# 3. 以普通用户重新编译
make rpi5_64
```

**教训**: 永远不要用 root 编译软件，正确做法是解决权限问题而非提权。

---

### 2.4 问题 4: 缺少 jq 工具

**错误现象**:
```
/bin/bash: line 1: jq: command not found
```

**根本原因**: 构建脚本需要 `jq` 处理 JSON 数据（从 version.home-assistant.io 获取版本信息）。

**解决方案**:
```bash
sudo apt-get update
sudo apt-get install -y jq
```

---

### 2.5 问题 5: 缺少 skopeo 工具

**错误现象**:
```
/home/him/him/operating-system/buildroot-external/package/hassio/fetch-container-image.sh:
line 19: skopeo: command not found
```

**根本原因**: 构建过程需要 `skopeo` 从 GitHub Container Registry 拉取容器镜像。

**解决方案**:
```bash
sudo apt-get install -y skopeo
```

---

### 2.6 问题 6: 缺少 Docker

**错误现象**:
```
/home/him/him/operating-system/buildroot-external/package/hassio/create-data-partition.sh:
line 30: docker: command not found
```

**根本原因**: 构建过程需要 Docker 处理容器镜像和创建数据分区。

**解决方案**:
```bash
# 安装 Docker
sudo apt-get install -y docker.io

# 添加用户到 docker 组
sudo usermod -aG docker $USER

# 启动 Docker 服务
sudo systemctl start docker
sudo systemctl enable docker

# 使组权限生效（需要重新登录或执行）
newgrp docker
```

---

### 2.7 问题 7: eq3_char_loop 哈希不匹配（第一次）

**错误现象**:
```
ERROR: eq3_char_loop-e60183fc5b8375d9eea185c716f716c07657fa00.tar.gz has wrong sha256 hash:
ERROR: expected: 2cc35060f1667a71184fd191e72bd96793f0a9709f14262adb7279ace38ba960
ERROR: got     : 5b68ca46eb7411927e2a40f9587031d487ce901d3ff9f39696b5ffaa8ea496df
```

**根本原因**: GitHub 自动生成的 tarball 哈希值不稳定（GitHub 已知问题）。

**解决方案**: 更新哈希文件为新值：
```bash
# 编辑 buildroot-external/package/eq3_char_loop/eq3_char_loop.hash
# 将哈希值改为: 5b68ca46eb7411927e2a40f9587031d487ce901d3ff9f39696b5ffaa8ea496df
```

---

### 2.8 问题 8: eq3_char_loop 哈希不匹配（第二次）

**错误现象**: 几小时后重新编译，哈希值又变回原来的值：
```
ERROR: expected: 5b68ca46eb7411927e2a40f9587031d487ce901d3ff9f39696b5ffaa8ea496df
ERROR: got     : 2cc35060f1667a71184fd191e72bd96793f0a9709f14262adb7279ace38ba960
```

**根本原因**: GitHub CDN 不同节点返回不同版本的 tarball，哈希值来回变化。

**解决方案**: 改回原始哈希值。

**重要发现**: 尝试添加两个哈希值到文件中，但 Buildroot 不支持同一文件的多个 SHA256 哈希。

---

### 2.9 问题 9: rpi-rf-mod 哈希不匹配

**错误现象**:
```
ERROR: rpi-rf-mod-e1404d6b2400589a1956d7429ad16227c8db6771.tar.gz has wrong sha256 hash:
ERROR: expected: 961b7e38dfe6450cd70b677d3cc8c1aabb00639f58e3ce7379c94053fdb19117
ERROR: got     : 6dc40aeb8f1c35e4b80a9bba9907165e2c0f955b7088b78eb32774dd810f2adb
```

**根本原因**: 同样的 GitHub tarball 哈希不稳定问题。

**解决方案**: 重新编译后问题自动消失（GitHub 返回了匹配的版本）。

**结论**: 证实了 GitHub tarball 哈希的不确定性。

---

### 2.10 问题 10: /build 目录不存在

**错误现象**:
```
req: Can't open "/build/key.pem" for writing, No such file or directory
```

**根本原因**: 构建脚本期望在 `/build/` 目录生成 RAUC 签名密钥，但该目录不存在（通常在 Docker 容器中存在）。

**解决方案**:
```bash
sudo mkdir -p /build
sudo chown $USER:$USER /build
```

---

### 2.11 编译成功

**最终输出**:
```
INFO: rauc(/home/him/him/operating-system/output/images/haos_rpi5-64-17.1.raucb):
cmd: "rauc bundle ..." (stderr):
rauc-Message: 08:04:55.678: Verified inline signature by
'O = HassOS, CN = HassOS Self-signed Development Certificate'
```

**生成文件**:
- `/home/him/him/operating-system/output/images/haos_rpi5-64-17.1.img.xz` (xz 压缩磁盘镜像)
- `/home/him/him/operating-system/output/images/haos_rpi5-64-17.1.raucb` (OTA 更新包)

**编译耗时**: 约 2-3 小时（取决于网络速度和 CPU 性能）

---

## 3. 问题分类与深度分析

本章将第 2 章中的问题按类型分类，深入分析根本原因和通用解决策略。

### 3.1 环境准备类

#### 3.1.1 Git 子模块初始化

**涉及问题**: 2.1

**问题本质**: Home Assistant OS 使用 Buildroot 作为子模块，克隆主仓库时不会自动下载子模块内容。

**验证方法**:
```bash
# 检查子模块状态
git submodule status

# 检查 buildroot 目录
ls -la buildroot/

# 验证分支
cd buildroot && git branch -v
```

**预防措施**: 克隆时使用 `--recursive` 参数：
```bash
git clone --recursive https://github.com/home-assistant/operating-system.git
```

#### 3.1.2 目录权限配置

**涉及问题**: 2.2, 2.10

**问题本质**: HAOS 构建系统设计为在容器环境中运行，期望某些特定路径存在：
- `/cache/dl` - 下载缓存目录
- `/cache/cc` - 编译器缓存目录（ccache）
- `/build` - 构建工作目录（存放签名密钥）

**为什么使用这些路径？**
- 容器环境中通常将这些目录挂载为卷，便于缓存复用
- CI/CD 系统可以在不同构建之间共享缓存，加速编译

**本地构建的适配方案**:
```bash
# 创建所需目录
sudo mkdir -p /cache/dl /cache/cc /build

# 授权给当前用户
sudo chown -R $USER:$USER /cache /build
```

**替代方案**（修改配置使用本地路径）:
```bash
# 使用 menuconfig 修改路径
make rpi5_64-config
make menuconfig

# 在 Build options 中修改：
# - Download dir: $(HOME)/buildroot-cache/dl
# - Compiler cache location: $(HOME)/buildroot-cache/cc
```

---

### 3.2 系统依赖类

#### 3.2.1 构建工具依赖

**涉及问题**: 2.4 (jq), 2.5 (skopeo)

**问题本质**: Buildroot 编译需要主机系统提供一些工具，这些工具不是 Buildroot 自己构建的。

**必需工具清单**:

| 工具 | 用途 | 使用场景 |
|------|------|----------|
| jq | JSON 处理 | 从 version.home-assistant.io 获取版本信息 |
| skopeo | 容器镜像操作 | 从 GitHub Container Registry 拉取镜像 |
| docker | 容器运行时 | 处理容器镜像和创建数据分区 |
| wget/curl | 文件下载 | 下载源码包 |
| git | 版本控制 | 克隆仓库和子模块 |

**完整依赖安装**:
```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    git \
    jq \
    skopeo \
    docker.io \
    wget \
    curl \
    rsync \
    bc \
    cpio \
    unzip \
    libncurses5-dev \
    python3 \
    python-is-python3
```

**为什么不在文档中提前说明？**
- Buildroot 的依赖因配置而异，不同目标平台需要不同工具
- "按需安装"策略可以避免安装不必要的包
- 错误信息通常很明确，容易定位缺失的工具

#### 3.2.2 Docker 特殊配置

**涉及问题**: 2.6

**Docker 的特殊性**:
1. 需要守护进程运行
2. 需要用户组权限
3. 需要重新登录才能生效

**完整配置流程**:
```bash
# 1. 安装
sudo apt-get install -y docker.io

# 2. 启动服务
sudo systemctl start docker
sudo systemctl enable docker

# 3. 添加用户到 docker 组
sudo usermod -aG docker $USER

# 4. 使权限生效（三选一）
# 方法 1: 重新登录系统
# 方法 2: 使用 newgrp
newgrp docker
# 方法 3: 使用 su 切换到自己
su - $USER

# 5. 验证
docker --version
docker ps
```

**常见陷阱**:
- 添加到 docker 组后忘记重新登录，导致权限不生效
- Docker 服务未启动
- 防火墙阻止 Docker 网络

---

### 3.3 GitHub Tarball 哈希问题

**涉及问题**: 2.7, 2.8, 2.9

这是本次编译中最有趣也最棘手的问题。

#### 3.3.1 问题根源

**GitHub 的 tarball 生成机制**:
- GitHub 不存储预生成的源码包
- 当请求 `/archive/refs/tags/xxx.tar.gz` 时，动态生成 tarball
- 生成过程使用 `git archive` 命令
- 压缩算法和参数可能随时间变化

**历史事件**:
- 2023年1月30日：GitHub 更改了 Git 的默认压缩设置，导致全球大量构建系统崩溃
- 影响范围：vcpkg (1500/2000 包)、Spack (7500+ 包)、Bazel、Homebrew 等
- GitHub 承诺：2023年2月21日起至少一年内保持稳定，变更前提前 6 个月通知
- 但官方不保证永久稳定

**为什么哈希会变化？**
1. **CDN 缓存不一致**: 不同 CDN 节点可能缓存了不同时期生成的 tarball
2. **压缩参数变化**: Git 版本更新可能改变压缩算法
3. **时间戳差异**: 某些 Git 版本会在 tarball 中包含时间戳
4. **区域差异**: 不同地区的服务器可能使用不同的生成逻辑

#### 3.3.2 表现形式

**案例 1: eq3_char_loop 哈希来回变化**
- 第一次下载：哈希 A → 不匹配，改为哈希 B
- 几小时后：哈希 B → 不匹配，又变回哈希 A
- 证明：同一个 commit，不同时间下载得到不同哈希

**案例 2: rpi-rf-mod 自动恢复**
- 第一次：哈希不匹配
- 重试：自动成功
- 说明：GitHub 返回的 tarball 具有随机性

#### 3.3.3 解决策略

**策略 1: 更新哈希值（临时方案）**
```bash
# 当遇到哈希不匹配时
# 1. 记录错误信息中的 "got" 哈希值
# 2. 编辑对应的 .hash 文件
# 3. 替换为新的哈希值
```

**策略 2: 重试（运气方案）**
```bash
# 直接重新运行 make，可能会成功
make rpi5_64
```

**策略 3: 使用本地镜像（可靠方案）**
```bash
# 1. 手动下载 tarball
wget https://github.com/xxx/archive/xxx.tar.gz

# 2. 计算哈希
sha256sum xxx.tar.gz

# 3. 放入缓存目录
cp xxx.tar.gz /cache/dl/

# 4. 更新 .hash 文件
```

**策略 4: 禁用哈希校验（不推荐）**
```bash
# 在 package 的 .mk 文件中添加
XXX_HASH_CHECK = NO
```

**Buildroot 的限制**:
- 不支持为同一文件指定多个 SHA256 哈希
- 尝试添加两行相同文件名的哈希会导致只检查最后一个

#### 3.3.4 长期建议

**给 HAOS 项目的建议**:
1. 使用 Git 子模块而非 GitHub tarball
2. 将依赖包上传到 sources.buildroot.net
3. 使用 GitHub Releases 上传预生成的 tarball

**给构建者的建议**:
1. 第一次遇到哈希问题时，先重试 2-3 次
2. 如果持续失败，更新哈希值
3. 记录遇到的哈希值，供其他人参考
4. 考虑建立本地镜像

---

### 3.4 权限与安全类

#### 3.4.1 Root 用户编译的危害

**涉及问题**: 2.3

**为什么不能用 root 编译？**

1. **安全风险**:
   - 构建脚本可能执行任意代码
   - 恶意代码可以获得系统完全控制权
   - 编译过程下载的源码未经审计

2. **文件权限问题**:
   - 生成的文件属于 root
   - 普通用户无法修改或删除
   - 后续操作需要频繁使用 sudo

3. **工具拒绝**:
   - 许多 configure 脚本明确拒绝 root 运行
   - 这是软件开发的最佳实践

**正确的权限管理**:
```bash
# 错误做法
sudo make rpi5_64  # ❌

# 正确做法
# 1. 解决权限问题
sudo mkdir -p /cache /build
sudo chown $USER:$USER /cache /build

# 2. 以普通用户编译
make rpi5_64  # ✅
```

**修复 root 创建的文件**:
```bash
# 如果已经用 root 编译过
sudo chown -R $USER:$USER ~/him/operating-system/output
sudo chown -R $USER:$USER /cache
sudo chown -R $USER:$USER /build
```

#### 3.4.2 目录权限最佳实践

**原则**:
1. 工作目录应属于普通用户
2. 系统级目录（如 /cache）需要 sudo 创建，但应授权给用户
3. 避免在编译过程中使用 sudo

**推荐的目录结构**:
```
/home/user/
  └── projects/
      └── operating-system/     # 普通用户权限
          ├── buildroot/
          ├── output/
          └── ...

/cache/                          # root 创建，user 拥有
  ├── dl/                        # 下载缓存
  └── cc/                        # 编译缓存

/build/                          # root 创建，user 拥有
  ├── key.pem                    # 签名密钥
  └── cert.pem                   # 证书
```

---

## 4. 完整解决方案（一次性配置清单）

如果你是第一次编译 Home Assistant OS，按照本章的步骤可以避免大部分问题。

### 4.1 前置准备脚本

将以下内容保存为 `prepare-build-env.sh`：

```bash
#!/bin/bash
set -e

echo "=== Home Assistant OS 编译环境准备 ==="

# 1. 安装系统依赖
echo "步骤 1/5: 安装系统依赖..."
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    git \
    jq \
    skopeo \
    docker.io \
    wget \
    curl \
    rsync \
    bc \
    cpio \
    unzip \
    libncurses5-dev \
    python3 \
    python-is-python3

# 2. 配置 Docker
echo "步骤 2/5: 配置 Docker..."
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER

# 3. 创建必需目录
echo "步骤 3/5: 创建构建目录..."
sudo mkdir -p /cache/dl /cache/cc /build
sudo chown -R $USER:$USER /cache /build

# 4. 克隆仓库（如果还没有）
if [ ! -d "operating-system" ]; then
    echo "步骤 4/5: 克隆 Home Assistant OS 仓库..."
    git clone --recursive https://github.com/home-assistant/operating-system.git
    cd operating-system
else
    echo "步骤 4/5: 仓库已存在，初始化子模块..."
    cd operating-system
    git submodule update --init --recursive
fi

# 5. 验证环境
echo "步骤 5/5: 验证环境..."
echo "Git: $(git --version)"
echo "Docker: $(docker --version)"
echo "jq: $(jq --version)"
echo "skopeo: $(skopeo --version)"

echo ""
echo "=== 环境准备完成 ==="
echo ""
echo "重要提示："
echo "1. 请重新登录或运行 'newgrp docker' 使 Docker 权限生效"
echo "2. 然后运行: cd operating-system && make rpi5_64"
echo ""
```

使用方法：
```bash
chmod +x prepare-build-env.sh
./prepare-build-env.sh

# 重新登录或执行
newgrp docker

# 开始编译
cd operating-system
make rpi5_64
```

### 4.2 快速命令参考

#### 完整编译流程

```bash
# 1. 环境准备（仅首次需要）
sudo apt-get update && sudo apt-get install -y \
    build-essential git jq skopeo docker.io wget curl \
    rsync bc cpio unzip libncurses5-dev python3 python-is-python3

sudo systemctl start docker && sudo systemctl enable docker
sudo usermod -aG docker $USER
sudo mkdir -p /cache/dl /cache/cc /build
sudo chown -R $USER:$USER /cache /build

# 2. 克隆仓库
git clone --recursive https://github.com/home-assistant/operating-system.git
cd operating-system

# 3. 重新登录使 Docker 权限生效
newgrp docker

# 4. 开始编译
make rpi5_64
```

#### 常用命令

```bash
# 查看支持的目标平台
make help

# 配置目标（不编译）
make rpi5_64-config

# 手动调整配置
make menuconfig

# 清理构建（切换目标前使用）
make distclean

# 查看 Buildroot 帮助
make buildroot-help

# 验证子模块状态
git submodule status

# 检查生成的镜像
ls -lh output/images/
```

#### 故障排查命令

```bash
# 检查 Docker 状态
sudo systemctl status docker
docker ps

# 检查目录权限
ls -ld /cache /build
ls -ld ~/him/operating-system/output

# 检查工具是否安装
which jq skopeo docker

# 查看编译日志
tail -f output/build/build-time.log

# 计算文件哈希
sha256sum /cache/dl/xxx.tar.gz
```

### 4.3 构建产物与镜像格式

构建完成后，`output/images/` 目录下会生成以下文件：

| 文件 | 格式 | 用途 |
|------|------|------|
| `haos_<board>-<ver>.img.xz` | xz 压缩磁盘镜像 | 最终发布格式，用于烧录 SD 卡 / eMMC。原始 `.img` 在压缩后被删除，仅保留 `.img.xz` |
| `haos_<board>-<ver>.raucb` | RAUC 签名更新包 | 用于 OTA 空中升级 |

不同目标平台的 `hassos-hook.sh` 决定了最终输出哪些格式。单板机（树莓派、Orange Pi、ODROID 等）统一输出 `.img.xz`；虚拟化平台额外输出对应的虚拟磁盘格式：

| 目标平台 | 额外输出格式 |
|----------|-------------|
| `generic_x86_64` | `.img.xz` |
| `generic_aarch64` | `.vmdk.zip` `.vdi.zip` `.qcow2.xz` `.img.xz` |
| `ova` | `.vmdk.zip` `.vhdx.zip` `.vdi.zip` `.qcow2.xz` `.ova` |

#### 解压 .img.xz 镜像

balenaEtcher 可以直接烧录 `.img.xz`，无需手动解压。如果需要检查分区表或使用其他工具，可以手动解压：

```bash
xz -dk haos_rpi5-64-17.1.img.xz
```

- `-d`：解压
- `-k`：保留原始 `.xz` 文件（不加此参数会删除源文件）

解压后同目录生成 `haos_rpi5-64-17.1.img`。

### 4.4 烧录镜像到 SD 卡

推荐使用 [balenaEtcher](https://etcher.balena.io/) 等专用烧录工具。balenaEtcher 支持直接烧录 `.img.xz` 压缩文件和解压后的 `.img` 文件，并且会在写入后自动校验数据完整性。

**不建议使用 `dd` 命令烧录。** 实测发现即使加上 `conv=fsync` 和 `sync`，dd 烧录后首次启动仍会出现 data 分区（EXT4）元数据损坏、GPT 备份头位置错误等问题，导致挂载失败。

**烧录步骤（balenaEtcher）**：

1. 下载并安装 [balenaEtcher](https://etcher.balena.io/)
2. 打开 balenaEtcher，选择 `haos_<board>-<ver>.img.xz` 或解压后的 `.img` 文件
3. 选择目标 SD 卡设备
4. 点击 "Flash!" 开始烧录
5. 等待烧录和校验完成后弹出 SD 卡

---

## 5. 经验总结

### 5.1 关键教训

1. **不要用 root 编译**
   - 这是最重要的教训
   - 遇到权限问题应该解决权限，而不是提权

2. **GitHub tarball 哈希不可靠**
   - 这不是你的问题，是 GitHub 的机制
   - 遇到哈希不匹配时，先重试 2-3 次
   - 如果持续失败，更新哈希值是合理的

3. **按需安装依赖是合理的**
   - 不同配置需要不同工具
   - 错误信息通常很明确
   - "遇到报错逐一解决"是正确的策略

4. **容器化构建的本地适配**
   - HAOS 设计为容器环境构建
   - 本地构建需要创建 `/cache` 和 `/build` 目录
   - 这是正常的，不是配置错误

### 5.2 避坑指南

#### 坑 1: 忘记初始化子模块
**症状**: `No rule to make target 'rpi5_64_defconfig'`
**避免**: 克隆时使用 `git clone --recursive`

#### 坑 2: 用 sudo 编译
**症状**: `configure: error: you should not run configure as root`
**避免**: 永远不要用 `sudo make`，解决权限问题而非提权

#### 坑 3: Docker 权限未生效
**症状**: `docker: command not found` 或 `permission denied`
**避免**: 添加到 docker 组后必须重新登录或 `newgrp docker`

#### 坑 4: 哈希不匹配时慌张
**症状**: `ERROR: xxx has wrong sha256 hash`
**避免**: 这是 GitHub 的问题，不是你的问题，重试或更新哈希即可

#### 坑 5: 磁盘空间不足
**症状**: 编译中途失败，提示空间不足
**避免**: 确保至少有 30GB 可用空间（完整编译需要约 20GB）

### 5.3 性能优化建议

1. **使用 ccache 加速重复编译**
   - 已默认启用（`BR2_CCACHE=y`）
   - 缓存位置：`/cache/cc`

2. **并行编译**
   - Buildroot 会自动使用多核
   - 可以通过 `make -j$(nproc)` 指定并行数

3. **使用本地镜像**
   - 如果需要频繁编译，考虑建立本地源码镜像
   - 避免重复下载相同的包

4. **SSD 存储**
   - 将 `/cache` 和工作目录放在 SSD 上
   - 可以显著提升编译速度

### 5.4 后续建议

#### 如果你想定制 HAOS

1. **修改配置**:
   ```bash
   make rpi5_64-config
   make menuconfig
   # 修改配置后保存
   make rpi5_64
   ```

2. **添加自定义包**:
   - 在 `buildroot-external/package/` 下创建新包
   - 参考现有包的结构

3. **修改 rootfs**:
   - 编辑 `buildroot-external/rootfs-overlay/` 中的文件
   - 这些文件会被复制到最终镜像

#### 如果你想贡献代码

1. **Fork 仓库**:
   ```bash
   git remote add upstream https://github.com/home-assistant/operating-system.git
   git fetch upstream
   ```

2. **创建分支**:
   ```bash
   git checkout -b my-feature
   ```

3. **提交 PR**:
   - 确保遵循项目的代码规范
   - 在 PR 中说明修改的原因和测试结果

#### 如果你遇到新问题

1. **搜索 GitHub Issues**:
   - https://github.com/home-assistant/operating-system/issues

2. **查看官方文档**:
   - https://developers.home-assistant.io/docs/operating-system

3. **社区求助**:
   - Home Assistant 论坛
   - Reddit r/homeassistant

### 5.5 编译成功后的验证

1. **检查镜像文件**:
   ```bash
   ls -lh output/images/haos_rpi5-64-17.1.img.xz
   # 压缩后约 300MB-600MB
   ```

2. **验证分区表**（需先解压）:
   ```bash
   xz -dk output/images/haos_rpi5-64-17.1.img.xz
   fdisk -l output/images/haos_rpi5-64-17.1.img
   # 应该看到 8 个分区
   ```

3. **检查 RAUC 包**:
   ```bash
   ls -lh output/images/haos_rpi5-64-17.1.raucb
   # 应该约 500MB-1GB
   ```

4. **测试启动**:
   - 烧录到 SD 卡
   - 插入树莓派 5
   - 连接网络和显示器
   - 首次启动需要 5-10 分钟初始化
   - 访问 `http://homeassistant.local:8123`

---

## 附录

### A. 参考资源

- **Home Assistant OS 官方仓库**: https://github.com/home-assistant/operating-system
- **Buildroot 官方文档**: https://buildroot.org/docs.html
- **Home Assistant 开发者文档**: https://developers.home-assistant.io/docs/operating-system
- **GitHub Tarball 哈希问题讨论**:
  - https://github.com/community/community/discussions/45830
  - https://github.com/orgs/community/discussions/46034

### B. 版本信息

- **编译日期**: 2026-02-14
- **HAOS 版本**: 17.1
- **Buildroot 版本**: 2025.02.10 (2025.02.x-haos 分支)
- **Linux 内核**: 6.6.x (具体版本见配置)
- **目标平台**: Raspberry Pi 5 (64-bit)

### C. 文件清单

编译成功后，`output/images/` 目录包含以下文件：

```
output/images/
├── haos_rpi5-64-17.1.img.xz       # xz 压缩磁盘镜像（用于首次安装，使用 balenaEtcher 烧录）
├── haos_rpi5-64-17.1.raucb        # RAUC 更新包（用于 OTA 更新）
├── boot.vfat                      # 启动分区镜像
├── kernel.img                     # 内核镜像（SquashFS）
├── rootfs.erofs                   # 根文件系统（EROFS）
├── overlay.ext4                   # 覆盖层分区
├── data.ext4                      # 数据分区
└── Image                          # 原始内核镜像
```

### D. 故障排查流程图

```
编译失败
    │
    ├─ "No rule to make target"
    │   └─> 检查子模块是否初始化
    │
    ├─ "Permission denied"
    │   ├─> 检查是否用 root 运行
    │   └─> 检查目录权限
    │
    ├─ "command not found"
    │   └─> 安装缺失的工具
    │
    ├─ "wrong sha256 hash"
    │   ├─> 重试 2-3 次
    │   └─> 更新哈希值
    │
    └─ 其他错误
        ├─> 查看完整错误日志
        ├─> 搜索 GitHub Issues
        └─> 社区求助
```

---

**文档结束**

> 本文档记录了 2026-02-14 编译 Home Assistant OS 17.1 for Raspberry Pi 5 的完整过程。
> 如有问题或建议，欢迎反馈。

