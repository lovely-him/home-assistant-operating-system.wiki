# 第02章：Buildroot 与 BR2_EXTERNAL 机制

> **前置阅读**：[第01章](rock3c-01-haos-and-rock3c-overview)  
> **下一章**：[03_defconfig_analysis.md](rock3c-03-defconfig-analysis)

---

## 1. Buildroot 是什么

Buildroot 是一个自动化的嵌入式 Linux 构建系统。它通过 **Makefile + Kconfig** 协同工作，能够从源码交叉编译出一套完整的嵌入式 Linux 系统，包括：工具链、内核、bootloader、根文件系统及其中的所有软件包。

### 1.1 构建系统的核心问题

嵌入式开发面临一个基本问题：目标硬件（ARM64）与开发机（x86-64）架构不同。不能直接在开发机上编译嵌入式系统，需要"交叉编译"——使用能在 x86 上运行、但输出 ARM64 代码的交叉编译器。

Buildroot 自动处理：
1. 构建交叉编译工具链（`aarch64-buildroot-linux-gnu-gcc`）
2. 使用该工具链依次编译所有软件包
3. 将软件包安装到临时 `target/` 目录（模拟目标根文件系统）
4. 打包生成内核镜像、根文件系统镜像、磁盘镜像

### 1.2 构建系统的三个目录

Buildroot 区分三种输出目录（均在 `output/` 下）：

| 目录 | 作用 | 例子 |
|------|------|------|
| `output/host/` | 运行在开发机上的工具（交叉编译器、genimage、mkfs 等） | `host/bin/aarch64-buildroot-linux-gnu-gcc` |
| `output/target/` | 目标系统的根文件系统（将打包进最终镜像） | `target/usr/bin/bluetoothctl` |
| `output/build/` | 各软件包的解压源码及构建中间文件 | `build/linux-6.12.67/` |

---

## 2. 为什么不直接修改 `buildroot/` 目录

仓库中有一个 `buildroot/` 目录，它是 Buildroot 上游代码的 **Git 子模块**：

```bash
git submodule update --init   # 初始化时必须先执行这条命令
```

子模块固定在上游某个提交。如果直接在 `buildroot/` 内添加板级配置文件或自定义包，会带来以下问题：
- **难以升级**：更新 Buildroot 版本时会产生冲突
- **污染上游**：与上游代码混在一起，无法清晰区分哪些是你的修改
- **无法复用**：其他项目无法单独使用你的板级配置

Buildroot 为此提供了 **BR2_EXTERNAL** 机制，让所有定制内容放在主树之外。

---

## 3. BR2_EXTERNAL 机制原理

BR2_EXTERNAL 允许你指定一个"外部目录"，Buildroot 在构建时会把这个目录和主树合并起来处理。

在本仓库中，外部目录是 `buildroot-external/`，通过 `Makefile` 传入：

```makefile
# Makefile（仓库根目录）
BR2_EXTERNAL := $(CURDIR)/buildroot-external
```

Buildroot 读取 BR2_EXTERNAL 时，先找这个目录下的三个强制文件：

### 3.1 `external.desc` — 定义变量名前缀

文件路径：`buildroot-external/external.desc`

```
name: HASSOS
desc: HassOS Buildroot tree
```

`name: HASSOS` 这一行决定了一个关键变量名：

```
BR2_EXTERNAL_HAOS_PATH = /path/to/buildroot-external
```

在 `defconfig`、`Makefile` 和各 `.mk` 文件中，凡是看到 `$(BR2_EXTERNAL_HAOS_PATH)` 的地方，Buildroot 都会把它替换为 `buildroot-external/` 的绝对路径。这就是为什么 defconfig 里可以写：

```
BR2_LINUX_KERNEL_CUSTOM_CONFIG_FILE="$(BR2_EXTERNAL_HAOS_PATH)/kernel/v6.18.y/kernel-arm64-rockchip.config"
```

**规则**：`name` 字段必须全大写字母，Buildroot 自动转为 `BR2_EXTERNAL_<NAME>_PATH`。

### 3.2 `external.mk` — 引入所有自定义包的构建规则

文件路径：`buildroot-external/external.mk`

```makefile
include $(sort $(wildcard $(BR2_EXTERNAL_HAOS_PATH)/package/*/*.mk))
```

通配符展开 `package/*/` 下的所有 `.mk` 文件并全部 include。每个 `.mk` 文件是一个软件包的构建规则，例如 `package/aic8800/aic8800.mk`。

### 3.3 `Config.in` — 将自定义包加入 menuconfig 菜单

文件路径：`buildroot-external/Config.in`

```kconfig
source "$BR2_EXTERNAL_HAOS_PATH/package/aic8800/Config.in"
source "$BR2_EXTERNAL_HAOS_PATH/package/hassio/Config.in"
source "$BR2_EXTERNAL_HAOS_PATH/package/os-agent/Config.in"
# ... 其他自定义包
```

每行 `source` 引入一个包的 Kconfig 配置，使其出现在 `make menuconfig` 的菜单中，并定义 `BR2_PACKAGE_AIC8800` 等布尔选项。

---

## 4. `buildroot-external/` 目录结构与各子目录职责

```
buildroot-external/
├── external.desc          ← 必须：定义 BR2_EXTERNAL 变量名
├── external.mk            ← 必须：引入所有自定义包 .mk 文件
├── Config.in              ← 必须：引入所有自定义包 Config.in
├── meta                   ← HAOS 全局版本号（VERSION_MAJOR=17, VERSION_MINOR=1）
├── busybox.config         ← busybox 工具集的功能选择配置
│
├── configs/               ← 各板子的 defconfig 文件（构建入口）
│   ├── rk3566_rock3c_defconfig
│   └── rk3566_orangepi3b_defconfig, rpi5_64_defconfig …
│
├── board/                 ← 板级特定文件，每块板子一个子目录
│   └── radxa/rock3c/      ← Rock3C 专用文件
│       ├── meta           ← 板级参数（BOARD_ID、DISK_SIZE、BOOTLOADER …）
│       ├── kernel.config  ← 板级内核配置碎片
│       ├── uboot-boot.ush ← U-Boot 启动脚本源文件
│       ├── haos-hook.sh ← 板级构建钩子（pre/post image）
│       └── …
│
├── bootloader/            ← U-Boot 通用配置片段（所有 U-Boot 板子共享）
│   └── uboot.config
│
├── kernel/                ← 内核配置碎片（按内核版本分目录）
│   └── v6.18.y/
│       ├── kernel-arm64-rockchip.config  ← 基础配置（Rockchip aarch64）
│       ├── haos.config                 ← HAOS 系统级需求
│       ├── docker.config                 ← Docker 容器需求
│       ├── device-support.config         ← 通用外设驱动
│       └── device-support-wireless.config ← USB/SDIO 无线驱动
│
├── genimage/              ← 磁盘镜像生成配置模板（多 .cfg 文件嵌套）
│   ├── genimage.cfg       ← 主入口模板
│   ├── images-os.cfg      ← 各 OS 分区镜像定义
│   ├── partitions-os-hybrid.cfg ← hybrid 分区布局
│   └── …
│
├── ota/                   ← RAUC OTA 更新配置
│   ├── system.conf.gtpl   ← RAUC 系统配置（Go 模板）
│   ├── manifest.raucm.gtpl ← RAUC bundle 清单（Go 模板）
│   └── rauc-hook          ← 安装钩子脚本
│
├── package/               ← 自定义软件包
│   ├── aic8800/           ← AIC8800 WiFi/BT 驱动（本次移植新增）
│   ├── hassio/            ← Home Assistant 容器化组件
│   ├── os-agent/          ← HA OS Agent（DBus 服务）
│   └── …
│
├── patches/               ← 上游 Buildroot 包的补丁（优先级高于包内补丁）
│
├── rootfs-overlay/        ← 覆盖到 target/ 根文件系统的文件树
│   ├── etc/               ← 配置文件覆盖
│   ├── mnt/               ← 挂载点目录
│   ├── root/              ← root 用户主目录内容
│   └── usr/               ← 用户空间覆盖文件
│
└── scripts/               ← 核心构建脚本
    ├── post-build.sh       ← rootfs 构建完成后处理
    ├── post-image.sh       ← 镜像生成脚本
    ├── hdd-image.sh        ← genimage 调用封装
    ├── rootfs-layer.sh     ← rootfs 结构处理函数库
    └── …
```

---

## 5. 构建触发路径

执行 `make rk3566_rock3c` 时，Buildroot 的处理路径：

```
make rk3566_rock3c
  → 加载 configs/rk3566_rock3c_defconfig（通过 BR2_EXTERNAL 扫描到）
  → 读取所有配置选项（BR2_PACKAGE_AIC8800=y 等）
  → 根据 Config.in 确认包依赖关系
  → 根据 external.mk 获取包构建规则（aic8800.mk）
  → 执行构建：工具链 → 内核 → U-Boot → 各软件包 → rootfs
  → 调用 BR2_ROOTFS_POST_BUILD_SCRIPT（post-build.sh）
  → 调用 BR2_ROOTFS_POST_IMAGE_SCRIPT（post-image.sh）
  → 生成 output/images/haos_rk3566-rock3c-17.1.img.xz
```

理解这条路径，就掌握了 HAOS 构建系统的骨架。后续章节将逐一展开每个环节。

---

> **下一章**：[第03章 — defconfig 完整解析](rock3c-03-defconfig-analysis)
