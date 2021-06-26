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

Dabei ist zu beachten, dass die Berechnungen mithilfe [dieser](https://github.com/fhac-ewi/grid-optimizer/wiki/Formelsammlung) Formeln auf Stundenbasis erfolgt. Für die Bestimmung der Kosten wird daraus z.B. eine Summe über die Wärmeverluste aller 8760 Stunden oder die das Maximum der benötigte Pumpleistung zur Bestimmung der Pumpinvestitionskosten gebildet wird.

TODO Mehr schreiben? Erklären was wofür gut ist? (z.B. Investitionskosten Pumpe setzt sich aus dem maximal benötigten Pumpstrom zusammen)

# Grundlegende Annahmen
- Die Rohrdurchmesser in einem Pfad von Entnahmestelle in Richtung Einspeisepunkt sind immer mindestens gleich groß wie das vorherige Rohr.
- ...

# Vorgehen
Der folgende Abschnitt beschreibt das eigentliche Optimierungsverfahren. Die Optimierung ist in mehrere Schritte aufgeteilt:
1. Initialisierung des Netzes
2. Kritischer Pfad

### Initialisierung des Netzes
Zu Beginn werden alle Rohrleitungen mit einem praktisch unmöglichen Rohrtyp initialisiert. Das Besondere an diesem Rohrtyp ist, dass dieser keine Wärmeverluste und keine Druckverluste aufweist. Durch sehr hohe fiktive Kosten von 9.999.999 € pro Meter wird dieser fiktive Typ jedoch schnell gegen realistische Rohrtypen ersetzt.
Der fiktive Rohrtyp hilft im ersten Optimierungsschritt alle Rohre entlang des kritischen Pfads zu optimieren und somit den maximalen Druckverlust ungefähr einzustellen.

### Kritischer Pfad 
Im ersten Optimierungsschritt wird der kritische Pfad optimiert. Dieser ist der längste Weg zwischen Einspeisepunkt und Entnahmestelle im gesamten Netz. Alle Rohre auf diesem Pfad werden rückwärts, also von Entnahmestelle in Richtung Einspeisepunkt, untersucht und optimiert. 


TODO Je Punkt etwas schreiben 