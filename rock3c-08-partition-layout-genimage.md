# 第八章：分区布局与 genimage 配置

**前置阅读**：第五章介绍了 A/B 引导脚本通过分区 UUID 引用根文件系统；本章从磁盘工具的视角，解释这些分区是如何由 genimage 工具在构建阶段生成的。

---

## 8.1 为什么需要 genimage？

构建完成后，内核镜像、根文件系统、U-Boot 二进制等文件分别散落在 `output/images/` 目录中。要写入 SD 卡或 eMMC，需要将它们组装成一个完整的磁盘镜像：

- 在磁盘起始位置写入 GPT 分区表头
- 按照各分区偏移量写入对应的文件系统镜像
- 在特定偏移位置写入引导加载程序（U-Boot 在 32KB 处）

手工使用 `dd`、`sfdisk`、`mkfs.vfat` 等命令操作容易出错，且脚本移植性差。`genimage` 是一个专为嵌入式系统设计的磁盘镜像生成工具，用声明式的 `.cfg` 文件描述分区布局，由工具本身处理所有底层细节。

---

## 8.2 genimage 模板嵌套结构

HAOS 的 genimage 配置采用了**模块化嵌套**设计，通过 `include()` 指令将各个关注点拆分到单独的文件：

```
genimage.cfg               ← 主入口（第二次 genimage 运行使用）
├── include images-os.cfg      ← 定义 kernel.img 和 overlay.ext4 文件系统镜像
├── image haos_rk3566-rock3c-17.1.img
│   ├── include hdimage-hybrid.cfg          ← 声明磁盘类型（Hybrid MBR+GPT）
│   ├── include partition-spl-spl.cfg       ← SPL 分区（含 U-Boot，不入 GPT 表）
│   └── include partitions-os-hybrid.cfg   ← 所有 GPT 分区定义
│       └── include partition-gptboot-hybrid.cfg  ← boot ESP 分区
└── image haos_rk3566-rock3c-17.1.raucb
    └── include image-raucb-spl.cfg         ← RAUC OTA 更新包结构

images-boot.cfg            ← 第一次 genimage 运行使用（单独生成 boot.vfat）
├── image boot.vfat            ← FAT32 引导分区文件系统
└── include image-spl-spl.cfg  ← spl.img（内含 u-boot-rockchip.bin）
```

变量名中的 `-spl-`、`-hybrid-` 来自 `meta` 文件中 `BOOT_SPL=true` 和 `PARTITION_TABLE_TYPE=hybrid`，由 `hdd-image.sh` 展开后传递给 genimage。

---

## 8.3 Hybrid MBR+GPT 解释

`hdimage-hybrid.cfg` 中声明：

```
hdimage {
    partition-table-type = "hybrid"
    align = 1M
}
```

**什么是 Hybrid MBR+GPT？**

现代磁盘应使用 GPT（GUID Partition Table），但 RK3566 BootROM 是老式固件，在 Maskrom 阶段通过读取 MBR（位于磁盘 0 扇区）来定位 SPL。Hybrid 模式同时维护：

| 结构 | 位置 | 作用 |
|---|---|---|
| MBR | 扇区 0 (LBA 0) | BootROM 读取，找到 SPL 加载地址 |
| GPT 主头 | 扇区 1 (LBA 1) | 现代操作系统/工具识别分区表 |
| GPT 分区表项 | LBA 2–33 | 各分区的 UUID、起始扇区、大小 |
| GPT 备份头 | 磁盘最后扇区 | GPT 冗余备份 |

`align = 1M` 表示每个分区起始于 1 MiB 对齐边界，这是现代磁盘操作的最佳实践，避免跨物理块扇区导致的写放大。

---

## 8.4 两阶段 genimage 运行

`buildroot-external/scripts/hdd-image.sh` 中的 `create_disk_image()` 函数连续调用 genimage **两次**，原因如下：

### 第一次：生成 boot.vfat 和 spl.img

```bash
genimage \
  --rootpath "$(path_boot_dir)" \
  --includepath "${BOARD_DIR}:${BR2_EXTERNAL_HAOS_PATH}/genimage" \
  --config images-boot.cfg
```

- `--rootpath` 指向 boot 目录（含 DTB、boot.scr、cmdline.txt 等文件）
- `images-boot.cfg` 生成两个中间文件：
  - `boot.vfat`：16MB FAT32 分区镜像（包含 DTB、引导脚本等）
  - `spl.img`：16MB，含 `u-boot-rockchip.bin` 在 32KB 偏移处

### 第二次：生成完整磁盘镜像

```bash
genimage \
  --rootpath "${ROOTPATH_TMP}" \
  --includepath "${BOARD_DIR}:${BR2_EXTERNAL_HAOS_PATH}/genimage"
  # 无 --config，默认使用 genimage.cfg
```

- 使用第一次生成的 `boot.vfat`、`spl.img` 作为输入
- 同时生成 `kernel.img`（SquashFS 内核）、`overlay.ext4`
- 组装完整磁盘镜像 `haos_rk3566-rock3c-17.1.img`
- 同时生成 RAUC 包 `haos_rk3566-rock3c-17.1.raucb`

两阶段设计的原因：genimage 需要输入文件已就绪，才能将它们写入最终磁盘镜像；而 `boot.vfat` 本身需要先被生成为文件，才能被磁盘镜像引用。

---

## 8.5 分区变量定义

`hdd-image.sh` 在调用 genimage 前通过 `export` 将所有尺寸变量导出为环境变量：

```bash
# hdd-image.sh 中硬编码的尺寸
BOOTSTATE_SIZE=8M
SYSTEM_SIZE=256M
KERNEL_SIZE=24M
OVERLAY_SIZE=96M
DATA_SIZE=2048M

# meta 文件提供的板级参数（已通过 post-image.sh source）
DISK_SIZE=3G        # 整盘大小
BOOT_SIZE=16M       # boot 分区大小
BOOT_SPL_SIZE=16M   # SPL 区域大小
```

genimage 的 `.cfg` 文件中用 `${VAR}` 引用这些环境变量，例如 `size = ${SYSTEM_SIZE}` 展开为 `256M`。

---

## 8.6 完整分区布局

以下是 3GB 磁盘上各分区的完整布局（按磁盘偏移顺序排列）：

```
磁盘偏移     大小    名称                   类型            镜像文件
─────────────────────────────────────────────────────────────────────
0           16M     (spl region)           不入 GPT        spl.img
  ├─ 0         保留   GPT 头，holes 保护
  ├─ 32KB   ~9.1M   u-boot-rockchip.bin    写入 spl.img 内
  └─ ...
1MiB 对齐
            8M      uboot                  GPT: MS Reserved  (无 image，已由 spl 填充)
            16M     hassos-boot            GPT: ESP (FAT32)  boot.vfat
            24M     hassos-kernel0         GPT: Linux        kernel.img
            256M    hassos-system0         GPT: Linux        rootfs.erofs
            24M     hassos-kernel1         GPT: Linux        (empty/OTA 更新时写入)
            256M    hassos-system1         GPT: Linux        (empty/OTA 更新时写入)
            8M      hassos-bootstate       GPT: Linux        (运行时由 U-Boot 写入)
            96M     hassos-overlay         GPT: Linux        overlay.ext4
            2048M   hassos-data            GPT: Linux        data.ext4
─────────────────────────────────────────────────────────────────────
合计 GPT 内容: ~2.7GB   磁盘总大小: 3GB
```

**实际文件大小**（来自编译输出）：

| 文件 | 大小 | 说明 |
|---|---|---|
| `u-boot-rockchip.bin` | 9.1 MB | TPL + SPL + ATF BL31 + U-Boot proper |
| `boot.vfat` | 16 MB | DTB (112KB) + boot.scr (3.5KB) + cmdline.txt 等 |
| `kernel.img` | 14 MB | 29MB kernel Image → SquashFS/LZO 压缩后 |
| `rootfs.erofs` | 204 MB | 根文件系统 EROFS 镜像 |
| `overlay.ext4` | 96 MB | 空 ext4，运行时写入 |
| `spl.img` | 16 MB | 封装 u-boot-rockchip.bin 的容器镜像 |

---

## 8.7 各分区详细说明

### 8.7.1 SPL 区域（非 GPT 分区）

```
# buildroot-external/board/rockchips/rk3566_rock3c/image-spl-spl.cfg
image spl.img {
    size = ${BOOT_SPL_SIZE}       # 16MB
    hdimage {
        partition-table-type = "none"
        fill = "yes"              # 未使用区域填充 0
    }
    partition uboot {
        offset = 32k             # u-boot-rockchip.bin 从 32KB 开始
        image = "u-boot-rockchip.bin"
    }
}
```

**32KB 偏移的原因**：RK3566 BootROM 硬件规范要求 SPL 从 eMMC/SD 卡的 64 扇区（= 32KB）处开始读取。前 32KB 保留给 GPT/MBR 和 BootROM 参数块（IDBLOCK）。

```
# buildroot-external/board/rockchips/rk3566_rock3c/partition-spl-spl.cfg
partition spl {
    size = ${BOOT_SPL_SIZE}      # 16MB
    image = "spl.img"
    in-partition-table = "no"    # 不在 GPT 表中
    offset = 0                   # 从磁盘 0 字节开始
    holes = {"(0; 17k)", "(8M; 16M)"}
}
```

`holes`（空洞）是 genimage 特有机制，表示**在写入 spl.img 内容时，跳过这些字节范围**：
- `(0; 17k)`：保护磁盘前 17KB——这里是 MBR（512B）+ GPT 头（512B）+ GPT 分区表项（128×128B = 16KB），写 spl.img 时不能覆盖这些结构
- `(8M; 16M)`：保护磁盘 8MB~16MB 范围——这里将放置 `hassos-boot` FAT32 分区，不能被 spl 区域覆盖

结果：`u-boot-rockchip.bin` 的实际内容写入磁盘的 32KB~约9.1MB 范围，GPT 结构和 boot 分区均安全。

### 8.7.2 uboot 分区（GPT 占位）

```
partition uboot {
    size = 8M
    offset = 8M
    partition-type-uuid = "e3c9e316-0b5c-4db8-817d-f92df00215ae"  # Microsoft Reserved
    # no image = 不写入数据，数据来自 spl 区域
}
```

这个分区**只是 GPT 表中的一个占位项**，其磁盘区域内的实际数据已经由 spl 区域写入（包含 u-boot-rockchip.bin 的后半部分）。设置 `partition-type-uuid = "e3c9e316..."` (Microsoft Reserved) 是为了防止 Linux fdisk 等工具在该区域创建文件系统。

### 8.7.3 hassos-boot（引导分区）

```
partition hassos-boot {
    size = ${BOOT_SIZE}          # 16MB
    partition-type = 0xc         # MBR 类型 0x0C = FAT32 with LBA
    partition-type-uuid = "esp"  # GPT: EFI 系统分区
    partition-uuid = "b3dd0952-733c-4c88-8cba-cab9b8b4377f"
    image = "boot.vfat"
}
```

**双重类型标记**：
- `partition-type = 0xc`：MBR 兼容类型，告知 BIOS/旧式固件这是 FAT32
- `partition-type-uuid = "esp"`：GPT 标准 ESP 类型，告知 UEFI 固件这是启动分区

`boot.vfat` 内容（genimage 从 `path_boot_dir` 目录填充）：
```
boot.vfat/
├── boot.scr            ← U-Boot 引导脚本（第五章详解）
├── cmdline.txt         ← 内核命令行参数
├── rk3566-rock-3c.dtb  ← 编译后的设备树二进制
└── overlays/           ← 可选 DTB overlay 目录
```

### 8.7.4 hassos-kernel0 / kernel1（内核分区）

```
partition hassos-kernel0 {
    partition-type-uuid = "linux"
    partition-uuid = "26700fc6-b0bc-4ccf-9837-ea1a4cba3e65"
    size = ${KERNEL_SIZE}      # 24MB
    image = "kernel.img"
}
partition hassos-kernel1 {
    partition-uuid = "fc02a4f0-5350-406f-93a2-56cbed636b5f"
    size = ${KERNEL_SIZE}      # 24MB
    # 无 image = 初始空白，OTA 时写入
}
```

`kernel.img` 是内核 `Image`（29MB）经 SquashFS LZO 压缩后的 14MB 文件：

```
# images-os.cfg
image kernel.img {
    size = ${KERNEL_SIZE}     # 24MB 分配，实际 14MB 内容
    srcpath = ".../${KERNEL_FILE:-PLEASE_SPECIFY_KERNEL_FILE}"
    squashfs {
        compression = "lzo"
        block-size = 131072   # 128KB 块大小
    }
}
```

**为什么要压缩内核？** SquashFS LZO 压缩使内核从 29MB 压缩到 14MB，减少约 50% 的读取 I/O，在低速 SD 卡上可显著加快启动速度。

### 8.7.5 hassos-system0 / system1（根文件系统分区）

```
partition hassos-system0 {
    partition-type-uuid = "linux"
    partition-uuid = "8d3d53e3-6d49-4c38-8349-aff6859e82fd"
    size = ${SYSTEM_SIZE}     # 256MB
    image = ${SYSTEM_IMAGE}   # rootfs.erofs
}
partition hassos-system1 {
    partition-uuid = "a3ec664e-32ce-4665-95ea-7ae90ce9aa20"
    size = ${SYSTEM_SIZE}     # 256MB，初始空白
}
```

**UUID 硬编码与 U-Boot 的关联**：第五章的 `uboot-boot.ush` 中：
```bash
setenv bootargs_a "root=PARTUUID=8d3d53e3-6d49-4c38-8349-aff6859e82fd ro rootwait"
setenv bootargs_b "root=PARTUUID=a3ec664e-32ce-4665-95ea-7ae90ce9aa20 ro rootwait"
```

U-Boot 脚本中的 UUID 与 genimage 中的 `partition-uuid` **完全一致**——这是硬编码设计，确保 U-Boot 脚本始终能通过固定 UUID 找到对应的根文件系统分区，无论磁盘的分区号如何变化。实际文件 `rootfs.erofs`（204MB）小于 256MB 分区，余量留给增量 OTA 更新。

### 8.7.6 hassos-bootstate（引导状态分区）

```
partition hassos-bootstate {
    partition-uuid = "33236519-7f32-4dff-8002-3390b62c309d"
    size = ${BOOTSTATE_SIZE}   # 8MB
    # 无 image = 运行时由 U-Boot 写入
}
```

这个分区在镜像生成时是**完全空白**的。首次启动时 U-Boot 检测到 `BOOT_ORDER` 变量不存在，初始化为 `"A B"`，并将状态写入此分区。详见第五章的引导逻辑分析。

### 8.7.7 hassos-overlay（可写覆盖层）

```
partition hassos-overlay {
    partition-uuid = "f1326040-5236-40eb-b683-aaa100a9afcf"
    size = ${OVERLAY_SIZE}     # 96MB
    image = "overlay.ext4"
}

# images-os.cfg 中 overlay.ext4 的生成
image overlay.ext4 {
    size = ${OVERLAY_SIZE}
    empty = "yes"              # 初始为空
    ext4 {
        use-mke2fs = "yes"
        label = "hassos-overlay"
        extraargs = "-I 256 -E lazy_itable_init=0,lazy_journal_init=0"
    }
}
```

overlay 分区是 EROFS 只读根文件系统的**写时复制层**，挂载在根文件系统之上（OverlayFS 上层）。`/etc/hosts`、`/etc/resolv.conf` 等运行时需要修改的文件实际写在这里。`-I 256` 设置 inode 大小为 256 字节。

### 8.7.8 hassos-data（数据分区）

```
partition hassos-data {
    partition-uuid = "a52a4597-fa3a-4851-aefd-2fbe9f849079"
    size = ${DATA_SIZE}        # 2048MB
    image = ${DATA_IMAGE}      # data.ext4
}
```

`DATA_SIZE=2048M` 是 genimage 写入固定大小，但实际磁盘写入时 udev/systemd 在首次启动时会调用 `resize2fs` 将此分区扩展至磁盘剩余空间。`/homeassistant` 数据目录和 Docker 容器存储都在这里。

---

## 8.8 RAUC OTA 包结构

`genimage.cfg` 还生成 `.raucb` 文件（RAUC bundle）：

```
# image-raucb-spl.cfg
rauc {
    key = "/build/key.pem"       # 签名私钥（构建环境中）
    cert = "/build/cert.pem"     # 签名证书
    keyring = "${TARGET_DIR}/etc/rauc/keyring.pem"
    manifest = "${RAUC_MANIFEST}"
    file hook    { image = "rauc-hook" }       # OTA 钩子脚本
    file spl.img { image = "spl.img" }         # Bootloader 更新
    file boot.vfat { image = "boot.vfat" }     # 引导文件更新
    file kernel.img { image = "kernel.img" }   # 内核更新
    file rootfs.img { image = ${SYSTEM_IMAGE} } # 根文件系统更新
}
```

一个 `.raucb` 文件打包了 OTA 所需的所有组件。RAUC 验证签名后，将各文件写入对应的闲置槽（system1/kernel1）并更新引导状态。第十章将深入介绍 RAUC 机制。

**实际输出文件大小**：
```
haos_rk3566-rock3c-17.1.raucb  187MB    ← 包含所有 OTA 组件（无压缩）
haos_rk3566-rock3c-17.1.img.xz 1.1GB   ← 完整磁盘镜像（xz 高比例压缩）
```

---

## 8.9 `--includepath` 机制

genimage 调用中的关键参数：

```bash
--includepath "${BOARD_DIR}:${BR2_EXTERNAL_HAOS_PATH}/genimage"
```

两个路径以冒号分隔，genimage 依次在这两个目录中查找 `include()` 引用的文件：

1. `${BOARD_DIR}`（= `buildroot-external/board/rockchips/rk3566_rock3c/`）：**板级特有文件优先**
   - `image-spl-spl.cfg`（SPL 镜像定义）
   - `partition-spl-spl.cfg`（SPL 分区布局）
   - 如果有板级 `genimage.cfg` 也从这里加载
   
2. `${BR2_EXTERNAL_HAOS_PATH}/genimage/`：**通用文件兜底**
   - `hdimage-hybrid.cfg`、`partitions-os-hybrid.cfg` 等

这种搜索顺序使得不同板卡可以通过在自己的 `BOARD_DIR` 中放置同名文件来覆盖通用模板的行为，而大多数板卡共享相同的分区结构定义。

---

## 8.10 小结

rock3c 磁盘镜像的生成分为两个阶段：

```
第一阶段（images-boot.cfg）：
  u-boot-rockchip.bin → spl.img（32KB 偏移）
  boot/ 目录文件      → boot.vfat（16MB FAT32）

第二阶段（genimage.cfg）：
  kernel Image         → kernel.img（SquashFS LZO, 14MB）
  rootfs.erofs         → 直接引用
  以上所有中间文件     → haos_rk3566-rock3c-17.1.img（3GB 完整磁盘镜像）
                        + haos_rk3566-rock3c-17.1.raucb（187MB RAUC 包）
```

磁盘镜像的 9 个分区中，固定 UUID 是 U-Boot 脚本与 genimage 配置之间的**唯一协约**——移植新板卡时，如果修改了分区 UUID，必须同步修改 `uboot-boot.ush` 中的 `bootargs_a` / `bootargs_b`。

---

**下一章**：[第九章：构建脚本解析](rock3c-09-build-scripts) — 解析 `post-build.sh`、`post-image.sh`、`haos-hook.sh` 三层脚本如何协作，将根文件系统从原始 buildroot 输出转化为可引导的 HAOS 系统。
