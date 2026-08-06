# 第十二章：构建、烧录与功能验证

**前置阅读**：前十一章分别解析了移植涉及的每个文件和机制。本章是实操手册，从零开始完成一次完整的构建、烧录和验证流程。如果只想运行起来，可以直接阅读本章；如果想理解每个步骤背后的原因，请参考对应章节。

---

## 12.1 环境准备

### 12.1.1 宿主机要求

构建在 Docker 容器内进行，宿主机需要：

- Linux（推荐 Ubuntu 22.04+）
- Docker Engine（建议 24.x+）
- `sudo` 权限（Docker 和 loop 设备需要）
- 约 80GB 可用磁盘空间（构建缓存 + 输出文件）
- 8GB+ RAM（并行编译需要足够内存）

### 12.1.2 克隆代码库

```bash
git clone <repository-url> operating-system-rock3c
cd operating-system-rock3c

# 初始化 buildroot 子模块（必须在构建前完成）
git submodule update --init
```

buildroot 子模块大约 300MB，首次下载需要时间。`git submodule update --init` 对应第二章中描述的双仓库结构（`buildroot/` 是子模块，`buildroot-external/` 是 HAOS 定制内容）。

---

## 12.2 进入构建环境

`./scripts/enter.sh` 是进入构建容器的唯一入口：

```bash
./scripts/enter.sh
```

脚本执行的操作（`scripts/enter.sh` 内容分析）：

```bash
# 1. 验证不以 root 运行（防止权限问题）
if [ "$BUILDER_UID" -eq "0" ]; then exit 1; fi

# 2. 创建构建缓存目录（默认 ~/hassos-cache）
mkdir -p "${CACHE_DIR}"

# 3. 构建 hassos:local Docker 镜像（Dockerfile）
docker build -t hassos:local .

# 4. 如果 loop 设备不存在，提前创建（genimage 需要 loop 设备）
sudo losetup -f > /dev/null

# 5. 以特权模式启动容器
docker run -it --rm --privileged \
  -v "$(pwd):/build" \
  -v "${CACHE_DIR}:/cache" \
  -e BUILDER_UID="..." \
  hassos:local bash
```

**关键参数解释**：
- `--privileged`：genimage 在创建 FAT32 文件系统镜像时需要 loop 设备和 mount 权限。没有此参数，磁盘镜像生成步骤会失败
- `-v "$(pwd):/build"`：将代码库挂载到容器的 `/build`，构建输出写回宿主机
- `-v "${CACHE_DIR}:/cache"`：Buildroot 下载的软件包缓存，避免重复下载

在容器内，git 工作目录是 `/build`，所有 make 命令在此执行。

---

## 12.3 执行构建

### 12.3.1 构建命令

在容器内执行：

```bash
make rk3566_rock3c
```

这条命令展开为（参考 `Makefile`）：
1. `make rk3566_rock3c-config`：运行 `buildroot/Makefile` 应用 `rk3566_rock3c_defconfig`，生成 `output/.config`
2. 接着运行 `buildroot/Makefile` 开始完整构建

**首次构建时间**：取决于机器性能，通常需要 1-4 小时（下载 + 编译工具链 + 编译内核 + 编译所有软件包）。

### 12.3.2 仅配置不构建

```bash
make rk3566_rock3c-config
```

仅生成 `output/.config`，不开始编译。用于检查配置或修改内核配置（`make linux-menuconfig`）。

### 12.3.3 切换目标

如果之前构建过其他目标（如 `generic_x86_64`）：

```bash
make distclean      # 清除 output/ 目录，必须在切换目标前运行
make rk3566_rock3c
```

`make distclean` 只清除 `output/`，不清除 `~/hassos-cache`（下载缓存）和 `buildroot/` 子模块。

### 12.3.4 构建成功标志

构建完成后，`output/images/` 目录包含：

```
output/images/
├── haos_rk3566-rock3c-17.1.img.xz    ← 主要输出：完整磁盘镜像（约 1.1GB xz 压缩）
├── haos_rk3566-rock3c-17.1.raucb     ← OTA 更新包（约 187MB）
├── boot.vfat                  ← 引导分区镜像（16MB）
├── spl.img                    ← SPL/U-Boot 镜像（16MB）
├── kernel.img                 ← 内核 SquashFS（约 14MB）
├── rootfs.erofs                ← 根文件系统（约 204MB）
├── Image                      ← 原始内核二进制（29MB）
└── rk3566-rock-3c.dtb         ← 设备树二进制（112KB）
```

---

## 12.4 硬件连接

烧录和调试前，需要建立以下连接：

### 12.4.1 调试串口

Rock3C 的调试串口是 UART2，通过 40Pin GPIO 引脚引出（第六章已介绍其 DTS 配置）：

| GPIO 物理引脚 | 功能 | 连接目标 |
|---|---|---|
| Pin 6 | GND | USB-TTL 适配器 GND |
| Pin 8 | UART2_TX（Rock3C 发送） | USB-TTL 适配器 RX |
| Pin 10 | UART2_RX（Rock3C 接收） | USB-TTL 适配器 TX |

**波特率**：1500000（1.5 Mbaud）。注意并非常见的 115200，需要串口工具和适配器硬件都支持 1.5M 波特率。

宿主机连接命令（使用 `minicom`）：
```bash
# 查找 USB-TTL 设备（通常是 ttyUSB0 或 ttyACM0）
ls /dev/ttyUSB* /dev/ttyACM* 2>/dev/null

minicom -D /dev/ttyUSB0 -b 1500000
# 或使用 picocom
picocom -b 1500000 /dev/ttyUSB0
```

**注意**：TX 和 RX 必须交叉连接（Rock3C TX → 适配器 RX，Rock3C RX → 适配器 TX），直连会没有输出。

### 12.4.2 SD 卡或 eMMC

Rock3C 支持从 SD 卡或 eMMC 启动（M.2 扩展模块）。开发阶段推荐使用 SD 卡（至少 4GB）。

---

## 12.5 烧录镜像

### 12.5.1 解压磁盘镜像

```bash
# 在宿主机（容器外）执行
xz -dk output/images/haos_rk3566-rock3c-17.1.img.xz
# -d = 解压  -k = 保留原始 .xz 文件
# 解压后得到约 3GB 的 haos_rk3566-rock3c-17.1.img
```

### 12.5.2 烧录到 SD 卡

```bash
# 找到 SD 卡设备（务必确认正确，写错会破坏其他磁盘！）
lsblk
# 确认容量和类型，例如 /dev/sdb 或 /dev/mmcblk0

# 烧录（替换 /dev/sdX 为你的实际设备）
sudo dd if=output/images/haos_rk3566-rock3c-17.1.img \
        of=/dev/sdX \
        bs=4M status=progress conv=fsync
sudo sync
```

**安全确认**：运行 `lsblk` 时，找到大小匹配 SD 卡的设备。绝对不要使用系统盘（通常是 `/dev/sda`）。

`bs=4M` 使用 4MB 块大小加速写入，`conv=fsync` 确保写入完成后物理落盘（而不是只写进页缓存）。

烧录完成后弹出：
```bash
sudo eject /dev/sdX
```

### 12.5.3 通过 rkdeveloptool 烧录 eMMC（可选）

如果 Rock3C 配有 eMMC，需要通过 USB OTG + rkdeveloptool 在 Maskrom 模式下烧录：

```bash
# 1. 按住 Rock3C 的 Maskrom 按钮，接入 USB Type-C
# 2. 确认设备被识别
rkdeveloptool ld     # 列出设备（应看到 "Maskrom" 或 "Loader"）

# 3. 写入完整镜像
rkdeveloptool wl 0 haos_rk3566-rock3c-17.1.img

# 4. 重启
rkdeveloptool rd
```

---

## 12.6 首次启动观察

将写好的 SD 卡插入 Rock3C，通过调试串口观察启动过程：

### 12.6.1 U-Boot 阶段（0~3 秒）

```
DDR V1.12 ...
LPDDR4, 800MHz
...
U-Boot 2025.01 (...)
HAOS>
```

U-Boot 提示符 `HAOS>` 来自 `bootloader/uboot.config` 中的 `CONFIG_SYS_PROMPT="HAOS> "`（第五章已解释）。

`CONFIG_BOOTDELAY=-2` 使 U-Boot 直接执行引导脚本，不等待用户输入，因此提示符一闪而过。如果看到停在 `HAOS>` 超过几秒，可能是引导脚本执行出错（检查 `hassos-bootstate` 分区是否为空）。

### 12.6.2 A/B 引导选槽（3~4 秒）

```
loading env...
BOOT_ORDER not found, initializing...
Loading standard device tree rk3566-rock-3c.dtb
Loading kernel from slot A...
```

第一次启动时，`BOOT_ORDER` 变量不存在，U-Boot 初始化为 `"A B"`，`BOOT_A_LEFT=3`，并从 `hassos-kernel0` 加载内核（第五章详解过这个过程）。

### 12.6.3 内核启动（4~10 秒）

```
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x412fd050]
[    0.000000] Linux version 6.12.67-haos
...
[    0.234567] rockchip-system-reset ...
[    2.345678] EXT4-fs (mmcblk1p9): mounted data partition
```

注意内核版本字符串包含 `-haos` 后缀，来自 `haos.config` 中的 `CONFIG_LOCALVERSION="-haos"`。

### 12.6.4 systemd 启动（10~30 秒）

```
[  OK  ] Started AIC8800 Bluetooth HCI attach.
[  OK  ] Started Home Assistant OS Agent.
[  OK  ] Started NetworkManager.
[  OK  ] Started Docker Application Container Engine.
...
[  OK  ] Reached target Multi-User System.
```

### 12.6.5 登录提示

HAOS 不提供普通用户登录，控制台直接进入 `ha >` 的 HA CLI：

```
Starting Home Assistant OS v17.1

ha >
```

---

## 12.7 功能验证

### 12.7.1 以太网验证

Rock3C 的以太网通过 RTL8211F PHY 连接（第六章 DTS 中的 `&gmac1` 节点）。连接网线后：

```bash
# 在 HA CLI
ha network info

# 或在 ha > shell 中
ip addr show eth0
# 期望看到 inet 地址（DHCP 分配）

# 测试网络连通性
ping -c 3 8.8.8.8
```

如果以太网不通：
```bash
# 检查内核驱动是否加载
dmesg | grep -i ethernet
dmesg | grep stmmac    # RK3568 以太网驱动标识

# 检查 PHY 状态
dmesg | grep RTL8211F
```

### 12.7.2 USB 验证

```bash
# 列出 USB 设备
lsusb

# 检查 xHCI 控制器是否正常
dmesg | grep -i xhci
dmesg | grep -i usb
```

连接 USB 键盘/鼠标或 Zigbee USB 棒，观察 `dmesg` 输出：
```bash
dmesg -w    # 持续监视内核日志
# 插入 USB 设备时应看到 usb 1-x.x: new ... USB device found ...
```

### 12.7.3 WiFi 验证

确认 AIC8800 驱动和固件加载：

```bash
# 检查内核模块状态
lsmod | grep aic

# 检查固件加载
dmesg | grep -i aic8800
# 期望看到: aic8800_fdrv: firmware aicbsp_firmware_cfg
# 或: wlan0: renamed from ...

# 检查 WiFi 接口
ip link show wlan0
# 期望看到 wlan0 接口

# 通过 HA CLI 管理 WiFi
ha network update wlan0 --ipv4-method auto
```

如果 `wlan0` 接口不存在：

```bash
# 检查 SDIO 枚举
dmesg | grep mmcblk
dmesg | grep mmc1    # sdmmc1 应该枚举到 AIC8800

# 检查 MMC SDHCI 驱动（如果没有这行输出，说明第七章的 MMC_SDHCI_OF_DWCMSHC 没有生效）
dmesg | grep "dwcmshc"
```

如果 `dmesg` 中出现 `failed to request firmware aic8800D80/...`：
```bash
ls /lib/firmware/aic8800D80/   # 固件文件是否存在
```

### 12.7.4 蓝牙验证

```bash
# 检查 aic-bluetooth.service 状态
systemctl status aic-bluetooth.service

# 期望 Active: active (running)
# 如果 failed，查看日志：
journalctl -u aic-bluetooth.service -n 50

# 检查 HCI 设备
hciconfig
# 期望看到 hci0: Type: Primary Bus: UART BD Address: ...

# 基本 BT 扫描测试
hcitool lescan    # BLE 扫描，能扫描到周边设备则工作正常
```

如果蓝牙服务启动失败（找不到 UART 设备）：
```bash
# 检查 UART1 设备是否存在
ls -la /dev/ttyS?

# 检查 UART1 驱动
dmesg | grep "fe650000"    # UART1 的物理地址
```

### 12.7.5 HAOS Web UI 验证

确认以太网连通后，通过浏览器访问：

```
http://<Rock3C-IP>:8123
```

或使用 mDNS（如果网络支持）：
```
http://homeassistant.local:8123
```

首次访问会显示 Home Assistant 初始化向导（约 5-10 分钟初始化时间，Docker 容器首次启动需要下载 Supervisor 和 Container 镜像）。

在等待期间，可通过 HA CLI 查看进度：
```bash
ha supervisor info
ha core info
```

---

## 12.8 常见问题排查

### Q：系统启动后停在 U-Boot 提示符

**原因**：引导脚本无法从 `hassos-boot` 分区加载 `boot.scr`，或 `hassos-bootstate` 分区无法读取。

**排查步骤**：
```bash
# 在 U-Boot HAOS> 提示符下
mmc list           # 列出 MMC 设备
mmc dev 1          # 切换到 SD 卡（设备号可能是 0 或 1）
part list mmc 1    # 列出分区，确认分区表正确
fatls mmc 1:3      # 列出 hassos-boot 分区内容（partition 3）
```

### Q：内核启动后无系统日志输出

**原因**：串口连接引脚接反或波特率不对。确认：
- TX/RX 是否交叉连接
- 波特率是否设置为 1500000（非 115200）
- USB-TTL 适配器是否支持 1.5M 波特率

### Q：WiFi 接口不出现

检查顺序：
1. `dmesg | grep mmc1`：sdmmc1 控制器是否初始化
2. `dmesg | grep dwcmshc`：`CONFIG_MMC_SDHCI_OF_DWCMSHC=y` 驱动是否加载（第七章关键点）
3. `dmesg | grep aic8800`：AIC8800 设备是否被枚举

### Q：蓝牙 `hci0` 不出现

检查：
1. `systemctl status aic-bluetooth.service`
2. 检查 UART1 是如否能用（`ls /dev/ttyS1` 是否存在）
3. 检查 DTS 中 `uart1` 节点 `status = "okay"` 是否正确（第六章）

### Q：OTA 更新安装失败

```bash
# 查看 RAUC 日志
rauc status
journalctl -u rauc -n 100

# 检查 compatible 是否匹配
rauc info /tmp/update.raucb
cat /etc/rauc/system.conf | grep compatible
```

---

## 12.9 移植后的日常开发工作流

对 rock3c 移植进行迭代修改时的推荐工作流：

```bash
# 修改设备树后，只重新编译内核（不重新编译所有包）
make linux-rebuild
make rk3566_rock3c           # 重新执行打包

# 修改 U-Boot 配置后
make uboot-rebuild
make rk3566_rock3c

# 修改 AIC8800 包后
make aic8800-rebuild
make rk3566_rock3c

# 检查内核最终配置
grep CONFIG_MMC_SDHCI_OF_DWCMSHC output/build/linux-6.12.67/.config
```

增量构建会跳过未修改的组件，通常只需要几分钟而不是几小时。

---

## 12.10 全教程总结

至此，本系列教程覆盖了 HAOS Rock3C 移植的完整技术栈：

| 章节 | 主题 | 核心文件 |
|---|---|---|
| 01 | HAOS 架构与硬件概述 | 背景知识 |
| 02 | Buildroot BR2_EXTERNAL 机制 | `external.desc/.mk/Config.in` |
| 03 | defconfig 分析 | `configs/rk3566_rock3c_defconfig` |
| 04 | RK3566 启动链 | `image-spl-spl.cfg`、`u-boot-rockchip.bin` |
| 05 | U-Boot 引导脚本 | `uboot-boot.ush`、`uboot.config` |
| 06 | 设备树 | `rk3566-rock-3c.dts` |
| 07 | 内核配置片段 | `kernel/*.config`、`board/.../kernel.config` |
| 08 | 分区布局与 genimage | `genimage/` 全部 `.cfg` 文件 |
| 09 | 构建脚本 | `scripts/post-build.sh`、`post-image.sh`、`haos-hook.sh` |
| 10 | RAUC OTA | `ota/system.conf.gtpl`、`manifest.raucm.gtpl`、`rauc-hook` |
| 11 | AIC8800 自定义软件包 | `package/aic8800/` 所有文件 |
| 12 | 构建、烧录与验证 | 实操指南 |

**移植到新的 Rockchip 板卡时，最小修改集**：
1. `buildroot-external/configs/<board>_defconfig`（新板卡配置）
2. `buildroot-external/board/<vendor>/<board>/meta`（板级参数）
3. `buildroot-external/board/<vendor>/<board>/uboot-boot.ush`（修改系统分区 UUID 和 DTB 文件名）
4. `buildroot-external/board/<vendor>/<board>/kernel.config`（板级内核驱动差异）
5. `buildroot-external/board/<vendor>/<board>/haos-hook.sh`（boot 文件收集方式）
6. 上游内核中添加或修改 `arch/arm64/boot/dts/rockchip/<board>.dts`

这六类文件是"最小可用移植"的完整边界，所有通用逻辑（RAUC、Docker、AppArmor、EROFS、genimage 模板）都不需要修改。
