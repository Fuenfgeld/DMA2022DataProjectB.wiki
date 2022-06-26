Tabelle procedures

Spaltenname | Datentyp | Eigenschaften
-- | -- | --
DATE| NVARCHAR(20) | NOT NULL
PATIENT | NVARCHAR(36) | FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/tb_patients) (Id) , NOT NULL
ENCOUNTER | NVARCHAR(50) | NOT NULL
CODE| INT | NOT NULL
DESCRIPTION | NVARCHAR(256) | NOT NULL
BASE_COST | FLOAT | NOT NULL 
REASONCODE| FLOAT | NOT NULL        
REASONDESCRIPTION | NVARCHAR(50) | NOT NULL 