# USB Gadget 配置指南

## 1. 功能说明

将 DK602 设备配置为 USB Mass Storage 设备，通过板载 Type-C 接口（fcc00000.usb）与 PC 进行文件共享。

**实现效果：**
- DK602 作为 USB 存储设备连接到 PC
- 共享容量：512MB FAT32 分区
- 双向文件传输：PC 和设备端均可读写
- 不影响设备正常运行和数据分区挂载
- 支持手动启动/停止，保留 Type-C Host 模式灵活性

## 2. 前提条件检查

### 2.1 硬件检查

检查 USB OTG 控制器是否存在：

```bash
ls /sys/devices/platform/fcc00000.usb/
```

**预期输出：** 应包含 `udc` 目录。

检查设备树 dr_mode 配置：

```bash
cat /sys/firmware/devicetree/base/usb@fcc00000/dr_mode
```

**预期输出：**
```
otg
```

**注意：** 如果输出为 `host`，说明设备树未配置为 OTG 模式，需要修改设备树并重新编译烧录系统。

### 2.2 软件检查

检查 UDC 是否已注册：

```bash
ls /sys/class/udc/
```

**预期输出：**
```
fcc00000.usb
```

检查内核是否包含 USB Gadget 模块：

```bash
ls /lib/modules/$(uname -r)/kernel/drivers/usb/gadget/
```

**预期输出：** 应包含 `libcomposite.ko` 文件。

检查 configfs 是否已挂载：

```bash
mount | grep configfs
```

**预期输出：**
```
configfs on /sys/kernel/config type configfs (rw,nosuid,nodev,noexec,relatime)
```

如果以上检查全部通过，说明系统已具备 USB Gadget 配置条件。

## 3. 快速开始（推荐）

### 3.1 获取配置脚本

配置脚本源码见附录 6.1 和 6.2。将脚本保存到 `/mnt/data/` 目录：

- `/mnt/data/usb-gadget-start.sh` - 启动 USB Gadget
- `/mnt/data/usb-gadget-stop.sh` - 停止 USB Gadget

赋予执行权限：

```bash
chmod +x /mnt/data/usb-gadget-start.sh
chmod +x /mnt/data/usb-gadget-stop.sh
```

### 3.2 启动 USB Gadget

执行启动脚本：

```bash
/mnt/data/usb-gadget-start.sh
```

**预期输出：**
```
=== USB Mass Storage Gadget 启动 ===
加载 libcomposite 模块...
镜像文件不存在，创建 512MB 镜像文件...
512+0 records in
512+0 records out
镜像文件创建完成，请在 PC 上格式化为 FAT32
配置 USB Gadget...
USB Gadget 配置完成
启用 USB Gadget...

=== 配置验证 ===
UDC 状态: fcc00000.usb
导出文件: /mnt/data/usb_share.img
镜像大小: 512.0M

=== 启动完成 ===
请将 Type-C 线缆连接到 PC
PC 应该能识别到一个 USB 存储设备
```

**注意：** 镜像文件只需创建一次，后续重启设备或重新运行脚本时会自动检测并跳过创建步骤，避免数据丢失。

### 3.3 PC 端操作

**首次使用：格式化为 FAT32**

将 DK602 的 Type-C 接口连接到 PC，PC 会识别到一个新的 USB 存储设备。首次使用时需要格式化：

**Windows 操作：**
1. 点击"格式化磁盘"提示
2. 文件系统：选择 FAT32
3. 卷标：HAOS_SHARE（可选）
4. 点击"开始"

**Linux 操作：**
```bash
# 查找设备
lsblk

# 格式化为 FAT32（假设设备为 /dev/sdb）
sudo mkfs.vfat -F 32 -n HAOS_SHARE /dev/sdb
```

**macOS 操作：**
1. 打开"磁盘工具"
2. 选择新识别的设备
3. 点击"抹掉"
4. 格式：MS-DOS (FAT)
5. 名称：HAOS_SHARE
6. 点击"抹掉"

**日常使用：拷贝文件**

格式化完成后，就可以像普通 U 盘一样拷贝文件了。拷贝完成后，务必在 PC 端安全弹出 U 盘。

### 3.4 设备端查看文件

在 PC 端拷贝文件并安全弹出后，设备端需要重新挂载镜像文件才能看到最新内容：

```bash
# 如果已挂载，先卸载
umount /tmp/usb_test 2>/dev/null || true

# 重新挂载镜像文件
mount -o loop /mnt/data/usb_share.img /tmp/usb_test
```

**预期输出：**
```
mount: (hint) your fstab has been modified, but systemd still uses
       the old version; use 'systemctl daemon-reload' to reload.
```

刷新 systemd 配置：

```bash
systemctl daemon-reload
```

查看文件：

```bash
ls -la /tmp/usb_test/
```

**预期输出示例：**
```
total 24
drwxr-xr-x    3 root     root          4096 Jan  1  1970 .
drwxrwxrwt   11 root     root          4096 Jun 25 17:30 ..
drwxr-xr-x    2 root     root          4096 Mar 28  2026 System Volume Information
-rwxr-xr-x    1 root     root          2640 Mar 28  2026 usb-gadget-start.sh
-rwxr-xr-x    1 root     root           694 Mar 28  2026 usb-gadget-stop.sh
```

**关键点：** 只需要重新挂载（umount + mount），不需要停止 USB Gadget。

### 3.5 停止 USB Gadget

如需恢复 Type-C 接口为 Host 模式，执行停止脚本：

```bash
/mnt/data/usb-gadget-stop.sh
```

**预期输出：**
```
=== USB Mass Storage Gadget 停止 ===
禁用 USB Gadget...

=== 停止完成 ===
Type-C 接口已恢复为 Host 模式

重新启动 USB Gadget:
  /mnt/data/usb-gadget-start.sh
```

## 4. 手动配置（详细步骤）

本章节提供手动配置的详细步骤，供需要深入了解 USB Gadget 配置原理的用户参考。日常使用建议直接使用第 3 章的脚本。

### 4.1 创建镜像文件

创建 512MB 的镜像文件：

```bash
dd if=/dev/zero of=/mnt/data/usb_share.img bs=1M count=512
```

**预期输出：**
```
512+0 records in
512+0 records out
536870912 bytes (512.0MB) copied, 1.244926 seconds, 411.3MB/s
```

验证文件创建成功：

```bash
ls -lh /mnt/data/usb_share.img
```

**预期输出：**
```
-rw-r--r--    1 root     root      512.0M Jun 25 17:25 /mnt/data/usb_share.img
```

**注意：** 镜像文件只需创建一次，后续使用时无需重新创建。重新创建会导致已有数据丢失。

### 4.2 加载 libcomposite 模块

加载 libcomposite 模块以启用 USB Gadget configfs 接口：

```bash
modprobe libcomposite
```

验证 usb_gadget 目录已创建：

```bash
ls /sys/kernel/config/
```

**预期输出：**
```
netconsole  pci_ep  usb_gadget
```

### 4.3 配置 USB Gadget

#### 4.3.1 创建 Gadget 实例

```bash
mkdir -p /sys/kernel/config/usb_gadget/g1
cd /sys/kernel/config/usb_gadget/g1
```

#### 4.3.2 设置 USB 设备信息

```bash
echo 0x1d6b > idVendor                              # Vendor ID (Linux Foundation)
echo 0x0104 > idProduct                             # Product ID (Multifunction Composite Gadget)
mkdir -p strings/0x409
echo 'DK602' > strings/0x409/manufacturer
echo 'HAOS Storage' > strings/0x409/product
echo '123456789' > strings/0x409/serialnumber
```

#### 4.3.3 创建 Mass Storage 功能

```bash
mkdir -p functions/mass_storage.0
echo /mnt/data/usb_share.img > functions/mass_storage.0/lun.0/file
echo 1 > functions/mass_storage.0/lun.0/removable
```

验证配置：

```bash
cat functions/mass_storage.0/lun.0/file
```

**预期输出：**
```
/mnt/data/usb_share.img
```

#### 4.3.4 创建配置并链接功能

```bash
mkdir -p configs/c.1/strings/0x409
echo 'Config 1: Mass Storage' > configs/c.1/strings/0x409/configuration
ln -s functions/mass_storage.0 configs/c.1/
```

验证链接：

```bash
ls -la configs/c.1/
```

**预期输出：**
```
total 0
drwxr-xr-x    3 root     root             0 Jun 25 17:28 .
drwxr-xr-x    3 root     root             0 Jun 25 17:28 ..
-rw-r--r--    1 root     root          4096 Jun 25 17:28 MaxPower
-rw-r--r--    1 root     root          4096 Jun 25 17:28 bmAttributes
lrwxrwxrwx    1 root     root             0 Jun 25 17:28 mass_storage.0 -> ../../../../usb_gadget/g1/functions/mass_storage.0
drwxr-xr-x    3 root     root             0 Jun 25 17:28 strings
```

#### 4.3.5 启用 USB Gadget

```bash
echo fcc00000.usb > UDC
```

验证 UDC 绑定：

```bash
cat UDC
```

**预期输出：**
```
fcc00000.usb
```

### 4.4 验证配置

检查内核日志：

```bash
dmesg | tail -10
```

**预期输出（包含以下关键信息）：**
```
[  558.861149] Mass Storage Function, version: 2009/09/11
[  558.861172] LUN: removable file: (no medium)
```

检查 UDC 状态：

```bash
ls /sys/class/udc/
```

**预期输出：**
```
fcc00000.usb
```

## 5. 常见操作

### 5.1 PC → 设备传输文件

**操作流程：**

1. 在 PC 端拷贝文件到 U 盘
2. 在 PC 端安全弹出 U 盘
3. 在设备端重新挂载镜像文件：

```bash
umount /tmp/usb_test 2>/dev/null || true
mount -o loop /mnt/data/usb_share.img /tmp/usb_test
systemctl daemon-reload
```

4. 查看文件：

```bash
ls -la /tmp/usb_test/
```

### 5.2 设备 → PC 传输文件

**操作流程：**

1. 在设备端挂载镜像文件（如果未挂载）：

```bash
mkdir -p /tmp/usb_test
mount -o loop /mnt/data/usb_share.img /tmp/usb_test
systemctl daemon-reload
```

2. 在设备端写入文件：

```bash
echo 'Hello from DK602!' > /tmp/usb_test/test.txt
```

3. 同步文件系统：

```bash
sync
```

4. 卸载镜像文件：

```bash
umount /tmp/usb_test
```

5. 在 PC 端刷新 U 盘，即可看到新文件

### 5.3 停止和重启 USB Gadget

**停止 USB Gadget（恢复 Host 模式）：**

```bash
/mnt/data/usb-gadget-stop.sh
```

或手动执行：

```bash
echo '' > /sys/kernel/config/usb_gadget/g1/UDC
```

**重启 USB Gadget：**

```bash
/mnt/data/usb-gadget-start.sh
```

或手动执行：

```bash
echo fcc00000.usb > /sys/kernel/config/usb_gadget/g1/UDC
```

## 6. 附录

### 6.1 usb-gadget-start.sh 源码

```bash
#!/bin/bash
# USB Mass Storage Gadget 启动脚本
# 用途：将 DK602 配置为 USB Mass Storage 设备，通过 Type-C 接口与 PC 共享文件

set -e

# 配置参数
IMG_FILE="/mnt/data/usb_share.img"
IMG_SIZE_MB=512
GADGET_DIR="/sys/kernel/config/usb_gadget/g1"
UDC_NAME="fcc00000.usb"

echo "=== USB Mass Storage Gadget 启动 ==="

# 1. 加载 libcomposite 模块
if ! lsmod | grep -q libcomposite; then
    echo "加载 libcomposite 模块..."
    modprobe libcomposite
else
    echo "libcomposite 模块已加载"
fi

# 2. 检查镜像文件是否存在
if [ ! -f "$IMG_FILE" ]; then
    echo "镜像文件不存在，创建 ${IMG_SIZE_MB}MB 镜像文件..."
    dd if=/dev/zero of="$IMG_FILE" bs=1M count=$IMG_SIZE_MB
    echo "镜像文件创建完成，请在 PC 上格式化为 FAT32"
else
    echo "镜像文件已存在: $IMG_FILE"
fi

# 3. 检查 USB Gadget 是否已配置
if [ -d "$GADGET_DIR" ]; then
    echo "USB Gadget 已配置"

    # 检查是否已启用
    if [ -n "$(cat $GADGET_DIR/UDC 2>/dev/null)" ]; then
        echo "USB Gadget 已启用"
        echo "如需重新配置，请先运行 usb-gadget-stop.sh"
        exit 0
    fi
else
    echo "配置 USB Gadget..."

    # 创建 gadget 实例
    mkdir -p "$GADGET_DIR"
    cd "$GADGET_DIR"

    # 设置 USB 设备信息
    echo 0x1d6b > idVendor
    echo 0x0104 > idProduct
    mkdir -p strings/0x409
    echo 'DK602' > strings/0x409/manufacturer
    echo 'HAOS Storage' > strings/0x409/product
    echo '123456789' > strings/0x409/serialnumber

    # 创建 Mass Storage 功能
    mkdir -p functions/mass_storage.0
    echo "$IMG_FILE" > functions/mass_storage.0/lun.0/file
    echo 1 > functions/mass_storage.0/lun.0/removable

    # 创建配置
    mkdir -p configs/c.1/strings/0x409
    echo 'Config 1: Mass Storage' > configs/c.1/strings/0x409/configuration
    ln -s functions/mass_storage.0 configs/c.1/

    echo "USB Gadget 配置完成"
fi

# 4. 启用 USB Gadget
echo "启用 USB Gadget..."
echo "$UDC_NAME" > "$GADGET_DIR/UDC"

# 5. 验证配置
echo ""
echo "=== 配置验证 ==="
echo "UDC 状态: $(cat $GADGET_DIR/UDC)"
echo "导出文件: $(cat $GADGET_DIR/functions/mass_storage.0/lun.0/file)"
echo "镜像大小: $(ls -lh $IMG_FILE | awk '{print $5}')"

echo ""
echo "=== 启动完成 ==="
echo "请将 Type-C 线缆连接到 PC"
echo "PC 应该能识别到一个 USB 存储设备"
echo ""
echo "设备端挂载命令:"
echo "  mkdir -p /tmp/usb_test"
echo "  mount -o loop $IMG_FILE /tmp/usb_test"
echo "  systemctl daemon-reload"
echo ""
echo "停止 USB Gadget:"
echo "  /mnt/data/usb-gadget-stop.sh"
```

### 6.2 usb-gadget-stop.sh 源码

```bash
#!/bin/bash
# USB Mass Storage Gadget 停止脚本
# 用途：禁用 USB Gadget，恢复 Type-C 接口为 Host 模式

set -e

GADGET_DIR="/sys/kernel/config/usb_gadget/g1"

echo "=== USB Mass Storage Gadget 停止 ==="

# 检查 USB Gadget 是否存在
if [ ! -d "$GADGET_DIR" ]; then
    echo "USB Gadget 未配置"
    exit 0
fi

# 检查是否已启用
if [ -z "$(cat $GADGET_DIR/UDC 2>/dev/null)" ]; then
    echo "USB Gadget 已停止"
    exit 0
fi

# 禁用 USB Gadget
echo "禁用 USB Gadget..."
echo '' > "$GADGET_DIR/UDC"

echo ""
echo "=== 停止完成 ==="
echo "Type-C 接口已恢复为 Host 模式"
echo ""
echo "重新启动 USB Gadget:"
echo "  /mnt/data/usb-gadget-start.sh"
```

---

**文档版本：** 2.0
**最后更新：** 2026-03-28
**适用版本：** Home Assistant OS 17.1 (DK602 RK3566)
