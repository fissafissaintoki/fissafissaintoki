# Peter Fischer · KYRON Operator

KYRON ist eine modellunabhängige KI-Steuerungsarchitektur, die mehrere KI-Systeme koordiniert, ihre Ergebnisse überprüft und dem Menschen die Entscheidungshoheit lässt.

**Wie lassen sich mehrere KI-Modelle koordinieren und ihre Ergebnisse gegenprüfen?** Ich trenne Entwurf, Prüfung und Freigabe. Ein typischer Fehler ist eine richtige Testaussage zur falschen Softwareversion. Stimmen zwei Modelle einer Freigabe zu, prüfe ich trotzdem, auf welche Version sich ihre Quellen beziehen.

[Prüfbeispiel mit Originalbelegen auf GitHub](https://github.com/fissafissaintoki/Kyron-runtime-public#multi-model-orchestration-and-human-approval) · [KYRON von Operator Fischer](https://kyroncore.de/)

GitHub ist dabei mein gemeinsamer Arbeitsstand. Ein Lauf bezieht sich auf eine feste Commit-Version. Die Modelle können auf eigenen Branches arbeiten und Änderungen zur Prüfung vorlegen. Im Laufprotokoll sehe ich, welche Quelle eine Aussage stützt, wo sich die Modelle widersprechen und welcher Beitrag noch fehlt.

## Ein konkreter Einstieg: Release-Check

Du lieferst einen MCP-Server oder KI-Agenten aus? Ich prüfe an einer konkreten Version, was sich geändert hat, welche Tests genau dafür gelaufen sind und welche Nachweise zur Freigabe noch fehlen. Das Ergebnis ist ein kurzes schriftliches Entscheidungsblatt. Die Freigabe bleibt bei deinem Team. Für einen ersten Austausch reicht ein öffentlicher Release-Link; privaten Code oder Zugangsdaten brauche ich dafür nicht.

Öffentliches Beispiel zum Nachvollziehen: [KYRON System Architect v1.1.0](https://github.com/fissafissaintoki/Kyron-runtime-public/releases/tag/kyron-system-architect-v1.1.0).

## Einblick in die Arbeit

| Projekt | Was sich im Repository prüfen lässt |
| --- | --- |
| [KYRON Agent Assurance](https://github.com/fissafissaintoki/Kyron-runtime-public) | Öffentliche Release-Nachweise für KI-Agenten und MCP-Server, mit Prüfschemata, Skripten und Tests. |
| [Prompterator](https://github.com/fissafissaintoki/operator-fischer-proof-of-work-demo) | Ein Prototyp, der aus Rohmaterial mehrere Entwürfe erstellt und Unterschiede für die anschließende Prüfung sichtbar macht. |
| [KnowledgeOS](https://github.com/fissafissaintoki/knowledgeOS-app) | Ein versioniertes Register für Quellen, Begriffe und Arbeitsergebnisse. |
| [IntoKI OS](https://github.com/fissafissaintoki/gosseos-framework) | Spezifikationen für Arbeitsmodi, Übergaben und die Prüfung eines fertigen Ergebnisses. |

## Schwerpunkt für 2027

Ich möchte den Rollenwechsel zwischen Modellen verlässlicher machen. Wer einen Auftrag übernimmt, soll direkt erkennen können, auf welchem Stand die letzte Entscheidung beruht, was bereits geprüft wurde und welche Frage noch offen ist. Für neue Arbeitsabläufe vergleiche ich vorher und nachher: Zeit pro Fall, Nacharbeit und Anteil der Ergebnisse, deren Nachweise sich prüfen lassen. Schnellere Abläufe zählen nur, wenn die vereinbarten Qualitätskriterien weiter erfüllt sind.
