# Meshtastic x86-64 平台编译实践

本文档记录在 x86-64 平台使用 Docker 编译和测试 Meshtastic Linux 版本（meshtasticd）的完整流程。

## 1. 编译流程速查

### 1.1 构建镜像

```bash
cd ~/him/meshtastic_firmware_buildroot
docker build -t meshtastic-native .
```

构建 Docker 镜像，编译 meshtasticd（x86-64 架构）。预计耗时 5-15 分钟。

### 1.2 提取编译产物

```bash
# 创建临时容器（不运行）
docker create --name temp-meshtastic meshtastic-native

# 从容器复制编译好的文件到宿主机
docker cp temp-meshtastic:/usr/bin/meshtasticd ~/him/meshtastic_firmware_buildroot/docker_output/meshtasticd

# 删除临时容器
docker rm temp-meshtastic

# 验证文件
file ~/him/meshtastic_firmware_buildroot/docker_output/meshtasticd
```

输出应显示：`ELF 64-bit LSB pie executable, x86-64`

### 1.3 运行测试

```bash
# 直接运行（需要真实硬件）
docker run -it --rm meshtastic-native

# 模拟模式运行（无需硬件）
docker run -it --rm meshtastic-native meshtasticd --sim -d /var/lib/meshtasticd

# 查看帮助信息
docker run -it --rm meshtastic-native meshtasticd --help

# 后台运行 + 端口映射
docker run -d --name meshtastic-test -p 4403:4403 meshtastic-native meshtasticd --sim -d /var/lib/meshtasticd
```

停止容器：在交互式终端按 `Ctrl+C`，或在另一终端执行 `docker stop <容器ID或名称>`。

---

## 2. 关键概念

### 2.1 为什么用 Dockerfile？

Meshtastic 的 Dockerfile 设计用于**生产部署**，而非开发调试。

**与本地编译的对比**：
- 本地编译需要手动安装依赖（`libyaml-cpp-dev`、`libgpiod-dev` 等）
- Dockerfile 自动处理所有依赖，环境一致

**与 HAOS enter.sh 的对比**：

| 特性 | Meshtastic Dockerfile | HAOS enter.sh |
|------|----------------------|---------------|
| 源码位置 | 复制到容器内（`COPY`） | 挂载到容器（`-v`） |
| 产物位置 | 容器内 | 宿主机 |
| 使用场景 | CI/CD 自动构建、生产部署 | 开发者反复编译调试 |
| 镜像大小 | 小（多阶段构建） | 大（包含完整工具链） |

HAOS 使用交互式容器是因为开发者需要频繁修改代码并重新编译，而 Meshtastic Dockerfile 的目标是构建可分发的运行时镜像。

### 2.2 镜像 vs 容器

**镜像（Image）**：
- 类似"安装包"或"模板"
- 存储在磁盘，不运行
- `docker build` 创建镜像
- 示例：`meshtastic-native:latest`

**容器（Container）**：
- 从镜像创建的"运行实例"
- 类似从安装包安装后运行的程序
- `docker run` 或 `docker create` 创建容器
- 示例：`temp-meshtastic`

**为什么需要 `docker create` 提取文件？**

因为 `docker build` 只生成镜像，编译产物在镜像的文件系统内部。需要创建容器实例才能访问其文件系统，使用 `docker cp` 复制文件到宿主机。

**构建过程中的临时容器**：

```
Step 1/25 : RUN apt-get install ...
---> Running in d5c66930663f
---> Removed intermediate container d5c66930663f
```

每个 `RUN` 指令会创建临时容器执行命令，完成后自动删除，只保留结果作为新的镜像层。

### 2.3 架构匹配问题

本次编译在 x86-64 系统上进行，产物也是 x86-64 架构：

```bash
$ file meshtasticd
ELF 64-bit LSB pie executable, x86-64
```

**问题**：Orange Pi 3B 是 `aarch64`（ARM64）架构，不能运行 x86-64 程序。

**解决方案**：
1. 使用 `env:buildroot` 环境交叉编译（需要配置 Buildroot 工具链）
2. 在 ARM64 系统上本地编译（如在 Orange Pi 上直接编译）
3. 在 HAOS 的 Buildroot 构建系统中创建 meshtasticd 包

本次实践验证了编译流程，下一步需要在目标架构上编译。

---

## 3. 运行结果分析

### 3.1 为什么不能直接在宿主机运行？

尝试在宿主机运行 meshtasticd 会遇到两类问题：

**问题 1：glibc 版本不匹配**

```bash
$ ldd meshtasticd
GLIBC_2.38 not found
GLIBCXX_3.4.32 not found
```

meshtasticd 在 Debian Trixie（较新版本）容器中编译，依赖较新的 glibc。宿主机系统的 glibc 版本较低，无法运行。

**问题 2：缺少运行时库**

```
libgpiod.so.3 => not found
libyaml-cpp.so.0.8 => not found
libi2c.so.0 => not found
libulfius.so.2.7 => not found
liborcania.so.2.3 => not found
libSDL2-2.0.so.0 => not found
```

需要安装这些运行时库（不是 `-dev` 开发包）。

**解决方案**：使用容器运行，容器内已包含所有依赖。

### 3.2 ESP32 vs Linux 启动日志差异

**ESP32 启动日志（几百行）包含**：
- ROM 引导程序输出（`ESP-ROM:esp32s3-20210327`）
- 分区表信息（`boot: Partition Table`）
- WiFi 初始化（`wifi:wifi driver task`、`phy_init`）
- 蓝牙初始化（`BLE init`）
- 硬件初始化（GPIO、SPI、I2C、ADC、显示屏、电池检测）
- 每个模块的加载日志

**Linux 启动日志（几十行）只包含**：
- Portduino 虚拟文件系统初始化
- 配置文件加载（首次运行创建默认配置）
- 无线电初始化（模拟或真实硬件）
- TCP API 服务启动

**原因**：
1. ESP32 需要从零初始化所有硬件寄存器，Linux 由内核管理硬件
2. ESP32 输出 ROM 引导程序和分区表信息，Linux 使用普通文件系统
3. ESP32 直接驱动 WiFi/BLE 芯片，Linux 由系统网络栈管理
4. ESP32 配置了更多硬件外设（显示屏、按钮、LED、电池检测），Linux 版本功能精简

### 3.3 模拟模式的工作方式

使用 `--sim` 参数运行时：

```bash
docker run -it --rm meshtastic-native meshtasticd --sim -d /var/lib/meshtasticd
```

**启动日志关键信息**：

```
Running in simulated mode.
Portduino critical error: Failed to open posix file /dev/spidev0.0, errno=2
No hardware spi chip found...
Activate sim radio on SPI port
Radio freq=906.875, config.lora.frequency_offset=0.000
sim init success
API server listen on TCP port 4403
```

**工作原理**：
1. 尝试打开 `/dev/spidev0.0` 失败（容器内无硬件）
2. 自动切换到模拟无线电模式
3. 模拟 LoRa 无线电，频率 906.875 MHz（US 频段）
4. TCP API 在 4403 端口监听，可用客户端连接

**节点信息**：
- 节点 ID：`0x4e1c43b`
- 节点名称：`Meshtastic c43b`
- 自动广播节点信息到网络

**用途**：
- 无需真实硬件即可测试 meshtasticd 功能
- 验证配置文件、API 接口
- 开发和调试客户端应用

---

## 4. 实用技巧

### 4.1 停止容器

**交互式容器（`docker run -it`）**：
- 正常情况：按 `Ctrl+C` 停止
- 如果无效：按 `Ctrl+C` 两次，或按 `Ctrl+\`
- 如果仍无效：另开终端执行 `docker stop <容器ID>`

**后台容器（`docker run -d`）**：
```bash
# 查看运行中的容器
docker ps

# 停止容器
docker stop <容器ID或名称>

# 删除容器（如果没有使用 --rm）
docker rm <容器ID或名称>
```

### 4.2 查看日志

**实时查看日志**：
```bash
docker logs -f <容器ID或名称>
```

**查看最近 N 行日志**：
```bash
docker logs --tail 50 <容器ID或名称>
```

**查看带时间戳的日志**：
```bash
docker logs -t <容器ID或名称>
```

### 4.3 清理资源

**查看镜像**：
```bash
docker images | grep meshtastic
```

**删除镜像**：
```bash
docker rmi meshtastic-native
```

**查看所有容器（包括已停止）**：
```bash
docker ps -a
```

**清理所有已停止的容器**：
```bash
docker container prune
```

**清理未使用的镜像**：
```bash
docker image prune
```

### 4.4 进入运行中的容器

如果需要在运行中的容器内执行命令：

```bash
# 进入容器 shell
docker exec -it <容器ID或名称> bash

# 执行单个命令
docker exec <容器ID或名称> ls /var/lib/meshtasticd
```

### 4.5 端口映射

如果需要从宿主机访问容器内的服务：

```bash
# 映射 TCP API 端口
docker run -d --name meshtastic-test -p 4403:4403 meshtastic-native meshtasticd --sim -d /var/lib/meshtasticd

# 映射 Web UI 端口
docker run -d --name meshtastic-test -p 4403:4403 -p 9443:9443 meshtastic-native meshtasticd --sim -d /var/lib/meshtasticd
```

然后可以用 Meshtastic Python 客户端连接：
```bash
pip install meshtastic
meshtastic --host localhost
```

---

## 5. 总结

本次实践完成了：
1. 使用 Dockerfile 在 x86-64 平台编译 meshtasticd
2. 从容器镜像中提取编译产物（ELF 可执行文件）
3. 在容器中运行 meshtasticd 并验证功能（模拟模式）

关键收获：
- 理解了 Meshtastic 的两种运行模式（单片机固件 vs Linux 守护进程）
- 掌握了 Docker 镜像和容器的区别
- 了解了架构匹配的重要性（x86-64 vs aarch64）
- 学会了使用模拟模式测试 meshtasticd

下一步：
- 在 Orange Pi 3B 上验证硬件兼容性（Armbian 测试）
- 配置 Buildroot 交叉编译环境，编译 aarch64 版本
- 在 HAOS 中创建 meshtasticd 软件包

