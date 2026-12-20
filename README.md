<p align="center">
  <img src="assets/banner.svg" alt="201miles-homecontrol banner" width="100%">
</p>

# ellmos-homecontrol

**English** | [Deutsch](README_de.md)

[![CI](https://github.com/open201miles/201miles-homecontrol/actions/workflows/ci.yml/badge.svg)](https://github.com/open201miles/201miles-homecontrol/actions/workflows/ci.yml)
![Python 3.10–3.13](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-3776ab)
![Tests 26 passed](https://img.shields.io/badge/pytest-26%20passed-2ea44f)
![Zero Dependencies](https://img.shields.io/badge/runtime%20deps-0%20(stdlib)-0ea5e9)
![Typing py.typed](https://img.shields.io/badge/typing-py.typed-3178c6)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
![Ecosystem open201miles](https://img.shields.io/badge/ecosystem-open201miles-0284c7)
[![LLM-Ready](https://img.shields.io/badge/LLM--ready-llms.txt%20%7C%20SKILL.md-6d28d9)](llms.txt)
![Verified 2026-12-20](https://img.shields.io/badge/verified-2026--12--20-16a34a)

Local-first, zero-dependency Python hub for smart-home device control, household appliance safety gating, and vendor-neutral router management within the [open201miles](https://github.com/open201miles) (`mile201`) ecosystem. It pairs an explicit device registry with a vendor-neutral `RouterAdapter` layer (`FritzBoxRouterAdapter`, `HuaweiHiLinkRouterAdapter`, `GenericGatewayAdapter`), tool-shaped hub methods (`hc_*`), and fail-closed Tier 1–3 authority and confirmation gates.

> **Status: early (v0.1.0).** `FritzBoxRouterAdapter` / `FritzBoxAdapter` (TR-064 SOAP with HTTP Digest auth, XML-escaping, and mandatory post-switch `GetInfo` readback) and `HuaweiHiLinkRouterAdapter` (read-only `/api/device/basic_information` & `/api/monitoring/status`) implement real local protocol handlers. `HomeAssistantAdapter`, `MatterBridgeAdapter`, and `MqttShellyAdapter` currently store connection settings only. By default, `HomeControlHub` uses an **in-memory sample registry** of four demo devices and marks every result `"demo": true` (custom device lists return `"demo": false`).

> **Note:** Previously hosted at `ellmos-ai/ellmos-homecontrol` (redirects here). The Python package and CLI remain `ellmos-homecontrol` / `ellmos_homecontrol` in `v0.1.0` for compatibility.

## Quick Navigation

- [Architecture Overview](#architecture-overview)
- [Router Discovery & Verified Readback](#router-discovery--verified-readback)
- [Adapter Maturity & Capability Matrix](#adapter-maturity--capability-matrix)
- [Installation](#installation)
- [CLI & Hub API Reference](#cli--hub-api-reference)
- [Credentials, Secret Scrubbing & Safety Gates](#credentials-secret-scrubbing--safety-gates)
- [LLM & Agent Integration](#llm--agent-integration)
- [Ecosystem Cross-Links](#ecosystem-cross-links)
- [Documentation & Community](#documentation--community)
- [License & Attribution](#license--attribution)

## Architecture Overview

<p align="center">
  <img src="assets/architecture-overview.svg" alt="Architecture and safety gate flow for 201miles-homecontrol" width="100%">
</p>

## Router Discovery & Verified Readback

`discover_router(gateway_ip="192.0.2.1")` avoids blind TR-064 SOAP calls when TCP port `:49000` is closed and falls back cleanly to read-only modes:

```mermaid
flowchart TD
    Start["discover_router(gateway_ip)"] --> Probe49000{"TCP :49000 open?"}
    Probe49000 -->|"yes"| Desc["GET /tr64desc.xml or /igddesc.xml"]
    Desc -->|"AVM / Fritz / dslforum-org"| FB["FritzBoxRouterAdapter (TR-064 + Digest)"]
    Desc -->|"no match"| HiLinkProbe["GET /api/device/basic_information or SesTokInfo"]
    Probe49000 -->|"no"| HiLinkProbe
    HiLinkProbe -->|"HTTP 200 + XML signature"| HL["HuaweiHiLinkRouterAdapter (read-only)"]
    HiLinkProbe -->|"no match"| ProbeWeb{"TCP :80 or :443 open?"}
    ProbeWeb -->|"yes / no"| Gen["GenericGatewayAdapter (read-only fallback)"]
```

Every router Wi-Fi switch runs through authority checks first and verifies actual device state via `GetInfo` readback:

```mermaid
sequenceDiagram
    participant Caller as User or AI Agent
    participant Hub as HomeControlHub
    participant Adapter as FritzBoxRouterAdapter
    participant Router as FritzBox TR-064 (:49000)

    Caller->>Hub: hc_router_set_wifi(enabled, confirmed, hard_gate_ack)
    Hub->>Hub: _require_permission() and Tier 2/3 gate check
    alt Gate rejected
        Hub-->>Caller: RouterAuthorityGateError (tier 2 or 3)
    else Authorized
        Hub->>Adapter: set_wifi(enabled, service_index)
        Adapter->>Router: SOAP SetEnable (NewEnable=0 or 1)
        loop Up to max_readback_attempts (default 3)
            Adapter->>Router: SOAP GetInfo
            Router-->>Adapter: NewEnable, NewStatus, NewSSID
        end
        alt Actual state matches requested
            Adapter-->>Hub: ok=true, verified=true
        else Readback mismatch
            Adapter-->>Hub: ok=false, verified=false (secret-scrubbed error)
        end
        Hub-->>Caller: Verified JSON receipt
    end
```

## Adapter Maturity & Capability Matrix

### Smart-Home & Router Adapters

| Adapter | Layer | Maturity (`v0.1.0`) | Protocol / Notes |
|---|---|---|---|
| `FritzBoxRouterAdapter` | Router | **Implemented** | TR-064 SOAP on `:49000`, HTTP Digest auth, XML-escaping, mandatory `GetInfo` readback |
| `FritzBoxAdapter` | Smart-Home / Utility | **Implemented** | Lightweight TR-064 SOAP caller (`tr064_call`, `xml_value`) |
| `HuaweiHiLinkRouterAdapter` | Router | **Read-only MVP** | `/api/device/basic_information` & `/api/monitoring/status`; writes rejected explicitly |
| `GenericGatewayAdapter` | Router | **Fallback** | TCP `:80`/`:443` reachability probe; all mutations raise `UnsupportedCapabilityError` |
| `HomeAssistantAdapter` | Smart-Home | Config stub | Stores `base_url` (default `http://homeassistant.local:8123`) |
| `MatterBridgeAdapter` | Smart-Home | Config stub | Stores `fabric_name` (default `ellmos-local-matter`) |
| `MqttShellyAdapter` | Smart-Home | Config stub | Stores `broker_host` / `broker_port` (default `127.0.0.1:1883`) |

### Router Capability Support (`CapabilityDescriptor`)

| Capability | Tier | `FritzBoxRouterAdapter` | `HuaweiHiLinkRouterAdapter` | `GenericGatewayAdapter` |
|---|---:|---|---|---|
| `router.discover` | 1 | `tr064` | `hilink_http` | `probe` |
| `router.status` | 1 | `tr064` (`DeviceInfo:1`) | `hilink_http` (basic/monitoring) | `probe` |
| `router.wan_info` | 1 | `tr064` (`WANIPConnection:1`) | `hilink_http` (cellular/WAN) | unsupported |
| `router.list_hosts` | 1 | `tr064` (`Hosts:1`) | unsupported (needs session) | unsupported |
| `router.wifi_status` | 1 | `tr064` (`WLANConfiguration:1..3`) | unsupported (needs session) | unsupported |
| `router.set_guest_wifi` | 2 | `tr064` (`SetEnable` + readback) | unsupported (MVP) | unsupported |
| `router.set_wifi` | 3 | `tr064` (`SetEnable` + readback) | unsupported (MVP) | unsupported |
| `router.wan_reconnect` | 2 | `tr064` (`ForceTermination`) | unsupported (MVP) | unsupported |
| `router.set_dhcp_reservation` | 2 | unsupported (`web_session`) | unsupported | unsupported |

## Installation

Requires **Python 3.10 or newer** with **zero runtime dependencies**.

```bash
git clone https://github.com/open201miles/201miles-homecontrol.git
cd 201miles-homecontrol
python -m pip install -e .
python -m pip install -e ".[dev]"   # pytest, ruff, tomli (on Python 3.10)
```

Verify locally:

```bash
python -m ruff check src tests
python -m pytest -ra -v
```

## CLI & Hub API Reference

| CLI Subcommand | `HomeControlHub` Method | Role / Gate | Purpose |
|---|---|---|---|
| `list [--adapter ...]` | `hc_list_devices(adapter=None)` | Permission | List devices (`fritzbox`, `homeassistant`, `matter`, `mqtt_shelly`) |
| `get <device_id>` | `hc_get_state(device_id)` | Permission | Read state of a single device |
| `set <id> '<json>' [--confirm]` | `hc_set_state(device_id, target_state, confirmed=False)` | High-load / safety | Patch device state; `--confirm` required for `>2000 W` non-plugs or safety-critical kinds |
| `scene <scene_id>` | `hc_scene_activate(scene_id)` | Permission | Activate built-in scene (`focus_work`, `evening_calm`) |
| `energy` | `hc_energy_status()` | Permission | Summed power consumption per adapter (`ellmos.homecontrol.energy.v1`) |
| `router-discover [--gateway IP]` | `hc_router_discover(gateway_ip="192.0.2.1")` | Tier 1 | Auto-detect gateway vendor and capability map |
| `router-status [--gateway IP]` | `hc_router_status(gateway_ip="192.0.2.1")` | Tier 1 | Read vendor-neutral health and identity summary |
| `router-hosts [--gateway IP]` | `hc_router_hosts(gateway_ip="192.0.2.1")` | Tier 1 | List LAN/WLAN hosts when supported |
| *(Python API)* | `hc_router_wifi_status(gateway_ip="192.0.2.1")` | Tier 1 | Inspect WLAN radios (`1..3`) |
| `router-set-guest-wifi on\|off` | `hc_router_set_guest_wifi(enabled, ...)` | Tier 2 | Switch guest Wi-Fi (`--confirm` or `--evidence-quote`) + readback |
| `router-set-wifi on\|off` | `hc_router_set_wifi(enabled, service_index=1, ...)` | Tier 2 / Tier 3 | Switch main Wi-Fi (`--confirm` + `--hard-gate-ack` when disabling) + readback |

### Quick Examples

All examples use the RFC 5737 documentation IP `192.0.2.1`.

```bash
ellmos-homecontrol list --adapter fritzbox
ellmos-homecontrol get ha.light.studio_main
ellmos-homecontrol set ha.light.studio_main '{"brightness_pct": 50}'
ellmos-homecontrol set shelly.appliance.washer '{"on": true}' --confirm
ellmos-homecontrol scene evening_calm
ellmos-homecontrol energy
ellmos-homecontrol router-discover --gateway 192.0.2.1
ellmos-homecontrol router-status --gateway 192.0.2.1
ellmos-homecontrol router-set-guest-wifi on --gateway 192.0.2.1 --confirm
ellmos-homecontrol router-set-wifi off --service-index 1 --gateway 192.0.2.1 --confirm --hard-gate-ack
```

```python
from ellmos_homecontrol import HomeControlHub, HomeDevice

hub = HomeControlHub(devices=[
    HomeDevice("plug.desk", "Desk plug", "fritzbox", "plug", {"on": True}, power_watts=40, max_rated_watts=2300),
])
print(hub.hc_energy_status()["total_power_watts"])   # 40.0, demo is False for custom devices
```

## Credentials, Secret Scrubbing & Safety Gates

### Credential Resolution Order (`resolve_router_credentials`)

1. **OS keyring** — service `"ellmos-homecontrol"`, key `"router.<adapter>.<router_id>"` (accepts JSON object, `user:secret`, or plain secret string).
2. **Explicit credentials directory** — `credentials_dir` parameter or `ELLMOS_HOMECONTROL_CREDENTIALS_DIR` environment variable, probing in order:
   - `router-<adapter>/<router_id>.json`
   - `router-<adapter>/credentials.json`
   - `router-<adapter>/<router_id>.txt` (`USERNAME`/`PASSWORD` key=value)
   - `router-<adapter>/credentials.txt`
3. **`none`** — no silent fallback to hardcoded credentials or unencrypted home-directory dumps.

All exceptions inheriting from `RouterError` pass through `redact_secrets()`, masking passwords, `Authorization`, `__RequestVerificationToken`, `Cookie`, `SesInfo`, and `TokInfo`.

### Safety Gates & Exceptions

| Exception | Trigger |
|---|---|
| `PermissionError` | `smarthome_permission=False` on any `hc_*` call |
| `HighLoadConfirmationRequiredError` | `hc_set_state` without `confirmed=True` on `requires_confirmation=True`, kinds `{oven, stove, lock, garage_door, heater_high_load}`, or `>2000 W` non-`plug` devices |
| `RouterAuthorityGateError(tier=2)` | `hc_router_set_guest_wifi` or enabling main Wi-Fi without `confirmed=True` or non-empty `evidence_quote` |
| `RouterAuthorityGateError(tier=3)` | Disabling main Wi-Fi (`hc_router_set_wifi(False, ...)`) without both `confirmed=True` and `hard_gate_ack=True` |
| `RouterReadbackVerificationError` | Post-switch `GetInfo` disagrees with requested state when `raise_on_unverified=True` |
| `UnsupportedCapabilityError` | Requested action is unsupported on the active adapter (e.g. `set_dhcp_reservation`, HiLink writes) |

## LLM & Agent Integration

This repository ships machine-readable entry points for AI coding agents and orchestrators:

- [`llms.txt`](llms.txt) — full API/CLI contract, adapter maturity, and safety boundaries
- [`llm.txt`](llm.txt) — compact single-paragraph summary
- [`SKILL.md`](SKILL.md) — ready-to-load agent skill card with verification contract and authority tier table
- [`ellmos-module.v2.json`](ellmos-module.v2.json) — module manifest defining `network-observer` (Tier 1) and `router-operator` (Tier 2/3) roles

## Ecosystem Cross-Links

Part of the [open201miles](https://github.com/open201miles) (`mile201`) local-first ecosystem:

- [`open201miles/201miles-adaptive-installer`](https://github.com/open201miles/201miles-adaptive-installer) — module map and adaptive installer
- [`open201miles/201miles-tray`](https://github.com/open201miles/201miles-tray) — desktop system-tray control client
- [`open201miles/201miles-scheduler`](https://github.com/open201miles/201miles-scheduler) — local automation scheduling
- [`open201miles/agents-heart`](https://github.com/open201miles/agents-heart) — role contracts and worker lifecycle authorization
- [`open201miles/condition-gates`](https://github.com/open201miles/condition-gates) — composable fail-closed gate primitives
- [`open201miles/hook-master`](https://github.com/open201miles/hook-master) — reusable workflow and safety hooks
- [`open201miles/source-resolver`](https://github.com/open201miles/source-resolver) — canonical source and policy resolution
- [`open201miles/201miles-tests`](https://github.com/open201miles/201miles-tests) — shared ecosystem integration test suite
- [`ellmos-ai/bach`](https://github.com/ellmos-ai/bach) — historical origin of the FritzBox TR-064 smart-home handler
- [`open-bricks`](https://github.com/open-bricks/.github) — umbrella ecosystem overview

## Documentation & Community

- [Changelog](CHANGELOG.md)
- [Contributing Guide](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

## License & Attribution

[MIT](LICENSE), as declared in `pyproject.toml`.

*Idee & Abnahme: Geiger · Textassistenz: LLM-gestützt · Bild: KI-generiert*
