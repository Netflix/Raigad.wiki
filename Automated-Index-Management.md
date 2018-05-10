Automated index management takes care of cleaning old indices and creating new indices based on the configuration parameters.

In order for index management to run, the following requirements must be met.

## Index Metadata Definition

Index metadata defines index name pattern and retention period in order for Raigad for find all indices belonging to a certain family and apply retention policies.

### Index Name Pattern

Index names must be in a specific format with a timestamp embedded in them in order for index management task to run against these indices. Index name pattern is present in the metadata as `indexNamePattern`. The field is expected to be in [Joda-Time DateTimeFormat pattern](https://www.joda.org/joda-time/apidocs/org/joda/time/format/DateTimeFormat.html).

Examples:
```
'monthly-index'YYYYMM
'daily-index'.YYYY.MM.dd.'suffix'
'hourly-index'-YYYY-MM-dd-HH-'suffix'
```

### Retention Period

Retention period specifies a duration for which the indices should be retained. Retention period is present in index metadata as `retentionPeriod`. The field is expected to be in [ISO 8601 Duration](https://en.wikipedia.org/wiki/ISO_8601#Durations) format.

Examples:
```
P3M
P7D
PT48H
```

After subtracting the period from the current date, the time will be rounded based on the name pattern. For example, if it is March 6th and retention period is 1 month with indices like `prefix-YYYY-MM`, then the index for February would be retained as February 6th will get rounded to the start of February based on the name pattern and  thus is not before the cutoff time.

### Pre-create Indices

Boolean field `preCreate` indicates whether or not to pre-create the index. If set to `true`, one index will be pre-created in advance. In order to pre-create one of the following must be significant for the name pattern: minute, hour, day, week, month, or year.

### Metadata Format

Index metadata is expected to be an array of JSON objects describing metadata for individual index families.

Example:

```
[
    {
        "preCreate": false,
        "indexNamePattern": "'daily'.YYYY.MM.dd.'test'",
        "retentionPeriod": "P5D"
    },
    {
        "preCreate": false,
        "indexNamePattern": "'monthly'_YYYY_MM_'prod'",
        "retentionPeriod": "P2M"
    },
    {
        "preCreate": true,
        "indexNamePattern": "'hourly'-YYYY-MM-dd-HH",
        "retentionPeriod": "PT6H"
    }
]
```

## isIndexAutoCreationEnabled Property

Set to `true` to run hourly process enforcing retention policies. Set to `false` to disable it. Defaults to `false`.
