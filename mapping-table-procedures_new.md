Dimensionstabelle _procedures_new_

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