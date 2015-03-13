The PeakShavingConcentrator extends the normal Concentrator and has some additional functionality: it can Peak Shave!

# Peak Shaving Concentrator

PeakShaving is done by setting a Ceiling and Floor bandwidth, which indicates the maximum Power flow that is allowed over that node. In real life a concentrator can represent a cable or transformer and can thus be alleviated of high stress by setting limits in the virtual world.

Let's assume our earlier Aggregated Bid as shown in [[Aggregation|Aggregation]]:

![AggregatedBid](AggregatedBid1.png)

**Figure 1: Aggregated Bid @ PeakShavingConcentrator**
 
This Bid is the current state of that Concentrator, but now it receives an Equilibrium price from the Auctioneer which is very high! This Equilibrium price would result in a net power flow that lies in the red "outside constraints" region. See Figure 2:

![NoPeakShavingBid](NoPeakshavingBid1.png)

**Figure 2: Equilibrium Price results in Powerflow outside constraints  @ PeakShavingConcentrator**

Instead, the PeakShavingConcentrator takes the Equilibrium Price, finds the **New Price** that stays within constraints and forwards this manipulated price to its Device Agents: the Freezer and Battery. The sub cluster produces a net demand that is equal to the Floor limit. See Figure 3:

![PeakShavingBid](PeakshavingBid1.png)

**Figure 3: Peakshaved Bid @ PeakShavingConcentrator**

# Technical Implementation

The [[PeakShaving Concentrator|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.peakshaving/src/net/powermatcher/peakshaving/PeakShavingConcentrator.java]] extends [[Concentrator|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java]].

In the Config Admin you can set the static `floor` and `ceiling` of the PeakShaving Concentrator:

```
    protected double floor = -Double.MAX_VALUE;

    protected double ceiling = Double.MAX_VALUE;
```

When an Event is scheduled by the Runnable and executes `performUpdate()` (see below), it wil first call `transformBid()` before publishing the BidUpdate. 

```
    private final BaseMatcherEndpoint matcherPart = new BaseMatcherEndpoint() {
        @Override
        protected void performUpdate(AggregatedBid aggregatedBid) {
            Bid bid = transformBid(aggregatedBid);
            BidUpdate bidUpdate = publishBid(bid);
            saveBid(aggregatedBid, bidUpdate);
        };
    };
```
In `transformBid()` the Bid is `clipped()` at the `floor` and `ceiling`, see Figure 3.

```
    @Override
    protected Bid transformBid(Bid aggregatedBid) {
        ArrayBid bid = aggregatedBid.toArrayBid();
        double uncontrolledFlow = getUncontrolledFlow();

        if (!Double.isNaN(uncontrolledFlow)) {
            bid = bid.transpose(uncontrolledFlow);
        }
        bid = clip(bid);
        if (!Double.isNaN(uncontrolledFlow)) {
            bid = bid.transpose(-uncontrolledFlow);
        }

        return bid;
    }
```
* The PeakShavingConcentrator informs an external service of the Aggregated Bid so it can determine its required action (adjust Floor and Ceiling parameters).
* The PeakShavingConcentrator will receive price updates from the Auctioneer
* The PeakShavingConcentrator will manipulate and forward the price based on t Floor and Deiling constraints received from the external service.