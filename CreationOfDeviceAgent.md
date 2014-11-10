# Creating a Device Agent

##Overview

In this part of the tutorial, you will learn how to create your own device agent. The device we will be creating is a freezer.

## Creating the class

In eclipse, right click on the `net.powermatcher.examples` package in the `net.powermatcher.examples` project. Select new -> Class. Next, enter `Freezer` in the Name field and click on Finish.

A `Freezer` is a device agent, so it has to implement the `AgentRole` interface. It also has to be able to send updates to its observers, so it had so extends `ObservableBase`. 
Next, hover your mouse over Freezer and select `Add unimplemented methods`. Eclipse will provide all methods that need to be implemented

```
package net.powermatcher.examples;

import net.powermatcher.api.AgentRole;
import net.powermatcher.api.Session;
import net.powermatcher.api.data.Price;
import net.powermatcher.core.monitoring.ObservableBase;

public class Freezer extends ObservableBase implements AgentRole{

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
* `AgentId` to identify the freezer instance in the Powermatcher cluster. In a later step, we will add a default value for OSGi.
* `session` to link this instance to a `MatcherAgent` instance.
* ``
* ``
* ``



