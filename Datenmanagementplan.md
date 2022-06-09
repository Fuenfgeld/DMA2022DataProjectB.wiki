## Inhaltsverzeichnis
1. [Administrative Daten](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenmanagementplan#1-administrative-daten)
2. [Verantwortlichkeiten](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenmanagementplan#2-verantwortlichkeiten-kontaktdaten)
3. [Datenmanagement](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenmanagementplan#3-datenmanagement)
    1. [Datenerhebung](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenmanagementplan#31-datenerhebung-daten-generieren-und-bearbeiten)
    1. [Datenspeicherung und Datenzugriff](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenmanagementplan#32-datenspeicherung-und-datenzugriff)
    1. [Datendokumentation und Metadaten erstellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenmanagementplan#33-datendokumentation-und-metadaten-erstellen)
    1. [Data Sharing](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenmanagementplan#34-data-sharing)
 
***

## 1. Administrative Daten

<b id="docs-internal-guid-4e561d86-7fff-3d02-cbcb-379557c3bd69" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: -5.4pt;">

Projekt ID |2
-- | --
Projektname | DMA2022DataProjectB  
Projekttitel |  Analyse von Brustkrebsdaten
Projektbeschreibung mit Datensatzbeschreibung | Warum werden Daten erhoben ?Für wen nützlich ?
Projektlaufzeit (Beginn/Ende) |  von 02-06-2022 bis 07-07-2022
Forschungsförderer und –programm bzw. Eigenfinanzierung |  
Projektleiter ICON |  
Studienleiter (Principal Investigator), falls bekannt ORCID |  
Zuständige Ethikkommission,Votum |  
Relevante Policies (falls vorhanden) | Research Data Policy:Richtlinien für das Management von ForschungsdatenZ.B. DIZ Geschäftsordnung/Nutzungsordnung 
Datum der Erstellung/Änderung DMP, Version | <09-06-2022, Version 1.0>

</div></b>

***

## 2. Verantwortlichkeiten (Kontaktdaten)

<b id="docs-internal-guid-9fdb7b68-7fff-1628-0f6d-03836a2b50f7" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: -5.4pt;">

Rolle | Name / Kontaktdaten | Kommentar
-- | -- | --
Forscher, |   |  
DIZ, optional |   |  
Datenmanager |   | Organisation des Datenmanagements und der sicheren Speicherung und Langzeitarchivierung der generierten digitalen Forschungsdaten
Externe Partner |   |  

</div></b>

***

## 3. Datenmanagement
### 3.1. Datenerhebung (Daten generieren und bearbeiten)

#### A. Beschreibung der zu erhebenden Forschungsdaten

Die Daten sind in *.csv-Format in  [GoogleDrive](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe) gespeichert. Die Zugriffsrechte zu dem GoogleDrive haben nur die Teilnehmer des Kurses. 


ToDO
Folgende Tabellen werden für die Analyse verwenden:
1. [Patients](https://drive.google.com/drive/u/1/folders/1c5zy5-aPLTidKKS8JzVceoXQbSFKisrG) -> Patientendaten
2. [Condition](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe) -> Diagnosen
3. [Procedures](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe) -> Behandlungen
4. [Observations](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe) -> Auswirkung der Behandlung auf den Gesundheitszustand des Patienten 
5. [Medications](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe)	-> Medikamentengabe


#### B. Verarbeitungsschritte der Rohdaten und Datenanalyse
Transkription, Bereinigung, Anonymisierung

Die Daten aus der ausgewählten Tabellen werden mithilfe sqlite in einer Datenbank für weitere Analyse geladen.

Die statistische Analyse erfolgt mit …


#### C. Maßnahmen zur Qualitätssicherung
Die Qualität der Daten wird überprüft auf … mittels …

### 3.2. Datenspeicherung und Datenzugriff

#### A. Datenorganisation inklusive Versionierung
#### B. Datenerhaltung (inkl. Speicherung und Backup)
#### C. Zugriffssicherheit

### 3.3. Datendokumentation und Metadaten erstellen


### 3.4. Data Sharing
#### A. Publikation, Verfügbarmachung der Daten
#### B. Langzeitarchivierung


