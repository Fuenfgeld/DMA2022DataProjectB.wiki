Tabelle observations

Spaltenname | Datentyp | Eigenschaften
-- | -- | --
DATE| NVARCHAR(20) | NOT NULL
PATIENT | NVARCHAR(36) | FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/tb_patients) (Id), NOT NULL
ENCOUNTER | NVARCHAR(50) | NOT NULL
CODE| INT | NOT NULL
DESCRIPTION | NVARCHAR(256) | NOT NULL
VALUE | FLOAT | NOT NULL      
UNITS | NVARCHAR(10) | NOT NULL
TYPE  | NVARCHAR(10) | NOT NULL


         
 
  
 