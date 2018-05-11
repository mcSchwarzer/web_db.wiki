## Umwandlung in eine .json-Datei
Der UFO-Datensatz war in einem .csv-Format vorhanden, war aber beschädigt, da er in einigen Zeilen eine Datenspalte zu viel beihnaltete. Diese fehlerhaften Datensätze mussten vernachlässigt bzw. händisch entfernt werden. Daraufhin wurde die reparierte Datendatei in eine .json-Datei umformattiert, was keinen speziellen Grund hat, nur der vertraute Umgang der Gruppenmitglieder mit diesem Format. Dazu wurde ein Online-Formatter verwendet: https://www.freeformatter.com/batch-formatter.html.
Die Datei die dieser erstellt finden Sie unter: https://drive.google.com/open?id=1eSVekQTN42jVxzbF8riCtnvnrrtH61Fl oder die Datei [fulldata.json](https://github.com/mcSchwarzer/web_db/blob/master/Batch-Ausfuehrung/src/fulldata.json).

## [ufo_location_correction.py](https://github.com/mcSchwarzer/web_db/blob/master/Batch-Ausfuehrung/ufo_location_correction.py)
Von den ca. 88000 UFO-Datensätzen waren ca. 12600 Einträge ohne "country"- und "state"-Attribute. Somit waren diese fehlerhaft und nur begrenzt geeignet zur Visualisierung der Daten. Das [ufo_location_correction.py](https://github.com/mcSchwarzer/web_db/blob/master/Batch-Ausfuehrung/ufo_location_correction.py)-Skript sucht nach Einträgen, welche keinen Staate oder Land eingetragen haben. In dem Falle, dass ein Eintrag gefunden wird und dieser einen Geopoint hinterlegt hat, wird über die [Python Reverse Geocoder Bibliothek](https://github.com/thampiman/reverse-geocoder) der volle Staatsname, sowie das Kürzel des Staates und der Landesname ermittelt. Diese Bibliothek kann mithilfe von Latitude und Longitude standortbezogene Informationen abrufen. 

Wenn man die Koordinaten der Bibliothek übergibt erhält man ein JSON-Array zurück:

```python
[
   ('lat', '29.38663'), 
   ('lon', '-98.61797'), 
   ('name', 'Lackland Air Force Base'), 
   ('admin1', 'Texas'), 
   ('admin2', 'Bexar County'), 
   ('cc', 'US')
]
```

Aus diesem wird das Attribut hinter 'cc' (Land) und hinter 'admin1' (Bundesstaat) ausgelesen und zu dem jeweiligen Sichtungseintrag der UFOs hinzugefügt.
Anschließend werden die Daten wieder im JSON-Format in eine neue Datei geschrieben.

Mit dem Skript können 10871 der 12600 Fehlerhaften Datensätze korrigiert werden. Die restlichen Datensätze besitzen keine Geolocation, weshalb diese nicht verbessert werden können.

## [data_formatter.java](https://github.com/mcSchwarzer/web_db/blob/master/Data-Formatter/Max/JsonWriter/Data_Formatter.java)
### addStatenames()
Diese Methode fügt die ausgeschriebenen Staatennamen in den Datensatz ein. Das hilft der Korrelation mit Datensätzen, bei denen nur der ausgeschriebene Name vorhanden ist. Dabei existiert eine Datei, die die Abkürzungen jeweils in die ausgeschriebene Namen konvertieren kann.

### repairdates()
In einigen Ufo-Sichtungen ist die Sichtungsuhrzeit 24:00 Uhr, was genau genommen keine Uhrzeit ist. Da diese Uhrzeit Interpretationsspielraum bietet, setzen wir die Uhrzeit auf 00:00 Uhr des selben Tages.

## [toNdJson.java](https://github.com/mcSchwarzer/web_db/blob/master/Data-Formatter/Max/JsonWriter/toNdJson.java)
### toNdJson()
In diesem Java Code befinden sich verschiedene Methoden die verwendet wurden um Datensätze zu verarbeiten. Eine grundlegende Methode ist `toNdJson()`. Diese Methode wandelt ein JSON-Array in ein NDJSON um. Dabei wird jedes Objekt, also jeder Eintrag, eingelesen und in eine neue Datei geschrieben. Vor jedes Objekt wird noch zusätzlich eine Indexzeile gesetzt, welche die ID sowie den Schemanamen enthält: ```{"index":{"_index":"ufo_data","_id":5}}``` Das Schema wird festgelegt mit Hilfe von Elasticsearch und Kibana.

## [ufo_empty_country_and_state_counter.py](https://github.com/mcSchwarzer/web_db/blob/master/Data-Formatter/Jan/ufo_empty_country_and_state_counter.py)
Dieses Python-Skript dient dazu die Datensätze mit fehlerhaften "Country" Attribut zu zählen. Dies dient zum Vorher/Nachher-Vergleich von den verarbeiteten/nicht verarbeiteten UFO Daten. Das Skript ließt die beiden Dateien ein und iteriert durch diese.