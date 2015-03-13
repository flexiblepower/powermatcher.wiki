In [[Device Agent Bids|Bids]] you've learned that new Bids often originate due to a change in the state of the Device. Bids in essence are events that ripple through the system. 

# A hybrid system

***

The PowerMatcher is an event driven system but it can also turn into a scheduling system. 

A full event driven system is a system where a BidUpdate towards another Agent would automatically activate that Agent to do something with it immediately and generate a new event/ or update immediately. The advantage of such a system is that the whole system will respond to even a minor change; so if a Device Agent updates his status it will receive a priceUpdate that has processed his latest bidUpdate, relatively fast. The downside of a full event driven system; especially with a lot of agents, is that each individual event will kickstart the system and cause a shockwave.

The other extreme, a full scheduling system is a system where agents dont react immediately on every new event but wait a while possibly receiving more events in the mean time and send a new update at a scheduled time. A sort of filter system. The advantage is that we don't create an oversensitive system viable to shockwaves. However the downside is that device agents could potentially have to wait for quite a long time before receiving a price update that has processed their bidUpdate.

That's why we have created a hybrid system; a system that is normally a event driven system, but when a particular agent starts to get really busy it will naturally start to schedule by itself. 

Lets look at how each agent generates events:

![](publishPrice.png)

**Figure 1 - Publish PriceUpdates and update Bids**

## The Device Agent
A Device Agent can choose to update his bid at any point in time depending on the state of the device. For example if the Freezer just heated up because somebody opened it; it will send out a new bid asking for more energy. To get a new bid from a Device Agent to the receiving Agent we have to go through several call functions (since we are passing through multiple abstractions):

* The Device Agent will call the function [[doBidUpdate()|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.examples/src/net/powermatcher/examples/Freezer.java#L91]] (hyperlink opens an example Device Agent: the Freezer) because the state of the system changed..."The Freezer is too warm" , 
* this function calls the more general function [[publishBid()|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BaseDeviceAgent.java#L58]] in the abstract class [[BaseDeviceAgent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BaseDeviceAgent.java]]. This abstract outlines the basic functions needed for a Device Agent (see [[Create a Device Agent|https://github.com/flexiblepower/powermatcher/wiki/CreationOfDeviceAgent]] for a more in depth tutorial). 
* The abstract function publishBid() in turn calls the Session: [[session.updateBid()|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionImpl.java#L125]] 
* which in turn calls [[updateBid()|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java#L216]] at the MatcherEndPoint that delivers the new Bid to the Concentrator. 

Concurrently Bids from multiple Device Agents flow upward to the concentrators as seperate events. 

## The Concentrator
At the moment [[Concentrators|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java]] are **scheduled** to aggregate and forward a new aggregated bid at set time intervals. Sending the bid upward in the hierarchy follows an almost similar process as described above:
 
 *  doBidUpdate() -> **[[getAggregatedBid|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java#L287]]** -> session.updateBid() -> updateBid(). 


The important difference that seperates the Concentrator from the Device Agent is the ability to aggregate bids and sum them to a single aggregatedBid. The following section goes deeper into [[Aggregation|https://github.com/flexiblepower/powermatcher/wiki/Aggregation]]. Aggregation is an important concept that lies at the heart of the PowerMatcher. 

## The Auctioneer
The Auctioneer does not send any bids further up the hierarchy, it is the last in command! It also [[Aggregates Bids|https://github.com/flexiblepower/powermatcher/wiki/Aggregation]] and returns the **Equilibrium price**.  Determining the equilibrium price is **the most important** aspect of the PowerMatcher and is explained in more detail in [[Equilibrium Price|Equilibrium]]. An Equilibrium priceUpdate, or in short priceUpdate,  is currently also **scheduled**  at set time intervals. priceUpdates trickle down the hierarchy to each end node. 

Similar to the process of a bidUpdate, the [[Auctioneer|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/auctioneer/Auctioneer.java]]: 

* is running [[publishNewPrice()|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/auctioneer/Auctioneer.java#L194]]
* which calls [[session.updatePrice|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionImpl.java#L120]] for each of his sessions. 
* which in turn call [[updatePrice()|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java#L244]] at the AgentEndPoint to deliver the Price .

IMPORTANT: It is still possible that a Device Agent will never receive a priceUpdate in time for his new bidUpdate. This happens when the updateInterval is much faster than the cooldown period of a Concentrator. That is why we advice the developer of a deviceAgent to adopt a bidUpdate interval which is at least >> 5*cooldown time 


----------------------------------
In an earlier version of the PowerMatcher we learned that oscillative behaviour could occur; to solve this problem we introduced bidNumbers. So each bid has a unique ID and each Agent can lookup the correct bid when receiving a priceUpdate. For more detailed information please turn to the [[Oscillation|https://github.com/flexiblepower/powermatcher/wiki/Oscillation]] section. 

In the PowerMatcher we distinguish different data object; for instance the marketBasis, a pointBid or an arrayBid. The difference between the various data objects is covered in more detail in the [[Data Object|https://github.com/flexiblepower/powermatcher/wiki/DataObjects]] section. 

---------------------------------

Please continue to [[Data Objects|DataObjects]] to learn how Bids and Prices are defined in the protocol.