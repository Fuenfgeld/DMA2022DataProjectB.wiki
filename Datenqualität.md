In der Datei [Check.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Code/Check.ipynb) wurde die Qualität der Daten geprüft. 

Punkte von Relevanz waren:

   - Ungültige Werte     - Daten inspizieren und auf ungültige Werte prüfen<br/>
   - Primärschlüsselwahl - welche Variable eignet sich als Primärschlüssel<br/>
   - Duplikatprüfung<br/>
   - Tabellen verbinden  - wie sollten die Tabellen optimalerweise verbunden (gejoint) werden<br/>

## Ungültige Werte

Um die Tabellen etwas näher zu beleuchten wurden die Daten inspiziert und geprüft, ob sich ungültige Einträge in den Daten verbergen, hierfür kann die Pandas-Methode `.isna()` genutzt werden. 

Die Prüfung der Tabellen auf ungültige Werte hat folgendes ergeben: 

<img width="1478" alt="image" src="https://user-images.githubusercontent.com/38420485/180282339-a27d9761-5d00-43c8-951c-5560150d7593.png">

Man sieht, dass viele Spalten ungültige Werte enthalten, dies muss bei der Auswertung berücksichtigt werden.


## Primärschlüsselermittlung

Um sicherzustellen, dass sich die Spalte _Id_ als Primärschlüssel eignet, muss überprüft werden, ob die _Id_-Werte jeweils einmalig vorhanden sind, dies wird mit `.is_unique()` gemacht. 

Die Prüfung hat ergeben, dass die _Id_-Werte einmalig vorhanden sind und sich die Spalte somit **als Primärschlüssel eignet**.

## Duplikatprüfung

Um die Daten tiefergehend zu untersuchen, wurde noch geprüft welche Variablen in den Tabellen Duplikate sind und welche nicht.

Das Ergebnis kann man hier sehen: 

<img width="1092" alt="image" src="https://user-images.githubusercontent.com/38420485/180282046-7caf2242-d5bb-462a-b908-c0e092fa871b.png">


# Ausreißer identifizieren

Im Zuge der Studie der Krebsdaten, sollten auch Ausreißer identifiziert werden. Dies kann beispielsweise mit der `plotly.express`-Bibliothek umgesetzt werden. 

Die untenstehende Grafik zeigt die Verteilung und Ausreißer in der Spalte _TOTALCOST_:

<img width="1093" alt="image" src="https://user-images.githubusercontent.com/38420485/180281721-ea09fc91-6004-4f3b-80eb-4d63202109ed.png">


## Schlussfolgerung

Die Datenprüfung hat gezeigt, dass das Attribut Id als Primärschlüssel genutzt werden kann. 
Mit der Hilfe des Attributs Id sind die Patienten eindeutig identifizierbar. Die Tabelle conditions enthält nur zu einem Teil der Patienten die Krankeheitszustände. 
Wir analysieren lediglich Patienten, die einen Krankheitszustand vorweisen. 