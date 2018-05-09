Der Korrelationskoeffizient nach Bravais und Pearson gibt den Korrelationsgrad zwischen zwei mindestens intervallskalierten Merkmalen (hier: zwei Datensätze) an. Die Koeffizienten können Werte zwischen -1 und 1 annehmen. Interpretiert werden können diese wie folgt:
- -1,0 bis -0,7: starke negative Korrelation
- -0,7 bis -0,3: schwache negative Korrelation
- -0,3 bis 0,3: leichte oder keine Korrelation
- 0,3 bis 0,7: schwache positive Korrelation
- 0,7 bis 1,0: starke positive Korrelation

Die Python-Bibliothek Numpy berechnet diesen Koeffizienten. Dazu sind zwei Arrays benötigt, die dieselbe Länge besitzen. Dabei wird die Entwicklung der beiden Arrays verglichen und schließlich der Grad der Korrelation ausgegeben.

```python
import numpy
...
numpy.corrcoef(Array_X, Array_Y)
```
Als Ausgabe erhält man ein Array folgenden Aufbaus:
```python
[[Kor. x mit x][Kor. x mit y]]
[[Kor. y mit x][Kor. y mit y]]
```