<!DOCTYPE html><h1 style="box-sizing: border-box; font-size: 2em; margin-top: 0px !important; margin-right: 0px; margin-bottom: 16px; margin-left: 0px; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid var(--color-border-muted); caret-color: rgb(201, 209, 217); color: rgb(201, 209, 217); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;">Tabellenkonfiguration<span class="Apple-converted-space"> </span><code style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: inherit; padding: 0px 0.2em; margin: 0px; background-color: var(--color-neutral-muted); border-radius: 6px;">tb_conditions</code></h1>

Spaltenname | Datentyp | Eigenschaften
-- | -- | --
start | DATE | PRIMARY KEY
stop | DATE, | PRIMARY KEY
patient_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES tb_patients (id)
patient_dso | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES tb_patients (dataset_origin)
encounter_id | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES tb_encounters (id)
encounter_dso | NVARCHAR(256) | PRIMARY KEY, FOREIGN KEY REFERENCES tb_encounters (dataset_origin)
code | NVARCHAR(256) | PRIMARY KEY
description | NVARCHAR(256) | DEFAULT NULL
dataset_origin | NVARCHAR(256) | PRIMARY KEY

Tabelle conditions

Spaltenname	Datentyp	Eigenschaften
start	DATE	PRIMARY KEY
stop	DATE,	PRIMARY KEY
patient_id	NVARCHAR(256)	PRIMARY KEY, FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_patients%60) (id)
patient_dso	NVARCHAR(256)	FOREIGN KEY REFERENCES [tb_patients](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_patients%60) (dataset_origin)
encounter_id	NVARCHAR(256)	PRIMARY KEY, FOREIGN KEY REFERENCES [tb_encounters](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_encounters%60) (id)
encounter_dso	NVARCHAR(256)	PRIMARY KEY, FOREIGN KEY REFERENCES [tb_encounters](https://github.com/Fuenfgeld/ATeamDatenmanagementUndArchivierung/wiki/Tabellenkonfiguration-%60tb_encounters%60) (dataset_origin)
code	NVARCHAR(256)	PRIMARY KEY
description	NVARCHAR(256)	DEFAULT NULL
dataset_origin	NVARCHAR(256)	PRIMARY KEY