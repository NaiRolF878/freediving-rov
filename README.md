# Autonomous Freediving ROV

> Entwicklung einer autonomen Unterwasserplattform, die Freediver und Gerätetaucher begleitet und eigenständig Videoaufnahmen erstellt.

## Vision

Die Plattform soll einen Taucher unter Wasser erkennen, seine relative Position bestimmen und ihre eigene Bewegung an einem gewünschten Aufnahmeziel ausrichten. Als zusätzliche Kameraplattform soll sie neue Perspektiven ermöglichen.

Die Plattform ersetzt weder einen Buddy noch einen erforderlichen Sicherheits- oder Sicherungstaucher.

Vorgesehene Aufnahmemodi:

- **Freediving – Deep Dive:** überwiegend vertikale Tauchgänge
- **Freediving – Streckentauchen:** überwiegend horizontale Tauchgänge
- **Spaßmodus – Freediving und Scuba:** freie Aufnahmen von Taucher und Umgebung

## Entwicklungsansatz

Erster Meilenstein ist ein realer Unterwasserdemonstrator in einer kontrollierten Umgebung, beispielsweise einem Becken. Er wird in drei aufeinander aufbauenden Stufen entwickelt:

1. **Wahrnehmung bei manueller Steuerung:** den Taucher erkennen und seine relative Position bestimmen.
2. **Autonomes Folgen:** den erkannten Taucher selbstständig begleiten.
3. **Autonomes Folgen mit Kollisionsvermeidung:** die Umgebung aktiv berücksichtigen und Kollisionen vermeiden.

Software und Hardware werden möglichst früh einzeln validiert und anschließend schrittweise zu einem Gesamtsystem integriert.

## Grundprinzipien

- **Sicherheit vor Aufnahmequalität:** Kollisionsvermeidung hat immer Vorrang vor der gewünschten Kameraposition.
- **Schrittweise Validierung:** Funktionen und Komponenten werden einzeln getestet, bevor sie integriert werden.
- **Modularität und Erweiterbarkeit:** Komponenten sollen austauschbar sein; weitere Funktionen und Aufnahmemodi sollen ergänzt werden können.
- **Standardkomponenten vor Eigenentwicklung:** Eigenentwicklung dort, wo sie für die Kernfunktionen einen Mehrwert bietet.
- **Nachvollziehbare Entwicklung:** Entscheidungen und Erkenntnisse werden öffentlich dokumentiert.

## Aktueller Stand

Das Projekt befindet sich in der Konzept- und Architekturphase (Roadmap Phase 0). Aktuell werden die Projektentscheidungen konsolidiert und die Systemarchitektur vorbereitet.

Entschiedene Punkte, Annahmen und offene Fragen sind im [Projektstatus](docs/PROJECT_STATUS.md) festgehalten.

## Dokumentation

| Dokument | Inhalt |
|---|---|
| [Projektstatus](docs/PROJECT_STATUS.md) | Entscheidungen, Annahmen, offene Fragen, Demonstratorstufen |
| [Roadmap](ROADMAP.md) | Entwicklungsphasen |
| [Systemarchitektur](docs/architecture/system_architecture.md) | Technische Systembeschreibung |
| [Entscheidungen](docs/decisions/) | Begründungen einzelner Entscheidungen (ADRs) |
| [Über das Projekt](docs/project/about_the_project.md) | Hintergrund und Entstehung |

## Repository-Struktur

| Ordner | Inhalt |
|---|---|
| `docs/` | Dokumentation |
| `software/` | High-Level-Software |
| `firmware/` | Low-Level-Firmware |
| `hardware/` | Mechanik und Elektronik |
| `simulations/` | Simulationen |
| `datasets/`, `test_data/` | Trainings- und Testdaten |
| `tools/` | Hilfswerkzeuge |

## Projektcharakter

Das Projekt ist ein technisches Nebenprojekt parallel zum Masterstudium Robotik und KI. Es verbindet Robotik, Computer Vision, Unterwassertechnik, autonome Systeme und System Engineering.

Technischer Austausch sowie Educational- und Hardware-Support sind willkommen.

## Lizenz

[MIT](LICENSE)
