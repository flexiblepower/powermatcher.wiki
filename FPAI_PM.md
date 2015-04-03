In [[Device Agent Bids|Bids]] we have explained how an Agent represents a smart device in the PowerMatcher ecosystem:

![](DeviceAgentControl1.png)

But as you can see there needs to be a bi-directional connection between the Device Agent and the smart device for this to work. In this bi-directional communication 'flexibility information' and 'flexibility control signals' are exchanged.

The FPAI solution lays a cut in this bi-directional communication and implements the "Energy Flexibility Interface", "EFI"in short, which is positioned between the smart device and the agent.

![](Picture.png)

Why?

Because this allows us to decouple the business logic from vendor specific API's. The business logic now only has to communicate with a standardized interface: a standard set of parameters. FPAI takes care of the actual communication with the device API.

Please read the [FPAI documentation](http://fpai-ci.sensorlab.tno.nl/builds/fpai-documentation/v14.10/html/) for more information on the FPAI concept.

The EFI 

