---
document_id: "university_robotics_and_autonomous_systems_de:introduction"
series_id: "university_robotics_and_autonomous_systems_de:_index"
series_part: 1
document_version: "0.1.0"
created: "2026-11-26"
updated: "2026-11-26"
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

Ein Roboter ist mehr als ein Motor mit einer beweglichen Mechanik. Seine Aufgabe entsteht aus dem Zusammenspiel physischer Bauteile, elektrischer Energie, Messung, Berechnung und Bewegung. Ein Transportroboter soll beispielsweise ein Paket an einen bestimmten Ort bringen. Dazu muss das System nicht nur fahren können, sondern auch erkennen, wo es sich befindet, welche Wege verfügbar sind und wann eine Bewegung unterbrochen werden muss. Die Robotik untersucht, wie diese einzelnen Funktionen gemeinsam ein überprüfbares technisches System ergeben.

Die Entwicklung des Fachgebiets verbindet die Geschichte der Mechanisierung und industriellen Automatisierung mit der Entwicklung digitaler Rechner, Sensoren und Regelungsverfahren. In der industriellen Fertigung wurden wiederholbare Bewegungen zu einem wichtigen Anwendungsfall. Heute beschäftigen sich Forschende und Ingenieure ebenso mit beweglichen Plattformen, Greifern, Assistenzsystemen und Robotern für schwer zugängliche Umgebungen. In vielen dieser Aufgaben ist die Umgebung nicht vollständig vorhersehbar. Das macht die Verarbeitung von Informationen ebenso wichtig wie die Konstruktion der Mechanik.

## Wie ein Roboter seine Aufgabe erfüllt {#S2}

Ein Sensor erfasst einen Teil des Zustands der Maschine oder ihrer Umgebung. Ein Rechner verarbeitet diese Messwerte und bestimmt Kommandos für die Antriebe. Die Antriebe wirken auf die Mechanik, deren Bewegung wiederum gemessen werden kann. Diese Rückführung erlaubt es, Abweichungen zwischen gewünschtem und beobachtetem Verhalten zu berücksichtigen. Ein Roboterarm benötigt beispielsweise andere Regelungsziele, wenn er einem Bewegungsweg folgt, als wenn er einen Gegenstand mit einer bestimmten Kraft berühren soll. Das Lehrbuch Modern Robotics beschreibt diese verschiedenen Ziele und das zugehörige elektromechanische Blockmodell.

Autonomie erweitert diese Betrachtung um die Wahl geeigneter Handlungen innerhalb eines festgelegten Auftrags. Sie ist keine allgemeine menschliche Urteilsfähigkeit. Ein autonomes System kann etwa entscheiden, einen anderen Weg zu wählen, wenn ein Hindernis erkannt wird. Seine Entscheidung bleibt jedoch von der verfügbaren Information, den zugelassenen Handlungen und den angenommenen Grenzen der Umgebung abhängig. Unvollständige oder verspätete Messwerte können die Qualität einer Entscheidung beeinträchtigen.

## Anwendungen und Grenzen {#S3}

In Produktionsanlagen stehen häufig Wiederholbarkeit, Genauigkeit und zuverlässige Übergaben im Vordergrund. Mobile Roboter in Lagern benötigen zusätzlich Karten, Orientierung und Koordination. Assistenzrobotik stellt besondere Anforderungen an die Interaktion mit Menschen. Unterwasser- und Weltraumsysteme müssen mit schwierigen Kommunikationsbedingungen und begrenzter Energie umgehen. Bei laufenden oder fliegenden Robotern ist zudem nicht jede Bewegung unmittelbar durch einen einzelnen Antrieb steuerbar. Die MIT-Lehrunterlagen Underactuated Robotics zeigen, warum solche physikalischen Beschränkungen besondere Modellierungs- und Regelungsaufgaben verursachen.

Die zentrale Frage ist nicht allein, ob ein Verfahren unter idealen Bedingungen funktioniert. Wichtig sind auch seine Annahmen, die Qualität der Messungen und das Verhalten bei Störungen. Ein anschaulicher Simulationserfolg beweist beispielsweise nicht, dass eine reale Maschine unter allen Betriebsbedingungen sicher ist. Technische Verantwortung verlangt, die Grenzen einer Untersuchung zu benennen und Beobachtungen mit überprüfbaren Kriterien zu verknüpfen.

## Was dieser Kurs vermittelt {#S4}

Der Kurs führt vom Systemdenken über Mathematik, Mechanik und Antriebstechnik zu Kinematik, Dynamik und Regelung. Darauf aufbauend lernen die Teilnehmenden, Messdaten zu beurteilen, Positionen zu schätzen, Bewegungen zu planen und Softwarekomponenten zu verbinden. Die vertiefenden Themen behandeln unter anderem nichtlineare Verfahren, Unsicherheit und lernbasierte Robotik. Wahlprofile ermöglichen einen fachlichen Vergleich spezieller Anwendungen.

Entscheidend ist, die Zusammenhänge selbst erklären und Modelle eigenständig überprüfen zu können. Wer eine Rechnung oder Simulation erstellt, sollte auch begründen können, welche Größen gemessen werden, welche Voraussetzungen gelten und welche Schlussfolgerungen aus dem Ergebnis zulässig sind. Diese Fähigkeiten sind sowohl für technische Berufe als auch für wissenschaftliche Untersuchungen und die kritische Beurteilung alltäglicher Automatisierung bedeutsam.

[Zur Kursübersicht](20-Overview.md) · [Zum Studienweg](50-Study-Path.md)

## Quellen (extern) {#S5}

- [Lynch und Park – Modern Robotics, 11.1 Control System Overview](https://modernrobotics.northwestern.edu/nu-gm-book-resource/11-1-control-system-overview/) · Transkript: Regelungsziele, Messrückführung und elektromechanisches Blockmodell · Zuletzt abgerufen: 2026-11-22 · Inhaltlich geprüft: 2026-11-26
- [MIT – Underactuated Robotics](https://underactuated.mit.edu/) · Inhaltsübersicht, Kapitel 1–5: Antriebsbeschränkungen und Modelle für Bewegung und Regelung · Zuletzt abgerufen: 2026-11-22 · Inhaltlich geprüft: 2026-11-26
