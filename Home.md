# Home Assistant OS 个人移植与调试笔记

本 Wiki 是 [lovely-him/home-assistant-operating-system](https://github.com/lovely-him/home-assistant-operating-system) fork 的个人移植与调试笔记，围绕 HAOS（Home Assistant Operating System，基于 Buildroot）工程，覆盖多块 Rockchip 板卡的板级支持、内核适配、容器镜像预装与系统调试。

> 内容由工程仓库 `docs/` 目录迁移而来，迁移后工程仓库保持干净。

## 📂 主题导航

| 主题 | 说明 | 入口 |
|---|---|---|
| **HACN 项目** | 项目概述、网络/OTA/Supervisor 生态、板级支持与可复用性评估 | [hacn-01 →](hacn-01-project-overview-and-scope) |
| **HAOS 通用** | 串口日志、镜像预装、Docker 加速、烧录、RAUC 升级、CI 自动发布、Supervisor 自更新排障、首启断电损坏排障等 | [haos-01 →](haos-01-serial-log-display-fix) |
| **OrangePi 3B** | 板级支持与 Meshtastic 集成 | [orangepi3b-01 →](orangepi3b-01-haos-build-guide) |
| **Radxa ROCK 2A** | RK3528A 移植系列教程 | [rock2a-00 →](rock2a-00-index) |
| **Radxa ROCK 3C** | RK3566 板级支持系列 | [rock3c-00 →](rock3c-00-index) |
| **X88Pro13** | RK3528 TV 盒子移植与容器镜像官方化 | [x88pro13-01 →](x88pro13-01-device-tree-extraction-analysis) |
| **DK602** | 设备树电源/Regulator 与 USB Gadget 调试 | [dk602-01 →](dk602-01-device-tree-power-regulator-debugging) |
| **DFAMTB156** | 板级移植与 AIC8800 WiFi 驱动 | [dfamtb156-00 →](dfamtb156-00-index) |
| **KICKPI K11C** | RK3566 移植排障、自动化构建发布流水线 | [k11c-01 →](k11c-01-porting-overview-and-troubleshooting) |
| **KYX T7Y** | RK3326 智能音箱 DDR/Loader 与 eMMC | [kyx-t7y-01 →](kyx-t7y-01-rk3326-ddr-and-loader-generation) |
| **AIC8800** | AIC8800 WiFi/BT 集成指南 | [aic8800-01 →](aic8800-01-aic8800-wifi-bt-integration) |
| **Meshtastic** | Meshtastic 集成与 Buildroot 包开发 | [meshtastic-00 →](meshtastic-00-index) |
| **宿主机 / 通用** | 宿主机环境与通用 Linux 知识（Loop 设备等） | [host-01 →](host-01-loop-device-notes) |

## 🗂 全部页面

完整页面列表见左侧**侧边栏**；或使用页面右上角搜索。

