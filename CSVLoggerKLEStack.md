# Monitoring with CSVLogger and KLE Stack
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
- configure Logstash

`  input {`
	`file {`
		`path => "${LOG_PATH}/*_bid_log_*.csv"`
		`start_position => "beginning"`
		`type => "bidlog"`
	`}`
	`file {`
		`path => "${LOG_PATH}/*_price_log_*.csv"`
		`start_position => "beginning"`
		`type => "pricelog"`
	`}`
  `}`



- run Logstash

## Kibana

## Remote monitoring options