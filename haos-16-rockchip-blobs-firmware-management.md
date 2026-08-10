# HAOS Rockchip 引导固件管理（rkbin / rockchip-blobs）

> 记录日期：2026-08-10
> 范围：HAOS 所有 Rockchip 板（`board/rockchips/` 下 7 块自定义板 + 官方 green/odroid 等）
> 相关：`haos-06`（烧录指南）、`rock2a-08`（vendor 内核移植）、`x88pro13-05`（DDR 频率排查）

---

## 1. 机制：rockchip-blobs 包

Buildroot 包 `buildroot-external/package/rockchip-blobs/`：

```makefile
ROCKCHIP_BLOBS_SITE    = https://github.com/rockchip-linux/rkbin/archive
ROCKCHIP_BLOBS_SOURCE  = <VERSION>.tar.gz   # VERSION = rkbin commit sha
```

从 Rockchip 官方 rkbin 仓库下载后安装到 `BINARIES_DIR`：
- `bl31.elf` ← ATF（ARM Trusted Firmware BL31）
- `ram_init.bin` ← TPL（DDR 初始化程序）

U-Boot 组装 `u-boot-rockchip.bin` 时引用这两个文件（defconfig 里的 `BR2_TARGET_UBOOT_NEEDS_ATF_BL31` / `NEEDS_TPL`）。

## 2. 配置方式（defconfig 三行）

```makefile
BR2_PACKAGE_ROCKCHIP_BLOBS=y
BR2_PACKAGE_ROCKCHIP_BLOBS_VERSION="<rkbin commit>"
BR2_PACKAGE_ROCKCHIP_BLOBS_ATF="bin/rk35/<soc>_bl31_<ver>.elf"
BR2_PACKAGE_ROCKCHIP_BLOBS_TPL="bin/rk35/<soc>_ddr_<freq>MHz_v<ver>.bin"
```

当前各板：

| SoC | 板 | rkbin commit | ATF | DDR/TPL |
|-----|-----|-------------|-----|---------|
| RK3528 | rock2a / rock2a_rkr1 / x88pro13 | `74213af` | `rk3528_bl31_v1.20.elf` | `rk3528_ddr_1056MHz_v1.11.bin` |
| RK3566 | rock3c / orangepi3b / dk602 / dfamtb156 | `b4558da` | `rk3568_bl31_v1.43.elf` | `rk3566_ddr_1056MHz_v1.18.bin` |

（x88pro13 例外：TPL 用 786MHz 修改版，见第 4 章）

## 3. 关键事实：官方旧 commit 永久可下载

- 上游 rkbin 会**清理旧版本** bin：最新版仅保留 `rk3528_bl31_v1.21` / `ddr v1.13`、`rk3568_bl31_v1.46` / `rk3566_ddr v1.25` 等，旧版 v1.20 / v1.11 / v1.43 / v1.18 已被删除。
- 但 GitHub `archive/<sha>.tar.gz` 对**任意 commit 永久保留** → 只要 `BR2_PACKAGE_ROCKCHIP_BLOBS_VERSION` 指向旧 commit，就永远能下载，**不受上游清理影响**。
- 含义：依赖旧版本 bin 无需 fork、无需本地缓存搬运。

## 4. 自定义 bin 的处理（结论 + 教训）

**现状**：`rk3528_ddr_786MHz_v1.11_modified.bin`（X88Pro13 专用，用 `ddrbin_tool.py` 从 v1.11 生成）放在**板级目录** + defconfig 用**相对路径**引用：

```makefile
BR2_PACKAGE_ROCKCHIP_BLOBS_TPL="../../../buildroot-external/board/rockchips/rk3528_tvbox_x88pro13/patches/rockchip-blobs/bin/rk35/rk3528_ddr_786MHz_v1.11_modified.bin"
```

**⚠️ 不能放 `patches/rockchip-blobs/` 打补丁**：Buildroot 补丁机制只处理文本补丁，会跳过 `.bin`（`buildroot/support/scripts/apply-patches.sh:96-98`）。详见 `x88pro13-05`。

**2026-08-10 曾探索"fork rkbin 统一管理"方案，完整实施后撤回**：

- 做法：fork `lovely-him/rkbin` + 给包加 `BR2_PACKAGE_ROCKCHIP_BLOBS_SITE` 选项（default 官方地址）+ 7 块板 defconfig 切到 fork
- **结论**：不需要。真正"官方从未有"的自定义 bin 仅 X88Pro13 一个；其余 6 块板指官方旧 commit 即可（见第 3 章）。fork 的维护成本（同步上游、保留旧版本、push）对单一自定义 bin 是过度工程。
- **教训**：
  1. 官方旧 commit archive 永久可用 → "上游清理"不是 fork 的理由
  2. fork 集中管理 bin 的价值只在"未来持续多块板自定义 bin"时才成立
  3. 改动未 commit 时回滚极简单：`git checkout -- buildroot-external/`
  4. 若未来启用：给 `rockchip-blobs` 加 SITE 选项（default 官方、向后兼容）+ defconfig 指向 fork 的 commit，是干净的做法

## 5. 烧录工具文件（board/*/loader/*.bin）

`board/rockchips/*/loader/` 下的 `rk3528_spl_loader_786MHz_v1.11.106.bin` 等是 **RKDevTool GUI 烧录用**的打包 Loader（`boot_merger` 工具 + `RK3528MINIALL.ini` 生成，含 DDR init + USB plug + SPL）。

- **非构建链**：构建生成的 `haos_*.img` 内嵌 `idbloader.img`（U-Boot SPL），不依赖这些文件
- 与 rkbin/fork 无关，保留在板级目录作为烧录工具（生成步骤见 `haos-06`）

## 6. 相关笔记

- `haos-06`：Rockchip 烧录指南（loader 生成、RKDevTool）
- `rock2a-08`：vendor 内核移植（rkr1）
- `x88pro13-05`：DDR 频率不匹配排查（自定义 DDR bin 的由来）
- `kyx-t7y-01`：RK3326 DDR / loader 生成
