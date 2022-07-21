Dimensionstabelle _medications_new_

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