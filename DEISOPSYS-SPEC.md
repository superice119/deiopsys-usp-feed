# 去 iopsys 特性 — 改动规格书（Change Spec）

> 目标：把 `iopsys-feed` 里对 **iopsys 专属运行环境的假设**全部剥离，得到一个
> 跑在**通用 OpenWrt**、直连 **Oktopus over `ws://`** 的干净 bbfdm+obuspa 栈。
> **只改脚本/配置层，不碰架构本体**（bbfdm broker、dm-service、jq 注册机制、
> USP ControllerTrust 全部保留）。仍是标准 USP，Oktopus 照常管理。
>
> 判据（何为“iopsys 胶水”）：引用了 iopsys 独有的东西 ——
> `iopsys-environment.sh`、`iopsys-fwbank.sh`、`db`（board-db 二进制）、
> 默认密码 `"iopsys"`、vendor 前缀 `X_IOPSYS_XX_`、A/B 双镜像、
> 以及本场景用不到的 DHCP option 125 / mDNS 自动发现。

---

## 0. 架构图

### 0.1 改造后的运行时架构（目标态）

```
                    +--------------------------------------------+
                    |            Oktopus USP Controller          |
                    |        EndpointID: oktopusController       |
                    +--------------------------------------------+
                                      ^
                                      |  USP / WebSocket (ws://, 明文)
                                      |  MTP = WebSocket
                                      v
   OpenWrt 网关 +-----------------------------------------------------------+
   (通用, 单镜像)|                                                           |
                |   +-------------------------------------------------+     |
                |   |  obuspa  (USP Agent + USP Broker)               |     |
                |   |  |- 内置数据模型 libuspagentdm.so (LocalAgent)   |     |
                |   |  |- ControllerTrust 角色: full_access/Untrusted |     |
                |   |  +- WebSocket MTP  <-- libwebsockets-openssl     |     |
                |   +---------------+---------------------------------+     |
                |                   |  ubus (object: "bbfdm")               |
                |                   v                                       |
                |   +-------------------------------------------------+     |
                |   |  bbfdmd  (broker，本身不含 TR-181 树)           |     |
                |   |  只做路由：Device.* --+--> 各 micro-service      |     |
                |   +----------------------+--------------------------+     |
                |        +-----------------+---------------+-----------+    |
                |        v                 v               v           v    |
                |  dm-service -m core    sysmngr        timemngr    (未来)  |
                |  (thin core 切片)     DeviceInfo       Time       其它mgr |
                |        |                 |               |                |
                |        |          身份来源v         NTP v (自带 ntpd)     |
                |        |   /etc/board-db/config/device                    |
                |        |   (普通 UCI confdir, 非 iopsys db 二进制)         |
                |        +------------ 全部走 UCI / ubus -----------------  |
                +-----------------------------------------------------------+

   身份/配置的唯一可变面（换硬件只改这里）：
     - /etc/board-db/config/device   <- DeviceInfo 身份 + EndpointID 来源
     - /etc/config/obuspa            <- controller Host/Port/Path + EndpointID
```

### 0.2 剥离范围示意（哪些被切掉）

```
                iopsys-feed（现状）
                        |
        +---------------+----------------------------+
        |               |                            |
   [A]真胶水        [B]iopsys组网噪音           [C]USP命根子
   (改脚本剔除)     (直连Oktopus不需要,删除)    (长得像iopsys,必须留)
        |               |                            |
   +----+-----+    +----+----------+          +------+---------+
   |iopsys-env|    |DHCP opt125发现 |          |ctrust 角色生成  |
   |密码"iopsys"|   |opt124 send    |          |full_access.json |
   |X_IOPSYS_前缀|  |mDNS 广告       |          |untrusted.json   |
   |fwbank双镜像|   |local mosquitto |          |60-gen-ctrust    |
   |db二进制取身份| |(90-hotplug MQTT)|         |usp_utils.sh(角色)|
   +----------+    +---------------+          |board-db/device  |
                                              +----------------+
        切掉 A+B 后，栈变干净；C 原样保留，Oktopus 连接不受影响
```

---

## 1. 改动总表（按文件，可逐条执行）

图例：[A]=必须改(真胶水)  [B]=建议删(噪音,删了更干净)  [C]=保留(勿动)
每条给出：文件 -> 动作 -> 具体改法 -> 理由 -> 验证。

### [A] 必须剔除的 iopsys 胶水

| # | 文件 | 动作 | 具体改法 |
|---|---|---|---|
| A1 | `obuspa/files/etc/uci-defaults/94-obuspa_set_credential` | 改 | 见 2.1 |
| A2 | `obuspa/files/etc/obuspa/usp_utils.sh` | 改 | 见 2.2 |
| A3 | `obuspa/files/etc/init.d/obuspa`（第 686-687 行）| 改 | 见 2.3 |
| A4 | `sysmngr/Config.in` `SYSMNGR_FWBANK_UBUS_SUPPORT` | 确认 | 已 `default n`，确认保持 `=n`（勿在 menuconfig 打开）|
| A5 | `sysmngr/files/etc/sysmngr/fwbank` | 可删 | iopsys 双 bank 助手；单镜像不触发。删更干净 |
| A6 | `sysmngr/files/etc/board-db/config/device` | 改值(勿删) | 填真实身份，`ManufacturerOUI` 6 位 hex，见 2.6 |

### [B] iopsys 组网噪音（直连 Oktopus 用不到，删）

| # | 文件 | 动作 | 说明 |
|---|---|---|---|
| B1 | `obuspa/files/etc/uci-defaults/obuspa-set-dhcp-option` | 删 + 摘 Makefile 第 158 行 | DHCP opt124/opt125 注入；手填 controller 不需要 |
| B2 | `obuspa/files/etc/udhcpc.user.d/udhcpc_obuspa_opt125.user` | 删 + 摘 Makefile 第 163 行 | 400+ 行 opt125 自动发现控制器；本场景纯负担，内部用 `db` 取身份 |
| B3 | `obuspa/files/etc/uci-defaults/93-obuspa_mdns_adv` | 删 + 摘 Makefile 第 160 行 | mDNS 广告；Oktopus 不靠 mDNS，且用 `db` 取 OUI/serial |
| B4 | `obuspa/files/etc/uci-defaults/55-obuspa-local-mqtt-usp-connection` | 删 + 摘 Makefile 第 169 行 | 给本地 mosquitto 加 listener；直连不需要（已自带 mosquitto 缺失即退出守卫）|
| B5 | `obuspa/files/etc/hotplug.d/iface/90-obuspa` | 改或删 | 只对非本地 MQTT 链路 ForceReconnect；纯 WS 直连是空操作。极简则删 + 摘第 162 行 |
| B6 | `obuspa/files/etc/uci-defaults/92-obuspa_firewall` | 按需 | 若无需对外开 USP 端口可删；一般保留 |

### [C] 看着像 iopsys、其实是 USP 连接命根子（勿删）

| # | 文件 | 为什么必须留 |
|---|---|---|
| C1 | `obuspa/files/etc/users/roles/full_access.json` | `assigned_role_name='full_access'` 的授权本体（`Device.` 全量 `PERMIT_ALL`）。删则空壳，ws:// 发现挂住 |
| C2 | `obuspa/files/etc/users/roles/untrusted.json` | USP 强制兜底角色(instance 2)。缺失破坏 ControllerTrust 初始化 |
| C3 | `obuspa/files/etc/uci-defaults/60-generate-ctrust-defaults` | 首次开机把 roles/*.json 转 ctrust reset。USP 机制,非 iopsys 特性 |
| C4 | `obuspa/files/etc/obuspa/usp_utils.sh` 角色/权限函数 | C3 的实现。仅改 vendor 前缀默认(A2)，函数逻辑保留 |
| C5 | `obuspa/files/etc/users/roles/extender.json` | 可选。不用 extender 可删；留着无害(instance 3) |
| C6 | `obuspa/files/etc/config/obuspa` | controller 配置模板；只填值不删 |

---

## 2. 逐文件精确改法

### 2.1 94-obuspa_set_credential（A1）

问题：source `iopsys-environment.sh`；取不到身份时 fallback 默认密码 `"iopsys"`。

改法：整文件替换为下方（去掉 iopsys 分支，身份统一从 board-db UCI confdir 读；密码改你自己的或留空）。

```sh
#!/bin/sh
. /lib/functions.sh
config_load obuspa

# 身份统一来自 /etc/board-db/config/device（普通 UCI confdir）
oui="$(uci -q -c /etc/board-db/config get device.deviceinfo.ManufacturerOUI)"
serial="$(uci -q -c /etc/board-db/config get device.deviceinfo.SerialNumber)"
oui="$(echo "${oui}" | tr 'a-f' 'A-F')"
username="${oui}-${serial}"

config_get usp_user global username ""
if [ -z "${usp_user}" ] || [ "${usp_user}" != "${username}" ]; then
    uci -q set obuspa.global.username="${username}"
fi

# 默认密码：改成你自己的值，或留空走无密码（视 controller 要求）
default_password=""     # <- 原来是 "iopsys"，按需填
config_get usp_pass global password ""
if [ -n "${default_password}" ] && { [ -z "${usp_pass}" ] || [ "${usp_pass}" != "${default_password}" ]; }; then
    uci -q set obuspa.global.password="${default_password}"
fi
```

注：`db -q get device.deviceinfo.X` 与 `uci -c /etc/board-db/config get device.deviceinfo.X`
读同一份 confdir；前者是 iopsys `db` 二进制封装，后者通用 UCI。全部换成后者。

验证：`. /etc/uci-defaults/94-obuspa_set_credential; uci -q get obuspa.global.username`
应等于 `<OUI>-<serial>`，不再出现 iopsys。

### 2.2 usp_utils.sh（A2 / C4）

问题：vendor 前缀在 `VENDOR_PREFIX_FILE` 不存在时硬编码 `X_IOPSYS_XX_`。

改法：只改这一处默认值，其余角色/权限函数全部不动。

```sh
# 原：
    prefix="X_IOPSYS_XX_"
# 改为你的前缀（形如 X_<VENDOR>_ ），或指向 vendor_prefix 文件：
    prefix="X_ACME_"
```

obuspa Makefile 第 155 行 `echo "$(VENDOR_PREFIX)" > .../vendor_prefix` 会写入前缀文件；
把 Makefile 顶部 `VENDOR_PREFIX` 变量设成你的值，运行时不会走到硬编码兜底。两处都改最稳。

验证：`grep -R X_IOPSYS obuspa/files` 应无输出。

### 2.3 init.d/obuspa 第 686-687 行（A3）

问题：用 `db -q get device.deviceinfo.*` 拼 MQTT client-id 前缀（iopsys db 二进制）。

改法：

```sh
# 原：
    CLIENT_ID_PREFIX="$(db -q get device.deviceinfo.ManufacturerOUI)"
    CLIENT_ID_PREFIX="${CLIENT_ID_PREFIX}-$(db -q get device.deviceinfo.SerialNumber)"
# 改为通用 UCI：
    CLIENT_ID_PREFIX="$(uci -q -c /etc/board-db/config get device.deviceinfo.ManufacturerOUI)"
    CLIENT_ID_PREFIX="${CLIENT_ID_PREFIX}-$(uci -q -c /etc/board-db/config get device.deviceinfo.SerialNumber)"
```

该段仅走 MQTT 时相关；纯 WebSocket 不触发，但替换掉可消除对 db 的依赖，避免日志 `db: not found`。
全仓 `grep -rn '\bdb -q get' obuspa timemngr sysmngr` 逐一同样处理。

### 2.6 board-db/config/device（A6）

动作：保留文件，改值。这是 DeviceInfo 身份与 EndpointID 的唯一来源。

```
config deviceinfo 'deviceinfo'
	option Manufacturer   'ACME'
	option ManufacturerOUI '00256D'   # 6 位 hex，需与 EndpointID 的 OUI 段一致
	option ProductClass   'HeartRateGW'
	option SerialNumber   'HRGW00000001'
	option ModelName      'HRGW-1'
	option HardwareVersion 'v1.0'
	option SoftwareVersion 'OpenWrt-24.10'
```

### 2.7 /etc/config/obuspa controller 段（C6，填值）

取消注释并填真实值（三处最易错，见注释）：

```
config controller 'oktopus'
	option Enable '1'
	option Protocol 'WebSocket'
	option EndpointID 'oktopusController'   # <- 必须等于 controller 自己的 endpoint id
	option assigned_role_name 'full_access' # <- ws:// 无 TLS 证书时必须 full_access
	option Host '192.0.2.1'                 # <- Oktopus 地址
	option Port '8080'
	option Path '/ws/agent'
	option EnableEncryption '0'

config localagent 'agent'
	option EndpointID 'os::00256D-HRGW00000001'  # OUI 段与 board-db 一致
```

---

## 3. Makefile 同步改动（obuspa/Makefile）

删 B 类文件后，必须同步删掉对应 `$(INSTALL_DATA)` 行，否则 make 因源文件缺失报错。

| 删除的文件 | 摘掉的 Makefile 行（当前行号）|
|---|---|
| B1 obuspa-set-dhcp-option | 第 158 行 |
| B2 udhcpc_obuspa_opt125.user | 第 163 行（第 147 行 udhcpc.user.d 目录若无它用可留）|
| B3 93-obuspa_mdns_adv | 第 160 行 |
| B4 55-obuspa-local-mqtt-usp-connection | 第 169 行 |
| B5 90-obuspa（若删）| 第 162 行（第 148 行 hotplug 目录）|

勿动：第 152 行 users/roles/*.json、第 157 行 60-generate-ctrust-defaults、
第 153 行 usp_utils.sh、第 155 行 vendor_prefix、第 166 行 BBFDM_INSTALL_MS_DM
—— 这些是 C 类命根子与架构本体。

---

## 4. 执行顺序（建议）

1. 改 A 类（A1/A2/A3 脚本 + A6 身份值 + 确认 A4=n）。
2. 删 B 类文件，同步摘 §3 Makefile 行。
3. 核对 C 类未误删：`ls obuspa/files/etc/users/roles/`、`grep -n 60-generate obuspa/Makefile`。
4. 填 controller（§2.7）。
5. 重新构建；按 ipk 是否生成判定成功，不看 build 退出码（jq/IGNORE_ERRORS 陷阱仍在）。
6. 烧录 -> `/etc/init.d/{bbfdmd,sysmngr,timemngr,obuspa} restart` -> Oktopus 看 Online。

---

## 5. 验收清单（去胶水是否干净）

```sh
# 1) 无 iopsys 私有引用残留
grep -rn 'iopsys-environment\|iopsys-fwbank\|X_IOPSYS\|"iopsys"' obuspa sysmngr timemngr
#   期望：无输出

# 2) 无 iopsys db 二进制取身份残留
grep -rn '\bdb -q get' obuspa sysmngr timemngr
#   期望：无输出（全部换成 uci -c /etc/board-db/config get）

# 3) B 类噪音已移除且 Makefile 同步
ls obuspa/files/etc/uci-defaults/ | grep -E 'dhcp|mdns|local-mqtt'   # 期望无
grep -nE 'dhcp-option|opt125|mdns|local-mqtt' obuspa/Makefile        # 期望无

# 4) C 类命根子仍在
test -f obuspa/files/etc/users/roles/full_access.json && echo OK-full
test -f obuspa/files/etc/users/roles/untrusted.json && echo OK-untrusted
grep -q 60-generate-ctrust obuspa/Makefile && echo OK-ctrust

# 5) fwbank 关闭
grep -A1 SYSMNGR_FWBANK_UBUS_SUPPORT sysmngr/Config.in | grep -q 'default n' && echo OK-fwbank
```

上线判据（功能）：设备在 Oktopus Online -> 数据模型发现出 RootDataModelVersion
-> `ubus call bbfdm get '{"path":"Device.DeviceInfo.SerialNumber"}'` 非空
-> `Device.Time.Status` = Synchronized（若装 timemngr）。

---

## 6. 一句话小结

真正的 iopsys 胶水集中在 A 类几处脚本（iopsys-environment.sh、密码 iopsys、
X_IOPSYS_XX_、db 二进制、fwbank）—— 都在脚本层，改动成本很低；B 类是 iopsys
组网模型的噪音，删了让 feed 更干净；C 类 ctrust 角色长得像 iopsys，却是 USP 连接的
命根子，必须原样保留。所以“去 iopsys 特性”是一次脚本层清理，完全不碰架构本体，
与“只去平台胶水”的目标完全吻合。
