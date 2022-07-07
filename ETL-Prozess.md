# Einleitung

Der ETL-Prozess wurde mit folgenden Schritten ausgeführt:

1. Identifikation der redundante und fehlende Daten. Die Ergebnisse zu diesem Abschnitt sind in [Datenqualität](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenqualität) dargestellt
2.  Untersuchung der erhaltenen Informationen auf die kritischen Daten, die wegen Datenmissbrauch und Sicherheitsstandards anonymisierten oder gelöscht werde. In der [Datenschutzfolgeabschätzung] (https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenschutzfolgeabschätzung) ist die Risikoanalyse beschrieben. 
3. Identifikation der Abhängigkeit der Daten in der Tabellen
4. Durchführung den notwendigen Schritten zur Transformation der Daten in das Sternschema


Für den Aufbau des Sternschemas haben wir folgende Transformationsschritte durchgeführt:
1. Die [Datenbanktabellen ](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen) _conditions_, _medications_, _procedures_, _observations_ erhalten einen Primärschlüssel zur eindeutigen Identifizierung jeder Datenzeile. Hiefür wurden neue Tabelle durch den Ausdruck _new gekennzeichnet. Bei der Erstellung erhalten sie einen zusätzlichen Primärschlüssel mit der automatischen Generierung und werden mit den Daten aus der alten Tabellen befühlt.

![Brustkrebsdaten](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Daten_schema/Brustkrebsdaten.png) 

# Anonymisierung der Daten

Bei der Erstellung des Datenmodells wurden die kritischen Daten nicht in die neue Tabelle übernommen. Die Informationen über Name, Nachname, Pass, Führerschein und Adresse wurden aus der Daten gelöscht, sodass die Patienten nur Anhang des Primärschlüssels identifizierbar sind.
  

# Aufbau des Sternschemas
Das Sternschema für das Datenmodel ist geeignet für die Beantwortung unsere [Fragestellung](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Fragestellung). Das Model besteht aus einer Faktentabelle und mehrerer Dimensionstabellen. 


![Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Daten_schema/Sternschema.png) 
