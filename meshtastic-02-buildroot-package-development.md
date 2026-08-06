# Buildroot 软件包开发指南

本文档说明如何在 HAOS Buildroot 中创建和扩展软件包，以 meshtastic 为例。

## 一、Buildroot 包的基本结构

每个包需要以下文件：

```
buildroot-external/package/<pkgname>/
├── Config.in           # 包配置选项（必需）
├── <pkgname>.mk        # 构建脚本（必需）
├── <pkgname>.hash      # 校验和（可选）
└── patches/            # 补丁目录（可选）
```

## 二、文件说明

### Config.in

定义包的配置选项和依赖关系：

```kconfig
config BR2_PACKAGE_MESHTASTIC
	bool "Meshtastic Native Daemon"
	select BR2_PACKAGE_YAML_CPP      # 自动启用依赖
	select BR2_PACKAGE_LIBGPIOD
	help
	  包的描述信息

	  https://meshtastic.org
```

**关键点**：
- 配置名称：`BR2_PACKAGE_<大写包名>`
- `select`：自动启用依赖包
- `depends on`：声明前置条件
- `help`：帮助文本（缩进两个空格）

### <pkgname>.mk

构建脚本，定义如何下载、编译、安装：

```makefile
################################################################################
#
# Meshtastic Native Daemon
#
################################################################################

# 基本信息
MESHTASTIC_VERSION = v2.7.15.567b8ea
MESHTASTIC_SITE = https://github.com/meshtastic/firmware.git
MESHTASTIC_SITE_METHOD = git
MESHTASTIC_GIT_SUBMODULES = YES
MESHTASTIC_LICENSE = GPL-3.0
MESHTASTIC_LICENSE_FILES = LICENSE

# 依赖列表
MESHTASTIC_DEPENDENCIES = \
	yaml-cpp \
	libgpiod \
	bluez5_utils

# 自定义构建步骤
define MESHTASTIC_BUILD_CMDS
	cd $(@D) && \
	$(TARGET_CONFIGURE_OPTS) \
	/usr/bin/python3 -m platformio run --environment buildroot
endef

# 安装到目标系统
define MESHTASTIC_INSTALL_TARGET_CMDS
	$(INSTALL) -D -m 0755 $(@D)/.pio/build/buildroot/program \
		$(TARGET_DIR)/usr/bin/meshtasticd
endef

# 安装 systemd 服务
define MESHTASTIC_INSTALL_INIT_SYSTEMD
	$(INSTALL) -D -m 0644 $(BR2_EXTERNAL_HAOS_PATH)/package/meshtastic/meshtasticd.service \
		$(TARGET_DIR)/usr/lib/systemd/system/meshtasticd.service
endef

# 声明包类型
$(eval $(generic-package))
```

**关键变量**：
- `<PKGNAME>_VERSION`：版本号
- `<PKGNAME>_SITE`：下载地址
- `<PKGNAME>_SITE_METHOD`：下载方式（git/wget/file）
- `<PKGNAME>_DEPENDENCIES`：依赖包列表
- `$(@D)`：包的构建目录
- `$(TARGET_DIR)`：目标根文件系统目录
- `$(TARGET_CONFIGURE_OPTS)`：交叉编译工具链环境变量

**可自定义的步骤**：
- `<PKGNAME>_CONFIGURE_CMDS`：配置步骤
- `<PKGNAME>_BUILD_CMDS`：编译步骤
- `<PKGNAME>_INSTALL_TARGET_CMDS`：安装到目标系统
- `<PKGNAME>_INSTALL_INIT_SYSTEMD`：安装 systemd 服务
- `<PKGNAME>_PRE_BUILD_HOOKS`：编译前钩子

## 三、如何确定依赖和编译配置

### 3.1 确定依赖库的方法

以 meshtastic 为例，依赖库的来源有以下几种：

#### 方法 1：查看编译错误

最直接的方法是尝试编译，根据错误信息添加依赖：

```bash
make meshtastic
```

典型错误示例：

```
fatal error: yaml-cpp/yaml.h: No such file or directory
 → 需要添加 yaml-cpp

fatal error: gpiod.h: No such file or directory
 → 需要添加 libgpiod

fatal error: i2c/smbus.h: No such file or directory
 → 需要添加 i2c-tools
```

#### 方法 2：查看源码的构建配置

查看 `platformio.ini` 中的 `lib_deps`：

```bash
cd /path/to/meshtastic/firmware
cat variants/native/portduino-buildroot/platformio.ini
```

输出示例：
```ini
lib_deps =
    ${env.lib_deps}
    rweather/Crypto
    lovyan03/LovyanGFX
```

这些是 PlatformIO 管理的库，但系统级依赖需要从编译错误中推断。

#### 方法 3：参考其他发行版的实现

查看 OpenWrt 的 meshtasticd 包：

```bash
# OpenWrt 包定义
https://github.com/openwrt/packages/blob/master/net/meshtasticd/Makefile

DEPENDS:=+libyaml-cpp +libgpiod +bluez-libs +libusb-1.0 +libuv +libopenssl
```

#### 方法 4：查看源码的 include 语句

```bash
grep -r "#include" src/platform/portduino/ | grep -E "<(yaml|gpiod|bluetooth|usb|uv|ssl)>"
```

输出示例：
```cpp
#include <yaml-cpp/yaml.h>      → yaml-cpp
#include <gpiod.h>              → libgpiod
#include <bluetooth/bluetooth.h> → bluez5_utils
#include <libusb-1.0/libusb.h>  → libusb
#include <uv.h>                 → libuv
#include <openssl/ssl.h>        → openssl
```

#### 依赖库名称映射

注意 Buildroot 包名可能与头文件名不同：

| 头文件/库名 | Buildroot 包名 | 查找方法 |
|------------|---------------|---------|
| `yaml-cpp/yaml.h` | `yaml-cpp` | `grep -r "yaml-cpp" buildroot/package/*/Config.in` |
| `gpiod.h` | `libgpiod` | `grep -r "libgpiod" buildroot/package/*/Config.in` |
| `bluetooth/bluetooth.h` | `bluez5_utils` | `grep -r "bluez" buildroot/package/*/Config.in` |
| `libusb-1.0/libusb.h` | `libusb` | `grep -r "libusb" buildroot/package/*/Config.in` |
| `i2c/smbus.h` | `i2c-tools` | `grep -r "i2c-tools" buildroot/package/*/Config.in` |

### 3.2 确定编译配置的方法

#### 交叉编译工具链变量

这些变量是 PlatformIO 的 `platform-native` builder 在 `board=buildroot` 时读取的：

**来源 1：查看 PlatformIO 源码**

```bash
# PlatformIO platform-native 的构建脚本
https://github.com/platformio/platform-native/blob/master/builder/main.py
```

关键代码：
```python
if board == "buildroot":
    env["CC"] = os.environ.get("TARGET_CC", "gcc")
    env["CXX"] = os.environ.get("TARGET_CXX", "g++")
    env["AR"] = os.environ.get("TARGET_AR", "ar")
    env["RANLIB"] = os.environ.get("TARGET_RANLIB", "ranlib")
```

**来源 2：参考 OpenWrt 的实现**

```makefile
# OpenWrt packages/net/meshtasticd/Makefile
define Build/Compile
    cd $(PKG_BUILD_DIR) && \
    TARGET_CC="$(TARGET_CC)" \
    TARGET_CXX="$(TARGET_CXX)" \
    TARGET_AR="$(TARGET_AR)" \
    TARGET_RANLIB="$(TARGET_RANLIB)" \
    python3 -m platformio run -e buildroot
endef
```

**来源 3：Buildroot 官方文档**

Buildroot 提供的标准变量（见手册第 18.6.2 节）：

| Buildroot 变量 | 说明 | 示例值 |
|---------------|------|--------|
| `$(TARGET_CC)` | 交叉编译 C 编译器 | `aarch64-buildroot-linux-gnu-gcc` |
| `$(TARGET_CXX)` | 交叉编译 C++ 编译器 | `aarch64-buildroot-linux-gnu-g++` |
| `$(TARGET_AR)` | 归档工具 | `aarch64-buildroot-linux-gnu-ar` |
| `$(TARGET_RANLIB)` | 索引工具 | `aarch64-buildroot-linux-gnu-ranlib` |
| `$(TARGET_LDFLAGS)` | 链接器标志 | `-L/path/to/sysroot/usr/lib` |
| `$(TARGET_CFLAGS)` | C 编译标志 | `-Os -pipe` |

#### PlatformIO 特定变量

这些变量控制 PlatformIO 的行为：

```makefile
PLATFORMIO_CORE_DIR=$(@D)/.pio/core           # PlatformIO 核心目录
PLATFORMIO_LIBDEPS_DIR=$(@D)/.pio/libdeps     # 库依赖目录
PLATFORMIO_PACKAGES_DIR=$(@D)/.pio/packages   # 工具链包目录
PLATFORMIO_SETTING_ENABLE_TELEMETRY=0         # 禁用遥测
```

**来源**：PlatformIO 官方文档
- https://docs.platformio.org/en/latest/envvars.html

#### 优化标志

```makefile
PLATFORMIO_BUILD_FLAGS="-Os -ffunction-sections -fdata-sections -Wl,--gc-sections"
```

| 标志 | 说明 |
|-----|------|
| `-Os` | 优化代码大小 |
| `-ffunction-sections` | 每个函数放入独立段 |
| `-fdata-sections` | 每个数据放入独立段 |
| `-Wl,--gc-sections` | 链接时删除未使用的段 |

**来源**：GCC 文档和嵌入式系统最佳实践

### 3.3 实际推导过程示例

以 meshtastic 为例，完整的推导过程：

```bash
# 1. 首次尝试编译
make meshtastic
# 错误：yaml-cpp/yaml.h: No such file or directory
# → 添加 yaml-cpp

# 2. 再次编译
make meshtastic-dirclean && make meshtastic
# 错误：gpiod.h: No such file or directory
# → 添加 libgpiod

# 3. 继续编译
make meshtastic-dirclean && make meshtastic
# 错误：i2c/smbus.h: No such file or directory
# → 添加 i2c-tools

# 4. 查看 OpenWrt 实现确认完整依赖列表
curl -s https://raw.githubusercontent.com/openwrt/packages/master/net/meshtasticd/Makefile | grep DEPENDS
# 输出：DEPENDS:=+libyaml-cpp +libgpiod +bluez-libs +libusb-1.0 +libuv +libopenssl
# → 补充 bluez5_utils, libusb, libuv, openssl

# 5. 查看 PlatformIO platform-native 源码确认需要的环境变量
curl -s https://raw.githubusercontent.com/platformio/platform-native/master/builder/main.py | grep TARGET_
# → 确认需要 TARGET_CC, TARGET_CXX, TARGET_AR, TARGET_RANLIB
```

### 3.4 验证依赖是否完整

编译成功后，检查二进制文件的动态链接库：

```bash
aarch64-buildroot-linux-gnu-readelf -d output/target/usr/bin/meshtasticd | grep NEEDED
```

输出示例：
```
0x0000000000000001 (NEEDED)             Shared library: [libyaml-cpp.so.0.8]
0x0000000000000001 (NEEDED)             Shared library: [libgpiod.so.2]
0x0000000000000001 (NEEDED)             Shared library: [libbluetooth.so.3]
0x0000000000000001 (NEEDED)             Shared library: [libusb-1.0.so.0]
0x0000000000000001 (NEEDED)             Shared library: [libuv.so.1]
0x0000000000000001 (NEEDED)             Shared library: [libssl.so.3]
0x0000000000000001 (NEEDED)             Shared library: [libcrypto.so.3]
```

如果缺少某个库，运行时会报错：
```
error while loading shared libraries: libyaml-cpp.so.0.8: cannot open shared object file
```

## 四、创建新包的步骤

### 1. 创建包目录

```bash
mkdir -p buildroot-external/package/mypackage
```

### 2. 创建 Config.in

```bash
cat > buildroot-external/package/mypackage/Config.in << 'EOF'
config BR2_PACKAGE_MYPACKAGE
	bool "My Package"
	help
	  My package description
EOF
```

### 3. 创建 mypackage.mk

```bash
cat > buildroot-external/package/mypackage/mypackage.mk << 'EOF'
MYPACKAGE_VERSION = 1.0.0
MYPACKAGE_SITE = https://example.com/mypackage-$(MYPACKAGE_VERSION).tar.gz
MYPACKAGE_LICENSE = MIT

define MYPACKAGE_BUILD_CMDS
	$(MAKE) $(TARGET_CONFIGURE_OPTS) -C $(@D)
endef

define MYPACKAGE_INSTALL_TARGET_CMDS
	$(INSTALL) -D -m 0755 $(@D)/mypackage $(TARGET_DIR)/usr/bin/mypackage
endef

$(eval $(generic-package))
EOF
```

### 4. 注册到 Config.in

编辑 `buildroot-external/Config.in`，添加：

```kconfig
source "$BR2_EXTERNAL_HAOS_PATH/package/mypackage/Config.in"
```

### 5. 启用并编译

```bash
make rk3566_orangepi3b_defconfig
make menuconfig  # 找到并启用 mypackage
make mypackage
```

## 五、常用命令

```bash
# 只编译某个包
make <pkgname>

# 清理包的构建目录
make <pkgname>-dirclean

# 重新配置包
make <pkgname>-reconfigure

# 查看详细编译过程
make <pkgname> V=1

# 查看包的依赖关系
make <pkgname>-show-depends

# 查看包的构建顺序
make <pkgname>-show-build-order
```

## 六、扩展 meshtastic 包示例

### 场景 1：添加 Web UI 支持

**修改 Config.in**：

```kconfig
config BR2_PACKAGE_MESHTASTIC
	bool "Meshtastic Native Daemon"
	...

if BR2_PACKAGE_MESHTASTIC

config BR2_PACKAGE_MESHTASTIC_WEBUI
	bool "Enable Web UI support"
	select BR2_PACKAGE_LIBULFIUS
	help
	  Enable the web interface for meshtasticd

endif
```

**修改 meshtastic.mk**：

```makefile
# 条件依赖
ifeq ($(BR2_PACKAGE_MESHTASTIC_WEBUI),y)
MESHTASTIC_DEPENDENCIES += libulfius liborcania libyder
MESHTASTIC_WEBUI_FLAGS = -lssl -lcrypto -lulfius
else
MESHTASTIC_WEBUI_FLAGS =
endif

# 在编译命令中使用
define MESHTASTIC_BUILD_CMDS
	cd $(@D) && \
	PLATFORMIO_BUILD_FLAGS="-Os $(MESHTASTIC_WEBUI_FLAGS)" \
	/usr/bin/python3 -m platformio run --environment buildroot
endef
```

### 场景 2：升级版本

修改 `meshtastic.mk`：

```makefile
# 从
MESHTASTIC_VERSION = v2.7.15.567b8ea

# 改为
MESHTASTIC_VERSION = v2.7.19.bb3d6d5
```

重新编译：

```bash
make meshtastic-dirclean
make meshtastic
```

### 场景 3：添加补丁

创建补丁文件 `buildroot-external/package/meshtastic/patches/0001-custom-fix.patch`：

```diff
--- a/src/platform/portduino/PortduinoGlue.cpp
+++ b/src/platform/portduino/PortduinoGlue.cpp
@@ -10,7 +10,7 @@
-#define LORA_CS 8
+#define LORA_CS 10  // Orange Pi 3B GPIO
```

Buildroot 会在 Patch 阶段自动应用 `patches/` 目录下的所有 `.patch` 文件。

## 七、参考资料

### 官方文档
- [Buildroot 手册](https://buildroot.org/downloads/manual/manual.html)
- 第 18 章：Adding new packages to Buildroot
- 第 19 章：Package-specific make targets

### 参考包示例
- **简单包**：`buildroot/package/hello/`
- **CMake 包**：`buildroot/package/opencv/`
- **Git 下载**：`buildroot/package/azure-iot-sdk-c/`
- **systemd 服务**：`buildroot-external/package/os-agent/`
- **自定义编译**：`buildroot-external/package/meshtastic/`

### 学习方法
1. 阅读 Buildroot 手册了解基础概念
2. 找一个类似的现有包作为模板
3. 复制并修改为自己的包
4. 逐步测试和调整
5. 查看编译日志排查问题

## 八、调试技巧

### 查看实际执行的命令

```bash
make meshtastic V=1
```

### 进入包的构建目录手动测试

```bash
cd output/build/meshtastic-v2.7.15.567b8ea
# 手动执行编译命令测试
```

### 查看构建日志

```bash
cat output/build/meshtastic-v2.7.15.567b8ea/.stamp_built
```

### 检查依赖关系

```bash
make meshtastic-show-depends
```

输出示例：
```
yaml-cpp libgpiod bluez5_utils libusb libuv openssl i2c-tools
```

---

**文档版本**：v1.1
**创建日期**：2026-03-07
**最后更新**：2026-03-07
**更新内容**：添加第三章"如何确定依赖和编译配置"，详细说明依赖库和编译参数的推导方法
