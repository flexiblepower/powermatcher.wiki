# Bid   
The upward message consists of a bid curve. A bid curve describes the relation between “Power” and “willingness to consume or produce power”. This willingness is expressed as a price/kW.  The downward message is the market price that balances the system.

A small thought exercise, imagine a battery or cooler:

[plaatje]

When his state of charge is almost full a battery is only willing to charge at low prices, vice versa an empty battery is willing to pay a higher price to recharge. Likewise a cooler is willing to cool at a higher price, only when it reaches critical inside temperature  and the tomatoes are about to go bad. A device agent generates new bid curves, or events, that represent his current state and willingness to pay for power and also the amount of power needed/produced.

A Bid is immutable.

#ArrayBid

 This immutable data object represents a {@link Bid} with a <code>double</code> demand array to represent the bid curve. This is used because it is easy to perform calculations with.

**PointBid** : This immutable data object represents a {@link Bid} with a {@link PricePoint} array to represent the bid curve. This is used by {@link Agent}s that have to create a {@link Bid}, because it is easier to create.

**MarketBasis** :  {@link MarketBasis} is an immutable data object specifying the settings for the market. This includes the price range, the commodity being exchanges, the currency being used and the number of price steps used in the demand arrays.

#Price: 

The returning message is the internal PowerMatcher price. This price is the set point that optimizes the entire cluster and was determined by the auctioneer (see Optimization techniques). The price message flows through every branch and to every endpoint, the device agent. The device agent maps this price to his prior published bid curve and determines its consumption or production set point, indeed that is the amount of power 

This immutable data object represents a price in the powermatcher cluster.

**PricePoint** : PricePoint represents a Price and the demand that goes with it.

**PriceStep** : This immutable data object represents a priceStep and its {@link MarketBasis}. A priceStep is the index in the demand array. This is an integer and can be any value between 0 and marketbasis.priceSteps. The value 0 corresponds to the minimal price and marketbasis.priceStep - 1 corresponds to the the maximal price.

**PriceUpdate** : This immutable data object links a {@link PriceUpdate} with a {@link Bid}, through its bidNumber. PriceUpdate are send between Agents and make sure a Price stays linked with a {@link Bid}
