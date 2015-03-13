# Sessions

Agents don't connect directly, **they connect through** [["Sessions"|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.api/src/net/powermatcher/api/Session.java]]. Sessions are really handy because this concept helps us a lot later on  when we explain setting up a distributed system with remote agents on physically seperated computers.
***

![](sessionManager.png)

**Figure 1 - Connection with Sessions**

The [[sessionManager|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.runtime/src/net/powermatcher/runtime/sessions/SessionManager.java]] receives the necessary information from OSGI; it will create a new [[Session Object|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.runtime/src/net/powermatcher/runtime/sessions/SessionImpl.java]] where it connects two Agents by calling `connectToAgent()` and `connectToMatcher()` and it tells both Agents to communicate over that Session.

Example: 
* An Auctioneer with ID “Auctioneer” and a Concentrator with ID “Concentrator_A”. 
* The [[sessionManager|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionManager.java]] will receive an update.
* The [[sessionManager|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionManager.java]]  will [[create a new Session|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionManager.java#L140]] with ID = "Concentrator_A:Auctioneer" and set the session's variables this.AgentEndpoint and this.MatcherEndpoint. 
* The agentEndpoint and matcherEndpoint will be connected through a new [[Session|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionImpl.java]] by [[setting connectToMatcher(Session) and connectToAgent(Session)|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/sessions/SessionManager.java#L141]].

However, it should also be possible for an Agent to iniate a connection by itself. For instance a Device Agent wants to connect to a particular Concentrator. This is explained in the following section....

## Self-establishing connection
---------------------------------
![](sessionmanagerConnections.png)

**Figure 2 - Automatic connection in sessionManager**

Instead of manually wiring each of the Agents it is desirable that an Agent can connect to the PowerMatcher cluster if it knows where to connect. The Agent informs the sessionManager (this could be from a remote location) that he wants to connect to a specific agent; how to do this? Easy Peasy...

* An agent has two important ID’s: The **agentId** and the **desiredParentId**. 
* The agentId is his own ID.
* The desiredParentId is the ID the Agent wants to connect with.

In Figure 2 you can see the ID’s of the agents.

* DeviceAgent: 	agentId = DeviceAgent, desiredParentId = Concentrator.
* Concentrator:	agentId = Concentrator, desiredParentId = Auctioneer.
* Auctioneer:	agentId = Auctioneer, desiredParentId = NULL.

Resulting Sessions: "DeviceAgent:Concentrator"  or "Concentrator:Auctioneer"

The sessionManager holds a list with desiredConnections. When an agent connects to the cluster, the sessionManager validates if the desiredConnection exists **AND** if the agentId is **unique** **AND**  if it is **whitelisted**. If there is a desiredConnection  for that agentId and desiredParentId and the agentId is unique and whitelisted, the connection will be established. 

---------------------------------
Agent Uniqueness feature checks that there are no name collisions in the cluster; this could otherwise lead to strange behaviour of a single agent connecting to multiple parents. For more information please read the [[Agent Uniquness| https://github.com/flexiblepower/powermatcher/wiki/UniqueAgent]] section.

The Whitelist feature validates which Agents are allowed to connect to the cluster. For more information please read the [[Whitelist|https://github.com/flexiblepower/powermatcher/wiki/whitelist]] section.

------------------------------

Learn how events are generated and bring the PowerMatcher market to life in [[Events|Events]]