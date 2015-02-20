This section gives an overview and to the point explanation of all the API components. Some of them were discussed in the previous section: PowerMatcher API because of their importance to the basic understanding of the PowerMatcher concept. In this section you will find some additional classes that make up the API and are as valuable for a proper working.

------------------------------

### Package: [[net.powermatcher.api|https://github.com/flexiblepower/powermatcher/tree/master/net.powermatcher.api]]

**Agent:** Defines the interface with the basic functionality needed to act as an agent in a Powermatcher cluster.

**AgentEndpoint:** Defines the interface for classes that can receive a PriceUpdate. An AgentEndpoint can be linked with zero or one MatcherEndpoint instances. These are linked through a Session.

**MatcherEndpoint:** Defines the interface for classes that can receive a Bid. A MatcherEndpoint can be linked with zero or more AgentEndpoint instances. These are linked through a Session.

**ObjectiveEndpoint** Defines the interface for Objective Agents. Objective Agents are objects that can manipulate the Market in a Powermatcher cluster by sending a modified Bid.

**Session:** Defines the interface for a link between an AgentEndpoint with a MatcherEndpoint in a Powermatcher cluster.

**TimeService:** Defines the interface with the basic functionality needed to obtain the current time. The current time could be the actual time, or it could be the simulated time that is advancing at different a rate or stepwise.

**WhitelistableMatcherEndpoint:**
Defines the interface with the basic functionality needed for a whitelist in a Concentrator. The Whitelist will be used to decide if a new AgentEndpoint is allowed to setup a Session with the MatcherEndpoint instance.

--------------------------

### [[Package: net.powermacther.api.connectivity|https://github.com/flexiblepower/powermatcher/tree/master/net.powermatcher.api/src/net/powermatcher/api/connectivity]]

**AgentEndpointProxy:** Defines the interface and contains all basic methods needed to enable remote communication between an AgentEndpoint and a remote MatcherEndpoint through a MatcherEndpointProxy. The means of communication is up to the implementing class.

**MatcherEndpointProxy:** Defines the interface and contains all basic methods needed to enable remote communication between a MatcherEndpointProxy and a remote AgentEndpoint through an AgentEndpointProxy. The means of communication is up to the implementing class.

--------------------------------

### [[Package: net.powermatcher.api.data|https://github.com/flexiblepower/powermatcher/tree/master/net.powermatcher.api/src/net/powermatcher/api/data]]

**MarketBasis:** Defines the Market: maximum, minimum Price etc.

**Bid:** Abstract of a BidObject

**ArrayBid:** Extends Bid and uses an demandArray to store a bidcurve.

**PointBid:** Extends Bid and uses pricePoints to store a bidcurve.

**Price:** The Price determined by the Auctioneer.

**PricePoint:** A X-Y coordinate that represents a cornerpoint on a bidcurve.

**PriceStep:** The index of a demandArray.

**PriceUpdate:** The Object that ties a Price to a bidNumber.

-------------------

### [[Package: net.powermatcher.api.monitoring|https://github.com/flexiblepower/powermatcher/tree/master/net.powermatcher.api/src/net/powermatcher/api/monitoring]]

**ObservableAgent:** defines the interface with the basic functionality needed to be able to be observed by an AgentObserver.

**AgentObserver:** defines the interface with the basic functionality needed to observe an ObservableAgent and receive AgentEvents

**Qualifier:** enum that contains the possible qualifiers of an AgentEvent.

---------------------------

#### [[Package: net.powermatcher.api.monitoring.events|https://github.com/flexiblepower/powermatcher/tree/master/net.powermatcher.api/src/net/powermatcher/api/monitoring/events]]

**AgentEvent:** This immutable abstract data object defines the basis for an event. AgentEvent is an event worthy of notifying another object of. Classes that have implemented the ObservableAgent interface can send an AgentEvent to every AgentObserver that observes this class.

**BidEvent:** A BidEvent extends AgentEvent to include information specically about a Bid.

**PriceUpdateEvent:** A PriceUpdateEvent extends AgentEvent to include information specifically about a PriceUpdate.

**IncomingBidEvent:** An IncomingBidEvent is sent when a MatcherEndpoint receives a new Bid.

**OutgoingBidEvent:** An OutgoingBidEvent is sent when an Agent sends a new Bid.

**IncomingPriceUpdateEvent:** An IncomingPriceUpdateEvent is sent when an AgentEndpoint receives a new PriceUpdate.

**OutgoingPriceUpdateEvent:** An OutgoingPriceUpdateEvent is sent when an Agent sends a PriceUpdate.

**PeakShavingEvent:** : An PeakShavingEvent is sent when an PeakShavingConcentrator transforms an aggregated Bid by peakshaving the demandArray

**WhitelistEvent:** A WhitelistEvent is sent when an MatcherEndpoint rejects a connection, because the AgentEndpoint was not on its whitelist.
