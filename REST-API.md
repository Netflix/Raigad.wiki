## REST API Reference

#### Common prefix

It will depend on how you deploy your application.

In our case, we use it with following prefix: "http://127.0.0.1:8080/Raigad/REST"

E.g. to invoke get_nodes, which is under "/v1/esconfig", the call is 

`http://127.0.0.1:8080/Priam/REST/v1/esconfig/get_nodes`

### Elasticsearch admin 

|API |Description|Query params|
|----|-----------|------------|
|/v1/esadmin/start |Starts Elasticsearch process||
|/v1/esadmin/stop |Stop Elasticsearch process |  |
|/v1/esadmin/run_indexmanager |Run Index Manager task||
|/v1/esadmin/existingRepositories |Return existing repositories |  |

### Elasticsearch Config

|API |Description|Query params|
|----|-----------|------------|
|/v1/esconfig/get_nodes |Returns a list of nodes. |  |

### Elasticsearch Backup/Restore 

|API |Description|Query params|
|----|-----------|------------|
|/v1/esbackup/do_snapshot | Runs snapshot backup |  |
|/v1/esbackup/do_restore?repository_name=_repo_name_&repository_type=_repo_type_&snapshot=_snapshot_name_>&indices=_index_name_ | Restore from last backup up to now | Repository_type = s3,fs etc |
