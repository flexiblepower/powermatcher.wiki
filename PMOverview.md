### Base structure PowerMatcher

In the previous section [[Architecture|https://github.com/flexiblepower/powermatcher/wiki/Architecture-PowerMatcher]] you've learned about our different Agents. This section delves deeper in how the Agents were implemented technically.

***

![](endpoints.png)
**Figure 1 - Inheritance agents**

Each Agent: [[Auctioneer|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/auctioneer/Auctioneer.java]], [[Concentrator|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java]], [[Device Agent|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/BaseDeviceAgent.java]], [[Objective Agent|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/objectiveagent/BaseObjectiveAgent.java]], inherits from the base class [[BaseAgent|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.core/src/net/powermatcher/core/BaseAgent.java]].

The connections between the agents are realized through AgentEndpoints and MatcherEndpoints (Interfaces).

* An [[AgentEndPoint|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.api/src/net/powermatcher/api/AgentEndpoint.java]] can **receive Prices**.
* A  [[MatcherEndPoint|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.api/src/net/powermatcher/api/MatcherEndpoint.java]] can **receive Bids** 

Both EndPoints extend the [[Agent|https://github.com/flexiblepower/powermatcher/blob/development/net.powermatcher.api/src/net/powermatcher/api/Agent.java]] Interface which allows for getting some basic Agent information.

An Auctioneer will always implement a MatcherEndpoint, the Concentrator will implement an AgentEndpoint and a MatcherEndpoint. A DeviceAgent will implement an AgentEndpoint. As you may have noticed, the Concentrator has two Endpoints. This is made for the connection towards the Auctioneer and towards a DeviceAgent. 

**DeviceAgent->Concentrator**
A DeviceAgent is an AgentEndpoint and connects to the Concentrator by calling connectToMatcher().
The DeviceAgent will publish bid updates to the Concentrator. 

**Concentrator->DeviceAgent**
A Concentrator is an AgentEndpoint and connects to the DeviceAgent by calling connectToAgent().
The Concentrator will publish price updates back to the DeviceAgent.

**Concentrator->Auctioneer**
A Concentrator is also a MatcherEndpoint and connects to the Auctioneer by calling connectToAgent().
The Concentrator will publish bid updates to the Auctioneer.

**Auctioneer->Concentrator**
An Auctioneer is a MatcherEndpoint and connects to the Auctioneer by calling connectToAgent().
The Auctioneer will publish price updates to the Concentrator.


---------------------------------
![](agentendpoints.png)

**Figure 2 - Connection of agents**

Figure 2 represents the connections between the agents. 
A DeviceAgent has one interface, the AgentEndpoint. Also the Auctioneer has one interface, the MatcherEndpoint. 
Only a Concentrator has both interfaces: the MatcherEndpoint and the AgentEndpoint.

### Update price and update bid

***

![](publishPrice.png)

**Figure 3 - Publish PriceUpdates and update ArrayBids**

The device agent will send PointBids to the concentrator. The Concentrator will send an ArrayBids to the Auctioneer. The device agent will send PointBids to the matcher part of the Concentrator and the agent part of the Concentrator will send a ArrayBids to the Auctioneer.

The Auctioneer will publish PriceUpdates to the agent part of the Concentrator and the matcher part of the concentrator updates PriceUpdates to the device agent.


### Sessions

***

![](sessionManager.png)

**Figure 4 - Connection with Sessions**

Figure 4 illustrates the connections between device agents/concentrator and auctioneer.
These connections are established through an AgentEndpoint and a MatcherEndpoint.

The device agent will connect to the concentrator.
The Session: a matcherEndpoint and an agentEndpoint. 

The sessionManager receives from OSGI a matcherEndpoint and agentId and connects the matcherEndpoint and agentId through a Session.

Example: An Auctioneer with id “auctioneer” and a Concentrator with id “concentrator”. 
The sessionmanager will receive an update.
Powermatcher will create a new session with id = "agentId:matcherId". 
The agentEndpoint and matcherEndpoint will be connected.

### Self-acting connection
---------------------------------
![](sessionmanagerConnections.png)

**Figure 5 - Automatic connection in sessionmanager**

An agent has two important id’s. The agentId and the desiredParentId. 
The desiredParentId of an agent is an id where the agent wants to connect to.
E.g. an agent called freezer normally should have the desiredParentId = concentrator. A concentrator normally should have a desiredParentId = auctioneer. Only the auctioneer has no desiredParentId.

In figure 5 you can see the Id’s of the agents.
DeviceAgent: 	agentId = deviceAgent, desiredParentId = concentrator.
Concentrator:	agentId = concentrator, desiredParentId = auctioneer.
Auctioneer:	agentId = auctioneer, desiredParentId = NULL.
DesiredConnection: "deviceAgent:concentrator"  or "concentrator:auctioneer"

**Automatic connect to the cluster and the parent agent.**
The sessionmanager holds a list with desiredConnections. When an agent connects to the cluster, the sessionmanager validates if the desiredConnections exists. If there is a desiredConnection for that agentId and desiredParentId, the connection will be established. If there is no desiredConnection for that agentId and desiredParentId, the agent will not be connected to the cluster till a desiredConnection is made for that agentId. 
In figure 5 you can see that when a desiredConnection exists for that agentId, the session is made and connects the agent with his desiredParentId.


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
