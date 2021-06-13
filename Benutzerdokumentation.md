### Nutze den Grid-Optimizer online: https://grid-optimizer.herokuapp.com/
Alternativ kannst du diesen bei dir auf deinem Computer ausführen. Eine genaue Anleitung findest du [hier](https://github.com/fhac-ewi/grid-optimizer#self-hosted).

# Beschreibung der Funktionen

## Meta Daten
Im Reiter `Meta Daten` können diese (z.B. Isolationsdicke, verschiedene Kosten, Temperaturzeitreihe und viele weitere) spezifiziert werden.

Hinweis: Diese Daten müssen ausgefüllt werden, bevor das Netz im Reiter `Editor` modelliert werden kann. Hintergrund ist, dass die einige Metadaten wie die Außentemperaturen zur Ermittlung/Validierung im Netz benötigt werden. (Dies kann sich in Zukunft nochmal ändern.)

## Netz abbilden
Im Reiter `Editor` kann das Netz abgebildet werden. Es kann direkt mit der Modellierung eines neuen Netzes begonnen werden. 

Alternativ kann ein bereits modelliertes und als `.json` Datei gespeichertes Netz per Drag & Drop oder den Button `Wolke ↑` geladen werden. Die bereits begonnene Modellierung/Optimierung kann so fortgeführt werden.

Links am Rand gibt es 3 Arten an Netzpunkten einfügen:
- Mit einem Input kann dem Netz eine Erzeugungsanlage mit einem Namen, einer Vorlauf- und einer Rücklauftemperatur hinzugefügt werden. Die Erzeuger sind im Netz grün dargestellt.
- Ein Intermediate ist ein Knoten- bzw. Streckenpunkt im Netz, der nur einen Namen hat. Diese werden im Netz gelb dargestellt.
- Die letzte Art ist ein Output, der einen Kunden mit einem Namen, einem Wärmebedarf, Druckverlust und einem Profil abbildet. Im Netz sind diese rot.

Die Elemente können auf dem Brett nach belieben angeordnet werden. Dazu muss das Element mit der Maus gepackt und verschoben werden. Die Parameter je Netzpunkt können durch einen Doppelklick auf das jeweilige Element geändert werden. 

Um diese Netzpunkte zu verknüpfen, werden Verbindungen (ausgehend vom roten Kasten des Ausgangspunktes zu einem blauen Eingangspunkt) gezogen. Diese stellen Leitungen dar und werden deshalb mit einer Rohrlänge, die eingegeben wird, versehen.

Jederzeit kann der aktuelle Stand des erzeugten Netzes über den Button `Wolke ↓` als `.json` Datei heruntergeladen und so für die spätere Verwendung gespeichert werden.

## Max Massenstrom
Nachdem das Netz im Reiter `Editor` modelliert wurde, kann mit dem Knopf `Massenstrom bestimmen` (unten rechts im Reiter `Editor`) der Massenstrom im Netz bestimmt werden. Im Reiter `Max Massenstrom` wird dann die Außentemperatur, Vorlauf/Rücklauf Temperaturen, Wärmebedarf sowie der daraus resultierende Massenstrom pro Stunde im Jahr angezeigt.