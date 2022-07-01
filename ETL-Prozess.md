# Einleitung

Die Daten wurden auf redundante und fehlende Daten untersucht. Die Ergebnisse sind in [Datenqualität](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenqualität) dargestellt.  




Für den Aufbau des Sternschemas haben wir folgende Transformationsschritte durchgeführt:
1. Die [Datenbanktabellen ](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen) _conditions_, _medications_, _procedures_, _observations_ erhalten einen Primärschlüssel zur eindeutigen Identifizierung jeder Datenzeile. Hiefür wurden neue Tabelle durch den Ausdruck _new gekennzeichnet. Bei der Erstellung erhalten sie einen zusätzlichen Primärschlüssel mit der automatischen Generierung und werden mit den Daten aus der alten Tabellen befühlt.

![Brustkrebsdaten](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Daten_schema/Brustkrebsdaten.png) 

# Aufbau des Sternschemas
Das Sternschema als Datenmodel ist geeignet für die Beantwortung unsere Fragestellung. Das Model besteht aus einer Faktentabelle und mehrerer Dimensionstabellen. 

![Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Daten_schema/Sternschema.png) 
