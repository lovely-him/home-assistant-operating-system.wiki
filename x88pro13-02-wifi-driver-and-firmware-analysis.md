# X88Pro13 WiFi/BT 技术分析与移植评估

## 1. 硬件信息

### 1.1 芯片规格

| 属性 | 值 |
|------|-----|
| 芯片型号 | Seekwave SV6160LITE |
| 固件标识 | SWT6621S |
| 接口类型 | SDIO 2.0 |
| SDIO Vendor ID | 0x1FFE |
| SDIO Device ID | 0x6621 |
| 功能 | WiFi + 蓝牙组合芯片 |

**识别来源**：

1. UART 启动日志（原生系统）：
```
[SKWSDIO INFO] skw_sdio_probe: func->class=0, vendor=0x1ffe, device=0x6621, func_num=0x0001
[SKWSDIO INFO] check_chipid: Chip id:SV6160LITE used SDIO20
[SKWSDIO INFO] skw_sdio_probe: SV6160LITE chip
```

2. SDIO 设备枚举（通过 ADB 验证）：
```
SDIO_CLASS=00
SDIO_ID=1FFE:6621
SDIO_REVISION=0.0
MODALIAS=sdio:c00v1FFEd6621
```

3. 原生系统加载的驱动模块：
```
swt6621s_wifi         540672  0
skw_sdio_lite         159744  8
```

### 1.2 模块层级关系

WiFi 模块型号（PCB 丝印）和内部芯片型号是不同层级的标识：

```
EA6521QF (WiFi 模块型号, PCB 丝印标识)
  └── Seekwave SV6160LITE (内部芯片型号, 驱动识别)
        └── SWT6621S (固件/驱动标识符)
```

**说明**：
- **EA6521QF**：WiFi 模块的商业型号，印刷在 PCB 上
- **SV6160LITE**：Seekwave 公司的芯片型号，驱动通过 SDIO 枚举识别
- **SWT6621S**：固件文件和驱动模块使用的标识符

### 1.3 X88Pro13 版本对比

X88Pro13 不同硬件版本使用了不同的 WiFi 模块，导致驱动支持情况差异显著。

| 板版本 | WiFi 模块 | 内部芯片 | 驱动模块 | Armbian 支持状态 |
|--------|----------|---------|---------|----------------|
| **v1.7** (当前设备) | EA6521QF | Seekwave SV6160LITE | skw_sdio + swt6621s_wifi | ❌ 需要移植 |
| v1.2 | LGX8800D | AIC8800 系列 | aic8800_fdrv | ✅ 可用（radxa-aic8800 扩展） |
| v1.4 | EA6521 | 可能是 Seekwave SV6160 | 未知 | ❌ 论坛报告不可用 |

**版本识别方法**：
- PCB 上的版本标识（如 "v1.7"）
- WiFi 模块丝印（如 "EA6521QF"）
- 通过 SDIO ID 识别芯片（1FFE:6621 = Seekwave）

**注意**：
- DTS compatible 字符串 `rockchip,rk3528-hugsun-x88pro-ddr4-v10` 中的 "v10" 是设备树板型标识，不是 PCB 版本号
- v1.4 的 EA6521 模块可能与 v1.7 的 EA6521QF 是同系列，但论坛用户未深入到芯片层面识别

**来源**：[Armbian 论坛 - X88 Pro 13 RK3528 board](https://forum.armbian.com/topic/37232-rupa-x88-pro-13-rk3528-board-with-images/)

## 2. 原生系统资源

### 2.1 驱动与固件位置

**驱动模块**（位于 `/vendor_dlkm/lib/modules/`）：

| 模块文件 | 大小 | 编译内核 | 运行状态 | 说明 |
|---------|------|---------|---------|------|
| `swt6621s_wifi.ko` | 924 KB | 5.10.157+ | 已加载 | WiFi 主驱动 |
| `skw_sdio_lite.ko` | 320 KB | 5.10.157+ | 已加载 | SDIO 精简传输层 |
| `skw_sdio.ko` | 251 KB | 5.10.157+ | 未加载 | SDIO 完整传输层（备用） |
| `skw.ko` | 696 KB | 5.10.157+ | 未加载 | 核心模块（备用） |

**模块依赖关系**：
```
skw_sdio_lite.ko (8 个依赖)
  └── swt6621s_wifi.ko (0 个依赖)
```

**固件文件**（位于 `/vendor/etc/firmware/`）：

| 文件类型 | 文件名 | 说明 |
|---------|--------|------|
| **核心固件** | `SWT6621S_DRAM_SDIO.bin` | DRAM 固件（芯片主程序） |
| | `SWT6621S_IRAM_SDIO.bin` | IRAM 固件（芯片引导程序） |
| | `SWT6621S_NV_SDIO.bin` | NV 配置（校准参数，二进制） |
| | `SWT6621S_NV_SDIO.ini` | NV 配置（文本格式） |
| **校准变体** | `SWT6621S_NV_SDIO_ALONE.bin` | 独立天线模式 NV |
| | `SWT6621S_NV_SDIO_SHARE.bin` | 共享天线模式 NV |
| | `SWT6621S_NV_for_test_alone.bin` | 测试用 NV（独立天线） |
| | `SWT6621S_NV_for_test_share.bin` | 测试用 NV（共享天线） |
| **校准数据** | `SWT6621S_SEEKWAVE_R00000.bin` + `.ini` | 校准数据 rev0 |
| | `SWT6621S_SEEKWAVE_R00001.bin` + `.ini` | 校准数据 rev1 |
| | `SWT6621S_SEEKWAVE_R04000.bin` + `.ini` | 校准数据 rev4000 |
| | `SWT6621S_SEEKWAVE_R04001.bin` + `.ini` | 校准数据 rev4001 |

**蓝牙配置**：
- `/vendor/etc/bluetooth/skwbt.conf` — Seekwave 蓝牙配置文件

**注意**：
- 驱动模块编译目标为 Rockchip vendor BSP kernel 5.10.157+
- 固件文件命名包含 "S" 后缀（SWT6621**S**），与部分开源驱动使用的 SWT6621（无 S）略有差异

### 2.2 资源提取方法

#### 方法 1：解包 super.img（推荐）

原生系统使用 Android 动态分区（super.img），需要解包后才能访问 vendor 分区。

```bash
# 1. 转换 sparse image 为 raw image
simg2img super.img super_raw.img

# 2. 解包 super 分区（需要 lpunpack 工具）
# Ubuntu: apt install android-sdk-libsparse-utils
# 或从 Android platform-tools 获取
lpunpack super_raw.img super_parts/

# 3. 挂载 vendor 分区提取固件
sudo mount -o loop,ro super_parts/vendor.img /mnt/vendor
cp /mnt/vendor/etc/firmware/SWT6621S_*.bin ./firmware/
cp /mnt/vendor/etc/firmware/SWT6621S_*.ini ./firmware/
sudo umount /mnt/vendor

# 4. 挂载 vendor_dlkm 分区提取驱动模块
sudo mount -o loop,ro super_parts/vendor_dlkm.img /mnt/vendor_dlkm
cp /mnt/vendor_dlkm/lib/modules/skw*.ko ./modules/
cp /mnt/vendor_dlkm/lib/modules/swt6621s_wifi.ko ./modules/
sudo umount /mnt/vendor_dlkm
```

**优势**：
- 可靠性高，可提取完整的固件和驱动
- 不依赖设备运行状态
- 可批量提取所有文件

**前提条件**：
- 需要原生系统的 super.img 镜像文件
- 需要 lpunpack 工具（Android SDK 或第三方实现）

#### 方法 2：串口 base64 传输（备选）

如果无法获取 super.img，可通过串口终端使用 base64 编码传输文件。

```bash
# 在串口终端执行（逐个文件）
base64 /vendor/etc/firmware/SWT6621S_DRAM_SDIO.bin
base64 /vendor/etc/firmware/SWT6621S_IRAM_SDIO.bin
base64 /vendor/etc/firmware/SWT6621S_NV_SDIO.bin

# 在主机端解码保存
echo "<base64_output>" | base64 -d > SWT6621S_DRAM_SDIO.bin
```

**限制**：
- 传输速度慢（串口波特率限制）
- 大文件容易出错（需要分段传输）
- 需要手动处理每个文件

#### 方法 3：ADB pull（已验证不可用）

```bash
# 尝试通过 ADB 提取（在 recovery 模式下失败）
adb pull /vendor/etc/firmware/SWT6621S_DRAM_SDIO.bin ./firmware/
adb pull /vendor_dlkm/lib/modules/swt6621s_wifi.ko ./modules/
```

**失败原因**：
- 设备处于 recovery 模式时 `/vendor` 分区未挂载
- 即使在正常模式，vendor 分区可能有 SELinux 访问限制

## 3. 开源驱动方案

### 3.1 驱动仓库

**项目信息**：
- 仓库：[daeiron/ea6x21qx_driver](https://github.com/daeiron/ea6x21qx_driver)
- 描述：SeekWave EA6x21QX WiFi/BT driver
- 语言：C（99.5%）
- 许可：开源
- 最后更新：2025 年 9 月

**芯片兼容性**：
- 目标芯片：EA6x21QX 系列
- 与 X88Pro13 的关系：EA6521QF 属于 EA6x21QX 系列，理论上兼容
- 固件标识：驱动使用 SWT6621（无 S 后缀），设备使用 SWT6621S（有 S 后缀）

**原始目标平台**：
- CoreELEC (Amlogic aarch64)
- 需要移植到 Rockchip RK3528 平台

### 3.2 驱动架构

驱动分为两个独立的内核模块：

```
drivers/seekwaveplatform/   → skw_sdio.ko
  ├── sdio/                     SDIO 总线驱动
  ├── skwutil/                  工具函数
  └── usb/                      USB 接口（本项目不使用）

drivers/skwifi/             → skw_wifi.ko
  ├── skw_cfg80211.c            cfg80211 接口（标准 Linux 无线框架）
  ├── skw_tx.c / skw_rx.c       数据收发
  ├── skw_mlme.c                MAC 层管理
  ├── skw_calib.c               校准功能
  └── skw_vendor.c              厂商命令
```

**模块交互**：
```
skw_sdio.ko (BSP 层)
  ├── SDIO 总线通信
  ├── 固件加载（request_firmware）
  ├── 电源控制
  └── 注册 platform_device ("sv6160_wireless1")
       ↓
skw_wifi.ko (协议栈层)
  ├── 绑定 platform_driver
  ├── cfg80211 接口（标准 Linux 无线 API）
  ├── netdev 操作
  └── 数据收发
```

**接口标准化程度**：

| 组件 | 接口类型 | 可移植性 |
|------|---------|---------|
| SDIO 总线 | 标准 Linux SDIO API | ✅ 高 |
| WiFi 协议栈 | cfg80211 标准接口 | ✅ 高 |
| 固件加载 | request_firmware() | ✅ 高 |
| 电源控制 | Amlogic 私有函数 | ❌ 需替换 |
| 蓝牙 | 私有字符设备 | ⚠️ 非标准 HCI |

**蓝牙实现方式**：
- 不使用标准 HCI（Host Controller Interface）
- 通过私有字符设备 `sv6160_btdriver` 暴露接口
- 需要厂商提供的用户空间守护进程
- 无法使用标准 BlueZ 工具链

### 3.3 内核兼容性

**支持的内核版本范围**：

驱动代码中包含多个 `LINUX_VERSION_CODE` 检查，显式处理了不同内核版本的 API 差异：

| 内核版本 | 涉及 API | 处理状态 |
|---------|---------|---------|
| 4.4.0+ | page_frag_cache | ✅ 已适配 |
| 4.11.0+ | sched/clock.h 头文件 | ✅ 已适配 |
| 5.6.0+ | proc_ops vs file_operations | ✅ 已适配 |
| 5.9.0+ | sched_set_fifo_low() | ✅ 已适配 |
| 5.10.0+ | mmc_sw_reset() 签名变化 | ✅ 已适配 |
| 5.11.0+ | ktime_get_real_seconds() | ✅ 已适配 |
| 5.15.0+ | ndo_siocdevprivate, cfg80211 新签名 | ✅ 已适配 |
| 5.19.0+ | mmc_sw_reset(card) 参数变化 | ✅ 已适配 |
| 6.0.0+ | eth_hw_addr_set(), pde_data() | ✅ 已适配 |

**最高显式支持版本**：kernel 6.0

**kernel 6.12 兼容性分析**：

代码中 `>= 5.19` 和 `>= 6.0` 的分支会在 6.12 上执行，但存在以下风险：

1. **mmc_sw_reset() 导出状态**（中风险）：
   - 该函数在部分内核配置中未导出给模块使用
   - 需验证 RK3528 kernel 6.12 是否 `EXPORT_SYMBOL(mmc_sw_reset)`

2. **cfg80211 结构体字段**（中风险）：
   - kernel 6.x 引入 MLO（Multi-Link Operation）后，`cfg80211_rx_assoc_resp` 等结构体增加了新字段
   - 驱动使用的结构体初始化可能缺少新字段（通常有默认值，但需验证）

3. **Amlogic 私有函数**（高风险）：
   ```c
   extern int extern_wifi_set_enable(int is_on);  // Amlogic 电源控制
   extern void sdio_reinit(void);                  // Amlogic MMC 重枚举
   ```
   这些函数在 Rockchip 内核中不存在，必须替换为：
   - GPIO 控制（`gpiod_set_value`）
   - mmc_pwrseq 电源时序
   - `mmc_detect_change()` 触发重枚举

**标准 API 使用情况**：

✅ **完全标准**（无需修改）：
- SDIO 总线：`sdio_register_driver()`, `sdio_claim_host()`, `sdio_readb()`, `sdio_writeb()`
- 固件加载：`request_firmware()`, `release_firmware()`
- cfg80211：`cfg80211_register_netdevice()`, `cfg80211_rx_mgmt()`, `cfg80211_scan_done()`

⚠️ **需要验证**（可能需要调整）：
- `mmc_sw_reset()` 导出状态
- cfg80211 结构体字段完整性

❌ **必须替换**（平台特定）：
- `extern_wifi_set_enable()` → GPIO + mmc_pwrseq
- `sdio_reinit()` → `mmc_detect_change()`

## 4. 移植评估

### 4.1 当前 HAOS 配置状态

#### 内核配置缺失

当前 `buildroot-external/board/rk3528_tvbox_x88pro13/kernel.config` 中仅包含基础硬件支持，缺少无线相关配置：

| 配置项 | 状态 | 说明 |
|-------|------|------|
| `CONFIG_CFG80211` | ❌ 缺失 | 无线配置 API（cfg80211 框架） |
| `CONFIG_MAC80211` | ❌ 缺失 | 软 MAC 层实现 |
| `CONFIG_WIRELESS` | ❌ 缺失 | 无线扩展支持 |
| `CONFIG_WEXT_CORE` | ❌ 缺失 | 无线扩展核心 |
| `CONFIG_BT` | ❌ 缺失 | 蓝牙子系统 |
| `CONFIG_BT_HCIUART` | ❌ 缺失 | 蓝牙 UART 接口 |
| `CONFIG_RFKILL` | ❌ 缺失 | 无线开关支持 |
| `CONFIG_MMC_PWRSEQ_SIMPLE` | ❌ 缺失 | SDIO 电源时序 |
| `CONFIG_MMC_SDHCI_OF_DWCMSHC` | ✅ 已有 | eMMC 控制器（但配置为 no-sdio） |

**现有配置**：
```
CONFIG_MMC_SDHCI_OF_DWCMSHC=y  # 仅用于 eMMC，未启用 SDIO 功能
```

#### 设备树配置缺失

当前 DTS patch (`0001-arm64-dts-rockchip-Add-X88Pro13-board.patch`) 中明确注释：

```dts
/* WiFi (Seekwave SV6160LITE) is not supported due to lack of mainline */
```

**缺失的 DTS 节点**：

1. **SDIO WiFi 控制器节点**：
   ```dts
   &sdio {
       status = "okay";
       supports-sdio;
       cap-sdio-irq;
       keep-power-in-suspend;
       non-removable;
       // ... 其他 SDIO 配置
   };
   ```

2. **WiFi 芯片节点**：
   ```dts
   wifi@1 {
       compatible = "seekwave,sv6160";
       reg = <1>;
       // GPIO 配置（电源、复位、唤醒）
   };
   ```

3. **SDIO 电源时序节点**：
   ```dts
   sdio_pwrseq: sdio-pwrseq {
       compatible = "mmc-pwrseq-simple";
       reset-gpios = <&gpio ...>;
       post-power-on-delay-ms = <200>;
   };
   ```

4. **蓝牙 UART 节点**（如果启用蓝牙）：
   ```dts
   &uart1 {
       status = "okay";
       bluetooth {
           compatible = "seekwave,sv6160-bt";
           // UART 配置
       };
   };
   ```

**现有 eMMC 配置**（明确禁用 SDIO）：
```dts
&sdhci {
    bus-width = <8>;
    no-sdio;  // 明确禁用 SDIO 功能
    no-sd;
    non-removable;
    status = "okay";
};
```

#### 固件文件获取障碍

**验证结果**（2026-03-06）：
- ❌ ADB pull 失败：设备处于 recovery 模式，`/vendor` 分区未挂载
- ❌ 串口访问失败：`/vendor/etc/firmware/` 目录不存在或不可访问
- ✅ super.img 解包：唯一可行的方法，但需要原生系统镜像文件

**固件文件清单**（需要提取）：
- `SWT6621S_DRAM_SDIO.bin` (约 237 KB)
- `SWT6621S_IRAM_SDIO.bin` (约 494 KB)
- `SWT6621S_NV_SDIO.bin` (校准参数)

**驱动模块清单**（参考用，需要从源码重新编译）：
- `swt6621s_wifi.ko` (924 KB, kernel 5.10.157)
- `skw_sdio_lite.ko` (320 KB, kernel 5.10.157)

### 4.2 移植工作分解

| 任务 | 工作量 | 难度 | 说明 |
|------|--------|------|------|
| **1. 内核配置修改** | 2-4h | 低 | 在 kernel.config 中添加 CFG80211、BT、SDIO 等选项 |
| **2. DTS 节点编写** | 4-8h | 中 | 为 RK3528 SDIO 控制器编写节点，配置 GPIO、pwrseq |
| **3. 驱动 Makefile 重写** | 1-2h | 低 | 替换 CoreELEC 路径为 Buildroot 内核路径 |
| **4. Amlogic 函数替换** | 8-16h | 高 | 用 RK3528 GPIO + mmc_pwrseq 替换私有电源控制 |
| **5. kernel 6.12 API 验证** | 8-16h | 中 | 验证 mmc_sw_reset、cfg80211 结构体兼容性 |
| **6. 固件文件提取** | 4-8h | 中 | 解包 super.img 提取固件，或联系 Seekwave |
| **7. 驱动编译集成** | 4-8h | 中 | 集成到 Buildroot 构建系统，编写 package 配置 |
| **8. 测试调试** | 16-32h | 高 | SDIO 枚举、固件加载、WiFi 连接测试 |
| **9. 蓝牙支持（可选）** | 16-32h | 高 | 需要厂商 BT 守护进程，非标准 HCI |
| **总计** | **63-126h** | | **约 8-16 个工作日** |

**任务依赖关系**：
```
1. 内核配置修改 (前置)
   ↓
2. DTS 节点编写 (前置)
   ↓
3. 驱动 Makefile 重写 (前置)
   ↓
4. Amlogic 函数替换 (核心)
   ↓
5. kernel 6.12 API 验证 (核心)
   ↓
6. 固件文件提取 (前置)
   ↓
7. 驱动编译集成
   ↓
8. 测试调试
   ↓
9. 蓝牙支持 (可选)
```

### 4.3 技术风险分析

#### 🔴 高风险项

1. **固件文件提取失败**
   - 风险：无法获取 super.img，或固件文件加密
   - 影响：无法加载芯片固件，WiFi 功能完全无法工作
   - 缓解：提前确认 super.img 可用性，或联系 Seekwave 获取固件

2. **kernel 6.12 API 不兼容**
   - 风险：`mmc_sw_reset()` 未导出，或 cfg80211 结构体字段不兼容
   - 影响：驱动编译失败或运行时崩溃
   - 缓解：提前验证内核符号导出，准备 API 适配补丁

3. **蓝牙私有协议**
   - 风险：需要厂商提供用户空间守护进程，无法使用标准 BlueZ
   - 影响：蓝牙功能无法工作
   - 缓解：先实现 WiFi，蓝牙作为可选功能

#### 🟡 中风险项

1. **SDIO 电源时序配置**
   - 风险：RK3528 的 mmc_pwrseq 配置与 Amlogic 不同
   - 影响：SDIO 设备无法枚举，或枚举后不稳定
   - 缓解：参考 RK3528 其他 SDIO WiFi 设备的 DTS 配置

2. **GPIO 引脚映射**
   - 风险：X88Pro13 的 WiFi 电源/复位 GPIO 引脚未知
   - 影响：无法正确控制 WiFi 芯片电源
   - 缓解：通过原生系统 DTS 或硬件测试确定 GPIO

3. **固件版本兼容性**
   - 风险：daeiron 驱动使用 SWT6621（无 S），设备使用 SWT6621S（有 S）
   - 影响：固件加载失败或功能异常
   - 缓解：测试两种固件文件，或修改驱动固件路径

#### 🟢 低风险项

1. **SDIO 总线驱动**
   - 风险：低，使用标准 Linux SDIO API
   - 影响：SDIO 通信层稳定性高
   - 缓解：无需特殊处理

2. **cfg80211 接口**
   - 风险：低，驱动已有 compat 层，6.0 以内 API 已处理
   - 影响：WiFi 协议栈接口稳定
   - 缓解：仅需验证 6.12 新增字段

### 4.4 关键技术障碍

#### 障碍 1：Amlogic 私有函数替换

**问题描述**：
驱动中使用了 Amlogic 内核树的私有函数：
```c
extern int extern_wifi_set_enable(int is_on);  // 电源控制
extern void sdio_reinit(void);                  // SDIO 重枚举
```

**解决方案**：

1. **电源控制替换**：
   ```c
   // 原代码（Amlogic）
   extern_wifi_set_enable(0);  // 关闭电源
   mdelay(200);
   extern_wifi_set_enable(1);  // 开启电源

   // 替换为（Rockchip）
   struct gpio_desc *power_gpio = gpiod_get(&pdev->dev, "power", GPIOD_OUT_LOW);
   gpiod_set_value(power_gpio, 0);  // 关闭电源
   mdelay(200);
   gpiod_set_value(power_gpio, 1);  // 开启电源
   ```

2. **SDIO 重枚举替换**：
   ```c
   // 原代码（Amlogic）
   sdio_reinit();

   // 替换为（Rockchip）
   mmc_detect_change(host, msecs_to_jiffies(200));
   ```

3. **使用 mmc_pwrseq**（推荐）：
   在 DTS 中配置电源时序，由 MMC 子系统自动管理：
   ```dts
   sdio_pwrseq: sdio-pwrseq {
       compatible = "mmc-pwrseq-simple";
       reset-gpios = <&gpio3 RK_PA4 GPIO_ACTIVE_LOW>;
       post-power-on-delay-ms = <200>;
   };

   &sdio {
       mmc-pwrseq = <&sdio_pwrseq>;
   };
   ```

#### 障碍 2：kernel 6.12 API 验证要点

**需要验证的 API**：

1. **mmc_sw_reset() 导出状态**：
   ```bash
   # 检查内核符号导出
   grep mmc_sw_reset /proc/kallsyms
   # 或检查内核源码
   grep EXPORT_SYMBOL.*mmc_sw_reset drivers/mmc/core/core.c
   ```
   如果未导出，需要：
   - 提交内核补丁导出该符号
   - 或使用替代方案（mmc_detect_change + 电源时序）

2. **cfg80211_rx_assoc_resp 结构体**：
   ```c
   // 驱动当前使用（kernel 5.15+）
   struct cfg80211_rx_assoc_resp assoc_resp = {
       .buf = buf,
       .len = len,
       .req_ies = req_ies,
       .req_ies_len = req_ies_len,
   };

   // kernel 6.x 可能增加的字段（需验证）
   // .link_id = 0,  // MLO 相关
   // .ap_mld_addr = NULL,  // MLO 相关
   ```
   验证方法：检查 `include/net/cfg80211.h` 中的结构体定义

3. **cfg80211_ch_switch_started_notify 签名**：
   ```c
   // 驱动当前使用（kernel 5.11+）
   cfg80211_ch_switch_started_notify(dev, chandef, 0, count, quiet, 0);

   // 需验证 kernel 6.12 签名是否变化
   ```

#### 障碍 3：固件文件提取方案

**当前状态**：
- ❌ ADB 访问失败（recovery 模式）
- ❌ 串口访问失败（目录不存在）
- ✅ super.img 解包可行（需要镜像文件）

**实施步骤**：

1. **获取 super.img**：
   - 从原生系统备份（通过 RKDevTool 读取）
   - 或从厂商固件包提取

2. **解包流程**：
   ```bash
   # 安装工具
   apt install android-sdk-libsparse-utils
   pip install lpunpack

   # 解包
   simg2img super.img super_raw.img
   lpunpack super_raw.img super_parts/

   # 挂载提取
   mount -o loop,ro super_parts/vendor.img /mnt/vendor
   cp -r /mnt/vendor/etc/firmware/SWT6621S_* ./firmware/
   ```

3. **验证固件完整性**：
   ```bash
   # 检查文件大小
   ls -lh firmware/SWT6621S_*.bin

   # 检查文件类型
   file firmware/SWT6621S_DRAM_SDIO.bin
   ```

**备选方案**：
- 联系 Seekwave 技术支持获取固件
- 使用 daeiron 仓库中的固件文件（SWT6621，无 S 后缀）进行测试

---

**文档更新日期**：2026-03-06
**分析基于**：daeiron/ea6x21qx_driver (2025-09), X88Pro13 v1.7 硬件, HAOS kernel 6.12
