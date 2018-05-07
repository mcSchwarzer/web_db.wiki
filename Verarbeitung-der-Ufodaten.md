
## state.py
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

##to_ndjson.java

In diesem Java Code befinden sich verschiedene Methoden die verwendet wurden um Datensätze zu verarbeiten. Eine grundlegende Methode ist ```toNdJson()```. Diese Methode wandelt ein JSON in ein NDJSON um.


