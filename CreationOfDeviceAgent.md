# Creating a Device Agent

##Overview

In this part of the tutorial, you will learn how to create your own device agent. The device we will be creating is a wind turbine.

# Creating the basic class

In eclipse, right click on the `net.powermatcher.examples` package in the `net.powermatcher.examples` project. Select new -> Class. Enter `WindTurbine` in the Name field and click on Finish.

## Inheritance

Powermatcher has a `BaseDeviceAgent` that acts as the base class for all device agents, so we'll extend from it. A device agent also has to implement the `AgentRole` interface. Next, hover your mouse over WindTurbine and select `Add unimplemented methods`. Eclipse will provide all the methods that need to be implemented.

```
package net.powermatcher.examples;

import java.util.Date;

import net.powermatcher.api.AgentEndpoint;
import net.powermatcher.api.data.PriceUpdate;
import net.powermatcher.core.BaseDeviceAgent;

public class WindTurbine extends BaseDeviceAgent implements AgentEndpoint {

    @Override
    protected Date now() {
        // TODO Auto-generated method stub
        return null;
    }

    @Override
    protected void doBidUpdate() {
        // TODO Auto-generated method stub
    }

    @Override
    public void updatePrice(PriceUpdate priceUpdate) {
        // TODO Auto-generated method stub
    }
}
```
## Adding fields

The BaseDeviceAgent provides a lot of fields we need, but we have to add the following ourselves:

*  `Logger LOGGER` to log events. In our example, it will simply log to console. Powermatcher uses slf4j.
* `ScheduledFuture<?> scheduledFuture` and `ScheduledExecutorService scheduler` to be able to function in the multithreaded powermatcher environment.
* `TimeService timeService` to provide the `LOGGER` and Observable events with the current time.
*  `Random generator` will be used to generate a random demand between the `minimumDemand` and the  `maximumDemand`
* `minimumDemand` and `maximumDemand`, the minimum and maximum value of the demand.
    
Now that we have these fields, let's create some setters methods:

* Create setters for `timeService` and `scheduler`. Setters are needed because you can add your own implementation of these interfaces. For example: a `TimeService` that runs faster for simulation purposes.
* Implement `now` to return the current date from the `timeService`.

```
package net.powermatcher.examples;

import java.util.Date;
import java.util.Random;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.ScheduledFuture;

import net.powermatcher.api.AgentEndpoint;
import net.powermatcher.api.TimeService;
import net.powermatcher.api.data.PriceUpdate;
import net.powermatcher.core.BaseDeviceAgent;

public class WindTurbine extends BaseDeviceAgent implements AgentEndpoint {

    private static Random generator = new Random();
    private static final Logger LOGGER = LoggerFactory.getLogger(WindTurbine.class);    

    private ScheduledFuture<?> scheduledFuture;
    private ScheduledExecutorService scheduler;
    private TimeService timeService;
    private double minimumDemand;
    private double maximumDemand;
    
    //left out some code

    public void setScheduler(ScheduledExecutorService scheduler) {
        this.scheduler = scheduler;
    }

    public void setTimeService(TimeService timeService) {
        this.timeService = timeService;
    }
    
    @Override
    protected Date now() {
        return timeService.currentDate();
    }
}
```

## The actual business logic

Now we get to the actual functionality of our `WindTurbine`: sending `bids`and receiving `prices`.

### Sending bids

To send bids, we will implements `doBidUpdate()`. The basic functionality of this method is to create a `Bid` and send that bid to a `MatcherEndpoint` through the `session`. For the purposes of this demo, we will be sending randomly generated bids. But in a real Device Agent; new Bids will often be the result due a change in the state of the Device...so if the Wind will start blowing harder it will want to offer more Power to the market: hence the maximumDemand will probably coupled to the Power Output of the Windmill in some way..... 

1. use the generator to create a random demand, based on the `minimumDemand` and the  `maximumDemand`
2. create 2 `PricePoints`, one based on the random demand and the other one on the `minimumDemand` to get a descending demand.
3. call the `createBid` super method to create a `PointBid`.
4. use the LOGGER to log this new bid
5. finally, call `BaseDeviceAgent`'s `publishBid` method. `publishBid` sends an `OutgoingBidUpdateEvent` to all `Observers` of this `WindTurbine` instance, and send the Bid to its `MatcherEndpoint` through the session. 

```
@Override
protected void doBidUpdate() {
    if (getMarketBasis() != null) {
        double demand = minimumDemand + (maximumDemand - minimumDemand) * generator.nextDouble();
         PricePoint pricePoint1 = new PricePoint(new Price(getMarketBasis(), getMarketBasis().getMinimumPrice()),
                    demand);
        PricePoint pricePoint2 = new PricePoint(new Price(getMarketBasis(), getMarketBasis().getMaximumPrice()),
                    minimumDemand);

        Bid newBid = createBid(pricePoint1, pricePoint2);
        LOGGER.debug("updateBid({})", newBid);
        publishBid(newBid);
    }
}
```

### Receiving prices

A price is updated by a MatcherRole calling the `updatePrice(PriceUpdate priceUpdate)` method. Again, in the demo we won't be doing anything with the incoming price. We are only going to log it and send an `IncomingPriceUpdateEvent` to all `Observers` of this `WindTurbine` instance. Make sure to turn this into a synchronized method to prevent concurrency issues.

```
@Override
public synchronized void updatePrice(PriceUpdate priceUpdate) {
    LOGGER.debug("Received price update [{}], current bidNr = {}", priceUpdate, getCurrentBidNr());
    publishEvent(new IncomingPriceUpdateEvent(getClusterId(), getAgentId(), 
        getSession().getSessionId(), now(), priceUpdate, Qualifier.AGENT));
    }
```
# OSGI

Last up are the OSGI configuration, annotations and methods.

## The `Config` interface

We will start by creating an inner interface called Config. (It doesn't have to be called Config, but Powermatcher uses that name.) This class will be the `Service Factory object` and OSGi will use it to create new instances with the given Parameters.

A `WindTurbine` instance needs 5 properties: 

* `desiredParentId ` : The id of the desired parent.
* `agentId` : The id of this windTurbine.
* `bidUpdateRate` : The number of seconds between bid updates.
* `minimumDemand` : The mimimum value of the random demand.
* `maximumDemand` : The maximum value the random demand.

We will use the OSGi `@Meta.AD` annotation to provide a default value for both fields and a description for these values.

```
public static interface Config {
    @Meta.AD(deflt = "concentrator")
    String desiredParentId();

    @Meta.AD(deflt = "windturbine")
    String agentId();

    @Meta.AD(deflt = "30", description = "Number of seconds between bid updates")
    long bidUpdateRate();

    @Meta.AD(deflt = "-700", description = "The mimimum value of the random demand.")
    double minimumDemand();

    @Meta.AD(deflt = "-600", description = "The maximum value the random demand.")
    double maximumDemand();
}
```

Now the class itself can be annotated and `Config` can be configured to be the `Service Factory object`

```
@Component(designateFactory = WindTurbine.Config.class, immediate = true, provide = { Observable.class, AgentRole.class })
public class WindTurbine extends BaseObservable implements AgentRole {
```

## Lifecycle management

To create managed instances, OSGi needs 2 things: an `activate` method and a `deactivate` method.

### Activate

We will start by creating an configurable instance of our `Config` interface to be able to access the configuration parameters. We set the property values and then `scheduledFuture` will create a thread that will call `doBidUpdate()` at a set interval, defined by the `bidUpdateRate`. As always, this action will be logged.

Finally, this method has to be annotated with `@Activate` 

```
@Activate
public void activate(Map<String, Object> properties) {
    Config config = Configurable.createConfigurable(Config.class, properties);
    this.setAgentId(config.agentId());
    this.setDesiredParentId(config.desiredParentId());
    this.setServicePid((String) properties.get("service.pid"));
    this.minimumDemand = config.minimumDemand();
    this.maximumDemand = config.maximumDemand();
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
    Session session = getSession();
    if (session != null) {
        session.disconnect();
    }
    scheduledFuture.cancel(false);
    LOGGER.info("Agent [{}], deactivated", this.getAgentId());
}
```
### Annotation

The only thing left to to now, is add the `@Reference` annotation to `setTimeService` and `setScheduler`. This will allow OSGi to inject an instance of these interfaces into your class.
 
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

That's it! You just created a Basic device agent. You can now fire up OSGI like we did in the [SimplePMCluster](Simple PM cluster) section and add a `WindTurbine` to the mix. 

If the `WindTurbine `does not show up in your config adming, you will probably have to rebuild the project with the bundle file of the net.powermatcher.examples project.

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
import net.powermatcher.api.monitoring.Qualifier;
import net.powermatcher.api.monitoring.events.IncomingPriceUpdateEvent;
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

        @Meta.AD(deflt = "windturbine")
        String agentId();

        @Meta.AD(deflt = "30", description = "Number of seconds between bid updates")
        long bidUpdateRate();

        @Meta.AD(deflt = "100", description = "The mimimum value of the random demand.")
        double minimumDemand();

        @Meta.AD(deflt = "121", description = "The maximum value the random demand.")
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
        this.setServicePid((String) properties.get("service.pid"));

        this.minimumDemand = config.minimumDemand();
        this.maximumDemand = config.maximumDemand();
        scheduledFuture = scheduler.scheduleAtFixedRate(new Runnable() {
            @Override
            public void run() {
                doBidUpdate();
            }
        }, 0, config.bidUpdateRate(), TimeUnit.SECONDS);
        LOGGER.info("Agent [{}], activated", config.agentId());
    }

    @Deactivate
    public void deactivate() {
        Session session = getSession();
        if (session != null) {
            session.disconnect();
        }
        scheduledFuture.cancel(false);
        LOGGER.info("Agent [{}], deactivated", this.getAgentId());
    }

    @Override
    protected void doBidUpdate() {
        if (getMarketBasis() != null) {
            double demand = minimumDemand + (maximumDemand - minimumDemand) * generator.nextDouble();

            PricePoint pricePoint1 = new PricePoint(new Price(getMarketBasis(), getMarketBasis().getMinimumPrice()),
                    demand);
            PricePoint pricePoint2 = new PricePoint(new Price(getMarketBasis(), getMarketBasis().getMaximumPrice()),
                    minimumDemand);

            Bid newBid = createBid(pricePoint1, pricePoint2);
            LOGGER.debug("updateBid({})", newBid);
            publishBid(newBid);
        }
    }

    @Override
    public synchronized void updatePrice(PriceUpdate priceUpdate) {
        LOGGER.debug("Received price update [{}], current bidNr = {}", priceUpdate, getCurrentBidNr());
        publishEvent(new IncomingPriceUpdateEvent(getClusterId(), getAgentId(), getSession().getSessionId(), now(),
                priceUpdate, Qualifier.AGENT));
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