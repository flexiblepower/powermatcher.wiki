API and core components PowerMatcher
-----------------------------------

***



![](APIandCOREPM.png)


### Package: net.powermacther.api

**Agent:**
An Agent defines the interface for classes which implement an Agent. 
It defines which identifications are required for an Agent to provide to a cluster.

**AgentEndpoint:**
An AgentEndpoint defines the interface for classes that can receive a
PriceUpdate and send a Bid, based on that Price. An
AgentEndpoint can be linked with zero of one MatcherEndpoint
instances. These are linked by a Session.

**MatcherEndpoint:**
A MatcherEndpoint defines the interface for classes that can receive a
Bid and send a PriceUpdate, based on that Bid. A
MatcherEndpoint can be linked with zero of more AgentEndpoint
instances. These are linked by a Session.

**ObjectiveEndpoint**
An ObjectiveEndpoint defines the interface for classes like objective agents. 
HandleAggregateBid(Bid) will process the logical code typically for a objective agent.

**Session:**
The Session interface defines the basic functionality needed to link an AgentEndpoint with a MatcherEndpoint object.

**TimeService:**
The TimeService defines the interface used to obtain the current time. The
current time could be the actual time, or it could be the simulated time that
is advancing at different a rate or stepwise.

**WhiteList:**
A WhiteList defines the interface for classes that can get/create/add/remove a whitelist.
A WhiteList holds for concentrators valid agentId's in the cluster.

### Package: net.powermacther.api.data

**Bid:**
Bid is an immutable type specifying a bid curve in either price points
or by an demand array representation.

**MarketBasis:**
MarketBasis is an immutable type specifying the market basis for bids and
prices.

It defines a market basis by commodity, currency, minimum price, maximum
price, number of steps and significance. The agent receives market basis
updates from its parent matcher.

**Price:**
Price is an immutable type specifying a PowerMatcher market price.

**PricePoint:**
A data class that defines a price point in a bid curve. A price point specifies the demand at a specific price.


### Package: net.powermacther.api.monitoring

**IncomingBidUpdateEvent:**
An IncomingBidUpdateEvent is sent when an AgentRole receives
a new Bid.

**IncomingPriceUpdateEvent:**
An IncomingPriceUpdateEvent is sent when an AgentRole receives a new Price.

**Observable:**
A Observable defines the interface for classes that can add or remove
Observer.

**Observer:**
A Observer defines the interface for classes that wants to update an event for all subclasses.

**OutgoingBidUpdateEvent:**
An OutgoingBidUpdateEvent is sent when an AgentRole sends a
new Bid.

**OutgoingPriceUpdateEvent:**
An OutgoingPriceUpdateEvent is sent when an AgentRole sends a
Price.

**UpdateEvent: **
The base class for update events.
AgentRole subclasses implement the Observable interface and
can send an UpdateEvent to every Observer that observes this class.


CORE powermatcher
-----------------

### Package:net.powermatcher.core

**BidCache:**
The BidCache maintains an aggregated bid, where bids can be added and
removed explicitly, or removed implicitly after a Bid has expired.
The Bid cache is fully thread-safe and the calculation of the
aggregated bid is optimized.

**BidCacheElement:**
A BidCacheElement instance consists of a Bid object
associated with a time stamp to record the age of the Bid object.

### Package:net.powermatcher.core.auctioneer

**Auctioneer:**
This class represents an Auctioneer component which will receive all
Bid of other agents as a single Bid or as an aggregate
Bid via one or more Concentrator.

It is responsible for defining and sending the MarketBasis and
calculating the equilibrium based on the {@link Bid} from the different
agents in the topology. This equilibrium is communicated to the agents down
the hierarchy in the form of price update messages.

The Price that is communicated contains a Price and a
MarketBasis which enables the conversion to a normalized
Price or to any other MarketBasis for other financial
calculation purposes.

**Concentrator:**
This class represents a {@link Concentrator} component where several
instances can be created.

The Concentrator receives a Bid from the agents and forwards
this in an aggregate Bid up in the hierarchy to a
the Concentrator or to the Auctioneer. It will receive price
updates from the Auctioneer and forward them to its connected agents.

**BaseObservable:**
Base class for Observable services.
Handles storage of Observer services with addObserver and 
removeObserver routines.


**BaseObserver:**
Base class used to create an Observer.
The Observer searches for Observable services and adds itself.

### Package:net.powermatcher.core.sessions

**SessionImpl:**
This class represents an implementation of the Session object.

It is responsible to hold serveral properties like sessionId, agentId,
matcherId. 
There are two important methods. UpdateBid() and updatePrice().
UpdateBid() is called by Concentrator and agents. 
UpdatePrice() is called by the Auctioneer and Concentrator.

**SessionManager:**
This class represents a SessionManager component which will store the
active sessions between an AgentRole and a MatcherRole object.

It is responsible for connecting and disconnecting an Auctioneer,
Concentrator and agents. In activeSessions the
Session will be stored. The SessionManager will connect a
MatcherRole to an agent and an AgentRole with a
MatcherRole.

**LoggingScheduler:**
This class represents a LoggingScheduler component which will log at a certain scheduled job.

**SystemTimeService:**
This class represents a SystemTimeService component which will indicate the system time of an agent.

