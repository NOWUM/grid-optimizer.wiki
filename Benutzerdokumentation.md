### Grid-Optimizer nutzen
Der Grid-Optimizer ist online unter diesem Link aufrufbar: https://grid-optimizer.herokuapp.com/

Für schnellere Berechnungen kann der Grid-Optimizer aber auch auf dem eigenen PC (self hosted) gestartet werden. Eine genaue Anleitung findest du [hier](https://github.com/fhac-ewi/grid-optimizer#self-hosted).

# Beschreibung der Funktionen

## Meta Daten
Im Reiter `Meta Daten` können diverse Parameter (z.B. Temperaturzeitreihe, verschiedene Kosten für Optimierung, Rohrtypen, ...) spezifiziert werden. 
Alle Parameter sind bereits mit validen Werten vorbelegt, sodass direkt mit der Modellierung des Netzes begonnen werden kann.

## Netz abbilden
Im Reiter `Editor` kann das Netz abgebildet werden. Es können verschiedene Netzpunkte, wie Einspeisepunkt, Knotenpunkt und Entnahmestelle, erstellt und anschließend Rohrleitungen zwischen diesen eingezeichnet werden. 

_Hinweis: Damit der Reiter `Editor` geöffnet werden kann, muss zuvor eine valide Temperaturzeitreihe in dem Reiter `Meta Daten` angegeben werden._

Alternativ zur Erstellung eines neuen Netzes kann ein bereits modelliertes und als `.json` Datei gespeichertes Netz per Drag & Drop oder den Button `Wolke ↑` geladen werden. Die bereits begonnene Modellierung/Optimierung kann so fortgeführt werden.

Links am Rand gibt es 3 Arten an Netzpunkten einfügen:
- Mit einem Input kann dem Netz eine Erzeugungsanlage mit einem Namen, einer Vorlauf- und einer Rücklauftemperatur hinzugefügt werden. Die Erzeuger sind im Netz grün dargestellt.
- Ein Intermediate ist ein Knoten- bzw. Streckenpunkt im Netz, der nur einen Namen hat. Diese werden im Netz gelb dargestellt.
- Die letzte Art ist ein Output, der einen Kunden mit einem Namen, einem Wärmebedarf, Druckverlust und einem Profil abbildet. Im Netz sind diese rot dargestellt. Ein zusätzlicher Parameter Replikas/Anzahl Häuser ermöglicht es einen Output Node stellvertretend für n Entnahmestellen anzulegen. Sowohl diese Entnamestelle als auch das Rohr, welches zu der Entnahmestelle führt, wird entsprechend oft dupliziert.

Die Elemente können auf dem Brett nach belieben angeordnet werden. Dazu muss das Element mit der Maus gepackt und verschoben werden. Die Parameter je Netzpunkt können durch einen Doppelklick auf das jeweilige Element geändert werden. 

Um diese Netzpunkte zu verknüpfen, werden Verbindungen (ausgehend vom roten Kasten des Ausgangspunktes zu einem blauen Eingangspunkt) gezogen. Diese stellen Leitungen dar und werden deshalb mit einer Rohrlänge, die eingegeben wird, versehen.

Jederzeit kann der aktuelle Stand des erzeugten Netzes über den Button `Wolke ↓` als `.json` Datei heruntergeladen und so für die spätere Verwendung gespeichert werden.

## Max Massenstrom
Nachdem das Netz im Reiter `Editor` modelliert wurde, kann mit dem Knopf `Massenstrom bestimmen` (unten rechts im Reiter `Editor`) der Massenstrom im Netz bestimmt werden. Im Reiter `Max Massenstrom` wird dann die Außentemperatur, Vorlauf/Rücklauf Temperaturen, Wärmebedarf sowie der daraus resultierende Massenstrom pro Stunde im Jahr angezeigt.

## Optimierung
Nachdem das Netz im Reiter `Editor` modelliert wurde, kann mit dem Knopf `Optimiere Netz` die Netzoptimierung durchgeführt werden. Hierbei werden die Informationen aus dem Reiter `Meta Data` und das modellierte Netz genommen und die Rohrdurchmesser hinsichtlich der Kosten optimiert.
Die verwendeten Formeln sind in der [Formelsammlung](https://github.com/fhac-ewi/grid-optimizer/wiki/Formelsammlung) beschrieben.

Das Ergebnis der Optimierung wird direkt im Reiter `Editor` dargestellt. An jeder Rohrleitung wird der optimale Durchmesser angezeigt und in dem Kasten auf der rechten Seite sind die Gesamtkosten zu sehen.