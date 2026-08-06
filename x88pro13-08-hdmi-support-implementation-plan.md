# 为 haos 添加 HDMI 支持的实施方案

## 目标

让 X88Pro13 上的 haos 支持 HDMI 显示功能，初步目标是在启动时通过 HDMI 显示一个 haos 标志图片。

## 当前状态分析

### ✓ 已具备的条件

1. **内核驱动配置**（buildroot-external/kernel/v6.18.y/kernel-arm64-rockchip.config）：
   - DRM/KMS 框架：`CONFIG_DRM=m`
   - Rockchip 显示驱动：`CONFIG_DRM_ROCKCHIP=m`
   - VOP2 支持：`CONFIG_ROCKCHIP_VOP2=y`
   - HDMI 驱动：`CONFIG_ROCKCHIP_DW_HDMI=y`, `CONFIG_ROCKCHIP_INNO_HDMI=y`
   - Framebuffer 控制台：`CONFIG_FRAMEBUFFER_CONSOLE=y`
   - 内核 Logo：`CONFIG_LOGO=y`

2. **原生 TV 系统验证**：
   - 已从原生 TV 系统提取设备树配置
   - 确认硬件支持 HDMI 输出
   - 了解了端口连接关系

### ✗ 需要补充的内容

1. **设备树配置**：当前设备树中 HDMI 标记为 "not yet supported in mainline"
2. **用户空间工具**：需要添加显示图片的工具
3. **启动脚本**：需要创建 systemd 服务自动显示 logo
4. **Logo 图片**：需要准备 haos 标志图片

## 实施步骤

### 步骤 1：检查主线内核 RK3528 HDMI 支持

**目的**：确认 Linux 6.12 主线内核是否已包含 RK3528 的 VOP 和 HDMI 驱动。

**操作**：
```bash
# 进入构建环境
./scripts/enter.sh

# 构建内核（如果还没构建）
make rk3528_tvbox_x88pro13

# 检查内核源码中的 RK3528 支持
grep -r "rk3528" output/build/linux-*/drivers/gpu/drm/rockchip/
grep -r "rk3528" output/build/linux-*/arch/arm64/boot/dts/rockchip/
```

**预期结果**：
- 如果找到 rk3528-vop 和 rk3528-hdmi 相关代码，说明主线已支持
- 如果没有，需要从 Rockchip BSP 内核移植驱动

### 步骤 2：修改设备树添加 HDMI 支持

**文件**：`buildroot-external/board/rk3528_tvbox_x88pro13/patches/linux/0001-arm64-dts-rockchip-Add-X88Pro13-board.patch`

**需要添加的节点**：

```dts
// 在 rk3528-x88pro13.dts 中添加

&vop {
    status = "okay";
};

&vop_mmu {
    status = "okay";
};

&hdmiphy {
    status = "okay";
};

&hdmi {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&hdmi_pins>;
};

&display_subsystem {
    status = "okay";
};
```

**注意**：
- 这些节点引用（&vop, &hdmi 等）需要在 SoC 的 dtsi 文件（rk3528.dtsi）中已经定义
- 如果主线内核的 rk3528.dtsi 中没有这些节点，需要先添加到 dtsi

### 步骤 3：添加用户空间显示工具

**选项 A：使用 fbv（推荐，简单）**

在 `buildroot-external/configs/rk3528_tvbox_x88pro13_defconfig` 中添加：
```
BR2_PACKAGE_FBV=y
```

**选项 B：使用 Plymouth（功能更强）**

```
BR2_PACKAGE_PLYMOUTH=y
BR2_PACKAGE_PLYMOUTH_THEMES=y
```

### 步骤 4：准备 haos logo 图片

**要求**：
- 格式：PNG 或 JPG
- 分辨率：建议 1920x1080（Full HD）
- 内容：Home Assistant OS 标志
- 大小：尽量小于 500KB

**存放位置**：
```
buildroot-external/rootfs-overlay/usr/share/haos/logo.png
```

### 步骤 5：创建启动显示服务

**文件**：`buildroot-external/rootfs-overlay/etc/systemd/system/haos-logo.service`

```ini
[Unit]
Description=Display Home Assistant OS Logo
DefaultDependencies=no
After=local-fs.target
Before=sysinit.target

[Service]
Type=oneshot
ExecStart=/usr/bin/fbv -c -i -e /usr/share/haos/logo.png
StandardOutput=null
StandardError=null
RemainAfterExit=yes

[Install]
WantedBy=sysinit.target
```

**启用服务**：
在 `buildroot-external/scripts/post-build.sh` 中添加：
```bash
# Enable haos-logo service
ln -sf /etc/systemd/system/haos-logo.service \
    "${TARGET_DIR}/etc/systemd/system/sysinit.target.wants/haos-logo.service"
```

### 步骤 6：内核配置调整（如果需要）

如果需要在内核启动早期显示 logo，可以启用内核 logo 功能：

在 `buildroot-external/board/rk3528_tvbox_x88pro13/kernel.config` 中添加：
```
CONFIG_LOGO=y
CONFIG_LOGO_LINUX_CLUT224=y
```

## 潜在问题和解决方案

### 问题 1：主线内核不支持 RK3528 HDMI

**症状**：设备树中找不到 &hdmi, &vop 等节点引用

**解决方案**：
1. 从 Rockchip BSP 内核提取驱动代码
2. 创建补丁添加到 `buildroot-external/patches/linux/`
3. 或者使用 Rockchip 的 vendor 内核（不推荐，维护困难）

### 问题 2：HDMI 无输出

**可能原因**：
- 设备树配置错误
- 时钟配置不正确
- PHY 未正确初始化
- 引脚配置错误

**调试方法**：
```bash
# 通过串口连接到 haos 设备
# 检查 DRM 设备
ls -la /dev/dri/

# 检查内核日志
dmesg | grep -i "drm\|hdmi\|vop"

# 使用 modetest 测试显示
modetest -M rockchip

# 检查 framebuffer 设备
cat /proc/fb
```

### 问题 3：显示分辨率不正确

**解决方案**：
- 在设备树中添加 EDID 固件支持
- 或者在内核命令行中指定分辨率：`video=HDMI-A-1:1920x1080@60`

## 验证步骤

1. **构建新镜像**：
   ```bash
   ./scripts/enter.sh
   make rk3528_tvbox_x88pro13
   ```

2. **烧录到设备**：
   使用 RKDevTool 或 dd 命令烧录新镜像

3. **连接 HDMI 显示器**：
   将 X88Pro13 连接到 HDMI 显示器

4. **启动并观察**：
   - 通过串口查看启动日志
   - 观察 HDMI 显示器是否有输出
   - 检查是否显示 haos logo

5. **调试**：
   如果没有显示，通过串口登录系统，执行上述调试命令

## 参考资料

- 原生 TV 系统设备树配置：`.claude/docs/x88pro13-07-native-tv-hdmi-dts-extraction`
- Rockchip DRM 驱动文档：`Documentation/devicetree/bindings/display/rockchip/`
- Linux DRM 子系统：https://www.kernel.org/doc/html/latest/gpu/drm-kms.html

## 时间估算

- 步骤 1-2（设备树配置）：如果主线支持，1-2 小时；如果需要移植驱动，1-2 天
- 步骤 3-5（用户空间工具和服务）：1-2 小时
- 步骤 6（测试和调试）：2-4 小时

**总计**：如果顺利，半天到一天；如果需要驱动移植，2-3 天。

