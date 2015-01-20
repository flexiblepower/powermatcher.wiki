CORE powermatcher
-----------------

### Package:net.powermatcher.core

**BidCache:**
The BidCache maintains an aggregated bid, where bids can be added and removed explicitly, or removed implicitly after a Bid has expired. The Bid cache is fully thread-safe and the calculation of the aggregated bid is optimized.

**BidCacheElement:**
A BidCacheElement instance consists of a Bid object associated with a time stamp to record the age of the Bid object.

**BidCacheSnapshot:**
contains a map of id's of Bids and the id of the Agent it belongs to.

**BaseAgent:**
 Base implementation of an Agent. It provides basic functionality required in each Agent. Implements the ObservableAgent interface to make sure the instance van send AgentEvents to AgentObservers.

**BaseDeviceAgent:** defines the basic functionality of any Device Agent.

### Package:net.powermatcher.core.auctioneer

**Auctioneer:**
This class represents an Auctioneer component which will receive all Bid of other agents as a single Bid or as an aggregate Bid via one or more Concentrator.

It is responsible for defining and sending the MarketBasis and calculating the equilibrium based on the Bid from the different agents in the topology. This equilibrium is communicated to the agents down the hierarchy in the form of price update messages.

**ObjectiveAuctioneer:**
 This class represents an ObjectiveAuctioneer component which will receive all Bid of other agents as a single Bid or as an aggregate Bid via one or more Concentrator. If ObjectiveAgent are active, the ObjectiveAuctioneer will also receive a Bid from the ObjectiveAgent as a single Bid .

 It is responsible for defining and sending the MarketBasis and calculating the equilibrium based on the Bid from the different agents in the topology and the objective agent. This equilibrium is communicated to the agents down the hierarchy in the form of price update messages and to the objective agent.
 
 In order of aggregation the Bid from the device agents and objective agents, the ObjectiveAuctioneer will first aggregate the device agents bid and secondly aggregate the Bid from the objective agent. After the aggregation the ObjectiveAuctioneer will determine the price and sends it to the Concentrator device agents and the objective agent.

### Package:net.powermatcher.core.concentrator

**Concentrator:**
This class represents a Concentrator component where several instances can be created.

The Concentrator receives a Bid from the agents and forwards this in an aggregate Bid up in the hierarchy to a the Concentrator or to the Auctioneer. It will receive price updates from the Auctioneer and forward them to its connected agents.

**PeakShavingConcentrator:**
This class represents a PeakShavingConcentrator component where several instances can be created.

 The PeakShavingConcentrator receives Bid from the agents and forwards this in an aggregate Bid up in the hierarchy to a PeakShavingConcentrator or to the Auctioneer. It will re price updates from the Auctioneer and forward them to its connected agents.

## Package:net.powermatcher.core.connectivity

**BaseAgentEndpointProxy:**
base implementation for remote agents. This is the "receiving end" of a remote communication pair.

**BaseAgentEndpointProxy:**
base implementation for remote agents. This is the "sending end" of a remote communication pair.

## Package:net.powermatcher.core.monitoring

**LogRecord:**
an abstract class that contains the basic information needed to log an AgentEvent.

**AgentEventLogger:**
he basic class to store incoming AgentEvents. Subclasses of this abstract class implements their specific logging method in the dumpLogs() method.

**AgentEventType:**
 enum containing all existing AgentEvent implementations. This enum is used by
 AgentEventLogger to be able to select an AgentEventType in the Apache Felix config admin.

**BaseObserver:**
Base class used to create an AgentObserver. The AgentObserver searches for ObservableAgent services and adds itself.
 
ObservableAgent services are able to call the update method of AgentObserver with AgentEvent events.

**BidLogRecord:**
an implementation of LogRecord that stores a BidEvent.

**CSVLogger:**
an implementation of AgentEventLogger where the AgentEvents are logged to a comma separated file.

**PeakShavingLogRecord:**
an implementation of LogRecord that stores a PeakShavingEvent.

**PriceUpdateLogRecord:**
an implementation of LogRecord that stores a PriceUpdateEvent.

**WhitelistLogRecord:**
an implementation of LogRecord that stores a WhitelistLogRecord.

## package:net.powermatcher.core.objectiveagent

**BaseObjectiveAgent:**
base implementation of an BaseObjectiveAgent. Each objective agent will require the interface of ObjectiveEndpoint with notifyPriceUpdate(Price) and handleAggregateBid(Bid).

### Package:net.powermatcher.core.sessions

**SessionImpl:**
This class represents an implementation of the Session object.

It is responsible to hold serveral properties like sessionId, agentId, matcherId. There are two important methods. UpdateBid() and updatePrice(). UpdateBid() is called by Concentrator and agents. UpdatePrice() is called by the Auctioneer and Concentrator.

**SessionManager:**
This class represents a SessionManager component which will store the active sessions between an AgentEndpoint and a MatcherEndpoint object.

It is responsible for connecting and disconnecting an Auctioneer, Concentrator and agents. In activeSessions the Session will be stored. The SessionManager will connect a MatcherEndpoint to an agent and an AgentEndpoint with a MatcherEndpoint.

## Package:net.powermatcher.core.time

**LoggingScheduler:**
an implementation of ScheduledExecutorService. It is used by all Powermatcher instances that have to perform periodic tasks.

**SystemTimeService:**
an implementation of the TimeService interface. The "current time" in this class is the current time, returned by the System class.