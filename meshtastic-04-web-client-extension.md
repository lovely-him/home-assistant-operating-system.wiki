# 阶段四：meshtasticd Web 客户端扩展

## 背景

meshtasticd 在 ESP32 和 Linux 上使用两套完全不同的 Web 服务器实现：

- **ESP32**：使用 `esp32_https_server` 库（`src/mesh/http/`），基于 ESP-IDF 内置 HTTP 和 mbedTLS，编译进固件，零外部依赖
- **Linux**：使用 ulfius HTTP 框架（`src/mesh/raspihttp/PiWebServer.cpp`），依赖系统库 ulfius、orcania、yder、openssl

两套实现在 PlatformIO 构建时通过 `build_src_filter` 互斥选择：

```ini
# portduino.ini (Linux)
build_src_filter = ... -<mesh/http/> +<mesh/raspihttp/>

# esp32.ini
build_src_filter = ... -<mesh/raspihttp>
```

Linux 上的 Web 功能通过 `__has_include` 实现可选启用：

```cpp
#ifdef PORTDUINO_LINUX_HARDWARE
#if __has_include(<ulfius.h>)
    // Web 服务器完整实现
#endif
#endif
```

当 ulfius 头文件存在于编译器 sysroot 中时，Web 功能自动启用；不存在时静默跳过，meshtasticd 正常运行但没有 Web UI。Buildroot 的 toolchain-wrapper 自动注入 `--sysroot`，交叉编译器能正确找到 staging 中的头文件，`__has_include` 直接工作，无需任何源码补丁。

## 架构设计（对齐 OpenWrt 官方）

### Web 功能可选开关

参考 OpenWrt 官方 [meshtasticd Makefile](https://github.com/meshtastic/openwrt) 的设计，Web 功能作为 meshtastic 包的子选项，默认启用：

```
BR2_PACKAGE_MESHTASTIC=y
└── BR2_PACKAGE_MESHTASTIC_WEB_SUPPORT=y (default y)
```

启用时通过 Kconfig `select` 自动拉入所有依赖，用户无需手动指定。

### 依赖链

```
meshtasticd (PiWebServer.cpp)
  └── ulfius v2.7.15 (HTTP 框架, cmake)
        ├── libmicrohttpd (Buildroot 上游包, 启用 SSL)
        ├── orcania v2.3.3 (基础工具库, cmake)
        └── yder v1.4.20 (日志库, cmake, 依赖 orcania)

meshtastic-web v2.6.7 (独立包, 反向依赖 meshtasticd)
  └── 从 GitHub Releases 下载预构建静态文件
```

Web 前端（meshtastic-web）和守护进程（meshtastic）是独立的两个包。meshtastic 不依赖 meshtastic-web，而是通过 `BR2_PACKAGE_MESHTASTIC_WEB_SUPPORT` 的 `select` 同时拉入 ulfius（编译依赖）和 meshtastic-web（运行时资源）。

### 标准目录布局

所有官方平台（Docker、OpenWrt、RPM、Buildroot）遵循相同的目录结构：

| 路径 | 用途 |
|------|------|
| `/usr/bin/meshtasticd` | 守护进程二进制 |
| `/etc/meshtasticd/config.yaml` | 主配置文件 |
| `/etc/meshtasticd/config.d/` | 用户自定义配置片段 |
| `/etc/meshtasticd/available.d/` | 可用配置模板（源码 `bin/config.d/`） |
| `/etc/meshtasticd/ssl/` | HTTPS 自签名证书 |
| `/usr/share/meshtasticd/web/` | Web 前端静态文件 |
| `/var/lib/meshtasticd/` | 运行时数据（VFS） |

## Buildroot 包实现

### 新增包清单

ulfius 及其依赖在 Buildroot 上游不存在，需要自建：

| 包名 | 版本 | 类型 | 关键配置 |
|------|------|------|----------|
| `orcania` | v2.3.3 | cmake | 无外部依赖 |
| `yder` | v1.4.20 | cmake | 依赖 orcania，`-DWITH_JOURNALD=OFF` |
| `ulfius` | v2.7.15 | cmake | 依赖 orcania、yder、libmicrohttpd，禁用 Jansson/CURL/GnuTLS/WebSocket |
| `meshtastic-web` | v2.6.7 | 预构建 | 从 GitHub Releases 下载 `build.tar`，解压静态文件 |

四个包均设置 `INSTALL_STAGING = YES`（meshtastic-web 除外），确保头文件安装到 sysroot 供 `__has_include` 评估。

### meshtastic.mk 条件依赖

```makefile
MESHTASTIC_DEPENDENCIES = yaml-cpp libgpiod bluez5_utils libusb libuv openssl i2c-tools

ifeq ($(BR2_PACKAGE_MESHTASTIC_WEB_SUPPORT),y)
MESHTASTIC_DEPENDENCIES += ulfius meshtastic-web
MESHTASTIC_WEB_BUILD_FLAGS = -lssl -lcrypto -lorcania -lyder -lulfius
endif

PLATFORMIO_BUILD_FLAGS="-Os -ffunction-sections -fdata-sections -Wl,--gc-sections $(MESHTASTIC_WEB_BUILD_FLAGS)"
```

Web 未启用时，ulfius 不被构建，`__has_include(<ulfius.h>)` 返回 false，PiWebServer.cpp 被静默跳过。

### defconfig 配置

```
BR2_PACKAGE_MESHTASTIC=y
BR2_PACKAGE_MESHTASTIC_WEB_SUPPORT=y
```

所有子依赖（orcania、yder、ulfius、meshtastic-web、libmicrohttpd + SSL）由 Config.in 的 `select` 自动拉入。

## 与 OpenWrt 官方的对比

| 差异点 | OpenWrt | Buildroot (本项目) |
|--------|---------|-------------------|
| ulfius/orcania/yder 来源 | 上游 packages feed 已有 | 自建 Buildroot 包 |
| PlatformIO 安装 | `host-python-platformio` 包 | 系统 pip 安装（Buildroot host-python3 缺少 SSL） |
| Web 功能开关 | `MESHTASTICD_ENABLE_WEB` | `BR2_PACKAGE_MESHTASTIC_WEB_SUPPORT` |
| 链接标志注入 | `$(if $(CONFIG_...),...)` | `ifeq ($(BR2_...),y)` |
| 源码补丁 | 无 | 无 |

两者在架构设计上一致：Web 功能可选、`__has_include` 直接工作、依赖链相同、目录布局相同。

## 验证

### 编译验证

```bash
# PiWebServer.cpp.o 应为 ~899KB（Web 功能已编译）
# 如果只有几 KB，说明 __has_include 评估失败
ls -lh .pio/build/buildroot/src/mesh/raspihttp/PiWebServer.cpp.o
```

### 运行时验证

```bash
# 服务状态
systemctl status meshtasticd

# Web 服务器端口（443 = HTTPS UI, 4403 = API）
ss -tlnp | grep -E '443|4403'

# Web 静态文件
ls /usr/share/meshtasticd/web/

# 浏览器访问（自签名证书，需手动信任）
# https://<device-ip>:443
```

## 参考资料

- [Meshtastic OpenWrt Package](https://github.com/meshtastic/openwrt)
- [Meshtastic Web Client](https://github.com/meshtastic/web)
- [PlatformIO LDF Documentation](https://docs.platformio.org/en/latest/librarymanager/ldf.html)
