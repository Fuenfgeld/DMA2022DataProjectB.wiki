Faktentabelle _patient_careplans_ :

Spaltenname | Datentyp | Eigenschaften | Quelltabelle | Quellspalte
-- | -- | -- | -- | --
CAREPLAN_ID | INT| --|--| AUTOINCREMENT
PATIENT_ID | INT|FOREIGN KEY, NOT NULL| [patients_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-patients_new)| Id
CONDITIONS_ID| INT|FOREIGN KEY, NOT NULL| [conditions_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-conditions_new)|CONDITIONS_ID
CARE_TYPE | NVARCHAR(20)| name der Tabelle | -- | --
TABLE_ID |INT | FOREIGN KEY, NOT NULL | [procedures_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-procedures_new), [medications_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-medications_new), [observations_new](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/mapping-table-observations_new)|  _PROCEDURES_ID_, _MEDICATIONS_ID_, _OBSERVATIONS_ID_



