# KI-gestützter Bewerbungseingang mit strukturiertem Dateifluss

[Zur Portfolio-Übersicht](../README.md)

**Status:** Weiterbildungsprojekt. Nach Korrektur vollständig getestet und im Übungsumfang funktionsfähig.

**Ausgangslage und Ziel.** Text und Unterlagen einer eingehenden Bewerbung sollen geordnet in einem Register und einem zugehörigen Ordner verfügbar sein.

**Mein Beitrag.** Ich baute und korrigierte den Ablauf mit technischer KI-Begleitung. Dazu gehörten dynamische Eingaben, Auslesen der Modellantwort, Datenzuordnung und Tests der Verzweigung.

**Architektur und Umsetzung.**

```mermaid
flowchart TD
    A["Testnachricht"] --> B["Strukturierte Extraktion"]
    B --> C["Ordner anlegen"]
    C --> D["PDFs einzeln ablegen"]
    C --> E["Eintrag und Eingangsbestätigung"]
```

n8n verbindet Gmail, OpenAI Responses API, Google Drive und Google Sheets. JavaScript bereitet die Binärdaten für den Datei-Zweig auf. Absender und Eingangsdatum stammen aus der ursprünglichen Nachricht. Die KI extrahiert Angaben aus dem Text. Die Prozesslogik steuert Dateiverarbeitung und Bestätigung.

**Tests, Fehler und Ergebnis.** Mehrere PDFs erzeugten anfangs mehrere Registerzeilen. Die Korrektur trennt den Upload je Datei von der Erfassung je Bewerbung. Leere Felder wurden durch dynamische Übergabe des Nachrichtentexts und typbasiertes Auslesen der Modellantwort adressiert. Dokumentiert sind extrahierte Felder, Ordneranlage, mehrere PDF-Uploads und Registereinträge. Eine Bestätigung ist aus einem Testlauf dokumentiert.

**Grenzen und Ausbau.** Ein vollständiges gemeinsames Laufprotokoll für alle Felder und Stückzahlen liegt für diese Fassung nicht vor. Für einen erweiterten Test wären Wiederholungen, fehlende Felder und Teilfehler getrennt zu prüfen. Der Ablauf trifft keine Einstellungsentscheidung.

## Sichtbarer Workflow-Nachweis · 20.11.2026

![n8n-Bewerbungseingang mit getrennten Datei- und Registerzweigen](../assets/workflows/bewerbungseingang.png)

Grün sichtbar sind Extraktion, Feldzuordnung, Ordneranlage, Registereintrag und die Gmail-Aktion mit einem Item. Der obere JavaScript-/Upload-Zweig ist in diesem Screenshot grau und damit nicht als ausgeführt belegt. Die frühere Bestätigung der vollständig getesteten Weiterbildungsübung bleibt bestehen; das Bild allein belegt keinen vollständigen Mehrfach-PDF-Lauf.
