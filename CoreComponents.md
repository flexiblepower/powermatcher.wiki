Core components PowerMatcher
-----------------------------------

***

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