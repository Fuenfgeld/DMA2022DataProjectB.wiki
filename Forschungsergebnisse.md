## Hintergrund

In Rahmen der Mastervorlesung _Datenmanagement und Archivierung im Umfeld der Medzin_ gehen wir der Fragen nach, ob 
**Patienten, die an Brustkrebs erkrankt sind und einen korrolierenden Erkrankungszustand zueinander aufweisen, auch die gleiche Behandlung bzw. Medikation erhalten**?


# Forschungsergebnisse

Die Daten, die wir vom dem Krebszentrum erhalten haben, erfolgte nach dem [ETL-Prozess](https://github.com/Fuenfgeld/DMA2022DataProjectB/wiki/ETL-Prozess) die Erstellung des Datenmodelles in der öffentlichen Datenbank. In diesem Datensatz erfolgten zunächst eine deskriptive Analysen. Diese ist in dem Notebook [Analysis.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Analysis.ipynb) zu finden.

Die Grafik zeigt die verschiedene Erkrankungen, mit der Patientenanzahl entsprechend. In unseren Daten haben wir acht verschiedenen Krankheiten/Zuständen: _Atrial Fibrillation, Cardiac Arrest, Coronary Heart Disease, History of cardiac arrest (situation), History of myocardial infarction (situation), Malignant neoplasm of breast (disorder), Myocardial Infarction_ und  _Stroke_.

![image](https://user-images.githubusercontent.com/38420485/179810566-3162235f-20a6-4a13-aaf8-3ffffe2c345f.png)

_Abbildung 1: Anzahl der Patienten, gruppiert nach ihrer Erkrankung/ihrem Zustand_
***

Für unsere Studie ist es wichtig zu wissen, wie die Patienten mit verschiedenen Erkrankungen behandelt werden. Die nächsten zwei Abbildungen zeigen, dass die Patienten mit verschiedenen Krankheiten auch unterschiedliche Prozeduren erhalten, was aus dem medizinischen sieht logisch ist. In dem Notebook [Analysis.ipynb](https://github.com/Fuenfgeld/DMA2022DataProjectB/blob/main/Analysis.ipynb) sind weitere Grafiken über die Prozeduren, Beobachtung und die Anhabe von Medikamenten bei verschiedenen Krankheiten dargestellt.   

![image](https://user-images.githubusercontent.com/38420485/179816970-551cce15-236b-4031-bdde-f10c084f5408.png)

_Abbildung 2: Durchgeführte Prozeduren bei der Erkrankung Malignant neoplasm of breast_

![image](https://user-images.githubusercontent.com/38420485/179817682-7174f735-f4e4-436c-b905-512b396e2efc.png)

_Abbildung 3: Durchgeführte Prozeduren bei der Erkrankung Coronary Heart Disease_

***

Wir betrachten näher die Patienten, die als Krankheit Malignant neoplasm of breast haben. Wir wollen wissen, welche Zusammenhänge diese Patienten bei der Behandlungen haben.

![image](https://user-images.githubusercontent.com/38420485/179843679-1b3a0063-8332-4c87-a341-9da358f57958.png)

_Abbildung 4: Balkendiagramm über die Medikamente, die Patienten mit der Erkrankung Malignant neoplasm of breast erhalten haben_


***

# Hypothese

Weisen die Patienten, die an Brustkrebs erkrankt, auf die gleiche Behandlung bzw. Medikation, wenn sieden gleichen Erkrankungsstand haben?

Da wir ein Pharmaunternehmen sind, haben wir die Interessen die Medikationen der Patienten analysieren zu können. Wir haben die Patienten mit der Erkrankung _Malignant neoplasm of breast_ ausgewählt und auf die Ähnlichkeit der Behandlung mit Medikamenten analysiert. Zu diesem Zweck haben wir die Patienten nach verschiedenen Annahmen über die Medikamenteneinnahme gruppiert. Hierfür haben wir die Methode zur Berechnung der Kosten angewendet. Die Kosten werden für eine Reihe von K-Werten dar. In diesem Fall k ist die Anzahl von der Gruppen, was auch Clustern genannt wird. Die Kosten sind die Summe aller Unterschiede zwischen den Clustern. Die _Abbildung 5_ zeigt, dass die optimale Anzahl der Cluster 3 ist.

<img width="520" alt="image" src="https://user-images.githubusercontent.com/38420485/179988488-ddaae5e7-11e9-47b0-8a2a-fa70a11fb141.png">

_Abbildung 5: Kosten in Abhängigkeit von der Anzahl der Cluster_

Mit dem [K-Nächste-Nachbarn-Algorithmus](https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm) teilen wir die Patienten in 3 Cluster auf. Auf der _Abbildung 6_ ist es zu sehen, dass wir zwei verschiedenen Gruppen (Cluster) auf dem Hinblick der Medikation erhalten haben und der dritte Gruppe (Cluster) eher auf einen Ausreiße in der Daten aufweist. Daraus folgt, dass die Patienten in zwei Gruppen aufteilen konnten, was auf die Korrelation zwischen der Behandlungen zurückführt.

<img width="904" alt="image" src="https://user-images.githubusercontent.com/38420485/179947276-a2f25a7d-f55b-4869-88be-9ab56ba1d10f.png">

_Abbildung 6: Darstellung der Clustern mit Blick auf die Medikamente_

Wir haben die Patienten auf die Ähnlichkeit der Behandlung mit Medikamenten analysiert und festgestellt, dass die Patienten gleiche Medikamenten mit gleichem Erkrankungsstand angenommen haben. Dies haben wir mit den Patienten, die _Malignant neoplasm of breast_ als Erkrankung haben.
