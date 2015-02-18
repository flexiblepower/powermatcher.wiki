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



