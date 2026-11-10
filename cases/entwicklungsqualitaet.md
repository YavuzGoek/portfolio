# KI-gestützte Softwareentwicklung mit unabhängiger Qualitätsprüfung

[Zur Portfolio-Übersicht](../README.md)

**Status:** Im isolierten Entwicklungslabor umgesetzt und an einem synthetischen Entwicklungsauftrag erprobt.

**Ausgangslage und Ziel.** Bei KI-gestützter Entwicklung reicht eine plausible Änderung als Ergebnis oft nicht aus. Ich wollte einen reproduzierbaren Ablauf für Fehlerreproduktion, Korrektur, Regressionstests, Abhängigkeitsprüfung und unabhängiges Review.

**Mein Beitrag.** Ich definierte Anforderungen, Werkzeugauswahl und Abnahmekriterien. Claude Code setzte den Testauftrag technisch um. Codex prüfte den Änderungssatz unabhängig. Ich wertete Ergebnisse und Integrationsrisiken aus.

**Architektur und Umsetzung.** Reproduzierbarer Fehler → Korrektur im isolierten Arbeitsbereich → automatisierte Tests → Abhängigkeitsprüfung → unabhängiges Review → gezielte Nacharbeit. Zum Werkzeugkasten gehören OSV-Scanner, MCP Inspector, Playwright und ein Agenten-Testwerkzeug. Ein Ergebnis aus dem Labor erhält erst nach gesonderter Prüfung den Status „integriert“.

**Tests, Fehler und Ergebnis.** Das Review erkannte, dass die erste Korrektur Texte und Tupel ungewollt in Listen umwandelte. Die Typbehandlung wurde korrigiert und ein Regressionstest ergänzt. Die korrigierte Testsuite lief laut Bericht dreimal erfolgreich. Der Abhängigkeitsscanner erkannte absichtlich eingebaute verwundbare Testabhängigkeiten. Browser- und Schnittstellentests wurden isoliert ausgeführt.

**Weitere Entwicklungsarbeit.** Im selben Labor wurden Bausteine für Audio-Streaming, Gesprächssteuerung, Gedächtnis, Dokumentverarbeitung und Freigaben separat entwickelt oder erprobt. Die Freigabe zur produktiven Übernahme hängt je Modul von Integrationstest, Live-Abnahme und Rückfallweg ab.

**Grenzen und Ausbau.** Die Nachweise gelten für die geprüften Laborszenarien. Der nächste Schritt ist, denselben Qualitätsablauf auf weitere echte Entwicklungsaufträge anzuwenden und die Befunde vergleichbar zu erfassen.
