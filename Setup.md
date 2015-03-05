## Overview
Raigad provides several default implementations (AWS, Configuration, credentials etc). <br>

You can use these or choose to create your own.  This document assumes you will be running on AWS. <br>
Please read [configuration page](https://github.com/Netflix/Raigad/wiki/Configuration-Properties) before moving ahead.<br><br>
Overview of steps:

1. Build the code
1. Set up your auto-scale group (ASG) and spin up instances
1. Install Elasticsearch and web container (such as tomcat) on your instances.
1. Setup aws credentials and Cassandra cluster
1. Copy `raigad-es-extensions-<version>.jar` into your `$ES_HOME/lib` directory
1. Add `-javaagent:$ES_HOME/lib/raigad-es-extensions-<version>.jar` to elasticsearch's JVM arguments<br>
 `If javaagent does not work for you then you can just add raigad-es-extensions-<version>.jar to elasticsearch   
   classpath.`<br>
 ` Elasticsearch reads all the jars from it's lib directory at the bootstrap, so hopefully you don't need to do anything if you copy above jar to lib directory 
  `
1. Deploy `Raigad.war` in your container

## Usage of Cassandra

At Netflix, we use Cassandra to store the instance information about every Elasticsearch node.<br>
To replace Cassandra with any other Data store or any other configuration, replace following line.

* Modify raigad/src/main/java/com/netflix/elasticcar/resources/InjectedWebListener.java
```java

public static class RaigadGuiceModule extends AbstractModule
{
    public class PriamGuiceModule extends AbstractModule
        ....
        ...
        // You can replace following line with your own implementation
        binder().bind(IElasticCarInstanceFactory.class).to(CassandraInstanceFactory.class);
    }
}
```

#### Cassandra Configuration Properties
1. Raigad.bootcluster = Cassandra Cluster Name
1. Raigad.cassandra.keyspace.name = Cassandra Keyspace Name
1. Raigad.cassandra.thrift.port = Thrift Port for Astyanax 

```java

Sample Implementation:
---------------------

create keyspace escarbootstrap
  with placement_strategy = 'NetworkTopologyStrategy'
  and strategy_options = {eu-west : 3, us-west : 3, us-east : 3, us-west-2 : 3}
  and durable_writes = true;

use escarbootstrap;

create column family instances
  with column_type = 'Standard'
  and comparator = 'UTF8Type'
  and default_validation_class = 'BytesType'
  and key_validation_class = 'UTF8Type'
  and read_repair_chance = 0.0
  and dclocal_read_repair_chance = 0.0
  and populate_io_cache_on_flush = false
  and gc_grace = 864000
  and min_compaction_threshold = 4
  and max_compaction_threshold = 32
  and replicate_on_write = true
  and compaction_strategy = 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy'
  and caching = 'KEYS_ONLY'
  and bloom_filter_fp_chance = 0.01
  and comment = 'ES instance registration'
  and column_metadata = [
    {column_name : 'hostname',
    validation_class : UTF8Type},
    {column_name : 'ip',
    validation_class : UTF8Type},
    {column_name : 'instanceId',
    validation_class : UTF8Type},
    {column_name : 'location',
    validation_class : UTF8Type},
    {column_name : 'availabilityZone',
    validation_class : UTF8Type},
    {column_name : 'asgname',
    validation_class : UTF8Type},
    {column_name : 'updatetime',
    validation_class : TimeUUIDType},
    {column_name : 'cluster',
    validation_class : UTF8Type,
    index_name : 'cluster',
    index_type : 0}];

create column family locks
  with column_type = 'Standard'
  and comparator = 'UTF8Type'
  and default_validation_class = 'BytesType'
  and key_validation_class = 'BytesType'
  and read_repair_chance = 0.0
  and dclocal_read_repair_chance = 0.0
  and populate_io_cache_on_flush = false
  and gc_grace = 864000
  and min_compaction_threshold = 4
  and max_compaction_threshold = 32
  and replicate_on_write = true
  and compaction_strategy = 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy'
  and caching = 'KEYS_ONLY'
  and bloom_filter_fp_chance = 0.01
  and comment = 'ES instance registration';

```
#### Astyanax Configuration
* We use Netflix Open Source [Astyanax](https://github.com/Netflix/astyanax) driver to connect to Cassandra
* Astyanax expects Cassandra HostNames information through HostSupplier
* Currently there are Two implementations provided for HostSupplier based on configuration property _Raigad.eureka.host.supplier.enabled_
* `Raigad.eureka.host.supplier.enabled = true` , assumes that you are using Netflix Open Source - [Eureka](https://github.com/Netflix/eureka) component to discover your application (In this case, it will be your Cassandra Cluster)
* With `Raigad.eureka.host.supplier.enabled = false` , Comma separated hostnames needs to be provided for Astyanax to connect to Cassandra cluster via Raigad.comma.separated.cassandra.hostnames property (One hostname is good enough. Astyanax will take care of connecting to other nodes underneath)  

## Getting to build
Checkout the code from git and run:
```text
./gradlew build
```

The gradlew script will pull down all necessary gradle components/infrastructure automatically, then run the build. 

This should create both a jar and a war file for your project. Note that, the default provided log4j.properties assumes tomcat deployment.  Modify this according to your needs.

Raigad uses Google Guice. You can override several of the default implementations and bind your implementations in the provided Guice module (see _InjectedWebListener.RaigadGuiceModule_)

## AWS Auto Scaling Group(ASG) setup
When setting up ASG (http://aws.amazon.com/autoscaling/), using _as-create-auto-scaling-group_, set availability zone to single zone (_--availability-zones_). For high availability, set multiple ASGs with one zone per ASG.

**Choosing ASG name**

Your Elasticsearch cluster could be spanning multiple ASGs.  Such cases arise when you want to provide HA across zones and to overcome the AWS limitation of load balancing across zones i.e., currently, AWS does not guarantee instances will be balanced across zones if instances are not available in a particular zone.  In such cases, you could create multiple ASGs with each ASG bound to single zone.  

In such cases your ASG name should be suffixed with '-{ZONE}'. Eg: test_cluster-useast1a.

NOTE:  Your cluster name is inferred from your ASG name to fetch Raigad properties.

## Web Container setup
Since Raigad changes the configuration files for Elasticsearch and starts/stops the services, the web container it's running in must have execute rights on the script to modify the elasticsearch.yml file and execute the */etc/init.d/elasticsearch* script.

## Providing credentials
The default implementation uses Amazon's IAM key profile management.

### IAMCredential
Using IAM Credentials allows you to provide access to the AWS api without storing an AccessKeyId or SecretAccessKey anywhere on the machine. 

If you need to use accessid and secretkey then you can make use of clear text credentials.  To use this provide AWS accessid and secrectkey in -`/etc/awscredential.properties` -- copy and modify from src/main/resources/conf/awscredential.properties. <br> You can however, override `ICredential` to provide a more secure way of obtaining credentials.  Additionally, ensure your keys do not contain special characters and are not enclosed in quotes of any kind.


* Modify raigad/src/main/java/com/netflix/elasticcar/resources/InjectedWebListener.java
```java

public static class RaigadGuiceModule extends AbstractModule
{
    public class PriamGuiceModule extends AbstractModule
        ....
        ...
        // You can replace following line with your own credential
        bind(ICredential.class).to(IAMCredential.class);
    }
}
```
1. Create a new IAM Role in the AWS console or using the API and make sure it can access EC2, S3, Cassandra resources.
1. Assign that role to the auto scaling group.

## Configuration and Properties
Raigad uses Cassandra to register nodes as well as read properties.  

To change the default Raigad properties, you can create property items in the RaigadProperties SimpleDB domain. Each property item is defined by the attributes **appId**, **property** and **value**.  **appId** is set to the ASG name by default.  When using multiple ASGs, the zone suffix is removed.  Refer above for ASG naming convention.  Refer to [[Properties]] for **property** name and default **value** for all property items.

**org.elasticsearch.discovery.custom**

Classes inside above package will be required by Elasticsearch for starting and fetching nodes information from Raigad. <br>You will need to copy `raigad-es-extensions-<version>.jar` into your `$ES_HOME/lib` directory, <br>and add `-javaagent:$ES_HOME/lib/raigad-es-extensions-<version>.jar` to elasticsearch's JVM arguments.

Raigad updates elasticsearch.yml with _discovery.type:custom_ by default.

**Providing start and stop scripts**

As part of the configuration provide any custom start and stop scripts to Raigad via properties.
_ElasticCarConfiguration_ defaults to */etc/init.d/elasticsearch* script for starting and stopping. 

## Deploying
Copy the jar generated in the build step into the elasticsearch lib directory.  Deploy the war into your web container.  

**Verification**

To see if Raigad has started successfully, you can lookup Cassandra _Keyspace-ColumnFamily_ combination for entries for the ASG.  Each entry will have instanceid, hostname, and other details used by the particular node. 

You can also verify REST API by running:
```text
$curl http://localhost:8080/Raigad/REST/v1/esconfig/get_nodes
```
This should return the nodes in current cluster. Kudos if you reached so far!
Ensure your Elasticsearch process is up and is using the same token found by running the above command.  