# Native macOS-App für Teleprompter und Aufnahmeführung

[Zur Portfolio-Übersicht](../README.md)

**Status:** Lokal implementiert und automatisiert getestet. Persönliche Abnahme mit einer realen OBS-Aufnahme noch offen.

## Problem und Ziel

Bei Bildschirm-Lehrvideos müssen Sprechen, Live-Demonstration und Aufnahme zusammenpassen. Ein Teleprompter im Browser kann seine Tastatursteuerung verlieren, sobald eine andere Anwendung den Fokus erhält. Ziel war ein lokales, ressourcenschonendes Werkzeug für einen Aufnahmeplatz mit zwei Bildschirmen: Regie und Skript am Laptop, Demonstration und Aufnahme am zweiten Monitor.

## Meine Rolle und Technologien

Ich definierte den Arbeitsablauf, Anforderungen, Freigabegrenzen und Abnahmekriterien und steuerte die Entwicklung mit Claude Code. Claude Code übernahm die technische Implementierung. Eingesetzt wurden Swift, SwiftUI, AppKit, Swift Package Manager, Carbon-Hotkeys, Core Animation, Swift Testing, Python für End-to-End-Prüfungen und Git.

## Architektur und Umsetzung

Die App trennt eine testbare Kernbibliothek von der Oberfläche. Der Kern umfasst Skriptprüfung mit zeilengenauen Fehlermeldungen, atomare Speicherung und Versionierung, eine Zustandsmaschine zur Ablaufsteuerung und ein Aufnahmeprotokoll. Die Oberfläche ergänzt Sprech- und Demomodus, globale Tastenkürzel, einen Editor mit Live-Prüfung, Wiederaufnahme nach Neustart und einen Aufnahmeleitfaden.

Skripte werden über ein dokumentiertes Markdown-Format übernommen. Lokale Speicherung vermeidet einen erforderlichen Cloud-Dienst.

## Tests und Fehlerbehebung

Der Entwicklungsbericht dokumentiert 43 bestandene Kerntests und 19 End-to-End-Prüfungen an der laufenden App. Zwei Logikfehler wurden durch Tests gefunden und behoben.

Beim Scrollen verursachte vollständiges Oberflächenlayout pro Bild zunächst 15–26 % CPU-Last. Die Umstellung auf Bewegung auf Grafikebene senkte die gemessene Last auf 2,5–2,9 %. Im konkreten lokalen Messaufbau wurden außerdem unter 1 % CPU im Leerlauf und etwa 47 MB Speicherbedarf berichtet. Das sind Einzelmessungen, keine allgemeine Leistungsgarantie.

## Ergebnis, Grenzen und Ausbau

Ergebnis ist eine lokal laufende und für den eigenen Mac installierbare App mit Dokumentation und Beispiellektion. Die Ad-hoc-Signierung ist keine geprüfte Distribution für andere Geräte.

Offen bleiben eine echte OBS-Aufnahme, globale Kürzel bei Fremdfokus mit realem Tastendruck sowie die persönliche Abnahme im Aufnahmebetrieb. OBS-Fernsteuerung und Fußpedal sind mögliche spätere Erweiterungen.

*Nachweisstand: November 2026; redaktionell geprüft am 30.11.2026. Testzahlen stammen aus den dokumentierten Projektberichten und wurden für diese Veröffentlichung nicht neu ausgeführt.*
