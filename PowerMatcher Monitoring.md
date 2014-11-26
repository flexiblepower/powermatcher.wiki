# Monitoring Power Matcher
In this section we will give an example of how to monitor an Power Matcher cluster. We will use the KLE (Kibana, Logstash, Elastic Search), together with the a CSVLogger. For a more advanced example with Logstash integration, please look at the [FPAI Monitoring](https://github.com/flexiblepower/fpai-monitoring).

## KLE stack
The KLE stack stands for [(K)ibana](http://www.elasticsearch.org/overview/kibana/), [(L)ogstash](http://logstash.net) and [(E)lastic Search](http://www.elasticsearch.org/) stack. The figure below represents the example/test PM monitoring setup.
![](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/pm-monitoring.jpg)
First we have to configure a CSVLogger component in Felix web console. This logger will produce csv logfiles. A Logstash Agent will read and parse the log files to JSON events. The events are pushed to the Elastic Search database. With the Kibana frontend we are able to construct several monitoring dashboards.

## CSVLogger
![](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/configuration-csvlogger.png)

## Elastic Search
- download Elastic Search
- install Elastic Search
- run Elastic Search

## Logstash
- download Logstash
- install Logstash
- run Logstash

## Kibana

## Remote monitoring options