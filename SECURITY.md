# Sicherheitsrichtlinie / Security Policy

> **Response times:** This is a small open-source project. All response times named in this repository are goals, not commitments.
>
> **Antwortzeiten:** Dies ist ein kleines Open-Source-Projekt. Alle in diesem Repository genannten Antwortzeiten sind Ziele, keine Zusagen.

## Deutsch

### Unterstützte Versionen

| Version | Unterstützt |
| --- | --- |
| `0.1.x` | Ja |

### Sicherheitslücken melden

Wenn Sie eine Sicherheitslücke finden, melden Sie diese bitte verantwortungsvoll:

1. **Kein öffentliches Issue eröffnen**
2. **GitHub Private Vulnerability Reporting verwenden:**
   Öffnen Sie im Repository `Security` → `Advisories` → `New` und reichen Sie die Meldung privat ein.
3. Geben Sie Beschreibung, Reproduktionsschritte, betroffene Komponenten und potenzielle Auswirkungen an.

Private Vulnerability Reporting ist für dieses Repository derzeit nicht aktiviert. Zeigt `Advisories` → `New` kein Meldeformular, eröffnen Sie eine [detailfreie Kontaktanfrage](https://github.com/open201miles/201miles-homecontrol/issues/new?title=Security%20contact%20request), die nur die Worte „Security contact request“ enthält, ohne Schwachstellendetails, Logs, Pfade oder Daten. Ein Maintainer vereinbart dann einen vertraulichen Kanal. Ein überwachtes Sicherheitspostfach gibt es nicht.

### Geltungsbereich

- **TR-064 / SOAP-Hilfsfunktionen:** `FritzBoxAdapter.tr064_call` (XML-Escaping, Tag-Validierung, HTTP-Timeout)
- **Sicherheits-Gates:** `HomeControlHub` Berechtigungs-Gate (`smarthome_permission`) und Bestätigungs-Gate (`HighLoadConfirmationRequiredError`)
- **CLI-Eingaben:** `ellmos_homecontrol.cli` JSON-Parsing und Befehlsausführung

### Reaktionszeit

Als Best-Effort-Ziel, ohne vertragliche Zusage, bestätigen wir Meldungen in der Regel innerhalb von **48 Stunden**, bewerten den Schweregrad innerhalb von **5 Tagen** und koordinieren Behebungen zeitnah vor einer öffentlichen Bekanntgabe.

---

## English

### Supported Versions

| Version | Supported |
| --- | --- |
| `0.1.x` | Yes |

### Reporting a Vulnerability

If you discover a security vulnerability, please report it responsibly:

1. **Do not open a public issue**
2. **Use GitHub Private Vulnerability Reporting:**
   Open `Security` → `Advisories` → `New` in the repository and submit the report privately.
3. Include a description, reproduction steps, affected components, and potential impact.

Private vulnerability reporting is currently not enabled for this repository. If `Advisories` → `New` shows no reporting form, open a [detail-free security contact request](https://github.com/open201miles/201miles-homecontrol/issues/new?title=Security%20contact%20request) that contains only the words "Security contact request" - no vulnerability details, logs, paths or data. A maintainer will then arrange a private channel. There is no monitored security mailbox.

### Scope

- **TR-064 / SOAP Helpers:** `FritzBoxAdapter.tr064_call` (XML escaping, tag validation, HTTP timeout)
- **Safety Gates:** `HomeControlHub` permission gate (`smarthome_permission`) and high-load confirmation gate (`HighLoadConfirmationRequiredError`)
- **CLI Inputs:** `ellmos_homecontrol.cli` JSON parsing and command dispatch

### Response Time

As a best-effort target, not a contractual guarantee, we aim to acknowledge reports within **48 hours**, triage severity within **5 days**, and coordinate fixes before public disclosure.
