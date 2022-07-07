Information über die Daten aus der Datei _conditions.scv_:

Spaltenname | Datentyp | Eigenschaften | Quelldatenbank | Quelltabelle | Quellspalte
-- | -- | -- | -- | -- | --
CONDITIONS_ID| INT | PRIMARY KEY | [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)| AUTOINCREMENT| --
START| DATE | NOT NULL| [Datenbanktabellen ](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)| START
STOP | DATE | DEFAULT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)| STOP
PATIENT | NVARCHAR(36) | FOREIGN KEY, NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[patients_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-tabel-patients) | Id
ENCOUNTER | NVARCHAR(50) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)| ENCOUNTER
CODE| INT | NOT NULL| [Datenbanktabellen ](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)| CODE
DESCRIPTION | NVARCHAR(256) | NOT NULL| [Datenbanktabellen](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)|[conditions](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/conditions)| DESCRIPTION