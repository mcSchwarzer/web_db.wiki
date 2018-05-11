## Struktur der Wetter-Daten
Die Wetterdaten liegen in sehr umfangreicher Form vor und beinhalten Daten von über 9000 Wetterstationen weltweit. Jeder Datensatz beinhaltet folgende Daten: 

| stn | wban | year | mo | da | temp | count_temp | dewp | count_dewp | slp | count_slp | visib | count_visib | mxpsd | gust | max | flag_max | min | flag_min | prcp | flag_prcp | sndp | fog | rain_drizzle | snow_ice_pellets | hail | thunder | tornado_funnel_cloud | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

Grundsätzlich kann man beinahe alle diese Wettermessungen verwenden, um einen Zusammenhang mit UFO - Sichtungen zu überprüfen. Da UFO-Sichtungen allerdings seltene und besondere Ereignisse sind, haben wir uns dazu entschieden bei den Wetter-Daten auf bestimmte Wetterereignisse bzw. Wetterphänomene zu beschränken. 

Im Folgenden entsprechen also die "Wetter-Daten" folgenden 6 Wetterereignissen:
1. fog
2. rain_drizzle
3. snow_ice_pellets
4. hail
5. thunder
6. tornado_funnel_cloud

Zum besseren Verständnis wird zusätzlich im Folgenden das Wording etwas angepasst zu: Nebel, Nieselregen, Schnee, Hagel, Donner und Tornadowolken. Im späteren Verlauf werden noch Abkürzungen eingeführt, um die Größe der NDJSON Datein zu verringern (n,nr,s,h,d,tw).

## Datenursprung 
Der Datensatz, der verwendet wird, stammt von dem National Oceanic and Atmospheric Administration ( http://www.noaa.gov ) und beinhaltet die oben gezeigten Daten zwischen den Jahren 1929 und heute. Gefunden haben wir den Datensatz auf Kaggle ( https://www.kaggle.com/noaa/gsod ). 


## Datenverarbeitung 
Folgende Anpassungen müssen zunächst gemacht werden, damit der Datensatz für Korellation und Visualisierung verwendet werden kann:
1. Nur die relevanten Daten müssen extrahiert werden
2. Stationencodes müssen mit den Stationen gematched werden
3. Tägliche Wetterstationsdaten müssen aufsummiert werden je Periode

### 1. Extraktion der Daten
Für dieses Problem gibt es ein Feature von Kaggle.com, mit welchem man sich einige Arbeit sparen kann. Wie in unserem [Kernel](https://www.kaggle.com/mcblacker/first-try-to-get-weatherdata) zu sehen ist, hat der Kaggle-Kernel die Bibliothek "bq_helper" mit welcher man über einen DataBaseHelper-Objekt SQL-Queries auf csv-Dateien schicken kann. Folgendes SQL-Statement wurde verwendet um die Daten zunächst zu extrahieren:
 ```javascript
"SELECT stn AS stationenNummerW,year AS jahr,mo AS monat,da AS tag,temp AS temperatur,fog AS nebel,rain_drizzle AS nieselRegen,snow_ice_pellets AS schneeEis,hail AS hagel,thunder AS donner,tornado_funnel_cloud as tornadoWolke FROM `bigquery-public-data.noaa_gsod.gsod1970`"
 ```
Da für jedes Jahr ein eigener Datensatz vorliegt, wird das Statement auf jede Datei angewendet von 1975 bis heute. Nun haben wir alle Daten von allen Wetterstationen weltweit. Die Beschränkung auf die USA wird im nächsten Schritt ausgeführt.

### 2. Wetterstationen 
Zunächst wird, wie oben beschrieben ist, der Datensatz extrahiert mit folgendem SQL-Statement:
 ```javascript
SELECT usaf AS stationenNummerS, lat As latitude, lon AS longitude FROM `bigquery-public-data.noaa_gsod.stations` WHERE country = 'US' AND lat IS NOT NULL AND lon IS NOT NULL AND NOT (lat = 0.0 AND lon = 0.0) ORDER BY usaf  
```
Durch das Statement werden alle Stationen aus den USA herausgesucht und nicht valide Einträge werden entfernt. Ein weiteres Problem, welches zu diesem Zeitpunkt noch nicht entdeckt wurde, ist dass es verhältnismäßig viele Einträge mit der Stationennummer 999999 gibt. Dies wird im Folgenden programmatisch gelöst.

Da das Mappen der Stationennummern einer Join-Operation gleicht, könnte man das Matchen der Stationennummern aus den beiden Datensätzen in dem Kaggle-Kernel mittels SQL ausführen. Bei kleineren Datensätzen ist das auch möglich, allerdings reicht das memory limit nicht aus um dies auch bei großen Datensätzen zu tun. Der Join wird also programmatisch mittels Java ausgeführt. 

### 3. Aufsummieren pro Periode
Die Wetterdaten liegen zu Beginn in tausendfacher Form für jeden Tag vor, deswegen werden die Daten jetzt zusammengefasst 1. pro Tag und 2. pro Quartal. 

# Visualisierung 
Da für die Visualisierung Kibana verwendet wird, muss der fertige Datensatz in ein NDJSON Format umgeformt werden, ein Schema bei Elasticsearch angelegt werden und die Daten mittels Curl-Befehl zu elasticSearch gesendet werden. Das verwendete Schema sieht wie folgt aus: 
 ```javascript
PUT /weather_per_quarter
{
  "mappings": {
    "doc": {
      "properties": {
        "quarter": {
          "type": "date",
          "format": "yyyy/MM/dd"
        },
        "n": {
          "type": "integer"
        },
        "nr": {
          "type": "integer"
        },
        "se": {
          "type": "integer"
        },
        "h": {
          "type": "integer"
        },
        "d": {
          "type": "integer"
        },
        "tw": {
          "type": "integer"
        }
      }
    }
  }
}
 ```
Die Wetterereignisse wurden hier durch einen Integer-Wert gekennzeichnet, wodurch die Aggregierbarkeit gegeben wird. 
 ```javascript
PUT /weather_sightings_per_day
{
  "mappings": {
    "doc": {
      "properties": {
        "Date": {
          "type": "date",
          "format": "yyyy/MM/dd"
        },
        "occurrences": {
          "type": "integer"
        },
        "type": {
          "type": "integer"
        },
        "ufo_amount": {
          "type": "integer"
        }
      }
    }
  }
}
 ```
Es wird also ein Schema für die Visualisierung für jeden Tag und ein Schema für die Visualisierung pro Quartal angelegt.

Mit folgendem Curl-Befehl werden die Daten dann an elasticSearch übermittelt:
 ```javascript
curl -H "Content-Type: application/x-ndjson" -XPUT "http://localhost:9200/weather_quarter/doc/_bulk?pretty" --data-binary @PFAD_ZU_QUARTER_DATENSATZ  
curl -H "Content-Type: application/x-ndjson" -XPUT "http://localhost:9200/weather_daily/doc/_bulk?pretty" --data-binary @PFAD_ZU_DAILY_DATENSÄTZEN 
```
## Darstellung und visuelle Korrelation

Bei allen Bildern ist auf die Skalierung der Y-Achse zu achten, da die Zahlen teilweise unterschiedliche Größenordnungen besitzen.

### Korellation von Donner und UFO sightings: 
![Visualisierung Donner und UFO sightings](https://github.com/mcSchwarzer/web_db/blob/master/visualization/pics/2018-05-09%2018_35_20-Korellation%20Donner%20-%20Kibana.png)
Wie in der Dartellung aus Kibana zu erkennen ist, besteht eine gewisse Korellation zwischen den beiden Datensätzen. In dem Zeitausschnitt, der dargestellt wird, haben beide Funktionen gemeinsame lokale Maxima an ungefähr den gleichen Stellen und lokale Minima bestehen ebenfalls und ungefähr an den gleichen Abschnitten. Man kann hier also sehen, dass die beide Funktionen einer ähnlichen saisonalen Schwankung ausgesetzt sind. 

### Korellation von Hagel und UFO sightings: 
![Visualisierung Hagel und UFO sightings](
https://github.com/mcSchwarzer/web_db/blob/master/visualization/pics/2018-05-09%2018_35_38-Korellation%20Sturm%20-%20Kibana.png)
Wie oben bereits erläutert sind auch hier die saisonalen Schwankungen gut zu erkennen. Jeweils Maximum und Minimun liegen fast immer in dem gleichen Zeitabschnitt. Zwischen den Extrempunkten treffen sich die Funktionen fast immer.


### Die 3 stärksten Korellationen:
![Visualisierung der drei stärksten Korellationen](https://github.com/mcSchwarzer/web_db/blob/master/visualization/pics/2018-05-09%2018_34_31-DonnerSturmRegen_Korellation_ufo%20-%20Kibana.png)

## Korrelation mittels Korrelationskoeffizient
Die Korrelationen wurden zunächst visuell betrachtet. Jetzt wird mit dem Korrelationskoeffizient der mathematische Wert für die Korrelation berechnet. Es wird die Python-Bibliothek numpy verwendet. 
Es ergeben sich folgende Koeffizienten für die tägliche Korrelation: 

| Wetterereignis | Korrelationskoeffizient |
| --- | --- |
| Donner | 0.23520518 |
| Schnee | -0.10432198 |
| Tornadowolken | -0.13237962 |
| Hagel | -0.27812661 |
| Nebel | -0.29276111 |
| Nieselregen | 0.36265229 |


Korrelationen pro Quartal:

| Wetterereignis | Korrelationskoeffizient |
| --- | --- |
| Donner | 0.34551527 |
| Schnee | -0.11804362 |
| Tornadowolken | -0.46110282 |
| Hagel | -0.67010058 |
| Nebel | -0.52936389 |
| Nieselregen | 0.60800748 |