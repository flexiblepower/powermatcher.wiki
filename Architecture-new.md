### Base structure PowerMatcher

***



![](InheritancePM.png)

The base structure of powermatcher can be explained about the inheritance of the deviceAgent, the concentrator and the auctioneer.
The connections between the agents are realized through agentRoles and matcherRoles.

**Agent->concentrator**
An agent inherits from an agentRole and connects to the concentrator by calling connectToMatcher().
The agent sends bid updates to the concentrator.

**Concentrator->agent**
A concentrator inherits from an agentRole and connects to the agent by calling connectToAgent().
The concentrator sends price updates back to the agent.

**Concentrator->auctioneer**
A concentrator inherits from a matcherRole and connects to the auctioneer by calling connectToAgent().
The concentrator receives price updates from the auctioneer.

**Auctioneer->concentrator**
An auctioneer inherits from a matcherRole and connects to the auctioneer by calling connectToAgent().
The auctioneer sends price updates to the concentrator.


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
