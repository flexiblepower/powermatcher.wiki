In this section we will give an example of how to monitor an Power Matcher cluster. We will use the KLE (Kibana, Logstash, Elastic Search), together with the a CSVLogger. For a more advanced example with Logstash integration, please look at the [FPAI Monitoring](https://github.com/flexiblepower/fpai-monitoring).

## KLE stack
The KLE stack stands for [(K)ibana](http://www.elasticsearch.org/overview/kibana/), [(L)ogstash](http://logstash.net) and [(E)lastic Search](http://www.elasticsearch.org/) stack. The Power Matcher logfiles will be parsed with Logstash. The Logstash agent will send the parsed information to Elastic Search, all the information will be indexed. The Kibana component provides a dashboard client on top of Elastic Search.

![](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/pm-monitoring.jpg)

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