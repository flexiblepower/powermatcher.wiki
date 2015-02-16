Bid curves are send higher up the hierarchy they are received by the parent agent. 

![Bids go Up! Prices go Down!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/Aggregated.png)

A parent agent is always a concentrator or auctioneer agent. Both agents aggregate the received bid curves and compose a new single bid curve. Aggregation means as much as adding bid curves; bid curves that represent generation of energy, produce ‘negative power’ or ‘negative supply’ and are therefore subtracted. 

![Two Device Agents Bids!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/DeviceAgentBid.png)

![Two Device Agents Bids!](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/AggregatedBid.png)

This is possible because apparently, within that sub cluster, there are two devices that cancel each other out at a particular price level. The refrigerator was willing to consume 500W at a price of 0,30 cents/kW and the battery was willing to discharge at 500W at a price of 0,30 cents/kW.



After aggregation of all child agent bid curves a new aggregated bid curve is composed that resembles the **net** powerdemand as a function of the price. 
