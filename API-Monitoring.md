### Package: net.powermatcher.api.monitoring

**ObservableAgent:** defines the interface with the basic functionality needed to be able to be observed by an AgentObserver.

**AgentObserver:** defines the interface with the basic functionality needed to observe an ObservableAgent and receive AgentEvents

**Qualifier:** enum that contains the possible qualifiers of an AgentEvent.

### Package: net.powermatcher.api.monitoring.events

**AgentEvent:** This immutable abstract data object defines the basis for an event. AgentEvent is an event worthy of notifying other object of. Classes that have implemented the ObservableAgent interface and can send an AgentEvent to every AgentObserver that observes this class.

**BidEvent:** A BidEvent extends AgentEvent to include information specically about a bid.

**PriceUpdateEvent:** A PriceUpdateEvent extends AgentEvent to include information specically about a PriceUpdate.

**IncomingBidEvent:** An IncomingBidEvent is sent when a MatcherEndpoint receives a new Bid.

**OutgoingBidEvent:** An OutgoingBidEvent is sent when an Agent sends a new Bid.

**IncomingPriceUpdateEvent:** An IncomingPriceUpdateEvent is sent when an AgentEndpoint receives a new Price.

**OutgoingPriceUpdateEvent:** An OutgoingPriceUpdateEvent is sent when an Agent sends a Price.

**PeakShavingEvent:** : An PeakShavingEvent is sent when an PeakShavingConcentrator transforms an aggregated Bid by peakshaving the demandArray

**WhitelistEvent:** A WhitelistEvent is sent when an MatcherEndpoint rejects a connection, because the AgentEndpoint was not on its whitelist.

------------------------------------
The following section [[Data Object| https://github.com/flexiblepower/powermatcher/wiki/DataObjects]] explains in more detail the various Data Objects that can be passed from Agent to Agent...obviously there is the Price and the Bid...but there is different ways to break them down.
