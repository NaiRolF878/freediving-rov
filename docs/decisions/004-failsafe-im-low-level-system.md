# ADR 004 – Failsafe im Low-Level-System

## Status

Angenommen

---

# Kontext

Die Plattform ist in zwei Ebenen gegliedert. Das High-Level-System übernimmt Wahrnehmung, Tracking, Missionslogik und Bewegungsplanung. Das Low-Level-System setzt die Bewegungsvorgaben durch Regelung und Ansteuerung der Thruster um (siehe [Systemarchitektur](../architecture/system_architecture.md), Kapitel 3 und 4).

Das High-Level-System läuft auf einem Einplatinenrechner mit umfangreicher Software, unter anderem Computer Vision und ROS 2. Es ist damit der Teil des Systems, bei dem ein Ausfall oder Hängenbleiben am ehesten zu erwarten ist.

Die Plattform bewegt sich in unmittelbarer Nähe eines Tauchers. Führt sie bei einem Ausfall zuletzt empfangene Bewegungsvorgaben unkontrolliert weiter aus, gefährdet sie den Taucher und sich selbst.

Zu entscheiden war, wo die grundlegenden Sicherheitsfunktionen angesiedelt werden.

---

# Betrachtete Alternativen

1. **Sicherheitsfunktionen ausschließlich im High-Level-System:** Das High-Level-System überwacht den Systemzustand und leitet bei Fehlern sichere Reaktionen ein.
2. **Grundlegende Sicherheitsfunktionen im Low-Level-System:** Das Low-Level-System kann unabhängig vom High-Level-System einen sicheren Fahrzeugzustand herstellen. Das High-Level-System behält die übergeordneten Sicherheitsfunktionen.

---

# Entscheidung

Das Low-Level-System muss unabhängig vom High-Level-System einen sicheren Fahrzeugzustand herstellen können (Failsafe). Diese Anforderung ist verbindlich.

Die Sicherheitsfunktionen werden auf beide Ebenen verteilt:

- **Low-Level-System:** grundlegende Sicherheitsfunktionen, die auch bei Ausfall des High-Level-Systems wirksam bleiben.
- **High-Level-System:** übergeordnete Sicherheitsfunktionen wie Kollisionsvermeidung und das Verhalten bei Verlust des Tauchers (siehe Systemarchitektur, Abschnitt 3.5).

Die möglichen Auslöser des Failsafe sind in Abschnitt 4.2 der Systemarchitektur aufgeführt.

---

# Begründung

**Unabhängigkeit von der fehleranfälligsten Ebene:** Liegen die Sicherheitsfunktionen ausschließlich im High-Level-System, fallen sie genau dann aus, wenn dieses ausfällt. Ein Failsafe im Low-Level-System bleibt auch in diesem Fall wirksam.

**Sicherheit hat Vorrang:** Nach dem Projektgrundsatz hat Sicherheit Vorrang vor der Aufnahmefunktion. Ein Ausfall darf daher nie zu einer unkontrollierten Bewegung in der Nähe des Tauchers führen.

**Verfügbarkeit in bestehender Firmware:** Die für das Low-Level-System bevorzugt betrachtete Firmware ArduSub bringt bereits Failsafe-Funktionen mit, unter anderem bei Verbindungsverlust, Leckage und kritischem Energiezustand. Ob diese die Anforderungen abdecken, ist im Rahmen der Firmware-Auswahl zu prüfen (siehe Systemarchitektur, Abschnitt 4.1).

---

# Konsequenzen

## Vorteile

- Die grundlegende Sicherheit hängt nicht von der komplexesten Software des Systems ab.
- Klare Aufgabentrennung zwischen grundlegenden und übergeordneten Sicherheitsfunktionen.

## Nachteile und Anforderungen

- Sensoren, die einen Failsafe auslösen, etwa für Leckage, Energiezustand und Tiefe, müssen direkt vom Low-Level-System ausgewertet werden können. Andernfalls hinge der Failsafe doch wieder vom High-Level-System ab.
- Ein reines Lebenszeichen des High-Level-Rechners belegt nicht, dass gültige Bewegungsvorgaben erzeugt werden. Die Überwachung muss daher auch das Ausbleiben gültiger Bewegungsvorgaben erkennen.
- Die Reaktionen des Failsafe müssen auf die leicht positive Tarierung abgestimmt sein, durch die die Plattform bei abgeschalteten Thrustern selbstständig aufsteigt (siehe Systemarchitektur, Abschnitt 8.2).
- Die Failsafe-Funktionen sind vor dem ersten autonomen Betrieb gezielt zu testen, beispielsweise durch absichtliches Abschalten des High-Level-Rechners.

## Offene Punkte

- Konkrete Reaktionen und Zeitgrenzen je Auslöser
- Zusammenspiel mit den übergeordneten Sicherheitsfunktionen des High-Level-Systems
