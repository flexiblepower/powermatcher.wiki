### Base structure PowerMatcher

***

![](endpoints.png)
**Figure 1 - Inheritance agents**

The base structure of powermatcher can be explained about the inheritance of the DeviceAgent, the Concentrator and the Auctioneer.
The connections between the agents are realized through AgentEndpoints and MatcherEndpoints.
An Auctioneer will always be an MatcherEndpoint, the Concentrator will be an AgentEndpoint and a MatcherEndpoint and a DeviceAgent will be an AgentEndpoint. As you may have noticed, the Concentrator has two Endpoints. This is made for the connection towards the Auctioneer and towards a DeviceAgent. 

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

The device agent will send PointBids to the concentrator. The Concentrator will send an ArrayBids to the Auctioneer. The device agent will send PointBids to the matcher part of the Concentrator and the agent part of the Concentrator will send a ArrayBids to the Auctioneer.

The Auctioneer will publish PriceUpdates to the agent part of the Concentrator and the matcher part of the concentrator updates PriceUpdates to the device agent.


### Sessions

***

![](sessionManager.png)


The image illustrates the connections between device agents with a concentrator and a concentrator with an auctioneer.
These connections are established through an AgentRole object and a matcherRole object.

The DeviceAgent will connect to a matcher by the interface of the AgentRole to the concentrator.
The Session: a matcherRole and an agentRole. 

The sessionManager receives from OSGI a matcherRole and an agentId and connects the matcherRole  and agentId  by a session object.

Example: An auctioneer with id “auctioneer” and a concentrator with id “concentrator”. The sessionmanager will receive an update.
OSGI offers a new sessionId. With the reveived id’s from auctioneer and concentrator, the agent and matcher will be connected.

---------------------------------

### Objective agent and Objective auctioneer

![](objective_agent.png)

PowerMatcher core contains a special agent called the ObjectiveAgent. Also PowerMatcher core contains an ObjectiveAuctioneer. The ObjectiveAgent is used in combination with the ObjectiveAuctioneer.
The ObjectiveAuctioneer has functionality like the normal Auctioneer to receive bids from device agents. As an additional the objective auctioneer receives a bid from the objective agent. This special objective auctioneer aggregates the device agent bids with the objective agent bid. After aggregation the price will be send to the device agents and the objective agent.

When the objective agent is absent, the goal of the cluster is to balance itself, it strives for an equal supply and demand within the cluster. Depending on the specific application, the goal of the cluster might be different. If the cluster has to operate as a virtual power plant, for example, it needs to follow a certain externally provided set point schedule. Such an externally imposed objective can be realized by implementing an objective agent. The objective agent interfaces to the business logic behind the specific application.

![](seq_diagram_objective_agent.png)

The ObjectiveAgent has an interface ObjectiveEndpoint which will add two methods notifyPriceUpdate(Price) and handleAggregatedBid(Bid). 
In handleAggregatedBid(Bid) the ObjectiveAgent receives the aggregated Bid from the device agents from the ObjectiveAuctioneer. 
After receiving the aggregated Bid from the device agents, the ObjectiveAgent will aggregate this Bid with the objective Bid and sends it back to the ObjectiveAuctioneer.
The ObjectiveAuctioneer will aggregate the ObjectiveBid with the device agent Bid.
After aggregation of the Bid from the ObjectiveAgent and the device agents, the ObjectiveAuctioneer will send a price update to the device agents (updatePrice(Price)) and will send a price update to the ObjectiveAgent (notifyPrice(Price)).
