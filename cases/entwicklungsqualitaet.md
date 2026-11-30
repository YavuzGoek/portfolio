# KI-gestützte Softwareentwicklung mit unabhängiger Qualitätsprüfung

[Zur Portfolio-Übersicht](../README.md)

**Status:** Im isolierten Entwicklungslabor umgesetzt und an einem synthetischen Entwicklungsauftrag erprobt.

**Ausgangslage und Ziel.** Bei KI-gestützter Entwicklung reicht eine plausible Änderung als Ergebnis oft nicht aus. Ich wollte einen reproduzierbaren Ablauf für Fehlerreproduktion, Korrektur, Regressionstests, Abhängigkeitsprüfung und unabhängiges Review.

**Mein Beitrag.** Ich definierte Anforderungen, Werkzeugauswahl und Abnahmekriterien. Claude Code setzte den Testauftrag technisch um. Codex prüfte den Änderungssatz unabhängig. Ich wertete Ergebnisse und Integrationsrisiken aus.

**Architektur und Umsetzung.** Reproduzierbarer Fehler → Korrektur im isolierten Arbeitsbereich → automatisierte Tests → Abhängigkeitsprüfung → unabhängiges Review → gezielte Nacharbeit. Zum Werkzeugkasten gehören OSV-Scanner, MCP Inspector, Playwright und ein Agenten-Testwerkzeug. Ein Ergebnis aus dem Labor erhält erst nach gesonderter Prüfung den Status „integriert“.

**Tests, Fehler und Ergebnis.** Das Review erkannte, dass die erste Korrektur Texte und Tupel ungewollt in Listen umwandelte. Die Typbehandlung wurde korrigiert und ein Regressionstest ergänzt. Die korrigierte Testsuite lief laut Bericht dreimal erfolgreich. Der Abhängigkeitsscanner erkannte absichtlich eingebaute verwundbare Testabhängigkeiten. Browser- und Schnittstellentests wurden isoliert ausgeführt.

**Weitere Entwicklungsarbeit.** Im selben Labor wurden Bausteine für Audio-Streaming, Gesprächssteuerung, Gedächtnis, Dokumentverarbeitung und Freigaben separat entwickelt oder erprobt. Die Freigabe zur produktiven Übernahme hängt je Modul von Integrationstest, Live-Abnahme und Rückfallweg ab.

**Grenzen und Ausbau.** Die Nachweise gelten für die geprüften Laborszenarien. Der nächste Schritt ist, denselben Qualitätsablauf auf weitere echte Entwicklungsaufträge anzuwenden und die Befunde vergleichbar zu erfassen.

## Sprachsysteme, Messmethodik und Übergabereife · November 2026

Weitere Lab-Arbeit verband synthetische Gesprächs-Replays mit echten Sprachtests. Bei sechs realen Äußerungen wurden Satzpausen untersucht; zusätzliche Werkzeug- und Unterbrechungstests zeigten Unterschiede zwischen Simulation und tatsächlichem Betrieb. Wegen der kleinen Stichprobe wurde daraus keine allgemeine Zuverlässigkeitsquote abgeleitet.

Bei der Ressourcenprüfung fiel ein ungeeignetes Kriterium auf: Freier Platz in dynamisch angelegten Swap-Dateien bildet die tatsächliche Speicherreserve nicht ausreichend ab. Nach Überarbeitung des Messaufbaus konnte eine Sprachvariante isoliert gegen die Referenz verglichen werden.

Der Lab-Bericht vom 14.11.2026 dokumentiert zwölf stabile Läufe. Die optimierte Variante mit Streaming erreichte warm 0,55/0,63 Sekunden bis zum ersten Ton (p50/p90); die Referenz unter denselben Bedingungen 0,61/0,68 Sekunden. Ein älterer Weg ohne Streaming benötigte etwa neun Sekunden. Diese Werte beschreiben den konkreten lokalen TTS-Messaufbau, nicht die Antwortzeit des gesamten Assistenten. Hörprüfung und automatisierte Prüfhilfen wurden getrennt behandelt.

Ergebnis ist ein geprüftes Übergabepaket mit Rückfallweg. Lab-Reife und spätere Produktivintegration bleiben unterschiedliche Status. Die reale Gesamtlatenz und zusätzlicher Speicherbedarf im laufenden System waren in diesem Nachweis noch offen. Meine Rolle umfasst Zielsetzung, Bewertung, Hörprüfung und Freigaben; technische Implementierung und Messungen erfolgten agentengestützt.
