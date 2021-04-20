Auf dieser Seite sind die Endpunkte der REST API erläutert. Diese werden aktuell von dem Frontend genutzt und könnten für Erweiterungen genutzt werden.

## Grid API
| Endpunkt      | `/api/grid/validate` | 
| ------------- |-------------| 
| Beschreibung  | Überprüft ob das übergebene Grid vollständig und korrekt ist. Sollte ein Fehler vorliegen, so wird eine Fehlernachricht ausgegeben. |
| Methode       | POST | 
| Body          | `GridRequest` |  
| Response      | Status 200 |  


| Endpunkt      | `/api/grid/verify` | 
| ------------- |-------------| 
| Beschreibung  | Überprüft ob das übergebene Grid bisher korrekt ist. Es werden noch nicht alle Prüfungen (etwa, dass alle Nodes verbunden sein müssen) geprüft. Sollte ein Fehler vorliegen, so wird eine Fehlernachricht ausgegeben. |
| Methode       | POST | 
| Body          | `GridRequest` |  
| Response      | Status 200 |  