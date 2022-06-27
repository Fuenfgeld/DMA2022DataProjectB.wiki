# Einleitung

Die Daten wurden auf redundante und fehlende Daten untersucht. Die Ergebnisse sind in [Datenqualität](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenqualität) dargestellt.  


# Aufbau des Sternschemas
Das Sternschema als Datenmodel ist geeignet für die Beantwortung unsere Fragestellung. Das Model besteht aus ein Faktentabelle und mehrere Dimensionstabellen. 

Für die Aufbau des Sternschema habe wir folgende Transformationschritte durchgeführt:
1. Tabellen [conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions), [medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications),[procedures](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures), [observations](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations) erhalten einen primär-Schlüssel für die eindeutige Identifizierung jeder Zeile. Dafür wurden neue Tabelle durch den Ausdruck _new gekennzeichnet. Bei der Erstellung erhalten sie zusätzlich primäre-schlüßhel mit der automatische Gererierung und werden aber mit den Daten aus der alten Tabellen befühlt.