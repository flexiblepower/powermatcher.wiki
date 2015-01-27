# Monitoring with CSVLogger and KLE Stack
## KLE stack
The KLE stack stands for [(K)ibana](http://www.elasticsearch.org/overview/kibana/), [(L)ogstash](http://logstash.net) and [(E)lastic Search](http://www.elasticsearch.org/) stack. The figure below represents the example/test PM monitoring setup.
![](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/pm-monitoring.jpg)
First we have to configure a CSVLogger component in Felix web console. This logger will produce csv logfiles. A Logstash Agent will read and parse the log files to JSON events. The events are pushed to the Elastic Search database. With the Kibana frontend we are able to construct several monitoring dashboards.

## CSVLogger
![](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/configuration-csvlogger.png)

## Elastic Search
- Download http://www.elasticsearch.org/overview/elkdownloads/ and unzip Elastic Search
- Run `bin/elasticsearch` on Unix,or `bin/elasticsearch.bat` on Windows
- Open your browser and surf to http://localhost:9200/

## Logstash
- download Logstash
- install Logstash
- configure Logstash
- run Logstash

## Kibana
- download Kibana
- install Kibana
- run Kibana

## Remote monitoring options