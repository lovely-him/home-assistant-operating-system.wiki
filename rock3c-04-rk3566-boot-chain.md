# 第04章：RK3566 启动链原理

> **前置阅读**：[第03章](rock3c-03-defconfig-analysis) — 了解 defconfig 中 U-Boot 相关选项  
> **下一章**：[05_uboot_boot_script.md](rock3c-05-uboot-boot-script)

---

## 1. 为什么 Rockchip 的启动比树莓派复杂

树莓派的启动链相对简单：GPU 固件直接从 SD 卡的 FAT 分区加载内核。Rockchip SoC 的 BootROM 则有严格限制：

1. **加载地址固定**：BootROM 只会从存储介质的固定偏移处（32KB 偏移）读取第一级引导代码
2. **大小限制**：BootROM 读取的区域有大小限制（通常不超过 200KB）
3. **DRAM 未初始化**：BootROM 运行时，板上的 LPDDR4 内存尚未经过 DDR PHY 训练，无法使用 — 第一级引导必须完成 DRAM 初始化

这些限制决定了 Rockchip 必须采用多级引导设计。

---

## 2. RK3566 完整启动链

```
上电 / 复位
    │
    ▼
┌─────────────────────────────────────────────────────┐
│  BootROM（片上 ROM，32KB 左右，完全固化）              │
│  运行在 SRAM（约 200KB）                              │
│  负责：检测启动介质（SD/eMMC/SPI NOR/USB）           │
│        从介质 32KB 偏移处加载第一级引导到 SRAM        │
└────────────────────────┬────────────────────────────┘
                         │ 跳转执行
                         ▼
┌─────────────────────────────────────────────────────┐
│  TPL — Tiny Program Loader                           │
│  大小：约 32KB（严格受 SRAM 限制）                    │
│  主要工作：                                          │
│    1. 初始化 LPDDR4 DDR PHY 和控制器                 │
│    2. （可选）DDR 颗粒训练（timing calibration）      │
│    3. 加载 SPL 到刚初始化好的 DRAM 低地址             │
└────────────────────────┬────────────────────────────┘
                         │ 跳转执行（DRAM 现在可用）
                         ▼
┌─────────────────────────────────────────────────────┐
│  SPL — Secondary Program Loader                      │
│  大小：约 200KB                                      │
│  主要工作：                                          │
│    1. 初始化 eMMC/SD 控制器                          │
│    2. 从存储介质读取 ATF BL31 和 U-Boot proper        │
│    3. 跳转到 ATF BL31                               │
└────────────────────────┬────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│  ATF BL31 — ARM Trusted Firmware BL31                │
│  运行在 EL3（最高异常级别，安全监控层）                │
│  主要工作：                                          │
│    1. 初始化 TrustZone 安全资源                       │
│    2. 提供 PSCI 服务（CPU 热插拔、suspend/resume）    │
│    3. 跳转到 U-Boot（EL2 非安全世界）                 │
│  常驻内存：作为服务提供者一直在后台运行               │
└────────────────────────┬────────────────────────────┘
                         │ 切换到 EL2
                         ▼
┌─────────────────────────────────────────────────────┐
│  U-Boot proper（完整引导程序）                        │
│  大小：约 900KB                                      │
│  主要工作：                                          │
│    1. 初始化外设（时钟、GPIO、USB、以太网）           │
│    2. 执行 boot.scr 启动脚本（A/B 槽选择）           │
│    3. 加载 Linux 内核 Image 到 DRAM                  │
│    4. 加载 DTB（rk3566-rock-3c.dtb）到 DRAM         │
│    5. 调用 booti 跳转到内核                          │
└────────────────────────┬────────────────────────────┘
                         │ 切换到 EL1
                         ▼
                   Linux Kernel
```

---

## 3. `u-boot-rockchip.bin` 的内部结构

Buildroot 最终生成的引导程序文件是 `u-boot-rockchip.bin`（大小约 9.1MB），这是 Rockchip 特有的打包格式，**将多个阶段打包为一个文件**：

```
u-boot-rockchip.bin 内部布局
─────────────────────────────────
偏移 0x0          : idbloader 头（Rockchip 引导魔数）
偏移 0x0 ~ 0x8000 : TPL 阶段代码（DRAM 初始化，32KB 以内）
偏移 0x8000 ~     : SPL 阶段代码
                    ├── SPL 可执行段
                    └── ATF BL31（bl31.elf，393KB）嵌入 SPL 的 FIT image
偏移 0x200000 ~   : U-Boot proper（含 DTB）
─────────────────────────────────
```

这个文件由 U-Boot 的构建脚本（`make rock-3c-rk3566_defconfig && make`）自动生成，Buildroot 通过 `BR2_TARGET_UBOOT_FORMAT_CUSTOM_NAME="u-boot-rockchip.bin"` 指定收集这个文件。

### 3.1 TPL/SPL/ATF 的构建依赖关系

defconfig 中的三行选项直接决定了这个打包过程能否成功：

```kconfig
BR2_TARGET_UBOOT_NEEDS_ATF_BL31=y      # 需要 ATF BL31 ELF（output/images/bl31.elf）
BR2_TARGET_UBOOT_NEEDS_ATF_BL31_ELF=y  # 以 ELF 格式提供（SPL 会解析 ELF 加载段地址）
BR2_TARGET_UBOOT_NEEDS_TPL=y           # 需要 U-Boot 内置的 TPL（DRAM 初始化）
```

Buildroot 在构建 U-Boot 之前，会先构建 `rockchip-blobs` 包获得 ATF BL31（`bl31.elf`，放在 `output/images/`），然后在编译 U-Boot 时把 `BL31=$(BINARIES_DIR)/bl31.elf` 传给 U-Boot Makefile。

---

## 4. SPL 分区在磁盘上的位置

BootROM 要求引导代码在存储介质的 **32KB 偏移**处，这是 Rockchip 的硬件规定。

`board/rockchips/rk3566_rock3c/` 中有两个配置文件精确定义了 SPL 在磁盘镜像中的位置：

### 4.1 `image-spl-spl.cfg` — 定义 `spl.img` 的内容

```
image spl.img {
    size = ${BOOT_SPL_SIZE}          # = 16MB（来自 board/rockchips/rk3566_rock3c/meta）

    hdimage {
        partition-table-type = "none"  # spl.img 内部没有分区表
        fill = "yes"                   # 未写入区域填充为零
    }

    partition uboot {
        offset = 32k                   # ← 关键：写入偏移 32KB
        image = "u-boot-rockchip.bin"  # 写入上述 9.1MB 的组合文件
    }
}
```

`spl.img` 本质上是一个 16MB 的裸块镜像：前 32KB 是零（给 GPT 分区表头用），32KB 处开始是 `u-boot-rockchip.bin`。

### 4.2 `partition-spl-spl.cfg` — 定义 `spl.img` 如何写入磁盘

```
partition spl {
    size = ${BOOT_SPL_SIZE}      # 16MB
    image = "spl.img"
    in-partition-table = "no"    # ← 不出现在 GPT 分区表中（避免分区工具误操作）
    offset = 0                   # 从磁盘起始处写入
    holes = {"(0; 17k)", "(8M; 16M)"}  # 这两个区间不被覆盖（见下文说明）
}

partition uboot {
    size = 8M
    offset = 8M
    partition-type-uuid = "e3c9e316-0b5c-4db8-817d-f92df00215ae"  # MS 保留分区类型
    # 无 image —— 数据已经来自 spl.img
}
```

**`holes` 的含义**：

- `(0; 17k)`：磁盘 0 ~ 17KB 区间保留不写（这里是 GPT 分区表头，后续 genimage 会在这里写入 Hybrid GPT 表）
- `(8M; 16M)`：8MB ~ 16MB 区间保留不写（这里给 `hassos-boot` FAT32 分区使用，不应被 SPL 镜像覆盖）

**`partition uboot` 的含义**：

这个分区条目在 GPT 表中占位（类型是 MS 保留分区），但它本身没有 `image` 字段——实际数据已经通过 `spl.img` 在 32KB 偏移处写入了。这个 GPT 条目的存在是为了让分区工具知道 8M 区间被占用，不要分配给其他分区。

注释里的 FIXME 说明了 `_fix_disk_spl_gpt` 函数会在最终镜像写入后修正这个分区条目的类型。

---

## 5. 磁盘启动流程的硬件视角

```
上电后 BootROM 执行（假设从 microSD 卡启动）：
  1. 尝试 SPI NOR → 找到 SPI NOR 则从 SPI 启动
  2. 尝试 eMMC → 找到 eMMC 则从 eMMC 启动
  3. 尝试 SD 卡 → 找到 SD 卡则从 SD 卡启动（当前场景）
  4. 全部失败 → 进入 Maskrom USB 烧录模式

从 SD 卡启动时：
  BootROM 读取 SD 卡物理偏移 32KB 处→ 找到 TPL idbloader 头 → 加载到 SRAM
  TPL 初始化 LPDDR4 → SPL 加载 ATF+U-Boot → ...（见第2节流程图）
```

`BOOT_SPL_SIZE=16M` 和 `BOOT_SPL=true` 这两个参数来自 `board/rockchips/rk3566_rock3c/meta`，告诉构建脚本这块板使用 SPL 启动方式，需要生成 16MB 的 SPL 分区。

---

## 6. 与非 Rockchip 平台的对比

了解 Rockchip 启动链后，也可以理解其他平台为何不需要 SPL：

| 平台 | 启动链 | BOOT_SPL |
|------|--------|---------|
| RK3566 (Rock3C) | BootROM → TPL → SPL → ATF → U-Boot | `true`，16M |
| 树莓派 4 | GPU 固件 → U-Boot | `false` |
| x86-64 | UEFI → GRUB | `false` |

在 genimage 模板中，`BOOT_SPL=true` 会触发包含 `image-spl-spl.cfg` 而不是 `image-spl-nospl.cfg`，直接体现在磁盘布局的差异上（第08章详细展开）。

---

> **下一章**：[第05章 — U-Boot 启动脚本与 A/B 槽位](rock3c-05-uboot-boot-script)
