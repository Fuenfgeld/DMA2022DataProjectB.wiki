Dimensionstabelle _observations_new_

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