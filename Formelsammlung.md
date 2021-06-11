Hier werden die verwendeten Formeln mit den passenden Einheiten aufgelistet.

## Massenstrom m
<img src="https://latex.codecogs.com/svg.image?\dpi{110}&space;m&space;=&space;\frac{Q}{c*&space;(t_{in}&space;-&space;t_{out})}" title="m = \frac{Q}{c* (t_{in} - t_{out})}" height="80" />
[kg/s]

> Wärmebedarf Q [kw]

> spezifische Wärmekapazität c = 4,187 [kJ/kgK]

> Anfangstemperatur <img src="https://latex.codecogs.com/svg.image?t_{in}" title="t_{in}" height="14" /> [K]

> Endtemperatur <img src="https://latex.codecogs.com/svg.image?t_{out}" title="t_{out}" height="14" /> [K]

## Volumenstrom vs
<img src="https://latex.codecogs.com/svg.image?vs&space;=&space;\frac{m}{p}" title="vs = \frac{m}{p}" /> [m^3/s]

> Massenstrom m [kg/s]

> Dicht von Wasser p = 997 [kg/m^3]

## Strömungsgeschwindigkeit sv
<img src="https://latex.codecogs.com/svg.image?sv&space;=&space;\frac{vs}{(\frac{d}{2})^2&space;*&space;\pi}" title="sv = \frac{vs}{(\frac{d}{2})^2 * \pi}" /> 

<img src="https://latex.codecogs.com/svg.image?sv&space;=&space;\frac{vs}{(\frac{d}{2})^2&space;*&space;\pi}&space;*&space;1.000.000" title="sv = \frac{vs}{(\frac{d}{2})^2 * \pi} * 1.000.000" />
[m/s]

> Volumenstrom vs [m^3/s]

> Rohrinnendurchmesser d [mm]

## Durckverluste in Rohrleitung
<img src="https://latex.codecogs.com/svg.image?l_{Druck}&space;=&space;\frac{\frac{\lambda&space;*s*&space;p*&space;&space;sv^2}{2d}}{100.000}" title="l_{Druck} = \frac{\frac{\lambda *s* p* sv^2}{2d}}{100.000}" />

<img src="https://latex.codecogs.com/svg.image?l_{Druck}&space;=&space;\frac{\frac{\lambda&space;*s*&space;p*&space;sv^2}{2d}}{100.000}*1.000" title="l_{Druck} = \frac{\frac{\lambda *s* p* sv^2}{2d}}{100.000}*1.000" />

[kg/s^2*m = bar]

> Rohrwiderstandsbeiwert <img src="https://latex.codecogs.com/svg.image?\lambda&space;" title="\lambda " /> = 0,15 

> Länge der Leitung s [m]

> Dichte von Wasser p = 997 [kg/m^3]

> Strömungsgeschwindigkeit sv [m/s]

> Rohrinnendurchmesser [mm]

## Druckverluste in einem Knoten <img src="https://latex.codecogs.com/svg.image?l_{Knoten}" title="l_{Knoten}" />
Der Druckverlust an einem Knoten ist das Maximum aller Druckverluste der angeschlossenen Rohre. Sollte kein Rohr angeschlossen sein, ist der Druckverlust 0.
[kg/s^2*m = bar]

## benötigte Pumpleistung Q_pump
<img src="https://latex.codecogs.com/svg.image?Q_{Pump}&space;=&space;l_{Druck}&space;*&space;vs&space;*&space;100.000" title="Q_{Pump} = l_{Druck} * vs * 100.000" />
<img src="https://latex.codecogs.com/svg.image?Q_{Pump}&space;=&space;l_{Druck}&space;*&space;vs&space;*&space;1000" title="Q_{Pump} = l_{Druck} * vs * 1000" />
[kW]

> Druckverlust in den Rohrleitungen <img src="https://latex.codecogs.com/svg.image?l_{Druck}" title="l_{Druck}" /> [kg/s^2*m = bar]

> Volumenstrom vs [m^3/s]

## in einem Knoten maximal benötigte Pumpleistung
entspricht der maximal benötigten Pumpleistung in allen Rohren.

<img src="https://latex.codecogs.com/svg.image?Q_{Knoten}&space;=&space;(l_{Druck}&space;&plus;&space;l_{Knoten})&space;*&space;100.000&space;*&space;vs*&space;1.000" title="Q_{Knoten} = (l_{Druck} + l_{Knoten}) * 100.000 * vs * 1000" />
[kW]

> Druckverlust im Rohr <img src="https://latex.codecogs.com/svg.image?l_{Druck}" title="l_{Druck}" /> [pascal]

> am Knoten angeschlossener maximaler Druckverlust <img src="https://latex.codecogs.com/svg.image?l_{Knoten}" title="l_{Knoten}" /> [pascal]

> Volumenstrom vs [m^3/s]


## Allokierte Temperatur T_all
<img src="https://latex.codecogs.com/svg.image?\dpi{110}&space;T_{all}&space;=&space;\frac{T_D&space;&plus;&space;0,5&space;T_{D-1}&space;&plus;&space;0,25&space;T_{D-2}&space;&plus;&space;0,125&space;T_{D-3}}{1&space;&plus;&space;0,5&space;&plus;&space;0,25&space;&plus;&space;0,125}" title="T_{all} = \frac{T_D + 0,5 T_{D-1} + 0,25 T_{D-2} + 0,125 T_{D-3}}{1 + 0,5 + 0,25 + 0,125}" height="80"/>  [C]

> mit <img src="https://latex.codecogs.com/svg.image?\dpi{110}&space;T_{D-i}&space;" title="T_{D-i} " height="14" /> als Tagesmittelwert von vor i Tagen [C]

