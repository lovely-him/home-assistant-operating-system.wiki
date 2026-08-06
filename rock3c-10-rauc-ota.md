# 第十章：RAUC OTA 更新机制

**前置阅读**：第五章介绍了 U-Boot 的 A/B 引导逻辑（从 `BOOT_ORDER` 中选槽、递减计数器）；本章从 RAUC 的视角解释**同一套 A/B 机制的另一半**——OTA 包如何安装到空闲槽，以及 RAUC 如何与 U-Boot 切换引导目标。

---

## 10.1 RAUC 是什么？

RAUC（Robust Auto-Update Controller）是一个专为嵌入式 Linux 设备设计的 OTA 更新框架，核心特性：

- **签名验证**：每个 OTA 包（`.raucb`）必须由受信证书签名，防止安装篡改的固件
- **A/B 原子更新**：写入空闲槽，引导确认后才切换，失败自动回滚
- **兼容性检查**：`compatible` 字段确保不同硬件机型不会互相安装
- **钩子脚本**：通过 `rauc-hook` 处理非标准的安装过程（如引导加载程序更新）

RAUC 不直接知道 U-Boot 的 `BOOT_ORDER` 变量，它通过读写 U-Boot 环境（`/etc/fw_env.config` 配置，第九章已介绍）来操控引导状态。

---

## 10.2 `system.conf`：RAUC 的运行时配置

RAUC 守护进程在运行时读取 `/etc/rauc/system.conf`，该文件由 `post-build.sh` 中的 `write_rauc_config()` 通过 `tempio` 渲染 `system.conf.gtpl` 生成。对于 rock3c（`BOOTLOADER=uboot`，`BOOT_SPL=true`），渲染结果为：

```ini
[system]
compatible=haos-rock3c
mountprefix=/run/rauc
statusfile=/mnt/boot/rauc.db
bootloader=uboot

[keyring]
path=/etc/rauc/keyring.pem

[slot.boot.0]
device=/dev/disk/by-partlabel/hassos-boot
type=vfat
allow-mounted=true

[slot.spl.0]
device=/dev/disk/by-partlabel/hassos-boot
type=raw

[slot.kernel.0]
device=/dev/disk/by-partlabel/hassos-kernel0
type=raw
bootname=A

[slot.rootfs.0]
device=/dev/disk/by-partlabel/hassos-system0
type=raw
parent=kernel.0

[slot.kernel.1]
device=/dev/disk/by-partlabel/hassos-kernel1
type=raw
bootname=B

[slot.rootfs.1]
device=/dev/disk/by-partlabel/hassos-system1
type=raw
parent=kernel.1
```

### 关键字段解释

**`compatible=haos-rock3c`**：RAUC 的机型标识符，与 OTA 包 manifest 中的 `compatible` 字段必须完全匹配，否则 `install-check` 钩子返回 exit code 10 阻止安装。这防止了将 rock4c 的 OTA 包安装到 rock3c 上。

**`bootloader=uboot`**：告知 RAUC 使用 `fw_setenv`/`fw_printenv` 操控 U-Boot 环境变量来管理引导状态，而不是修改 GRUB 环境块。

**`statusfile=/mnt/boot/rauc.db`**：RAUC 将安装历史（时间戳、版本、槽状态）记录在 FAT32 引导分区的 `rauc.db` 文件中，方便调试。

**`[slot.boot.0]`**：
- `type=vfat`：boot 分区是 FAT32 格式，RAUC 知道如何挂载它并覆盖内容
- `allow-mounted=true`：允许在该分区已挂载时更新（boot 分区在运行时被 systemd 挂载在 `/mnt/boot`）

**`[slot.spl.0]`**：
- 注意：`device` 也是 `hassos-boot`（**与 boot.0 使用同一分区设备**）
- `type=raw`：SPL 更新使用原始 `dd` 写入，不走文件系统，因为引导加载程序需要写到特定偏移（32KB）

**`[slot.kernel.0]` / `[slot.rootfs.0]`**: 
- `parent=kernel.0` 表示 rootfs.0 和 kernel.0 属于同一"插槽组"——RAUC 保证同一组的槽要么全成功，要么全回滚
- `bootname=A`：与 U-Boot 中 `BOOT_ORDER="A B"` 的 `A` 对应，RAUC 通过此名称通知 U-Boot 切换槽

---

## 10.3 A/B 槽状态机（RAUC 视角）

RAUC 的 A/B 更新流程分为三个阶段：

```
阶段一：安装（Install）        阶段二：引导尝试（Trial Boot）    阶段三：确认（Mark Good）
─────────────────────────────────────────────────────────────────────────────────────
当前运行槽 A (active)          RAUC 通过 fw_setenv 设置：         系统运行正常后自动调用：
RAUC 安装到槽 B (inactive):     BOOT_ORDER="B A"                  rauc status mark-good
  - 写 spl.img → dd to 32KB     BOOT_B_LEFT=3                     fw_setenv BOOT_B_LEFT 3
  - 写 boot.vfat → mount copy   BOOT_A_LEFT=3               ←     （重置计数为 3，标记为好）
  - 写 kernel.img → raw write
  - 写 rootfs.img → raw write
                                 U-Boot 下次启动时：
                                 取 BOOT_ORDER 第一个槽 = B
                                 BOOT_B_LEFT=3 > 0 → 尝试从 B 启动
                                 BOOT_B_LEFT 减为 2 → 存回分区
                                 booti（启动内核）
```

**失败回滚场景**：如果槽 B 启动失败（内核崩溃/无法挂载 rootfs），U-Boot 重试计数：
- 第 1 次失败 → BOOT_B_LEFT=2 → 继续尝试 B
- 第 2 次失败 → BOOT_B_LEFT=1 → 继续尝试 B
- 第 3 次失败 → BOOT_B_LEFT=0 → 轮到 A：BOOT_A_LEFT=3 → 从 A 启动（旧版本）

这与第五章 `uboot-boot.ush` 中的嵌套 for 循环逻辑完全对应。

---

## 10.4 OTA 包 manifest：`manifest.raucm.gtpl`

OTA 包内的 manifest 文件（`manifest.raucm` 或 `rauc.manifest`）描述包内容。模板渲染后的结果（rock3c，`BOOT_SPL=true`）：

```ini
[update]
compatible=haos-rock3c
version=17.1

[bundle]
format=verity

[hooks]
filename=hook
hooks=install-check;

[image.boot]
filename=boot.vfat
hooks=install;

[image.kernel]
filename=kernel.img

[image.rootfs]
filename=rootfs.img

[image.spl]
filename=spl.img
hooks=install
```

### `format=verity`

RAUC bundle 格式为 `verity`，表示包内容使用 `dm-verity` 哈希树保护：
- 包创建时，对每个文件计算 Merkle 哈希树
- 安装时，RAUC 实时验证读取到的每个数据块是否与哈希匹配
- 任何位翻转或传输错误都会被检测到并中止安装

这是第七章 `haos.config` 中 `CONFIG_DM_VERITY=y` 的使用场景。

### `hooks=install-check;`（全局）

`install-check` 钩子在任何安装操作开始之前运行，检查 compatible 字段是否匹配：

```sh
# rauc-hook 中
case "$1" in
    install-check)
        if [ "$RAUC_MF_COMPATIBLE" = "$RAUC_SYSTEM_COMPATIBLE" ]; then
            check_grubenv  # 只对 GRUB 系统检查环境块完整性（rock3c 跳过）
            exit 0
        fi
        echo "Compatible does not match!" 1>&2
        exit 10  # RAUC 将此解释为"不兼容，中止安装"
        ;;
```

`$RAUC_MF_COMPATIBLE`（manifest 中的 `compatible`）必须等于 `$RAUC_SYSTEM_COMPATIBLE`（system.conf 中的 `compatible`），否则安装被拒绝。

### `[image.boot]` 的 `hooks=install`

boot 分区使用自定义安装逻辑，而不是 RAUC 默认的整分区覆盖：

```sh
install_boot() {
    # 挂载现有 boot 分区（/mnt/boot）和新 boot.vfat 镜像
    mount "${RAUC_IMAGE_NAME}" "${BOOT_NEW}"

    # 备份用户配置文件（*.txt，如 cmdline.txt、haos-config.txt）
    cp -f "${BOOT_MNT}"/*.txt "${BOOT_TMP}/" || true

    # 用新内容覆盖 boot 分区
    cp -rf "${BOOT_NEW}"/* "${BOOT_MNT}/"

    # 恢复用户配置（确保用户对 cmdline.txt 的自定义修改在 OTA 后保留）
    cp -f "${BOOT_TMP}"/*.txt "${BOOT_MNT}/" || true
}
```

关键设计：**用户的 `cmdline.txt` 和 `haos-config.txt` 在 OTA 后保留**。如果没有这个备份/恢复逻辑，用户通过串口 U-Boot 写入的自定义配置会在每次 OTA 后丢失。

### `[image.spl]` 的 `hooks=install`

SPL/U-Boot 更新比较特殊，需要绕过文件系统直接写入磁盘的特定偏移：

```sh
install_spl() {
    DEVICE_CHILD="$(findfs LABEL="hassos-boot")"   # = /dev/mmcblk0p3 (例)
    DEVICE_ROOT="/dev/$(lsblk -no pkname "${DEVICE_CHILD}")"  # = /dev/mmcblk0

    if [ "${PART_LABEL}" = "gpt" ]; then
        # GPT 磁盘：从 spl.img 的 sector 64 开始写到磁盘 sector 64（跳过 GPT 头）
        dd if="${RAUC_IMAGE_NAME}" of="${DEVICE_ROOT}" conv=notrunc \
           bs=512 seek=64 skip=64
    else
        # MBR 磁盘（其他板型）：先写 440 字节的 MBR boot code，再写扇区 1 以后
        dd if="${RAUC_IMAGE_NAME}" of="${DEVICE_ROOT}" conv=notrunc bs=1 count=440
        dd if="${RAUC_IMAGE_NAME}" of="${DEVICE_ROOT}" conv=notrunc bs=512 seek=1 skip=1
    fi
}
```

**GPT 磁盘的 dd 参数解析**（rock3c 使用 GPT hybrid）：
- `seek=64`：从磁盘的 sector 64（= 32KB）开始写
- `skip=64`：从 `spl.img` 的 sector 64（= 32KB）开始读
- `conv=notrunc`：不截断目标文件/设备
- 效果：将新 `spl.img` 中 32KB 以后的内容（u-boot-rockchip.bin 的实际数据）写入磁盘 32KB 以后，保留磁盘前 32KB（GPT 头区域）不变

这确保了 U-Boot 更新时不破坏 GPT 分区表，同时将新的 TPL+SPL+ATF+U-Boot proper 原子地写入正确位置。

---

## 10.5 证书体系

HAOS 维护三类证书：

| 证书文件 | 用途 | 谁可验证 |
|---|---|---|
| `ota/rel-ca.pem` | 正式发布证书 | 所有生产构建的设备 |
| `ota/dev-ca.pem` | 开发测试证书（包含发布+开发双证书） | 开发构建设备 |
| `/build/cert.pem` | 自签名单次证书（构建时生成） | 持有该证书的设备 |

**设备 keyring 策略**（`install_rauc_certs()` 逻辑）：
- `DEPLOYMENT=production` → keyring 只含 `rel-ca.pem`，只接受正式发布的 OTA 包
- `DEPLOYMENT=development` → keyring 含 `dev-ca.pem`（已包含 dev + rel 双证书）

当构建时使用自签名证书（`/build/key.pem` 不存在）且该证书不受 `dev-ca.pem` 信任时，自签名证书被追加到 keyring，使本地构建的 OTA 包能被本地设备验证——这是开发迭代的便利设计。

---

## 10.6 rockchip RAUC 整体流程

以下是执行一次完整 OTA 的事件序列（以当前运行槽 A，更新到槽 B 为例）：

```
1. HA Supervisor 调用 RAUC：rauc install haos_rk3566-rock3c-17.2.raucb
2. RAUC 验证签名（openssl verify 使用 /etc/rauc/keyring.pem）
3. RAUC 执行 install-check 钩子（验证 compatible 字段）
4. RAUC 执行 [image.spl] slot-install → install_spl()
   - dd spl.img → /dev/mmcblk0（skip=64, seek=64）
5. RAUC 执行 [image.boot] slot-install → install_boot()
   - 备份 *.txt → 覆盖 /mnt/boot → 恢复 *.txt
6. RAUC 写 [image.kernel] → /dev/disk/.../hassos-kernel1（raw write）
7. RAUC 写 [image.rootfs] → /dev/disk/.../hassos-system1（raw write）
8. RAUC 调用 fw_setenv 更新引导状态：
   - BOOT_ORDER="B A"
   - BOOT_B_LEFT=3
9. RAUC 记录安装结果到 /mnt/boot/rauc.db
10. 系统重启
11. U-Boot 读取 bootstate → 取 BOOT_ORDER 的第一项 B → BOOT_B_LEFT=3 > 0
12. 递减 BOOT_B_LEFT=2，存回分区
13. 从 hassos-kernel1 + hassos-system1 启动（槽 B）
14. 系统启动成功 → hassio-supervisor 调用 rauc status mark-good
15. fw_setenv BOOT_B_LEFT 3  ← 重置计数，标记 B 为稳定槽
```

---

## 10.7 RAUC 与 HA Supervisor 的接口

在运行时，HA Supervisor 通过 D-Bus 调用 RAUC 守护进程（`/org/freedesktop/rauc`）：

```
rauc.Installer.Install(bundle_path)   → 启动 OTA 安装
rauc.Installer.GetProgress()          → 查询安装进度
rauc.GetSlotStatus()                  → 查询 A/B 槽当前状态
rauc.mark(what="good", slot_identifier="booted")  → 标记当前槽为稳定
```

Supervisor 通过 os-release 中的 `VERSION_ID` 知道当前版本号，通过 RAUC D-Bus 接口知道运行中的槽。整个 OTA 流程对用户来说只是 HA 管理界面上的一个"更新"按钮。

---

## 10.8 小结

RAUC 在 HAOS 中的作用：

```
构建阶段（post-build.sh）：
  生成/验证签名证书 → 渲染 system.conf → 安装 keyring

打包阶段（genimage）：
  rauc sign(key, cert) + 所有组件文件 → .raucb 包

运行时安装（rauc install .raucb）：
  ① 验证签名
  ② install-check：compatible 检查
  ③ slot-install：
     spl   → dd to 磁盘 32KB（绕过 GPT 头）
     boot  → 挂载+备份配置+覆盖+恢复配置
     kernel → raw write 到 kernel1 分区
     rootfs → raw write 到 system1 分区
  ④ fw_setenv：BOOT_ORDER="B A"，BOOT_B_LEFT=3
  ⑤ 重启 → U-Boot 引导到新槽
  ⑥ 成功启动后：mark-good → BOOT_B_LEFT=3（稳定）
```

RAUC 机制是 HAOS "无需手动维护"体验的核心技术保障——任何一步失败都会自动回滚，用户永远不会因为 OTA 失败而变成砖头机。

---

**下一章**：[第十一章：AIC8800 自定义软件包](rock3c-11-custom-package-aic8800) — 解析如何将树外（out-of-tree）内核模块 AIC8800 WiFi 驱动封装为标准的 Buildroot 软件包，包括 `Config.in`、`.mk` 文件语法、固件安装和蓝牙 UART 服务配置。
