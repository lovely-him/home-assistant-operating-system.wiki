# Rockchip 设备烧录指南

> 日期：2026-02-27
> 设备：X88Pro13 (RK3528)
> 工具：RKDevTool v2.96+（Windows GUI）、rkdeveloptool（Linux CLI）

## 1. 启动链与设备模式

### 1.1 RK3528 启动链

上电后的执行顺序：

```
BootROM (芯片内置, 只读)
  → DDR Init (rk3528_ddr_1056MHz_v1.11.bin, 由 BootROM 从 eMMC 加载到 SRAM 执行)
  → U-Boot SPL (idbloader.img, 初始化基本外设)
  → ARM Trusted Firmware / BL31 (rk3528_bl31_v1.20.elf, EL3 安全固件)
  → U-Boot proper (完整引导程序)
  → 内核
```

BootROM 是 Rockchip 出厂时固化在芯片 ROM 中的代码，不可修改。它的职责是从存储介质（eMMC/SD/SPI Flash）的固定偏移位置读取下一级引导程序。如果读取失败（存储为空、数据损坏、或 eMMC CLK 被短接），BootROM 会回退到 USB 模式等待主机通信——这就是 Maskrom 模式。

### 1.2 Maskrom 模式

触发条件：
- eMMC 被完全擦除（BootROM 在所有存储介质上找不到有效引导程序）
- 短接 PCB 上的 eMMC CLK 测试点（使 BootROM 无法读取 eMMC）
- 首次使用空白芯片

UART 表现：几乎无输出。BootROM 不打印日志，DDR 未初始化，不会出现任何 `DDR`、`U-Boot SPL`、`BL31` 等信息。

RKDevTool 识别：显示"发现一个 MASKROM 设备"。

DDR 状态：未初始化。

### 1.3 Loader 模式

触发条件：
- 按住特定按钮（X88Pro13 为 Reset 按钮）同时上电
- U-Boot 完整启动后检测到按键，主动进入 USB 下载模式

UART 表现：完整的启动链日志全部输出——DDR 初始化、U-Boot SPL、ATF/BL31、U-Boot proper，最后出现：
```
download key pressed... entering download mode...
RKUSB: LUN 0, dev 0, hwpart 0, sector 0x0, count 0x1d5a000
```

RKDevTool 识别：显示"发现一个 LOADER 设备"。

DDR 状态：已初始化。

### 1.4 模式对比

| 项目 | Maskrom | Loader |
|------|---------|--------|
| 触发方式 | 短接测试点 / eMMC 为空 | 按住按钮上电 |
| 启动链执行 | 仅 BootROM | 完整（BootROM → DDR → SPL → ATF → U-Boot） |
| DDR 状态 | 未初始化 | 已初始化 |
| UART 输出 | 无 | 完整启动日志 |
| RKDevTool 显示 | "MASKROM 设备" | "LOADER 设备" |
| 适用场景 | eMMC 已擦除、引导损坏、救砖 | 正常刷机、固件更新 |

## 2. 文件格式

### 2.1 镜像格式

#### RKFW 格式（Rockchip 专有打包格式）

Android 厂家固件使用此格式，将引导程序和所有分区镜像打包成单一文件分发。

文件结构为两层嵌套：

```
release_update.img (外层, RKFW 头)
├── MiniLoaderAll.bin        (引导加载器, 用于初始化 DDR)
└── update.img (内层, RKAF 格式)
    ├── package-file          (组件清单, 列出所有打包的文件)
    ├── parameter.txt         (分区表定义, mtdparts 格式)
    ├── uboot.img
    ├── boot.img
    ├── rootfs.img
    └── ...
```

RKDevTool 通过"升级固件"页面烧录此格式，工具自动解析内部结构并写入各分区。

#### 全盘镜像格式（Raw Disk Image）

HAOS 使用此格式，是 eMMC 的逐字节映像，包含分区表和所有分区数据。

```
haos_rk3528_tvbox_x88pro13-17.1.img (全盘镜像)
├── MBR / GPT 分区表
├── idbloader.img             (SPL, 位于固定偏移)
├── u-boot.itb                (U-Boot proper + ATF)
├── boot 分区                  (内核 + DTB)
├── rootfs-A / rootfs-B 分区   (SquashFS 只读根文件系统)
├── overlay 分区               (可写配置层)
└── data 分区                  (用户数据)
```

通过 RKDevTool"下载镜像"页面或 `rkdeveloptool wl` 命令从扇区 0 开始逐字节写入 eMMC。镜像本身已包含完整引导程序（idbloader.img），无需额外写入 IDB。

#### 格式对比

| 项目 | RKFW 格式 | 全盘镜像 |
|------|----------|---------|
| 典型文件 | `release_update.img` | `haos_*.img` |
| 内部结构 | 打包格式，含清单和分区表定义 | 原始磁盘映像，含 MBR/GPT |
| 引导程序 | 内嵌 `MiniLoaderAll.bin` | 内嵌 `idbloader.img` |
| 烧录方式 | RKDevTool "升级固件"页面 | RKDevTool "下载镜像"页面 / `rkdeveloptool wl` |
| 使用场景 | Android 厂家固件 | HAOS、Armbian 等 Linux 发行版 |

#### 如何辨别镜像格式

拿到一个陌生镜像，最快的方法是看文件头：

```bash
xxd 镜像.img | head -1     # 或 hexdump -C 镜像.img | head
```

两种格式的头部特征：

| 文件头 | 格式 | 典型文件 |
|--------|------|---------|
| `52 4b 46 57`（ASCII 即 `RKFW`） | RK 固件包（RKFW） | `release_update.img` |
| MBR 引导码（前 512 字节）或 `EFI PART`（GPT 签名，位于偏移 512） | 全盘镜像 | `haos_*.img` |

也可用 `file` 命令辅助判断：

```bash
file 镜像.img
# RKFW 固件包: 常显示 "data"（file 不认识 RK 私有格式）
# 全盘镜像: 可能显示 "DOS/MBR boot sector" 或 GPT 相关描述
```

> 实践要点：看到 `RKFW` 头 → 按"固件包"对待（用升级类工具烧录）；看到 MBR/GPT → 按"整盘镜像"对待（用整盘烧录工具）。不要用烧整盘的方式烧固件包，反之亦然。

#### 格式由构建系统决定，而非芯片平台

两种格式的差异**不是芯片平台决定的，而是构建系统的输出设计决定的**。同一个 Rockchip 芯片，用不同构建系统编译，会产出不同格式：

| 构建系统 | 打包工具 | 产物格式 | 代表 |
|---------|---------|---------|------|
| Buildroot | `genimage`（post-image.sh 调用） | 全盘镜像（MBR/GPT + 各分区） | HAOS、Armbian |
| Rockchip SDK（自研脚本） | `afptool -pack` + `rkImageMaker` | RKFW 固件包（MiniLoaderAll + 各分区） | Android 厂家固件、RK 官方 SDK |

Buildroot 侧规则定义在 `buildroot-external/genimage/genimage.cfg`（`hdimage` 分区表 + 各分区拼接成一张盘）；RK SDK 侧规则定义在 `device/rockchip/common/scripts/mk-updateimg.sh`（`afptool` 打包分区、`rkImageMaker` 加 RK 头）。

> 因此判断一个构建产物的格式，要看它**用了哪个构建系统**，而不是"它是什么芯片"。

### 2.2 Loader 文件格式

RKDevTool GUI 和 rkdeveloptool CLI 对 Loader 文件的格式要求不同：

| 项目 | 打包格式 Loader | 原始 SPL |
|------|----------------|---------|
| 文件名 | `rk3528_spl_loader_v1.11.106.bin` | `rk3528_spl_v1.06.bin` |
| 生成方式 | `boot_merger` 工具打包 | 构建输出原始二进制 |
| 内部结构 | Rockchip 专有文件头 + DDR init + SPL | 纯 SPL 二进制 |
| 适用工具 | RKDevTool GUI | rkdeveloptool CLI（`db` 命令） |
| 来源路径 | 手动生成（见下方） | `output/build/rockchip-blobs-.../bin/rk35/` |

#### 生成打包格式 Loader

构建输出中包含 `boot_merger` 工具和 `RK3528MINIALL.ini` 配置文件：

```bash
cd output/build/rockchip-blobs-*/
./tools/boot_merger RKBOOT/RK3528MINIALL.ini
# 输出: rk3528_spl_loader_v1.11.106.bin (约 465K)
```

`RK3528MINIALL.ini` 定义了打包内容：
- `CODE471_OPTION` → DDR 初始化程序（`rk3528_ddr_1056MHz_v1.11.bin`）
- `CODE472_OPTION` → USB 插件（`rk3528_usbplug_v1.04.bin`）
- `LOADER_OPTION` → FlashData（DDR init）+ FlashBoot（SPL）
- `OUTPUT` → 生成文件名 `rk3528_spl_loader_v1.11.106.bin`

#### 生成自定义 DDR 频率的 Loader（X88Pro13 专用）

**背景**：X88Pro13 硬件只支持 DDR 786MHz，使用 1056MHz 会导致系统不稳定。需要生成包含 786MHz DDR 初始化程序的 Loader 文件。

**步骤 1**：使用 `ddrbin_tool` 修改 DDR 频率

```bash
cd output/build/rockchip-blobs-*/tools

# 创建配置文件，将 DDR3 频率设置为 786MHz
cat > /tmp/ddr_786mhz_config.txt << 'EOF'
start tag=0x12345678
ddr3_freq=786
ddr3_f1_freq_mhz=324
ddr3_f2_freq_mhz=528
ddr3_f3_freq_mhz=786
end
EOF

# 生成 786MHz DDR 初始化程序
python3 ddrbin_tool.py rk3528 /tmp/ddr_786mhz_config.txt ../bin/rk35/rk3528_ddr_1056MHz_v1.11.bin

# 备份修改后的文件
cp ../bin/rk35/rk3528_ddr_1056MHz_v1.11.bin ../bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin
```

**步骤 2**：创建自定义 INI 配置

```bash
cat > RKBOOT/RK3528MINIALL_786MHz.ini << 'EOF'
[CHIP_NAME]
NAME=RK3528
[VERSION]
MAJOR=1
MINOR=4
[CODE471_OPTION]
NUM=1
Path1=bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin
Sleep=1
[CODE472_OPTION]
NUM=1
Path1=bin/rk35/rk3528_usbplug_v1.04.bin
[LOADER_OPTION]
NUM=2
LOADER1=FlashData
LOADER2=FlashBoot
FlashData=bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin
FlashBoot=bin/rk35/rk3528_spl_v1.06.bin
[OUTPUT]
PATH=rk3528_spl_loader_786MHz_v1.11.106.bin
[SYSTEM]
NEWIDB=true
[FLAG]
471_RC4_OFF=true
RC4_OFF=true
CREATE_IDB=true
EOF
```

**步骤 3**：生成 786MHz Loader 文件

```bash
./tools/boot_merger RKBOOT/RK3528MINIALL_786MHz.ini
# 输出: rk3528_spl_loader_786MHz_v1.11.106.bin (约 465K)
```

**验证**：烧录后查看启动日志，应显示：
```
DDR 56f70fd2ad huan.he 26/03/02-14:05.45,fwver: v1.11
...
change to: 786MHz(final freq)
```

**注意**：
- 时间戳应为修改时的时间（如 `26/03/02-14:05.45`），而非原始版本的 `25/02/26-09:55:30`
- DDR 最终频率应为 `786MHz`，而非 `1056MHz`
- 此 Loader 文件仅用于 Maskrom 模式下的烧录过程，系统启动时使用的是镜像内嵌的 DDR 初始化程序

## 3. 烧录操作

### 3.1 准备工作

所需文件：

| 文件 | 用途 | 来源 |
|------|------|------|
| `rk3528_spl_loader_v1.11.106.bin` | RKDevTool GUI 的 Loader 文件 | `boot_merger` 生成（见 2.2 节） |
| `rk3528_spl_v1.06.bin` | rkdeveloptool CLI 的 Loader 文件 | `output/build/rockchip-blobs-.../bin/rk35/` |
| `haos_rk3528_tvbox_x88pro13-17.1.img` | HAOS 全盘镜像 | `output/images/`，需先 `xz -dk` 解压 `.img.xz` |

进入 Maskrom 模式（X88Pro13）：
1. 断开机顶盒电源
2. 用镊子或导线短接 PCB 上的 eMMC CLK 测试点
3. 保持短接状态，给机顶盒上电
4. 等待 RKDevTool 显示"发现一个 MASKROM 设备"后松开短接

进入 Loader 模式（X88Pro13）：
1. 断开机顶盒电源
2. 按住 Reset 按钮
3. 保持按住状态，给机顶盒上电
4. 等待 RKDevTool 显示"发现一个 LOADER 设备"后松开按钮

### 3.2 刷入 HAOS 镜像（全盘镜像）

#### RKDevTool（Windows GUI）

Maskrom 模式和 Loader 模式操作一致。在"下载镜像"页面只勾选 Image 行：

| 勾选 | Name | 地址 | 文件 |
|------|------|------|------|
| ❌ | Loader | — | — |
| ✅ | Image | `0x00000000` | `haos_rk3528_tvbox_x88pro13-17.1.img` |

勾选"强制按地址写"，点击"执行"，等待写入完成后设备自动重启。

#### rkdeveloptool（Linux CLI）

Maskrom 模式下需先上传 Loader 初始化 DDR：

```bash
rkdeveloptool db rk3528_spl_v1.06.bin       # 上传 Loader 到 RAM 初始化 DDR
rkdeveloptool wl 0 haos_rk3528_tvbox_x88pro13-17.1.img   # 从扇区 0 写入全盘镜像
rkdeveloptool rd                             # 重启设备
```

Loader 模式下 DDR 已初始化，可跳过 `db` 步骤：

```bash
rkdeveloptool wl 0 haos_rk3528_tvbox_x88pro13-17.1.img
rkdeveloptool rd
```

#### 烧录到 SD 卡（dd / bmaptool）

全盘镜像同样可以直接写入 SD 卡 / 读卡器上的 eMMC（无需设备进入 Maskrom/Loader 模式），适合把镜像做成可插拔启动卡：

```bash
lsblk                                          # 确认设备名，如 /dev/sdb
sudo umount /dev/sdb*                          # 先卸载分区

# dd：最通用，整盘逐字节写入
sudo dd if=haos_rk3528_tvbox_x88pro13-17.1.img of=/dev/sdb bs=4M status=progress conv=fsync

# bmaptool：更快（基于 bmap 索引只写有效块），需镜像带 .bmap 文件
sudo bmaptool copy haos_rk3528_tvbox_x88pro13-17.1.img /dev/sdb
```

与 `rkdeveloptool wl`（写入板载 eMMC）的区别：`dd`/`bmaptool` 是**直接操作块设备**（整盘字节复制，要求镜像为全盘格式），不需要设备进入任何下载模式。

### 3.3 刷回厂家 Android 固件（RKFW 格式）

在 RKDevTool "升级固件"页面：
1. 点击"固件"按钮，选择厂家提供的 RKFW 格式 `.img` 文件
2. 点击"升级"
3. 等待完成后设备自动重启

如果"升级"失败，先点击"擦除Flash"清空 eMMC，再重新选择固件点击"升级"。

#### upgrade_tool（Linux CLI 烧录 RKFW）

`upgrade_tool` 是 Rockchip 官方的 Linux 命令行刷机工具（对应 RKDevTool GUI 的"升级固件"页），通过 USB 连接、设备进入 Maskrom/Loader 模式后烧录 RKFW 固件包：

```bash
# 设备进入 Maskrom/Loader 模式（见 3.1 节）
sudo upgrade_tool uf release_update.img   # uf = update firmware，一键升级
```

与 RKDevTool GUI 相比：适合脚本化/自动化刷机场景；两者都要求 RKFW 格式，不能用于全盘镜像。

## 4. 故障排除

### 4.1 "创建IMAGE对象失败"

现象：RKDevTool "下载镜像"页面勾选 Loader 行后点击"执行"，立即报错 `创建IMAGE对象失败,停止执行!`。

原因：Loader 行使用了原始 SPL 文件（`rk3528_spl_v1.06.bin`）。RKDevTool GUI 要求打包格式的 Loader 文件，无法解析没有 Rockchip 专有文件头的原始二进制。

解决：使用 `boot_merger` 生成的打包格式文件 `rk3528_spl_loader_v1.11.106.bin`（见 2.2 节）。或者不勾选 Loader 行，只勾选 Image 行。

### 4.2 "IDB将会被破坏，下载失败"

现象：RKDevTool "下载镜像"页面同时勾选 Loader 行和 Image 行（全盘镜像，地址 `0x00000000`），执行过程中报错 `IDB将会被破坏，不要写数据在4784扇区之前，下载失败`。

原因：RKDevTool 先将 Loader 的 IDB 数据写入 eMMC 前 4784 个扇区，随后 Image 行从扇区 0 写入全盘镜像会覆盖 IDB 区域，工具检测到冲突后中止。

解决：不勾选 Loader 行，只勾选 Image 行。HAOS 全盘镜像本身已包含完整引导程序（idbloader.img），无需 RKDevTool 额外写入 IDB。

### 4.3 Maskrom 模式下需先"高级功能→下载Boot"

RKDevTool "高级功能"页面提供"下载Boot"功能，可将 Loader 上传到 RAM 初始化 DDR 而不写入 eMMC。

经多次重复测试确认：Maskrom 模式下必须先执行"下载Boot"，之后才能在"下载镜像"页面成功烧录。执行"下载Boot"后，RKDevTool 设备状态仍显示"MASKROM 设备"（不会变为"LOADER 设备"），但 DDR 已完成初始化，后续写入操作方可正常进行。

Maskrom 模式完整烧录步骤：
1. 在"高级功能"页面选择 Loader 文件（`rk3528_spl_loader_v1.11.106.bin`），点击"下载Boot"
2. 切换到"下载镜像"页面，只勾选 Image 行（地址 `0x00000000`，文件为全盘镜像），勾选"强制按地址写"
3. 点击"执行"，等待写入完成
