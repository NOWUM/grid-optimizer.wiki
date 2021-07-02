### Grid-Optimizer nutzen
Der Grid-Optimizer ist online unter diesem Link aufrufbar: https://grid-optimizer.herokuapp.com/

Für schnellere Berechnungen kann der Grid-Optimizer aber auch auf dem eigenen PC (self hosted) gestartet werden. Eine genaue Anleitung findest du [hier](https://github.com/fhac-ewi/grid-optimizer#self-hosted).

# Beschreibung der Funktionen
In den folgenden Abschnitten sind die Funktionen je Ansicht der Webseite detailliert beschrieben.

Durch einen Klick auf das Fragezeichen oben links neben dem Logo wird eine interaktive UserTour gestartet, die alle Funktionen noch einmal kurz erklärt.

## Formel check
Dieser Reiter ermöglicht es die Aufteilung eines Wärmebedarfs mithilfe eines Lastprofils und einer Temperaturzeitreihe zu prüfen. Nach Eingabe dieser drei Werte kann über den Button „Berechnen“ der Wärmebedarf auf das Jahr verteilt werden. Das Ergebnis wird in dem interaktiven Diagramm darunter dargestellt.

[[images/BA-Formelcheck.PNG]]

Mit diesem (und in allen anderen) Diagrammen kann interagiert werden. Es können z.B. einzelne Datenpunkte angezeigt, in das Diagramm herein gezoomt oder Zeitreihen ausgeblendet werden.

## Meta Daten
Der Reiter `Meta Daten` dient zur Eingabe diverser Parameter, die für die Optimierung benötigt werden. 


| Parameter     | Eingabeformat | Beschreibung | 
| ------------- | ------------  | ------------ | 
| Temperaturzeitreihe | Auswahl | Aus den vergebenen Temperaturzeitreihen kann eine ausgewählt werden, mit der z.B. die Wärmeverteilung durchgeführt wird. |
| Pumpeninvestitionskosten | Funktion `f(x)=€, x=Pumpleistung in kW`| Investitionskosten für Pumpe in Abhängigkeit der maximal benötigten Pumpleistung. |
| Kosten Wärmeverluste | €/kWh | Zusätzliche Kosten je kWh Wärmeverlust in den Rohrleitungen. |
| Auslegungszeit des Netzes | Jahre | Nutzungsdauer des Netzes. Wird mit WACC zu Annuität umgerechnet. |
| Auslegungszeit der Pumpe | Jahre | Nutzungsdauer der Pumpe. Wird mit WACC zu Annuität umgerechnet. |
| Weighted Average Cost of Capital | % | Zinssatz |
| Elektrizitätskosten Pumpstation | €/kWh| Kosten je kWh elektrischer Energie, die zum Betrieb der Pumpe benötigt wird. |
| Elektrische Effizienz (Wirkungsgrad) | % | Wirkungsgrad elektrisch der Pumpe. |
| Hydraulische Effizienz (Wirkungsgrad) | % | Wirkungsgrad hydraulisch der Pumpe. |


Alle Parameter sind bereits mit plausiblen Standardwerten vorbelegt, die natürlich jederzeit geändert werden können.

## Netz abbilden
Der Reiter `Editor` ermöglicht die Eingabe von Netzeinbauten und Rohrleitungen. 

- **Einspeisepunkt** (InputNode, Grün): Dieses Netzelement bildet einen Erzeuger ab, der Energie in das Netz einspeisen kann. Es können Vorlauf und Rücklauftemperatur in Abhängigkeit der Außentemperatur eingegeben werden.
- **Kreuzungspunkt** (IntermediateNode, Gelb): Der Kreuzungspunkt modelliert eine Kreuzung, an die mehrere Rohre angeschlossen werden können. Dieser hat keinen eigenständigen Verbrauch.
- **Entnahmestelle** (OutputNode, Rot): Dieses Netzelement bildet eine oder mehrere identische Entnahmestellen ab, die Energie aus dem Netz entnehmen. Es können der jährliche Wärmebedarf, der Druckverlust (durch z.B. Wärmetauscher), das Lastprofil und die Anzahl der gleichen Entnahmestellen (Replicas) eingestellt werden.

Auf der rechten Seite können über die Buttons neue Elemente von den drei Netzeinbauten erzeugt werden. Nach einem Klick auf einen dieser Buttons erscheint eine Eingabemaske, die die notwendigen Parameter abfragt.

| Parameter     | Eingabeformat | Beschreibung | 
| ------------- | ------------  | ------------ | 
| Name | Freitextfeld | Anzeigenamen für das Netzelement. |
| Vorlauftemperatur | Funktion `f(x)=°C, x=Außentemperatur` | Funktion zur Bestimmung der Vorlauftemperatur in Abhängigkeit der Außentemperatur. |
| Rücklauftemperatur | Funktion `f(x)=°C, x=Außentemperatur` | Funktion zur Bestimmung der Rücklauftemperatur in Abhängigkeit der Außentemperatur. |
| Wärmebedarf | kWh | Wärmebedarf der Entnahmestelle über das gesamte Jahr. |
| Druckverlust | Bar | Druckverlust der Entnahmestelle. (z.B. Wärmetauscher) |
| Lastprofil | Auswahlfeld | Lastprofil zur Aufteilung des gesamten Wärmebedarfs auf die einzelnen Stunden. |
| Replica | Anzahl Häuser | Erzeugt die eingegebene Entnahmestelle n-Mail mit den gleichen Parametern. Auch das Rohr, welches die Entnahmestelle mit Energie versorgt, wird n-Mal angelegt und entsprechend bei der Optimierung berücksichtigt. |
 
Die angelegten Netzelemente können durch „gedrückt halten und ziehen“ auf dem Brett verschoben und neu angeordnet werden. Durch Doppelklick auf ein Netzelement können die Parameter angesehen/bearbeitet oder das Element gelöscht werden.

[[images/BA-Editor.PNG]]

Nachdem Netzelemente angelegt wurden, können Rohrleitungen zwischen diesen gezogen werden. Die blauen Punkte an einem Netzelement symbolisieren jeweils Ausgänge und die roten Punkte jeweils Eingänge eines Netzelements. Die Leitungen müssen immer von einem blauen zu einem roten Punkt gezogen werden. Nach Verbindung zweier Punkte erscheint ein Fenster, welches nach der Rohrlänge in Metern und der Überdeckungshöhe in Metern fragt. Sobald dieses Fenster gefüllt und bestätigt ist, wird die Rohrleitung angezeigt.

Ein Rechtsklick auf die Rohrleitung ermöglicht es die Parameter zu bearbeiten oder die gesamte Rohrleitung zu entfernen.

Am unteren Rand des Bildschirms finden sich drei weitere Buttons. 

Der Button `Wolke ↓` ermöglicht es den aktuellen Stand des modellierten Netzes herunterzuladen. Die heruntergeladene Datei kann zu einem späteren Zeitpunkt über den Button `Wolke ↑` wieder hochgeladen. Dadurch kann das Netz zu einem späteren Zeitpunkt weiter modelliert werden. Die Webanwendung unterstützt Drag & Drop, wodurch das Hochladen von Netzen noch einfacherer wird.

In dem Ordner [`/example`](https://github.com/fhac-ewi/grid-optimizer/tree/main/example) sind bereits einige Beispiele abgelegt, welche mit dem Drag & Drop Verfahren hochgeladen und anschließend optimiert werden können.

Der Button `Optimiere Netz` ermöglicht die Optimierung der Rohrdurchmesser innerhalb des modellierten Fernwärmenetzes. Nach dem Start erscheint auf der linken Seite ein Kasten, mit dem Fortschritt der Optimierung. 

Der Kasten enthält ...
- den Zustand der letzten Optimierung. (Abgeschlossen oder noch aktiv)
- die eindeutige Kennung der letzten Optimierung.
- die Anzahl der bisher untersuchen Möglichkeiten (Rohrtypen in Rohren).
- die Anzahl der bisher durchgeführten Aktualisierungen von Rohrtypen.
- die vergangene Zeit seit Start der Optimierung. 
- der jährliche Energiebedarf aller Entnahmestellen.
- der jährliche Wärmeverlust aller Rohrleitungen.
- der maximale Massenstrom, der am Einspeisepunkt in der Stunde mit dem meisten Energiebedarf anliegt.
- der maximale Druckverlust, der am Einspeisepunkt in einer Stunde im Jahr anliegt.
- die maximal benötigte Pumpleistung, die in mindestens einer Stunde im Jahr benötigt wird. (Wird zur Dimensionierung der Pumpe benötigt. Die Berechnung der elektrischen Energie wird Stundengenau mit der jeweils benötigten Leistung ausgerechnet.)
- der Druckverlust im längsten Pfad im Netz. Angabe in Pascal pro Meter.
- der Druckverlust im Pfad mit dem höchsten gesamten Druckverlust. Angabe in Pascal pro Meter.


Nach erfolgreicher Optimierung wird an jedem Rohr der optimale Rohrdurchmesser angezeigt. Zudem sind im Netz besondere Pfade farblich hervorgehoben. Der längste Pfad ist blau gekennzeichnet und der Pfad mit dem meisten Druckverlust ist rot dargestellt.

Durch die Tastenkombination STRG+Klick auf ein Netzelement springt die Webanwendung in den Reiter `Optimierung` und zeigt die Optimierungsergebnisse für dieses Netzelement an.


## Optimierung
Der letzte Reiter `Optimierung` beinhaltet das Ergebnis der Optimierung. Der Reiter wird erst freigeschaltet, nachdem die Optimierung des Fernwärmenetzes abgeschlossen ist. Das genaue Vorgehen und Ziel der Optimierung ist in einem [gesonderten Wiki-Artikel](./../Optimierung) beschrieben. Der Inhalt dieses Reiters ist in vier Sektionen unterteilt.

In der Download Sektion kann ein Excel Bericht mit den wesentlichen Kennzahlen heruntergeladen werden. Die Excel beinhaltet eine Darstellung des Trassenplans, die Kennzahlen je Knoten und Rohrleitungen, sowie einer Übersicht der Kosten.

Die zweite Sektion zeigt die Kosten für das Fernwärmenetz an. Die Gesamtkosten errechnen sich durch die jährlichen Investitionskosten und den Betriebskosten (Netzerhaltung, Pumpstrom, Wärmeverluste).

Die dritte Sektion zeigt je Netzelement Diagramme zum Wärmebedarf (resultierend aus dem Wärmebedarf der Entnahmestellen + Wärmeverlusten in Rohrleitungen), dem daraus resultierenden Massenstrom, dem anliegenden Druckverlust, der daraus resultierenden Pumpleistung und der Temperaturen von Vor- und Rücklauf an. Die Diagramme beinhalten für jede Stunde im Jahr einen Wert.

_Hinweis: Die Wärmeverluste haben aktuell keine Auswirkung auf die Temperaturen von Vor- und Rücklauf, obwohl sie das in der Praxis haben. In der Berechnung wird in jedem Netzelement die Vor- und Rücklauftemperatur des Einspeisepunkts angenommen._

Die letzte Sektion zeigt für jede Rohrleitung den Volumenstrom, die Wärmeverluste in der Leitung, den Druckverlust in der Rohrleitung, den daraus resultierenden gesamten Druckverlust (Druckverlust des angeschlossenen Netzelements + Druckverlust in Leitung) und die benötigte Pumpleistung an.

Die optimalen Rohrdurchmesser, mit denen die jährlichen Kosten erzielt werden konnten, sind direkt in dem Reiter `Editor` dargestellt.
