# Einleitung

Der ETL-Prozess wurde mit folgenden Schritten ausgeführt:

1. Identifikation der redundanten und fehlenden Daten. Die Ergebnisse zu diesem Abschnitt sind in [Datenqualität](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenqualität) dargestellt.
2. Untersuchung der erhaltenen Informationen auf kritische Daten, die wegen Datenmissbrauch und Sicherheitsstandards anonymisiert oder gelöscht werden müssen. In der [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenschutzfolgeabschätzung) ist die Risikoanalyse beschrieben. 
3. Identifikation der Abhängigkeit der Daten in den Tabellen. Die Daten und ihre Abhängigkeit sind im [Modell der Brustkrebsdaten](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Modell-der-Brustkrebsdaten) beschrieben.
4. Durchführung der notwendigen Schritten zur Transformation der Daten in das Sternschema.
<br>

             ![](https://www.itwissen.info/lex-images/ETL-Prozess-Extraktion-Transformation-Ladung.png)

# Dokumentation der Schritte zur Erstellung des Datenschemas

Für den Aufbau des Sternschemas haben wir folgende Transformationsschritte durchgeführt:
 
1. Die [Datenbanktabellen ](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen) _conditions_, _medications_, _procedures_, _observations_ und _patients_ stehen mit dem Attribut Patient_Id in Abhängigkeit zu einander, wie in der folgenden Abbildung dargestellt. 

![Brustkrebsdaten](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Daten_schema/Brustkrebsdaten.png) 

Das Sternschema für das Datenmodell ist geeignet zur Beantwortung unserer [Fragestellung](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Fragestellung). Das Modell besteht aus einer Faktentabelle und mehreren Dimensionstabellen. 

2. Anonymisierung der Daten
Bei der Erstellung des Datenmodells wurden die kritischen Daten nicht in die neue Tabelle übernommen. Die Informationen über _Name, Nachname, Ausweis, Führerschein_ und _Adresse_ wurden aus den Daten gelöscht, sodass die Patienten nur anhand des Primärschlüssels identifizierbar sind. Aus der Information des Geburtsdatums wurde nur das Geburtsjahr in die neue Tabelle übernommen. Nach der Anonymisierung entsteht eine neue Dimensionstabelle _patients_new_, die alle benötigten Daten für unsere Studie beinhaltet:
* [Mappingtabelle patients_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-patients_new)


3. Die Tabellen [_conditions_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions), [_medications_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications), [_procedures_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures), [_observations_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations) werden mit den Primärschlüsselattribiuten _MEDICATIONS_ID_, _PROCEDURES_ID_, _OBSERVATIONS_ID_, _CONDITIONS_ID_ zur eindeutigen Identifizierung jeder Datenzeile versehen. Hiefür wurden neue Tabellen durch den Ausdruck _new gekennzeichnet. Bei der Erstellung erhalten sie automatisch generierte Primärschlüssel und werden mit den Daten aus den alten Tabellen befüllt.

Zur Übersicht aller Forschungsdaten werden die einzelnen Mapping-Tabellen dargestellt:

* [Mappingtabelle conditions_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-conditions_new)
* [Mappingtabelle procedures_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-procedures_new)
* [Mappingtabelle observations_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-observations_new)
* [Mappingtabelle medications_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-medications_new)


4. Erstellung der Faktentabelle:

Die Faktentabelle _patient_careplans_ entsteht, indem wir nur die Patienten mit den Krankheitszuständen aus der Tabelle [_conditions_new_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-conditions_new) nehmen und diese verknüpfen mit den Tabellen [_medications_new_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-medications_new), [_procedures_new_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-procedures_new) und [_observations_new_](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-observations_new). Die Primärschlüssel _PATIENT_ID_, _MEDICATIONS_ID_, _PROCEDURES_ID_, _OBSERVATIONS_ID_, _CONDITIONS_ID_ werden als Fremdschlüssel zu den Tabellen _patients_new_, _conditions_new_, _medications_new_, _procedures_new_, _observations_new_ referenziert. Die Ergebnisse werden anschließend in der neuen Tabelle _patient_careplans_ vereinigt. Die Faktentabelle erhält den neuen Primärschlüssel _CAREPLAN_ID_.

 * [Mappingtabelle patient_careplans](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-patient_careplans) 

# Datenmodell nach dem ETL-Prozess:

![Sternschema](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Daten_schema/Sternschema.png) 


Die Transaktionen der Daten werden im folgenden Notebook: [Transform.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Code/Transform.ipynb) durchgeführt.
