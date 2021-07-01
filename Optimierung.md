Auf dieser Seite wird der Ablauf der Optimierung im Detail erklärt.

# Ziel der Optimierung
Ziel der Optimierung sind möglichst geringe jährliche Kosten. Die Kosten setzen sich aus folgenden Positionen zusammen:
- Investitionskosten
  - Rohrleitungen (mit Lebensdauer und Zinssatz auf jährliche Tilgung umgelegt)
  - Pumpe (mit Lebensdauer und Zinssatz auf jährliche Tilgung umgelegt)
- Betriebskosten
  - Wartungskosten Netz/Jahr
  - Kosten für benötigten Pumpstrom
  - Kosten für zusätzliche Energieerzeugung durch Wärmeverluste

Dazu werden die verschiedenen Rohrtypen bei allen Rohrleitungen geprüft und so der optimale Rohrdurchmesser bestimmt.

# Datenbasis für Optimierung
Es werden alle einstellbaren Daten aus der Benutzeroberfläche für die Optimierung genutzt. Mithilfe der Formeln (TODO Link) werden daraus die Kosten berechnet.

Dabei ist zu beachten, dass die Berechnungen mithilfe [dieser](https://github.com/fhac-ewi/grid-optimizer/wiki/Formelsammlung) Formeln auf Stundenbasis erfolgt. Für die Bestimmung der Kosten wird daraus z.B. eine Summe über die Wärmeverluste aller 8760 Stunden oder die das Maximum der benötigte Pumpleistung zur Bestimmung der Pumpinvestitionskosten gebildet.

Auch die Berechnung der Kosten sind in der [Formelsammlung](https://github.com/fhac-ewi/grid-optimizer/wiki/Formelsammlung) beschrieben.

# Grundlegende Annahmen
- Der Rohrdurchmesser in einem Rohr ist mindestens so groß, wie das größte daran angeschlossene Rohr.
- Wenn ein besserer Rohrdurchmesser gefunden wurde, kann höchstens der darauffolgende Rohrdurchmesser noch besser sein. Wenn dies nicht der Fall ist, kann die Überprüfung der folgenden Rohrdurchmesser ausgelassen werden.
- ...

# Vorgehen
Der folgende Abschnitt beschreibt das eigentliche Optimierungsverfahren. Die Optimierung ist in mehrere Schritte aufgeteilt:
1. Initialisierung des Netzes
2. Längster Pfad
3. Schicht für Schicht

### Initialisierung des Netzes
Zu Beginn werden alle Rohrleitungen mit einem praktisch unmöglichen Rohrtyp initialisiert. Das Besondere an diesem Rohrtyp ist, dass dieser keine Wärmeverluste und keine Druckverluste aufweist. Durch sehr hohe fiktive Kosten von 9.999.999 € pro Meter wird dieser fiktive Typ jedoch schnell gegen realistische Rohrtypen ersetzt.
Der fiktive Rohrtyp hilft im ersten Optimierungsschritt alle Rohre entlang des kritischen Pfads zu optimieren und somit den maximalen Druckverlust ungefähr einzustellen.

### Längster Pfad 
Im ersten Optimierungsschritt wird der kritische Pfad optimiert. Dieser ist der längste Weg zwischen Einspeisepunkt und Entnahmestelle im gesamten Netz. Alle Rohre auf diesem Pfad werden rückwärts, also von Entnahmestelle in Richtung Einspeisepunkt, untersucht und optimiert. 


TODO Je Punkt etwas schreiben 