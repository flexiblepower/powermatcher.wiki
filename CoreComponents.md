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

**BidCacheSnapshot:**
contains a map of id's of {@link Bid}s and the id of the {@link Agent} it belongs to.

**BaseAgent:**
 Base implementation of an {@link Agent}. It provides basic functionality required in each {@link Agent}. Implements the {@link ObservableAgent} interface to make sure the instance van send {@link AgentEvent}s to {@link AgentObserver}s.

**BaseDeviceAgent:** defines the basic functionality of any Device Agent.

### Package:net.powermatcher.core.auctioneer

**Auctioneer:**
This class represents an Auctioneer component which will receive all
Bid of other agents as a single Bid or as an aggregate
Bid via one or more Concentrator.

It is responsible for defining and sending the MarketBasis and
calculating the equilibrium based on the Bid from the different
agents in the topology. This equilibrium is communicated to the agents down
the hierarchy in the form of price update messages.

**ObjectiveAuctioneer:**
 * <p>
 * This class represents an {@link ObjectiveAuctioneer} component which will receive all {@link Bid} of other agents as
 * a single {@link Bid} or as an aggregate {@link Bid} via one or more {@link Concentrator}. If {@link ObjectiveAgent}
 * are active, the {@link ObjectiveAuctioneer} will also receive a {@link Bid} from the {@link ObjectiveAgent} as a
 * single {@link Bid} .
 * </p>
 * 
 * <p>
 * It is responsible for defining and sending the {@link MarketBasis} and calculating the equilibrium based on the
 * {@link Bid} from the different agents in the topology and the objective agent. This equilibrium is communicated to
 * the agents down the hierarchy in the form of price update messages and to the objective agent.
 * 
 * In order of aggregation the {@link Bid} from the device agents and objective agents, the {@link ObjectiveAuctioneer}
 * will first aggregate the device agents bid and secondly aggregate the {@link Bid} from the objective agent. After the
 * aggregation the {@link ObjectiveAuctioneer} will determine the price and sends it to the {@link Concentrator} /
 * device agents and the objective agent.

### Package:net.powermatcher.core.concentrator

**Concentrator:**
This class represents a Concentrator component where several
instances can be created.

The Concentrator receives a Bid from the agents and forwards
this in an aggregate Bid up in the hierarchy to a
the Concentrator or to the Auctioneer. It will receive price
updates from the Auctioneer and forward them to its connected agents.

**PeakShavingConcentrator:**

  This class represents a {@link PeakShavingConcentrator} component where several instances can be created.

  The {@link PeakShavingConcentrator} receives {@link Bid} from the agents and forwards this in an aggregate
  {@link Bid} up in the hierarchy to a {@link PeakShavingConcentrator} or to the {@link Auctioneer}. It will re price updates from the {@link Auctioneer} and forward them to its connected agents.


## Package:net.powermatcher.core.connectivity

**BaseAgentEndpointProxy:**
base implementation for remote agents. This is the "receiving end" of a remote communication pair.

**BaseAgentEndpointProxy:**

base implementation for remote agents. This is the "sending end" of a remote communication pair.

## Package:net.powermatcher.core.monitoring

**:**

**:**

**:**

**:**

**:**

**:**

**:**

**:**

## package:net.powermatcher.core.objectiveagent

**BaseObjectiveAgent:**
se implementation of an {@link BaseObjectiveAgent}. Each objective agent will require the interface of ObjectiveEndpoint with notifyPriceUpdate(Price) and handleAggregateBid(Bid).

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