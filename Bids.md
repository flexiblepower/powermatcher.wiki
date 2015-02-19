Earlier we described the Device Agent as follows:

The device agent sends bids and receives prices from the PowerMatcher, by acting on the market it also influences the market. The device agent sends new setpoints (based on market prices) to the device and receives information on its current state (that can result in new bids). See Figure 1 for an overview:

![](DeviceAgentControl.png)

**Figure 1: The position of Device Agent**

# Business Logic

The business logic receives flexibility information and translates that to new Bids. Take for example a Bid of a Freezer:

![](FreezerHeatUp.png)

**Figure 2: Due to increased internal Temperature (4 - 8 Celcius) is willing to pay more**