In the previous section [[PowerMatcher Core|https://github.com/flexiblepower/powermatcher/wiki/PowerMatcher-Core]] we laid down the foundation of the Core components: the Agents. This section elaborates on the Interfaces that were defined for communication...some you might already now from the previous section...some might be new.

--------------------------

The connections between the agents are realized through AgentEndpoints and MatcherEndpoints (Interfaces).

* An [[AgentEndPoint|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.api/src/net/powermatcher/api/AgentEndpoint.java]] can **receive Prices**.
* A  [[MatcherEndPoint|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.api/src/net/powermatcher/api/MatcherEndpoint.java]] can **receive Bids** 

Both EndPoints extend the [[Agent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.api/src/net/powermatcher/api/Agent.java]] Interface which allows for getting some basic Agent information.

An Auctioneer will always implement a MatcherEndpoint, the Concentrator will implement an AgentEndpoint and a MatcherEndpoint. A DeviceAgent will implement an AgentEndpoint. As you may have noticed, the Concentrator has two Endpoints. If you like; the Concentrator is both female and male :). Figure 2 shows the connections between the agents. 

![](agentendpoints.png)

**Figure 2 - Connection of agents**

----------------------------


# Events

***

![](publishPrice.png)

**Figure 5 - Publish PriceUpdates and update Bids**

The PowerMatcher is an event driven system. Lets look at how each agent generates events:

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

----------------------------------
In an earlier version of the PowerMatcher we learned that oscillative behaviour could occur; to solve this problem we introduced bidNumbers. So each bid has a unique ID and each Agent can lookup the correct bid when receiving a priceUpdate. For more detailed information please turn to the [[Oscillation|https://github.com/flexiblepower/powermatcher/wiki/Oscillation]] section. 

In the PowerMatcher we distinguish different data object; for instance the marketBasis, a pointBid or an arrayBid. The difference between the various data objects is covered in more detail in the [[Data Object|https://github.com/flexiblepower/powermatcher/wiki/DataObjects]] section. 

---------------------------------

