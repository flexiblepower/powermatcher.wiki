We have implemented a feature that ties a bid(Number) to a returned Price. So a device agent knows when receiving a priceUpdate to which Bid(number) it belonged.

-----------------------------------------------
# Oscillative behaviour

Without this feature the situation could happen that a device agent could act on the wrong price....and ultimately oscillative behaviour would occur. Let me explain with a small thought exercise:

* Device Agent 1: For a price <= 10 it will consume 1 kW, for a price  > 10 it will consume nothing or 0 kW

* Device Agent 2: For a price <= 30 it will consume 1 kW, for a price  > 30 it will consume nothing or 0 kW

* Device Agent 3 (PV panel): The PV panel will produce 1 kW, and offer it for every price.

This will results in a market price of 20: Device Agent 1 consumes 0 kW (20>10), Device Agent 2 consumes 1 kW (20<30) and the PV panel produces 1 kW: the market is in balance.

Now an event occurs that Device Agent 1 is willing to pay a little extra (For instance the deadline of the Electric Vehicle was reset earlier in time). Now the new situation becomes:

* Device Agent 1: For a price <= 20 it will consume 1 kW, for a price  > 10 it will consume nothing or 0 kW

* Device Agent 2: For a price <= 30 it will consume 1 kW, for a price  > 30 it will consume nothing or 0 kW

* Device Agent 3 (PV panel): The PV panel will produce 1 kW, and offer it for every price.

Remember the moment Device Agent 1 sends out the new bidcurve nr2, it knows the current market price to be 20.

If Device Agent 1 assumes that price 20 is the correct and current price it will conclude that his new bidcurve allows him to start consuming energy. Device Agent 2 en the PV panel are not aware of the change in the system and will continue at their original level. This will result in an imbalance of 1kW.

However, if Device Agent 1 would have waited for the new market price it would know that it was about to be turned off again. Namely, his own bid (bidnr 2) would have had an effect that resulted in a new market price of 25. 

The conclusion is that Device Agent 1 acted too soon, if he had known that the price known to him belonged to his old bidcurve he would not have acted and waited for the new market price that has processed his bid.

Hence as a solution we have added a mechanism so that a Device Agent can receive a price with the bidNumber that has been processed by the Auctioneer. 

# Technical Implementation

In order to send specific bidNumbers to the correct Device Agents (Device Agent 1 could be running at bidNr 20 whilst Device Agent 2 could be running at bidNr 3403) the Concentrator has to keep track of the latest bids belonging to each Device Agent.

More specifically, every time that a Concentrator aggregates a Bid and sends a new bid up the hierarchy, it stores the Bid with `saveBid()` in a register called `SentBids`:

```
    private final BaseMatcherEndpoint matcherPart = new BaseMatcherEndpoint() {
        @Override
        protected void performUpdate(AggregatedBid aggregatedBid) {
            Bid bid = transformBid(aggregatedBid);
            BidUpdate bidUpdate = publishBid(bid);
            saveBid(aggregatedBid, bidUpdate);
        };
    };
```
Where:

```
    private final Deque<SentBidInformation> sentBids = new LinkedList<SentBidInformation>();
```

And `saveBid()`, the elements in SentBids are new objects called `SentBidInformation`. This object stores an AggregatedBid and the bidNumber of the BidUpdate. 

```
    void saveBid(final AggregatedBid aggregatedBid, final BidUpdate sentBidUpdate) {
        SentBidInformation info = new SentBidInformation(aggregatedBid, sentBidUpdate);

        synchronized (sentBids) {
            sentBids.add(info);

            if (sentBids.size() > MAX_BIDS) {
                LOGGER.warn("The number of generated bids is becoming very big, possible memory leak?");
                while (sentBids.size() > MAX_BIDS) {
                    sentBids.removeFirst();
                }
            }
        }
    }
```


So when a concentrator receives a returned priceupdate it will look up the correct snapshot and message each device agent registered in that snapshot the new price with its specific bidNr.

The following diagram should make this more clear:

![](oscillatie2.png)

Device Agent 1 has send out his last bid with bidNr 8. Device Agent 2's latest bid has nr 11. However the concentrator's latest bid was nr 4. When the concentrator send out bid nr 4 the bidnumbers known to him were nr 7 and 10. The Auctioneer also keeps a records of latest received bids and sees that the new price belongs to bid nr 4 for that particular concentrator. The concentrator receives a price update for bid nr 4, it then looks up the relevant bid numbers for his children and finds that this was nr 7 and 10 (NOT 8 and 11). He forwards the new market price but attaches the specific bidnumbers for the respective device agents.

The Device Agents have now received valuable new information. It is up to the designer of the Device Agent to implement the right logic. A simple implementation would "ignore" the price that has not processed its latest bid and wait for a new priceupdate. If not it could mean that your device turns on but, is turned off again two minutes later; this is probably undesired behaviour.

--------------------------------------------------

IMPORTANT: It is still possible that a Device Agent will never receive a priceUpdate in time for his new bidUpdate. This happens when the updateInterval of the Device AGent is much faster than the **Cooldown period** of (multiple) Concentrator(s). That is why we advice the developer of a DeviceAgent to adopt a minimum bidUpdate interval which is at least >> 5*cooldown time! 
