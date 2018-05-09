## Umwandlung in eine .json-Datei
Der UFO-Datensatz war in einem .csv-Format vorhanden, war aber beschädigt, da er in einigen Zeilen eine Datenspalte zu viel beihnaltete. Der Einfachheit halber haben wir diese fehlerhaften Datensätze vernachlässigt bzw. haben diese entfernt. Daraufhin wurde die reparierte Datendatei in eine .json-Datei umformattiert, was keinen speziellen Grund hat, nur der Erfahrung der Gruppenmitglieder mit diesem Format. Dazu wurde ein Online-Formatter verwendet: https://www.freeformatter.com/batch-formatter.html Die Datei die dieser erstellt finden Sie unter: https://drive.google.com/open?id=1eSVekQTN42jVxzbF8riCtnvnrrtH61Fl oder die Datei Batchausfuehrung/src/fulldata.json.zip, die Sie bitte zunächst entpacken müssen.

## ufo_location_correction.py
Von den ca. 88000 UFO-Datensätzen waren ca. 12600 Einträge ohne "country"- und "state"-Attribute. Somit waren diese fehlerhaft und nur begrenzt geeignet zur Visualisierung der Daten. Das state.py Skript sucht nach Einträgen, welche keinen Staate oder Land eingetragen haben. In dem Falle, dass ein Eintrag gefunden wird und dieser einen Geopoint hinterlegt hat, wird über die [Python Reverse Geocoder Bibliothek](https://github.com/thampiman/reverse-geocoder) der volle Staatsname, sowie das Kürzel des Staates und der Landesname ermittelt. Diese Bibliothek kann mithilfe von Latitude und Longitude standortbezogene Informationen abrufen. 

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

Aus diesem wird das Attribut 'cc' und 'admin1' ausgelesen und zu dem jeweiligen Sichtungseintrag der UFOs hinzugefügt.
Anschließend werden die Daten wieder in JSON-Format in eine neue Datei geschrieben.

Mit dem Skript können 10871 der 12600 Fehlerhaften Datensätze korrigiert werden. Die restlichen Datensätze besitzen keine Geolocation, weshalb diese nicht verbessert werden können.

## data_formatter.java
### processUfoData()
Die Methode ```processUfoData()``` ließt die UFO-Daten ein und iteriert durch diese. Für jedes Sichtungsobjekt wird das Attribut "datetime" geteit in zwei separate Attribute "date" und "time" getrennt. Zusätzlich wird der Geopoint umformatiert, sodass Elasticsearch diesen erkennt. 
Weiterhin werden Fehler im Datensatz behoben. Dazu zählen die Korrektur von dem Attribute "time", sowie der Geopoint. Bei dem Attribut "time" existieren einige Datensätze die "24:00" beinhalten. Dies wird nicht von Elasticsearch akzeptiert. "24:00" wird in "0:00" umbenannt. Eine Hand von Datensätzen besitzt zudem Buchstaben im Geopoint. Mit der Methode werden diese gelöscht.

### toNdJson()
In diesem Java Code befinden sich verschiedene Methoden die verwendet wurden um Datensätze zu verarbeiten. Eine grundlegende Methode ist `toNdJson()`. Diese Methode wandelt ein JSON-Array in ein NDJSON um. Dabei wird jedes Objekt, also jeder Eintrag, eingelesen und in eine neue Datei geschrieben. Vor jedes Objekt wird noch zusätzlich eine Indexzeile gesetzt, welche die ID sowie den Schemanamen enthält: ```{"index":{"_index":"ufo_data","_id":5}}``` Das Schema wird festgelegt mit Hilfe von Elasticsearch und Kibana.

## Edit?

## ufo_empty_country_and_state_counter.py
Dieses Python-Skript dient dazu die Datensätze mit fehlerhaften "Country" Attribut zu zählen. Dies dient zum Vorher/Nachher-Vergleich von den verarbeiteten/nicht verarbeiteten UFO Daten. Das Skript ließt die beiden Dateien ein und iteriert durch diese.