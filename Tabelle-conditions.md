## Tabelle conditions

Spaltenname | Datentyp | Eigenschaften
-- | -- | --
start | DATE | PRIMARY KEY
stop | DATE | PRIMARY KEY
patient_id | NVARCHAR(256) | FOREIGN KEY REFERENCES tb_patients (id)
patient_dso | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES tb_patients (dataset_origin)
encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES tb_encounters (id)
encounter_dso | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES tb_encounters (dataset_origin)
code | NVARCHAR(256) | PRIMARY KEY
description | NVARCHAR(256) | DEFAULT NULL
dataset_origin | NVARCHAR(256) | PRIMARY KEY



