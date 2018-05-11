# Einführung
Zur Widerspiegelung der Wirtschaftslage haben wir uns für die [Standard & Poor's 500](https://www.kaggle.com/camnugent/sandp500) entschieden. Der Datensatz beinhaltet die historischen Daten von Aktienwerten der 500 wertvollsten Unternehmen der USA. Aus dem Datensatz kann man die konjunkturelle Lage der USA ableiten.

| Open | High | Low Close | Volume | Name |
| -----:|-----:|-----:|-----:|-----:|
| ... | ... | ... | ... | ... |

* Open - Wert der Aktie bei Börsenbeginn (in USD)
* High - Höchster Wert den die Aktie am Tag erreicht hat
* Low Close - Höchster Wert den die Aktie am Tag erreicht hat
* Volume - Number of shares traded Wie viele Aktien wurden am Tag gehandelt
* Name - Name des Börsentickers


Das Problem von dem S&P 500 Datensatz ist, dass die Daten auf die ganze USA bezogen sind. Aus diesem Grund kann man den Korrelationsgrad nur für die gesamte USA berechnen.

# Korrelation
Im correlation_sandp_ufodata.py Skript werden die Datensätze mit den UFO-Daten korreliert. Es wird für die Jahre 2005 bis 2013 ein Monatsdurchschnitt der Werte aller Aktien gebildet. Des Weiteren werden auch die UFO-Sichtungen je Monat für das zuvor genannte Zeitintervall gebildet. Diese beiden Arrays werden anschließend über die Python Bibliothek Numby korreliert. Es ergibt sich ein **Korrelationsgrad von ca. 0,53**.

# Visualisierung der Daten

![Standard & Poor's 500 Korrelation zu UFO Sichtungen ](https://github.com/mcSchwarzer/web_db/blob/master/visualization/s%26p/s%26p_correl_ufo.png)

# Fazit
Die konjunkturelle Lage hat nur eine schwache Korrelation mit den UFO-Daten.

