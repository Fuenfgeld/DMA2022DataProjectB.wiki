### Information aus der Datei _procedures.csv_

Spaltenname | Datentyp | Eigenschaften
-- | -- | --
DATE| NVARCHAR(20) | NOT NULL
PATIENT | NVARCHAR(36) | FOREIGN KEY REFERENCES [patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients) (Id) , NOT NULL
ENCOUNTER | NVARCHAR(50) | NOT NULL
CODE| INT | NOT NULL
DESCRIPTION | NVARCHAR(256) | NOT NULL
BASE_COST | FLOAT | NOT NULL 
REASONCODE| FLOAT | NOT NULL        
REASONDESCRIPTION | NVARCHAR(50) | NOT NULL 