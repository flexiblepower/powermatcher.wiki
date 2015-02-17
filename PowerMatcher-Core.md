In the previous section [[Architecture|https://github.com/flexiblepower/powermatcher/wiki/Architecture-PowerMatcher]] you've learned about our different Agents. This section delves deeper in how the Agents were implemented technically.

### Package: [[net.powermatcher.core|https://github.com/flexiblepower/powermatcher/tree/master/net.powermatcher.core]]
***
# Agents
Each Agent: [[Auctioneer|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/auctioneer/Auctioneer.java]], [[Concentrator|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/concentrator/Concentrator.java]], [[Base Device Agent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BaseDeviceAgent.java]], [[Objective Agent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/objectiveagent/BaseObjectiveAgent.java]], inherits from the base class [[BaseAgent|https://github.com/flexiblepower/powermatcher/blob/master/net.powermatcher.core/src/net/powermatcher/core/BaseAgent.java]]. The BaseAgent contains some ID-information like agentId, clusterId etc.

![Inheritence](https://raw.githubusercontent.com/wiki/flexiblepower/powermatcher/Inheritence.png)
**Figure 1 - Inheritence**

----------------------------------
To get an overview of all the core components just explained and more...check out the next section: [[Core Components|https://github.com/flexiblepower/powermatcher/wiki/CoreComponents]]

Or skip and continue reading about the [[PowerMatcher API|https://github.com/flexiblepower/powermatcher/wiki/PowerMatcher-API]]