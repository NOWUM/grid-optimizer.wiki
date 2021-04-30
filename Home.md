Welcome to the grid-optimizer wiki!

Unfortunately, this wiki is written in the German language. Maybe the Google Translator will help with reading. Sorry about that! 😔


***

# Aktuelle Fragen
- Gibt es nur eine Pumpe (am Anfang) und ist die Lage relevant?
  > Antwort: Eine Pumpe direkt am Erzeuger. Dort dann auch die Funktionen für das Ding angeben.
- Kann jeder beliebige Durchmesser für Leitungen angenommen werden oder nur die Dinger nach Norm? Sollte dann statt der Kostenfunktion k(Durchmesser) nicht besser für die 6(?) Typen die Investkosten pro Meter angegeben werden? 
  > Antwort: Nein, Kostenfunktion bleibt. Aber es gibt nur eine Handvoll gültiger Durchmesser für den dann alles ausgewertet wird.
- Der Energiebedarf wird anhand des SLP Profils berechnet. Die Input-Energie jedoch hingegen anhand der Temperaturzeitreihe. In meinem Kopf passt das nicht zu 100% übereinander. 
  > Antwort: Ok.
- Temperaturserie vorerst statisch. Wir haben die Werte vom Schemm fürs Jahr 2018 genommen. Dies sind 365 Tagesmittelwerte. Ok? Oder müsste man auf Stunden runtergehen? -> Folglich werde ich die Aufteilung mit dem SLP Verfahren nach Tagen machen.
  > Antwort: Temperaturzeitreihe bleibt bei 365 TMKs, das Lastprofil bleibt bei Stunden. Massenstrom usw. auf Stundenbasis berechnen.
- Ist der Massenstrom abhängig vom Durchmesser? (Energieverlusten)
  > Antwort: Ja aber nein. Wir nehmen hier statische Werte an oder sowas.

# Nützliche Links

https://www.ingenieur.de/fachmedien/bwk/energieversorgung/dimensionierung-von-fernwaermenetzen/

# Konzept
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

## Quellen 
[[1] Dimensionierung von Fernwärmenetzen](https://www.ingenieur.de/fachmedien/bwk/energieversorgung/dimensionierung-von-fernwaermenetzen/)

[[2] Diverse Berechnungsformeln](https://www.schweizer-fn.de/rohr/rohrleitung/rohrleitung.php) TODO oder Formeln in altem Vorlesungssatz finden

## Fragen
- Wie setzen sich laufende Kosten eines Fernwärmenetzes zusammen? Optimieren wir unser Netz auf Basis der Investitionskosten oder verwenden wir zusätzlich die laufenden Kosten für x Jahre?
- Gehören die Wärmeverluste zu der Optimierung der Netzdimensionierung oder zur Kraftwerksoptimierung?

## Aufgabenpakete
- ~~Schöne, einfach zu bedienende~~ Bedienbare Benutzeroberfläche
- Programmschnittstelle (siehe Sektion Eingabe)
- Implementierung verschiedener Berechnungsformeln (siehe Sektion Verarbeitung)
- Ausgabe der berechneten Werte (siehe Sektion Ausgabe)
- Dokumentation & Test der Software
