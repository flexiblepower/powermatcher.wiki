EXTENSIONS powermatcher
-----------------------

![websockets.jpg](websockets.jpg)

### Package:net.powermatcher.extensions.websockets
This package contains the main packages which enable the Powermatcher to communicate over websockets. Websockets is a flexible open communication mechanism which utilizes HTTP as a communication mechanism. The goal of this functionality to allow agents running in environments which are separated from the Auctioneer. This allows for a more scalable system (ie. more servers) or agents running in field stations or residential areas.

The following diagram provides a overview of a possible use case.



The websockets implementation is provided by Jetty, which contains an implementation conform the latest (final) websockets specfication. Jetty 9 is required for websockets and this poses an issue with the default Apache Felix Jetty which is version 8. Currently it's not possible to upgrade the Felix Jetty bundle, so Powermatcher Extensions ships with separate Jetty 9 bundles including required websocket bundles. The websockets.bndrun descriptor contains all required bundles to install and run.

**PowermatcherWebSocket:**

**PowermatcherWebSocketServlet:**
**AgentEndpointProxyWebsocket:**
**MatcherEndpointProxyWebsocket:**

### Package:net.powermatcher.extensions.websockets.data

### Package:net.powermatcher.extensions.websockets.json
