# Variable Buoyancy System (VBS)

## Ziel

Entwicklung eines variablen Auftriebssystems zur präzisen und energieeffizienten Tiefenkontrolle.

---

# Motivation

Ein rein thrusterbasiertes System erzeugt:

- höhere Geräuschentwicklung
- stärkere Turbulenzen
- höheren Energieverbrauch

Das VBS soll diese Nachteile reduzieren.

---

# Grundprinzip

Das System verändert aktiv das verdrängte Volumen des ROV.

Dadurch kann:

- positiver Auftrieb
- neutraler Auftrieb
- negativer Auftrieb

erzeugt werden.

---

# Geplantes Konzept

## Aufbau

- zentrales Bladder-System
- Position im Heckbereich
- wassergefülltes System
- kontrollierte Volumenänderung

---

# Geplante Parameter

## Zielvolumen

Ca. 300 ml Volumenänderung.

---

# Betriebsmodi

## Aufsteigen

- Volumen erhöhen
- Auftrieb steigt
- reduzierte Thrusterunterstützung

---

## Absteigen

- Volumen reduzieren
- Auftrieb sinkt

---

## Schweben

- neutraler Auftrieb
- minimale Thrusterkorrekturen

---

# Vorteile

## Energieeffizienz

Reduzierte Dauerlast der vertikalen Thruster.

---

## Geräuschreduktion

Weniger Thrusteraktivität führt zu leiseren Bewegungen.

---

## Filmqualität

Sanftere Tiefenänderungen verbessern die Stabilität der Videoaufnahmen.

---

# Integration ins Gesamtsystem

## Erster Demonstrator

Das VBS ist nicht Bestandteil des ersten Demonstrators, siehe [ADR 003](../decisions/003-vbs-nicht-im-ersten-demonstrator.md).

---

## Spätere Integration

Das VBS soll modular integrierbar bleiben.

Geplante Regelstrategie:

- VBS = langsame Tiefenkorrektur
- vertikale Thruster = schnelle Feinregelung

---

# Herausforderungen

- mechanische Komplexität
- Dichtigkeit
- Druckbeständigkeit
- Pumpensystem
- Regelungsstrategie

---

# Langfristige Vision

Das VBS ist ein zentraler Schritt in Richtung:

- energieeffizientes AUV
- leises Filmverhalten
- hochstabile Unterwasserplattform
