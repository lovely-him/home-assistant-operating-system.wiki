# Home Assistant OS 硬件支持添加指南

> 文档创建时间：2026-02-21
> 适用版本：Home Assistant OS 17.1+

---

## 第一章：文档目标

本文档提供为 Home Assistant OS 添加新硬件平台支持的方法论。

### 1.1 你将学到

- HAOS 的硬件要求和技术架构
- 评估硬件平台是否适合运行 HAOS 的方法
- 添加新硬件支持的大致步骤

### 1.2 目标读者

- 希望为 HAOS 添加新硬件支持的开发者
- 需要评估硬件平台兼容性的工程师

### 1.3 前置知识

- Linux 内核和设备树基础
- U-Boot 配置和使用
- Buildroot 构建系统

### 1.4 文档结构

- 第二章：硬件要求与评估
- 第三章：HAOS 核心架构
- 第四章：添加新平台的步骤
- 第五章：参考资源
- 附录A：RV1106 不兼容案例

---

## 第二章：硬件要求与评估

在开始移植前，必须评估目标硬件是否满足 HAOS 的基本要求。

### 2.1 CPU 要求

| 架构 | 支持情况 |
|------|---------|
| ARM 64位 (aarch64) | ✅ 推荐 |
| ARM 32位 (armv7) | ⚠️ 可接受，容器生态支持有限 |
| x86_64 | ✅ 推荐 |
| x86 (32位) | ❌ 不支持 |

性能要求：
- 最低：4核 @ 1.2GHz
- 推荐：4核 @ 1.5GHz+

### 2.2 内存要求

| 容量 | 评估 |
|------|------|
| < 1GB | ❌ 无法运行 |
| 1-2GB | ⚠️ 勉强运行，功能受限 |
| 2-4GB | ✅ 可用 |
| ≥ 4GB | ✅ 推荐 |

内存占用参考：
- 系统层（内核 + systemd + Docker）：约 400-600MB
- Home Assistant Core：约 300-500MB
- Supervisor + Add-ons：约 200-400MB

### 2.3 存储要求

- 最低：8GB
- 推荐：32GB+
- 必须支持分区操作（用于 A/B 双系统）

### 2.4 软件要求

| 要求 | 说明 |
|------|------|
| C 库 | 必须是 glibc（不支持 uClibc/musl） |
| 内核版本 | 建议 5.10+，最好有主线支持 |
| U-Boot | 需要支持 distroboot 或类似机制 |

### 2.5 硬件评估清单

在开始移植前，确认以下问题：

- [ ] CPU 架构是否为 aarch64 或 x86_64？
- [ ] 内存是否 ≥ 2GB？
- [ ] 存储是否 ≥ 8GB？
- [ ] 厂商 SDK 是否使用 glibc？
- [ ] 是否有可用的内核源码？
- [ ] 是否有 U-Boot 支持？

如果有多项不满足，建议放弃移植。

---

## 第三章：HAOS 核心架构

理解 HAOS 的架构有助于移植工作。

### 3.1 软件栈层次

```
┌─────────────────────────────────────┐
│         Home Assistant Core         │  ← Python 应用
├─────────────────────────────────────┤
│           Supervisor                │  ← 容器编排
├─────────────────────────────────────┤
│           Docker Engine             │  ← 容器运行时
├─────────────────────────────────────┤
│           systemd                   │  ← 服务管理
├─────────────────────────────────────┤
│         Linux Kernel                │  ← 内核
├─────────────────────────────────────┤
│           U-Boot                    │  ← 引导加载
└─────────────────────────────────────┘
```

### 3.2 分区方案

HAOS 使用 A/B 双系统分区实现原子化 OTA 更新：

| 分区 | 用途 |
|------|------|
| boot | 引导分区 |
| rootfs-A | 系统分区 A |
| rootfs-B | 系统分区 B |
| data | 用户数据 |
| overlay | 配置覆盖层 |

更新时写入非活动分区，重启后切换，失败可回滚。

### 3.3 构建系统

HAOS 基于 Buildroot 构建，关键目录：

```
buildroot-external/
├── board/          # 板级配置
├── configs/        # defconfig 文件
├── kernel/         # 内核配置
├── uboot/          # U-Boot 配置
└── package/        # 自定义软件包
```

---

## 第四章：添加新平台的步骤

以下是添加新硬件支持的大致流程，具体细节因平台而异。

### 4.1 准备工作

1. 收集硬件资料（数据手册、原理图）
2. 获取厂商 SDK 或 BSP
3. 确认内核和 U-Boot 源码可用
4. 参考 HAOS 中相似平台的实现

### 4.2 主要步骤

1. **创建 Board 定义**
   - 在 `buildroot-external/board/` 下创建板级目录
   - 添加设备树、配置文件

2. **配置 U-Boot**
   - 添加或适配 U-Boot defconfig
   - 确保支持 HAOS 的启动流程

3. **配置 Linux 内核**
   - 添加内核 defconfig
   - 确保必要的驱动和功能启用

4. **配置 Buildroot**
   - 创建平台的 defconfig
   - 配置分区布局和镜像生成

5. **测试验证**
   - 编译镜像
   - 烧录并启动
   - 验证基本功能

### 4.3 参考现有平台

建议参考 HAOS 中已支持的相似平台：

- Raspberry Pi 系列：`buildroot-external/board/raspberrypi/`
- ODROID 系列：`buildroot-external/board/hardkernel/`
- Rockchip 平台：`buildroot-external/board/rockchip/`

---

## 第五章：参考资源

### 5.1 官方资源

- HAOS 源码：https://github.com/home-assistant/operating-system
- Home Assistant 开发者文档：https://developers.home-assistant.io/
- Buildroot 文档：https://buildroot.org/docs.html

### 5.2 相关文档

- `1_operating-system-overview.md` - operating-system 项目概述
- `2_buildroot-external-guide.md` - Buildroot External 指南

---

## 附录A：RV1106 不兼容案例

RV1106 是一个典型的不适合运行 HAOS 的硬件案例。

### 核心障碍

| 障碍 | 说明 |
|------|------|
| 32位架构 | ARM Cortex-A7 (ARMv7)，容器生态支持有限 |
| 内存不足 | 最大 256MB，远低于 HAOS 最低要求的 2GB |
| C 库不兼容 | SDK 使用 uClibc，HAOS 要求 glibc |
| 单系统分区 | 不支持 HAOS 的 A/B 双系统 OTA 方案 |

### 结论

RV1106 的硬件定位是低功耗 IoT/视觉应用，与 HAOS 的完整智能家居系统定位不匹配。如需在 RV1106 上运行 Home Assistant，建议使用 Home Assistant Core (Python venv) 轻量级部署。

---

## 文档结束
