<p align="center">
  <img src="assets/banner.svg" alt="201miles-homecontrol banner" width="100%">
</p>

# ellmos-homecontrol

[English](README.md) | **Deutsch**

[![CI](https://github.com/open201miles/201miles-homecontrol/actions/workflows/ci.yml/badge.svg)](https://github.com/open201miles/201miles-homecontrol/actions/workflows/ci.yml)
![Python 3.10–3.13](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12%20%7C%203.13-3776ab)
![Tests 26 passed](https://img.shields.io/badge/pytest-26%20passed-2ea44f)
![Zero Dependencies](https://img.shields.io/badge/runtime%20deps-0%20(stdlib)-0ea5e9)
![Typing py.typed](https://img.shields.io/badge/typing-py.typed-3178c6)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
![Ecosystem open201miles](https://img.shields.io/badge/ecosystem-open201miles-0284c7)
[![LLM-Ready](https://img.shields.io/badge/LLM--ready-llms.txt%20%7C%20SKILL.md-6d28d9)](llms.txt)
![Geprüft 2026-12-20](https://img.shields.io/badge/gepr%C3%BCft-2026--12--20-16a34a)

Lokale, abhängigkeitsfreie Python-Steuerzentrale für Smart Home, Haushaltsgeräte-Sicherheitsprüfung und herstellerneutrale Router-Verwaltung im [open201miles](https://github.com/open201miles)-Ökosystem (`mile201`). Sie verbindet eine explizite Geräteregistry mit einer herstellerneutralen `RouterAdapter`-Schicht (`FritzBoxRouterAdapter`, `HuaweiHiLinkRouterAdapter`, `GenericGatewayAdapter`), einer werkzeugförmigen Hub-API (`hc_*`) sowie fail-closed Autoritäts- und Bestätigungs-Gates (Tier 1–3).

> **Status: early (v0.1.0).** `FritzBoxRouterAdapter` / `FritzBoxAdapter` (TR-064 SOAP mit HTTP-Digest-Auth, XML-Escaping und Pflicht-Readback per `GetInfo`) sowie `HuaweiHiLinkRouterAdapter` (lesend über `/api/device/basic_information` & `/api/monitoring/status`) enthalten echten lokalen Protokollcode. `HomeAssistantAdapter`, `MatterBridgeAdapter` und `MqttShellyAdapter` speichern derzeit nur Verbindungseinstellungen. Standardmäßig arbeitet `HomeControlHub` auf einer **Beispielregistry im Arbeitsspeicher** (vier Demo-Geräte) und markiert jedes Ergebnis mit `"demo": true` (eigene Gerätelisten liefern `"demo": false`).

> **Hinweis:** Früher unter `ellmos-ai/ellmos-homecontrol` erreichbar (leitet hierher weiter). Paket- und CLI-Name lauten in `v0.1.0` aus Kompatibilitätsgründen weiterhin `ellmos-homecontrol` / `ellmos_homecontrol`.

## Schnellnavigation

- [Architekturüberblick](#architekturüberblick)
- [Router-Erkennung & verifizierter Readback](#router-erkennung--verifizierter-readback)
- [Adapter-Reifegrad & Fähigkeitsmatrix](#adapter-reifegrad--fähigkeitsmatrix)
- [Installation](#installation)
- [CLI- & Hub-API-Referenz](#cli---hub-api-referenz)
- [Zugangsdaten, Token-Maskierung & Sicherheits-Gates](#zugangsdaten-token-maskierung--sicherheits-gates)
- [LLM- & Agenten-Integration](#llm---agenten-integration)
- [Ökosystem-Querverweise](#ökosystem-querverweise)
- [Dokumentation & Community](#dokumentation--community)
- [Lizenz & Herkunftshinweis](#lizenz--herkunftshinweis)

## Architekturüberblick

<p align="center">
  <img src="assets/architecture-overview.svg" alt="Architektur und Sicherheits-Gates von 201miles-homecontrol" width="100%">
</p>

## Router-Erkennung & verifizierter Readback

`discover_router(gateway_ip="192.0.2.1")` vermeidet blinde TR-064-SOAP-Aufrufe bei geschlossenem Port `:49000` und fällt sicher auf Nur-Lese-Adapter zurück:

```mermaid
flowchart TD
    Start["discover_router(gateway_ip)"] --> Probe49000{"TCP :49000 offen?"}
    Probe49000 -->|"ja"| Desc["GET /tr64desc.xml oder /igddesc.xml"]
    Desc -->|"AVM / Fritz / dslforum-org"| FB["FritzBoxRouterAdapter (TR-064 + Digest)"]
    Desc -->|"kein Treffer"| HiLinkProbe["GET /api/device/basic_information oder SesTokInfo"]
    Probe49000 -->|"nein"| HiLinkProbe
    HiLinkProbe -->|"HTTP 200 + XML-Signatur"| HL["HuaweiHiLinkRouterAdapter (nur lesend)"]
    HiLinkProbe -->|"kein Treffer"| ProbeWeb{"TCP :80 oder :443 offen?"}
    ProbeWeb -->|"ja / nein"| Gen["GenericGatewayAdapter (Fallback, nur lesend)"]
```

Jede WLAN-Schaltung durchläuft zuerst die Autoritäts-Gates und prüft den Zielzustand danach verpflichtend per `GetInfo`-Readback:

```mermaid
sequenceDiagram
    participant Caller as Nutzer oder KI-Agent
    participant Hub as HomeControlHub
    participant Adapter as FritzBoxRouterAdapter
    participant Router as FritzBox TR-064 (:49000)

    Caller->>Hub: hc_router_set_wifi(enabled, confirmed, hard_gate_ack)
    Hub->>Hub: _require_permission() und Tier-2/3-Gate-Prüfung
    alt Gate abgelehnt
        Hub-->>Caller: RouterAuthorityGateError (tier 2 oder 3)
    else Autorisiert
        Hub->>Adapter: set_wifi(enabled, service_index)
        Adapter->>Router: SOAP SetEnable (NewEnable=0 oder 1)
        loop Bis zu max_readback_attempts (Standard 3)
            Adapter->>Router: SOAP GetInfo
            Router-->>Adapter: NewEnable, NewStatus, NewSSID
        end
        alt Ist-Zustand entspricht Soll-Zustand
            Adapter-->>Hub: ok=true, verified=true
        else Readback-Abweichung
            Adapter-->>Hub: ok=false, verified=false (bereinigte Fehlermeldung)
        end
        Hub-->>Caller: Verifizierte JSON-Quittung
    end
```

## Adapter-Reifegrad & Fähigkeitsmatrix

### Smart-Home- & Router-Adapter

| Adapter | Schicht | Reifegrad (`v0.1.0`) | Protokoll / Hinweise |
|---|---|---|---|
| `FritzBoxRouterAdapter` | Router | **Implementiert** | TR-064 SOAP auf `:49000`, HTTP-Digest-Auth, XML-Escaping, Pflicht-Readback (`GetInfo`) |
| `FritzBoxAdapter` | Smart Home / Helfer | **Implementiert** | Schlanker TR-064-SOAP-Aufrufer (`tr064_call`, `xml_value`) |
| `HuaweiHiLinkRouterAdapter` | Router | **Nur-Lese-MVP** | `/api/device/basic_information` & `/api/monitoring/status`; Schreibzugriffe explizit abgelehnt |
| `GenericGatewayAdapter` | Router | **Fallback** | TCP-Erreichbarkeitstest `:80`/`:443`; Mutationen lösen `UnsupportedCapabilityError` aus |
| `HomeAssistantAdapter` | Smart Home | Konfig-Stub | Speichert `base_url` (Standard `http://homeassistant.local:8123`) |
| `MatterBridgeAdapter` | Smart Home | Konfig-Stub | Speichert `fabric_name` (Standard `ellmos-local-matter`) |
| `MqttShellyAdapter` | Smart Home | Konfig-Stub | Speichert `broker_host` / `broker_port` (Standard `127.0.0.1:1883`) |

### Router-Fähigkeiten (`CapabilityDescriptor`)

| Fähigkeit | Tier | `FritzBoxRouterAdapter` | `HuaweiHiLinkRouterAdapter` | `GenericGatewayAdapter` |
|---|---:|---|---|---|
| `router.discover` | 1 | `tr064` | `hilink_http` | `probe` |
| `router.status` | 1 | `tr064` (`DeviceInfo:1`) | `hilink_http` (basic/monitoring) | `probe` |
| `router.wan_info` | 1 | `tr064` (`WANIPConnection:1`) | `hilink_http` (Mobilfunk/WAN) | nicht unterstützt |
| `router.list_hosts` | 1 | `tr064` (`Hosts:1`) | nicht unterstützt (Session nötig) | nicht unterstützt |
| `router.wifi_status` | 1 | `tr064` (`WLANConfiguration:1..3`) | nicht unterstützt (Session nötig) | nicht unterstützt |
| `router.set_guest_wifi` | 2 | `tr064` (`SetEnable` + Readback) | nicht unterstützt (MVP) | nicht unterstützt |
| `router.set_wifi` | 3 | `tr064` (`SetEnable` + Readback) | nicht unterstützt (MVP) | nicht unterstützt |
| `router.wan_reconnect` | 2 | `tr064` (`ForceTermination`) | nicht unterstützt (MVP) | nicht unterstützt |
| `router.set_dhcp_reservation` | 2 | nicht unterstützt (`web_session`) | nicht unterstützt | nicht unterstützt |

## Installation

Benötigt **Python 3.10 oder neuer** und **keine Laufzeitabhängigkeiten**.

```bash
git clone https://github.com/open201miles/201miles-homecontrol.git
cd 201miles-homecontrol
python -m pip install -e .
python -m pip install -e ".[dev]"   # pytest, ruff, tomli (unter Python 3.10)
```

Lokal prüfen:

```bash
python -m ruff check src tests
python -m pytest -ra -v
```

## CLI- & Hub-API-Referenz

| CLI-Unterbefehl | `HomeControlHub`-Methode | Rolle / Gate | Zweck |
|---|---|---|---|
| `list [--adapter ...]` | `hc_list_devices(adapter=None)` | Berechtigung | Geräte auflisten (`fritzbox`, `homeassistant`, `matter`, `mqtt_shelly`) |
| `get <device_id>` | `hc_get_state(device_id)` | Berechtigung | Einzelzustand abfragen |
| `set <id> '<json>' [--confirm]` | `hc_set_state(device_id, target_state, confirmed=False)` | Hochlast / Sicherheit | Zustand ändern; `--confirm` nötig für `>2000 W` (Nicht-`plug`) oder Sicherheitsgeräte |
| `scene <scene_id>` | `hc_scene_activate(scene_id)` | Berechtigung | Eingebaute Szene aktivieren (`focus_work`, `evening_calm`) |
| `energy` | `hc_energy_status()` | Berechtigung | Summierte Leistung je Adapter (`ellmos.homecontrol.energy.v1`) |
| `router-discover [--gateway IP]` | `hc_router_discover(gateway_ip="192.0.2.1")` | Tier 1 | Gateway-Hersteller und Fähigkeiten automatisch erkennen |
| `router-status [--gateway IP]` | `hc_router_status(gateway_ip="192.0.2.1")` | Tier 1 | Herstellerneutralen Status lesen |
| `router-hosts [--gateway IP]` | `hc_router_hosts(gateway_ip="192.0.2.1")` | Tier 1 | LAN-/WLAN-Hosts auflisten (sofern unterstützt) |
| *(Python-API)* | `hc_router_wifi_status(gateway_ip="192.0.2.1")` | Tier 1 | WLAN-Funkmodule (`1..3`) abfragen |
| `router-set-guest-wifi on\|off` | `hc_router_set_guest_wifi(enabled, ...)` | Tier 2 | Gast-WLAN schalten (`--confirm` oder `--evidence-quote`) + Readback |
| `router-set-wifi on\|off` | `hc_router_set_wifi(enabled, service_index=1, ...)` | Tier 2 / Tier 3 | Haupt-WLAN schalten (`--confirm` + `--hard-gate-ack` beim Abschalten) + Readback |

### Schnellbeispiele

Alle Beispiele nutzen die RFC-5737-Dokumentations-IP `192.0.2.1`.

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
    HomeDevice("plug.desk", "Schreibtisch-Steckdose", "fritzbox", "plug", {"on": True}, power_watts=40, max_rated_watts=2300),
])
print(hub.hc_energy_status()["total_power_watts"])   # 40.0, demo ist bei eigenen Geräten False
```

## Zugangsdaten, Token-Maskierung & Sicherheits-Gates

### Auflösungsreihenfolge (`resolve_router_credentials`)

1. **OS-Keyring** — Dienst `"ellmos-homecontrol"`, Schlüssel `"router.<adapter>.<router_id>"` (akzeptiert JSON-Objekt, `user:secret` oder reines Passwort).
2. **Explizites Zugangsdaten-Verzeichnis** — Parameter `credentials_dir` oder Umgebungsvariable `ELLMOS_HOMECONTROL_CREDENTIALS_DIR` in dieser Reihenfolge:
   - `router-<adapter>/<router_id>.json`
   - `router-<adapter>/credentials.json`
   - `router-<adapter>/<router_id>.txt` (`USERNAME`/`PASSWORD` Schlüssel=Wert)
   - `router-<adapter>/credentials.txt`
3. **`none`** — kein stilles Ausweichen auf fest codierte Passwörter oder unverschlüsselte Home-Dateien.

Alle Fehler ab `RouterError` laufen durch `redact_secrets()` und maskieren Passwörter, `Authorization`, `__RequestVerificationToken`, `Cookie`, `SesInfo` und `TokInfo`.

### Sicherheits-Gates & Ausnahmen

| Ausnahme | Auslöser |
|---|---|
| `PermissionError` | `smarthome_permission=False` bei beliebigem `hc_*`-Aufruf |
| `HighLoadConfirmationRequiredError` | `hc_set_state` ohne `confirmed=True` bei `requires_confirmation=True`, Typen `{oven, stove, lock, garage_door, heater_high_load}` oder `>2000 W` (Nicht-`plug`) |
| `RouterAuthorityGateError(tier=2)` | `hc_router_set_guest_wifi` oder Haupt-WLAN einschalten ohne `confirmed=True` bzw. nicht-leeres `evidence_quote` |
| `RouterAuthorityGateError(tier=3)` | Haupt-WLAN abschalten (`hc_router_set_wifi(False, ...)`) ohne `confirmed=True` **und** `hard_gate_ack=True` |
| `RouterReadbackVerificationError` | `GetInfo`-Readback widerspricht Soll-Zustand bei `raise_on_unverified=True` |
| `UnsupportedCapabilityError` | Angeforderte Aktion wird vom Adapter nicht unterstützt (z. B. `set_dhcp_reservation`, HiLink-Schreibbefehle) |

## LLM- & Agenten-Integration

Dieses Repository stellt maschinenlesbare Einstiegspunkte für KI-Agenten und Orchestratoren bereit:

- [`llms.txt`](llms.txt) — vollständiger API-/CLI-Vertrag, Adapter-Reifegrad und Sicherheitsgrenzen
- [`llm.txt`](llm.txt) — kompakte Kurzfassung
- [`SKILL.md`](SKILL.md) — direkt ladbare Skill-Karte mit Prüfvertrag und Tier-Tabelle
- [`ellmos-module.v2.json`](ellmos-module.v2.json) — Modulmanifest mit den Rollen `network-observer` (Tier 1) und `router-operator` (Tier 2/3)

## Ökosystem-Querverweise

Teil des lokalen [open201miles](https://github.com/open201miles)-Ökosystems (`mile201`):

- [`open201miles/201miles-adaptive-installer`](https://github.com/open201miles/201miles-adaptive-installer) — Modulzuordnung und adaptiver Installer
- [`open201miles/201miles-tray`](https://github.com/open201miles/201miles-tray) — System-Tray-Client für den Desktop
- [`open201miles/201miles-scheduler`](https://github.com/open201miles/201miles-scheduler) — lokale Automationsplanung
- [`open201miles/agents-heart`](https://github.com/open201miles/agents-heart) — Rollenverträge und Worker-Lebenszyklus-Autorisierung
- [`open201miles/condition-gates`](https://github.com/open201miles/condition-gates) — kombinierbare fail-closed Gate-Bausteine
- [`open201miles/hook-master`](https://github.com/open201miles/hook-master) — wiederverwendbare Workflow- und Sicherheits-Hooks
- [`open201miles/source-resolver`](https://github.com/open201miles/source-resolver) — kanonische Quellen- und Policy-Auflösung
- [`open201miles/201miles-tests`](https://github.com/open201miles/201miles-tests) — gemeinsame Integrations-Testsuite
- [`ellmos-ai/bach`](https://github.com/ellmos-ai/bach) — historische Herkunft des FritzBox-TR-064-Handlers
- [`open-bricks`](https://github.com/open-bricks/.github) — Dachorganisation und Gesamtübersicht

## Dokumentation & Community

- [Änderungsprotokoll (Changelog)](CHANGELOG.md)
- [Beitragsrichtlinie (Contributing)](CONTRIBUTING.md)
- [Sicherheitsrichtlinie (Security)](SECURITY.md)
- [Verhaltenskodex (Code of Conduct)](CODE_OF_CONDUCT.md)

## Lizenz & Herkunftshinweis

[MIT](LICENSE), wie in `pyproject.toml` angegeben.

*Idee & Abnahme: Geiger · Textassistenz: LLM-gestützt · Bild: KI-generiert*
