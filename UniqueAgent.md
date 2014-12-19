## AgentId Uniqueness

![UniqueAgentId](UniquenessAgents.png)


In the cluster of powermatcher, it is not allowed to add an agent with an agentId which already was registered in the cluster. The sessionManager holds a list with registered agentId’s.

When an agent wants to connect to the cluster, the sessionManager will check the uniqueness of the agentId.
If there is no agentId connected in the cluster like the new agentId, the connection will be made successfully. However, when the agentId exists, powermatcher will log that the agentId already is registered in the cluster and doesn’t allow a connection to the cluster.
When activating the agent in the configuration admin of Felix, it is not possible to add that existing agentId.
