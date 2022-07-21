## Hintergrund

In Rahmen der Mastervorlesung _Datenmanagement und Archivierung im Umfeld der Medzin_ gehen wir der Fragen nach, ob 
**Patienten, die an Brustkrebs erkrankt sind und vergleichbare Krankheitszustände vorweisen, auch die gleiche Behandlung bzw. Medikation erhalten**?


# Forschungsergebnisse

Die Daten, die wir vom Krebszentrum erhalten haben, wurden gemäß dem [ETL-Prozess](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/ETL-Prozess) bearbeitet und das entstandene Datenmodell in einer Datenbank abgelegt. Die Daten des Datensatzes wurden zunächst einer deskriptive Analysen unterzogen. Diese ist im Notebook [Analysis.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Code/Analysis.ipynb) zu finden.

Die untenstehende Grafik zeigt die verschiedene Erkrankungen, mit der entsprechenden Patientenanzahl. In unseren Daten haben wir acht verschiedenen Krankheiten/Zuständen: _Atrial Fibrillation, Cardiac Arrest, Coronary Heart Disease, History of cardiac arrest (situation), History of myocardial infarction (situation), Malignant neoplasm of breast (disorder), Myocardial Infarction_ und  _Stroke_.

![image](https://user-images.githubusercontent.com/38420485/179810566-3162235f-20a6-4a13-aaf8-3ffffe2c345f.png)

_Abbildung 1: Anzahl der Patienten, gruppiert nach ihrer Erkrankung/ihrem Zustand_
***

Für unsere Studie ist es wichtig zu wissen, wie die Patienten mit verschiedenen Erkrankungen behandelt werden. Die nächsten zwei Abbildungen zeigen, dass Patienten mit unterschiedlichen Krankheiten auch unterschiedlichen Verfahren unterzogen wurden, was aus medizinischer Sicht logisch ist. Im Notebook [Analysis.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Code/Analysis.ipynb) sind weitere Grafiken über die Verfahren, Beobachtung und die Gabe von Medikamenten bei verschiedenen Krankheiten dargestellt.   

![image](https://user-images.githubusercontent.com/38420485/179816970-551cce15-236b-4031-bdde-f10c084f5408.png)

_Abbildung 2: Durchgeführte Verfahren bei *Brustkrebs* (Malignant neoplasm of breast)_

![image](https://user-images.githubusercontent.com/38420485/179817682-7174f735-f4e4-436c-b905-512b396e2efc.png)

_Abbildung 3: Durchgeführte Verfahren bei *koronaren Herzkrankheiten* (Coronary Heart Disease)_

***

Nun betrachten wir, an Brustkrebs erkrankte Patienten etwas näher. Uns interessiert in welchem Zusammenhang die Behandlungen der Patienten zueinander stehen. 


![image](https://user-images.githubusercontent.com/38420485/179843679-1b3a0063-8332-4c87-a341-9da358f57958.png)

_Abbildung 4: Balkendiagramm über die Medikamentengabe an Brustkrebspatienten_


***

# Hypothese

Forschungsfrage: Erhalten, an Brustkrebs erkrankte Patienten mit vergleichbarem Krankheitszustand, die gleiche Behandlung bzw. Medikation?

Als Pharmaunternehmen interessiert uns vor Allem die Analyse der Medikation der unterschiedlichen Patienten. Wir haben die Brustkrebspatienten (_Malignant neoplasm of breast_) ausgewählt und die Ähnlichkeit der Behandlung mit Medikamenten analysiert. Zu diesem Zweck haben wir die Patienten nach verschiedenen Kriterien über die Medikamentengabe gruppiert. Hierfür haben wir das [k-means-Verfahren](https://de.wikipedia.org/wiki/K-Means-Algorithmus) genutzt und die sog. [Methode zur Berechnung der Kosten](https://www.analyticsvidhya.com/blog/2021/06/kmodes-clustering-algorithm-for-categorical-data/) angewandt.  Das k-means-Verfahren ist ein unüberwachtes Lernverfahren, welches zusammenhängende Gruppen (Cluster genannt) zusammenfügt und sie von anderen zusammenhängende Gruppen trennt. Wir haben die Kosten für eine Reihe von K-Werten berechnet. Der Parameter K entspricht der Anzahl an Gruppen (= Cluster). Die entstehenden Kosten entsprechen der Summe aller Unterschiede zwischen den Clustern. 
_Abbildung 5_ zeigt, dass die optimale Anzahl an Clustern 3 ist.

<img width="520" alt="image" src="https://user-images.githubusercontent.com/38420485/179988488-ddaae5e7-11e9-47b0-8a2a-fa70a11fb141.png">

_Abbildung 5: Kosten in Abhängigkeit von der Anzahl der Cluster_

Mit dem [k-means clustering](https://de.wikipedia.org/wiki/K-Means-Algorithmus) teilen wir die Patienten in 3 Cluster auf. Nach der Analyse der Medikamentengabe mittels k-means-Clustering, wird ersichtlich, wie in _Abbildung 6_ dargestellt, dass lediglich zwei Cluster mehrere Patienten beinhalten, der dritte Cluster enthält nur einen Patienten der einen Ausreißer darstellt. Daraus lässt sich ableiten, dass die Patienten in zwei Gruppen aufgeteilt werden konnten, die jeweils ähnliche Medikationen erhalten. Dies deutet auf eine Korrelation zwischen den Behandlungen hin.

<img width="904" alt="image" src="https://user-images.githubusercontent.com/38420485/179947276-a2f25a7d-f55b-4869-88be-9ab56ba1d10f.png">

_Abbildung 6: Darstellung der Clustern mit Blick auf die Medikamente_


Somit lässt sich zusammenfassend sagen, dass die Forschungsfrage positiv beantwortet werden kann. Nach Analyse der Medikamentengabe, kann attestiert werden, dass Pateienten mit gleichem oder vergleichbarem Krankheitszustand die gleiche Medikation erhielten. Diese Prüfung erfolgte für Patienten mit Brustkrebserkrankungen.
