# Korrelation der UFO-Sichtungen mit Drogenkonsum
Die grundlegende Schwierigkeit der Korrelation von UFO-Sichtungen mit Drogenkonsum sind die vorhandenen Daten. Drogenkonsum ist in fast ausschließlich jedem Land illegal und somit ist der Großteil des Konsums nicht dokumentiert. Konsumdaten sind insgesamt sehr schwierig zu dokumentieren. Schließlich gibt es in den USA von der Regierung einen Datensatz, der die Todesfälle durch übermäßigen Drogenkonsum zwischen 1999 bis 2015 dokumentiert.
(Quelle: https://catalog.data.gov/dataset/drug-poisoning-mortality-by-state-united-states).


| State        | Year           | Sex  | Age Group |Race and Hispanic Origin|Deaths|Population|Crude Death Rate|Standard Error for Crude Rate|Lower Confidence Limit for Crude Rate|Upper Confidence Limit for Crude Rate|Age-adjusted Rate|Standard Error for Age-adjusted Rate|Lower Confidence Limit for Age-adjusted Rate|Upper Confidence Limit for Age-adjusted Rate|State Crude Rate in Range|US Crude Rate|US Age-adjusted Rate|
| -----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|-----:|
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

Die ursprüngliche .csv-Datei haben wir in eine .json-Datei umformatiert. Ausgewertet wird der Korrelationsgrad in der Datei [testing.py](https://github.com/mcSchwarzer/web_db/blob/master/correlation/drugs/testing.py).