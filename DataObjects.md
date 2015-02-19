The PowerMatcher protocol consists of few different Data Objects passed from one Agent to the other. Obviously there is the Bid and the Price, but these base objects can be defined in different ways. Remember that a Bid represents an entire bidcurve as shown in Figure 1:

![](FreezerBid.png)

**Figure 1: A Bid always describes the full demand-price relationship and is therefore a _bidcurve_ which can be non-continuous, but is always strictly descending**

------------------------------------------

# Bid   

Bid is an abstract class that defines the basic functions we want to perform on a Bid such a calculateIntersection(), getMaximumDemand(), etc.

It does not yet define the coordinates of the bid curve! For this the abstract class can be implemented in two different ways: the ArrayBid and the PointBid.

##ArrayBid
The ArrayBid extends "Bid" and is an immutable data object:

`    private final double[] demandArray;`

it uses an array to store the Y coordinates of the bid curve where the X coordinates are implicitly defined by a fixed interval (as defined by the MarketBasis). Figure 2 will help you understand:

![](ArrayBid.png)

The advantage of defining a bidcurve as a demandArray is that it is very easy to add or subtract other bidcurve that are mapped to the same X-coordinates. This is also the reason that an AggregatedBid (after leaving concentrator) is always of the type ArrayBid.

The disadvantage is that you will aways have a lot of 'datapoints' describing a bidcurve.

##PointBid
This immutable data object represents a with a array to represent the bid curve. This is used by {@link Agent}s that have to create a {@link Bid}, because it is easier to create.

![](PointBid.png)

#MarketBasis
{@link MarketBasis} is an immutable data object specifying the settings for the market. This includes the price range, the commodity being exchanges, the currency being used and the number of price steps used in the demand arrays.

#Price: 

The returning message is the internal PowerMatcher price. This price is the set point that optimizes the entire cluster and was determined by the auctioneer (see Optimization techniques). The price message flows through every branch and to every endpoint, the device agent. The device agent maps this price to his prior published bid curve and determines its consumption or production set point, indeed that is the amount of power 

This immutable data object represents a price in the powermatcher cluster.

##PricePoint
PricePoint represents a Price and the demand that goes with it.

##PriceStep
This immutable data object represents a priceStep and its {@link MarketBasis}. A priceStep is the index in the demand array. This is an integer and can be any value between 0 and marketbasis.priceSteps. The value 0 corresponds to the minimal price and marketbasis.priceStep - 1 corresponds to the the maximal price.

##PriceUpdate
This immutable data object links a {@link PriceUpdate} with a {@link Bid}, through its bidNumber. PriceUpdate are send between Agents and make sure a Price stays linked with a {@link Bid}
