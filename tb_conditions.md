Tabelle conditions

Spaltenname | Datentyp | Eigenschaften
-- | -- | --
START| DATE | NOT NULL
STOP | DATE | DEFAULT NULL
PATIENT | NVARCHAR(36) | FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/tb_patients) (id), NOT NULL
ENCOUNTER | NVARCHAR(50) | NOT NULL
CODE| INT | NOT NULL
DESCRIPTION | NVARCHAR(256) | NOT NULL



