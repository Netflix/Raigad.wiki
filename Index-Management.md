Index Management takes care of cleaning old indices and creating new indices based on the configuration parameters.

Indices will be created with **default settings**. 

Please be mindful that these are empty indices and data needs to be written to them.

In order to run Index Management following three requirements must meet:

##### Index Naming convention in Elasticsearch

> Names of Indices needs to be in correct format in elasticsearch in order for Index management task to run properly on them (based on the retention period).<br><br>
  eg. <br>
  Index Prefix = test_idx <br>
  Daily Index Suffix = 20141010 (Daily index)<br>
  Correct ES Index Name = test_idx20141010 <br><br>
  Index Prefix = test_idx2 <br>
  Monthly Index Suffix = 201410  (Monthly index)<br>
  Correct ES Index Name = test_idx201410      
     
##### IndexMetadata property

> For instance:

> [{ "indexName": "test_mon_index", "retentionType": "monthly", "retentionPeriod": 3, "preCreate": true }, "indexName": "test_dai_index", "retentionType": "daily", "retentionPeriod": 2, "preCreate": true }]

##### isIndexAutoCreationEnabled property

> true  = Auto creation enabled<br>
> false = Auto creation disabled


***

#### Configuration Properties for Index Management

***

A retention period of 'n' means keep the last 'n' days/months/years worth of indices (for retentionPeriods
of daily, monthly, yearly, respectively.)  For example, given the following settings:

| Property  | Default | Description |
| ------------- | ------------- | ------------- |
| isIndexAutoCreationEnabled  | false  | Enable/Disable Auto creation of indices    |
| getIndexMetadata  | null  | Provide metadata for individual index.<br> eg.[{ "indexName": "test_index", "retentionType": "daily", "retentionPeriod": 3, "preCreate": true }]  |
| getAutoCreateIndexTimeout  | 300000  | Timeout in Milli seconds to get Index response from ES cluster    |
| getAutoCreateIndexInitialStartDelaySeconds  | 300  | Initial delay to start Index Management task when Server boots up  |
| getAutoCreateIndexPeriodicScheduledHour  | 22  | Index Management task will start every day at 22:00  |



These are the settings that affect index retention:


```java 
Index Name       = test_index  (Name of an Index)
Retention Type   = daily       (Values = daily/monthly/yearly)
Retention period = 3           (Retention period in days/months/years)
Pre Create       = true        (If set to true, it will create indices for today and future days based on retention period)
```
Suppose today's date were 2014-10-29 and the following indices exist in your ES cluster

* Index Name = test_index20141023
* Index Name = test_index20141024
* Index Name = test_index20141025
* Index Name = test_index20141026
* Index Name = test_index20141027
* Index Name = test_index20141028
* Index Name = test_index20141029

Then the following Indices will be deleted upon running the indexmanager:

* Index Name = test_index20141023
* Index Name = test_index20141024
* Index Name = test_index20141025
* Index Name = test_index20141026

And three days worth of indices would be retained, namely:

* Index Name = test_index20141027
* Index Name = test_index20141028
* Index Name = test_index20141029


Now if you only had the last two days worth of indices, that is:

* Index Name = test_index20141028
* Index Name = test_index20141029

Then no indices would be deleted after the index manager ran. That is because you don't yet have 3 days worth of indices.







>>>


If today's date is 2014-10-29 and if following indices exist in your ES cluster  

*   Index Name = test_index20141024
*   Index Name = test_index20141025
*   Index Name = test_index20141026
*   Index Name = test_index20141027
*   Index Name = test_index20141028
 
***
      
Index retention will get rid of (Retention Period in Days - 1) indices for past days

Following Indices will be deleted : 

* Index Name = test_index20141024
* Index Name = test_index20141025
* Index Name = test_index20141026


***

 If Pre-Create is Enabled in Index Metadata property, 
 It will create Today's Index + (Retention Period in Days - 1) indices for future days
 
 For above example, following indices will be created with default settings:
 
 *     Index Name = test_index20141029
 *     Index Name = test_index20141030
 *     Index Name = test_index20141031


***
