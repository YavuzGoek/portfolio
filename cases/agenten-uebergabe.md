# Kontrollierte Agentenübergabe und Open-Source-Release

[Zur Portfolio-Übersicht](../README.md)

**Status:** Interne Übergabe im echten Ablauf erprobt. Öffentliche lokale Variante als Release Candidate veröffentlicht.

**Ausgangslage und Ziel.** Ein Entwicklungsagent erstellt Ergebnisse, eine zweite Instanz prüft sie und formuliert Folgeaufträge. Die wiederholte manuelle Weitergabe zwischen Sitzungen sollte durch einen nachvollziehbaren Ablauf mit menschlicher Freigabe ersetzt werden.

**Mein Beitrag.** Ich definierte Rollen, Auftragsstatus, Freigabepunkte und Abnahme. Die technische Umsetzung koordinierte ich mit ChatGPT und Claude Code. Für die öffentliche Variante legte ich Dokumentationsanforderungen und eine getrennte Prüfung vor der Veröffentlichung fest.

**Architektur und Umsetzung.** Intern dient Google Sheets als Brücke für Auftrags-ID, Bericht, Review, Folgeauftrag und Ereignisverlauf. Die öffentliche Variante ist ein eigenständiges lokales Python-Werkzeug mit SQLite. Es erfasst Bericht, Review, Entscheidung und Übernahme. Der Operator entscheidet über Freigaben. Die CLI prüft den gespeicherten Status. Die eigentliche Ausführung und Identitätsprüfung liegen außerhalb dieses Werkzeugs.

**Tests, Fehlerbehandlung und Ergebnis.** Eine erste bidirektionale Übergabe und die Übernahme eines isolierten Entwicklungsauftrags wurden beobachtet. Im öffentlichen Paket sind Übergänge, Wiederaufnahme und beide Sprachfassungen der Schnellstarts dokumentiert. Beim veröffentlichten Paket wurden laut Release-Dokumentation die Übereinstimmung mit dem freigegebenen ZIP und 14 automatisierte Linux-Tests nachgeprüft. Die getrennten Übergabezustände helfen, einen Vorgang nach Unterbrechungen wieder aufzunehmen.

**Grenzen und Ausbau.** Dauerhaft unbeaufsichtigter Mehrzyklusbetrieb der internen Brücke und die Laufzeit des öffentlichen Pakets unter macOS und Windows sind separat zu belegen. Die SQLite-Variante hält den Status für berechtigte Sitzungen in einer gemeinsamen lokalen Datenbankdatei fest. Scheduler und Cloud-Synchronisierung sind separate Erweiterungen. [Öffentliches Repository](https://github.com/YavuzGoek/project-handover)

## Aktueller Praxisstand · November 2026

Am 17.11.2026 habe ich die Funktionsfähigkeit der internen Agentenübergabe im praktischen Einsatz bestätigt. Diese Bestätigung ergänzt die beobachteten Übergaben; sie ist kein unabhängiges Protokoll eines unbeaufsichtigten Dauerbetriebs.

Die öffentliche Arbeitsprobe wurde für diese Aktualisierung erneut gelesen: [Project Handover](https://github.com/YavuzGoek/project-handover) beschreibt weiterhin den Release Candidate 0.1.0-rc3. Seine lokale SQLite-Ausgabe verwaltet Übergabestatus und Ereignisse, enthält aber weder die private Google-Sheets-Brücke noch Scheduler oder automatische Agentenausführung.
