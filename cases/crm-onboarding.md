# CRM- und Kunden-Onboarding-Automation

[Zur Portfolio-Übersicht](../README.md)

**Status:** umgesetzt.  
**Schwerpunkte:** Prozessautomatisierung, Customer Journeys, Webhooks und Systemintegration.

## Ausgangslage und Ziel

Kauf-, Kontakt- und Formulardaten sollten zuverlässig in nachgelagerte Kundenprozesse gelangen. Wiederkehrende Kommunikation und die Ablage eingereichter Dateien sollten strukturiert erfolgen.

## Umsetzung

### CRM- und Kommunikationsablauf

In dokumentierten Praxisabläufen wurden Kaufdaten über Webhooks und Make/Zapier weitergegeben, Kontakte im CRM verarbeitet, Tags gesetzt und E-Mails, Zugänge oder interne Benachrichtigungen ausgelöst.

### Formular- und Datei-Onboarding

Ein ergänzender Upload-Workflow verbindet ein Formular mit Make und einer strukturierten Google-Drive-Ablage nach Zeitraum und Kunde. Eingereichte Bilder und Videos werden getrennt eingeordnet; die Terminbuchung gehört zum beschriebenen Onboarding-Ablauf.

Die beiden Abläufe sind verwandte Praxisbeispiele. Sie werden hier nicht als eine einzige durchgehend getestete Gesamtkette dargestellt.

## Mein Beitrag

Prozesskonzeption, technische Verknüpfung der beteiligten Werkzeuge, Datenzuordnung, Prüfung der Abläufe und Fehlersuche.

## Dokumentierte Ergebnisse

Die beschriebenen CRM-, Kommunikations-, Onboarding- und Dateiabläufe wurden umgesetzt. Sie zeigen praktische Erfahrung an der Schnittstelle von Customer Journey, Datenfluss und Systemintegration.

## Grenzen und Learnings

Korrekte Feldzuordnung und der Umgang mit unvollständigen Daten sind entscheidend. Für diese Beschreibung liegen keine unabhängigen quantitativen Vorher-/Nachher-Messungen oder umfassenden Regressionstests vor. Deshalb werden keine pauschale Fehlerfreiheit, Zeitersparnis oder Umsatzwirkung behauptet.

Kundenidentitäten, Kontakte, Zugangsdaten, Originaldateien und produktive Workflow-Exporte bleiben vertraulich.

## Zwei konkrete Datenflüsse

**Kauf und CRM:** Ein Kaufereignis wird per Webhook übergeben. Im CRM wird der Kontakt verarbeitet und ein produktspezifischer Tag gesetzt. Der Folgepfad löst die passende Kommunikation oder Einladung aus und kann das Team benachrichtigen.

**Formular und Dateien:** In einem separaten Kundenprozess fordert ein Tally-Formular Bilder und Videos an. Make ordnet die Uploads einem Google-Drive-Ordner zu und trennt Bilder und Videos. Nach der vollständigen Übergabe kann der nächste Betreuungsschritt folgen.
