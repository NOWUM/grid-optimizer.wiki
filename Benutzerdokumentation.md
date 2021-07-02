### Grid-Optimizer nutzen
Der Grid-Optimizer ist online unter diesem Link aufrufbar: https://grid-optimizer.herokuapp.com/

Für schnellere Berechnungen kann der Grid-Optimizer aber auch auf dem eigenen PC (self hosted) gestartet werden. Eine genaue Anleitung findest du [hier](https://github.com/fhac-ewi/grid-optimizer#self-hosted).

# Beschreibung der Funktionen
In den folgenden Abschnitten sind die Funktionen je Ansicht der Webseite detailliert beschrieben.

TODO Bild 

Durch einen Klick auf das Fragezeichen oben links neben dem Logo wird eine interaktive UserTour gestartet, die alle Funktionen noch einmal kurz erklärt.

## Formel check
Dieser Reiter ermöglicht es die Aufteilung eines Wärmebedarfs mithilfe eines Lastprofils und einer Temperaturzeitreihe zu prüfen. Nach Eingabe dieser drei Werte kann über den Button „Berechnen“ der Wärmebedarf auf das Jahr verteilt werden. Das Ergebnis wird in dem interaktiven Diagramm darunter dargestellt.

TODO Bild

Mit diesem (und in allen anderen) Diagrammen kann interagiert werden. Es können z.B. einzelne Datenpunkte angezeigt, in das Diagramm herein gezoomt oder Zeitreihen ausgeblendet werden.

## Meta Daten
Der Reiter `Meta Daten` dient zur Eingabe diverser Parameter, die für die Optimierung benötigt werden. 

TODO Tabellarische Auflistung aller Parameter, deren Eingabeformat und Beschreibung.
&nbsp;

| Parameter     | Eingabeformat | Beschreibung | 
| ------------- | ------------  | ------------ | 
| Temperaturzeitreihe | Auswahl | aus den vergebenen Temperaurzeitreihen kann eine ausgewählt werden, auf der aufbauend die Rechnungen durchgeführt werden |
| Pumpeninvestitionskosten | Funktion |  |
| Kosten Wärmeverluste | €/kWh | definiert die Kosten, die ein kWh Wärmeverlust kosten|
| Auslegungszeit des Netzes | Jahre | legt die Auslegungszeit des Netzes fest|
| Auslegungszeit der Pumpe | Jahre | |
| Weighted Average Cost of Capital | % | |
| Elektrizitätskosten Pumpstation | €/kWh||
| Elektrische Effizienz (Wirkungsgrad) | % | |
| Hydraulische Effizienz (Wirkungsgrad) | % ||


Alle Parameter sind bereits mit plausiblen Standardwerten vorbelegt, die natürlich jederzeit geändert werden können.

## Netz abbilden
Der Reiter `Editor` ermöglicht die Eingabe von Netzeinbauten und Rohrleitungen. 

- **Einspeisepunkt** (InputNode, Grün): Dieses Netzelement bildet einen Erzeuger ab, der Energie in das Netz einspeisen kann. Es können Vorlauf und Rücklauftemperatur in Abhängigkeit der Außentemperatur eingegeben werden.
- **Kreuzungspunkt** (IntermediateNode, Gelb): Der Kreuzungspunkt modelliert eine Kreuzung, an die mehrere Rohre angeschlossen werden können. Dieser hat keinen eigenständigen Verbrauch.
- **Entnahmestelle** (OutputNode, Rot): Dieses Netzelement bildet eine oder mehrere identische Entnahmestellen ab, die Energie aus dem Netz entnehmen. Es können der jährliche Wärmebedarf, der Druckverlust (durch z.B. Wärmetauscher), das Lastprofil und die Anzahl der gleichen Entnahmestellen (Replicas) eingestellt werden.

Auf der rechten Seite können über die Buttons neue Elemente von den drei Netzeinbauten erzeugt werden. Nach einem Klick auf einen dieser Buttons erscheint eine Eingabemaske, die die notwendigen Parameter abfragt.

TODO Tabellen je Typ mit Parametern Eingabeformat und Beschreibung.

&nbsp;
| Parameter     | Eingabeformat | Beschreibung | 
| ------------- | ------------  | ------------ | 
| Name | Freitextfeld | legt den Namen der Netzeinbaute fest |
| Vorlauftemperatur | Funktion |  |
| Rücklauftemperatur | Funktion | |
| Wärmebedarf | kWh | |
| Druckverlust | bar | |
| Lastprofil | Auswahlfeld | bestimmt, welches Lastprofil (EFH, MFH) verwendet wird |
| Replica | Anzahl Häuser | führt dazu, dass die eingegebene Entnahmestelle n-Mal mit den gleichen Parametern erzeugt wird. Auch das Rohr, welches die Entnahmestelle mit Energie versorgt, wird n-Mal angelegt und entsprechend bei der Optimierung berücksichtigt |
 
Die angelegten Netzelemente können durch „gedrückt halten und ziehen“ auf dem Brett verschoben und neu angeordnet werden. Durch Doppelklick auf ein Netzelement können die Parameter angesehen/bearbeitet oder das Element gelöscht werden.

Nachdem Netzelemente angelegt wurden, können Rohrleitungen zwischen diesen gezogen werden. Die blauen Punkte an einem Netzelement symbolisieren jeweils Ausgänge und die roten Punkte jeweils Eingänge eines Netzelements. Die Leitungen müssen immer von einem blauen zu einem roten Punkt gezogen werden. Nach Verbindung zweier Punkte erscheint ein Fenster, welches nach der Rohrlänge in Metern und der Überdeckungshöhe in Metern fragt. Sobald dieses Fenster gefüllt und bestätigt ist, wird die Rohrleitung angezeigt.

Ein Rechtsklick auf die Rohrleitung ermöglicht es die Parameter zu bearbeiten oder die gesamte Rohrleitung zu entfernen.

Am unteren Rand des Bildschirms finden sich drei weitere Buttons. 

Der Button `Wolke ↓` ermöglicht es den aktuellen Stand des modellierten Netzes herunterzuladen. Die heruntergeladene Datei kann zu einem späteren Zeitpunkt über den Button `Wolke ↑` wieder hochgeladen. Dadurch kann das Netz zu einem späteren Zeitpunkt weiter modelliert werden. Die Webanwendung unterstützt Drag & Drop, wodurch das Hochladen von Netzen noch einfacherer wird.

In dem Ordner `/example` TODO sind bereits einige Beispiele abgelegt, welche mit dem Drag & Drop Verfahren hochgeladen und anschließend optimiert werden können.
TODO Button 'Massenstrom bestimmten'

Der Button `Optimiere Netz` ermöglicht die Optimierung der Rohrdurchmesser innerhalb des modellierten Fernwärmenetzes. Nach dem Start erscheint auf der linken Seite ein Kasten, mit dem Fortschritt der Optimierung. 

TODO Inhalt des Kastens

Nach erfolgreicher Optimierung wird an jedem Rohr der optimale Rohrdurchmesser angezeigt. Zudem sind im Netz besondere Pfade farblich hervorgehoben. Der längste Pfad ist blau gekennzeichnet und der Pfad mit dem meisten Druckverlust ist rot dargestellt.

Durch die Tastenkombination STRG+Klick auf ein Netzelement springt die Webanwendung in den Reiter `Optimierung` und zeigt die Optimierungsergebnisse für dieses Netzelement an.


## Optimierung
TODO Abschnitt überarbeiten

Nachdem das Netz im Reiter `Editor` modelliert wurde, kann mit dem Knopf `Optimiere Netz` die Netzoptimierung durchgeführt werden. Hierbei werden die Informationen aus dem Reiter `Meta Data` und das modellierte Netz genommen und die Rohrdurchmesser hinsichtlich der Kosten optimiert.
Die verwendeten Formeln sind in der [Formelsammlung](https://github.com/fhac-ewi/grid-optimizer/wiki/Formelsammlung) beschrieben.

Das Ergebnis der Optimierung wird direkt im Reiter `Editor` dargestellt. An jeder Rohrleitung wird der optimale Durchmesser angezeigt und in dem Kasten auf der rechten Seite sind die Gesamtkosten zu sehen.

TODO
- STRG + Klick auf Node oder Pipe in Editor verlinkt direkt auf Optimierungsergebnis
- Im Editor werden Infos zum gesamten Grid + laufenden Optimierung angezeigt
- Optimierung Excel Download
