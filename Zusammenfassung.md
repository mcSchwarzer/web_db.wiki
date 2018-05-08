# Zusammenfassung
## Herausforderungen
### Datensätze
Um auf die einleitende These einzugehen mussten repräsentative Datensätze gefunden werden. Das war nicht immer möglich, da sich Datensätze z.B. im Zeitraum, in der Detailgenauigkeit und in der Repräsentativität unterscheiden.

### Einarbeitung
Eine große Herausforderung war die Einarbeitung in das Arbeitsumfeld, wozu vor allem die Auswahl der Technologien gehörte. ElasticSearch und Kibana benötigen eine lange Einarbeitungszeit, nützen der Auswertung aber sehr.

### Virtuelle Maschine
Zum gemeinsamen Arbeiten wurde uns von der DHBW eine Virtual Machine bereitgestellt, auf der die Ports der benötigten Programme Kibana und ElasticSearch geöffnet wurden. Dadurch konnte man auch außerhalb des DHBW-Netzes auf die Programme zugreifen. Da diese Ports aber nicht durch eine Firewall gesichert werden konnte, bot die VM eine Angriffsfläche. Diese wurde von Angreifern ausgenutzt und die VM wurde Teil eines Botnetzes. Es konnte Code in die Programme mit den geöffneten Ports eingeführt werden und schließlich wurden DDOS-Attacken(Distributed Denial of Service) durchgeführt. 
>„Im Fall einer durch eine Unmenge von Anfragen verursachten Dienstblockade spricht man von einer durch Vielanfragen verbreiteten Verweigerung des Dienstes.“ (Wikipedia.org, 19.04.2018, 12:00)

Es konnten in kurzer Zeit Pakete mit der Gesamtgröße von über 100GB an entfernte Ziele gesendet werden. Schließlich musste die VM heruntergefahren werden und die Daten waren verschwunden. Große Schäden sind glücklicherweise abgeblieben, zumindest sind sie der Gruppe nicht bekannt.

### Formatierung der Datensätze
Aufgrund der enormen Menge der einzelnen Daten in den verwendeten Datensätzen kann keine Fehlerlosigkeit gewährleistet werden. Um diese Fehler zu erkennen und sie zu korrigieren oder evtl. auszusortieren mussten aufwändige Skripte geschrieben werden.

### Korrelation
Um zu einem einheitlichem Ergebnis zu kommen, musste eine Auswertungsmethode ausgewählt werden, die alle Datensätze gleich repräsentativ behandelt. Um nicht nur eine graphische Korrelation durch Kibana bzw. ElasticSearch zu bestimmen wurde sich auf die Verwendung eines Korrelationsgrades geeinigt. Schließlich konnte dieser mit Numpy in Python bestimmt werden.