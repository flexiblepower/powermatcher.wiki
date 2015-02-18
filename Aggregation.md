
Dear reader, this section might just be one of the most important concepts behind the PowerMatcher! It explains Bid Aggregation and allows the PowerMatcher to scale to a very large network of connected Devices.

-------------------------

# Bid Aggregation Concept

Bids are send higher up the hierarchy where they are received by the parent agent. 

![Bids go Up! Prices go Down!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/Aggregated.png)

A parent agent is always a Concentrator or Auctioneer agent.

Bids that represent generation of energy, produce ‘negative power’ and are therefore negative. Consumption Bids are represented by positive Bids. Please read [[Data Objects| https://github.com/flexiblepower/powermatcher/wiki/API-DataObjects]] section to understand how Bids and Prices are defined technically.

![Consumption and Production Bids!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/BaseBid.png)

In the following example two Device Agents, the Freezer and the Battery send out a Bid which is received by the Concentrator Agent: the House. 

![Two Device Agents Bids!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/DeviceAgentBid.png)

The Concentrator agent aggregates the received bid curves and composes a new single Bid. Aggregation simply means adding Bids, since a production Bid is 'negative' it is automatically subtracted.

![Two Device Agents Bids!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/AggregatedBid1.png)

Take a moment to fully understand this concept!  **An aggregated Bid represents the net demand of a sub cluster**.   It means that within the sub cluster of the House there are two devices that cancel each other out at a particular price level. E.g. The Freezer was willing to consume 200W at a price of 0,30 cents/kW and the battery was willing to discharge at 200W at a price of 0,30 cents/kW. 

After aggregation of all child agent bid curves a new aggregated bid curve is composed that resembles the full **net** demand **as a function of the price**. 

-------------------

# Technical Implementation

Bids are stored in a [[Bidcache|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BidCache.java]], an object that lives aside every Concentrator or Auctioneer. The BidCache keeps track of all Bids that are currently known to the Agent.

Once a newBid arrives, it is updated in the BidCache:

```
    public synchronized ArrayBid updateBid(final String agentId, final Bid newBid) {
        if (newBid == null) {
            throw new IllegalArgumentException();
        }
        TimeService timeSource = this.timeService;
        long currentTime = (timeSource == null) ? 0 : timeSource.currentTimeMillis();
        BidCacheElement element = new BidCacheElement(newBid, currentTime);
        BidCacheElement oldElement = this.bidCache.put(agentId, element);
        ArrayBid oldBid = null;
        if (this.aggregatedBid != null) {
            if (oldElement != null) {
                oldBid = oldElement.getBid();
                this.aggregatedBid = this.aggregatedBid.subtract(oldBid);
            }
            this.aggregatedBid = this.aggregatedBid.aggregate(newBid);
        }
        return oldBid;
    }
```

A BidCacheElement is a Bid with a timestamp. This block of code will subtract the old BidCacheElement from the BidCache and aggregates the newBid to the BidCache:

`this.aggregatedBid = this.aggregatedBid.aggregate(newBid);`

The `aggregate` function is part of the DataObject [[ArrayBid|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.api/src/net/powermatcher/api/data/ArrayBid.java]]:

```

    @Override
    public ArrayBid aggregate(Bid other) {
        if (!other.marketBasis.equals(marketBasis)) {
            throw new IllegalArgumentException("The marketbasis of the supplied bid does not equal this market basis");
        }
        ArrayBid otherBid = other.toArrayBid();

        double[] aggregatedDemand = otherBid.getDemand();
        for (int i = 0; i < aggregatedDemand.length; i++) {
            aggregatedDemand[i] += demandArray[i];
        }
        return new ArrayBid(this.marketBasis, 0, aggregatedDemand);
    }

```
 
---------------------------------
Now that you understand the concept of Bid Aggegation, determining the [[Equilibrium Price|Equilibrium]] is fairly easy!