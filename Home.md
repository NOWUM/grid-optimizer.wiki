Welcome to the grid-optimizer wiki!

Unfortunately, this wiki is written in the German language. Maybe the Google Translator will help with reading. Sorry about that! 😔


***
# Grid Optimizer
Der Grid-Optimizer dient der Bestimmung der optimalen Rohrdurchmesser in Fernwärmenetzen zu möglichst geringen jährlichen Kosten. 

In der Webanwendung können diverse Kostenparameter und der Trassenplan mit Einspeisepunkt, Kreuzungspunkten und Entnahmestellen eingegeben werden. Die Anwendung optimiert dann in wenigen Sekunden die Rohrdurchmesser und zeigt ausführliche Statistiken über die Berechnung an.

## Table of Contents
1. [Benutzeranleitung](./Benutzerdokumentation)
2. [Formelsammlung](./Formelsammlung)
3. [Optimierungsverfahren](./Optimierung)
4. [Entwicklerdokumentation](./Entwicklerdokumentation)

***
TODO Kann das weg?
# Das Konzept
Das folgende Konzept beschreibt den ursprünglichen Weg, den dieses Projekt nehmen sollte. Anhand der offenen [Issues](https://github.com/fhac-ewi/grid-optimizer/issues?q=is%3Aissue+is%3Aopen+-label%3Awontfix) kann der Fortschritt des Projekts überwacht werden.

## Anwendungsfall
Dimensionierung eines Fernwärmenetzes unter Berücksichtigung der Kosten. Die Software soll über eine Webseite plattformunabhängig genutzt werden können.

## Funktionsumfang
- Nutzerfreundliche Bedienmöglichkeiten über Webseite und visuelle Aufbereitung
- Berechnungen je Rohrabschnitt (auf Basis eines Leitungstyps)
  - Wärmeverluste
  - Druckverluste (Sommer und Winter getrennt?)
- Optimierung des Gesamtnetzes indem die einzelnen Rohrabschnitte hinsichtlich der Kosten optimiert werden 
  - Wahl verschiedener Leitungstypen für Rohrabschnitte
  - Minimierung Gesamtkosten (auf Basis der gewählten Rohre)

## Eingabe
- Netzplan des Fernwärmenetzes bestehend aus Flussrichtung, Länge und Art der Verbauung je Leitung. (Daraus ergeben sich dann die einzelnen Rohrabschnitte und die benötigte Energie)
- Abnehmer
  - Anschluss ans Netz
  - Fläche für Raumwärme und Warmwasserbedarf ==> Wärmeverbrauch in stündlicher Struktur
  - Druckverlust bei Kunden
  - (ggf. über Abnehmergruppen vereinfacht)
- Kosten für [genormte](http://www.gohl.de/fileadmin/VORLAGEN/basisdokumente/de/040%20Nennweite%20von%20Rohren-deutsch.pdf) Leitungstypen (oder sind die auch [konstant](https://www.ingenieur.de/fachmedien/bwk/energieversorgung/dimensionierung-von-fernwaermenetzen/)?)
- Weitere benötigte Parameter (tbd)
  - Vorlauftemperatur 
  - Rücklauftemperatur 
  - Temperaturdaten
  - Dämmstärke der Rohre
  - ...

## Verarbeitung
- Überprüfung der Eingabeparameter auf Korrektheit
  - Validierung des Leitungsnetzes
  - Validierung der Parameter je Abnehmer
  - Validierung der zusätzlichen Parameter
- Berechnung des Wärmebedarfs (aus Raumfläche + Wasserbedarf)
- Berechnung von Wärmeverlusten bei gewählten Leitungstyp und Länge
- Berechnung von Druckverlusten (Sommer und Winter getrennt?)
- Optimierung des Gesamtnetzes 
  - Test verschiedener Leitungstypen für Rohrabschnitte
  - Minimierung der Kosten

## Ausgabe
- Gesamtkosten
- Gesamte Netzlänge 
- Je Leitungstyp Summe über
  - Länge
  - Kosten
- Je Rohrabschnitt
  - Leitungstyp
  - Dämmstärke (aktuell vorgegeben)
  - Wärmeverluste
  - Energiemenge
  - Massenstrom
  - Kosten
- Je Knotenpunkt
  - Summe der angeschlossenen Leitungslänge
  - Summe der Energiemenge
  - Massenstrom
  - Kosten 

## Erweiterungsmöglichkeiten
- Dämmstärke berechnen lassen
- Optimierung des Leitungsnetzes. Wo müssten die Leitungen im Idealfall liegen und in welche Richtung fließt die Energie?
- Dimensionierung einer Erzeugungsanlage (auf Basis der Anschlussnutzer + Leitungsnetz)
- Mehrere Erzeugungsanlagen optimieren anhand der Nachfragekurve
