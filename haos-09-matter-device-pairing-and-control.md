# 香橙派3B HAOS 的 Matter 设备配网与控制指南

本文档记录在香橙派3B运行的Home Assistant OS上配网和控制Matter设备（WiFi和Thread）的完整流程。

---

## 1. 环境准备与系统检查

### 1.1 系统要求

| 组件 | 最低版本 | 说明 |
|------|----------|------|
| Home Assistant OS | 17.1 | 支持 Matter 和 Thread |
| Home Assistant Core | 2026.3.0 | Matter 集成需要 |
| Matter Server | 2.x | 作为 Add-on 安装 |
| OpenThread Border Router | 2.16.5+ | Thread 设备需要 |

### 1.2 服务状态验证

通过串口或 SSH 连接到 HAOS，执行以下检查：

**检查 Matter Server 状态**
```bash
ha apps info core_matter_server
```
确认 `state: started`

**检查蓝牙状态**
```bash
hciconfig hci0
```
确认输出包含 `UP RUNNING`，Bluetooth 5.0 或更高版本

**检查网络和 IPv6**
```bash
ha network info
```
确认以太网接口有 IPv6 地址（`fdba:` 或 `fe80:` 开头）

**检查 mDNS 服务**
```bash
systemctl is-active systemd-resolved
resolvectl mdns end0
```
确认 `active` 和 `yes`

### 1.3 Matter Server 配置

Matter Server 需要配置蓝牙适配器 ID 才能直接通过 HAOS 的蓝牙进行设备配网。

**配置步骤**：
1. 打开 HA Web UI
2. `Settings → Add-ons → Matter Server → Configuration`
3. 添加配置项：
   ```yaml
   bluetooth_adapter_id: 0
   ```
4. 保存并重启 Matter Server

**验证配置**：
```bash
ha apps info core_matter_server | grep bluetooth
```
应显示 `bluetooth_adapter_id: 0`

### 1.4 Thread 额外前置要求

如果需要配网 Matter over Thread 设备，必须先完成以下配置。

#### 1.4.1 IPv6 Router Advertisement 修复

OpenThread Border Router 需要接收 IPv6 Router Advertisement 才能正确路由 Thread 设备流量。HAOS 默认禁用了此功能，需要手动启用。

**临时启用（立即生效）**：
```bash
sysctl -w net.ipv6.conf.end0.accept_ra=2
sysctl -w net.ipv6.conf.end0.accept_ra_defrtr=1
```

#### 1.4.2 永久配置

创建持久化配置文件，确保重启后自动应用：

```bash
cat > /etc/sysctl.d/99-thread-ipv6.conf << 'EOF'
# Enable IPv6 Router Advertisement for Thread Border Router
net.ipv6.conf.end0.accept_ra = 2
net.ipv6.conf.end0.accept_ra_defrtr = 1
EOF
```

**验证配置**：
```bash
cat /etc/sysctl.d/99-thread-ipv6.conf
sysctl net.ipv6.conf.end0.accept_ra
```
应显示 `net.ipv6.conf.end0.accept_ra = 2`

**重启 OpenThread Border Router**：
```bash
ha apps restart core_openthread_border_router
```

等待约 10 秒后检查状态：
```bash
docker exec addon_core_openthread_border_router ot-ctl state
```
应显示 `leader`

---

## 2. Matter WiFi 设备配网

### 2.1 配网原理

Matter WiFi 设备配网分为三个阶段：

1. **BLE 配对**：Matter Server 通过蓝牙（hci0）扫描并连接设备
2. **WiFi 凭据推送**：通过 BLE 将 WiFi SSID 和密码发送给设备
3. **WiFi 上线**：设备断开 BLE，通过 WiFi 连接到网络，Matter Server 通过 IP 建立订阅

### 2.2 配网步骤

#### 2.2.1 准备设备

- 将 Matter WiFi 设备置于配对模式（通常长按复位键 5-10 秒）
- 设备 LED 应快速闪烁
- 准备设备的配对码（11 位数字，格式如 `1560-380-6717`）

#### 2.2.2 通过 Matter Server Web UI 配网

1. **打开 Matter Server Web UI**
   ```
   Settings → Add-ons → Matter Server → Open Web UI
   ```

2. **发起配网**
   - 点击 `Commission node`
   - 选择 `Commission new WiFi device`

3. **填写 WiFi 凭据**
   - 在弹出的对话框中填写：
     - WiFi SSID（网络名称）
     - WiFi Password（密码）
   - 点击 `Set WiFi credentials`

4. **填写配对码**
   - 在下一个对话框中输入设备的 11 位数字配对码
   - 点击 `Commission`

5. **等待配网完成**
   - Matter Server 会显示配网进度
   - 通常需要 30-60 秒
   - 成功后显示 `Commissioning completed`

#### 2.2.3 配对码说明

**推荐使用数字配对码**（11 位数字），而不是 QR 码的 `MT:` 格式字符串。

原因：部分设备厂商的 QR 码存在编码错误（Discriminator 不匹配），导致配网失败。数字配对码更可靠，兼容性更好。

### 2.3 验证与控制

#### 2.3.1 在 HA 中查看设备

配网成功后，设备会自动出现在 Home Assistant 中：

1. 打开 HA Web UI
2. `Settings → Devices & Services → Matter`
3. 查看新配对的设备，显示：
   - 设备名称和型号
   - 厂商信息
   - 支持的功能（开关、传感器等）

#### 2.3.2 控制设备

点击设备进入详情页，可以：
- 查看所有实体（entities）
- 直接控制设备（开关、调光、颜色等）
- 添加到仪表板
- 创建自动化

**示例：控制智能插座**
```yaml
# 在 HA 仪表板中添加开关卡片
type: entities
entities:
  - entity_id: switch.matter_plug
    name: 智能插座
```

成功控制设备即表示配网完全正常。

---

## 3. Matter Thread 设备配网

### 3.1 配网原理

Matter Thread 设备配网与 WiFi 设备的主要区别：

| 阶段 | WiFi 设备 | Thread 设备 |
|------|-----------|-------------|
| 网络凭据 | WiFi SSID + 密码 | Thread Dataset（网络密钥、PAN ID 等） |
| 网络协议 | WiFi (802.11) | Thread (802.15.4) |
| 网络角色 | 直连路由器 | 通过 Border Router 连接 |

配网流程：
1. **BLE 配对**：Matter Server 通过蓝牙连接设备
2. **Thread 凭据推送**：将 Thread 网络 Dataset 发送给设备
3. **Thread 上线**：设备加入 Thread 网络，成为 Border Router 的子设备

### 3.2 获取 Thread Dataset

Thread Dataset 是 Thread 网络的完整凭据，包含网络密钥、PAN ID、信道等信息。

**通过串口获取**：
```bash
docker exec addon_core_openthread_border_router ot-ctl dataset active -x
```

**输出示例**：
```
0e080000000000010000000300000f4a0300000c35060004001fffe00208ba3b894f8cc1a58a0708fd90fc4fb6a2a15f05109f0cc86aea733a2ebec50a606a791f7e030e68612d7468726561642d3465393001024e900410d6f44b8f78786bda007d620d349b6dfe0c0402a0f7f8
```

这是一个十六进制编码的字符串，包含了 Thread 网络的所有配置信息。复制此字符串备用。

### 3.3 配网步骤

#### 3.3.1 准备设备

- 将 Matter Thread 设备置于配对模式（长按复位键 5-10 秒）
- 设备 LED 快速闪烁
- 准备设备的配对码（11 位数字）

#### 3.3.2 通过 Matter Server Web UI 配网

1. **打开 Matter Server Web UI**
   ```
   Settings → Add-ons → Matter Server → Open Web UI
   ```

2. **发起配网**
   - 点击 `Commission node`
   - 选择 `Commission new Thread device`

3. **设置 Thread Dataset**
   - 在弹出的对话框中，`Thread Dataset` 输入框粘贴前面获取的十六进制字符串
   - 点击 `Set Thread Dataset`

4. **填写配对码**
   - 在下一个对话框中输入设备的 11 位数字配对码
   - 点击 `Commission`

5. **等待配网完成**
   - Matter Server 显示配网进度
   - 设备通过 BLE 接收 Thread 凭据
   - 设备加入 Thread 网络
   - 成功后显示 `Commissioning completed`

### 3.4 验证与控制

#### 3.4.1 在 HA 中查看设备

配网成功后，设备出现在 Home Assistant 中：

1. `Settings → Devices & Services → Matter`
2. 查看新配对的 Thread 设备
3. 设备信息显示厂商、型号和功能

#### 3.4.2 串口验证 Thread 连接

**查看 Thread 子设备**：
```bash
docker exec addon_core_openthread_border_router ot-ctl child table
```

**输出示例**：
```
| ID  | RLOC16 | Timeout | Age | LQ In | C_VN |R|D|N|Ver|CSL|QMsgCnt|Suprvsn| Extended MAC     |
+-----+--------+---------+-----+-------+------+-+-+-+---+---+-------+-------+------------------+
|   1 | 0xbc01 |     240 |  72 |     3 |   10 |1|1|1|  4| 0 |     0 |   129 | d23eb4805c6f0cb8 |
```

关键信息：
- **RLOC16**: Thread 网络中的短地址（如 `0xbc01`）
- **LQ In**: 链路质量（3 表示最佳）
- **Extended MAC**: 设备的唯一标识符

**查看邻居表**：
```bash
docker exec addon_core_openthread_border_router ot-ctl neighbor table
```

**输出示例**：
```
| Role | RLOC16 | Age | Avg RSSI | Last RSSI |R|D|N| Extended MAC     | Version |
+------+--------+-----+----------+-----------+-+-+-+------------------+---------+
|   C  | 0xbc01 |  72 |      -57 |       -59 |1|1|1| d23eb4805c6f0cb8 |       4 |
```

- **Role**: `C` 表示 Child（子设备）
- **Avg RSSI**: 平均信号强度（-57 dBm 表示信号良好）

#### 3.4.3 控制设备

在 HA 中控制 Thread 设备的方式与 WiFi 设备完全相同：

1. 点击设备进入详情页
2. 查看和控制实体（开关、传感器、灯光等）
3. 添加到仪表板或创建自动化

**示例：控制 Thread 智能灯泡**
```yaml
# 自动化：晚上自动开灯
automation:
  - alias: "晚上开启 Thread 灯泡"
    trigger:
      - platform: sun
        event: sunset
    action:
      - service: light.turn_on
        target:
          entity_id: light.matter_thread_bulb
        data:
          brightness: 200
```

成功控制设备即表示 Thread 网络和 Matter 配网完全正常。

---

## 附录：串口验证命令参考

本附录提供常用的串口诊断命令，用于排查配网问题或验证系统状态。

### A.1 Thread 网络状态查询

**查看 Border Router 角色**：
```bash
docker exec addon_core_openthread_border_router ot-ctl state
```
期望输出：`leader`

**查看 Thread 网络配置**：
```bash
docker exec addon_core_openthread_border_router ot-ctl dataset active
```
输出包含：
- Network Name（如 `ha-thread-4e90`）
- PAN ID（如 `0x4e90`）
- Channel（如 `15`）
- Network Key

**查看路由表**：
```bash
docker exec addon_core_openthread_border_router ot-ctl router table
```

**查看子设备列表**：
```bash
docker exec addon_core_openthread_border_router ot-ctl child table
```

### A.2 Matter Server 日志查看

**查看最近 50 条日志**：
```bash
docker logs addon_core_matter_server --tail 50
```

**查看配网相关日志**：
```bash
docker logs addon_core_matter_server 2>&1 | grep -E 'Commissioned|Node ID|Subscription'
```

**关键日志示例**：

**配网成功**：
```
INFO [matter_server.server.device_controller] Starting Matter commissioning with code using Node ID 4.
INFO [matter_server.server.device_controller] Commissioned Node ID: 4 vs 4
INFO [matter_server.server.device_controller] Matter commissioning of Node ID 4 successful.
INFO [matter_server.server.device_controller] Commissioning of Node ID 4 completed.
```

**订阅建立**：
```
INFO [matter_server.server.device_controller] <Node:4> Subscription succeeded with report interval [1, 60]
```

### A.3 蓝牙状态检查

**查看蓝牙适配器状态**：
```bash
hciconfig hci0
```
期望输出包含：
- `UP RUNNING`
- `HCI Version: 5.0` 或更高

**查看蓝牙设备信息**：
```bash
hciconfig -a
```

### A.4 网络和 IPv6 检查

**查看网络接口**：
```bash
ha network info
```

**查看 IPv6 地址**：
```bash
ip -6 addr show end0
```
应包含：
- 全局 IPv6 地址（`fdba:` 开头）
- 链路本地地址（`fe80:` 开头）

**检查 IPv6 RA 配置**：
```bash
sysctl net.ipv6.conf.end0.accept_ra
```
期望输出：`net.ipv6.conf.end0.accept_ra = 2`

**检查 mDNS 状态**：
```bash
systemctl is-active systemd-resolved
resolvectl mdns end0
```

### A.5 Matter Server 配置检查

**查看 Matter Server 完整配置**：
```bash
ha apps info core_matter_server
```

**验证蓝牙适配器 ID**：
```bash
ha apps info core_matter_server | grep bluetooth_adapter_id
```
期望输出：`bluetooth_adapter_id: 0`

---

## 文档版本

- **创建日期**：2026-03-06
- **HAOS 版本**：17.1
- **HA Core 版本**：2026.3.0
- **Matter Server 版本**：2.x
- **OpenThread Border Router 版本**：2.16.5

---

**文档结束**
