### Information aus der Datei _observations.csv_

Spaltenname | Datentyp | Eigenschaften
-- | -- | --
DATE| NVARCHAR(20) | NOT NULL
PATIENT | NVARCHAR(36) | FOREIGN KEY REFERENCES [patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients) (Id), NOT NULL
ENCOUNTER | NVARCHAR(50) | NOT NULL
CODE| INT | NOT NULL
DESCRIPTION | NVARCHAR(256) | NOT NULL
VALUE | FLOAT | NOT NULL      
UNITS | NVARCHAR(10) | NOT NULL
TYPE  | NVARCHAR(10) | NOT NULL