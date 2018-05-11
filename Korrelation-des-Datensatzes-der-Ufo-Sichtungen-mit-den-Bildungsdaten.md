# Einführung
Angesichts der Tatsache, dass online nur sehr wenige, geringfügig repräsentative Datensätze zu finden sind, wurde ein [Datensatz der College Scorecard](https://catalog.data.gov/dataset/college-scorecard) verwendet. Der Datensatz zur College Scorecard beinhaltet umfangreiche Informationen zu allen amerikanischen Hochschulen und Universitäten, den jeweiligen Studenten und zum Studium Bewerbenden, usw. Für diese Auswertung sind lediglich die durchschnittlichen Ergebnisse von den zwei renommierten Uni-Eignungstests Scholastic Assessment Test (SAT) und American College Test (ACT) aus den Jahren 2001-2002 relevant, im Datensatz als ```SAT_AVG``` und ```ACTCMMID``` benannt. 

# Erste Überprüfung des Datensatzes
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

# Weiterverarbeitung der Bildungsdaten
## Herausforderungen
Um nun die Ufo-Sichtungen in Relation mit den Bildungsdaten zu bringen, müssen erstmal folgende Erkenntnisse erfolgen:
* Im Bildungsdatensatz sind im Gegensatz zum Ufodatensatz keine historischen Daten vorhanden, also müssen die Sichtungen pro jeweiligen Ort kumuliert werden.
* Die Einträge des Bildungsdatensatzes sind zwar städtespezifisch, die Korrelieren muss aber auf staatenspezifisch sein, da in kleineren Kommunen seltenst Hochschulen vorhanden sind.
* Staaten mit großer Bevölkerungszahl würden im Vergleich mit Staaten mit geringer Bevölkerungszahl auf deutlich mehr Sichtungen kommen, was die Korrelation zwischen der kumulierten Anzahl an Sichtungen und dem durchschnittlichen Bildungsgrad verfälschen würde. Demnach muss die Anzahl der Ufosichtungen pro Staat in Relation mit jeweiligen Bevölkerungszahl gebracht werden. Um Daten zur Demografie der USA zu bekommen, wurde der Datensatz ```DEMOGRAPHICS.csv``` aus einer Sammlung an Datenbeständen (CHSI) des [Centers for Disease Control and Prevention](https://catalog.data.gov/dataset/community-health-status-indicators-chsi-to-combat-obesity-heart-disease-and-cancer) verwendet.
## Bündelung der benötigten Daten
Um nun alle benötigten Daten jeweils in nötiger Relation zueinander gesetzt zu bündeln, werden in der Klasse ```demografie_rechner.java``` zusammengebracht, verarbeitet und die erwünschten Kennzahlen in die neue Datei ```sichtungen_bildung.csv``` geschrieben:

| Staat | Bevoelkerung | Ufo-Sichtungen | Ufo-Sichtungen pro 10.000 Einwohner | Durchschnittlicher SAT-Score | Durchschnittlicher ACT-Score |
| -----:|-----:|-----:|-----:|-----:|-----:|
| ... | ... | ... | ... | ... | ... | ... |

# Vorgehen und Auswertung
## Vorgehen bei der Auswertung
Da nun alle benötigten Informationen gebündelt sind, können diese nun mithilfe von NumPy miteinander korreliert werden lassen. In ```edu_correlation.py``` wird dies gemacht. Da in Alaska gar keine und in Hawaii nur sehr wenige Sichtungen stattfanden, wurde anfangs alle Staaten hinzugefügt, die beiden aber schrittweise entfernt. Die Ergebnisse, also die Korrelationskoeffizienten zwischen dem durchschnittlichen Bildungsniveau in Form der durchschnittlichen SAT- und ACT-Ergebnisse je Staat und den Ufo-Sichtungen pro 10.000 Einwohner je Staat, werden in die Datei ```Ergebnisse_Korrelation_Edu.txt``` geschrieben.
## Ergebnisse der Auswertung
Folgende Korrelationskoeffizienten wurden mittels NumPy ermittelt:

| SAT zu Ufo-Sichtungen | ACT zu Ufo-Sichtungen | SAT zu Ufo-Sichtungen ohne Alaska | ACT zu Ufo-Sichtungen ohne Alaska | SAT zu Ufo-Sichtungen ohne Alaska und Hawaii | ACT zu Ufo-Sichtungen ohne Alaska und Hawaii |
| -----:|-----:|-----:|-----:|-----:|-----:|
| -0.03769507 | -0.06683018 | -0.15790117 | -0.18269223 | -0.19003445 | -0.26994778 |

Es ist zwar eine leichte Erhöhung nach dem Entfernen von Alaska und Hawaii zu erkennen, dennoch kann man nicht von einer Korrelation sprechen.
Mithilfe von Kibana kann man die fehlende Korrelation visuell nachvollziehen. Dafür nutzt man erneut den [Online-Converter](http://www.convertcsv.com/csv-to-json.htm) und schließlich die Klasse ```to_ndjson_edu_ufo```, um aus der CSV-Datei eine Datei im ND-Json-Format. Das Einbinden in Kibana und Elasticsearch wird im Wiki im Reiter _ElasticSearch und Kibana_ erklärt. In folgender Darstellung müsste bei einer Korrelation von 1 eine Gerade vom Ursprung nach oben rechts, bei einer Korrelation von -1 eine Gerade von oben links nach unten rechts entstehen, was allerdings nicht der Fall ist:
![Korrelation alle Staaten](https://github.com/mcSchwarzer/web_db/blob/master/others/Bild1.png)
Ohne Alaska und Hawaii sieht es wie folgt aus:
![Korrelation ohne A&H](https://github.com/mcSchwarzer/web_db/blob/master/others/Bild2.png)

# Fazit
Schlussendlich kann man von keiner Korrelation zwischen den durchschnittlichen SAT- & ACT-Scores und den in Relation mit der Bevölkerungsanzahl gesetzten Ufo-Sichtungen reden. Leider wurden keine anderen Bildungs-Datensätze als diese, welche den Ansprüchen der Korrelation entsprechen, gefunden. Eventuell hätte ein passenderer Datensatz womöglich eine höhere Korrelation aufgewiesen.
