# RSS-Artikelsammlung und KI-Newsletter-Pipeline mit n8n

[Zur Portfolio-Übersicht](../README.md)

**Status:** Getestetes Weiterbildungsprojekt mit drei ausgeführten Workflow-Modulen. Keine produktive Kundeninstallation.

## Problem und Ziel

Artikel sammeln, eine Auswahl treffen und daraus einen Newsletter erstellen sind wiederkehrende Arbeitsschritte. Ziel der Übung war eine modulare Automation mit nachvollziehbaren Datenübergaben.

## Meine Rolle und Technologien

Ich setzte die Weiterbildungsaufgabe mit n8n um, konfigurierte die Verarbeitung und sicherte ausgeführte Workflows als Nachweise. Eingesetzt wurden RSS, n8n, ein OpenAI-Chatmodell, strukturierte KI-Ausgaben, Google Sheets und Gmail. Interne Prompts, Tabellen und Inhalte bleiben privat.

## Architektur und Umsetzung

1. **Sammlung:** Manueller Start → RSS-Einlesen → Begrenzung → Feldzuordnung → KI-Agent mit strukturiertem Parser → Zusammenführung → Tabellenablage.
2. **Auswahl:** Tabellenzeilen lesen → Felder zuordnen → filtern → Duplikate entfernen → sortieren → Auswahl begrenzen.
3. **Newsletter:** Auswahl als Subworkflow aufrufen → aggregieren → Newsletter per KI formulieren → an Gmail übergeben.

Die Module trennen Datensammlung, Auswahl und Textproduktion. Dieser Fall ergänzt die bestehende [Newsletter-/Switch-Übung](n8n-newsletter-routing.md), die eine andere Routing-Aufgabe behandelt.

## Tests und sichtbare Nachweise

![Ausgeführter RSS-Workflow mit KI-Verarbeitung und Tabellenablage](../assets/workflows/rss-sammlung.png)

Der Screenshot vom 20.11.2026 zeigt 20 gelesene RSS-Einträge, eine Begrenzung auf fünf und grüne Ausführungspfade bis zur Tabellenablage.

![Ausgeführter Subworkflow zur Artikelauswahl](../assets/workflows/artikel-auswahl.png)

Der Auswahl-Screenshot zeigt 15 gelesene Zeilen und einen ausgeführten Filter-, Deduplizierungs- und Sortierpfad mit einem verbleibenden Item. Die Bezeichnung des Limits allein belegt keine Ausgabe von sechs Artikeln.

Ein weiterer intern geprüfter Screenshot zeigt einen ausgeführten Newsletter-Pfad mit einem Item bis zur Gmail-Aktion. 

## Ergebnis, Grenzen und Erkenntnisse

Die Screenshots belegen technische Testläufe der drei Module. Sie belegen keine unabhängige Empfänger-Zustellprüfung, fachliche Textqualität, kontinuierlichen Betrieb oder Zeitersparnis. Ein detailliertes Fehlerprotokoll liegt für diesen Fall nicht vor.

Für den Ausbau sind leere Feeds, doppelte Artikel, uneinheitliche KI-Ausgaben, Wiederholungsaufrufe und die tatsächliche Zustellung getrennt zu prüfen. Vor einem produktiven Versand gehört eine redaktionelle Freigabe dazu.

*Nachweisstand: November 2026; redaktionell geprüft am 30.11.2026. Testzahlen stammen aus den dokumentierten Projektberichten und wurden für diese Veröffentlichung nicht neu ausgeführt.*
