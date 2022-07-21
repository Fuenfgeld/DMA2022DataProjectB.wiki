## Dimensionstabelle _patients_new_

Spaltenname | Datentyp | Eigenschaften | Quelldatenbank | Quelltabelle | Quellspalte
-- | -- | -- | -- | -- | --
Id | NVARCHAR(36) | PRIMARY KEY| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| Id
BIRTHDATE_YEAR | DATE | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| YEAR(BIRTHDATE)
DEATHDATE | DATE | DEFAULT NULL | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| DEATHDATE
SSN  | NVARCHAR(50) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| SSN
SUFFIX | NVARCHAR(10) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| SUFFIX
MAIDEN | NVARCHAR(50) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| MAIDEN
MARITAL | CHAR(1) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| MARITAL
RACE | NVARCHAR(10) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| RACE 
ETHNICITY | NVARCHAR(50) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| ETHNICITY
GENDER | CHAR(1) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| GENDER
BIRTHPLACE | NVARCHAR(50) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| BIRTHPLACE
CITY | NVARCHAR(50) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| CITY
STATE | NVARCHAR(50) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| STATE
COUNTRY | NVARCHAR(50) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| COUNTRY
ZIP | NVARCHAR(4) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| ZIP
HEALTHCARE_EXPENSES | FLOAT | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| HEALTHCARE_EXPENSES
HEALTHCARE_EXPENSES | FLOAT | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients)| HEALTHCARE_EXPENSES


## Dimensionstabelle _conditions_new_ :

Spaltenname | Datentyp | Eigenschaften | Quelldatenbank | Quelltabelle | Quellspalte
-- | -- | -- | -- | -- | --
CONDITIONS_ID| INT | PRIMARY KEY | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| AUTOINCREMENT| --
START| DATE | NOT NULL| [Datenbanktabellen ](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)| START
STOP | DATE | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)| STOP
PATIENT | NVARCHAR(36) | FOREIGN KEY, NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-patients_new) | Id
ENCOUNTER | NVARCHAR(50) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)| ENCOUNTER
CODE| INT | NOT NULL| [Datenbanktabellen ](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)| CODE
DESCRIPTION | NVARCHAR(256) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)| DESCRIPTION


## Dimensionstabelle _procedures_new_

Spaltenname | Datentyp | Eigenschaften | Quelldatenbank | Quelltabelle | Quellspalte
-- | -- | -- | -- | -- | --
PROCEDURES_ID| INT | PRIMARY KEY | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| AUTOINCREMENT| --
DATE| NVARCHAR(20) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| [procedures](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures)| DATA
PATIENT | NVARCHAR(36) | FOREIGN KEY, NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| [patients_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-patients_new)| Id
ENCOUNTER | NVARCHAR(50) | NOT NULL|[Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| [procedures](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures)| ENCOUNTER
CODE| INT | NOT NULL|[Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| [procedures](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures)| CODE
DESCRIPTION | NVARCHAR(256) | NOT NULL|[Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| [procedures](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures)| DESCRIPTION
BASE_COST | FLOAT | NOT NULL |[Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| [procedures](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures)|BASE_COST 
REASONCODE| FLOAT | NOT NULL|  [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| [procedures](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures)|  REASONCODE    
REASONDESCRIPTION | NVARCHAR(50) | NOT NULL |[Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| [procedures](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/procedures)| REASONDESCRIPTION


## Dimensionstabelle _medications_new_

Spaltenname | Datentyp | Eigenschaften| Quelldatenbank | Quelltabelle | Quellspalte
-- | -- | -- | -- | -- | --
MEDICATIONS_ID| INT | PRIMARY KEY | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| AUTOINCREMENT| --
START| NVARCHAR(20) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)| START
STOP | nvarchar(20) | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)| STOP
PATIENT | NVARCHAR(36) | FOREIGN KEY, NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-patients_new)|Id
PAYER | NVARCHAR(50) | NOT NULL | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)| PAYER
ENCOUNTER | NVARCHAR(50) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)| ENCOUNTER
CODE| INT | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)| CODE
DESCRIPTION | NVARCHAR(256) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)| DESCRIPTION
BASE_COST | FLOAT | NOT NULL | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)| BASE_COST
PAYER_COVERAGE | FLOAT | NOT NULL | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)|   PAYER_COVERAGE  
DISPENSES | INT | NOT NULL | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)| DISPENSES
TOTALCOST | FLOAT | NOT NULL  | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)|      TOTALCOST   
REASONCODE| FLOAT | NOT NULL  | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)|  REASONCODE   
REASONDESCRIPTION | NVARCHAR(50) | NOT NULL  | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[medications](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/medications)| REASONDESCRIPTION


## Dimensionstabelle _observations_new_

Spaltenname | Datentyp | Eigenschaften | Quelldatenbank | Quelltabelle | Quellspalte
-- | -- | -- | -- | -- | --
OBSERVATION_ID| INT | PRIMARY KEY | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| AUTOINCREMENT| --
DATE| NVARCHAR(20) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[observations](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations)| DATE
PATIENT | NVARCHAR(36) | FOREIGN KEY, NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-patients_new)|Id
ENCOUNTER | NVARCHAR(50) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[observations](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations)| ENCOUNTER
CODE| INT | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[observations](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations)| CODE
DESCRIPTION | NVARCHAR(256) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[observations](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations)| DESCRIPTION
VALUE | FLOAT | NOT NULL   | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[observations](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations)| VALUE   
UNITS | NVARCHAR(10) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[observations](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations)| UNITS
TYPE  | NVARCHAR(10) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[observations](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/observations)| TYPE


Faktentabelle _patient_careplans_ :

Spaltenname | Datentyp | Eigenschaften | Quelltabelle | Quellspalte
-- | -- | -- | -- | --
CAREPLAN_ID | INT| --|--| AUTOINCREMENT
PATIENT_ID | INT|FOREIGN KEY, NOT NULL| [patients_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-patients_new)| Id
CONDITIONS_ID| INT|FOREIGN KEY, NOT NULL| [conditions_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-conditions_new)|CONDITIONS_ID
CARE_TYPE | NVARCHAR(20)| name der Tabelle | -- | --
TABLE_ID |INT | FOREIGN KEY, NOT NULL | [procedures_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-procedures_new), [medications_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-medications_new), [observations_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-observations_new)|  _PROCEDURES_ID_, _MEDICATIONS_ID_, _OBSERVATIONS_ID_

