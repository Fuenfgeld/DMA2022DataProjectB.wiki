
# Einleitung

Wir sind ein Pharmaunternehmen und sind daran interessiert, den Prozess der Heilung von den Patienten mit Krebskrankheiten besser zu verstehen. Dafür stehen wir mit dem Krebszentrum "Gesund werden" im Verbindung. Unser Ziel ist es die Daten über die Diagnosen, Prozeduren und Medikamenten zu erhalten, um die Zusammenhänge zwischen der Diagnose und den Behandlungen zu indizieren und verstehen. Wir wollen untersuchen, ob die Patienten mit gleichen Diagnosen auch gleich Behandlungen haben. In unsere Studie fokussieren wir uns auf die Patienten mit Brustkrebs.   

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
 
