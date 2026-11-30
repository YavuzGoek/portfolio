# Lokale Lernplattform mit Kursverwaltung und Zugriffsschutz

[Zur Portfolio-Übersicht](../README.md)

**Status:** Version 3.2 lokal umgesetzt und automatisiert getestet. Nicht als Plattform veröffentlicht; persönliche Nutzerabnahme und reale Betriebsanbindungen noch offen.

## Problem und Ziel

Videokurse sollten einzeln freigeschaltet, selbstständig genutzt und ohne Programmierkenntnisse gepflegt werden können. Ziel war ein lokal prüfbarer Prototyp mit klaren Berechtigungen und einer vorbereiteten Kaufverarbeitung.

## Meine Rolle und Technologien

Ich entwickelte das Produktkonzept, definierte Anforderungen, Funktionsgrenzen und Abnahmekriterien und steuerte die KI-gestützte Umsetzung. Claude Code implementierte die Software; ein zweites KI-Modell prüfte sie gezielt auf Schwachstellen.

Technologien: Next.js, TypeScript, Drizzle, Better Auth, PostgreSQL-Dialekt mit lokaler PGlite-Datenbank, zusätzliche Tests auf lokalem PostgreSQL, Vitest, Playwright, axe und Git.

## Architektur und Datenfluss

```mermaid
flowchart TD
    A["Kursverwaltung"] --> B["Kurse und geschützte Medien"]
    C["Simulierte Zahlungsereignisse"] --> D["Signatur- und Wiederholungsprüfung"]
    D --> E["Kauf und Freischaltung"]
    E --> F["Zentrale Berechtigungsprüfung"]
    B --> F
    F --> G["Lernansicht und Wiedergabestand"]
```

Die gemeinsame Kauflogik ist über Adapter für drei Anbieter vorbereitet; echte Anbieter sind nicht angeschlossen. Weitere Bausteine sind Kontoaktivierung, eine austauschbare E-Mail-Schnittstelle, Betreiberverwaltung im Datenmodell, Kurseditor, Datei-Zuordnung und -Ersetzung, Mehrfachfreischaltung, Einladungen und geschützte Datenexporte.

## Tests und Fehlerbehebung

Der dokumentierte Abschlussstand vom 25.11.2026 nennt 275 bestandene Logiktests und 47 Browserabläufe. Frühere Stufen prüften zusätzlich 17 Ansichten auf Barrierefreiheit und verwendeten absichtlich eingebaute Fehler als Gegenproben.

Tests mit erzwungenen Zeitfenstern auf echtem lokalem PostgreSQL fanden sieben Gruppen von Gleichzeitigkeitsfehlern. Nach Korrektur wurden 24 entsprechende Gegenproben erkannt. Weitere Korrekturen betrafen ein Risiko der Kontovorwegnahme bei der Registrierung, einen zu schwachen Test und zwei Barrierefreiheitsmängel.

Eine getrennte KI-Prüfung meldete zwei hohe, sechs mittlere und acht niedrige Befunde. Die hohen und fast alle übrigen Befunde wurden laut Bericht behoben und Angriffe wiederholt. Diese Prüfung ersetzt kein externes menschliches Sicherheitsaudit.

## Ergebnis und Erkenntnisse

Entstanden ist ein lokal getesteter Plattform-Prototyp mit Kursverwaltung, zentralen Zugriffsregeln und simulierter Kaufverarbeitung. Unterschiedliche Datenbanken und gezielte Nebenläufigkeitstests waren notwendig: Erfolgreiche Tests auf einer lokalen Ersatzdatenbank allein reichten nicht aus.

## Grenzen und Ausbau

Es gibt weder echten Zahlungsverkehr noch produktiven Mailversand, Hosting oder Umsatznachweise. Chrome wurde umfassend, WebKit stichprobenartig geprüft. Beispieldaten und Testvideos ersetzen keine Nutzerabnahme. Vor einem Betrieb stehen reale Provider-Anbindungen, Hosting-, Sicherheits- und Wiederherstellungstests sowie eine persönliche Abnahme an.

*Nachweisstand: November 2026; redaktionell geprüft am 30.11.2026. Testzahlen stammen aus den dokumentierten Projektberichten und wurden für diese Veröffentlichung nicht neu ausgeführt.*
