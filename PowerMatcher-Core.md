In the previous section [[Architecture|https://github.com/flexiblepower/powermatcher/wiki/Architecture-PowerMatcher]] you've learned about our different Agents. This section delves deeper in how the Agents were implemented technically.

### Package: [[net.powermatcher.core|https://github.com/flexiblepower/powermatcher/tree/master/net.powermatcher.core]]
***
# Agents
Each Agent: [[Auctioneer|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/auctioneer/Auctioneer.java]], [[Concentrator|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java]], [[Base Device Agent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BaseDeviceAgent.java]], [[Objective Agent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/objectiveagent/BaseObjectiveAgent.java]], inherits from the base class [[BaseAgent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BaseAgent.java]]. The BaseAgent contains some ID-information like agentId, clusterId etc.

![Inheritence](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/Inheritence.png)
**Figure 1 - Inheritence**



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