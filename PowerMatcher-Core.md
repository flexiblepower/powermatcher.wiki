In the previous section [[Architecture|https://github.com/flexiblepower/powermatcher/wiki/Architecture-PowerMatcher]] you've learned about our different Agents. This chapter delves deeper in how the Agents were implemented technically.

### Package: [[net.powermatcher.core|https://github.com/flexiblepower/powermatcher/tree/master/net.powermatcher.core]]
***
# Agents
Each Agent: [[Auctioneer|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/auctioneer/Auctioneer.java]], [[Concentrator|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java]], [[Base Device Agent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BaseDeviceAgent.java]], [[Objective Agent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/objectiveagent/BaseObjectiveAgent.java]], inherits from the base class [[BaseAgent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BaseAgent.java]]. 

![Inheritence](Inheritence3.png)

**Figure 1 - Inheritence**

* The BaseAgent abstract class contains some ID-information like agentId, clusterId etc.
* The BaseAgentEndpoint extends the BaseAgent and contains some generic handling for sending BidUpdates and receiving PriceUpdates.
* The BaseMatcherEndpoint extends the BaseAgent and contains some generic handling for receiving BidUpdates and sending PriceUpdates.
* The Example Device agents is an example implemtation of an Agent that can send BidUpdates and receive PriceUpdates.
* The Concentrator can **aggregate Bids** and forward a single Bid upwards as well as receive prices and send downwards.
* The PeakShavingConcentrator extends the Concentrator but can also **impose limits** on the maximum amount of Power.
* The Auctioneer defines the market, can **aggregate Bids** and determine the **Equilibrium Price**.
* The ObjectiveAuctioneer extends the Auctioneer and can also receive **Objectives** from the ObjectiveAgent.
* The ObjectiveAgent can send **Objectives**.

----------------------------------

The section [[Device Agent Bids|Bids]] explains the basic functionality of a Device Agent.

The section [[Aggregation|Aggregation]] explains about Bid Aggregation!!

The section [[Peak Shaving|PeakShaving]] explains how the PowerMatcher can tackle grid congestion!

The section [[Equilibrium Price|Equilibrium]] explains how the Auctioneer balances the market! 

The section [[Cluster Objectives|Objective]] explains how the PowerMatcher can receive Objectives!

