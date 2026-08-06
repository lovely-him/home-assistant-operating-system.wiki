# 主线内核 6.18 对 RK3528 HDMI 支持情况分析

## 检查时间
2026-03-06

## 内核版本
Linux 6.18.13（当前 haos rk3528_tvbox_x88pro13 使用的版本）

## 检查结果总结

**结论：主线内核 6.18 不完全支持 RK3528 的 HDMI 功能。**

## 详细分析

### 1. 设备树支持情况

#### ✓ RK3528 基础设备树存在
- 文件：`arch/arm64/boot/dts/rockchip/rk3528.dtsi`
- 大小：1254 行
- 包含基础 SoC 定义（CPU、时钟、GPIO 等）

#### ✗ 缺少 HDMI 和 VOP 设备节点
在 `rk3528.dtsi` 中搜索结果：
```bash
grep -n "vop@\|hdmi@\|hdmiphy@\|display-subsystem" rk3528.dtsi
# 结果：无匹配
```

**发现的相关节点：**
- `qos_vop@ff270500`：VOP 的 QoS（Quality of Service）节点
- `qos_hdcp@ff270080`：HDCP（HDMI 内容保护）的 QoS 节点

这说明硬件上有 VOP 和 HDMI 相关模块，但设备树中没有定义完整的设备节点。

### 2. 驱动支持情况

#### VOP2 驱动
- 文件：`drivers/gpu/drm/rockchip/rockchip_drm_vop2.c`
- 支持的 SoC：
  - RK3566 ✓
  - RK3568 ✓
  - RK3576 ✓
  - RK3588 ✓
  - **RK3528 ✗**（仅在注释中提到）

**代码证据：**
```c
// 第 1322 行注释
/* On rk3588, and the following new soc(rk3528/rk3576), */
```

这说明 Rockchip 计划支持 RK3528，但主线内核 6.18 中尚未实现。

#### HDMI 驱动

**Inno HDMI 驱动**（`inno_hdmi.c`）：
- 支持的 SoC：
  - RK3036 ✓
  - RK3128 ✓
  - **RK3528 ✗**

**DW HDMI 驱动**（`dw_hdmi-rockchip.c`）：
- 支持的 SoC：
  - RK3228 ✓
  - RK3288 ✓
  - RK3328 ✓
  - RK3399 ✓
  - RK3568 ✓
  - **RK3528 ✗**

**兼容性列表：**
```c
static const struct of_device_id dw_hdmi_rockchip_dt_ids[] = {
    { .compatible = "rockchip,rk3228-dw-hdmi", ... },
    { .compatible = "rockchip,rk3288-dw-hdmi", ... },
    { .compatible = "rockchip,rk3328-dw-hdmi", ... },
    { .compatible = "rockchip,rk3399-dw-hdmi", ... },
    { .compatible = "rockchip,rk3568-dw-hdmi", ... },
    {},
};
```

### 3. 原生 TV 系统使用的驱动

根据之前从原生 TV 系统提取的设备树信息：
- HDMI 控制器：`rockchip,rk3528-dw-hdmi`
- HDMI PHY：`rockchip,rk3528-hdmi-phy`
- VOP：`rockchip,rk3528-vop`

这些驱动在主线内核 6.18 中**不存在**。

## 为什么原生 TV 系统可以工作？

原生 TV 系统使用的是 **Rockchip BSP（Board Support Package）内核**，而不是主线内核。BSP 内核包含了 Rockchip 自己维护的驱动，这些驱动尚未合并到主线内核。

## 解决方案

要让 haos 支持 HDMI，有以下几种方案：

### 方案 1：等待主线内核支持（不推荐）
- 优点：无需额外工作，保持主线兼容性
- 缺点：时间不确定，可能需要等待数月甚至更长时间

### 方案 2：从 Rockchip BSP 内核移植驱动（推荐）
- 优点：可以立即使用 HDMI 功能
- 缺点：需要维护补丁，可能与主线内核有冲突

**需要移植的内容：**
1. VOP2 驱动的 RK3528 支持
2. DW HDMI 驱动的 RK3528 支持
3. HDMI PHY 驱动
4. 设备树节点定义

### 方案 3：使用 Rockchip BSP 内核（不推荐）
- 优点：完整支持所有硬件功能
- 缺点：
  - 偏离主线内核，维护困难
  - 可能缺少主线内核的安全更新
  - 与 haos 的构建系统不兼容

### 方案 4：使用 RK3568 驱动兼容（可尝试）
- 优点：RK3568 驱动已在主线内核中，可能与 RK3528 兼容
- 缺点：
  - 不确定是否完全兼容
  - 可能需要调整寄存器地址和参数
  - 可能无法发挥 RK3528 的全部性能

## 推荐实施方案

**方案 2 + 方案 4 的组合：**

1. **第一步：尝试使用 RK3568 驱动**
   - 在设备树中使用 `rockchip,rk3568-dw-hdmi` 兼容性字符串
   - 在设备树中使用 `rockchip,rk3568-vop` 兼容性字符串
   - 测试是否可以工作

2. **第二步：如果不兼容，从 BSP 内核移植**
   - 获取 Rockchip BSP 内核源码
   - 提取 RK3528 的 VOP 和 HDMI 驱动
   - 创建补丁添加到 `buildroot-external/patches/linux/`

## 获取 Rockchip BSP 内核

Rockchip BSP 内核通常在以下位置：
- GitHub：https://github.com/rockchip-linux/kernel
- 分支：通常是 `rk3528/linux-6.1` 或类似名称

## 下一步行动

1. 检查 Rockchip BSP 内核是否有 RK3528 的 HDMI 支持
2. 尝试方案 4（使用 RK3568 驱动兼容）
3. 如果方案 4 失败，执行方案 2（移植驱动）

## 参考资料

- Linux 内核源码：`output/build/linux-6.18.13/`
- Rockchip DRM 驱动：`drivers/gpu/drm/rockchip/`
- 原生 TV 系统设备树提取：`.claude/docs/x88pro13-07-native-tv-hdmi-dts-extraction`

