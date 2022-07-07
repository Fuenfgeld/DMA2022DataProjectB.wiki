# Einleitung

Der ETL-Prozess wurde mit folgenden Schritten ausgeführt:

1. Identifikation der redundante und fehlende Daten. Die Ergebnisse zu diesem Abschnitt sind in [Datenqualität](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenqualität) dargestellt
2.  Untersuchung der erhaltenen Informationen auf die kritischen Daten, die wegen Datenmissbrauch und Sicherheitsstandards anonymisierten oder gelöscht werde. In der [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenschutzfolgeabschätzung) ist die Risikoanalyse beschrieben. 
3. Identifikation der Abhängigkeit der Daten in der Tabellen. Die Daten und dessen Abhängigkeit sind in [Modell der Brustkrebsdaten](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Modell-der-Brustkrebsdaten) dokumentiert.
4. Durchführung den notwendigen Schritten zur Transformation der Daten in das Sternschema


# Dokumentation der Schritte zur Erstellung des Datenschemas

Für den Aufbau des Sternschemas haben wir folgende Transformationsschritte durchgeführt:
 
1. Die [Datenbanktabellen ](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen) _conditions_, _medications_, _procedures_, _observations_ und _patients_ stehen mit dem Attribut Patient_Id in der Abhängigkeit zu ein andere, wie es auf der folgenden Anbindung dargestellt. 

![Brustkrebsdaten](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Daten_schema/Brustkrebsdaten.png) 

Das Sternschema für das Datenmodel ist geeignet für die Beantwortung unsere [Fragestellung](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Fragestellung). Das Model besteht aus einer Faktentabelle und mehrerer Dimensionstabellen. 

2. Anonymisierung der Daten
Bei der Erstellung des Datenmodells wurden die kritischen Daten nicht in die neue Tabelle übernommen. Die Informationen über Name, Nachname, Pass, Führerschein und Adresse wurden aus der Daten gelöscht, sodass die Patienten nur Anhang des Primärschlüssels identifizierbar sind. Aus der Information aus dem Geburtsdatum wurde nur das Jahr in die neue Tabelle übernommen. Nach der Anonymisierung entsteht eine neue Dimensionstabelle _patients_new_, die alle benötigte Daten für unsere Studie beinhaltet:
* [Mappingtabelle patients_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-patients_new)


3. Die Tabellen [_conditions_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions), [_medications_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications), [_procedures_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures), [_observations_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations) erhalten einen Primärschlüssel _MEDICATIONS_ID_, _PROCEDURES_ID_, _OBSERVATIONS_ID_, _CONDITIONS_ID_ zur eindeutigen Identifizierung jeder Datenzeile. Hiefür wurden neue Tabelle durch den Ausdruck _new gekennzeichnet. Bei der Erstellung erhalten sie einen zusätzlichen Primärschlüssel mit der automatischen Generierung und werden mit den Daten aus der alten Tabellen befühlt.

Zur Übersicht aller Daten, die in die Forschungsdatenbasis beinhalten werden, sind die einzelnen Mapping-Tabellen dargestellt:

* [Mappingtabelle conditions_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-conditions_new)
* [Mappingtabelle procedures_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-procedures_new)
* [Mappingtabelle observations_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-observations_new)
* [Mappingtabelle medications_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-medications_new)


4. Erstellung der Faktentabelle:

Die Faktentabelle _patient_careplans_ entsteht, indem wir nur die Patienten mit den Kondition aus der Tabelle [_conditions_new_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions_new) nehmen und verknüpfen mit den Tabellen [_medications_new_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications_new), [_procedures_new_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures_new) und [_observations_new_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations_new) getrennt. Die Primärschlüssel _PATIENT_ID_, _MEDICATIONS_ID_, _PROCEDURES_ID_, _OBSERVATIONS_ID_, _CONDITIONS_ID_ werden als Fremdschlüssel zu den Tabellen _patients_new_, _conditions_new_, _medications_new_, _procedures_new_, _observations_new_ referenziert. Die Ergebnisse werden anschließend in einer neuen Tabelle _patient_careplans_ vereinigt. Die Faktentabelle erhalt einen neuen Primärschlüssel _CAREPLAN_ID_.

 * [Mappingtabelle patient_careplans](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-patient_careplans) 

# Datenmodell nach ETL-Prozess:

![Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Daten_schema/Sternschema.png) 


Die Transaktionen der Daten sind in folgenden Notebook: [BreastCancer.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/BreastCancer.ipynb) durchgeführt.
