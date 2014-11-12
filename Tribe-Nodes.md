Raigad also makes life easier for Tribe Node setup.

Following properties are needed to setup Tribe Node itself and Source clusters for Tribe Node.

> Tribe Node setup requires that Source Clusters running on different TCP Ports. 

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