# Einführung
Angesichts der Tatsache, dass online nur sehr wenige, geringfügig repräsentative Datensätze zu finden sind, wurde ein Datensatz der College Scorecard verwendet. Der Datensatz zur College Scorecard beinhaltet umfangreiche Informationen zu allen amerikanischen Hochschulen und Universitäten, den jeweiligen Studenten und zum Studium Bewerbenden, usw. Für diese Auswertung sind lediglich die durchschnittlichen Ergebnisse von den zwei renommierten Uni-Eignungstests Scholastic Assessment Test (SAT) und American College Test (ACT) aus dem Jahre **XXX** relevant, im Datensatz als ```SAT_AVG``` und ```ACTCMMID``` benannt.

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
## 