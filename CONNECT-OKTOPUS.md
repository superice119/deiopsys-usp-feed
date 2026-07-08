# 连接 Oktopus USP 控制器（WebSocket MTP）实战记录

把装了本 feed 的 OpenWrt 设备（obuspa agent）接入 Oktopus 控制器的完整步骤。
本文命令与验证输出均来自 mt7621 真机对 `39.97.250.156` 的实际接入，非纸面推导。

---

## 0. 连接参数（Oktopus 社区版默认）

| 项 | 值 | 来源 |
|---|---|---|
| WS MTP 端点 | `ws://<controller>:8080/ws/agent` | Oktopus `ws` 服务默认 `SERVER_PORT=:8080`，路由 `/ws/agent` |
| 控制器 EndpointID | `oktopusController` | Oktopus `CONTROLLER_EID` 默认值 |
| 加密 | 无（明文 ws://，`:8081` 才是 wss） | `SERVER_NO_TLS` 默认走明文 8080 |
| 认证 | 无（默认 `SERVER_AUTH_ENABLE=false`） | 启用时才需 `/ws/agent/{passwd}` |
| 子协议 | `v1.usp` | obuspa 自动请求，无需配置 |
| eid 查询参数 | `?eid=<agent-EndpointID>` | obuspa 自动追加到 Path 后，**不要手动加** |

> Oktopus 社区版完整端口：`8080` ws / `8081` wss / `61613` STOMP / `1883`+`8883` MQTT /
> `9292` CWMP ACS / `8000` 控制器 REST API / `3000` 前端 / `4222` NATS / `27017` MongoDB。

---

## 1. 先验证控制器端点存在（在开发机上，不在板子上）

连板子之前，先确认控制器 ws 路由活着，避免盲配：

```sh
# 期望：不带 eid 返回 "Device id not found"（证明路由存在）
curl -s --connect-timeout 6 \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  -H "Sec-WebSocket-Protocol: v1.usp" \
  "http://39.97.250.156:8080/ws/agent"
# -> Device id not found

# 带 eid：期望 HTTP 101 Switching Protocols，且控制器立刻回一条 USP Get 消息
curl -s -i --connect-timeout 6 \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  -H "Sec-WebSocket-Protocol: v1.usp" \
  "http://39.97.250.156:8080/ws/agent?eid=os::00256D-HRGW00000001" | head -15
# -> HTTP/1.1 101 Switching Protocols
#    Sec-WebSocket-Protocol: v1.usp
#    (紧接一条二进制 USP 记录：from oktopusController, Get Device.DeviceInfo.*)
```

看到 `101` + 控制器回消息，说明端点、EndpointID、子协议全对，可以配板子了。

---

## 2. 确认 ControllerTrust 角色（在板子上）

控制器要能读写数据模型，必须分配一个全权限角色。查哪个 Role 是 `rw-n`（读写+通知）：

```sh
for r in 1 2 3; do
  echo "Role.$r: $(obuspa -c get "Device.LocalAgent.ControllerTrust.Role.$r.Permission.1.Param" 2>&1 | tail -1)"
done
# 本 feed 结果：Role.1 => rw-n (full_access) ; Role.2/3 => ---- (受限)
# => 给控制器分配 Device.LocalAgent.ControllerTrust.Role.1
```

## 3. 写入控制器配置（在板子上）

`dbset` 直接写 obuspa 数据库。**先停 daemon**，避免与运行中的进程争 sqlite：

```sh
/etc/init.d/obuspa stop; sleep 2

D=Device.LocalAgent.Controller.1
obuspa -c dbset $D.EndpointID   oktopusController
obuspa -c dbset $D.Alias        cpe-1
obuspa -c dbset $D.Enable       true
obuspa -c dbset $D.AssignedRole Device.LocalAgent.ControllerTrust.Role.1
obuspa -c dbset $D.MTP.1.Alias                    cpe-1
obuspa -c dbset $D.MTP.1.Enable                   true
obuspa -c dbset $D.MTP.1.Protocol                 WebSocket
obuspa -c dbset $D.MTP.1.WebSocket.Host           39.97.250.156
obuspa -c dbset $D.MTP.1.WebSocket.Port           8080
obuspa -c dbset $D.MTP.1.WebSocket.Path           /ws/agent
obuspa -c dbset $D.MTP.1.WebSocket.EnableEncryption false
obuspa -c dbset $D.MTP.1.WebSocket.KeepAliveInterval 30

# agent 自身的接收 MTP 实例（消除 "No enabled MTPs" 告警）
obuspa -c dbset Device.LocalAgent.MTP.1.Alias    cpe-1
obuspa -c dbset Device.LocalAgent.MTP.1.Enable   true
obuspa -c dbset Device.LocalAgent.MTP.1.Protocol WebSocket
obuspa -c dbset Device.LocalAgent.MTP.1.WebSocket.KeepAliveInterval 30

/etc/init.d/obuspa start
```

> 说明：`Controller.1.MTP.1` 是**出站**（agent 主动连控制器，本场景关键块）；
> `Device.LocalAgent.MTP.1` 是 agent **自身**的 MTP 实例，补上以消除告警。
> agent EndpointID 由 `/etc/board-db/config/device` 的 OUI+序列号派生，
> 例：`os::00256D-HRGW00000001`。

## 4. 验证连接（在板子上）

```sh
# 4.1 TCP 连接（期望 ESTABLISHED，retry=0）
netstat -tn | grep 39.97.250.156
# -> tcp ... 192.168.7.116:51576  39.97.250.156:8080  ESTABLISHED
obuspa -c get Device.LocalAgent.Controller.1.MTP.1.WebSocket.CurrentRetryCount
# -> 0

# 4.2 配置回读（确认全部写入）
obuspa -c get Device.LocalAgent.Controller.1. | grep -E 'EndpointID|AssignedRole|WebSocket.(Host|Port|Path)'

# 4.3 完整 USP 双向消息流（最强证据）—— 前台 -v 4 跑，抓握手+收发，Ctrl-C 结束
/etc/init.d/obuspa stop; sleep 2
obuspa -p -v 4 2>&1 | grep -iE 'connect|received|sending|oktopus'
#   期望依次出现：
#     Attempting to connect to host=39.97.250.156 (port=8080, unencrypted, path=/ws/agent)
#     HandleWscEvent_Connected: Connected to oktopusController
#     USP_CONNECT_RECORD sending ... to_id: "oktopusController"
#     Message received ... from_id: "oktopusController"
#     GET_RESP sending ... to_id: "oktopusController"
#   Ctrl-C 后恢复：/etc/init.d/obuspa restart
```

## 5. 控制器侧确认

- Web UI：打开 `http://39.97.250.156/`，设备列表应出现 EndpointID
  `os::00256D-HRGW00000001` 的在线设备，可对它下发 Get/Set/Operate。
- REST API `:8000/api/device` 需登录拿 JWT（返回 401 表示端点存在但需认证）。

---

## 6. 排障

| 现象 | 处理 |
|---|---|
| curl 握手返回 404 | 路径错——必须是 `/ws/agent`；且带 `?eid=` 才不返回 400 |
| 返回 400 `Device id not found` | 正常（证明路由存在），obuspa 会自动带 `?eid=` |
| TCP 一直 TIME_WAIT/重连 | 检查 EndpointID 是否 = `oktopusController`；`AssignedRole` 是否 full_access(Role.1) |
| `No enabled MTPs` 告警 | 补 `Device.LocalAgent.MTP.1`（见 §3） |
| `MTP.1.Status` 查询报 schema invalid | 本 obuspa 版本无该参数，用 `netstat` + `-v4` 日志判断连接，别依赖 Status |
| 想重新播种连接配置 | `rm -f /etc/obuspa/.boot /etc/obuspa/usp.db* /tmp/obuspa/fw_defaults && /etc/init.d/obuspa restart` |

## 7. 刷机即自动连（factory-reset 模板，已随 feed 打包）

§3 的手动 `dbset` 用于临时测试。本 feed 已把这套控制器配置固化成
**UCI factory-reset 模板**，打包进 `obuspa/files/etc/config/obuspa` 的
`config controller 'oktopus'` 段，刷机后**首次开机自动连接**，无需手动 dbset。

### 工作原理

obuspa 的 init 脚本（`/etc/init.d/obuspa` → `db_init()`）在**首次开机**
（不存在 `/etc/obuspa/.boot` 标记时）会：
1. `config_foreach configure_controller controller` 读取 UCI 的 controller 段；
2. 生成 obuspa 的 factory-reset 文件 `/tmp/obuspa/fw_defaults`；
3. obuspa 以 `-r /tmp/obuspa/fw_defaults` 启动，把配置播种进 `usp.db`。

其中 `assigned_role_name 'full_access'` 会被 `get_role_index()` 自动映射到
`Device.LocalAgent.ControllerTrust.Role.1`（本 feed 的全权限角色），
`Host/Port/Path` 映射到 `Controller.1.MTP.1.WebSocket.*`。agent EndpointID
仍由 `/etc/board-db/config/device` 的 OUI+序列号派生。

### 打包的默认值（`config controller 'oktopus'`）

```
config controller 'oktopus'
	option Enable '1'
	option Protocol 'WebSocket'
	option EndpointID 'oktopusController'      # 控制器自身 EID，勿改（除非换控制器）
	option assigned_role_name 'full_access'    # ws:// 必须 full_access
	option Host '39.97.250.156'                # ← 换控制器只改这里
	option Port '8080'
	option Path '/ws/agent'
	option EnableEncryption '0'                # ws://；wss:// 改 '1' 并配证书
```

### 使用方法

**A. 开箱即用（默认连 39.97.250.156）**
刷机 → 设置设备身份 `/etc/board-db/config/device`（OUI/序列号）→ 开机即自动连。
验证见 §4。

**B. 换一个控制器**
```sh
uci set obuspa.oktopus.Host='<新控制器IP>'
uci set obuspa.oktopus.Port='<端口>'
uci set obuspa.oktopus.EndpointID='<控制器EID>'   # 非 Oktopus 默认时才需改
uci commit obuspa
# 重新播种（清 boot 标记 + 旧库，强制从 UCI 重建）：
rm -f /etc/obuspa/.boot /etc/obuspa/usp.db* /tmp/obuspa/fw_defaults
/etc/init.d/obuspa restart
```
> `reload_service` 走的是 `stop; start update`，`update` 会删 `.boot` 标记强制
> 从 UCI 重新播种——即 `/etc/init.d/obuspa reload` 也能应用 UCI 改动。

**C. 不想开机自动连（改回手动测试）**
把该段 `option Enable '1'` 改成 `'0'`，或整段注释掉，再按 B 重新播种。

### 注意

- 打包的 `39.97.250.156` 是**测试控制器**。上线前按 B 改成正式控制器，
  并把 `/etc/board-db/config/device` 的 `ACME/HRGW/00256D` 占位身份改成真实值。
- 首次开机后会生成 `/etc/obuspa/.boot` 标记，之后重启**不会**再从 UCI 覆盖
  （保护运行期通过控制器下发的配置）。要强制重新播种必须删标记（见 B）。
