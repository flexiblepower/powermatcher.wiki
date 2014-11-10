### API and core components PowerMatcher

***



![](APIandCOREPM.png)


***Package: net.powermacther.api***
-----------------------------------

***AgentRole:*** 
A AgentRole defines the interface for classes that can receive a
Price and send a Bid, based on that Price. An
AgentRole can be linked with zero of one MatcherRole
instances. These are linked by a Session.

***MatcherRole:***
A MatcherRole defines the inteface for classes that can receive a
Bid and send a Price, based on that Bid. A
MatcherRole can be linked with zero of more AgentRole
instances. These are linked by a Session.

***Session:***
The Session interface defines the basic functionality needed to link an AgentRole with a MatcherRole object.

***TimeService:***
The TimeService defines the interface used to obtain the current time. The
current time could be the actual time, or it could be the simulated time that
is advancing at different a rate or stepwise.


***Package: net.powermacther.api.data***
----------------------------------------

***Bid:***
Bid is an immutable type specifying a bid curve in either price points
or by an demand array representation.

***MarketBasis:***
MarketBasis is an immutable type specifying the market basis for bids and
prices.

It defines a market basis by commodity, currency, minimum price, maximum
price, number of steps and significance. The agent receives market basis
updates from its parent matcher.

***Price:***
Price is an immutable type specifying a PowerMatcher market price.

***PricePoint:***
A data class that defines a price point in a bid curve. A price point specifies the demand at a specific price.



***Package: net.powermacther.api.monitoring***
----------------------------------------------

***IncomingBidUpdateEvent:***
An IncomingBidUpdateEvent is sent when an AgentRole receives
a new Bid.

***IncomingPriceUpdateEvent:***
An IncomingPriceUpdateEvent is sent when an AgentRole receives a new Price.

***Observable:***
A Observable defines the interface for classes that can add or remove
Observer.

***Observer:***
A Observer defines the interface for classes that wants to update an event for all subclasses.

***OutgoingBidUpdateEvent:***
An OutgoingBidUpdateEvent is sent when an AgentRole sends a
new Bid.

***OutgoingPriceUpdateEvent:***
An OutgoingPriceUpdateEvent is sent when an AgentRole sends a
Price.

***UpdateEvent: ***
The base class for update events.
AgentRole subclasses implement the Observable interface and
can send an UpdateEvent to every Observer that observes this class.
