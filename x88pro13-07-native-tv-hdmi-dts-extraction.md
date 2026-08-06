# 原生 TV 系统 HDMI 设备树配置提取

## 提取时间
2026-03-06

## 设备信息
- 设备型号：X88Pro13_LGX6521S_8800_F1010
- 芯片：RK3528
- 连接方式：ADB (recovery 模式)

## 关键设备树节点

### 1. HDMI 控制器 (hdmi@ff8d0000)

```
地址：0xff8d0000
compatible：rockchip,rk3528-dw-hdmi
status：okay
phy-names：hdmi
clock-names：iahb, isfr, cec, dclk_vp0
```

**关键属性：**
- 使用 DesignWare HDMI 控制器
- 连接到 HDMI PHY
- 需要 4 个时钟：iahb, isfr, cec, dclk_vp0
- 有 ports 子节点用于连接 VOP

### 2. HDMI PHY (hdmiphy@ffe00000)

```
地址：0xffe00000
compatible：rockchip,rk3528-hdmi-phy
status：okay
```

**说明：**
- Rockchip RK3528 专用 HDMI PHY
- 负责 HDMI 物理层信号处理

### 3. VOP (Video Output Processor) (vop@ff840000)

```
地址：0xff840000
compatible：rockchip,rk3528-vop
status：okay
clock-names：aclk_vop, hclk_vop, dclk_vp0, dclk_vp1
reg-names：regs, gamma_lut, acm_regs
```

**关键属性：**
- 支持 2 个视频端口（VP0 和 VP1）
- 有 2 个输出端口（port@0 和 port@1）
- 需要 IOMMU 支持
- 支持多区域显示（support-multi-area）

### 4. Display Subsystem (display-subsystem)

```
compatible：rockchip,display-subsystem
status：okay
```

**说明：**
- 顶层显示子系统节点
- 管理所有显示输出路由
- 包含 route-hdmi 路由配置

### 5. Pinctrl 配置

HDMI 使用专用的引脚配置：
- pinctrl-names：default
- 包含 hdmi-pins 和 hdmi-pins-idle 两种状态

## 端口连接关系

```
VOP (vop@ff840000)
  └─ ports
      ├─ port@0 (输入端口)
      │   └─ endpoint@0
      └─ port@1 (输出端口)
          └─ endpoint@0 ──> 连接到 HDMI

HDMI (hdmi@ff8d0000)
  └─ ports
      └─ port@0 (输入端口)
          └─ endpoint@0 <── 连接自 VOP
```

## 中断配置

HDMI 控制器使用 2 个中断：
- hdmi：主中断
- hdmi_wakeup：唤醒中断

## 应用到 haos 的建议

要在 haos 中启用 HDMI 支持，需要在设备树中添加以下节点：

### 1. 启用 VOP 节点

```dts
&vop {
    status = "okay";
};

&vop_mmu {
    status = "okay";
};
```

### 2. 启用 HDMI PHY 节点

```dts
&hdmiphy {
    status = "okay";
};
```

### 3. 启用 HDMI 控制器节点

```dts
&hdmi {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&hdmi_pins>;
};
```

### 4. 添加 Display Subsystem 节点

```dts
&display_subsystem {
    status = "okay";
};
```

### 5. 配置端口连接

需要在 VOP 和 HDMI 之间建立端口连接关系，这通常在 SoC 的 dtsi 文件中定义。

## 内核配置要求

确保以下内核配置已启用（当前 haos 已包含）：

```
CONFIG_DRM=m
CONFIG_DRM_ROCKCHIP=m
CONFIG_ROCKCHIP_VOP2=y
CONFIG_ROCKCHIP_DW_HDMI=y
CONFIG_ROCKCHIP_INNO_HDMI=y
CONFIG_FRAMEBUFFER_CONSOLE=y
CONFIG_LOGO=y
```

## 下一步

1. 检查主线内核是否已包含 RK3528 的 VOP 和 HDMI 驱动
2. 如果没有，需要从 Rockchip 的 BSP 内核移植驱动
3. 在设备树中添加上述节点配置
4. 添加用户空间工具（fbv/plymouth）来显示图片
5. 创建 systemd 服务在启动时显示 haos logo

