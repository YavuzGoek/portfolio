# Postfach-Agent mit Vorlagen und Antwortentwürfen

[Zur Portfolio-Übersicht](../README.md)

**Status:** Weiterbildungsprojekt. Nach Korrektur vollständig getestet und im Übungsumfang funktionsfähig.

**Ausgangslage und Ziel.** Eingehende Testnachrichten sollen eingeordnet werden. Aus der passenden Vorlage soll ein Entwurf für die menschliche Prüfung entstehen.

**Mein Beitrag und Umsetzung.** Ich konfigurierte mit technischer Begleitung Kategorien, Vorlagenabfrage und das Entwurfswerkzeug. In n8n verbindet ein Agent Gmail mit einer Vorlagentabelle. Die erkannte Kategorie wählt eine Vorlage. Daraus bereitet der Agent Empfänger, Betreff und Entwurfstext vor.

**Tests, Fehlerbehandlung und Ergebnis.** Eine Support-Testnachricht wurde korrekt zugeordnet. Im Workflow wurde die Entwurfsaktion gemeldet. Eine unabhängige Kontrolle der Ablage im Entwurfsordner liegt für diesen Lauf nicht vor. Detaillierte Fehlerbehebungsprotokolle fehlen. Der Entwurf ist als Übergabepunkt für die Prüfung durch einen Menschen vorgesehen.

**Grenzen und Ausbau.** Automatischer Versand und die Übergabe an weitere Fachagenten sind im dokumentierten Ablauf nicht belegt. Als Erweiterung würde ich mehrdeutige Nachrichten, fehlende Vorlagen und den tatsächlichen Entwurf im Testpostfach getrennt prüfen.
