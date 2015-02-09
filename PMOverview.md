### Base structure PowerMatcher

In the previous section [[Architecture|https://github.com/flexiblepower/powermatcher/wiki/Architecture-PowerMatcher]] you've learned about our different Agents. This section delves deeper in how the Agents were implemented technically.

***

Each Agent: [[Auctioneer|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/auctioneer/Auctioneer.java]], [[Concentrator|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java]], [[Device Agent|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/BaseDeviceAgent.java]], [[Objective Agent|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/objectiveagent/BaseObjectiveAgent.java]], inherits from the base class [[BaseAgent|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/BaseAgent.java]]. The BaseAgent holds some ID-information and can attach an observable for logging capabilities.

The connections between the agents are realized through AgentEndpoints and MatcherEndpoints (Interfaces).

* An [[AgentEndPoint|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.api/src/net/powermatcher/api/AgentEndpoint.java]] can **receive Prices**.
* A  [[MatcherEndPoint|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.api/src/net/powermatcher/api/MatcherEndpoint.java]] can **receive Bids** 

Both EndPoints extend the [[Agent|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.api/src/net/powermatcher/api/Agent.java]] Interface which allows for getting some basic Agent information.

An Auctioneer will always implement a MatcherEndpoint, the Concentrator will implement an AgentEndpoint and a MatcherEndpoint. A DeviceAgent will implement an AgentEndpoint. As you may have noticed, the Concentrator has two Endpoints. This is made for the connection towards the Auctioneer and towards a DeviceAgent. Figure 2 represents the connections between the agents. 

![](agentendpoints.png)

**Figure 2 - Connection of agents**

----------------------------

### Sessions

Agents don't connect directly but through [["Sessions"|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.api/src/net/powermatcher/api/Session.java]].
***

![](sessionManager.png)

**Figure 3 - Connection with Sessions**

The [[sessionManager|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionManager.java]] receives the necessary information from OSGI; it will create a new session where it connects two Agents by calling connectToAgent() and connectToMatcher() and telling both Agents to communicate over that session.

Example: 
* An Auctioneer with id “Auctioneer_A” and a Concentrator with id “Concentrator_A”. 
* The sessionmanager will receive an update.
* Powermatcher will create a new session with id = "Concentrator_A:Auctioneer_A". 
* The agentEndpoint and matcherEndpoint will be connected.

However, it should also be possible for an Agent to iniate a connection by itself. For instance a Device Agent wants to connect to a particular Concentrator. This is explained in Self-establishing connection....

### Self-establishing connection
---------------------------------
![](sessionmanagerConnections.png)

**Figure 4 - Automatic connection in sessionmanager**

An agent has two important id’s. The agentId and the desiredParentId. 
The agentId is his own id.
The desiredParentId is the id the Agent wants to connect to.
E.g. an agent called freezer normally could have the desiredParentId = concentrator. A concentrator normally should have a desiredParentId = auctioneer. Only the auctioneer has no desiredParentId.

In figure 4 you can see the Id’s of the agents.
DeviceAgent: 	agentId = deviceAgent, desiredParentId = concentrator.
Concentrator:	agentId = concentrator, desiredParentId = auctioneer.
Auctioneer:	agentId = auctioneer, desiredParentId = NULL.
DesiredConnection: "deviceAgent:concentrator"  or "concentrator:auctioneer"

**Automatic connection to the cluster and the parent agent.**

The sessionmanager holds a list with desiredConnections. When an agent connects to the cluster, the sessionmanager validates if the desiredConnections exists. If there is a desiredConnection for that agentId and desiredParentId, the connection will be established. If there is no desiredConnection for that agentId and desiredParentId, the agent will not be connected to the cluster till a desiredConnection is made for that agentId. 
In figure 5 you can see that when a desiredConnection exists for that agentId, the session is made and connects the agent with his desiredParentId.

### Update price and update bid

***

![](publishPrice.png)

**Figure 3 - Publish PriceUpdates and update ArrayBids**

The device agent will send PointBids to the concentrator. The Concentrator will send an ArrayBids to the Auctioneer. The device agent will send PointBids to the matcher part of the Concentrator and the agent part of the Concentrator will send a ArrayBids to the Auctioneer.

The Auctioneer will publish PriceUpdates to the agent part of the Concentrator and the matcher part of the concentrator updates PriceUpdates to the device agent.

---------------------------------

### Objective agent and Objective auctioneer

![](objective_agent.png)

**Figure 6 - Objective agent**

PowerMatcher core contains a special agent called the ObjectiveAgent. Also PowerMatcher core contains an object ObjectiveAuctioneer. The ObjectiveAgent is used in combination with the ObjectiveAuctioneer.
The ObjectiveAuctioneer has the same purpose like the normal Auctioneer to receive Arraybids from device agents. Additional the ObjectiveAuctioneer receives a bid from the ObjectiveAgent. This special ObjectiveAuctioneer aggregates the device agent bids with the objective agent bid. After aggregation the price will be send to the device agents and the objective agent.

When the ObjectiveAgent is absent, the goal of the cluster is to balance itself, it strives for an equal supply and demand within the cluster. Depending on the specific application, the goal of the cluster might be different. If the cluster has to operate as a virtual power plant, for example, it needs to follow a certain externally provided set point schedule. Such an externally imposed objective can be realized by implementing an ObjectiveAgent. The ObjectiveAgent interfaces to the business logic behind the specific application.

![](seq_diagram_objective_agent.png)

**Figure 7 - Sequence diagram for the Objective agent**

The ObjectiveAgent has an interface ObjectiveEndpoint which will add two methods notifyPriceUpdate(Price) and handleAggregatedBid(Bid). 
In handleAggregatedBid(Bid) the ObjectiveAgent receives the aggregated Bid from the device agents from the ObjectiveAuctioneer. 
After receiving the aggregated Bid from the device agents, the ObjectiveAgent will aggregate this Bid with the objective Bid and sends it back to the ObjectiveAuctioneer.
The ObjectiveAuctioneer will aggregate the ObjectiveBid with the device agent Bid.
After aggregation of the Bid from the ObjectiveAgent and the device agents, the ObjectiveAuctioneer will send a price update to the device agents (updatePrice(Price)) and will send a price update to the ObjectiveAgent (notifyPrice(Price)).