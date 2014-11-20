In this section we will describe the KLE (Kibana, Logstash, Elastic Serach) stack for monitoring log file of a Power Matcher cluster.

## KLE stack
The KLE stack stands for [(K)ibana](http://www.elasticsearch.org/overview/kibana/), [(L)ogstash](http://logstash.net) and [(E)lastic Search](http://www.elasticsearch.org/) stack. The Power Matcher logfiles will be parsed with Logstash. The Logstash agent will send the parsed information to Elastic Search, all the information will be indexed. The Kibana component provides a dashboard client on top of Elastic Search.

## Elastic Search

## Logstash

## Kibana

## Remote monitoring with REDIS