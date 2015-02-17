In the previous section [[Architecture|https://github.com/flexiblepower/powermatcher/wiki/Architecture-PowerMatcher]] you've learned about our different Agents. This section delves deeper in how the Agents were implemented technically.

### Package: [[net.powermatcher.core|https://github.com/flexiblepower/powermatcher/tree/master/net.powermatcher.core]]
***
# Agents
Each Agent: [[Auctioneer|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/auctioneer/Auctioneer.java]], [[Concentrator|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java]], [[Base Device Agent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BaseDeviceAgent.java]], [[Objective Agent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/objectiveagent/BaseObjectiveAgent.java]], inherits from the base class [[BaseAgent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BaseAgent.java]]. The BaseAgent contains some ID-information like agentId, clusterId etc.

![Inheritence](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/Inheritence.png)
**Figure 1 - Inheritence**

The connections between the agents are realized through AgentEndpoints and MatcherEndpoints (Interfaces).

* An [[AgentEndPoint|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.api/src/net/powermatcher/api/AgentEndpoint.java]] can **receive Prices**.
* A  [[MatcherEndPoint|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.api/src/net/powermatcher/api/MatcherEndpoint.java]] can **receive Bids** 

Both EndPoints extend the [[Agent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.api/src/net/powermatcher/api/Agent.java]] Interface which allows for getting some basic Agent information.

An Auctioneer will always implement a MatcherEndpoint, the Concentrator will implement an AgentEndpoint and a MatcherEndpoint. A DeviceAgent will implement an AgentEndpoint. As you may have noticed, the Concentrator has two Endpoints. If you like; the Concentrator is both female and male :). Figure 2 shows the connections between the agents. 

![](agentendpoints.png)

**Figure 2 - Connection of agents**

----------------------------

# Sessions

Agents don't connect directly, **they connect through** [["Sessions"|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.api/src/net/powermatcher/api/Session.java]]. Sessions are really handy because this concept helps us a lot later on  when we explain setting up a distributed system with remote agents on physically seperated computers.
***

![](sessionManager.png)

**Figure 3 - Connection with Sessions**

The [[sessionManager|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionManager.java]] receives the necessary information from OSGI; it will create a new [[Session Object|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionImpl.java]] where it connects two Agents by calling connectToAgent() and connectToMatcher() and it tells both Agents to communicate over that Session.

Example: 
* An Auctioneer with ID “Auctioneer” and a Concentrator with ID “Concentrator_A”. 
* The [[sessionManager|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionManager.java]] will receive an update.
* The [[sessionManager|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionManager.java]]  will [[create a new Session|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionManager.java#L140]] with ID = "Concentrator_A:Auctioneer" and set the session's variables this.AgentEndpoint and this.MatcherEndpoint. 
* The agentEndpoint and matcherEndpoint will be connected through a new [[Session|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionImpl.java]] by [[setting connectToMatcher(Session) and connectToAgent(Session)|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionManager.java#L141]].

However, it should also be possible for an Agent to iniate a connection by itself. For instance a Device Agent wants to connect to a particular Concentrator. This is explained in the following section....

## Self-establishing connection
---------------------------------
![](sessionmanagerConnections.png)

**Figure 4 - Automatic connection in sessionManager**

Instead of manually wiring each of the Agents it is desirable that an Agent can connect to the PowerMatcher cluster if it knows where to connect. The Agent informs the sessionManager (this could be from a remote location) that he wants to connect to a specific agent; how to do this? Easy Peasy...

* An agent has two important ID’s: The **agentId** and the **desiredParentId**. 
* The agentId is his own ID.
* The desiredParentId is the ID the Agent wants to connect with.

In Figure 4 you can see the ID’s of the agents.

* DeviceAgent: 	agentId = DeviceAgent, desiredParentId = Concentrator.
* Concentrator:	agentId = Concentrator, desiredParentId = Auctioneer.
* Auctioneer:	agentId = Auctioneer, desiredParentId = NULL.

Resulting Sessions: "DeviceAgent:Concentrator"  or "Concentrator:Auctioneer"

The sessionManager holds a list with desiredConnections. When an agent connects to the cluster, the sessionManager validates if the desiredConnection exists **AND** if the agentId is **unique** **AND**  if it is **whitelisted**. If there is a desiredConnection  for that agentId and desiredParentId and the agentId is unique and whitelisted, the connection will be established. 

---------------------------------
Agent Uniqueness feature checks that there are no name collisions in the cluster; this could otherwise lead to strange behaviour of a single agent connecting to multiple parents. For more information please read the [[Agent Uniquness| https://github.com/flexiblepower/powermatcher/wiki/UniqueAgent]] section.

The Whitelist feature validates which Agents are allowed to connect to the cluster. For more information please read the [[Whitelist|https://github.com/flexiblepower/powermatcher/wiki/whitelist]] section.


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

## Objective agent and the Objective auctioneer

![](objective_agent.png)

**Figure 6 - Objective agent**

The PowerMatcher core contains a special agent called the ObjectiveAgent. In addition the PowerMatcher core contains a class [[ObjectiveAuctioneer|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/auctioneer/ObjectiveAuctioneer.java]]. The ObjectiveAgent is used in combination with the ObjectiveAuctioneer.

The ObjectiveAuctioneer has the same purpose as the normal Auctioneer: to receive and aggregate Bids and determine the equilibrium prices. Additionaly the ObjectiveAuctioneer receives a Bid from the ObjectiveAgent, but before the ObjectiveAgent can determine its Bid it needs to receive the aggregatedBid from the ObjectiveAuctioneer unaffected. The special ObjectiveAuctioneer aggregates the Device Agent Bids with the ObjectiveAgent Bid after the ObjectiveAgent was able to determine what the objective Bid should be. After aggregation the price will be send to the Device Agents and the ObjectiveAgent.

![](seq_diagram_objective_agent.png)

**Figure 7 - Sequence diagram for the Objective agent**

* The ObjectiveAgent has an interface ObjectiveEndpoint which will add two methods notifyPriceUpdate(Price) and handleAggregatedBid(Bid). 
* In [[handleAggregatedBid(Bid)|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.examples/src/net/powermatcher/examples/ObjectiveAgent.java#L57]] the ObjectiveAgent receives the aggregated Bid from the Device Agents from the ObjectiveAuctioneer. 
* After receiving the aggregated Bid from the Device Agents, the ObjectiveAgent will determine his Bid objective Bid and sends it back to the ObjectiveAuctioneer.
* The ObjectiveAuctioneer will aggregate the ObjectiveBid with the other Bids.
* After aggregation of the Bid from the ObjectiveAgent and the Device Agents, the ObjectiveAuctioneer will again determine the equilibrium price and send a price update to the Device Agents (updatePrice(Price)) and will send a price update to the ObjectiveAgent (notifyPrice(Price)).

----------------------------------
To get an overview of all the core components just explained and more...check out the next section: [[Core Components|https://github.com/flexiblepower/powermatcher/wiki/CoreComponents]]

Or skip and continue reading about the [[PowerMatcher API|https://github.com/flexiblepower/powermatcher/wiki/PowerMatcher-API]]