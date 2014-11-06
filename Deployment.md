#### StandardTuner

StandardTuner takes care of making yml updates based on configuration properties. <br>
You can set your own properties using configuration parameters such as <br>
`cluster.name`<br>
`node.name`<br>
`http.port`<br>
`path.data`<br>
`transport.tcp.port` ... etc

#### Dedicated Deployment based on ASG names

At Netflix, all of our elasticsearch clusters use dedicated master, data, search nodes deployments. (Recommended approach)<br> 
Dedicated deployment can be enabled with `Raigad.es.asg.based.deployment.enabled` property.
<br>
We create ASGs with respective suffixes based on required types as given below.

##### ASG Name has "master"

|ES YML Property|Value|
|---------------|-----|
|node.master|	true|
|node.data|	false|

##### ASG Name has "data"

|ES YML Property|Value|
|---------------|-----|
|node.master|	false|
|node.data|	true|

##### ASG Name has "search"

|ES YML Property|Value|
|---------------|-----|
|node.master|	false|
|node.data|	false|

### Security Group Settings

`Raigad.security.group.in.multi.dc.enabled` will update security groups in Multi-region deployments.<br>

Currently only Master Nodes will do the Security Group updates if the cluster is deployed using Dedicated Master-data deployment.

