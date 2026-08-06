# RK3326 开发板 DDR 信息查询与 Loader 生成指南

> 日期：2026-03-11
> 设备：KYX-T7Y (RK3326, Android 系统)
> 目标：通过 ADB 查询 DDR 信息并生成用于 RKDevTool 的 Loader 文件

---

## 1. 背景与目标

### 1.1 设备信息

**硬件**：
- 产品型号：KYX-T7Y
- 芯片平台：RK3326
- 当前系统：Android (内核 4.4.138)
- 连接方式：ADB over USB

**问题**：
- 无厂家技术资料
- 不清楚 DDR 类型和频率
- 需要生成 Loader 文件用于 Maskrom 模式烧录

### 1.2 目标

生成用于 RKDevTool "高级功能" → "下载Boot" 的 Loader 文件，该文件可以：
- 在 Maskrom 模式下初始化 DDR 到 RAM
- 不写入 eMMC，仅用于临时引导
- 为后续镜像烧录做准备

### 1.3 前置条件

- ADB 工具已安装
- 设备已开启 ADB 调试
- USB 连接正常
- 有可用的 rockchip-blobs 资源（包含 RK3326 的 DDR bin 和工具）

---

## 2. 通过 ADB 查询 DDR 信息

### 2.1 查询命令

**硬件信息查询**：
```bash
adb shell cat /proc/cpuinfo | grep -E "Hardware|Revision|Serial|Model"
```

**内核日志查询**（查找 DDR/DRAM 相关信息）：
```bash
adb shell dmesg | grep -i "ddr\|dram\|memory" | head -30
```

**设备树兼容性查询**：
```bash
adb shell "cat /proc/device-tree/compatible" 2>/dev/null | tr '\0' '\n'
```

**系统属性查询**：
```bash
adb shell getprop | grep -E "ddr|mem|ram"
adb shell getprop ro.product.model
adb shell getprop ro.product.board
adb shell getprop ro.board.platform
```

**内存信息查询**：
```bash
adb shell cat /proc/meminfo | head -20
```

### 2.2 查询结果分析

**设备树兼容性**：
```
rockchip,rk3326-evb-lp3-v10
rockchip,rk3326
```

**关键发现**：
- `lp3` 标识表明使用 **LPDDR3** 内存
- `evb` 表示基于官方评估板设计

**内存容量**：
```
MemTotal: 979204 kB  (约 956 MB)
```

从内核日志：
```
Memory: 957112K/1015808K available
```

实际物理内存约 **1GB**（部分被保留用于 CMA、内核等）。

**系统属性**：
```
ro.product.cmcc_ram: 1GB
ro.product.model: KYX-T7Y
ro.board.platform: rk3326
```

**DDR 频率推断**：
根据 rockchip-blobs 中 RK3326 的可用资源，标准配置为 **333MHz**（文件名：`rk3326_ddr_333MHz_v2.08.bin`）。

### 2.3 结论

- 芯片：RK3326
- 内存类型：LPDDR3
- 内存容量：1GB
- DDR 频率：333MHz
- 对应 DDR bin：`rk3326_ddr_333MHz_v2.08.bin`

---

## 3. 生成 Loader 文件

### 3.1 定位 RK3326 资源文件

**rockchip-blobs 目录结构**：
```
output/build/rockchip-blobs-b4558da0860ca48bf1a571dd33ccba580b9abe23/
├── bin/rk33/
│   ├── rk3326_ddr_333MHz_v2.08.bin          (DDR 初始化程序, 9.8K)
│   ├── rk3326_usbplug_v1.36.bin             (USB 插件, 165K)
│   ├── rk3326_miniloader_v1.35.bin          (MiniLoader, 159K)
│   ├── rk3326_bl31_v1.33.elf                (ARM Trusted Firmware)
│   └── rk3326_bl32_v2.14.bin                (Secure OS)
├── RKBOOT/
│   ├── RK3326MINIALL.ini                    (标准配置)
│   ├── RK3326AARCH32MINIALL.ini             (32位配置)
│   └── RK3326MINIALL_SLC.ini                (SLC 配置)
└── tools/
    └── boot_merger                           (打包工具)
```

**查找命令**：
```bash
# 查找 RK3326 相关文件
find output/build/rockchip-blobs-* -name "*rk3326*" -type f

# 查找 INI 配置
find output/build/rockchip-blobs-*/RKBOOT -name "*3326*.ini"
```

### 3.2 INI 配置文件内容

**RK3326MINIALL.ini**：
```ini
[CHIP_NAME]
NAME=RK3326

[VERSION]
MAJOR=1
MINOR=35

[CODE471_OPTION]
NUM=1
Path1=bin/rk33/rk3326_ddr_333MHz_v2.08.bin
Sleep=1

[CODE472_OPTION]
NUM=1
Path1=bin/rk33/rk3326_usbplug_v1.36.bin

[LOADER_OPTION]
NUM=2
LOADER1=FlashData
LOADER2=FlashBoot
FlashData=bin/rk33/rk3326_ddr_333MHz_v2.08.bin
FlashBoot=bin/rk33/rk3326_miniloader_v1.35.bin

[OUTPUT]
PATH=rk3326_loader_v2.08.135.bin

[FLAG]
RC4_OFF=true
```

**配置说明**：
- `CODE471_OPTION`：DDR 初始化程序（333MHz LPDDR3）
- `CODE472_OPTION`：USB 通信插件
- `LOADER_OPTION`：打包 FlashData (DDR init) 和 FlashBoot (MiniLoader)
- `OUTPUT`：生成文件名，版本号 v2.08.135 = DDR v2.08 + MiniLoader v1.35

### 3.3 执行生成

**生成命令**：
```bash
cd output/build/rockchip-blobs-b4558da0860ca48bf1a571dd33ccba580b9abe23
./tools/boot_merger RKBOOT/RK3326MINIALL.ini
```

**输出**：
```
********boot_merger ver 1.31********
Info:Pack loader ok.
```

**生成文件**：
```bash
ls -lh rk3326_loader_v2.08.135.bin
# -rw-rw-r-- 1 user user 347K  3月 11 09:50 rk3326_loader_v2.08.135.bin
```

### 3.4 文件组成

**rk3326_loader_v2.08.135.bin** (347KB) 包含：
- **DDR 初始化程序**：`rk3326_ddr_333MHz_v2.08.bin` (9.8K)
  - 用途：初始化 LPDDR3 到 333MHz
  - 执行位置：SRAM（由 BootROM 加载）
- **USB 插件**：`rk3326_usbplug_v1.36.bin` (165K)
  - 用途：USB 通信协议支持
- **MiniLoader**：`rk3326_miniloader_v1.35.bin` (159K)
  - 用途：简化的引导加载器，支持 USB 下载模式

**文件格式**：Rockchip 专有打包格式，带有文件头，适用于 RKDevTool GUI。

---

## 4. 在 RKDevTool 中使用

### 4.1 操作步骤

**前提条件**：
- 设备已进入 Maskrom 模式（短接 eMMC CLK 测试点或 eMMC 为空）
- RKDevTool 显示"发现一个 MASKROM 设备"

**操作流程**：

1. 打开 RKDevTool，切换到"高级功能"页面

2. 点击"选择"按钮，选择生成的 Loader 文件：
   ```
   rk3326_loader_v2.08.135.bin
   ```

3. 点击"下载Boot"按钮

4. 等待上传完成，RKDevTool 显示：
   ```
   下载Boot成功
   ```

5. 此时设备状态仍显示"MASKROM 设备"（不会变为"LOADER 设备"）

### 4.2 作用说明

**"下载Boot" 的作用**：
- 将 Loader 文件上传到设备的 **RAM**（不写入 eMMC）
- 执行 DDR 初始化程序，将 LPDDR3 初始化到 333MHz
- 加载 MiniLoader 和 USB 插件到内存
- 为后续烧录操作准备好内存环境

**与 Loader 模式的区别**：

| 项目 | Maskrom + 下载Boot | Loader 模式 |
|------|-------------------|-------------|
| DDR 初始化 | 通过上传的 Loader 临时初始化 | eMMC 中的引导程序已初始化 |
| 引导程序来源 | RAM（临时） | eMMC（持久） |
| 设备状态显示 | MASKROM 设备 | LOADER 设备 |
| 适用场景 | eMMC 为空或损坏 | eMMC 有正常引导程序 |

### 4.3 后续操作

完成"下载Boot"后，可以进行：

1. **烧录全盘镜像**：
   - 切换到"下载镜像"页面
   - 只勾选 Image 行，地址 `0x00000000`
   - 选择镜像文件（如 `haos_*.img`）
   - 勾选"强制按地址写"
   - 点击"执行"

2. **烧录分区镜像**：
   - 在"下载镜像"页面配置各分区
   - 分别指定 uboot.img, boot.img, rootfs.img 等

### 4.4 注意事项

**Loader 文件格式要求**：
- RKDevTool GUI 需要打包格式（通过 `boot_merger` 生成）
- 如果使用原始 SPL 文件（如 `rk3326_miniloader_v1.35.bin`），会报错：
  ```
  创建IMAGE对象失败,停止执行!
  ```

**Maskrom 模式必须先下载 Boot**：
- 根据文档《Rockchip 设备烧录指南》，Maskrom 模式下 DDR 未初始化
- 必须先执行"下载Boot"初始化 DDR，否则无法进行后续烧录
- 这是 Maskrom 模式和 Loader 模式的关键区别

---

**文档版本**：v1.0（2026-03-11）

**相关文档**：
- 《Rockchip 设备烧录指南》- Maskrom/Loader 模式详解、boot_merger 使用
- 《X88Pro13 eMMC 启动失败问题排查》- DDR 频率问题、ddrbin_tool 使用

