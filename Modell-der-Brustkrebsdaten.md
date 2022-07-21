
# Einleitung

Wir sind das Pharmaunternehmen _Health future_ und sind daran interessiert, den Prozess der Heilung von Patienten mit Krebserkrangungen besser zu verstehen. Dafür stehen wir mit dem Krebszentrum "Gesund werden" in Verbindung. Unser Ziel ist es die Daten über die Diagnosen, Prozeduren und Medikamente zu erhalten, um die Zusammenhänge zwischen der Diagnose und den Behandlungen zu identifizieren und zu verstehen. Wir wollen untersuchen, ob die Patienten mit gleicher Diagnose auch die gleiche Behandlung erfahren. In unserer Studie fokussieren wir uns auf die Patienten mit Brustkrebs.   

Die Daten, die wir vom Krebszentrum erhalten haben, befinden sich in Google Drive im Ordner [Brustkrebs Daten](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe):

Die folgenden Tabellen wurden uns zur Verfügung gestellt :

Datei | Beschreibung
-- | --
careplans.csv | Keine Information in der Tabelle
conditions.csv | Patientenbezogener Erkrankungszustand
devices.csv | Patientenbezogene Medizinprodukte
disease.csv | Keine Information in der Tabelle
encounters.csv | Fallbezogene Daten
imaging_studies.csv | Keine Information in der Tabelle
immunizations.csv | Patientenbezogene Impfdaten
medications.csv | Patientenbezogene Medikamentendaten
observations.csv | Patientenbezogene Messwerte wie Laborparameter und Vitalzeichen
organizations.csv | Organisationsbezogene Daten zu Kliniken und Ambulanzen
patients.csv | Patientendaten 
payer_transitions.csv | Versicherungsbezogene Patientendaten
payers.csv | Zahlungsbezogene Daten
procedures.csv | Patientenbezogene Daten über Operationen und Prozeduren
providers.csv | Arzt- und Krankenhausbezogene Registerdaten
supplies.csv | Verbrauchsmaterialen

Die *.csv Dateien _careplans_ und _disease_ enthalten keine Informationen, daher nehmen wir die Datei _conditions_ als Erkrankungszustand. Zusätzlich wählen wir für unsere Untersuchung die Dateien: _medications, procedures, observations_. Auch die Tabelle _patients_, mit den patientenbezogenen Daten, benötigen wir für unsere Studie.


***

# Datenbank Implementierung

Die ausgewählten *.csv Dateien werden in eine SQLite-Datenbank geladen. Die Entwicklung des SQL-Codes zur Implementierung der Datenbank (DB) erfolgte Plattform-unabhängig soweit möglich. 

## SQL-Code

Die SQL-Statements zur Erstellung der Tabellen und Schlüsselbeziehungen finden sich im folgenden Notebook: [Transform.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Code/Transform.ipynb) 

## Datentypen und Schlüsselbeziehungen

Verschiedene Maßnahmen werden sicherstellen, z.B. [Unit Tests](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/sqliteDatabaseUnitTest.py), dass alle Daten der *.csv Dateien in die Datenbank eingetragen werden. Alle Attribute in jeder Tabelle werden untersucht, um einen sinnvollen Datentypen dafür auszuwählen. Alle Tabellen haben eine Verbindung zur Tabelle _patients_ durch das Attribut patients_ID.

## Detaillierte Informationen über die einzelnen Tabellen

* [patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)
* [conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)
* [medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)
* [procedures](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures)
* [observations](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations)

Die Tabellen in der Datenbank besitzen die gleichen Namen. Der Zusammenhang zwischen den Daten ist mit dem ER-Diagramm abgebildet:

![Brustkrebsdaten](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Daten_schema/Brustkrebsdaten.png) 
