### Base structure PowerMatcher

***



![](InheritancePM.png)

The base structure of powermatcher can be explained about the inheritance of the deviceAgent, the concentrator and the auctioneer.
The connections between the agents are realized through agentRoles and matcherRoles.

**DeviceAgent->concentrator**
A DeviceAgent inherits from an AgentRole and connects to the concentrator by calling connectToMatcher().
The DeviceAgent sends bid updates to the concentrator.

**Concentrator->DeviceAgent**
A Concentrator inherits from an AgentRole and connects to the DeviceAgent by calling connectToAgent().
The Concentrator sends price updates back to the DeviceAgent.

**Concentrator->auctioneer**
A Concentrator inherits from a MatcherRole and connects to the Auctioneer by calling connectToAgent().
The Concentrator receives price updates from the Auctioneer.

**Auctioneer->Concentrator**
An Auctioneer inherits from a MatcherRole and connects to the Auctioneer by calling connectToAgent().
The Auctioneer sends price updates to the Concentrator.


### Update price and update bid

***

![](bid_price_through_tree_PM.png)

The device agent will send bid updates to the concentrator. The device agent will send a bid to the matcher part of the concentrator and the agent part of the concentrator will send a bid to the auctioneer.

The auctioneer will send a price to the agent part of the concentrator and the matcher part of the concentrator sends a price to the device agent.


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
