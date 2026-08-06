# Buildroot make 命令参考

> 日期：2026-03-03
> Buildroot 版本：2025.02.10（`buildroot/Makefile:95`）
> 适用：HAOS 仓库，在构建容器内执行

所有构建在 Docker 容器内进行。首先进入构建环境：
```bash
./scripts/enter.sh
```

---

## 1. 前置概念：stamp 文件机制

Buildroot 用 stamp 文件记录每个包的构建进度，位于 `output/build/<pkg>/`。stamp 文件存在即跳过该步骤，**不检测源文件变化**。这是所有重建行为的根本原因——修改了源文件后，必须手动删除对应 stamp 才能触发重新执行。

普通包（从 tarball 构建）的完整 stamp 序列：

```
.stamp_downloaded          ← 源码已下载到 dl/
.stamp_extracted           ← 已解压到 output/build/<pkg>/
.stamp_patched             ← 补丁已应用
.stamp_configured          ← 已运行 configure
.stamp_built               ← 已编译
.stamp_staging_installed   ← 已安装到 output/staging/（库、头文件）
.stamp_target_installed    ← 已安装到 output/target/（运行时文件）
.stamp_images_installed    ← 已安装到 output/images/（固件类）
.stamp_host_installed      ← 已安装到 output/host/（宿主工具）
.stamp_installed           ← 以上安装步骤完成后的聚合标记
```

两种特殊情况（不影响日常使用，仅备注）：
- 使用 `OVERRIDE_SRCDIR` 时，`.stamp_extracted` 和 `.stamp_patched` 替换为 `.stamp_rsynced`
- 预构建外部工具链有额外的 `.stamp_actual_downloaded`

源码：`buildroot/package/pkg-generic.mk:174-387`

---

## 2. HAOS 顶层命令

HAOS 仓库的 `Makefile` 封装了 Buildroot，提供板级目标选择和命令透传。

### make \<target\>

配置并构建指定板级目标。等价于 `make <target>-config && make`。

可用目标（来自 `buildroot-external/configs/*_defconfig`）：
```
generic_x86_64          generic_aarch64         ova
rpi3_64  rpi4_64  rpi5_64
odroid_c2  odroid_c4  odroid_m1  odroid_m1s  odroid_n2
khadas_vim3             yellow                  green
orangepi3b              rk3528_tvbox_x88pro13
```

源码：`Makefile:54-56`

### make \<target\>-config

仅配置 Buildroot，不执行构建。加载 `buildroot-external/configs/<target>_defconfig` 生成 `output/.config`。

**切换目标警告**：如果 `output/.config` 已存在且 `BR2_DEFCONFIG` 不匹配，会警告 10 秒后继续（不会自动清理）。正确做法是先执行 `make distclean`。

源码：`Makefile:44-52`

### make（无参数）

继续构建当前已配置的目标。跳过已有 stamp 的步骤，直接执行到 `world` 目标（生成最终镜像）。

源码：`Makefile:41-42`

### make help

显示 HAOS 顶层帮助（板级目标列表）。

源码：`Makefile:61-67`

### make buildroot-help

显示 Buildroot 完整帮助（包含本文档后续章节的所有命令）。

源码：`Makefile:58-59`

### .DEFAULT 回退规则

任何未在 HAOS `Makefile` 定义的目标（如 `make linux-dirclean`、`make menuconfig`）会自动透传给 Buildroot。

源码：`Makefile:36-38`

---

## 3. 全局清理命令

### make distclean

删除整个 `output/` 目录（包含 `.config`），等同于全新构建。

**精确删除内容**（`buildroot/Makefile:1121-1126`）：
- `output/` 目录（仅当 `O` 为默认值 `output` 时）
- `buildroot/dl/`（下载缓存，**注意：HAOS 实际使用 `/cache/dl`，不受影响**）
- `output/.config` 及临时文件（`.config.old`、`..config.tmp`）
- `output/.auto.deps`（依赖缓存）
- `output/.br2-external.*`（BR2_EXTERNAL 标记文件）

**不删除内容**：
- `/cache/dl/`（HAOS 的实际下载缓存，通过 Docker 挂载）
- `/cache/cc/`（ccache 编译缓存）

**必须使用场景**：切换构建目标（如从 `orangepi3b` 切换到 `rk3528_tvbox_x88pro13`）。

源码：`buildroot/Makefile:1120-1126`

### make clean

删除所有构建产物，但保留 `.config`。适用于同一目标的完全重建。

**删除内容**（`buildroot/Makefile:1115-1118`）：
- `output/build/`（所有包的源码和编译产物）
- `output/target/`（根文件系统）
- `output/host/`（宿主工具链）
- `output/images/`（最终镜像）
- `output/staging/`（库和头文件）
- `output/legal-info/`（许可证信息）
- `output/graphs/`（依赖图）
- `output/per-package/`（per-package 隔离目录）

源码：`buildroot/Makefile:1114-1118`

---

## 4. 配置命令

这些命令修改 `output/.config`，不触发编译。在 HAOS 工作流中通过 `.DEFAULT` 规则透传给 Buildroot。

### 交互式配置

| 命令 | 界面 | 依赖 |
|------|------|------|
| `make menuconfig` | curses（终端） | ncurses |
| `make nconfig` | ncurses（增强版） | ncurses |
| `make xconfig` | Qt 图形界面 | Qt 开发库 |
| `make gconfig` | GTK 图形界面 | GTK+ 开发库 |

**注意**：修改后需手动执行 `make savedefconfig` 才能保存到 defconfig 文件。

源码：`buildroot/Makefile:986-995`

### 非交互式配置

| 命令 | 作用 | 使用场景 |
|------|------|----------|
| `make oldconfig` | 解析 `.config` 中未定义的符号，逐个询问 | 升级 Buildroot 版本后 |
| `make syncconfig` | 同 `oldconfig`，但静默执行并更新依赖 | 自动化脚本 |
| `make olddefconfig` | 同 `syncconfig`，新符号使用默认值 | CI 构建 |
| `make randconfig` | 随机生成配置 | 测试 Buildroot |
| `make allyesconfig` | 所有选项设为 yes | 测试 Buildroot |
| `make allnoconfig` | 所有选项设为 no | 测试 Buildroot |
| `make alldefconfig` | 所有选项使用默认值 | 测试 Buildroot |

源码：`buildroot/Makefile:1006-1024`

**HAOS 不使用场景**：`randconfig`、`allyesconfig` 等批量配置命令仅用于测试 Buildroot 本身，不用于 HAOS 开发。

### defconfig 管理

| 命令 | 作用 |
|------|------|
| `make savedefconfig` | 保存当前 `.config` 为最小化 defconfig |
| `make update-defconfig` | 同 `savedefconfig`（别名） |

默认保存到 `BR2_DEFCONFIG` 指定的路径（即 `buildroot-external/configs/<target>_defconfig`）。

源码：`buildroot/Makefile:1037-1044`

---

## 5. 包级构建流程命令

所有 `<pkg>-xxx` 命令通过 `.DEFAULT` 规则透传给 Buildroot。`<pkg>` 为小写包名（如 `linux`、`hassio`、`uboot`）。

### 构建流程类（按 stamp 顺序）

| 命令 | 执行到的步骤 | 创建的 stamp | 依赖 |
|------|-------------|-------------|------|
| `make <pkg>-source` | 下载源码 | `.stamp_downloaded` | 下载依赖包 |
| `make <pkg>-extract` | 解压源码 | `.stamp_extracted` | `-source` |
| `make <pkg>-patch` | 应用补丁 | `.stamp_patched` | `-extract` |
| `make <pkg>-configure` | 配置 | `.stamp_configured` | `-patch` + 所有依赖包 |
| `make <pkg>-build` | 编译 | `.stamp_built` | `-configure` |
| `make <pkg>-install-staging` | 安装到 staging | `.stamp_staging_installed` | `-build` |
| `make <pkg>-install-target` | 安装到 target | `.stamp_target_installed` | `-build` |
| `make <pkg>-install-images` | 安装到 images | `.stamp_images_installed` | `-build` |
| `make <pkg>-install-host` | 安装到 host | `.stamp_host_installed` | `-build` |
| `make <pkg>` | 完整构建 | `.stamp_installed` | 以上所有 |

源码：`buildroot/package/pkg-generic.mk:920-933`、`952-959`

### 清理与重建类

#### make \<pkg\>-reinstall

删除所有安装相关 stamp，从 install 步骤重新执行。

**删除的 stamp**：
- `.stamp_installed`
- `.stamp_target_installed`
- `.stamp_staging_installed`
- `.stamp_images_installed`
- `.stamp_host_installed`

**适用场景**：安装脚本有 bug 被修复，但编译结果不变。

源码：`buildroot/package/pkg-generic.mk:1046-1056`

#### make \<pkg\>-rebuild

在 `reinstall` 基础上额外删除 `.stamp_built`，从编译步骤重新执行。

**适用场景**：修改了包的源码或编译参数。

源码：`buildroot/package/pkg-generic.mk:1058-1061`

#### make \<pkg\>-reconfigure

在 `rebuild` 基础上额外删除 `.stamp_configured`，从配置步骤重新执行。

**适用场景**：修改了包的 configure 参数或内核配置片段（`kernel.config`）。

源码：`buildroot/package/pkg-generic.mk:1063-1066`

#### make \<pkg\>-dirclean

删除整个 `output/build/<pkg>/` 目录，从解压步骤重新开始。

**适用场景**：
- 修改了补丁文件（`patches/linux/*.patch`）
- 添加了板级覆盖文件（`board/<board>/patches/<pkg>/`）
- 包的构建状态损坏

源码：`buildroot/package/pkg-generic.mk:1044`、`390-392`

### 清理命令对比

| 命令 | 删除的 stamp | 从哪步重新开始 | 典型场景 |
|------|-------------|---------------|----------|
| `<pkg>-reinstall` | install 相关 | install | 修改安装脚本 |
| `<pkg>-rebuild` | built + install 相关 | build | 修改源码 |
| `<pkg>-reconfigure` | configured + built + install 相关 | configure | 修改配置参数 |
| `<pkg>-dirclean` | 全部（删除整个目录） | extract | 修改补丁/覆盖文件 |

---

## 6. 信息与分析命令

### 全局信息命令

| 命令 | 作用 | 输出位置 |
|------|------|----------|
| `make show-targets` | 列出所有包名和 rootfs 目标 | 标准输出 |
| `make show-build-order` | 显示包的构建顺序（按依赖排序） | 标准输出 |
| `make show-info` | 生成所有包的元数据（JSON 格式） | 标准输出 |
| `make pkg-stats` | 生成包统计信息（JSON + HTML） | `output/pkg-stats.json`<br>`output/pkg-stats.html` |
| `make legal-info` | 收集所有包的许可证信息 | `output/legal-info/` |
| `make source` | 下载所有包的源码（用于离线构建） | `dl/` |
| `make external-deps` | 列出所有外部依赖（去重排序） | 标准输出 |

源码：`buildroot/Makefile:837-876`、`940-946`

### 图形化分析命令

**依赖**：需要安装 `graphviz`（提供 `dot` 命令）。

| 命令 | 作用 | 输出位置 |
|------|------|----------|
| `make graph-build` | 生成构建时间统计图（直方图、饼图、时间线） | `output/graphs/build.hist-*.svg`<br>`output/graphs/build.pie-*.svg`<br>`output/graphs/build.timeline.svg` |
| `make graph-depends` | 生成完整依赖关系图 | `output/graphs/graph-depends.svg` |
| `make graph-size` | 生成文件系统大小统计 | `output/graphs/graph-size.svg`<br>`output/graphs/file-size-stats.csv`<br>`output/graphs/package-size-stats.csv` |

源码：`buildroot/Makefile:881-918`

### 包级信息命令

| 命令 | 作用 | 输出 |
|------|------|------|
| `make <pkg>-show-version` | 显示包版本 | 标准输出 |
| `make <pkg>-show-depends` | 显示直接依赖 | 标准输出 |
| `make <pkg>-show-recursive-depends` | 显示递归依赖（完整依赖树） | 标准输出 |
| `make <pkg>-show-rdepends` | 显示反向依赖（哪些包依赖它） | 标准输出 |
| `make <pkg>-show-recursive-rdepends` | 显示递归反向依赖 | 标准输出 |
| `make <pkg>-show-build-order` | 显示该包的构建顺序 | 标准输出 |
| `make <pkg>-show-info` | 显示包的元数据（JSON 格式） | 标准输出 |

源码：`buildroot/package/pkg-generic.mk:1003-1024`

### 包级图形化命令

| 命令 | 作用 | 输出位置 |
|------|------|----------|
| `make <pkg>-graph-depends` | 生成该包的正向依赖图 | `output/graphs/<pkg>-graph-depends.svg` |
| `make <pkg>-graph-rdepends` | 生成该包的反向依赖图 | `output/graphs/<pkg>-graph-rdepends.svg` |
| `make <pkg>-graph-both-depends` | 生成双向依赖图 | `output/graphs/<pkg>-graph-both-depends.svg` |

源码：`buildroot/package/pkg-generic.mk:1026-1033`

---

## 7. 不适用目标：toolchain 与 sdk

Buildroot 提供以下目标用于独立构建工具链：

| 命令 | 作用 |
|------|------|
| `make toolchain` | 仅构建交叉编译工具链（不构建包） |
| `make sdk` | 构建可重定位的 SDK tarball（包含工具链和 sysroot） |

源码：`buildroot/Makefile:954-955`、`599-615`

**HAOS 不使用原因**：

1. **工具链已集成到 world 构建**：执行 `make <target>` 时，工具链作为依赖自动构建，无需单独编译。

2. **SDK 的使用场景不适用**：SDK 用于在 Buildroot 外部开发包（在宿主机上独立交叉编译），但 HAOS 的开发流程是：
   - 修改 `buildroot-external/package/<pkg>/` 中的包定义
   - 在构建容器内执行 `make <pkg>-rebuild`
   - 所有编译都在统一的 Buildroot 环境中进行

3. **容器化构建环境**：HAOS 使用 Docker 容器（`./scripts/enter.sh`）提供一致的构建环境，不需要导出 SDK 到宿主机。

---

## 8. 构建变量

通过命令行参数控制构建行为。

### 通用变量

| 变量 | 作用 | 示例 |
|------|------|------|
| `V=0` | 静默构建（默认） | `make V=0` |
| `V=1` | 详细输出（显示完整命令） | `make V=1` |
| `O=dir` | 指定输出目录（相对于仓库根目录） | `make O=output_rk3528 rk3528_tvbox_x88pro13` |

**注意**：HAOS `Makefile` 会自动将 `O` 转换为绝对路径（`Makefile:11-15`）。例如 `O=output_rk3528` 实际为 `<repo>/output_rk3528/`。

源码：`buildroot/Makefile:1210-1211`、`Makefile:10-15`

### 图形化输出变量

| 变量 | 作用 | 默认值 |
|------|------|--------|
| `BR_GRAPH_OUT` | 图形输出格式（pdf/png/svg） | `pdf` |
| `BR2_GRAPH_ALT` | 使用备用配色方案 | 未设置 |
| `BR2_GRAPH_DEPS_OPTS` | 传递给 `graph-depends` 的额外参数 | 空 |
| `BR2_GRAPH_DOT_OPTS` | 传递给 `dot` 的额外参数 | 空 |
| `BR2_GRAPH_SIZE_OPTS` | 传递给 `size-stats` 的额外参数 | 空 |

源码：`buildroot/Makefile:881-918`

### 变量调试

| 命令 | 作用 | 示例 |
|------|------|------|
| `make printvars VARS=<pattern>` | 打印匹配模式的变量（文本格式） | `make printvars VARS=BR2_LINUX%` |
| `make show-vars VARS=<pattern>` | 打印匹配模式的变量（JSON 格式） | `make show-vars VARS=BR2_LINUX%` |

**注意**：`printvars` 必须指定 `VARS` 参数，否则报错。`show-vars` 的 `VARS` 可选（默认 `%` 匹配所有）。

源码：`buildroot/Makefile:1075-1109`

---

## 9. 场景速查表

| 改了什么 | 需要执行 | 原因 |
|----------|----------|------|
| **切换构建目标**（如 orangepi3b → x88pro13） | `make distclean && make rk3528_tvbox_x88pro13` | 不同目标的 output 内容不兼容 |
| **rootfs-overlay 下的文件** | `make` | overlay 在 target-finalize 阶段通过 rsync 复制，无 stamp 文件，每次构建都执行（`buildroot/Makefile:798-800`） |
| **package/\<pkg\>/ 下的脚本**（如 `hassio.mk`） | `make <pkg>-dirclean && make` | 包脚本变化不触发 stamp 失效 |
| **内核补丁**（`patches/linux/*.patch`） | `make linux-dirclean && make` | 补丁在 `.stamp_patched` 阶段应用，需删除源码目录重新解压 |
| **板级补丁/覆盖文件**（`board/<board>/patches/<pkg>/`） | `make <pkg>-dirclean && make` | 同上，补丁机制适用于所有包 |
| **内核配置片段**（`kernel.config`） | `make linux-reconfigure && make` | 配置片段在 configure 阶段合并 |
| **defconfig 文件**（`configs/*_defconfig`） | `make <target>-config && make` | defconfig 变化不自动同步到 `.config` |
| **U-Boot 补丁或配置** | `make uboot-dirclean && make` | 同内核补丁机制 |
| **board/meta 文件**（版本号等） | `make` | post-build.sh 每次读取，无需清理 |
| **修改包源码后想快速测试** | `make <pkg>-rebuild && make` | 仅重新编译和安装，跳过配置 |
| **修改包的 configure 参数** | `make <pkg>-reconfigure && make` | 从配置步骤重新执行 |
| **包构建状态损坏** | `make <pkg>-dirclean && make` | 删除整个包目录，从解压重新开始 |

---

**文档版本**：v2.0（2026-03-03）
**基于源码**：Buildroot 2025.02.10，HAOS commit `f8e29420b`
