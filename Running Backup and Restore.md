##### Backup Configuration Properties

|Property Name|	Default Value|	Explanation|
| ------------- | ------------- | ------------- |
|Raigad.backup.location|	elasticsearch-us-east-1-backup|	Snapshot repositories will be created under this location. (Mandatory property)|
|Raigad.snapshot.enabled|	false|	Use Raigad.backup.hour property to set the timer for particular hour in a day (Runs every day once) (Mandatory property)|
|Raigad.backup.hour|	11|	take values from 0-23|
|Raigad.hourly.snapshot.enabled|	false	|Enable it, if more frequent Snapshot backups are needed (use |Raigad.backup.cron.timer.seconds property to set the timer)|
|Raigad.backup.cron.timer.seconds|	3600	|Depends on Raigad.hourly.snapshot.enabled property.| 
|Raigad.backup.comma.separated.indices|	_all	|Backs up all indices by default. Use comma separated indices eg. test-idx-*, -test-idx-3|
|Raigad.backup.partial.indices|	false	| |
|Raigad.backup.include.global.state|	false	| |
|Raigad.backup.wait.for.completion|	true|	Sync operation|
|Raigad.backup.include.index.name|	false|	Include index name in Snapshot backup|

```java

If "Raigad.backup.include.index.name" = false 
  then 
   set "Raigad.backup.comma.separated.indices" = "_all"

If "Raigad.backup.include.index.name" = true 
  then 
   set "Raigad.backup.comma.separated.indices" = "all" or "index1,index2,index3"

```

##### Restore Configuration Properties 

| Property Name | Default Value | Explanation |
| ------------- | ------------- | ------------- |
| Raigad.restore.source.cluster.name | "" |	Name of Source cluster of which Snapshot copy should be restored. (Mandatory property) |
| Raigad.restore.location|elasticsearch-us-east-1-backup|Location of repository (Mandatory property)|
|Raigad.source.repo.region|	us-east-1|	Region of repository |
|Raigad.restore.repository.name|	testrepo|	Use Raigad.backup.hour property to set the timer for particular hour in a day (Runs every day once)|
|Raigad.restore.repository.type|	s3|	eg. s3, fs|
|Raigad.restore.snapshot.name|""|Enable it, if more frequent Snapshot backups are needed (use Raigad.backup.cron.timer.seconds property to set the timer)|
|Raigad.restore.comma.separated.indices|	_all|	Comma separated indices eg. test-idx-*, -test-idx-3|
|Raigad.restore.task.initial.start.delay.seconds|	600|	Delay to start Restore task|