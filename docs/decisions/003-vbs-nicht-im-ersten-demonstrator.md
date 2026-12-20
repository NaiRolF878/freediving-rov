# ADR 003 – Kein Variable Buoyancy System im ersten Demonstrator

## Status

Angenommen

---

# Kontext

Für die Plattform ist ein Variable Buoyancy System (VBS) vorgesehen. Es soll den Auftrieb gezielt verändern und dadurch ruhigere und energieeffizientere Tiefenänderungen ermöglichen. Der bisherige Konzeptansatz sieht eine zentrale Blase im Heckbereich mit Wasser als Arbeitsmedium und einer Volumenänderung von etwa 300 ml vor (siehe [VBS-Konzept](../mechanics/vbs_concept.md)).

Der erste Meilenstein des Projekts ist ein Unterwasserdemonstrator, der in einer kontrollierten Umgebung, beispielsweise einem Becken, in drei Stufen entwickelt wird.

Zu entscheiden war, ob das VBS bereits Bestandteil dieses ersten Demonstrators sein soll.

Die Entscheidung wurde bereits in einer frühen Projektphase getroffen und wird hier nachträglich als ADR dokumentiert.

---

# Betrachtete Alternativen

1. **VBS im ersten Demonstrator:** Tiefenänderungen über VBS und vertikale Thruster.
2. **Kein VBS im ersten Demonstrator:** Tiefenänderungen ausschließlich über die vertikalen Thruster, Lagestabilität durch die passive Stabilität.

---

# Entscheidung

Das VBS ist nicht Bestandteil des ersten Demonstrators. Tiefenänderungen erfolgen ausschließlich über die vertikalen Thruster. Die Lage der Plattform wird durch die passive Stabilität unterstützt.

Das VBS soll als spätere Erweiterung modular integrierbar bleiben.

---

# Begründung

**Zusätzlicher Entwicklungsaufwand und zusätzliche Risiken:** Das VBS bringt eigene technische Herausforderungen mit, die unabhängig von den Kernfunktionen des Demonstrators gelöst werden müssten:

- mechanische Komplexität
- Dichtigkeit
- Druckbeständigkeit
- Pumpensystem
- Regelungsstrategie

**Fokus auf die Kernfunktionen:** Der erste Demonstrator soll Wahrnehmung, Tracking und autonomes Folgen nachweisen. Das VBS ist dafür nicht erforderlich, da die vertikalen Thruster die Tiefenänderungen übernehmen können.

**Schrittweise Validierung:** Nach dem Projektgrundsatz werden Komponenten einzeln validiert, bevor sie integriert werden. Ohne VBS lassen sich Fehler in Tracking, Regelung und Antrieb eindeutiger zuordnen.

**Geringer Nutzen im Becken:** Die Vorteile des VBS kommen vor allem bei größeren und länger andauernden Tiefenänderungen zum Tragen. In einem Becken mit geringer Wassertiefe ist der zu erwartende Nutzen gering.

---

# Konsequenzen

## Vorteile

- geringerer Entwicklungsaufwand für den ersten Demonstrator
- weniger Fehlerquellen bei der Validierung von Tracking und Regelung
- einfachere Mechanik und Abdichtung

## Nachteile

- Die vertikalen Thruster müssen den Auftriebsüberschuss der leicht positiven Tarierung dauerhaft ausgleichen. Das erhöht Energiebedarf und Geräuschentwicklung.
- Die Vorteile des VBS für ruhige Tiefenänderungen und Videoaufnahmen stehen im ersten Demonstrator nicht zur Verfügung.
- Bauraum und Schnittstellen für eine spätere Integration müssen bereits bei der mechanischen Auslegung berücksichtigt werden.

## Anforderungen an die spätere Integration

- Das VBS muss im Fehlerfall in einen Zustand mit positivem Auftrieb übergehen (siehe [Systemarchitektur](../architecture/system_architecture.md), Abschnitt 8.2).
- Die Aufgabenverteilung zwischen VBS und vertikalen Thrustern ist durch Versuche zu ermitteln.
