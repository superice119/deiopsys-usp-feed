# deiopsys-feed 调试速查（on-device）

在装了本 feed 的 OpenWrt 设备上排障用。所有命令基于实际注册的
ubus 对象（`bbfdm` / `bbfdm.core` / `bbfdm.sysmngr` / `bbfdm.timemngr`）
与 obuspa 数据库（`/etc/obuspa/usp.db`）。

> 规则速记：`Device.*` 数据模型走 `ubus call bbfdm`；
> `Device.LocalAgent.*`（USP agent 自身）走 `obuspa -c`。查错对象会返回
> fault 9005 "Invalid parameter name"。

---

## 1. 服务 / 进程状态

```sh
# 五个核心进程是否在跑
ps w | grep -E 'bbfdmd|dm_core|sysmngr|timemngr|obuspa' | grep -v grep

# init 状态 / 开机自启
for s in bbfdmd sysmngr timemngr obuspa; do
	/etc/init.d/$s enabled && echo "$s: ENABLED" || echo "$s: disabled"
done

# 重启（排查启动问题；obuspa 最后启动，确保 DeviceInfo 已就绪）
/etc/init.d/bbfdmd restart
/etc/init.d/sysmngr restart
/etc/init.d/timemngr restart
/etc/init.d/obuspa  restart
```

## 2. 数据模型查询（bbfdm / ubus）

```sh
# 注册的 bbfdm 对象
ubus list | grep bbfdm

# 单参数
ubus call bbfdm get '{"path":"Device.DeviceInfo.SoftwareVersion"}'

# 子树（maxdepth 控制深度，避免刷屏）
ubus call bbfdm get '{"path":"Device.DeviceInfo.","maxdepth":2}'

# 设备身份（确认厂商/序列号）
ubus call bbfdm get '{"path":"Device.DeviceInfo.","maxdepth":1}'

# 对象支持的方法/参数
ubus -v list bbfdm
```

## 3. obuspa 自身数据模型（USP agent）

```sh
# 端点 ID（由 OUI+序列号派生，例：os::00256D-HRGW00000001）
obuspa -c get Device.LocalAgent.EndpointID

# 已配置的控制器 / MTP（接控制器后这里才有内容）
obuspa -c get 'Device.LocalAgent.Controller.*.'
obuspa -c get 'Device.LocalAgent.MTP.*.'

# 导出整个 obuspa 数据库
obuspa -c show database

# vendor 前缀（本 feed 应为 X_HRGW_）
cat /etc/obuspa/vendor_prefix
```

## 4. 日志（首要排障入口）

```sh
# 筛 USP/bbfdm 相关
logread | grep -iE 'obuspa|bbfdm|usp|dm-service' | tail -40

# 实时跟踪（接控制器时开一个窗口盯）
logread -f | grep -iE 'obuspa|usp|mtp|controller'

# obuspa 前台 + 详细日志（连接失败最有效；-v 0..4，4 最详细）
/etc/init.d/obuspa stop
obuspa -p -v 4 -r /etc/obuspa/factory_reset-1.txt
#   排查完恢复： /etc/init.d/obuspa start
```

## 5. 连接控制器后的调试

```sh
# 到控制器的 TCP 连接（把端口换成实际 ws MTP 端口）
netstat -tn | grep -E ':8080|:9001|:443'

# 控制器 / MTP 连接状态
obuspa -c get 'Device.LocalAgent.Controller.1.MTP.1.Status'
obuspa -c get 'Device.LocalAgent.Controller.1.MTP.1.WebSocket.'
```

## 6. 一行健康检查

```sh
echo "== proc =="; ps w|grep -E 'bbfdmd|dm_core|sysmngr|timemngr|obuspa'|grep -v grep|awk '{print $NF}'; \
echo "== ubus =="; ubus list|grep bbfdm; \
echo "== prefix =="; cat /etc/obuspa/vendor_prefix; \
echo "== endpoint =="; obuspa -c get Device.LocalAgent.EndpointID 2>/dev/null; \
echo "== dm =="; ubus call bbfdm get '{"path":"Device.DeviceInfo.SerialNumber"}'
```

## 7. 常见故障

| 现象 | 原因 / 处理 |
|---|---|
| `ubus call bbfdm get` 返回 fault 9005 | 路径查错对象。`Device.LocalAgent.*` 用 `obuspa -c get`，其余 `Device.*` 用 `ubus call bbfdm` |
| obuspa 起不来 | 先 `logread \| grep obuspa`；再用第 4 节前台 `-v 4` 跑，错误直接打屏 |
| 数据模型查不到值 | 确认 `bbfdmd` 与 `dm-service`(dm_core) 都在跑——bbfdm 靠它们提供后端 |
| 连不上控制器 | 检查 controller `EndpointID` 是否等于控制器自身 id；`ws://` 无 TLS 时 `assigned_role_name` 必须 `full_access`，否则数据模型发现挂起 |
| 想重新播种控制器配置 | `rm -f /etc/obuspa/.boot /etc/obuspa/usp.db* /tmp/obuspa/fw_defaults && /etc/init.d/obuspa restart` |

## 8. 设备身份 / 控制器配置位置

- 身份（DeviceInfo，EndpointID 来源）：`/etc/board-db/config/device`（UCI confdir）
- obuspa 主配置：`/etc/config/obuspa`
- obuspa 持久化数据库：`/etc/obuspa/usp.db`
- ControllerTrust 角色定义：`/etc/users/roles/*.json`
