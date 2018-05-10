# Struktur der Wetter-Daten
Die Wetterdaten liegen in sehr umfangreicher Form vor und beinhalten Daten von über 9000 Wetterstationen weltweit. Jeder Datensatz beinhaltet folgende Daten: 

| stn | wban | year | mo | da | temp | count_temp | dewp | count_dewp | slp | count_slp | visib | count_visib | mxpsd | gust | max | flag_max | min | flag_min | prcp | flag_prcp | sndp | fog | rain_drizzle | snow_ice_pellets | hail | thunder | tornado_funnel_cloud | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

Grundsätzlich kann man beinahe alle diese Wettermessungen verwenden, um einen Zusammenhang mit UFO - Sichtungen zu überprüfen. Da UFO-Sichtungen allerdings seltene und besondere Ereignisse sind, haben wir uns dazu entschieden bei den Wetter-Daten auf bestimmte Wetterereignisse bzw. Wetterphänomene zu beschränken. 

Im Folgenden entsprechen also die "Wetter-Daten" folgenden 6 Wetterereignisse:
1. fog
2. rain_drizzle
3. snow_ice_pellets
4. hail
5. thunder
6. tornado_funnel_cloud

Zum besseren Verständnis wird zusätzlich im Folgenden das Wording etwas angepasst zu: Nebel, Nieselregen, Schnee, Hagel, Donner und Tornadowolken. Im späteren Verlauf werden noch Abkürzungen eingeführt um die Größe der NDJSON Datein zu verringern (n,nr,s,h,d,tw).

# Datenursprung 
Der Datensatz, der verwendet wird, entstammt von dem National Oceanic and Atmospheric Administration (NOAA) und beinhaltet die oben gezeigten Daten zwischen den Jahren 1929 und heute. Gefunden haben wir den Datensatz auf Kaggle ( https://www.kaggle.com/noaa/gsod ). 

