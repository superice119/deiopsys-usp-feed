# deiopsys-feed — de-iopsys'd bbfdm/obuspa USP feed for OpenWrt

A self-contained OpenWrt feed connecting an OpenWrt gateway to an
[Oktopus](https://github.com/OktopUSP/oktopus) USP (TR-369) Controller over
WebSocket — **derived from `iopsys-feed` with the iopsys-specific platform glue
stripped out**, so it runs on generic OpenWrt without assuming iopsys firmware.

```
Oktopus  --USP/WebSocket (ws://)-->  obuspa (USP Agent + WS MTP)
                                        |
                                        |  ubus (object "bbfdm")
                                        v
                                     bbfdmd (broker — routes Device.* )
                                        |
        +------------------+------------+-----------+--------------+
        v                  v                        v              v
  dm-service -m core    obuspa agent DM        sysmngr        timemngr
  (thin "core" slice)  (LocalAgent, via         (DeviceInfo)     (Time)
                        BBFDM_INSTALL_MS_DM)
```

> This is the **"only remove platform glue"** variant: architecture is
> untouched (bbfdm broker, dm-service, jq registration, USP ControllerTrust,
> obuspa's 19 upstream/iopsys patches all preserved). It is still standard USP —
> Oktopus manages it exactly as before.

## What was removed / changed vs. `iopsys-feed`

Full rationale, file-by-file, is in [`DEISOPSYS-SPEC.md`](DEISOPSYS-SPEC.md).
Summary:

### [A] iopsys glue removed (script-layer only)
| File | Change |
|---|---|
| `obuspa/files/etc/uci-defaults/94-obuspa_set_credential` | dropped `iopsys-environment.sh` branch + default password `"iopsys"`; identity now from the generic UCI confdir `/etc/board-db/config`; password empty by default |
| `bbfdm/Config_bbfdmd.in` | feed-wide vendor prefix `CONFIG_BBF_VENDOR_PREFIX` default `X_IOWRT_EU_` (iopsys) → `X_HRGW_`. This is the single source of truth consumed by bbfdm core DM, obuspa's `vendor_prefix`, and DM registration. |
| `obuspa/files/etc/obuspa/usp_utils.sh` | script-level hardcoded fallback `X_IOPSYS_XX_` → `X_HRGW_` (matches the feed-wide default above) |
| `obuspa/files/etc/init.d/obuspa` | `db -q get device.deviceinfo.*` (iopsys board-db binary) → `uci -c /etc/board-db/config get` |
| `obuspa/Config.in` | **unchanged** — the vendor extension toggles stay `default y`. They are source-coupled: obuspa's `vendor_datamodel_ext.c` declares the operate-command arg arrays unconditionally, so building with them off trips `-Werror=unused-variable`. Disabling them cleanly would require patching obuspa C source (out of scope for a glue-only strip). The `X_IOPSYS_EU_*` names here are upstream obuspa symbols, not feed glue. |
| `obuspa/Makefile` | `VENDOR_PREFIX` falls back to `X_HRGW_` when unset |
| `sysmngr/files/etc/sysmngr/fwbank` | deleted (iopsys A/B dual-image helper); `SYSMNGR_FWBANK_UBUS_SUPPORT` stays `default n` |
| `sysmngr/files/etc/board-db/config/device` | neutral identity template (no iopsys branding) |

### [B] iopsys networking noise deleted (not needed for direct Oktopus/ws://)
- `obuspa-set-dhcp-option` — DHCP opt124/opt125 injection
- `udhcpc_obuspa_opt125.user` — 400+ line DHCP opt125 controller auto-discovery
- `93-obuspa_mdns_adv` — mDNS agent advertisement
- `55-obuspa-local-mqtt-usp-connection` — local mosquitto listener

(Their `$(INSTALL_*)` lines were removed from `obuspa/Makefile` in lockstep.)

### [C] Kept intact (looks iopsys, is actually USP core)
- `users/roles/{full_access,untrusted,extender}.json` + `60-generate-ctrust-defaults`
  + `61-override-ct-roles` + the role/permission functions in `usp_utils.sh` —
  this is USP **ControllerTrust**, the authorization behind
  `assigned_role_name='full_access'`. Deleting it makes ws:// discovery hang.
- `BBFDM_INSTALL_MS_DM` (registers obuspa's agent DM into bbfdm) — architecture.

## Packages

Same upstream sources/pins as `iopsys-feed` (nothing re-versioned):

| dir | provides |
|---|---|
| `bbfdm/` | `libbbfdm-api`, `libbbfdm-ubus`, `bbfdmd`, `dm-service`, `bbf_configmngr` |
| `obuspa/` | `obuspa` (USP Agent, WebSocket MTP) |
| `libeasy/` | `libeasy` (required by `dm-service`) |
| `sysmngr/` | `sysmngr` → `Device.DeviceInfo` |
| `timemngr/` | `timemngr` → `Device.Time` (ntpd-backed) |
| `jqhost/` | build-host `jq` (BUILDONLY) — see the host-jq trap below |

> Layout stays flat: `obuspa/`, `sysmngr/`, `timemngr/` Makefiles all
> `include ../bbfdm/bbfdm.mk`, so they must be siblings of `bbfdm/`.

## The host-`jq` build trap (unchanged, still applies)

`bbfdm/tools/bbfdm.sh` shells out to `jq` at package-install time to register
the micro-service JSON. The OpenWrt SDK container lacks `jq`, so those install
steps get **silently dropped under `IGNORE_ERRORS`** — a green build missing the
key ipks. `jqhost/` puts a static `jq` on `STAGING_DIR_HOST/bin`.
**Verify success by ipk presence, not build exit code.**

## Device-side onboarding (quickstart)

```sh
# 1. install
opkg install libeasy_* bbf_configmngr_* libbbfdm-api1.0_* libbbfdm-ubus_* \
             bbfdmd_* dm-service_* sysmngr_* timemngr_* obuspa_*

# 2. set device identity (OUI = 6 hex digits, matches EndpointID OUI segment)
vi /etc/board-db/config/device

# 3. point obuspa at the controller (uncomment + edit the example block):
#    EndpointID = the controller's own id (e.g. oktopusController)
#    assigned_role_name = full_access   (required for ws:// without a TLS cert)
vi /etc/config/obuspa

# 4. (re)start; obuspa last so it reads a populated DeviceInfo
/etc/init.d/bbfdmd restart;  /etc/init.d/bbfdm.services restart
/etc/init.d/sysmngr restart; /etc/init.d/timemngr restart
/etc/init.d/obuspa  restart

# verify
ubus call bbfdm get '{"path":"Device.DeviceInfo.SerialNumber"}'   # non-empty
ubus call bbfdm get '{"path":"Device.Time.Status"}'               # Synchronized
```

If a stale `usp.db` blocks re-seeding the controller:
`rm -f /etc/obuspa/.boot /etc/obuspa/usp.db* /tmp/obuspa/fw_defaults && /etc/init.d/obuspa restart`

## Build

Add the feed to an OpenWrt SDK/buildroot:

```sh
echo "src-link deiopsys_usp $(pwd)" >> feeds.conf.default
./scripts/feeds update deiopsys_usp
./scripts/feeds install -p deiopsys_usp -a       # also pulls jqhost/host
make package/obuspa/compile V=s
```

## Provenance

Derived from `iopsys-feed` (which vendors iopsys Makefiles verbatim from
`dev.iopsys.eu/feed/iopsys`). This variant changes **only the script/config
layer** per `DEISOPSYS-SPEC.md`; upstream source pins and obuspa patch set are
unchanged.
