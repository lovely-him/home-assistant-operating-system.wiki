# DFAMTB156 源码与资料索引

本附录只做索引，不重复主文档已经叙述过的事实。

## 1. 板级源码入口

| 路径 | 作用 |
|------|------|
| `buildroot-external/configs/rk3566_dfamtb156_defconfig` | 板级总入口，定义内核版本、U-Boot 版本、DTS 来源、软件包选择 |
| `buildroot-external/board/rk3566_dfamtb156/meta` | HAOS 板级元数据，定义分区类型、启动方式、Supervisor 标识 |
| `buildroot-external/board/rk3566_dfamtb156/cmdline.txt` | 串口控制台与 earlycon 参数 |
| `buildroot-external/board/rk3566_dfamtb156/kernel.config` | 板级内核配置片段 |
| `buildroot-external/board/rk3566_dfamtb156/uboot.config` | U-Boot 配置片段 |
| `buildroot-external/board/rk3566_dfamtb156/uboot-boot.ush` | U-Boot 启动脚本，包含 A/B 启动逻辑和 root PARTUUID |
| `buildroot-external/board/rk3566_dfamtb156/hassos-hook.sh` | 镜像前后处理钩子 |
| `buildroot-external/board/rk3566_dfamtb156/rk3566-dfamtb156.dts` | 当前板级自定义 DTS |

## 2. 本目录内材料

| 路径 | 作用 |
|------|------|
| `README.md` | 本目录导航和维护约束 |
| `1_dfamtb156移植总览.md` | 主文档，记录已确认事实和状态矩阵 |
| `log/2026-03-24 11:25:01.log` | 当前启动日志原始记录 |

## 3. 相关历史文档

这些文档提供背景和成熟案例，但不应直接复制到 dfamtb156 总览中。

| 路径 | 适用范围 |
|------|----------|
| `orangepi3b-05-haos-add-new-board` | HAOS 新板添加的基础流程 |
| `orangepi3b-03-haos-hardware-support-guide` | 新板硬件支持评估方法 |
| `x88pro13-01-device-tree-extraction-analysis` | 原机设备树提取与比对方法 |
| `x88pro13-03-board-support-and-image-officialization` | 成熟板级实现与差异项组织方式 |
| `meshtastic-02-buildroot-package-development` | Buildroot 自定义包开发方法 |

## 4. 使用约束

- 需要引用流程时，优先链接到历史文档，不在本目录重新写一遍。
- 需要定位当前板级问题时，优先从本目录主文档跳回源码入口。
- 需要保存新日志时，直接放入 `log/` 子目录，并在主文档中只补充新的事实结论。