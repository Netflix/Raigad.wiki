Raigad also makes life easier for Tribe Node setup.

Following properties are needed to setup Tribe Node itself and Source clusters for Tribe Node.

> Tribe Node setup requires that Source Clusters running on different TCP Ports. 

### _Single Region Setup_

> Following properties are needed if all the clusters including Tribe Node are in same region.

##### Tribe Node Property

|Property|Value|Description|
|--------|-----|-----------|
|Raigad.tribe.node.enabled|true|Enable current node to be a Tribe Node|
|Raigad.tribe.comma.separated.source.clusters|es_sourcetest1=8001,es_sourcetest2=8002|Source Cluster names with different TCP ports|

##### Sources Clusters Property in Tribe Node Setup

|Property|Value|Description|
|--------|-----|-----------|
|Raigad.tribe.node.source.cluster.enabled|true|Enable current cluster to be a Source cluster for Tribe Node|
|Raigad.tribe.comma.separated.tribe.clusters|es_tribe|Cluster name of Tribe Node|

> Tribe Node and involved Source Clusters need to be running on different TCP ports


> Make sure that you have Security Groups setup accordingly. (If you want Raigad to take care of Security Group settings for you then you can enable the configuration property Raigad.security.group.in.multi.dc.enabled)

### _Multi Region Setup_

> If Tribe Node is going to access clusters from different regions, then in addition to previous Single Region Configuration properties; following properties are needed. 

##### Tribe Node Property

|Property|Value|Description|
|--------|-----|-----------|
|Raigad.es.multi.dc.enabled|true| For Multi-DC setup |

##### Sources Clusters Property in Tribe Node Setup

|Property|Value|Description|
|--------|-----|-----------|
|Raigad.es.multi.dc.enabled|true|If Tribe Node is going to access clusters from different regions|
|Raigad.tribe.node.source.cluster.enabled.in.multi.dc|true|Enable current cluster to be a Source cluster for Tribe Node in Multi-DC setup|

### Read / Write Enabled Tribe Node

> If job of Tribe node is only to run Search queries then set following properties to false, or else set them to true.<br>
Especially for Kibana Setup, if dashboards need to access data across different clusters and **_Save the Dashboards_** then set following properties to true.

##### Tribe Node Property

|Property|Value|Description|
|--------|-----|-----------|
|Raigad.tribe.node.write.enabled|true| To enable writes to an index|
|Raigad.tribe.node.metadata.enabled|true| To enable metadata updates |