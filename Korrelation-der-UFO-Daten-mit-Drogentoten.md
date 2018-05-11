## Einführung
Die grundlegende Schwierigkeit der Korrelation von UFO-Sichtungen mit Drogenkonsum sind die vorhandenen Daten. Drogenkonsum ist in fast ausschließlich jedem Land illegal und somit ist der Großteil des Konsums nicht dokumentiert. Konsumdaten sind insgesamt sehr schwierig zu dokumentieren. Schließlich gibt es in den USA von der Regierung einen Datensatz, der die Todesfälle durch übermäßigen Drogenkonsum zwischen 1999 bis 2015 dokumentiert
(Quelle: https://catalog.data.gov/dataset/drug-poisoning-mortality-by-state-united-states). Dieser besitzt folgende Daten, wovon nur das Jahr, der Staat und die Anzahl der Tode wichtig für die Korrelation sind.

| State        | Year           | Sex  | Age Group |Race and Hispanic Origin|Deaths|Population|Crude Death Rate|Standard Error for Crude Rate|Lower Confidence Limit for Crude Rate|Upper Confidence Limit for Crude Rate|Age-adjusted Rate|Standard Error for Age-adjusted Rate|Lower Confidence Limit for Age-adjusted Rate|Upper Confidence Limit for Age-adjusted Rate|State Crude Rate in Range|US Crude Rate|US Age-adjusted Rate|
| -----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

Die ursprüngliche .csv-Datei wurde in eine .json-Datei umformatiert (https://www.freeformatter.com/batch-formatter.html). Ausgewertet wird der Korrelationsgrad in der Datei [testing.py](https://github.com/mcSchwarzer/web_db/blob/master/correlation/drugs/testing.py). (Die Korrelation kann auch automatisiert über eine Shell-Datei ausgeführt werden, siehe [[How To?]].)

## Auswertung
![Korrelation per Staat](https://github.com/mcSchwarzer/web_db/blob/master/visualization/drugs/allestaaten.png)
![Tabelle der Korrelation pro Staat](https://github.com/mcSchwarzer/web_db/blob/master/visualization/drugs/table.png)
![Karte der Korrelation pro Staat](https://github.com/mcSchwarzer/web_db/blob/master/visualization/drugs/map.png)

Die Korrelation kann grundsätzlich nicht bestätigt werden. In North Carolina ist der Korrelationskoeffizient mit 0,73 am höchsten, es korreliert somit stark. Generell korrelieren die Datensätze aber nicht zufriedenstellend, eher im Osten der USA, was anhand von der oben angebrachten Karte ausgesagt werden kann. Dabei mag behauptet werden, dass dies daran liegt, dass im Osten insgesamt mehr Bundesländer liegen, es kann aber anhand der Korrelationsgrade bestätigt werden, dass im Osten mehr hohe Korrelationsgrade vorhanden sind als im Westen. Der Korrelationskoeffizient in den gesamten USA beträgt 0.5862. Abschließend kann behauptet werden, dass die UFO-Sichtungen und die Drogentote in den USA zwischen 1999 und 2015 zumindest schwach.