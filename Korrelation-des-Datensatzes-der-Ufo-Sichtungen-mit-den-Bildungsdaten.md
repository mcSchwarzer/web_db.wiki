# Einführung
Angesichts der Tatsache, dass online nur sehr wenige, geringfügig repräsentative Datensätze zu finden sind, wurde ein [Datensatz der College Scorecard](https://catalog.data.gov/dataset/college-scorecard) verwendet. Der Datensatz zur College Scorecard beinhaltet umfangreiche Informationen zu allen amerikanischen Hochschulen und Universitäten, den jeweiligen Studenten und zum Studium Bewerbenden, usw. Für diese Auswertung sind lediglich die durchschnittlichen Ergebnisse von den zwei renommierten Uni-Eignungstests Scholastic Assessment Test (SAT) und American College Test (ACT) aus dem Jahre **XXX** relevant, im Datensatz als ```SAT_AVG``` und ```ACTCMMID``` benannt. 

## Erste Überprüfung des Datensatzes
Zunächst wurde zur groben visuellen Überprüfung der Qualität der Daten eine Umformatierung des Datensatzes zuerst mit einem [Online-Converter](http://www.convertcsv.com/csv-to-json.htm) von einer CSV-Datei (Most-Recent-Cohorts-Scorecard-Elements.csv) in das Json-Format (edu_data.json), daraufhin mithilfe der selbst geschriebenen Klasse ```ToNdJson.java``` in das ND-Json-Format (education_data.json) vollzogen. Der Datensatz beinhaltet zwar nicht all zu viele Einträge, dafür aber viele Attribute. In der Umformatierung zum ND-Json-Format wurde der Übersichtlichkeit und der Vereinfachung beim Import in Kibana halber 87 der 122 Attribute entfernt.

Schließlich wird in der Konsole von Kibana folgendes Schema angelegt:
```javascript
PUT /education_data
{
  "mappings": {
    "doc":{
      "properties": {
        "CITY":{"type": "keyword"},
        "STABBR":{"type": "keyword"},
        "ACTCMMID":{"type": "double"},
        "SAT_AVG":{"type": "double"}
      }
    }
  }
}
```
Die ND-Json-Datei wird über Curl eingefügt:
```javascript
curl -H "Content-Type: application/x-ndjson" -XPUT "http://localhost:9200/edu_data_refined/doc/_bulk?pretty" --data-binary @PFAD_ZUM_EDU_DATENSATZ_IN_NDJSON
```
Nun kann man die durchschnittlichen SAT- & ACT-Scores in Kibana visualisieren. In diesem Fall wurden die durchschnittlichen ACT- und SAT-Scores pro Staat in einem Balkendiagramm dargestellt. Wie zu erwarten ähneln sich die beiden Attribute.
![Balkendiagramm SAT/ACT](https://github.com/mcSchwarzer/web_db/blob/master/others/b.png)
Die Daten scheinen nach visueller Überprüfung zu stimmen.

## Weiterverarbeitung der Bildungsdaten
### Herausforderungen
Um nun die Ufo-Sichtungen in Relation mit den Bildungsdaten zu bringen, müssen erstmal folgende Erkenntnisse erfolgen:
* Im Bildungsdatensatz sind im Gegensatz zum Ufodatensatz keine historischen Daten vorhanden, also müssen die Sichtungen pro jeweiligen Ort kumuliert werden.
* Die Einträge des Bildungsdatensatzes sind zwar städtespezifisch, die Korrelieren muss aber auf staatenspezifisch sein, da in kleineren Kommunen seltenst Hochschulen vorhanden sind.
* Staaten mit großer Bevölkerungszahl würden im Vergleich mit Staaten mit geringer Bevölkerungszahl auf deutlich mehr Sichtungen kommen, was die Korrelation zwischen der kumulierten Anzahl an Sichtungen und dem durchschnittlichen Bildungsgrad verfälschen würde. Demnach muss die Anzahl der Ufosichtungen pro Staat in Relation mit jeweiligen Bevölkerungszahl gebracht werden. Um Daten zur Demografie der USA zu bekommen, wurde der Datensatz ```DEMOGRAPHICS.csv``` aus einer Sammlung an Datenbeständen (CHSI) des [Centers for Disease Control and Prevention](https://catalog.data.gov/dataset/community-health-status-indicators-chsi-to-combat-obesity-heart-disease-and-cancer) verwendet.
### Bündelung der benötigten Daten
Um nun alle benötigten Daten jeweils in nötiger Relation zueinander gesetzt zu bündeln, werden in der Klasse ```demografie_rechner.java``` zusammengebracht, verarbeitet und die erwünschten Kennzahlen in die neue Datei ```sichtungen_bildung.csv``` geschrieben:
| Staat | Bevoelkerung | Ufo-Sichtungen | Ufo-Sichtungen pro 10.000 Einwohner | Durchschnittlicher SAT-Score | Durchschnittlicher ACT-Score |
| -----:|-----:|-----:|-----:|-----:|-----:|
| ... | ... | ... | ... | ... | ... | ... |
