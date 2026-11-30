# Newsletter-Verarbeitung und regelbasiertes Routing mit n8n

[Zur Portfolio-Übersicht](../README.md)

**Status:** Weiterbildungsprojekt. Nach Korrekturen vollständig getestet und im Übungsumfang funktionsfähig.

**Ausgangslage und Ziel.** Verarbeitete Newsletter-Inhalte sollen abhängig vom Ergebnis an den passenden Folgepfad übergeben werden.

**Mein Beitrag und Umsetzung.** Ich baute die Verarbeitung und den Switch in n8n auf, prüfte die Ausgänge und korrigierte den Ablauf. ChatGPT verarbeitet die Eingabe. n8n nutzt das Ergebnis als Bedingung und steuert den weiteren Pfad.

**Architektur.** Inhalt → KI-Verarbeitung → strukturiertes Ergebnis → Switch → zuständiger Zweig. Ein synthetischer Wiederaufbau könnte drei erfundene Kategorien und einen unbekannten Wert verwenden, um Weiterleitung und Fehlerpfad getrennt zu prüfen.

**Tests und Ergebnis.** Die vollständige Übungsfunktion nach Korrektur ist bestätigt. In einer verwandten Switch-Übung wurden drei konkrete Zweige einzeln geprüft. Die exakten Newsletter-Ausgänge und der Originalexport liegen für diese Fallbeschreibung nicht vor.

**Grenzen und Ausbau.** Ein dauerhafter Betrieb und Produktionszustellungen sind separat zu prüfen. Für eine spätere Erweiterung würde ich fehlende oder unbekannte Kategorien explizit abfangen und den gewählten Pfad protokollieren.

## Ergänzender Routing-Nachweis · 20.11.2026

![KI-Verarbeitung mit ausgeführtem Switch-Zweig in n8n](../assets/workflows/newsletter-routing.png)

Der Screenshot zeigt eine ausgeführte Kategorie-/Switch-Variante mit einem Item in Ausgang 0 bis zur nachgelagerten Gmail-Aktion. Die beiden anderen Ausgänge sind grau. Er ergänzt den Nachweis der Routing-Praxis, ohne die vollständige Detailkonfiguration aller Newsletter-Ausgänge zu belegen.

Die zusätzliche [RSS- und Newsletter-Pipeline](n8n-rss-newsletter.md) behandelt eine andere Aufgabe: Sammlung, Artikelauswahl und Textproduktion in drei Modulen.
