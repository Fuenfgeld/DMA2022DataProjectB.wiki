Information über die Daten aus der Datei _conditions.scv_:

Spaltenname | Datentyp | Eigenschaften
-- | -- | --
START| DATE | NOT NULL
STOP | DATE | DEFAULT NULL
PATIENT | NVARCHAR(36) | FOREIGN KEY REFERENCES [patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/patients) (Id), NOT NULL
ENCOUNTER | NVARCHAR(50) | NOT NULL
CODE| INT | NOT NULL
DESCRIPTION | NVARCHAR(256) | NOT NULL