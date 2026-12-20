---
name: homecontrol
description: Control local smart-home registries and vendor-neutral routers (FritzBox TR-064 with readback, Huawei HiLink read-only) through ellmos-homecontrol with Tier 1-3 authority and high-load confirmation gates.
version: 0.1.0
repository: https://github.com/open201miles/201miles-homecontrol
last_checked: 2026-12-20
---

# HomeControl Skill (`ellmos-homecontrol`)

## Quick Install & Verification

```bash
python -m pip install -e ".[dev]"
python -m pytest -ra -v
ellmos-homecontrol list
ellmos-homecontrol energy
```

Verify that outputs are valid JSON and that built-in sample devices report `"demo": true`.

## Roles & Authority Gates

| Role | Tier | Operations | Gate Requirement |
|---|---|---|---|
| `network-observer` | 1 | `router-discover`, `router-status`, `router-hosts`, `hc_router_wifi_status` | `smarthome_permission=True` |
| `router-operator` | 2 | `router-set-guest-wifi`, `router-set-wifi on` | `--confirm` or non-empty `--evidence-quote` |
| `router-operator` | 3 | `router-set-wifi off` (main Wi-Fi lockout risk) | Both `--confirm` and `--hard-gate-ack` |
| Smart-home write | - | `set` on `>2000 W` non-plug, `requires_confirmation`, or `oven`/`stove`/`lock`/`garage_door`/`heater_high_load` | `--confirm` (`confirmed=True`) |

## Verification & Output Contract

- Read-only commands print JSON to `stdout` and return exit code `0`.
- Router write commands (`router-set-guest-wifi`, `router-set-wifi`) perform mandatory post-switch `GetInfo` readback and return exit code `0` only when `"verified": true`.
- Gate rejections and router errors write `{"ok": false, "error": "..."}` (secret-scrubbed) to `stderr` with exit code `1`.

## Boundaries & Limitations

- Always check `capabilities()` before attempting router writes; handle `UnsupportedCapabilityError` explicitly rather than assuming success.
- `HomeAssistantAdapter`, `MatterBridgeAdapter`, and `MqttShellyAdapter` store connection configuration only in `v0.1.0`.
- `HuaweiHiLinkRouterAdapter` is read-only in MVP; `router.set_dhcp_reservation` is unsupported on all adapters.
- Never log, echo, or commit router passwords, `SesInfo`/`TokInfo`, or real local LAN IPs; resolve secrets via OS `keyring` or `ELLMOS_HOMECONTROL_CREDENTIALS_DIR`.
