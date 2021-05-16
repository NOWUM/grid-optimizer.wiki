## Netz abbilden
Im Reiter `Editor` kann das Netz abgebildet werden. Dort kann über den Button mit dem Pfeil nach oben in der Wolke eine Datei mit einem schon erstellten Netz hochladen und so das schon erstellte Netz bearbeiten.

Links am Rand gibt es 3 Arten an Netzpunkten einfügen:
- Mit einem Input kann dem Netz eine Erzeugungsanlage mit einem Namen, einem Warmwasserbedarf? und einem Durckverlust? hinzugefügt werden. Die Erzeuger sind im Netz grün dargestellt.
- Ein Intermediate ist ein Knoten- bzw. Streckenpunkt im Netz, der nur einen Namen hat. Diese werden im Netz gelb dargestellt.
- Die letzte Art ist ein Output, der einen Kunden mit einem Namen, einem Warmwasserbedarf, Druckverlust und einem Profil abbildet. Im Netz sind diese rot.

Um diese Netzpunkte zu verknüpfen, werden Verbindungen (ausgehend vom roten Kasten des Ausgangspunktes zu einem blauen Eingangspunkt) gezogen. Diese stellen Leitungen dar und werden deshalb mit einer Rohrlänge, die eingegeben wird, versehen.

Jederzeit kann der aktuelle Stand des erzeugten Netzes heruntergeladen (über den Button mit dem Pfeil nach unten in der Wolke) und so zwischengespeichert werden.

## Meta Daten
Im Reiter `Meta Daten` können diese (z.B. bisher Isolationsdicke und die Temperaturzeitreihe) spezifiziert werden.

Hinweis: Die Temperaturzeitreihe muss spezifiziert werden bevor das Netz im Reiter `Editor` modelliert werden kann. Hintergrund ist, dass die Außentemperaturen zur Ermittlung/Validierung des Wärmebedarfs benötigt werden. (Dies kann sich in Zukunft nochmal ändern.)

## Max Massenstrom
Nachdem das Netz im Reiter `Editor` modelliert wurde kann mit dem Knopf `Massenstrom bestimmen` (unten rechts im Reiter `Editor`) der Massenstrom im Netz bestimmt werden. Im Reiter `Max Massenstrom` wird dann die Außentemperatur, Vorlauf/Rücklauf Temperaturen, Wärmebedarf sowie der daraus resultierende Massenstrom pro Stunde im Jahr angezeigt.