# 串口日志显示修复

## 1. 问题描述

Orange Pi 3B 通过 UART 串口调试时，内核日志正常输出，但 systemd 启动阶段（`Starting xxx...`、`[ OK ] Started xxx`）完全没有输出。UART 上的表现为：

1. 内核日志正常打印，直到 `Run /sbin/init as init process`
2. 之后一片空白，持续数十秒
3. 直到 `serial-getty` 启动后才出现登录提示

## 2. 根因分析

Linux 内核支持多 console 机制：通过 `console=` 参数可以指定多个输出设备，内核的 printk 消息会发送到**所有**已注册的 console。但 `/dev/console` 设备节点只指向**最后一个** `console=` 参数指定的设备。

systemd 的启动状态信息（服务启动进度）只输出到 `/dev/console`，不会像 printk 那样广播到所有 console。

修改前的 cmdline.txt 中 `console=tty0` 排在最后，因此 `/dev/console` 指向 HDMI (tty0)，systemd 的输出全部去了 HDMI，UART 上自然看不到。

| 阶段 | 输出目标 | UART 可见 |
|------|---------|-----------|
| earlycon（U-Boot 到内核早期） | UART 硬编码 | 是 |
| 内核 printk | 所有 console（ttyS2 + tty0） | 是 |
| systemd 状态输出 | 仅 `/dev/console`（tty0） | **否** |
| serial-getty 登录提示 | ttyS2（getty 直接绑定） | 是 |

## 3. 涉及文件

唯一修改的文件：

```
buildroot-external/board/rockchips/rk3566_orangepi3b/cmdline.txt
```

该文件在 U-Boot 启动脚本 `uboot-boot.ush:38` 中被加载：

```bash
# uboot-boot.ush:38
fileenv ${devtype} ${devnum}:${boot_partnum} ${ramdisk_addr_r} cmdline.txt cmdline
```

加载后作为 `${cmdline}` 变量拼接到内核 bootargs 中（`uboot-boot.ush:69`）：

```bash
setenv bootargs "${bootargs_hassos} ${bootargs_a} rauc.slot=A ${cmdline}"
```

cmdline.txt 各参数说明：

| 参数 | 作用 |
|------|------|
| `console=tty0` | 注册 HDMI 为内核 console |
| `console=ttyS2,1500000n8` | 注册 UART2 为内核 console，波特率 1500000，8N1 |
| `loglevel=7` | 内核日志级别设为 debug（打印所有级别消息） |
| `earlycon=uart8250,mmio32,0xfe660000` | 在正式 console 驱动加载前启用早期串口输出，MMIO 地址 `0xfe660000` 是 RK3566 UART2 的寄存器基地址 |

关键规则：**最后一个 `console=` 参数决定 `/dev/console` 的指向。**

## 4. 修改方法

交换两个 `console=` 参数的顺序，让 `ttyS2` 排在最后成为 `/dev/console`：

```diff
- console=ttyS2,1500000n8 console=tty0 loglevel=7 earlycon=uart8250,mmio32,0xfe660000
+ console=tty0 console=ttyS2,1500000n8 loglevel=7 earlycon=uart8250,mmio32,0xfe660000
```

修改后文件完整内容（`buildroot-external/board/rockchips/rk3566_orangepi3b/cmdline.txt`）：

```
console=tty0 console=ttyS2,1500000n8 loglevel=7 earlycon=uart8250,mmio32,0xfe660000
```

参考：其他板子（ODROID-M1、树莓派、x86-64）的 cmdline.txt 都只有 `console=tty0`，没有 UART console。Orange Pi 3B 因为需要 UART 调试所以额外添加了 ttyS2。

## 5. 影响说明

| 输出内容 | UART (ttyS2) | HDMI (tty0) |
|---------|-------------|-------------|
| 内核 printk | ✅ 可见（多 console 广播） | ✅ 可见（多 console 广播） |
| systemd 启动状态 | ✅ 可见（`/dev/console` 现在指向 ttyS2） | ❌ 不再显示 |
| serial-getty 登录 | ✅ 可见 | 不适用 |

对于 Orange Pi 3B 这种主要通过 UART 调试的板子，HDMI 上丢失 systemd 状态信息是可接受的。

## 6. 回退方法

将 cmdline.txt 恢复为原始顺序：

```
console=ttyS2,1500000n8 console=tty0 loglevel=7 earlycon=uart8250,mmio32,0xfe660000
```

重新构建刷机即可。该修改不影响 data 分区，无需重置用户数据。
