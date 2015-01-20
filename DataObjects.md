**Bid** :  This immutable abstract data object defines the basis for a Bid in the Powermatcher cluster. The bid curve can be represented in several ways, so subclasses will have their own implementation.

**ArrayBid** : This immutable data object represents a {@link Bid} with a <code>double</code> demand array to represent the bid curve. This is used because it is easy to perform calculations with.

**PointBid** : This immutable data object represents a {@link Bid} with a {@link PricePoint} array to represent the bid curve. This is used by {@link Agent}s that have to create a {@link Bid}, because it is easier to create.

**MarketBasis** :  {@link MarketBasis} is an immutable data object specifying the settings for the market. This includes the price range, the commodity being exchanges, the currency being used and the number of price steps used in the demand arrays.

**Price** : This immutable data object represents a price in the powermatcher cluster.

**PricePoint** : PricePoint represents a Price and the demand that goes with it.

**PriceStep** : This immutable data object represents a priceStep and its {@link MarketBasis}. A priceStep is the index in the demand array. This is an integer and can be any value between 0 and marketbasis.priceSteps. The value 0 corresponds to the minimal price and marketbasis.priceStep - 1 corresponds to the the maximal price.

**PriceUpdate** : This immutable data object links a {@link PriceUpdate} with a {@link Bid}, through its bidNumber. PriceUpdate are send between Agents and make sure a Price stays linked with a {@link Bid}
