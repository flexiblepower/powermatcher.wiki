# Creating a Device Agent

##Overview

In this part of the tutorial, you will learn how to create your own device agent. The device we will be creating is a freezer.

# Creating the basic class

In eclipse, right click on the `net.powermatcher.examples` package in the `net.powermatcher.examples` project. Select new -> Class. Enter `Freezer` in the Name field and click on Finish.

## Inheritance

A `Freezer` is a device agent, so it has to implement the `AgentRole` interface. It also has to be able to send updates to its observers, so it had so extends `ObservableBase`. 
Next, hover your mouse over Freezer and select `Add unimplemented methods`. Eclipse will provide all methods that need to be implemented.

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

We have to add several fields:

* `Logger LOGGER` to display console output. Powermatcher uses **slf4j**
* `String agentId` to identify the freezer instance in the Powermatcher cluster. 
* `Session session` to link this instance to a `MatcherAgent` instance.
* `ScheduledFuture<?> scheduledFuture` and `scheduler` to be able to function in the multithreaded powermatcher environment.
* `TimeService timeService` to provide the `LOGGER` and Observable events with the current time.

Now that we have these fields, let's work on getters and setters methods:

* `getObserverId()` returns `agentId`.
* create setters for `timeService` and `scheduler`. Setters are needed because you can add your own. implementation of these interfaces. For example: a TimeService that runs faster for simulation purposes.

```
package net.powermatcher.examples;

import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.ScheduledFuture;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import net.powermatcher.api.AgentRole;
import net.powermatcher.api.Session;
import net.powermatcher.api.TimeService;
import net.powermatcher.api.data.Price;
import net.powermatcher.core.monitoring.BaseObservable;

public class Freezer extends BaseObservable implements AgentRole {

    private static final Logger LOGGER = LoggerFactory.getLogger(Freezer.class);

    private ScheduledFuture<?> scheduledFuture;

    private ScheduledExecutorService scheduler;

    private Session session;

    private TimeService timeService;

    private String agentId;

    //left some code out here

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

}
```

## Session management

Session management in this class is simple, you only have to set `session` in `connectToMatcher` and set it to `null` in  `disconnectFromMatcher`. OGSi and the `SessionManager` handle the rest

```
    @Override
    public void connectToMatcher(Session session) {
        this.session = session;
    }

    @Override
    public void disconnectFromMatcher(Session session) {
        this.session = null;
    }
```

## The actual business logic

Now we get to the actual functionality of our `Freezer`: sending `bids`and receiving `prices`.

### Sending bids

To send bids, we will create `doBidUpdate()`. The basic functionality of this method is to create a `Bid` and send that bid to the `MatcherAgent` through the `session`. For the purposes of this demo, we will be sending static, hardcoded bids.

```
    protected void doBidUpdate() {
        if (session != null) {
            Bid newBid = new Bid(session.getMarketBasis(), new PricePoint(0, 21));
            session.updateBid(newBid);
        }
    }
```

We will probably also want to log this bid to the console and send an `OutgoingBidUpdateEvent` to all `Observers` of this `Freezer` instance. So the final method wil be:

```
    protected void doBidUpdate() {
        if (session != null) {
            Bid newBid = new Bid(session.getMarketBasis(), new PricePoint(0, -700));
            LOGGER.debug("updateBid({})", newBid);
            session.updateBid(newBid);
            this.publishEvent(new OutgoingBidUpdateEvent(agentId, session.getSessionId(), timeService.currentDate(),
                    newBid));
        }
    }
```
### Receiving prices

A price is updated by a MatcherRole calling the `updatePrice(Price newPrice)` method. Again, in the demo we won't be doing anything with the incomming price. We are only going to log it and send an `IncomingPriceUpdateEvent` to all `Observers` of this `Freezer` instance.

```
    @Override
    public void updatePrice(Price newPrice) {
        LOGGER.debug("updatePrice({})", newPrice);
        publishEvent(new IncomingPriceUpdateEvent(agentId, session.getSessionId(), timeService.currentDate(), newPrice));

        LOGGER.debug("Received price update [{}]", newPrice);
    }
```
# OSGI

Last up are the OSGI configuration, annotations and methods.

## The `Config` interface

We will start by creating an inner interface called Config. (It doesn't have to be called Config, but Powermatcher uses that name.) This class will be the `Service Factory object` and OSGi will use it to create new instances with the given Parameters.

A `Freezer` instance needs 2 properties: the `agentId `and `bidUpdateRate`. We will use the OSGi `@Meta.AD` annotation to provide a default value for both fields and a description for the bidUpdateRate.

```
     public static interface Config {
        @Meta.AD(deflt = "freezer")
        String agentId();

        @Meta.AD(deflt = "30", description = "Number of seconds between bid updates")
        long bidUpdateRate();
    }
```

Now the class itself can be annotated and `Config` can be configured to be the `Service Factory object`

```
@Component(designateFactory = Freezer.Config.class, immediate = true, provide = { Observable.class, AgentRole.class })
public class Freezer extends BaseObservable implements AgentRole {
```

## Lifecycle management

To create managed instances, OSGi needs 2 things: an `activate` method and a `deactivate` method.

### Activate


We will start by creating an configurable instance of our `Config` interface to be able to access the configuration parameters. We set the agentId value and then `scheduledFuture` will create a thread that will call `doBidUpdate()` at a set interval, defined by the `bidUpdateRate`. As always, this action will be logged.

Finally, this method has to be annotated with `@Activate` 

```
    @Activate
    public void activate(Map<String, Object> properties) {
        Config config = Configurable.createConfigurable(Config.class, properties);
        agentId = config.agentId();

        scheduledFuture = scheduler.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                doBidUpdate();
            }
        }, 0, config.bidUpdateRate(), TimeUnit.SECONDS);

        LOGGER.info("Agent [{}], activated", config.agentId());
    }
```

### Deactivate

This method disconnects the session and cancels the scheduledFuture that is running the thread doing all the bid updates. Add some logging and you're done.
Similar to the `activate` method, this method will be annotated with `@Deactivate`.
```
    @Deactivate
    public void deactivate() {
        if (session != null) {
            session.disconnect();
        }

        scheduledFuture.cancel(false);

        LOGGER.info("Agent [{}], deactivated", agentId);
    }
```
### Annotation

The only thing left to to now, is add the `@Reference` annotation to `setTimeService` and `setScheduler`
 
```
    @Reference
    public void setScheduler(ScheduledExecutorService scheduler) {
        this.scheduler = scheduler;
    }

    @Reference
    public void setTimeService(TimeService timeService) {
        this.timeService = timeService;
    }
```

That's it! You just created a Basic device agent. You can now fire up OSGI like we did in the [SimplePMCluster](Simple PM cluster) section and add a `Freezer` to the mix. If you run both a freezer and a pvpanel, you will notce that the aggregated bid will be different this time.

If the `Freezer `does not show up in your config adming, you will probably have to rebuild the project with the bundle file of the net.powermatcher.examples project.

#Final class

```
package net.powermatcher.examples;

import java.util.Date;
import java.util.Map;
import java.util.Random;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.ScheduledFuture;
import java.util.concurrent.TimeUnit;

import net.powermatcher.api.AgentEndpoint;
import net.powermatcher.api.Session;
import net.powermatcher.api.TimeService;
import net.powermatcher.api.data.Bid;
import net.powermatcher.api.data.Price;
import net.powermatcher.api.data.PricePoint;
import net.powermatcher.api.data.PriceUpdate;
import net.powermatcher.api.monitoring.ObservableAgent;
import net.powermatcher.core.BaseDeviceAgent;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import aQute.bnd.annotation.component.Activate;
import aQute.bnd.annotation.component.Component;
import aQute.bnd.annotation.component.Deactivate;
import aQute.bnd.annotation.component.Reference;
import aQute.bnd.annotation.metatype.Configurable;
import aQute.bnd.annotation.metatype.Meta;

@Component(designateFactory = WindTurbine.Config.class, immediate = true, provide = { ObservableAgent.class,
        AgentEndpoint.class })
public class WindTurbine extends BaseDeviceAgent implements AgentEndpoint {
    private static final Logger LOGGER = LoggerFactory.getLogger(WindTurbine.class);

    private static Random generator = new Random();

    public static interface Config {
        @Meta.AD(deflt = "concentrator")
        String desiredParentId();

        @Meta.AD(deflt = "windTurbine")
        String agentId();

        @Meta.AD(deflt = "30", description = "Number of seconds between bid updates")
        long bidUpdateRate();

        @Meta.AD(deflt = "-2100", description = "The mimimum value of the random demand.")
        double minimumDemand();

        @Meta.AD(deflt = "-2000", description = "The maximum value the random demand.")
        double maximumDemand();
    }

    private ScheduledFuture<?> scheduledFuture;
    private ScheduledExecutorService scheduler;
    private TimeService timeService;
    private double minimumDemand;
    private double maximumDemand;

    @Activate
    public void activate(Map<String, Object> properties) {
        Config config = Configurable.createConfigurable(Config.class, properties);
        this.setAgentId(config.agentId());
        this.setDesiredParentId(config.desiredParentId());
        this.minimumDemand = config.minimumDemand();
        this.maximumDemand = config.maximumDemand();
        scheduledFuture = scheduler.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                doBidUpdate();
            }
        }, 0, config.bidUpdateRate(), TimeUnit.SECONDS);
        LOGGER.info("WindTurbine [{}], activated", config.agentId());
    }

    @Deactivate
    public void deactivate() {
        Session session = getSession();
        if (session != null) {
            session.disconnect();
        }
        scheduledFuture.cancel(false);
        LOGGER.info("WindTurbine [{}], deactivated", this.getAgentId());
    }

    protected void doBidUpdate() {
        if (getMarketBasis() != null) {
            double demand = minimumDemand + (maximumDemand - minimumDemand) * generator.nextDouble();

            PricePoint pricePoint1 = new PricePoint(new Price(getMarketBasis(),
                    getMarketBasis().getMinimumPrice()), demand);
            PricePoint pricePoint2 = new PricePoint(new Price(getMarketBasis(),
                    getMarketBasis().getMaximumPrice()), minimumDemand);

            Bid newBid = createBid(pricePoint1, pricePoint2);
            LOGGER.debug("updateBid({})", newBid);
            publishBid(newBid);
        }
    }

    @Override
    public void updatePrice(PriceUpdate newPrice) {
        LOGGER.debug("Received price update [{}], current bidNr = {}", newPrice, getCurrentBidNr());
        super.updatePrice(newPrice);
    }

    @Reference
    public void setScheduler(ScheduledExecutorService scheduler) {
        this.scheduler = scheduler;
    }

    @Reference
    public void setTimeService(TimeService timeService) {
        this.timeService = timeService;
    }

    @Override
    protected Date now() {
        return timeService.currentDate();
    }
}
```