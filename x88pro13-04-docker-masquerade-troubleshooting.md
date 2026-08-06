# Docker启动失败MASQUERADE问题排查与修复

## 1. 问题现象

### 1.1 错误日志

在 RK3528 X88Pro13 板子上，HAOS 启动时 Docker 服务无法启动，系统进入重启循环。

```
[FAILED] Failed to start Docker Application Container Engine.
```

查看详细日志：

```bash
# journalctl -u docker.service -b --no-pager
Jun 25 17:22:48 homeassistant dockerd[498]: failed to start daemon: Error initializing network controller: error creating default "bridge" network: Failed to Setup IP tables: Unable to enable NAT rule:  (iptables failed: iptables --wait -t nat -I POSTROUTING -s 172.30.232.0/23 ! -o docker0 -j MASQUERADE: Warning: Extension MASQUERADE revision 0 not supported, missing kernel module?
Jun 25 17:22:48 homeassistant dockerd[498]: iptables v1.8.11 (nf_tables):  RULE_INSERT failed (No such file or directory): rule in chain POSTROUTING
Jun 25 17:22:48 homeassistant dockerd[498]:  (exit status 4))
```

### 1.2 关键错误信息

- `Extension MASQUERADE revision 0 not supported, missing kernel module?`
- `iptables v1.8.11 (nf_tables): RULE_INSERT failed (No such file or directory)`
- iptables 命令执行失败，退出码 4

### 1.3 系统环境

- 板子：RK3528 X88Pro13 TV Box
- 系统：Home Assistant Operating System (HAOS)
- 内核版本：6.18.13
- iptables 版本：1.8.11 (nf_tables)
- iptables 后端：iptables-nft（通过 `BR2_PACKAGE_IPTABLES_NFTABLES=y` 配置）

## 2. 排查过程与碰壁经历

### 2.1 第一次尝试：修改全局配置（错误方向）

#### 尝试的操作

看到错误信息提示 "missing kernel module"，首先检查了内核配置：

```bash
grep "CONFIG_NF_NAT_MASQUERADE\|CONFIG_IP_NF_TARGET_MASQUERADE" output/build/linux-6.18.13/.config
```

发现：
- `CONFIG_NF_NAT_MASQUERADE=y` ✓
- `CONFIG_IP_NF_TARGET_MASQUERADE` 不存在

查看 docker.config：

```bash
grep MASQUERADE buildroot-external/kernel/v6.12.y/docker.config
# CONFIG_IP_NF_TARGET_MASQUERADE=y
```

尝试在全局 `buildroot-external/kernel/v6.12.y/docker.config` 中添加 `CONFIG_NETFILTER_XT_TARGET_MASQUERADE=y`。

#### 为什么错误

用户指出：**"你不应该直接修改板级支持文件夹外的内容，因为 HAOS 本身是能运行的"**

关键认识：
- HAOS 在 OrangePi3B 等其他板子上能正常运行
- 问题应该在 X88Pro13 板级配置的差异上
- 不应该修改全局配置文件

#### 教训

不要修改 `buildroot-external/board/` 之外的全局配置，问题应该在板级差异上。

### 2.2 第二次尝试：手动加载模块（治标不治本）

#### 尝试的操作

怀疑是 nftables 模块未加载，创建了模块加载配置文件：

```bash
# buildroot-external/board/rk3528_tvbox_x88pro13/rootfs-overlay/etc/modules-load.d/nftables.conf
nf_tables
nft_chain_nat
nft_masq
nft_nat
```

#### 验证结果

在 X88Pro13 上手动加载模块：

```bash
# modprobe nf_tables nft_chain_nat nft_masq nft_nat
# lsmod | grep -E "nft|nf_nat"
nft_nat                12288  0
nft_masq               12288  0
nft_chain_nat          12288  4
nft_compat             16384  4
nf_tables             262144  36 nft_compat,nft_nat,nft_masq,nft_chain_nat
```

模块加载成功，但 Docker 仍然启动失败，手动执行 iptables 命令也失败：

```bash
# iptables -t nat -A POSTROUTING -s 172.30.232.0/23 ! -o docker0 -j MASQUERADE
Warning: Extension MASQUERADE revision 0 not supported, missing kernel module?
iptables v1.8.11 (nf_tables):  RULE_INSERT failed (No such file or directory): rule in chain POSTROUTING
```

#### 对比 OrangePi3B

检查 OrangePi3B（工作正常的板子）：

```bash
# systemctl status systemd-modules-load.service
○ systemd-modules-load.service - Load Kernel Modules
     Active: inactive (dead)
  Condition: start condition unmet
```

OrangePi3B 上 systemd-modules-load.service 是 inactive 的，所有 modules-load.d 目录都是空的，但 Docker 正常工作。

#### 为什么无效

- OrangePi3B 没有 modules-load.d 配置也能正常工作
- 内核会按需自动加载模块
- 即使手动加载了所有 nftables 模块，iptables 仍然报错

#### 教训

手动加载模块不是根本解决方案，问题在内核配置层面。

### 2.3 第三次尝试：深入分析依赖链（接近真相）

#### 追踪内核配置依赖

检查 `CONFIG_IP_NF_TARGET_MASQUERADE` 在 6.18 内核中的定义：

```bash
grep -A 15 "config IP_NF_TARGET_MASQUERADE" output/build/linux-6.18.13/net/ipv4/netfilter/Kconfig
```

```kconfig
config IP_NF_TARGET_MASQUERADE
	tristate "MASQUERADE target support"
	select NETFILTER_XT_TARGET_MASQUERADE
	help
	  This is a backwards-compat option for the user's convenience
	  (e.g. when running oldconfig). It selects NETFILTER_XT_TARGET_MASQUERADE.
```

发现 `CONFIG_IP_NF_TARGET_MASQUERADE` 在 6.18 内核中变成了**向后兼容选项**，它会自动选择 `NETFILTER_XT_TARGET_MASQUERADE`。

但为什么 docker.config 中的 `CONFIG_IP_NF_TARGET_MASQUERADE=y` 没有生效？

继续追踪依赖：

```bash
grep -B 5 "config IP_NF_TARGET_MASQUERADE" output/build/linux-6.18.13/net/ipv4/netfilter/Kconfig
```

```kconfig
if IP_NF_NAT

config IP_NF_TARGET_MASQUERADE
```

`CONFIG_IP_NF_TARGET_MASQUERADE` 在 `if IP_NF_NAT` 块内，检查 `CONFIG_IP_NF_NAT`：

```bash
grep "CONFIG_IP_NF_NAT" output/build/linux-6.18.13/.config
# 无输出，说明未启用
```

继续追踪 `CONFIG_IP_NF_NAT` 的依赖：

```bash
grep -A 10 "config IP_NF_NAT" output/build/linux-6.18.13/net/ipv4/netfilter/Kconfig
```

```kconfig
config IP_NF_NAT
	tristate "iptables NAT support"
	depends on NF_CONNTRACK
	depends on IP_NF_IPTABLES_LEGACY
	default m if NETFILTER_ADVANCED=n
	select NF_NAT
	select NETFILTER_XT_NAT
```

关键发现：`CONFIG_IP_NF_NAT` 依赖于 `CONFIG_IP_NF_IPTABLES_LEGACY`。

检查 `CONFIG_IP_NF_IPTABLES_LEGACY`：

```bash
grep "CONFIG_IP_NF_IPTABLES_LEGACY" output/build/linux-6.18.13/.config
# 无输出
```

继续追踪：

```bash
grep -A 10 "config IP_NF_IPTABLES_LEGACY" output/build/linux-6.18.13/net/ipv4/netfilter/Kconfig
```

```kconfig
config IP_NF_IPTABLES_LEGACY
	tristate "Legacy IP tables support"
	depends on NETFILTER_XTABLES_LEGACY
	depends on NETFILTER_XTABLES
	default	m if NETFILTER_XTABLES_LEGACY
```

最终找到根源：

```bash
grep "CONFIG_NETFILTER_XTABLES_LEGACY" output/build/linux-6.18.13/.config
# CONFIG_NETFILTER_XTABLES_LEGACY is not set
```

#### 完整依赖链

```
CONFIG_IP_NF_TARGET_MASQUERADE (docker.config 中要求)
  ↓ 依赖
CONFIG_IP_NF_NAT
  ↓ 依赖
CONFIG_IP_NF_IPTABLES_LEGACY
  ↓ 依赖
CONFIG_NETFILTER_XTABLES_LEGACY (未启用 ❌)
```

#### 关键认识

X88Pro13 使用的是 **iptables-nft**（iptables over nftables），配置中有：

```bash
grep "BR2_PACKAGE_IPTABLES" buildroot-external/configs/rk3528_tvbox_x88pro13_defconfig
# BR2_PACKAGE_IPTABLES_NFTABLES=y
```

而 `CONFIG_NETFILTER_XTABLES_LEGACY` 是给**传统 iptables** 用的，与 iptables-nft 冲突。

### 2.4 转折点：系统性分析

用户指出：**"我们来重新梳理一下问题和线索，不要'头痛医头脚痛医脚'"**

#### 对比板级配置差异

```bash
diff buildroot-external/configs/orangepi3b_defconfig \
     buildroot-external/configs/rk3528_tvbox_x88pro13_defconfig
```

关键差异：

```diff
< BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE="6.12.67"
---
> BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE="6.18.13"
```

**重大发现**：X88Pro13 使用 6.18.13 内核，而 OrangePi3B 使用 6.12.67。

检查所有板子的内核版本：

```bash
grep "BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE" buildroot-external/configs/*_defconfig | sort -t'"' -k2 -V
```

结果：**所有板子都使用 6.12.67，只有 X88Pro13 使用 6.18.13**。

#### 内核配置目录检查

```bash
ls -la buildroot-external/kernel/
# drwxrwxr-x  3 him him 4096 Feb 13 22:59 .
# drwxrwxr-x 12 him him 4096 Feb 13 22:59 ..
# drwxrwxr-x  2 him him 4096 Feb 28 13:35 v6.12.y
```

**关键问题**：整个项目只有 `v6.12.y` 一个内核配置目录，但 X88Pro13 使用的是 6.18.13 内核。

所有 defconfig 都引用 `kernel/v6.12.y/docker.config`，包括 X88Pro13：

```bash
grep "BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES" buildroot-external/configs/rk3528_tvbox_x88pro13_defconfig
# BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES="$(BR2_EXTERNAL_HASSOS_PATH)/kernel/v6.12.y/hassos.config $(BR2_EXTERNAL_HASSOS_PATH)/kernel/v6.12.y/docker.config ..."
```

#### 关键认识

- X88Pro13 使用 6.18.13 内核，但配置片段仍指向 v6.12.y
- 内核配置选项在不同版本间发生了变化
- 6.12 的 docker.config 在 6.18 内核上部分不兼容

## 3. 根本原因分析

### 3.1 内核版本差异导致的配置不兼容

#### 所有板子的内核版本对比

```bash
grep "BR2_LINUX_KERNEL_CUSTOM_VERSION_VALUE" buildroot-external/configs/*_defconfig
```

结果：
- generic_x86_64, generic_aarch64, green, khadas_vim3, odroid_*, orangepi3b, ova, rpi*, yellow: **6.12.67**
- rk3528_tvbox_x88pro13: **6.18.13** ⚠️

#### 配置片段引用

所有板子的 defconfig 都引用相同的配置片段目录：

```
BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES="$(BR2_EXTERNAL_HASSOS_PATH)/kernel/v6.12.y/hassos.config $(BR2_EXTERNAL_HASSOS_PATH)/kernel/v6.12.y/docker.config ..."
```

但项目中只有 `kernel/v6.12.y/` 目录，没有 `kernel/v6.18.y/`。

#### 问题根源

6.18.13 内核使用 6.12.y 的配置片段，导致某些配置选项因内核版本差异而失效。

### 3.2 内核配置选项的演变

#### docker.config 中的 MASQUERADE 配置

```bash
grep MASQUERADE buildroot-external/kernel/v6.12.y/docker.config
```

```
CONFIG_IP_NF_TARGET_MASQUERADE=y
CONFIG_IP_NF_TARGET_REDIRECT=y
```

#### 6.18 内核中的实际状态

检查 docker.config 中所有 `IP_NF_*` / `IP6_NF_*` 选项在 6.18 内核中的状态：

```bash
# docker.config 中的要求
CONFIG_IP6_NF_IPTABLES=y
CONFIG_IP6_NF_FILTER=y
CONFIG_IP6_NF_MANGLE=y
CONFIG_IP6_NF_NAT=y
CONFIG_IP_NF_IPTABLES=y
CONFIG_IP_NF_FILTER=y
CONFIG_IP_NF_NAT=y
CONFIG_IP_NF_TARGET_MASQUERADE=y
CONFIG_IP_NF_TARGET_REDIRECT=y

# 6.18 内核中的实际状态
CONFIG_IP_NF_IPTABLES=y          ✓
CONFIG_IP_NF_FILTER              ✗ (NOT FOUND)
CONFIG_IP_NF_NAT                 ✗ (NOT FOUND)
CONFIG_IP_NF_TARGET_MASQUERADE   ✗ (NOT FOUND)
CONFIG_IP_NF_TARGET_REDIRECT     ✗ (NOT FOUND)
CONFIG_IP6_NF_IPTABLES=y         ✓
CONFIG_IP6_NF_FILTER             ✗ (NOT FOUND)
CONFIG_IP6_NF_MANGLE             ✗ (NOT FOUND)
CONFIG_IP6_NF_NAT                ✗ (NOT FOUND)
```

9 个选项中只有 2 个生效。

#### 6.18 内核中的选项定义变化

查看 `CONFIG_IP_NF_TARGET_MASQUERADE` 在 6.18 内核中的定义：

```bash
grep -A 6 "config IP_NF_TARGET_MASQUERADE" output/build/linux-6.18.13/net/ipv4/netfilter/Kconfig
```

```kconfig
config IP_NF_TARGET_MASQUERADE
	tristate "MASQUERADE target support"
	select NETFILTER_XT_TARGET_MASQUERADE
	help
	  This is a backwards-compat option for the user's convenience
	  (e.g. when running oldconfig). It selects NETFILTER_XT_TARGET_MASQUERADE.
```

**关键变化**：在 6.18 内核中，`CONFIG_IP_NF_TARGET_MASQUERADE` 变成了**向后兼容选项**，它会自动选择 `NETFILTER_XT_TARGET_MASQUERADE`。

但这个选项有依赖条件：

```bash
grep -B 5 "config IP_NF_TARGET_MASQUERADE" output/build/linux-6.18.13/net/ipv4/netfilter/Kconfig
```

```kconfig
if IP_NF_NAT

config IP_NF_TARGET_MASQUERADE
```

它在 `if IP_NF_NAT` 块内，而 `CONFIG_IP_NF_NAT` 的定义是：

```kconfig
config IP_NF_NAT
	tristate "iptables NAT support"
	depends on NF_CONNTRACK
	depends on IP_NF_IPTABLES_LEGACY    ← 关键依赖
	default m if NETFILTER_ADVANCED=n
	select NF_NAT
	select NETFILTER_XT_NAT
```

`CONFIG_IP_NF_NAT` 依赖于 `CONFIG_IP_NF_IPTABLES_LEGACY`，而后者的定义是：

```kconfig
config IP_NF_IPTABLES_LEGACY
	tristate "Legacy IP tables support"
	depends on NETFILTER_XTABLES_LEGACY    ← 关键依赖
	depends on NETFILTER_XTABLES
	default	m if NETFILTER_XTABLES_LEGACY
	help
	  iptables is a legacy packet classifier.
	  This is not needed if you are using iptables over nftables
	  (iptables-nft).
```

检查 `CONFIG_NETFILTER_XTABLES_LEGACY` 的状态：

```bash
grep "CONFIG_NETFILTER_XTABLES_LEGACY" output/build/linux-6.18.13/.config
# CONFIG_NETFILTER_XTABLES_LEGACY is not set
```

**未启用**，因为 HAOS 使用的是 iptables-nft，不需要传统 iptables。

### 3.3 iptables-nft 与传统 iptables 的区别

#### HAOS 的 iptables 配置

```bash
grep "BR2_PACKAGE_IPTABLES" buildroot-external/configs/rk3528_tvbox_x88pro13_defconfig
```

```
BR2_PACKAGE_IPTABLES_NFTABLES=y
BR2_PACKAGE_IPTABLES_NFTABLES_DEFAULT=y
```

HAOS 使用 **iptables-nft**（iptables over nftables），这是 iptables 的现代实现，通过 nftables 后端执行 iptables 命令。

#### 两种 iptables 实现的内核需求

**传统 iptables (iptables-legacy)**：
- 需要 `CONFIG_NETFILTER_XTABLES_LEGACY=y`
- 需要 `CONFIG_IP_NF_IPTABLES_LEGACY=y`
- 需要 `CONFIG_IP_NF_NAT=y`
- 需要 `CONFIG_IP_NF_TARGET_MASQUERADE=y`

**iptables-nft**：
- 需要 `CONFIG_NF_TABLES=m` (nftables 核心)
- 需要 `CONFIG_NETFILTER_XTABLES=y` (xtables 框架)
- 需要 `CONFIG_NF_NAT=y` (NAT 核心)
- 需要 `CONFIG_NETFILTER_XT_TARGET_MASQUERADE=y` (xt MASQUERADE 扩展)
- 需要 `CONFIG_NETFILTER_XT_TARGET_REDIRECT=y` (xt REDIRECT 扩展)

#### 6.18 内核中的实际配置

```bash
grep -E "CONFIG_NF_TABLES=|CONFIG_NETFILTER_XTABLES=|CONFIG_NF_NAT=|CONFIG_NETFILTER_XT_TARGET_MASQUERADE=|CONFIG_NETFILTER_XT_TARGET_REDIRECT=" output/build/linux-6.18.13/.config
```

```
CONFIG_NF_TABLES=m                                ✓
CONFIG_NETFILTER_XTABLES=y                        ✓
CONFIG_NF_NAT=y                                   ✓
# CONFIG_NETFILTER_XT_TARGET_MASQUERADE is not set  ✗
# CONFIG_NETFILTER_XT_TARGET_REDIRECT is not set     ✗
```

**问题明确**：iptables-nft 需要的 `NETFILTER_XT_TARGET_MASQUERADE` 和 `NETFILTER_XT_TARGET_REDIRECT` 未启用。

### 3.4 完整依赖链分析

#### 传统 iptables 路径（6.18 内核中已废弃）

```
CONFIG_IP_NF_TARGET_MASQUERADE (docker.config 中要求)
  ↓ 在 if IP_NF_NAT 块内
CONFIG_IP_NF_NAT
  ↓ depends on
CONFIG_IP_NF_IPTABLES_LEGACY
  ↓ depends on
CONFIG_NETFILTER_XTABLES_LEGACY (未启用 ❌)
```

这条路径在 HAOS 上不可用，因为 HAOS 使用 iptables-nft，不启用 LEGACY 选项。

#### iptables-nft 路径（正确方案）

```
iptables-nft 执行 MASQUERADE 命令
  ↓ 需要
CONFIG_NETFILTER_XT_TARGET_MASQUERADE (未启用 ❌)
  ↓ depends on
CONFIG_NF_NAT (已启用 ✓)
```

依赖已满足，只需显式启用 `CONFIG_NETFILTER_XT_TARGET_MASQUERADE`。

#### Kconfig 完整定义

```bash
grep -A 10 "config NETFILTER_XT_TARGET_MASQUERADE" output/build/linux-6.18.13/net/netfilter/Kconfig
```

```kconfig
config NETFILTER_XT_TARGET_MASQUERADE
	tristate "MASQUERADE target support"
	depends on NF_NAT
	default m if NETFILTER_ADVANCED=n
	select NF_NAT_MASQUERADE
	help
	  Masquerading is a special case of NAT: all outgoing connections are
	  changed to seem to come from a particular interface's address, and
	  if the interface goes down, those connections are lost.  This is
	  only useful for dialup accounts with dynamic IP address (ie. your IP
	  address will be different on next dialup).
```

同样检查 REDIRECT：

```bash
grep -A 10 "config NETFILTER_XT_TARGET_REDIRECT" output/build/linux-6.18.13/net/netfilter/Kconfig
```

```kconfig
config NETFILTER_XT_TARGET_REDIRECT
	tristate "REDIRECT target support"
	depends on NF_NAT
	select NF_NAT_REDIRECT
	help
	REDIRECT is a special case of NAT: all incoming connections are
	mapped onto the incoming interface's address, causing the packets to
	come to the local machine instead of passing through. This is
	useful for transparent proxies.
```

两者都只依赖于 `CONFIG_NF_NAT`（已启用），可以直接启用。

## 4. 网络案例验证

### 4.1 Fedora 43 + 内核 6.17（完全相同的问题）

- 链接：https://discussion.fedoraproject.org/t/heads-up-docker-and-f43/161706
- 相关 issue：https://github.com/moby/moby/issues/50615

Fedora Rawhide 升级到 6.17 候选版本内核后，Docker 引擎无法启动。原因是新内核**默认不再提供传统 iptables 内核模块**（如 `ip_tables.ko`），而 Docker v28.x 依赖这些模块。

Fedora 的处理方式：
- **短期修复**：从内核 `6.17.0-0.rc1.17.fc43` 开始，重新加入传统 iptables 模块
- **长期方案**：Docker v29.x.x 将包含对原生 nftables 的实验性支持（开发中）

### 4.2 WSL2 nftables 支持问题

- 链接：https://github.com/microsoft/WSL/issues/6655

WSL2 内核缺少 nftables 支持，导致 Docker 启动失败，错误信息类似：

```
RULE_APPEND failed (No such file or directory): rule in chain DOCKER-ISOLATION-STAGE-1
```

解决方案是切换到 iptables-legacy 模式：

```bash
sudo update-alternatives --set iptables /usr/sbin/iptables-legacy
```

### 4.3 共同点

这些案例的共同点是 **Linux 内核从传统 iptables 向 nftables 过渡** 带来的兼容性问题：

- 内核 6.17+ 开始将传统 iptables 模块标记为 LEGACY
- Docker 当前版本（v28.x）仍然依赖传统 iptables 的 xt 扩展
- 使用 iptables-nft 时，需要显式启用 `NETFILTER_XT_TARGET_*` 选项

### 4.4 第一次修复后的遗留问题：DNAT/SNAT

添加 `CONFIG_NETFILTER_XT_TARGET_MASQUERADE=y` 和 `CONFIG_NETFILTER_XT_TARGET_REDIRECT=y` 后编译运行，Docker 引擎成功启动，但容器网络出现新的错误：

```
Resolver Start failed for container ..., "setting up DNAT/SNAT rules failed: set up rule failed,
  [-t nat -I DOCKER_OUTPUT -d 127.0.0.11 -p udp --dport 53 -j DNAT --to-destination 127.0.0.11:49798]"

Unable to enable DNAT rule: (iptables failed: iptables --wait -t nat -A DOCKER -p tcp -d 0/0
  --dport 4357 -j DNAT --to-destination 172.30.32.6:80 ! -i hassio:
  Warning: Extension DNAT revision 0 not supported, missing kernel module?
```

`hassio_dns` 反复崩溃重启，`hassio_observer` 无法启动。

#### 排查过程

检查编译输出的内核配置：

```bash
grep "CONFIG_NETFILTER_XT_NAT" output/build/linux-6.18.13/.config
# CONFIG_NETFILTER_XT_NAT is not set
```

对比 OrangePi3B（6.12.67 内核）：

```bash
grep "CONFIG_NETFILTER_XT_NAT" ~/him/operating-system-OrangePi3B/output/build/linux-6.12.67/.config
CONFIG_NETFILTER_XT_NAT=y
```

`NETFILTER_XT_NAT` 提供 DNAT 和 SNAT 目标（源码 `net/netfilter/xt_nat.c` 中定义了 `MODULE_ALIAS("ipt_DNAT")` 和 `MODULE_ALIAS("ipt_SNAT")`）。

#### 根因与 MASQUERADE 完全相同

在 6.12 内核中，`IP_NF_NAT` 不依赖 LEGACY：

```kconfig
# net/ipv4/netfilter/Kconfig (6.12.67)
config IP_NF_NAT
    tristate "iptables NAT support"
    depends on NF_CONNTRACK
    select NF_NAT
    select NETFILTER_XT_NAT        # ← 自动 select
```

docker.config 中的 `CONFIG_IP_NF_NAT=y` 生效 → 自动 select `NETFILTER_XT_NAT`。

在 6.18 内核中，`IP_NF_NAT` 新增了 LEGACY 依赖：

```kconfig
# net/ipv4/netfilter/Kconfig (6.18.13)
config IP_NF_NAT
    tristate "iptables NAT support"
    depends on NF_CONNTRACK
    depends on IP_NF_IPTABLES_LEGACY   # ← 新增依赖，LEGACY 链断裂
    select NF_NAT
    select NETFILTER_XT_NAT
```

`IP_NF_IPTABLES_LEGACY` 未启用 → `IP_NF_NAT` 无法启用 → `NETFILTER_XT_NAT` 不会被 select。

而 `NETFILTER_XT_NAT` 本身只依赖 `NF_NAT`（已启用），可以直接在板级 kernel.config 中显式设置。

## 5. 解决方案

在 `buildroot-external/board/rk3528_tvbox_x88pro13/kernel.config` 中添加：

```kconfig
# Docker iptables-nft support (6.18+ kernel needs explicit xt targets)
# In kernel 6.18+, IP_NF_NAT depends on IP_NF_IPTABLES_LEGACY (NETFILTER_XTABLES_LEGACY)
# which is not enabled. This breaks the select chain:
#   IP_NF_NAT -> select NETFILTER_XT_NAT (DNAT/SNAT)
#   IP_NF_TARGET_MASQUERADE -> select NETFILTER_XT_TARGET_MASQUERADE
#   IP_NF_TARGET_REDIRECT -> select NETFILTER_XT_TARGET_REDIRECT
# These XT options only depend on NF_NAT (enabled), so set them directly.
CONFIG_NETFILTER_XT_NAT=y
CONFIG_NETFILTER_XT_TARGET_MASQUERADE=y
CONFIG_NETFILTER_XT_TARGET_REDIRECT=y
```

同时删除之前创建的不必要的模块加载配置文件：

```bash
rm buildroot-external/board/rk3528_tvbox_x88pro13/rootfs-overlay/etc/modules-load.d/nftables.conf
```

编译后验证：

```bash
grep "CONFIG_NETFILTER_XT_NAT\|CONFIG_NETFILTER_XT_TARGET_MASQUERADE\|CONFIG_NETFILTER_XT_TARGET_REDIRECT" output/build/linux-6.18.13/.config
```

预期输出：

```
CONFIG_NETFILTER_XT_NAT=y
CONFIG_NETFILTER_XT_TARGET_MASQUERADE=y
CONFIG_NETFILTER_XT_TARGET_REDIRECT=y
```

## 6. 关键经验总结

1. **不要修改全局配置**：HAOS 在其他板子上能正常运行，问题在板级差异上，应该只修改 `buildroot-external/board/<板子>/` 下的文件。

2. **对比差异而非推测**：对比工作板子（OrangePi3B）和问题板子（X88Pro13）的配置差异，找出不同点，而不是凭推测修改。

3. **内核版本升级需要验证配置兼容性**：使用非标准内核版本（6.18 vs 项目标准的 6.12）时，必须检查配置选项是否在新版本中发生了变化。查看内核源码中的 Kconfig 文件是确认依赖关系的唯一可靠方式。

4. **理解 iptables-nft 与传统 iptables 的区别**：HAOS 使用 iptables-nft，不需要传统 iptables 的 LEGACY 模块，但仍需要 `NETFILTER_XT_TARGET_*` 扩展。

5. **搜索网络案例验证问题的普遍性**：Fedora 43 遇到了完全相同的问题，证实这是 Linux 内核 6.17+ 的普遍兼容性问题，而非 HAOS 或板子特有的问题。
