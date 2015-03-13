The Objective Agent interfaces with the business logic of an external application on one side; and with the PowerMatcher on the other side. 

For example, if you want the PowerMatcher cluster to serve as a Virtual Power Plant (VPP) and follow a quaterly (15 min) setpoint. It could be that you want your VPP NOT to balance itself but instead have it produce or consume **a surplus** amount of energy. This means you have to push the PowerMatcher market out of balance and thus NOT forward the Equilibrium price, instead *manipulate* the price in the PowerMatcher market. This can be done using the Objective Agent.

This is just one example for using the Objective Agent.

---------------------------------------------------------------

# Objective Agent and the ObjectiveAuctioneer

![](objective_agent.png)

**Figure 1 - Objective agent**

The PowerMatcher core contains a special agent called the ObjectiveAgent. In addition the PowerMatcher core contains a class [[ObjectiveAuctioneer|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/auctioneer/ObjectiveAuctioneer.java]]. The ObjectiveAgent is used in combination with the ObjectiveAuctioneer.

The ObjectiveAuctioneer has the same purpose as the normal Auctioneer: to receive and aggregate Bids and determine the equilibrium prices. Additionaly the ObjectiveAuctioneer receives a Bid from the ObjectiveAgent, but before the ObjectiveAgent can determine its Bid it needs to receive the aggregatedBid from the ObjectiveAuctioneer unaffected. The special ObjectiveAuctioneer aggregates the Device Agent Bids with the ObjectiveAgent Bid after the ObjectiveAgent was able to determine what the objective Bid should be. After aggregation the price will be send to the Device Agents and the ObjectiveAgent.

# Technical Implementation

* The ObjectiveAgent has an interface ObjectiveEndpoint which will add two methods notifyPriceUpdate(Price) and handleAggregatedBid(Bid). 
* In [[handleAggregatedBid(Bid)|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.examples/src/net/powermatcher/examples/ObjectiveAgent.java#L57]] the ObjectiveAgent receives the aggregated Bid from the Device Agents from the ObjectiveAuctioneer. 
* After receiving the aggregated Bid from the Device Agents, the ObjectiveAgent will determine his Bid objective Bid and sends it back to the ObjectiveAuctioneer.
* The ObjectiveAuctioneer will aggregate the ObjectiveBid with the other Bids.
* After aggregation of the Bid from the ObjectiveAgent and the Device Agents, the ObjectiveAuctioneer will again determine the equilibrium price and send a price update to the Device Agents (updatePrice(Price)) and will send a price update to the ObjectiveAgent (notifyPrice(Price)).

![](seq_diagram_objective_agent.png)

**Figure 2 - Sequence diagram for the Objective agent**
