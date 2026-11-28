# NFC Reader (I2C) – Wiki

> [!NOTE]
> Diese Seiten sind die vollständige, versionierte Wiki-Fassung im Repository. Bei aktiviertem GitHub-Wiki können sie in den Wiki-Tab übernommen werden.

Willkommen beim **NFC Reader (I2C)**. Die Integration bindet einen PN532-NFC-Leser per I2C in Home Assistant ein. Sie liest UIDs und NDEF-Inhalte, löst Tag-Zuordnungen aus und bietet optionales Buzzer-/LED-Feedback.

## Dokumentation

| Seite | Inhalt |
|---|---|
| [Home](Home) | Überblick, Schnellstart und Navigation |
| [Installation](Installation) | Marketplace, manuelle Installation, Bridge und Einrichtung |
| [Hardware](Hardware) | PN532, Verkabelung, I2C und GPIO-Feedback |
| [Einrichtung und Optionen](Einrichtung-und-Optionen) | Setup, Live-Optionen und Debug-Modus |
| [Tag-Zuordnungen](Tag-Zuordnungen) | UIDs, Aktionen, NDEF-Filter und Beispiele |
| [Entitäten, Events und Dienste](Entitaeten-Events-und-Dienste) | Sensoren, Events, Attribute und `beep` |
| [NDEF](NDEF) | Unterstützte Tags, Records, Grenzen und Fehler |
| [Fehlerbehebung](Fehlerbehebung) | I2C-, PN532-, NDEF- und Feedback-Probleme |
| [Diagnose](Diagnose) | Diagnose-Download und Logs |
| [Add-on-Bridge](Add-on-Bridge) | HAOS-Bridge, API und Sicherheit |
| [Entwicklung](Entwicklung) | Architektur, Tests und CI |

## Schnellzugriff

- **Neu hier?** → [Installation](Installation) und [Schnellstart](Home#schnellstart)
- **Kein Leser gefunden?** → [Fehlerbehebung](Fehlerbehebung)
- **Tag reagiert nicht?** → [Tag-Zuordnungen](Tag-Zuordnungen)
- **Home Assistant OS?** → [Add-on-Bridge](Add-on-Bridge)

## Kompatibilität

| Komponente | Stand |
|---|---|
| Integration | `nfc_reader_i2c` 0.4.1 |
| Home Assistant | 2026.11 oder neuer |
| Python | von Home Assistant bereitgestellt (>= 3.14) |
| Getestet mit | Python 3.15, 108 Unit-Tests |
| Add-on | `nfc_reader_i2c_bridge` für Home Assistant OS |

Die maßgebliche, zweisprachige Gesamtdokumentation bleibt die [README](https://github.com/OlliTheDarkness2020/HA--I2C-_NFC_Reader/blob/main/README.md).