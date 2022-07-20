
# Einleitung

Wir sind ein Pharmaunternehmen _Health future_ und sind daran interessiert, den Prozess der Heilung von den Patienten mit Krebskrankheiten besser zu verstehen. Dafür stehen wir mit dem Krebszentrum "Gesund werden" im Verbindung. Unser Ziel ist es die Daten über die Diagnosen, Prozeduren und Medikamenten zu erhalten, um die Zusammenhänge zwischen der Diagnose und den Behandlungen zu indizieren und verstehen. Wir wollen untersuchen, ob die Patienten mit gleichen Diagnosen auch gleich Behandlungen haben. In unsere Studie fokussieren wir uns auf die Patienten mit Brustkrebs.   

Die Daten, die wir vom Krebszentrum erhalten habe, befinden sich in Google Drive in der Ordner [Brustkrebs Daten](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe):

Zur Verfügung wurden uns die folgenden Tabellen gestellt:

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
patients.csv | Patientendaten Masterdatei
payer_transitions.csv | Versicherungsbezogene Patientendaten
payers.csv | Zahlungsbezogene Daten.
procedures.csv | Patientenbezogene Daten zu Operationen und Prozeduren
providers.csv | Arzt- und Krankenhaubezogene Registerdaten
supplies.csv | Verbrauchsmaterialen

Die *.csv Dateien careplans und disease enthalten keine Information, daher nehmen wir die Datei conditions als Erkrankungszustand. Zusätzlich wählen wir für unsere Untersuchung die Dateien: medications, procedures, observations. Auch die Tabelle patients, mit den patientenbezogenen Daten, benötigen wir für die Studie.


***

# Datenbank Implementierung

Die ausgewählte *.csv Dateien werde in SQLITE-Datenbank geladen. Die Entwicklung des SQL-Codes zur Implementierung der Datenbank (DB) erfolgte Plattform-unabhängig soweit möglich. 

## SQL-Code

Die SQL-Statements zur Erstellung der Tabellen und Schlüsselbeziehungen finden sich in folgenden Notebook: [BreastCancer.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/BreastCancer.ipynb)

## Datentypen und Schlüsselbeziehungen

Verschiedene Maßnahmen werden sicherstellen, z.B. [Unit Tests](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/sqliteDatabaseUnitTest.py), dass alle Daten der *.csv Dateien in die Datenbank eingetragen werden. Alle Attribute in jeder Tabelle werden untersucht, um einen sinnvollen Datentypen dafür auszuwählen. Alle Tabellen haben eine Verbindung durch Attribute patients_ID.

## Detaillierte Information über die einzelnen Tabellen

* [patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)
* [conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)
* [medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)
* [procedures](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures)
* [observations](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations)

Die Tabellen in der Datenbank enthalten die gleichen Namen. Den Zusammenhang zwischen den Daten ist mit dem ER-Diagramm visualisiert:

![Brustkrebsdaten](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Daten_schema/Brustkrebsdaten.png) 




