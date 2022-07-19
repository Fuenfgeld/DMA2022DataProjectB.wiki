## Inhaltsverzeichnis

1. [Administrative Daten](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenmanagementplan#1-administrative-daten)
1. [Verantwortlichkeiten](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenmanagementplan#2-verantwortlichkeiten-kontaktdaten)
1. [Datenmanagement](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenmanagementplan#3-datenmanagement)

***

## 1. Administrative Daten

<b id="docs-internal-guid-4e561d86-7fff-3d02-cbcb-379557c3bd69" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: -5.4pt;">


Projekt |Beschreibung
-- | --
Projektname | DMA2022DataProjectB
Projekttitel |Analyse von Brustkrebsdaten
Projektbeschreibung mit Datensatzbeschreibung | Studie über Patienten, die an Brustkrebs erkrankt sind und einen korrolierenden Erkrankungszustand zueinander aufweisen, auch die gleiche Behandlung bzw. Medikation erhalten
Projektlaufzeit |von 02.06.2022 bis 21.07.2022
Datum der Erstellung/Änderung DMP | 19.07.2022
Version | 3.0
</div></b>

***

## 2. Verantwortlichkeiten (Kontaktdaten)

<b id="docs-internal-guid-9fdb7b68-7fff-1628-0f6d-03836a2b50f7" style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-weight: normal;"><div dir="ltr" align="left" style="margin-left: -5.4pt;">

Rolle | Name | Kommentar | Kontaktdaten 
-- | -- | -- | --
Forscher, Datenmanager | Shayan Mohajerani  |Datenmanagementorganisation, Datenspeicherung und Langzeitarchivierung, Datenanalyse | shayan.mohajerani@master-bids.de
Forscher, Datenmanager | Christian Singer  |Datenmanagementorganisation, Datenspeicherung und Langzeitarchivierung, Datenanalyse | christian.singer@master-bids.de
Forscher, Datenmanager | Mariia Robota   |Datenmanagementorganisation, Datenspeicherung und Langzeitarchivierung, Datenanalyse | mariia.robota@master-bids.de
Forscher, Datenmanager | Ahmad Al-Taie  |Datenmanagementorganisation, Datenspeicherung und Langzeitarchivierung, Datenanalyse | ahmad.al-taie@master-bids.de

</div></b>

***

## 3. Datenmanagement
### 3.1. Datenerhebung (Daten generieren und bearbeiten)

#### A. Beschreibung der zu erhebenden Forschungsdaten

Wir sind ein Pharmaunternehmen und sind daran interessiert, den Prozess der Heilung von den Patienten mit Krebskrankheiten besser zu verstehen. Dafür stehen wir mit dem Krebszentrum "Gesund werden" im Verbindung. Unser Ziel ist es die Daten über die Diagnosen, Prozeduren und Medikamenten zu erhalten, um die Zusammenhänge zwischen der Diagnose und den Behandlungen zu indizieren und verstehen. Wir wollen untersuchen, ob die Patienten mit gleichen Diagnosen auch gleich Behandlungen haben. In unsere Studie fokussieren wir uns auf die Patienten mit Brustkrebs.

Die Daten, die wir vom Krebszentrum erhalten haben, befinden sich in Google Drive in der Ordner [Brustkrebs Daten](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe).

#### B. Verarbeitungsschritte der Rohdaten und Datenanalyse

Die Qualität der Daten wurde in dem Abschnitt [Datenqualität](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenqualität) untersucht. Die Beschreibung der Daten und der Abhängigkeit finden sich im [Modell der Krebsdaten](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Modell-der-Brustkrebsdaten).

Die Daten aus der ausgewählten Tabellen werden mithilfe sqlite in eine Datenbank für weitere Analyse geladen. Alle durchgeführte Schritte sind in folgenden Notebook [BreastCancer.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/BreastCancer.ipynb) aufgeführt. 

Alle Transformationen mit der Daten sind im Anschnitt [ETL Prozess](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/ETL-Prozess) beschrieben. 

#### C. Maßnahmen zur Qualitätssicherung
Die Risikoanalyse ist im Abschnitt [Datenschutzfolgeabschätzung](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenschutzfolgeabschätzung) dokumentiert.

### 3.2. Datenspeicherung und Datenzugriff (erster Entwurf, wird fortlaufend angepasst)
 
Datenspeicherung: Die Speicherung der Daten erfolgt zunächst als einzelne *.CSV Tabellen, die auf Google-Drive bzw. im [Github-Repo](https://github.com/Fuenfgeld/DMA2022DataProjectB/tree/main/BreastCancerData) abgelegt sind.
 
Schreibzugriff auf die Shared-Drive Funktionen erhalten die Mitglieder der Studie.
Nach erfolgreichem ETL-Vorgang, erfolgt die Ablage der entstandenen Data Warehouse[1] Datenbank in einen öffentlich zugänglichen Google-Drive-Ordner/Github.

Die Daten sind eindeutig identifizierbar.

Versionierung: 
Auf Github sind die Daten durch Githubs Versionierungsmechanismus versioniert. 
Auf Google Drive sind die Daten nicht versioniert, liegen also stets nur in der aktuellsten Form in Google Drive vor.

Organisation und Dokumentation:
Die Projektdokumentation erfolgt über die Wiki-Funktion von GitHub.
Die Projektorganisation erfolgt mittels Aufgabenzuweisungen auf [GitHub](https://github.com/Fuenfgeld/DMA2022DataProjectB/projects/1).

Datenerhaltung/Sicherungskopie:
Die Daten auf Google Drive und GitHub werden von den Betreibern Google/Github gesichert, welche auch eine redundante Speicherung in einer verteilten Datenbank vorsehen. Zusätzliche Sicherungskopien werden nicht angelegt, jedoch sind die Rohdaten ebenfalls auf den lokalen Rechnern der Gruppenmitglieder gespeichert.

Zugriffssicherheit: 
Sowohl die Daten, welche auf Github abgelegt sind als auch die Google-Drive-Daten sind öffentlich einsehbar, Schreibzugriff haben in beiden Fällen jedoch nur die Gruppenmitglieder (in Github hat außerdem noch Maximilian Fünfgeld als Ersteller des Repositoriums Schreibzugriff). 
Eine Verschlüsselung erfolgt, der Einfachheit halber, nicht.


[1] Data Warehouse: eine für Analysezwecke optimierte zentrale Datenbank, die Daten aus mehreren, in der Regel heterogenen Quellen zusammenführt

### 3.3. Datendokumentation und Metadaten erstellen
A. Dokumentation der Forschungsdaten
Es folgt eine kurze Beschreibung der verwendeten Tabellen hinsichtlich deren Informationsgehaltes und der Schemata sowie Metatdaten. 

  1. Tabelle [Patients](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe)

     Die Tabelle beinhaltet Informationen zu einem Patienten, welcher durch das Attribut id identifiziert 
     eindeutig beschrieben wird. Weiterhin finden sich personenbezogene Daten wie Vor- und Nachname, 
     Geschlecht und vollständige Adresse. Des Weiteren auch zwei Attribute bezüglich Krankenversicherung des 
     jeweiligen Patienten welche Informationen zu den Krankeversicherungskosten (HEALTHCARE_EXPENSES) und 
     abgedeckten Krankenversicherungskosten (HEALTHCARE_COVERAGE) findet.

  2. Tabelle [Condition](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe)

     Die Tabelle beinhaltet Informationen zu der Kondition von Patienten. Ein Patient wird hierbei über das 
     Attribut id aus der Tabelle Patient identifiziert. Die Kondition des ist notiert als eine SNOMED CT id und  
     durch das Attribut Beschreibung (DESCRIPTION) in Schrift notiert.
 

  3. Tabelle [Procedures](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe)

     Die Tabelle beinhaltet Infornmationen zu den Vorgehen bei entsprechender Krankheit eines Patienten. 
     Hierbei kann ein Patient auch mehrmals referenziert werden, da unterschiedliche Konditionen vorliegen 
     können oder bei wiederauftreten eine erneute Behandlung erforderlich ist. Das Vorgehen wird durch eine 
     SNOMED CT (Procedure) Id und deren korrespondieren Beschreibung festgehalten.
    

 4.  Tabelle [Observations](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe)

     Die Tabelle beinhaltet Informationen zu den medizinische Obversationen eines Patienten gekennzeichnet durch 
     die ID eines Patienten hinsichtlich eines Datums beschrieben durch das Attribut Datum (DATE). Das 
     Attribut Bechreibung (Description) enthält einen Wert zur Beschreibung des Zustandes eines Patienten ( 
     Wertebereich [QALY, DALY, QOLS] ) und dem berechnete Wert (VALUE).

 5.  Tabelle [Medications](https://drive.google.com/drive/u/1/folders/1-eU8beTG5fc4BYCmy1uRvLJvtzilXtGe)

     Die Tabelle beinhaltet Informationen zu den Medikamenten eines Patienten gekennzeichnet durch 
     die ID eines Patienten und die Attributen START und STOP in welcher Periode/Zeit die Medikamenten genommen wurden. Das 
     Attribut Beschreibung (Description) enthält den Namen des Medikaments.

### 3.4. Data Sharing
Data Sharing beschreibt den Umgang mit Anfragen auf Einsicht in die von uns durchgeführten Analysen und deren zugrundeliegenden Daten und Metadaten

#### A. Publikation, Verfügbarmachung der Daten
Bei den publizierten Daten handelt es sich, um Daten des Krebszentrums "Gesund werden". Mit der Genehmigung des Krebszentrums, planen wir diese Daten sowie den von uns geschriebenen Code in vollem Umfang verfügbar zu machen. Wir stimmen mit der Deklaration des an der Universität Stanford beheimateten WaveLabs überein die besagt, dass die Beschreibung der Vorgehensweise und Darstellung der Ergebnisse lediglich Werbung für die
wissenschaftliche Arbeit sind zu deren Umfang die gesamten notwendigen Bausteine gehören die zur Reproduktion jedes einzelnen Ergebnisses benötigt werden. Die Nutzungsbedingungen entsprechen der Apache 2.0 Lizenz.

#### B. Langzeitarchivierung
Wir möchten die Daten nach den FAIR Prinzipien auf lange Frist zugänglich machen. Die FAIR Prinzipien werden von den G20 Staaten und einer Reihe von renommierten Universitäten unterstützt. Die Prinzipien geben vor, dass man die gewünschten Daten innerhalb des Datensatzes leicht auffinden kann und diese dem Nutzer zugänglich sind, weiterhin sollen die Daten auf eine Art und Weise formatiert und beschrieben sein, welche deren Nutzung in Applikationen ohne große Hindernissen möglich machen. Die Daten müssen außerdem domänenspezifische 
Standards erfüllen (wie z.B einen hinreichenden Schutz der Privatsphäre und domänenkonforme Benennung) die deren Wiederverwendung in anderen Projekten begünstigen.
