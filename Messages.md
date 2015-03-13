##PriceUpdate

PriceUpdate is an immutable data object that stores a Price coupled with its bidNumber.

```
    private final Price price;
    private final int bidNumber;
```

PriceUpdates are the Objects or messages send between Agents and make sure a Price stays linked with a bidNumber. A Price and bidNumber are coupled to solve oscillation behaviour of a cluster, read more in [[Oscillation|Oscillation]] to uderstand the workings.

##BidUpdate