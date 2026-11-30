# E-Mail-Protokollierung mit KI-Zusammenfassung

[Zur Portfolio-Übersicht](../README.md)

**Status:** Weiterbildungsprojekt. Nach Korrektur im Übungsumfang funktionsfähig. Manueller Durchlauf mit zehn Nachrichten dokumentiert.

**Ausgangslage und Ziel.** Eingehende Nachrichten sollen strukturiert erfasst und mit einer KI-Zusammenfassung für die weitere Bearbeitung bereitgestellt werden.

**Mein Beitrag und Umsetzung.** Ich baute und korrigierte die Prozesskette um den vorgegebenen KI-Baustein. In n8n verbindet sie Gmail, die Zusammenfassung und Google Sheets. Die Gmail-ID ordnet die Registerzeile der Nachricht zu. Danach folgen die HTML-Ausgabe über Gmail und die Aktualisierung des Lesestatus.

**Tests, Fehler und Ergebnis.** Das zunächst verwendete Datumsfeld lieferte einen Formatfehler. Der Ablauf verwendet deshalb das im tatsächlichen Input vorhandene ISO-Datum. Eine vorgelagerte Tabellenabfrage veränderte außerdem die Datenstruktur. Die Korrektur erhält die ursprünglichen Nachrichtenfelder. Im dokumentierten manuellen Durchlauf liefen zehn Items durch die Schritte und die Registerzeilen wurden ergänzt.

**Grenzen und Ausbau.** Der manuelle Test belegt den Ablauf im Übungsumfang. Eine separate Zustellprüfung, ein produktiver Zeitplan und ein vollständiger Schutz gegen Doppelversand sind offene Prüfungen. Ein nächster Test sollte denselben Eingang zweimal auslösen und die Ergebnisse pro Nachricht vergleichen.

## Ergänzender Ausführungsnachweis · 20.11.2026

![Ausgeführte E-Mail-Protokollierung mit Zusammenfassung und Registerpflege](../assets/workflows/email-protokollierung.png)

Ein weiterer Screenshot zeigt vier Items entlang der grünen Verarbeitungskette: Nachrichtenabruf, Feldzuordnung, KI-Verarbeitung, Tabellenaktion, Gmail-Versandaktion und Aktualisierung des Lesestatus. Dieser Lauf ergänzt den früher dokumentierten manuellen Test mit zehn Nachrichten. Er belegt keine unabhängige Empfänger-Zustellkontrolle oder dauerhafte Zuverlässigkeit des Zeitplans.
