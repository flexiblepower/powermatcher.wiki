##Overview

In the [Simple PM Cluster](SimplePMCluster) section, we created a cluster using the Felix Configuration Admin. There was hardly any visual feedback, apart from the console output that told us the sessions had started. The Visualizer is a graphical shell on top of the Configuration Admin, with the additions of session visualization. You can use the visualizer and the Config admin at the same time. Agents added in th config Admin will be shown in the visualizer after aa page refresh and vica versa. 

On this page, we will start up the visualizer, create the same cluster we created as last time and then add a new Agent Type to the menu and cluster.

## Using the visualizer

For this tutorial, we won't use the `examples.bnd` run. The powermatcher repository has an `net.powermatcher.visualisation` bundle, open the `visualisation.bndrun` fila. Click on `Run OSGi` to fire up the Apache Felix service. now go to [http://localhost:8080/system/console/configMgr](http://localhost:8080/system/console/configMgr) 

### Starting up

Click on the + button at the end of the `Visualisation plugin config` line to create a new Visualisation servlet. You will get a pop-up with configuration fields. The visualisation plugin only has one field:  `menu`. You can keep the default values for now. In the last section, the menu option will be explained. Click save to create the instance.

The Visualizer is now running. In the Felix menu, go to Main -> Powermatcher cluster visualizer. There won't be any agents running, so our cluster will be empty. You will only see the menu at the top and a blank canvas.

![visualisation_add_windTurbine.png](visualisation_add_windTurbine.png)
![visualisation_cluster_auctioneer.png](visualisation_cluster_auctioneer.png)
![visualisation_cluster_extra.png](visualisation_cluster_extra.png)
![visualisation_cluster_full_edit.png](visualisation_cluster_full_edit.png)
![visualisation_cluster_full.png](visualisation_cluster_full.png)
![visualisation_cluster_highlight_endpoint.png](visualisation_cluster_highlight_endpoint.png)
![visualisation_cluster_highlight_single.png](visualisation_cluster_highlight_single.png)
![visualisation_felix_menu.png](visualisation_felix_menu.png)
![visualisation_new_auctioneer.png](visualisation_new_auctioneer.png)
![visualisation_node_delete.png](visualisation_node_delete.png)
![visualisation_node_edit.png](visualisation_node_edit.png)
![visualisation_start.png](visualisation_start.png)

### Creating Agents

#### An Auctioneer

We are going to start building our cluster with an Auctioneer. If you click on the Auctioneer button in the menu, you will get a pupop with the same fields as in the Configuration admin. You can keep all default values, except for the `Price update rate`, we will change that to `10` seconds to get more output. Click `ok` to create the instance. 

The page will be reloaded and you will now have an auctioneer agent running in your cluster.





#### The rest

Next, create an Concentrator and a Freezer with the default settings. Then, create a PvPanel with `concentrator2` as its desired parent id. This will cause this agent to not have an active session. Whem your cone, your cluster will look like this.



As you can see, the auctioneer and concentrator, and the concentrator and the freezer are connected by a session. The PvPanel's desired parent is not present in the cluster, so it's at the top level. The top level contains all Agents who either don't have a desired Parent(like the Auctioneer) or whose desired parent is not in the cluster (yet).


### Modifying agents

All agents can be modified and deleted. As you can see, all nodes have a delete - and an edit button. 

Turns out we made a mistake and the PvPanel needs concentrator as his desired parent. Click on the edit button of the pvpanel, a popup with the current values will appear. Change de desired parent id to concentrator and click ok. The page will once again be reloaded and now the pvpanel is in a session with concentrator and at the bottom level.

### Deleting Agents

We no longer need the freezer in our cluster, so it's time to delete it. Click on the delete butto of freezer and conform the action. The freezer will now be gone.

### Highlighting

The visualizer can highlight to things : one session and its agents or all agents that are in a session with an agent. This feature can be useful in bigger cluster.
By hovering your mouse over a session line, the line and the two nodes are hightlighted. 

By hovering over the semi-circular connector at the bottom of a node, you can highlight all its children. 


##  Editing the visualizer

You can add new agents to the Visualisation plugin. To do this, go back to the config admin and click on the visualisation plugin line to edit it. A menu line is formatted as 

```
menu-title::fpid-of-agent
```

In the section CREATE DEVICE AGENT, we added a wind turbine, let's add it to this menu and put one in the cluster. So add the line

```
DeviceAgent::net.powermatcher.examples.WindTurbine
```

If you go back to the visualizer, you will now see a WindTurbine menu item. Click on it to create one, leave the default desired parent id to place it under concentrator.


