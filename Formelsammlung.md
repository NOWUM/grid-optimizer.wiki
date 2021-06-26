Diese Formelsammlung beinhaltet alle Formeln sowie Einheiten, die von dem Programm zur Berechnung verwendet werden. Die Formeln sind zusätzlich im [Programmcode](https://github.com/fhac-ewi/grid-optimizer/blob/main/src/util/MathUtil.kt) dokumentiert.

## Massenstrom m

<img src="https://latex.codecogs.com/svg.image?m&space;=&space;\frac{\frac{Q}{1000}}{c*&space;(t_{in}&space;-&space;t_{out})}" title="m = \frac{\frac{Q}{1000}}{c* (t_{in} - t_{out})}" />

&nbsp;

| Zeichen       | Einheit       | Bezeichnung | Standardwert |
| ------------- | ------------- | ----------- | ------------ |
| <img src="https://latex.codecogs.com/svg.image?Q" height="15" /> | <img src="https://latex.codecogs.com/svg.image?Wh" height="10" /> | Benötigte Wärmeenergie | - |
| <img src="https://latex.codecogs.com/svg.image?c" height="14" /> | <img src="https://latex.codecogs.com/svg.image?\frac{kJ}{kg K}" height="30" /> | spezifische Wärmekapazität | 4,187 |
| <img src="https://latex.codecogs.com/svg.image?t_{in}" height="14" /> | °C | Vorlauftemperatur | - |
| <img src="https://latex.codecogs.com/svg.image?t_{out}" height="14" /> | °C | Rücklauftemperatur | - |
| <img src="https://latex.codecogs.com/svg.image?m" height="14" /> | <img src="https://latex.codecogs.com/svg.image?\frac{kg}{s}" height="30" /> | **Massenstrom** | - |

Quelle: _Planungshandbuch, Seite 12_

## Volumenstrom vs
<img src="https://latex.codecogs.com/svg.image?vs&space;=&space;\frac{m}{p}" title="vs = \frac{m}{p}" /> 

&nbsp;

| Zeichen       | Einheit       | Bezeichnung | Standardwert |
| ------------- | ------------- | ----------- | ------------ |
| <img src="https://latex.codecogs.com/svg.image?m" height="14" /> | <img src="https://latex.codecogs.com/svg.image?\frac{kg}{s}" height="30" /> | Massenstrom | - |
| <img src="https://latex.codecogs.com/svg.image?p" height="14" /> | <img src="https://latex.codecogs.com/svg.image?\frac{kg}{m^3}" height="30" /> | Dichte des Mediums (Wasser) | 997 |
| <img src="https://latex.codecogs.com/svg.image?vs" height="14" /> | <img src="https://latex.codecogs.com/svg.image?\frac{m^3}{s}" height="30" /> | **Volumenstrom** | - |

Quelle: _Planungshandbuch, Seite 12_

## Strömungsgeschwindigkeit sv
<img src="https://latex.codecogs.com/svg.image?sv&space;=&space;\frac{vs}{(d^2*\frac{\pi}{4})}" title="sv = \frac{vs}{(d^2*\frac{\pi}{4})}" />


&nbsp;

| Zeichen       | Einheit       | Bezeichnung | Standardwert |
| ------------- | ------------- | ----------- | ------------ |
| <img src="https://latex.codecogs.com/svg.image?vs" height="14" /> | <img src="https://latex.codecogs.com/svg.image?\frac{m^3}{s}" height="30" /> | Volumenstrom | - |
| <img src="https://latex.codecogs.com/svg.image?d" height="14" /> | <img src="https://latex.codecogs.com/svg.image?m" height="10" /> | Rohrdurchmesser| - |
| <img src="https://latex.codecogs.com/svg.image?sv" height="14" /> | <img src="https://latex.codecogs.com/svg.image?\frac{m}{s}" height="30" /> | **Strömungsgeschwindigkeit** | - |

Quelle: _Planungshandbuch, ???_

## Druckverluste in einer Rohrleitung
<img src="https://latex.codecogs.com/svg.image?l_{Druck}&space;=&space;\lambda&space;*&space;\frac{l}{d}&space;*&space;\frac{p}{2}&space;*&space;\frac{vs^2}{100.000}" title="l_{Druck} = \lambda * \frac{l}{d} * \frac{p}{2} * \frac{vs^2}{100.000}" />
[Bar]

> Rohrwiderstandsbeiwert <img src="https://latex.codecogs.com/svg.image?\lambda&space;" title="\lambda " /> (wird in einer folgenden Formel berechnet)

> Länge der Leitung l [m]

> Dichte des Mediums (hier Wasser) p = 997 [kg/m^3]

> Strömungsgeschwindigkeit sv [m/s]

> Rohrinnendurchmesser d [m]

## Reynoldszahl re
<img src="https://latex.codecogs.com/svg.image?re&space;=&space;sv&space;*&space;\frac{d}{v}" title="re = sv * \frac{d}{v}" /> [konstant]

> Strömungsgeschwindigkeit sv [m/s]

> Rohrinnendurchmesser d [m]

> Viskosität v [m^2/s]

## Rohrwiderstandsbeiwert <img src="https://latex.codecogs.com/svg.image?\lambda&space;" title="\lambda " />
Aus der Reynoldszahl und einigen anderen Parametern kann der Rohrwiderstandsbeiwert bestimmt werden.

laminare Strömung 

<img src="https://latex.codecogs.com/svg.image?&space;(re&space;\leqslant&space;2320):&space;\lambda&space;=&space;\frac{64}{re}" title=" (re \leqslant 2320): \lambda = \frac{64}{re}" />

hydraulisch glatt 

<img src="https://latex.codecogs.com/svg.image?(2320&space;<&space;re&space;\leq&space;\frac{d}{k}&space;*&space;log_{10}(0,1*\frac{d}{k})&space;):&space;\lambda&space;=&space;\frac{0,309}{log_{10}(\frac{re}{7})^2}" title="(2320 < re \leq \frac{d}{k} * log_{10}(0,1*\frac{d}{k}) ): \lambda = \frac{0,309}{log_{10}(\frac{re}{7})^2}" />

Übergangsbereich

<img src="https://latex.codecogs.com/svg.image?(\frac{d}{k}&space;*&space;log_{10}(0,1*\frac{d}{k})&space;<&space;re&space;\leqslant&space;400*\frac{d}{k}*log_{10}(3,715*\frac{d}{k})):&space;\lambda&space;=&space;\frac{0,25}{log_{10}(\frac{15}{re}&space;&plus;&space;\frac{k}{(3,715*d)})^2}" title="(\frac{d}{k} * log_{10}(0,1*\frac{d}{k}) < re \leqslant 400*\frac{d}{k}*log_{10}(3,715*\frac{d}{k})): \lambda = \frac{0,25}{log_{10}(\frac{15}{re} + \frac{k}{(3,715*d)})^2}" />

hydraulisch rau

<img src="https://latex.codecogs.com/svg.image?(400*\frac{d}{k}*log_{10}(3,715*\frac{d}{k})&space;<&space;re):&space;\lambda&space;=&space;\frac{0,25}{log_{10}(3,715*&space;\frac{d}{k})^2}" title="(400*\frac{d}{k}*log_{10}(3,715*\frac{d}{k}) < re): \lambda = \frac{0,25}{log_{10}(3,715* \frac{d}{k})^2}" />
[einheitenlos]

> Reynoldszahl re [einheitenlos]

> Rohrinnendurchmesser d [m]

> Rohrrauheit k [m oder mm]

## Druckverluste in einem Knoten <img src="https://latex.codecogs.com/svg.image?l_{Knoten}" title="l_{Knoten}" />
Der Druckverlust an einem Knoten ist das Maximum aller Druckverluste der angeschlossenen Rohre. Sollte kein Rohr angeschlossen sein, ist der Druckverlust 0.
[Bar]


## Wärmeverlust im Rohr
<img src="https://latex.codecogs.com/svg.image?Q_v&space;=&space;\frac{4\pi&space;l&space;(\frac{flow_{in}&plus;flow_{out}}{2}&space;-T_{ground})}{\frac{1}{\lambda&space;_{pipe}}ln(\frac{r_{out}}{r_{in}})&space;&plus;&space;\frac{1}{\lambda&space;_{ground}}&space;ln(\frac{4(r_{out}&space;&plus;&space;h_{ue})}{r_{out}})&plus;&space;\frac{1}{\lambda&space;_{ground}}ln(((\frac{2(r_{out}&plus;h_{ue})}{a&space;&plus;&space;2r_{out}})^2)&plus;1)^{0,5})}" title="Q_v = \frac{4\pi l (\frac{flow_{in}+flow_{out}}{2} -T_{ground})}{\frac{1}{\lambda _{pipe}}ln(\frac{r_{out}}{r_{in}}) + \frac{1}{\lambda _{ground}} ln(\frac{4(r_{out} + h_{ue})}{r_{out}})+ \frac{1}{\lambda _{ground}}ln(((\frac{2(r_{out}+h_{ue})}{a + 2r_{out}})^2)+1)^{0,5})}" />
[W]

> Länge der Leitung l [m]

> Vorlauftemperatur <img src="https://latex.codecogs.com/svg.image?flow_{in}" title="flow_{in}" /> [°C]

> Rücklauftemperatur <img src="https://latex.codecogs.com/svg.image?flow_{out}" title="flow_{out}" /> [°C]

> Bodentemperatur <img src="https://latex.codecogs.com/svg.image?T_{ground}" title="T_{ground}" /> [°C]

> Innenradius des Rohrs <img src="https://latex.codecogs.com/svg.image?r_{in}&space;=&space;0,5&space;d" title="r_{in} = 0,5 d" /> [m] mit Durchmesser d des Rohrs

> Außenradius des Rohrs <img src="https://latex.codecogs.com/svg.image?r_{out}&space;=&space;r_{in}&space;+&space;Dicke&space;der&space;Isolierung" title="r_{out} = r_{in} + Dicke der Isolierung" /> [m] 

> Wärmeleitfähigkeit des Dämmmaterials <img src="https://latex.codecogs.com/svg.image?\lambda&space;_{pipe}&space;=&space;0,03" title="\lambda _{pipe} = 0,03" /> [W/(m*K)]

> Wärmeleitfähigkeit des Bodens <img src="https://latex.codecogs.com/svg.image?\lambda&space;_{ground}&space;=&space;1,2" title="\lambda _{ground} = 1,2" /> [W/(m*K)]

> mittlere Überdeckungshöhe der vergrabenen Rohrleitung <img src="https://latex.codecogs.com/svg.image?h_{ue}" title="h_{ue}" /> [m] 

> Abstand zwischen der Vorlauf- und Rücklaufleitung a [m] 

## benötigte Pumpleistung Q_pump
<img src="https://latex.codecogs.com/svg.image?Q_{Pump}&space;=&space;l_{Druck}&space;*&space;100.000*&space;vs" title="Q_{Pump} = l_{Druck} * 100.000 * vs" />
[W]

> Druckverlust in den Rohrleitungen <img src="https://latex.codecogs.com/svg.image?l_{Druck}" title="l_{Druck}" /> [Bar]

> Volumenstrom vs [m^3/s]

## in einem Knoten maximal benötigte Pumpleistung
entspricht der maximal benötigten Pumpleistung in allen Rohren.

<img src="https://latex.codecogs.com/svg.image?Q_{Knoten}&space;=&space;(l_{Druck}&space;&plus;&space;l_{Knoten})&space;*&space;100.000&space;*&space;vs" title="Q_{Knoten} = (l_{Druck} + l_{Knoten}) * 100.000 * vs" />
[W]

> Druckverlust im Rohr <img src="https://latex.codecogs.com/svg.image?l_{Druck}" title="l_{Druck}" /> [Bar]

> am Knoten angeschlossener maximaler Druckverlust <img src="https://latex.codecogs.com/svg.image?l_{Knoten}" title="l_{Knoten}" /> [Bar]

> Volumenstrom vs [m^3/s]

## Allokierte Temperatur T_all
<img src="https://latex.codecogs.com/svg.image?\dpi{110}&space;T_{all}&space;=&space;\frac{T_D&space;&plus;&space;0,5&space;T_{D-1}&space;&plus;&space;0,25&space;T_{D-2}&space;&plus;&space;0,125&space;T_{D-3}}{1&space;&plus;&space;0,5&space;&plus;&space;0,25&space;&plus;&space;0,125}" title="T_{all} = \frac{T_D + 0,5 T_{D-1} + 0,25 T_{D-2} + 0,125 T_{D-3}}{1 + 0,5 + 0,25 + 0,125}" height="60"/>  [C]

> mit <img src="https://latex.codecogs.com/svg.image?\dpi{110}&space;T_{D-i}&space;" title="T_{D-i} " height="14" /> als Tagesmittelwert von vor i Tagen [C]

# Kostenfunktionen
## Annuitätenfaktor
<img src="https://latex.codecogs.com/svg.image?ann&space;=&space;(\frac{1&plus;wacc}{100})^{ld}&space;*&space;\frac{\frac{wacc}{100}}{(\frac{1&plus;wacc}{100})^{ld}-1}" title="ann = (\frac{1+wacc}{100})^{ld} * \frac{\frac{wacc}{100}}{(\frac{1+wacc}{100})^{ld}-1}" /> 

> Lebensdauer des Netzes/Erzeugungsanlage ld [a]

> Weighted Average Cost of Capital (durchschnittliche Kapitalkosten) wacc

## gesamte Netzinvestitionskosten
<img src="https://latex.codecogs.com/svg.image?k_{netz,inv}&space;=&space;\sum&space;p_r&space;l" title="k_{netz,inv} = \sum p_r l" />
[€]

> Rohrkosten <img src="https://latex.codecogs.com/svg.image?p_r" title="p_r" /> [€/m]

> Länge der Rohrleitung l [m]

## Netzinvestitionskosten - Annuität
<img src="https://latex.codecogs.com/svg.image?k_{netz,&space;ann}&space;=&space;k_{netz,inv}&space;*&space;ann_{netz}" title="k_{netz, ann} = k_{netz,inv} * ann_{netz}" /> [€]

> gesamte Netzinvestitionskosten <img src="https://latex.codecogs.com/svg.image?k_{netz,inv}" title="k_{netz,inv}" /> [€]

> Annuitätsfaktor des Netzes <img src="https://latex.codecogs.com/svg.image?ann_{netz}" title="ann_{netz}" /> (wird mit der Lebensdauer des Netzes über eine folgende Formel bestimmt)

## Operationskosten des Netzes
Anhand eines Parameters wird mit der Kostenfunktion, die in den Metadaten der Anwendung angegeben wird, die Operationskosten bestimmt.
<img src="https://latex.codecogs.com/svg.image?k_{netz,&space;oper}&space;=&space;kostenfunktion(k_{netz,&space;inv})" title="k_{netz, oper} = kostenfunktion(k_{netz, inv})" />

> gesamte Netzinvestitionskosten <img src="https://latex.codecogs.com/svg.image?k_{netz,inv}" title="k_{netz,inv}" /> [€]

## gesamte Pumpinvestitionskosten
Anhand von Parametern wird mit der Kostenfunktion, die in den Metadaten der Anwendung angegeben wird, die gesamten Investitionskosten bestimmt.
<img src="https://latex.codecogs.com/svg.image?k_{pump,&space;inv}&space;=&space;kostenfunktion(\frac{Q_{max}}{1.000*eff_{hydr}*eff_{el}})" title="k_{pump, inv} = kostenfunktion(\frac{Q_{max}}{1.000*eff_{hydr}*eff_{el}})" />
[€]

> maximal benötigte Pumpleistung <img src="https://latex.codecogs.com/svg.image?Q_{max}" title="Q_{max}" /> [W]

> hydraulischer Wirkungsgrad <img src="https://latex.codecogs.com/svg.image?eff_{hydr}" title="eff_{hydr}" /> 

> elektrischer Wirkungsgrad <img src="https://latex.codecogs.com/svg.image?eff_{el}" title="eff_{el}" /> 

## Pumpinvestitionskosten - Annuität
<img src="https://latex.codecogs.com/svg.image?k_{pump,&space;ann}&space;=&space;k_{pump,inv}&space;*&space;ann_{pump}" title="k_{pump, ann} = k_{pump,inv} * ann_{pump}" /> [€]

> gesamte Pumpinvestitionskosten <img src="https://latex.codecogs.com/svg.image?k_{pump,inv}" title="k_{pump,inv}" /> [€]

> Annuitätsfaktor der Pumpe <img src="https://latex.codecogs.com/svg.image?ann_{pump}" title="ann_{pump}" /> (wird mit der Lebensdauer der Pumpe über eine folgende Formel bestimmt)

## Operationskosten der Pumpe
<img src="https://latex.codecogs.com/svg.image?k_{pump,&space;oper}&space;=&space;\frac{Q}{1.000*eff_{hydr}*eff_{el}}*k_{el}" title="k_{pump, oper} = \frac{Q}{1.000*eff_{hydr}*eff_{el}}*k_{el}" />

> benötigte Pumpleistung im gesamten Jahr Q [Wh]

> hydraulischer Wirkungsgrad <img src="https://latex.codecogs.com/svg.image?eff_{hydr}" title="eff_{hydr}" /> 

> elektrischer Wirkungsgrad <img src="https://latex.codecogs.com/svg.image?eff_{el}" title="eff_{el}" /> 

> Stromkosten <img src="https://latex.codecogs.com/svg.image?k_{el}" title="k_{el}" /> [€/kWh]

## Wärmeverlustkosten
<img src="https://latex.codecogs.com/svg.image?k_{qloss}&space;=&space;\frac{Q_v}{1.000}&space;*&space;k_{erz}" title="k_{qloss} = \frac{Q_v}{1.000} * k_{erz}" /> [€]

> Wärmeverlust <img src="https://latex.codecogs.com/svg.image?Q_v" title="Q_v" /> [bar]

> Wärmeerzeugungskosten <img src="https://latex.codecogs.com/svg.image?k_{erz}" title="k_{erz}" /> [€/bar]

## gesamte Investitionskosten - Annuität
Für die gesamten Investitionskosten werden die des Netzes und der Pumpe addiert.

<img src="https://latex.codecogs.com/svg.image?k_{ges,&space;inv}&space;=&space;k_{netz,&space;inv}&space;&plus;&space;k_{pump,&space;inv}" title="k_{ges, inv} = k_{netz, ann} + k_{pump, ann}" /> [€]

> Netzinvestitionskosten - Annuität <img src="https://latex.codecogs.com/svg.image?k_{netz,ann}" title="k_{netz,ann}" /> [€]

> Pumpinvestitionskosten - Annuität <img src="https://latex.codecogs.com/svg.image?k_{pump,ann}" title="k_{pump,ann}" /> [€]

## gesamte Operationskosten
Wie für die gesamten Investitionskosten werden für die Operationskosten, die Operationskosten des Netzes und der Pumpe sowie die Wärmeverlustkosten addiert

<img src="https://latex.codecogs.com/svg.image?k_{ges,&space;oper}&space;=&space;k_{netz,&space;oper}&space;&plus;&space;k_{pump,&space;oper}&space;&plus;&space;k_{qloss}" title="k_{ges, oper} = k_{netz, oper} + k_{pump, oper} + k_{qloss}" />[€]

> Netzoperationskosten <img src="https://latex.codecogs.com/svg.image?k_{netz,oper}" title="k_{netz,oper}" /> [€]

> Pumpoperationskosten <img src="https://latex.codecogs.com/svg.image?k_{pump,oper}" title="k_{pump,oper}" /> [€]

> Wärmeverlustkosten <img src="https://latex.codecogs.com/svg.image?k_{qloss}" title="k_{qloss}" /> [€]