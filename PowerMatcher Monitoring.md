In this section we will give an example of how to monitor an Power Matcher cluster. We will use the KLE (Kibana, Logstash, Elastic Search), together with the a CSVLogger. 

## KLE stack
The KLE stack stands for [(K)ibana](http://www.elasticsearch.org/overview/kibana/), [(L)ogstash](http://logstash.net) and [(E)lastic Search](http://www.elasticsearch.org/) stack. The Power Matcher logfiles will be parsed with Logstash. The Logstash agent will send the parsed information to Elastic Search, all the information will be indexed. The Kibana component provides a dashboard client on top of Elastic Search.

## Elastic Search

## Logstash

## Kibana

## Remote monitoring with REDIS