Um die Korrelation manuell durchführen zu können, wird der Ordner [Batch-Ausführung](https://github.com/mcSchwarzer/web_db/tree/master/Batch-Ausfuehrung) benötigt, außerdem wird Python in der Version 3+ verwendet. Folgende Schritte sind nötig:

1. Führen Sie bitte in einer Shell das Skript [correlate.sh](https://github.com/mcSchwarzer/web_db/blob/master/Batch-Ausfuehrung/correlate.sh) mit dem Befehl aus:

     ```bash correlate.sh```

Achten Sie bitte darauf, wie Sie Ihre Python-Laufzeitvariable benannt haben. Verwenden Sie "python3" gehen Sie wie beschrieben vor, verwenden Sie aber "python" führen Sie bitte die Shell-Datei [correlate python.sh](https://github.com/mcSchwarzer/web_db/blob/master/Batch-Ausfuehrung/correlate_python.sh) aus.
Sie finden nun alle ausgerechneten Korrelationskoeffizienten im Ordner [docs](https://github.com/mcSchwarzer/web_db/blob/master/Batch-Ausfuehrung/docs). Dabei wurde für jede Korrelation eine eigene Datei erstellt. 
Außerdem wurde aus jeder Datendatei eine nd-json-Datei erstellt. Diese werden nun für den nächsten benötigt.

2. Um nun die Daten in Elasticsearch einzufügen, führen Sie nun bitte das Skript [docker.sh](https://github.com/mcSchwarzer/web_db/blob/master/Batch-Ausfuehrung/docker.sh) aus.
Vorraussetzung dafür ist [Docker](https://www.docker.com) und [curl](https://github.com/curl/curl/releases/tag/curl-7_59_0). Die lokalen Ports 7200, 7300 und 5601 dürfen nicht anderweitig verwendet werden.

     ```bash docker.sh```

Dabei wird ein Docker-Container heruntergeladen und zum Laufen gebracht, der Kibana und ElasticSearch beinhaltet.
Außerdem werden die zuvor in ein nd-Json-Format umgewandelten Datensätze direkt in ElasticSearch eingelesen.
Sie können nun Kibana unter [localhost:5601](localhost:5601) erreichen und Visualisierungen der Datensätze vornehmen.
Dabei müssen nur noch die Indizes in Kibana angelegt werden, welche direkt vorgeschlagen werden und übernommen werden können.