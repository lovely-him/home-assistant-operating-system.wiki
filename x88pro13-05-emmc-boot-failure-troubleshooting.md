# X88Pro13 eMMC 启动失败问题排查

> 日期：2026-03-03
> 硬件：X88Pro13 (RK3528, 2GB DDR3)
> 问题：eMMC 启动失败，SD 卡能启动

---

## 1. 问题与原因

### 1.1 症状

**现象**：
- SD 卡启动：正常
- eMMC 启动：内核在 `Starting kernel ...` 后完全无输出，系统停止响应

**关键日志**：
```
U-Boot 2025.07 (Feb 28 2026 - 04:48:35 +0000)
DRAM:  2 GiB
...
Starting kernel ...

（此处无任何输出）
```

### 1.2 根本原因

**DDR 频率不匹配**：
- HAOS 默认使用 Rockchip 官方 rkbin 的 DDR 初始化程序：**1056MHz**
- X88Pro13 硬件只支持：**786MHz**
- 原厂 Android 固件使用：**786MHz**

**故障机制**：
1. U-Boot 使用 1056MHz 初始化 DDR，短时间内可以工作
2. U-Boot 成功加载内核和设备树（简单内存操作）
3. 内核启动后需要大量内存操作（初始化、解压、分配）
4. DDR 不稳定导致内存错误，内核在串口初始化前崩溃
5. 因此无任何内核日志输出

### 1.3 诊断关键

**如何发现是 DDR 频率问题**：

对比 SD 卡和 eMMC 启动日志，发现关键差异：

| 项目 | SD 卡启动 | eMMC 启动 |
|------|----------|-----------|
| DDR 版本 | V1.04 (2023-04-08) | v1.11 (2025-02-26) |
| DDR 频率 | **786MHz** | **1056MHz** |
| U-Boot 版本 | 2017.09 (原厂) | 2025.07 (HAOS) |
| 内核输出 | 正常 | 无输出 |

**关键发现**：SD 卡启动时实际使用的是 eMMC 中原厂 Android 固件的引导程序（786MHz），而不是 HAOS 镜像的引导程序（1056MHz）。这解释了为什么 SD 卡能启动。

---

## 2. 解决方案

### 2.1 生成 786MHz DDR 文件

使用 Rockchip 提供的 `ddrbin_tool.py` 修改 DDR 频率。

**步骤**：

```bash
cd output/build/rockchip-blobs-*/tools

# 创建配置文件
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

**验证输出**：
```
new ddrbin version information: DDR 56f70fd2ad huan.he 26/03/03-11:36.30,fwver: v1.11
```

时间戳更新为修改时间，版本号保持 v1.11。

### 2.2 放置文件到板级目录

将生成的 786MHz DDR 初始化文件放置到板级目录：

```bash
mkdir -p buildroot-external/board/rk3528_tvbox_x88pro13/rkbin/bin/rk35/
cp output/build/rockchip-blobs-*/bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin \
   buildroot-external/board/rk3528_tvbox_x88pro13/rkbin/bin/rk35/
```

**注意**：不要放在 `patches/rockchip-blobs/` 目录下。Buildroot 的补丁机制只处理 `.patch`、`.diff` 等文本补丁文件，会跳过 `.bin` 等二进制文件（源码：`buildroot/support/scripts/apply-patches.sh:96-98`）。

### 2.3 配置 defconfig

修改 `buildroot-external/configs/rk3528_tvbox_x88pro13_defconfig`：

```bash
BR2_PACKAGE_ROCKCHIP_BLOBS_TPL="../../../buildroot-external/board/rk3528_tvbox_x88pro13/patches/rockchip-blobs/bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin"
```

**路径说明**：
- 从 rockchip-blobs 构建目录：`/build/output/build/rockchip-blobs-xxx/`
- 向上 3 级到达：`/build/`
- 拼接相对路径：`buildroot-external/board/rk3528_tvbox_x88pro13/patches/rockchip-blobs/bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin`
- 最终路径：`/build/buildroot-external/board/rk3528_tvbox_x88pro13/patches/rockchip-blobs/bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin`

### 2.4 重新构建镜像

在构建容器内执行：

```bash
# 进入构建容器
./scripts/enter.sh

# 重新加载配置（修正容器内路径）
make rk3528_tvbox_x88pro13-config

# 清理 rockchip-blobs 包
make rockchip-blobs-dirclean

# 重新构建
make
```

**构建输出验证**：
```bash
# 检查生成的 DDR 初始化程序
ls -lh output/images/ram_init.bin
# 应该是 60K 大小

# 检查镜像
ls -lh output/images/haos_rk3528_tvbox_x88pro13-17.1.img.xz
```

---

## 3. 关键注意事项

### 3.1 Buildroot 补丁机制的限制

**错误做法**：
```bash
# 手动拷贝到编译路径
cp rk3528_ddr_786MHz_v1.11_modified.bin output/build/rockchip-blobs-xxx/bin/rk35/
# 和 `BR2_PACKAGE_ROCKCHIP_BLOBS_ATF` 类似的认为已经存在
BR2_PACKAGE_ROCKCHIP_BLOBS_ATF="bin/rk35/rk3528_bl31_v1.20.elf"
BR2_PACKAGE_ROCKCHIP_BLOBS_TPL="bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin"
```

**原因**：
- Buildroot 的 `apply-patches.sh` 脚本只处理补丁文件（`.patch`、`.diff`、`.gz`、`.bz2`、`.xz`、`.zip`、`.Z`）
- 其他文件类型会被跳过，输出：`Unsupported file type for ${path}/${patch}, skipping`
- 源码位置：`buildroot/support/scripts/apply-patches.sh:96-98`

**正确做法**：
- 将文件放在独立的板级目录（如 `rkbin/`）
- 使用相对路径在 defconfig 中引用

### 3.2 相对路径配置

**路径计算**：

从 rockchip-blobs 构建目录到文件的相对路径：

```
/build/output/build/rockchip-blobs-xxx/  (起点)
    ↑ ../  (第1级)
/build/output/build/
    ↑ ../  (第2级)
/build/output/
    ↑ ../  (第3级)
/build/
    ↓ buildroot-external/board/rk3528_tvbox_x88pro13/patches/rockchip-blobs/bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin
```

**结果**：`../../../buildroot-external/board/rk3528_tvbox_x88pro13/patches/rockchip-blobs/bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin`

**常见错误**：
- 使用 4 级（`../../../../`）会到达根目录 `/`，导致路径错误
- 使用 2 级（`../../`）只到达 `/build/output/`，找不到 `buildroot-external/`

**验证方法**：
构建后检查 `output/build/rockchip-blobs-xxx/bin/rk35/` 目录，**不会**看到 `rk3528_ddr_786MHz_v1.11_modified.bin` 文件，因为它不会被复制到构建目录，而是通过相对路径直接引用。

### 3.3 验证方法

**启动日志验证**：

烧录新镜像到 eMMC 后，查看 UART 启动日志：

```
DDR 56f70fd2ad huan.he 26/03/03-11:36.30,fwver: v1.11
LP4/4x derate en, other dram:1x trefi
ddrconfig:3
DDR3, 324MHz
BW=32 Col=11 Bk=8 CS0 Row=15 CS=1 Size=2048MB
...
change to: 786MHz(final freq)
...
U-Boot SPL 2025.07 (Feb 28 2026 - 04:48:35 +0000)
Trying to boot from MMC1
...
Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd034]
[    0.000000] Linux version 6.18.13-haos ...
[    0.000000] Machine model: X88Pro13 RK3528 TV Box
```

**验证要点**：
1. ✅ DDR 时间戳为修改时间（如 `26/03/03-11:36.30`）
2. ✅ DDR 最终频率为 `786MHz(final freq)`
3. ✅ 内核正常输出启动日志
4. ✅ 系统成功启动到 Home Assistant

---

## 附录：启动日志对比

### 修复前（1056MHz DDR，启动失败）

```
DDR 56f70fd2ad huan.he 25/02/26-09:55:30,fwver: v1.11
LP4/4x derate en, other dram:1x trefi
ddrconfig:3
DDR3, 324MHz
BW=32 Col=11 Bk=8 CS0 Row=15 CS=1 Size=2048MB
...
change to: 1056MHz(final freq)
...
U-Boot SPL 2025.07 (Feb 28 2026 - 04:48:35 +0000)
Trying to boot from MMC1
...
U-Boot 2025.07 (Feb 28 2026 - 04:48:35 +0000)

DRAM:  2 GiB
...
Starting kernel ...

（此处无任何输出，系统停止响应）
```

### 修复后（786MHz DDR，启动成功）

```
DDR 56f70fd2ad huan.he 26/03/03-11:36.30,fwver: v1.11
LP4/4x derate en, other dram:1x trefi
ddrconfig:3
DDR3, 324MHz
BW=32 Col=11 Bk=8 CS0 Row=15 CS=1 Size=2048MB
...
change to: 786MHz(final freq)
...
U-Boot SPL 2025.07 (Feb 28 2026 - 04:48:35 +0000)
Trying to boot from MMC1
...
U-Boot 2025.07 (Feb 28 2026 - 04:48:35 +0000)

DRAM:  2 GiB
...
Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd034]
[    0.000000] Linux version 6.18.13-haos (builder@ade3a3308835) ...
[    0.000000] Machine model: X88Pro13 RK3528 TV Box
[    0.000000] earlycon: uart8250 at MMIO32 0x00000000ff9f0000 (options '')
[    0.000000] printk: legacy bootconsole [uart8250] enabled
...
（系统正常启动）
```

**关键差异**：
- DDR 时间戳：`25/02/26-09:55:30` → `26/03/03-11:36.30`
- DDR 频率：`1056MHz` → `786MHz`
- 内核输出：无 → 正常

---

**文档版本**：v2.0（2026-03-03）
**相关文档**：
- 《Buildroot make 命令参考》- 如何清理重建 rockchip-blobs
- 《Rockchip 设备烧录指南》- ddrbin_tool 使用方法、生成 Loader 文件
