Bids are send higher up the hierarchy where they are received by the parent agent. 

![Bids go Up! Prices go Down!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/Aggregated.png)

A parent agent is always a Concentrator or Auctioneer agent.

Bids that represent generation of energy, produce ‘negative power’ and are therefore negative. Consumption Bids are represented by positive Bids. 

![Consumption and Production Bids!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/BaseBid.png)

In the following example two Device Agents, the Freezer and the Battery send out a Bid which is received by the Concentrator Agent: the House. 

![Two Device Agents Bids!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/DeviceAgentBid.png)

The Concentrator agent aggregates the received bid curves and composes a new single Bid. Aggregation simply means adding Bids, since a production Bid is 'negative' it is automatically subtracted.

![Two Device Agents Bids!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/AggregatedBid.png)

By , within that sub cluster, there are two devices that cancel each other out at a particular price level. The refrigerator was willing to consume 500W at a price of 0,30 cents/kW and the battery was willing to discharge at 500W at a price of 0,30 cents/kW.



After aggregation of all child agent bid curves a new aggregated bid curve is composed that resembles the **net** powerdemand as a function of the price. 
