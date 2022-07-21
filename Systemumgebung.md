## Datenverwaltung

Die Daten werden innerhalb des Github-Projektes [DMA2022PojectB](https://github.com/Fuenfgeld/DMA2022DataProjectB) festgehalten und sind öffentlich zugänglich. In dem Ordner [BreastCancerData](https://github.com/Fuenfgeld/DMA2022DataProjectB/tree/main/BreastCancerData) ist die Datengrundlage für die [Datenbanktabellen]([Datenabnktabellen] (https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Datenbanktabellen)) vorzufinden. Weitere Informationen zur Datenstruktur finden sich auf der Seite [Modell der Brustkrebsdaten](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Modell-der-Brustkrebsdaten)

## Codeverwaltung

Der implementierte Code wird zentral auf dem Github-Projekte [DMA2022PojectB](https://github.com/Fuenfgeld/DMA2022DataProjectB) festgehalten und ist öffentlich zugänglich. Die Ordnerstruktur unterteilt sich in einen zentralen Ordner [Testing](https://github.com/Fuenfgeld/DMA2022DataProjectB/tree/main/Testing) zur Versionierungsveraltung von automatisierten Unittest, implementiert in der Programmiersprache Python. Weiterhin findet sich in dem Ordner [Datenschema](https://github.com/Fuenfgeld/DMA2022DataProjectB/tree/main/Daten_schema) der zentrale Ablageort für das ER-Diagramm der Datenbank BreastCancer, realisiert durch ein [Sqlite DBMS](https://www.sqlite.org/index.html).

## Programmiersprachen

Zu den verwendeten Programmiersprachen gehört zum eine [Python](https://docs.python.org/3.8/tutorial/index.html) in der Version 3.8.10. Weiterhin wird zu Datenanalyse ein [Jupyter Notebook](https://ipython.org/ipython-doc/3/index.html) implementiert.  Für die Initialisierung des Projektes, lokal auf dem Rechner, wurde ein [Shellskript](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html) entworfen. 

## Systeminitialisierung

### 1. Cloud Deployment

Um die Datenanalyse durchzuführen kann die Datei  [Analysis.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Code/Analysis.ipynb) manuell ausgeführt werden. Dies führt zu einer automatisierten Installierung aller benögtigten Softwareabhängigkeite wozu auch die Initialisierung der Sqlite Datenbank Breast Cancer und der zugehörigen Dateninhalte gehört. Das erstellte Datenmodell ist unter der Wiki-Seite [Brustkrebsdatenmodell ](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/Modell-der-Brustkrebsdaten) vorzufinden.

### 2. Lokales Deployment

Um das Projekt lokal zu Initialisieren wird empfohlen einen Ordner lokal zu erstellen der beispielhaft den Namen DMA2022DataProjectB trägt. In diesem Ordner soll dann die Datei [start.sh](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Testing/start.sh) hinzugefügt werden. Anschließend kann eine beliebige ENtwicklungsumgebung geöffnet werden und in der Linux-Konsole der Entwicklungsumgebung gestartet werden. Hierzu muss folgender Befehl ausgeführt werden `./start.sh`. Zu beachten ist das der angezeigte Pfad der Konsole auf den erstellten Ordner mit der vorhandenen Shellskript Datei zeigen muss. Um dies zu überprüfen kann der Befehl `ls` ausgeführt werden, welcher zur Anzeige von Dateien und Unterordnern in dem aktuell befindlichen Ordner dient. Weiterhin wird vorrausgesetzt das Git als Werkzeug lokal auf dem Rechner installiert wurde, anderfalls kann dies über die offzielle [Webseite](https://git-scm.com/downloads) heruntergeladen werden. 
Nach Ausführung des Befehls sollte sich die Projektstrukturs aus dem [DMA2022DataProjectB](https://github.com/Fuenfgeld/DMA2022DataProjectB) lokal auf dem Rechner wiederfinden.

## Abhängigkeiten
| Bibliothek  | Version     | Beschreibung|
| ----------- | ----------- |-------------|
| Python      | 3.7         | Programmiersprache            |
| sqlite3     | 1.3.5       | Datenbank            |   
| pandas      | 1.3.5       | Datenanalyse            |
| matplotlib  | 3.2.2       | Visualisierung           |   
| seaborn     | 0.11.2      | Visualisierung           |
| scikit-learn     | 1.0.2       | Machine Learning           |   
| kmodes      | 0.12.1      |  Clustering          |
| plotly     | 5.5.0       | Visualisierung           |
