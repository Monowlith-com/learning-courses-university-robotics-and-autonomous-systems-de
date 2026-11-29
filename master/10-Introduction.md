---
document_id: "university_robotics_and_autonomous_systems_de:introduction"
series_id: "university_robotics_and_autonomous_systems_de:_index"
series_part: 1
document_version: "0.1.1"
created: "2026-11-26"
updated: "2026-11-29"
title: "Einführung – Robotik und autonome Systeme"
author: "Stephan Kühn"
document_type: "Begleitmaterial"
project_name: "Learning Courses"
course: "Robotik und autonome Systeme"
language: "de"
group: "Begleitmaterial"
study_level: "Universität"
study_role: "Facheinstieg"
categories: ["Bildung/Lernkurse", "Universität/Robotik und autonome Systeme"]
keywords: ["Robotik und autonome Systeme", "Einführung", "Robotik und autonome Systeme"]
website: "https://monowlith.com"
github: "https://github.com/monowlith-com/learning-courses-university-robotics-and-autonomous-systems-de"
license: "CC BY-NC-SA 4.0 International"
---
# Einführung – Robotik und autonome Systeme {#einfuehrung}

## Von der Maschine zum handelnden System {#S1}

Ein Roboter ist mehr als ein Motor mit einer beweglichen Mechanik. Seine Aufgabe entsteht aus dem Zusammenspiel physischer Bauteile, elektrischer Energie, Messung, Berechnung und Bewegung. Ein Transportroboter soll beispielsweise ein Paket an einen bestimmten Ort bringen. Dazu muss das System nicht nur fahren können, sondern auch erkennen, wo es sich befindet, welche Wege verfügbar sind und wann eine Bewegung unterbrochen werden muss. Die Robotik untersucht, wie diese einzelnen Funktionen gemeinsam ein überprüfbares technisches System ergeben. Autonome Systeme wählen innerhalb vorgegebener Ziele Handlungen anhand verfügbarer Informationen; sie sind nicht notwendig Roboter, etwa wenn ein System ausschließlich digitale Prozesse steuert. Umgekehrt muss ein Roboter nicht autonom sein.

## Warum Robotik und Autonomie wichtig sind {#S6}

Roboter können körperlich belastende, gefährliche oder häufig wiederkehrende Aufgaben übernehmen. In der Forschung helfen sie, unzugängliche Umgebungen zu untersuchen. Autonomie ist insbesondere dann relevant, wenn eine Person nicht jede Bewegung einzeln vorgeben kann. Verlässlichkeit, Energiebedarf und das Zusammenspiel mit Menschen entscheiden mit darüber, ob ein Einsatz tatsächlich nützlich ist.

## Von Industrierobotern zur mobilen Autonomie {#S7}

Die Entwicklung des Fachgebiets verbindet die Geschichte der Mechanisierung und industriellen Automatisierung mit der Entwicklung digitaler Rechner, Sensoren und Regelungsverfahren. In der industriellen Fertigung wurden wiederholbare Bewegungen zu einem wichtigen Anwendungsfall. Heute beschäftigen sich Forschende und Ingenieure ebenso mit beweglichen Plattformen, Greifern, Assistenzsystemen und Robotern für schwer zugängliche Umgebungen. In vielen dieser Aufgaben ist die Umgebung nicht vollständig vorhersehbar. Das macht die Verarbeitung von Informationen ebenso wichtig wie die Konstruktion der Mechanik. Der 1961 bei General Motors eingesetzte Unimate steht für die frühe programmierbare Industrieautomation. Das SRI-Forschungsprojekt Shakey (1966–1972) verband mobile Bewegung mit Wahrnehmung und Planung. Beide Beispiele zeigen unterschiedliche Entwicklungsrichtungen: reproduzierbare Bewegungsabläufe und situationsabhängiges Handeln.

## Zentrale Fragen: Wahrnehmen, Entscheiden, Handeln {#S8}

Autonomie erweitert diese Betrachtung um die Wahl geeigneter Handlungen innerhalb eines festgelegten Auftrags. Sie ist keine allgemeine menschliche Urteilsfähigkeit. Ein autonomes System kann etwa entscheiden, einen anderen Weg zu wählen, wenn ein Hindernis erkannt wird. Seine Entscheidung bleibt jedoch von der verfügbaren Information, den zugelassenen Handlungen und den angenommenen Grenzen der Umgebung abhängig. Unvollständige oder verspätete Messwerte können die Qualität einer Entscheidung beeinträchtigen. Wie lässt sich die eigene Position trotz Messfehlern bestimmen? Welche Bewegungen sind physikalisch möglich, welche führen kollisionsfrei zum Ziel, und wann muss das System anhalten oder Hilfe anfordern?

## Grundlagen und Teilgebiete {#S9}

Die Kinematik beschreibt geometrische Zusammenhänge zwischen Gelenken und der Lage eines Werkzeugs; die Dynamik verknüpft Kräfte und Bewegungen. Wahrnehmung und Zustandsschätzung verbinden Sensordaten mit einem Modell des Systems. Bewegungsplanung sucht zulässige Wege oder zeitliche Bewegungsabläufe, während Regelung den tatsächlichen Verlauf beeinflusst. Aufgabenplanung entscheidet, welche Teilhandlungen zur Erfüllung eines Auftrags erforderlich sind. Diese Ebenen hängen über Schnittstellen zusammen.

## Wie ein Roboter seine Aufgabe erfüllt {#S2}

Ein Sensor erfasst einen Teil des Zustands der Maschine oder ihrer Umgebung. Ein Rechner verarbeitet diese Messwerte und bestimmt Kommandos für die Antriebe. Die Antriebe wirken auf die Mechanik, deren Bewegung wiederum gemessen werden kann. Diese Rückführung erlaubt es, Abweichungen zwischen gewünschtem und beobachtetem Verhalten zu berücksichtigen. Ein Roboterarm benötigt beispielsweise andere Regelungsziele, wenn er einem Bewegungsweg folgt, als wenn er einen Gegenstand mit einer bestimmten Kraft berühren soll. Das Lehrbuch Modern Robotics beschreibt diese verschiedenen Ziele und das zugehörige elektromechanische Blockmodell. Modelle, Simulationen und Versuche ergänzen einander: Ein geplanter Weg wird etwa anhand realer Positionsmessungen überprüft. Reproduzierbare Messbedingungen und dokumentierte Abweichungen erlauben den Vergleich von Verfahren.

## Anwendungen und Grenzen {#S3}

In Produktionsanlagen stehen häufig Wiederholbarkeit, Genauigkeit und zuverlässige Übergaben im Vordergrund. Mobile Roboter in Lagern benötigen zusätzlich Karten, Orientierung und Koordination. Assistenzrobotik stellt besondere Anforderungen an die Interaktion mit Menschen. Unterwasser- und Weltraumsysteme müssen mit schwierigen Kommunikationsbedingungen und begrenzter Energie umgehen. Bei laufenden oder fliegenden Robotern ist zudem nicht jede Bewegung unmittelbar durch einen einzelnen Antrieb steuerbar. Die MIT-Lehrunterlagen Underactuated Robotics zeigen, warum solche physikalischen Beschränkungen besondere Modellierungs- und Regelungsaufgaben verursachen.

## Verbindungen zu anderen Disziplinen {#S10}

Maschinenbau liefert den mechanischen Aufbau und die Dynamik; Elektrotechnik und Sensorik ermöglichen Antrieb, Messung und Energieversorgung. Die Informatik trägt Algorithmen, Softwarearchitekturen und Datenverarbeitung bei. Mathematik verbindet Modellierung, Optimierung und Wahrscheinlichkeitsrechnung. Mensch-Technik-Interaktion und Sicherheitsingenieurwesen untersuchen die Nutzung und Risiken des Gesamtsystems, nicht nur einzelne Algorithmen.

## Aktuelle Herausforderung: messbare Zuverlässigkeit {#S11}

Die zentrale Frage ist nicht allein, ob ein Verfahren unter idealen Bedingungen funktioniert. Wichtig sind auch seine Annahmen, die Qualität der Messungen und das Verhalten bei Störungen. Ein anschaulicher Simulationserfolg beweist beispielsweise nicht, dass eine reale Maschine unter allen Betriebsbedingungen sicher ist. Technische Verantwortung verlangt, die Grenzen einer Untersuchung zu benennen und Beobachtungen mit überprüfbaren Kriterien zu verknüpfen. Besonders anspruchsvoll sind mobile Manipulatoren, die während der Bewegung einer Plattform ein Werkzeug relativ zu einem Ziel positionieren sollen. NIST untersucht hierfür Messverfahren und standardisierte Tests unter veränderlichen Umgebungsbedingungen. Eine gemessene Positionsabweichung unter definierten Bedingungen liefert einen begrenzten Leistungsnachweis, keine allgemeine Sicherheitsgarantie.

## Ausblick: überprüfbare autonome Systeme {#S4}

Entscheidend ist, die Zusammenhänge selbst erklären und Modelle eigenständig überprüfen zu können. Wer eine Rechnung oder Simulation erstellt, sollte auch begründen können, welche Größen gemessen werden, welche Voraussetzungen gelten und welche Schlussfolgerungen aus dem Ergebnis zulässig sind. Diese Fähigkeiten sind sowohl für technische Berufe als auch für wissenschaftliche Untersuchungen und die kritische Beurteilung alltäglicher Automatisierung bedeutsam. Die [Kursübersicht](20-Overview.md) zeigt den darauf aufbauenden Lernweg; ergänzend steht der [Studienweg](50-Study-Path.md) zur Verfügung.

## Quellen (extern) {#S5}

- [Lynch und Park – Modern Robotics, 11.1 Control System Overview](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-1-control-system-overview/) · Transkript: Regelungsziele, Messrückführung und elektromechanisches Blockmodell · Zuletzt abgerufen: 2026-11-22 · Inhaltlich geprüft: 2026-11-26
- [MIT – Underactuated Robotics](https://underactuated.mit.edu/) · Inhaltsübersicht, Kapitel 1–5: Antriebsbeschränkungen und Modelle für Bewegung und Regelung · Zuletzt abgerufen: 2026-11-22 · Inhaltlich geprüft: 2026-11-26
- [IFR – Robot History](https://ifr.org/robot-history) · Einträge 1961 und 1972: Industrieautomation und mobile Forschungsrobotik · Zuletzt abgerufen: 2026-11-29 · Inhaltlich geprüft: 2026-11-29
- [NIST – Mobile Robotics Systems Research and Standard Test Methods](https://www.nist.gov/el/intelligent-systems-division-73500/mobile-robotics-systems-research-and-standard-test-methods) · Abschnitte zu mobilen Manipulatoren und A-UGV: Leistungsmetriken und Testbedingungen · Zuletzt abgerufen: 2026-11-29 · Inhaltlich geprüft: 2026-11-29
