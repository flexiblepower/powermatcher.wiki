In the previous section [[PowerMatcher Core|https://github.com/flexiblepower/powermatcher/wiki/PowerMatcher-Core]] we laid down the foundation of the Core components: the Agents. The following section elaborates on the Interfaces that were defined for communication...some you might already now from the previous section...some might be new.

### Package: [[net.powermatcher.api|https://github.com/flexiblepower/powermatcher/tree/master/net.powermatcher.api]]
-----------------------------------

***


**Agent:** defines the interface with the basic functionality needed to act as an agent in a Powermatcher cluster.

**AgentEndpoint:** defines the interface for classes that can receive a PriceUpdate.. An AgentEndpoint can be linked with zero or one MatcherEndpoint instances. These are linked by a Session

**MatcherEndpoint:** defines the interface for classes that can receive a Bid. A MatcherEndpoint can be linked with zero or more AgentEndpoint instances. These are linked by a Session.

**ObjectiveEndpoint** defines the interface for Objective Agents. Objective Agents are objects that can manipulate the Price in a Powermatcher cluster by sending a modified Bid

**Session:** defines the interface for a link between an AgentEndpoint with a MatcherEndpoint in a Powermatcher cluster.

**TimeService:** defines the interface with the basic functionality needed to obtain the current time. The current time could be the actual time, or it could be the simulated time that is advancing at different a rate or stepwise.

**WhitelistableMatcherEndpoint:**
defines the interface with the basic functionality needed for a whitelist in a Concentrator. The Whitelist will be used to decide if a new AgentEndpoint is allowed to setup a Session with the MatcherEndpoint instance.

### Package: net.powermacther.api.connectivity

**AgentEndpointProxy:** defines the interface and contains all basic methods needed to enable remote communication between an AgentEndpoint and a remote MatcherEndpoint through a MatcherEndpointProxy. The means of communication is up to the implementing class.

**MatcherEndpointProxy:** defines the interface and contains all basic methods needed to enable remote communication between a MatcherEndpointProxy and a remote AgentEndpoint through an AgentEndpointProxy. The means of communication is up to the implementing class.

---------------------------------------------------

The following section [[Data Object| https://github.com/flexiblepower/powermatcher/wiki/DataObjects]] explains in more detail the various Data Objects that can be passed from Agent to Agent...obviously there is the Price and the Bid...but there is different ways to break them down.