# Creating a Device Agent

##Overview

In this part of the tutorial, you will learn how to create your own device agent. The device we will be creating is a freezer.

## Creating the class

In eclipse, right click on the `net.powermatcher.examples` package in the `net.powermatcher.examples` project. Select new -> Class. Next, enter `Freezer` in the Name field and click on Finish.

## Inheritance

A `Freezer` is a device agent, so it has to implement the `AgentRole` interface. It also has to be able to send updates to its observers, so it had so extends `ObservableBase`. 
Next, hover your mouse over Freezer and select `Add unimplemented methods`. Eclipse will provide all methods that need to be implemented

```
package net.powermatcher.examples;

import net.powermatcher.api.AgentRole;
import net.powermatcher.api.Session;
import net.powermatcher.api.data.Price;
import net.powermatcher.core.monitoring.BaseObservable;

public class Freezer extends BaseObservable implements AgentRole {

	@Override
	public String getObserverId() {
		// TODO Auto-generated method stub
		return null;
	}

	@Override
	public void connectToMatcher(Session session) {
		// TODO Auto-generated method stub	
	}

	@Override
	public void disconnectFromMatcher(Session session) {
		// TODO Auto-generated method stub	
	}

	@Override
	public void updatePrice(Price newPrice) {
		// TODO Auto-generated method stub	
	}
}
```
## Adding fields

We have to add several fields

* `LOGGER` to display console output.
* `agentId` to identify the freezer instance in the Powermatcher cluster. In a later step, we will add a default value for OSGi.
* `session` to link this instance to a `MatcherAgent` instance.
* `scheduledFuture` and `scheduler` to be able to function in the multithreaded powermatcher environment.
* `timeService` to provide the `LOGGER` and Observable events with the current time.

Now that you have these fields `getObserverId()` and create setters for `timeService` and `scheduler`, because they can have different implementations.

```
...

public class Freezer extends BaseObservable implements AgentRole {

	private static final Logger LOGGER = LoggerFactory.getLogger(PVPanelAgent.class);

	private ScheduledFuture<?> scheduledFuture;

	private ScheduledExecutorService scheduler;

	private Session session;

	private TimeService timeService;

	private String agentId;

	@Override
	public String getObserverId() {
		return this.agentId;
        }

        public void setScheduler(ScheduledExecutorService scheduler) {
		this.scheduler = scheduler;
	}

	public void setTimeService(TimeService timeService) {
		this.timeService = timeService;
	}
...
```




