# Git Patch 格式错误调试指南

> 日期：2026-02-27
> 问题：patch: **** malformed patch at line 328
> 涉及文件：buildroot-external/board/rk3528_tvbox_x88pro13/patches/linux/0001-arm64-dts-rockchip-Add-X88Pro13-board.patch

## 1. 问题背景

在为 Home Assistant OS 添加 RK3528 TV Box X88Pro13 板级支持时，执行 `make rk3528_tvbox_x88pro13` 编译失败，错误信息如下：

```
>>> linux 6.18.13 Patching

Applying 0001-arm64-dts-rockchip-Add-X88Pro13-board.patch using patch:
patching file arch/arm64/boot/dts/rockchip/Makefile
Hunk #1 succeeded at 95 (offset -5 lines).
patching file arch/arm64/boot/dts/rockchip/rk3528-x88pro13.dts
patch: **** malformed patch at line 328: --

make[1]: *** [package/pkg-generic.mk:239: /build/output/build/linux-6.18.13/.stamp_patched] Error 2
```

补丁文件的作用是为 Linux 内核添加 X88Pro13 TV Box 的设备树文件，包含：
- 新建 `arch/arm64/boot/dts/rockchip/rk3528-x88pro13.dts`（设备树定义）
- 修改 `arch/arm64/boot/dts/rockchip/Makefile`（添加编译规则）

该补丁基于 Linux 6.18.13 内核，使用 `git format-patch` 格式。

## 2. Git Patch 格式规范

Git patch 文件由以下部分组成：

### 2.1 补丁头部

```
From 0000000000000000000000000000000000000000 Mon Sep 17 00:00:00 2001
From: Home Assistant OS <os@home-assistant.io>
Date: Thu, 27 Feb 2026 00:00:00 +0000
Subject: [PATCH] arm64: dts: rockchip: Add X88Pro13 TV box board

<commit message>
---
```

### 2.2 统计信息

```
 arch/arm64/boot/dts/rockchip/Makefile         |   1 +
 .../boot/dts/rockchip/rk3528-x88pro13.dts     | 287 ++++++++++++++++++
 2 files changed, 288 insertions(+)
```

格式：`文件路径 | 行数变化 +/-符号`
- `287 ++++++++++++++++++` 表示新增 287 行
- 总计：`2 files changed, 288 insertions(+)` = 287 + 1（Makefile）

### 2.3 Diff 内容

每个文件的修改以 `diff --git` 开头，包含：

```
diff --git a/path/to/file b/path/to/file
index 旧哈希..新哈希 权限
--- a/path/to/file
+++ b/path/to/file
@@ -起始行,行数 +起始行,行数 @@
+新增的行
-删除的行
 上下文行
```

**Hunk 头部格式**：`@@ -旧文件起始,行数 +新文件起始,行数 @@`

对于新建文件：`@@ -0,0 +1,N @@` 表示新文件有 N 行内容。

### 2.4 结尾标记（可选）

```
--
2.39.0
```

Git 版本信息，由 `git format-patch` 自动添加。

### 2.5 关键约束

**patch 工具要求 hunk 头部声明的行数必须与实际内容行数完全匹配。**

例如：
- `@@ -0,0 +1,287 @@` 声明新文件有 287 行
- 实际必须有 287 行以 `+` 开头的内容
- 差一行都会导致 `malformed patch` 错误

## 3. 问题根源

通过对比 git 暂存区中能编译通过的版本和工作区中的问题版本，发现：

**已暂存版本（能编译通过）**：
```bash
$ git show :path/to/patch | grep '^@@ -0,0'
@@ -0,0 +1,247 @@

$ git show :path/to/patch | sed -n '41,/^--$/p' | grep -c '^+'
247
```
- 声明：247 行
- 实际：247 行
- 结论：匹配，正确

**工作区版本（编译失败）**：
```bash
$ grep '^@@ -0,0' patch_file
@@ -0,0 +1,288 @@

$ sed -n '41,/^--$/p' patch_file | grep -c '^+'
287
```
- 声明：288 行
- 实际：287 行
- 结论：**不匹配，缺少 1 行**

同时，统计信息行也不匹配：
```
 .../boot/dts/rockchip/rk3528-x88pro13.dts     | 288 ++++++++++++++++++
 2 files changed, 289 insertions(+)
```
声称有 288 行，但实际只有 287 行。

**根本原因**：在添加 USB 支持等功能时，修改了补丁内容（从 247 行增加到 287 行），但补丁头部错误地声明为 288 行，导致行数不匹配。

## 4. 错误的调试方向（经验教训）

### 4.1 被错误信息误导

错误信息：`patch: **** malformed patch at line 328: --`

**误判**：认为第 328 行本身有格式问题（空行、换行符等）。

**实际**：第 328 行是 patch 工具发现行数不匹配后报错的位置，不是问题的根源。错误信息的行号只是症状，不是病因。

### 4.2 反复修改换行符

**误判**：在文件末尾反复添加/删除换行符，尝试修复"格式问题"。

**实际**：换行符不是问题所在。patch 格式错误 99% 是行数不匹配，不是换行符问题。

### 4.3 忽略对比验证

**误判**：没有第一时间对比已暂存版本（能编译）和工作区版本（编译失败）的差异。

**实际**：用户明确说"之前暂存的修改就是能通过编译的"，应该立即对比两个版本的补丁头部声明和实际行数。

### 4.4 核心教训

- Patch 格式的核心是 **hunk 头部声明的行数必须与实际内容行数完全匹配**
- 遇到 patch 错误，第一步应该检查行数是否匹配，而不是修改文件末尾
- 有参考版本时，立即对比差异，不要猜测

## 5. 正确的调试流程

### 5.1 标准检查步骤

遇到 `malformed patch` 错误时，按以下顺序检查：

**步骤 1：找到 hunk 头部，查看声明的行数**

```bash
grep '^@@ -0,0' patch_file
# 输出：@@ -0,0 +1,288 @@
# 表示声明新文件有 288 行
```

**步骤 2：计算实际内容的行数**

```bash
# 从 hunk 头部所在行的下一行开始，到 -- 之前，统计以 + 开头的行数
sed -n '41,/^--$/p' patch_file | grep -c '^+'
# 输出：287
# 表示实际只有 287 行
```

注意：`41` 是 hunk 头部所在行号 + 1，可通过以下命令获取：

```bash
grep -n '^@@ -0,0' patch_file
# 输出：40:@@ -0,0 +1,288 @@
# 所以从第 41 行开始统计
```

**步骤 3：对比声明和实际**

- 声明：288 行
- 实际：287 行
- 结论：不匹配，需要修复

### 5.2 对比工作版本和问题版本

如果有能工作的版本（如 git 暂存区），立即对比：

```bash
# 查看已暂存版本的 hunk 头部
git show :path/to/patch | grep '^@@ -0,0'

# 统计已暂存版本的实际行数
git show :path/to/patch | sed -n '41,/^--$/p' | grep -c '^+'

# 查看未暂存的修改
git diff path/to/patch
```

对比两个版本的差异，找出问题所在。

### 5.3 修复方法

根据实际情况选择修复方案：

**方案 A：修改补丁头部（推荐）**

如果实际内容是正确的，只是头部声明错了：

```bash
# 1. 修改 hunk 头部
# 将 @@ -0,0 +1,288 @@ 改为 @@ -0,0 +1,287 @@

# 2. 修改统计信息行
# 将 | 288 +++ 改为 | 287 +++
# 将 2 files changed, 289 insertions(+) 改为 2 files changed, 288 insertions(+)
```

**方案 B：添加缺失的内容**

如果确实缺少了某些行，需要补充内容。

本次问题采用方案 A，修改后验证：

```bash
$ sed -n '41,/^--$/p' patch_file | grep -c '^+'
287

$ grep '^@@ -0,0' patch_file
@@ -0,0 +1,287 @@
```

声明和实际匹配，编译通过。

## 6. 防止误判的检查清单

### 6.1 Patch 错误的标准诊断流程

```bash
# 1. 找到 hunk 头部，查看声明的行数
grep '^@@' patch_file

# 2. 获取 hunk 头部的行号
grep -n '^@@ -0,0' patch_file
# 输出：40:@@ -0,0 +1,N @@

# 3. 统计实际内容的行数（从 hunk 头部下一行到 -- 之前）
sed -n '41,/^--$/p' patch_file | grep -c '^+'

# 4. 对比声明和实际是否一致
# 如果不一致，修改 hunk 头部和统计信息

# 5. 如果有能工作的版本，立即对比差异
git diff --cached patch_file  # 已暂存版本
git diff patch_file            # 未暂存版本
```

### 6.2 常用验证命令速查表

| 命令 | 作用 |
|------|------|
| `grep '^@@' patch_file` | 查找所有 hunk 头部 |
| `grep -n '^@@ -0,0' patch_file` | 查找新建文件的 hunk 头部及行号 |
| `sed -n 'N,/^--$/p' patch_file \| grep -c '^+'` | 统计从第 N 行到 `--` 之间的 `+` 行数 |
| `git show :path/to/patch` | 查看暂存区版本 |
| `git diff --cached patch_file` | 对比暂存区和 HEAD |
| `git diff patch_file` | 对比工作区和暂存区 |
| `wc -l patch_file` | 查看文件总行数 |
| `tail -5 patch_file \| od -c` | 查看文件末尾的字节内容（检查换行符） |

### 6.3 核心原则

1. **Patch 格式错误 99% 是行数不匹配**，不是换行符或空格问题
2. **错误信息的行号只是症状**，不是问题的根源
3. **先验证基本结构**（行数匹配），再关注细节（换行符、空格）
4. **有参考版本时，立即对比**，不要猜测
5. **修改补丁后，务必验证**声明行数与实际行数是否一致

### 6.4 适用场景

本指南适用于以下场景：
- Buildroot 应用内核补丁时报 `malformed patch` 错误
- 手动修改 git format-patch 生成的补丁文件后编译失败
- 合并多个补丁或调整补丁内容后出现格式错误

不适用于：
- 补丁内容本身的逻辑错误（如设备树语法错误）
- 补丁无法应用到目标代码（如上下文不匹配）
