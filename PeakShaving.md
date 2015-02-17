The PeakShavingConcentrator extends the normal Concentrator and has some additional functionality: it can Peak Shave.

![PeakShavingBid](PeakshavingBid.png)

* The PeakShavingConcentrator aggregates Bids and forwards a single Bid.
* The PeakShavingConcentrator informs an external service of the Aggregated Bid so it can determine its required action.
* The PeakShavingConcentrator will receive price updates from the Auctioneer
* The PeakShavingConcentrator will manipulate and forward the price based on a floor and ceiling constraints received from the external service.