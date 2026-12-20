# Systemarchitektur

> **Hinweis:** Die Kapitel 1 und 2 sind noch nicht ausgearbeitet und folgen in einem separaten Schritt.

## 3. High-Level-System

Das High-Level-System bildet die übergeordnete Steuerungs- und Verarbeitungsebene der autonomen Unterwasserplattform. Es verarbeitet die verfügbaren Sensor- und Kameradaten, erkennt und verfolgt den Taucher und leitet daraus die erforderlichen Bewegungsziele ab.

Darüber hinaus übernimmt es die Missionslogik, die Umgebungswahrnehmung sowie übergeordnete Sicherheitsfunktionen. Die direkte Umsetzung der Bewegungsvorgaben und die Ansteuerung des Antriebssystems liegen dagegen im Verantwortungsbereich des Low-Level-Systems.

### 3.1 Aufgabe und Abgrenzung

Das High-Level-System übernimmt die übergeordnete Entscheidungsfindung und bestimmt, welches Verhalten die Unterwasserplattform in der jeweiligen Betriebssituation ausführen soll.

Zu den zentralen Aufgaben gehören:

- Erfassung und Verarbeitung von Kamera- und Sensordaten
- Erkennung und Verfolgung des Tauchers
- Bestimmung der relativen Position und Bewegungsrichtung des Tauchers
- Abschätzung der Entfernung zum Taucher
- Ausführung der Missions- und Aufnahmelogik
- Planung geeigneter Bewegungsziele
- Auswertung von Umgebungsinformationen zur Hinderniserkennung
- Überwachung des Systemzustands und übergeordnete Sicherheitsfunktionen
- Kommunikation mit der Benutzeroberfläche und Verwaltung relevanter Systemdaten

Die Aufgabenverteilung zwischen High-Level und Low-Level ist dabei klar abgegrenzt:

Das High-Level-System bestimmt das gewünschte Verhalten und gibt entsprechende Positions- und Bewegungsvorgaben vor. Das Low-Level-System setzt diese Vorgaben durch die erforderliche Regelung und Ansteuerung der Aktoren um.

Die autonome Funktionalität soll dabei nicht von einer dauerhaft bestehenden Verbindung zur Benutzeroberfläche oder einer externen Kommunikationsverbindung abhängig sein.

### 3.2 Hardwarekonzept

Für die Verarbeitung der rechenintensiven Aufgaben wird eine leistungsfähige zentrale Recheneinheit vorgesehen. Diese übernimmt insbesondere Computer Vision, Tracking, Positionsbestimmung, Missionslogik und Bewegungsplanung.

Als mögliche Plattform kommt beispielsweise ein NVIDIA Jetson Orin Nano infrage. Die konkrete Hardwareauswahl ist jedoch noch offen und soll im weiteren Entwicklungsverlauf anhand folgender Kriterien bewertet werden:

- Rechenleistung für Bildverarbeitung und KI-Anwendungen
- Energieverbrauch und Wärmeentwicklung
- Verfügbare Schnittstellen
- Baugröße und Integrationsaufwand
- Kosten und Erweiterbarkeit

Als vorläufiges Architekturkonzept wird eine Aufteilung auf zwei Recheneinheiten betrachtet:

**Hauptrechner**

Mögliche Plattform: NVIDIA Jetson oder vergleichbare Recheneinheit.

Aufgaben:
- Computer Vision und Bildverarbeitung
- Tauchererkennung und Tracking
- Positionsbestimmung und Sensorverarbeitung
- Missions- und Bewegungslogik
- Bewegungsplanung und Vorgabe der Sollwerte

**Zusätzliche Recheneinheit**

Mögliche Plattform: Raspberry Pi.

Aufgaben:
- Kommunikation mit der Benutzeroberfläche
- Verwaltung externer Kommunikationsverbindungen
- Systemmanagement und Diagnose
- Koordination von Software- und Firmware-Updates

Diese Aufteilung ist zunächst eine Architekturüberlegung und keine abschließende Hardwareentscheidung. Im weiteren Entwicklungsverlauf ist zu prüfen, ob eine zusätzliche Recheneinheit tatsächlich erforderlich ist oder die Kommunikations- und Verwaltungsaufgaben ebenfalls vom Hauptrechner übernommen werden können.

Eine wesentliche Anforderung ist dabei die funktionale Unabhängigkeit der autonomen Steuerung: Ein Ausfall der zusätzlichen Recheneinheit darf die autonomen Kernfunktionen des Hauptrechners nicht unterbrechen.

Die konkrete Auswahl und Aufgabenverteilung der Recheneinheiten wird im Zuge der Systementwicklung weiter spezifiziert.

### 3.3 Wahrnehmung und Tracking

Die Wahrnehmung des Tauchers bildet eine zentrale Grundlage für den autonomen Betrieb der Plattform.

Das System soll den Taucher anhand verfügbarer Kamera- und Sensordaten erkennen und dessen relative Position zur Unterwasserplattform bestimmen.

Hierzu gehören insbesondere:

- Erkennung des Tauchers
- Bestimmung der relativen Position und Bewegungsrichtung
- Abschätzung der Entfernung
- Verfolgung des Tauchers über mehrere aufeinanderfolgende Messungen
- Verarbeitung zusätzlicher Informationen zur Unterstützung der Positionsbestimmung

Für die Tauchererkennung wird eine dedizierte Tracking-Kamera verwendet. Diese ist auf die Anforderungen der Bildverarbeitung und nicht auf die Erstellung hochwertiger Videoaufnahmen ausgelegt.

Als ergänzende Informationsquelle wird ein Beacon-System betrachtet. Die Kombination aus Kamera und Beacon stellt derzeit eine bevorzugte Entwicklungsrichtung dar, sofern sich eine technisch geeignete Umsetzung realisieren lässt.

Ein visueller Marker ist für den ersten Demonstrator als Ausweichlösung vorgesehen. Die Entwicklungsreihenfolge der Tracking-Funktionen ist im Projektstatus beschrieben.

Die konkrete Tracking-Technologie und deren Zusammenspiel bleiben zunächst offen.

**Kamerasystem**

Die Bildverarbeitung und die eigentliche Videoaufzeichnung werden durch zwei getrennte Kamerasysteme realisiert:

**Tracking-Kamera**
- Raspberry Pi Camera Module
- Nutzung für Computer Vision und Tauchertracking
- Bereitstellung der Bilddaten für die Wahrnehmung und Positionsbestimmung

**Videokamera**
- DJI Osmo Action 6
- Hochwertige Videoaufzeichnung
- Eigenständige Aufzeichnung unabhängig von der Tracking-Verarbeitung

Die Trennung ermöglicht eine gezielte Optimierung beider Kamerasysteme für ihre jeweilige Aufgabe. Die Videoaufzeichnung soll nicht von der Funktionsfähigkeit der Tracking-Software abhängig sein.

### 3.4 Missions- und Bewegungslogik

Die Missionslogik bestimmt das übergeordnete Verhalten der Plattform abhängig von der gewählten Betriebsart und der aktuellen Situation.

Dazu gehören insbesondere die unterschiedlichen Aufnahmemodi:

- Freediving – Deep Dive
- Freediving – Streckentauchen
- Spaßmodus – Freediving und Scuba

Die gewählte Betriebsart beeinflusst unter anderem die gewünschte relative Position und Entfernung zum Taucher sowie das angestrebte Bewegungsverhalten der Plattform.

Aus den Tracking-Daten und der Missionslogik leitet das High-Level-System geeignete Positions- und Bewegungsvorgaben ab.

Dabei wird zwischen dem gewünschten Zielzustand und dessen Umsetzung unterschieden:

- **Zielvorgabe:** Welche relative Position soll die Plattform zum Taucher einnehmen?
- **Bewegungsvorgabe:** Welche Bewegung ist erforderlich, um diese Position zu erreichen oder beizubehalten?
- **Regelung und Ansteuerung:** Umsetzung der Bewegung durch das Low-Level-System.

Die konkrete Bewegungsplanung und die Übergabe der Sollwerte an das Low-Level-System werden im weiteren Entwicklungsverlauf spezifiziert.

### 3.5 Umgebungswahrnehmung und Sicherheit

Neben der Taucherverfolgung muss die Plattform ihre unmittelbare Umgebung erfassen können, um Hindernisse zu erkennen und Kollisionen zu vermeiden.

Hierzu sollen zusätzliche Sensorinformationen ausgewertet werden. Insbesondere Sonar wird als mögliche Grundlage für die Umgebungswahrnehmung betrachtet.

Das High-Level-System übernimmt dabei die Auswertung der verfügbaren Umgebungsinformationen und berücksichtigt erkannte Hindernisse bei der Bewegungsplanung.

Die Sicherheitslogik muss insbesondere folgende Situationen berücksichtigen:

- Verlust des erkannten Tauchers
- Hindernisse im Bewegungsbereich
- Abweichungen vom erwarteten Systemzustand
- Ausfall einzelner Komponenten oder Kommunikationsverbindungen

Bei einem Verlust des Tauchers soll das System zunächst eine definierte Wiedererkennungsstrategie verfolgen. Bleibt der Taucher über einen festzulegenden Zeitraum unauffindbar, muss eine geeignete Sicherheitsroutine eingeleitet werden.

Die Kollisionsvermeidung hat dabei grundsätzlich Vorrang vor der gewünschten Kameraposition und der Aufnahmefunktion.

Die konkrete Ausgestaltung der Sicherheitszustände und die Zusammenarbeit mit dem Low-Level-System werden im weiteren Verlauf der Architekturentwicklung festgelegt.

### 3.6 Kommunikation und Datenverwaltung

Das High-Level-System stellt die Kommunikation zwischen den internen Systemkomponenten, der Benutzeroberfläche und externen Schnittstellen sicher.

Für die Kommunikation mit der Oberfläche ist eine mobile Anwendung vorgesehen. Über diese sollen unter anderem Betriebszustände angezeigt und ausgewählte Funktionen gesteuert werden können.

Für die Verbindung zur Oberfläche werden unterschiedliche Kommunikationswege betrachtet:

**Kabelgebundene Verbindung (Tether)**

Eine kabelgebundene Verbindung soll auch während des Unterwasserbetriebs genutzt werden können. Sie kann insbesondere folgende Funktionen unterstützen:

- Übertragung von Live-Bilddaten
- Steuerungs- und Statusinformationen
- Diagnose und Wartung
- Datenübertragung und Software-Updates

Die konkrete Übertragungstechnik ist noch offen. Ethernet stellt hierfür eine mögliche Lösung dar.

**Drahtlose Verbindung**

Für die Kommunikation an der Wasseroberfläche werden WLAN und Mobilfunk betrachtet. Als Mobilfunkstandard kommen LTE/4G und gegebenenfalls 5G infrage.

Da WLAN und Mobilfunk unter Wasser nicht regulär zur Verfügung stehen, muss die entsprechende Antennentechnik für den Betrieb an der Wasseroberfläche ausgelegt werden. Eine möglichst integrierte Positionierung der Antenne ist bereits bei der mechanischen Gestaltung der Plattform zu berücksichtigen.

Eine bestehende Verbindung zur Benutzeroberfläche ist keine Voraussetzung für den autonomen Betrieb. Die Plattform muss ihre autonomen Funktionen auch bei unterbrochener Funk- oder Kabelverbindung selbstständig fortführen können.

**Datenverwaltung und Updates**

Das High-Level-System soll relevante Betriebs- und Missionsdaten erfassen und für Diagnose- und Auswertungszwecke bereitstellen. Dazu gehören insbesondere:

- Tracking- und Positionsdaten
- Sensorinformationen
- Systemzustände und Fehlermeldungen
- Missions- und Betriebsdaten

Die eigentliche Videoaufzeichnung erfolgt unabhängig davon durch die DJI Osmo Action 6.

Software- und Firmware-Updates sollen perspektivisch über die verfügbaren Kommunikationsschnittstellen ermöglicht werden. Eine zusätzliche Recheneinheit kann dabei die Koordination und Verwaltung der Updates übernehmen.

Die Installation von Updates muss in einem geeigneten Systemzustand erfolgen. Die konkrete Update- und Kommunikationsarchitektur ist noch festzulegen.

### 3.7 Softwarearchitektur

Als Grundlage für die übergeordnete Softwarearchitektur ist ROS 2 vorgesehen.

Die Software soll modular aufgebaut werden, sodass einzelne Funktionen unabhängig entwickelt, getestet und erweitert werden können.

Zu den vorgesehenen Funktionsbereichen gehören:

- Kamera- und Sensorverarbeitung
- Tauchererkennung und Tracking
- Positionsbestimmung
- Missions- und Bewegungslogik
- Umgebungswahrnehmung
- Sicherheitsfunktionen
- Kommunikation und Systemmanagement

Die konkrete Aufteilung in ROS-2-Nodes, deren Schnittstellen und die Kommunikation mit dem Low-Level-System werden im weiteren Entwicklungsverlauf festgelegt.

Die Architektur soll eine schrittweise Entwicklung und Validierung ermöglichen. Einzelne Funktionen sollen zunächst unabhängig getestet und anschließend schrittweise in das Gesamtsystem integriert werden.

Simulationen und aufgezeichnete Sensordaten können ergänzend genutzt werden, um Funktionen bereits vor der vollständigen Integration an der realen Plattform zu überprüfen.

---

## 4. Low-Level-System

Das Low-Level-System bildet die hardwarenahe Steuerungs- und Regelungsebene der Unterwasserplattform. Es setzt die vom High-Level-System vorgegebenen Bewegungsziele unmittelbar um.

Zu den vorgesehenen Aufgaben gehören:

- Echtzeitnahe Verarbeitung der für die Regelung relevanten Sensordaten
- Lagestabilisierung und Tiefenregelung
- Regelung der Fahrzeugbewegung
- Ansteuerung der Thruster
- Überwachung der angeschlossenen Sensoren und Aktoren
- Ausführung der grundlegenden Sicherheitsfunktionen (siehe Abschnitt 4.2)

Die konkrete Schnittstelle zwischen High-Level- und Low-Level-System wird im weiteren Entwicklungsverlauf spezifiziert.

### 4.1 Firmware- und Hardwarebasis

Für das Low-Level-System wird derzeit bevorzugt die Open-Source-Firmware ArduSub auf einer Pixhawk-kompatiblen Steuerplatine betrachtet. Eine Festlegung ist noch nicht erfolgt.

Gründe für diese Präferenz:

- ArduSub ist eine etablierte Firmware für Unterwasserfahrzeuge und stellt grundlegende Funktionen wie Lagestabilisierung, Tiefenregelung, Thrusteransteuerung und Failsafe-Funktionen bereits bereit.
- ArduSub unterstützt eine Thrusterkonfiguration mit vier horizontal schräg angeordneten und zwei vertikalen Thrustern, die der vorgesehenen Antriebskonfiguration (Kapitel 7) entspricht.
- Der Einsatz entspricht dem Projektgrundsatz, auf bewährte Komponenten zurückzugreifen, sofern eine Eigenentwicklung keinen unmittelbaren Mehrwert bietet.

Vor einer Festlegung ist insbesondere zu prüfen:

- ob das High-Level-System auf realer Hardware zuverlässig Bewegungsvorgaben an ArduSub übergeben kann,
- ob die vorhandenen Failsafe-Funktionen die Anforderungen aus Abschnitt 4.2 abdecken,
- welche Erweiterungsmöglichkeiten auf der gewählten Steuerplatine zur Verfügung stehen.

Reicht der Funktionsumfang nicht aus, soll ArduSub zunächst über die vorhandenen Konfigurations- und Erweiterungsmöglichkeiten angepasst werden. Eine eigene, angepasste Firmware-Variante auf Basis von ArduSub ist als nachrangige Option vorgesehen.

### 4.2 Grundlegende Sicherheitsfunktionen (Failsafe)

Das Low-Level-System muss unabhängig vom High-Level-System einen sicheren Fahrzeugzustand herstellen können (siehe [ADR 004](../decisions/004-failsafe-im-low-level-system.md)).

Hintergrund: Das High-Level-System läuft auf einem Einplatinenrechner mit umfangreicher Software, unter anderem Computer Vision und ROS 2. Ein Ausfall oder Hängenbleiben dieser Ebene darf nicht dazu führen, dass zuletzt empfangene Bewegungsvorgaben unkontrolliert weiter ausgeführt werden.

Mögliche Auslöser, die zu spezifizieren sind:

- Ausfall des High-Level-Systems beziehungsweise Ausbleiben gültiger Bewegungsvorgaben
- Wassereintritt in das Druckgehäuse
- Kritischer Energiezustand
- Überschreiten einer zulässigen Tiefe
- Unzuverlässige Lageschätzung

Dabei ist zu berücksichtigen, dass ein reines Lebenszeichen des High-Level-Rechners nicht belegt, dass auch gültige Bewegungsvorgaben erzeugt werden.

Die konkreten Reaktionen, Zeitgrenzen und das Zusammenspiel mit den übergeordneten Sicherheitsfunktionen des High-Level-Systems (Abschnitt 3.5) werden im weiteren Entwicklungsverlauf festgelegt.

## 5. Sensorsysteme

Die Sensorik stellt die Messdaten für Zustandsbestimmung, Regelung, Umgebungswahrnehmung und Systemüberwachung bereit.

Bisher vorgesehene beziehungsweise zu untersuchende Sensoren:

**Fahrzeugzustand**

- **IMU:** Erfassung von Beschleunigungen und Drehraten zur Bestimmung von Bewegung und Orientierung der Plattform.
- **Drucksensor:** Bestimmung der aktuellen Tauchtiefe über den Umgebungsdruck.

**Umgebungswahrnehmung**

- **Sonar:** Umgebungswahrnehmung und Hinderniserkennung (siehe Abschnitt 3.5).

**Systemüberwachung**

- **Leckagesensor:** Erkennung von Wassereintritt in das Druckgehäuse.
- **Gehäuseinnendruck:** Überwachung des Drucks im Gehäuse (zu untersuchen).

**Positionsreferenz an der Oberfläche**

- **GPS:** Erfassung einer Positionsreferenz an der Wasseroberfläche. GPS ist nicht als Unterwasser-Positionssystem vorgesehen.

Tracking-Kamera, Videokamera und ein mögliches Beacon-System sind in Abschnitt 3.3 beschrieben.

Die konkrete Sensorauswahl, Messbereiche, Genauigkeiten und die Einbindung in die Steuerungsarchitektur sind noch festzulegen.

## 6. Beleuchtung

Die funktionale Aufteilung des Kamerasystems ist in Abschnitt 3.3 beschrieben. Dieses Kapitel behandelt die Beleuchtung.

Vorgesehen ist ein gemeinsames LED-System für Video- und Tracking-Kamera.

Eine versetzte Anordnung der Lichtquellen relativ zu den Kameras soll Rückstreuungen an Schwebstoffen im Wasser (Backscatter) reduzieren.

Die Beleuchtung beeinflusst sowohl die Videoaufzeichnung als auch die Bildverarbeitung der Tracking-Kamera. Wie Beleuchtung und Belichtung beider Kameras aufeinander abgestimmt werden, ist noch offen.

Anzahl, Leistung, Ausrichtung und Positionierung der LEDs sind noch zu bestimmen.

## 7. Antriebssystem

Für die Bewegung der Plattform ist derzeit eine Konfiguration mit sechs Thrustern vorgesehen.

### 7.1 Horizontale Thruster

Vier horizontal angeordnete Thruster in einer X-Konfiguration.

Vorgesehene Bewegungsfunktionen:

- Vorwärts- und Rückwärtsbewegung
- Seitwärtsbewegung
- Rotation um die Hochachse

### 7.2 Vertikale Thruster

Zwei vertikal angeordnete Thruster.

Vorgesehene Bewegungsfunktionen:

- Auf- und Abwärtsbewegung
- Tiefenregelung
- Lagekorrektur um eine Drehachse

Mit zwei vertikalen Thrustern kann neben der Vertikalbewegung nur eine Drehachse aktiv geregelt werden: je nach Anordnung das Rollen (links/rechts) oder das Nicken (vorne/hinten). Die andere Achse wird durch die passive Stabilität (Abschnitt 8.1) stabilisiert. Die Anordnung ist noch festzulegen.

Für die Thruster werden derzeit Komponenten von Blue Robotics bevorzugt betrachtet. Eine Festlegung ist noch nicht erfolgt.

Die sechs Thruster bilden den derzeitigen Konzeptstand. Auslegung, Positionierung, Leistungsdimensionierung und Ansteuerung sind noch zu validieren.

## 8. Stabilitätskonzept, Tarierung und Variable Buoyancy System (VBS)

### 8.1 Passive Stabilität

Die Plattform soll bereits durch ihre mechanische Auslegung eine möglichst hohe passive Stabilität aufweisen.

Dazu ist vorgesehen, den Schwerpunkt unterhalb des Auftriebsschwerpunkts anzuordnen. Dadurch entsteht ein rückstellendes Moment bei Lageänderungen.

Ziel ist eine stabile Plattform mit möglichst geringem Regelungsaufwand für die Lagestabilisierung.

### 8.2 Tarierung

Die Plattform soll leicht positiv tariert sein. Bei einem Ausfall der Antriebe oder der Energieversorgung soll sie dadurch selbstständig zur Wasseroberfläche aufsteigen.

Der positive Auftrieb muss im gesamten Einsatzbereich erhalten bleiben. Maßgeblich sind die maximale Einsatztiefe und die Wasserdichte des Einsatzgewässers. Eine in Süßwasser eingestellte Tarierung ist in Salzwasser deutlich positiver und muss daher je Einsatzgewässer angepasst werden.

Der Auftriebsüberschuss soll so gering wie möglich sein, da er von den vertikalen Thrustern dauerhaft ausgeglichen werden muss. Dies erhöht Energiebedarf und Geräuschentwicklung, insbesondere bei längerem Halten einer konstanten Tiefe. Die Höhe des Auftriebsüberschusses ist noch festzulegen.

Ein späteres VBS (Abschnitt 8.3) kann diesen Zielkonflikt verringern, indem es den Auftrieb in der Arbeitstiefe angleicht. Voraussetzung ist, dass das VBS im Fehlerfall in einen Zustand mit positivem Auftrieb übergeht.

### 8.3 Variable Buoyancy System (VBS)

Für spätere Entwicklungsstufen ist ein Variable Buoyancy System (VBS) vorgesehen. Es soll den Auftrieb gezielt verändern und dadurch ruhigere und energieeffizientere Tiefenänderungen ermöglichen.

Bisheriger, noch nicht validierter Konzeptansatz: eine zentrale Blase im Heckbereich mit Wasser als Arbeitsmedium und einer Volumenänderung von etwa 300 ml.

Das VBS ist nicht Bestandteil des ersten Demonstrators (siehe [ADR 003](../decisions/003-vbs-nicht-im-ersten-demonstrator.md)). Dort erfolgen Tiefenänderungen ausschließlich über die vertikalen Thruster. Eine spätere Kombination von VBS (langsame Auftriebsänderungen) und vertikalen Thrustern (dynamische Korrekturen) ist zu untersuchen.

Details: [VBS-Konzept](../mechanics/vbs_concept.md)

## 9. Weiterentwicklung

Mögliche Erweiterungen nach dem ersten Demonstrator, darunter das VBS, weiterentwickeltes Tauchertracking und erweiterte Umgebungswahrnehmung, sind in der [Projekt-Roadmap](../../ROADMAP.md) (Phase 6) beschrieben. Sie werden auf Grundlage der Ergebnisse der Demonstratorstufen priorisiert.
