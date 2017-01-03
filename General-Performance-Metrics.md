# General Performance Metrics

It is important to note that the performance metrics posted below are real world examples but are meant to serve only as rough guidelines and are not necessarily indicative of the users actual performance.

ECS-sync can be scaled up or down by changing the number of sync servers. More sync servers allows for more jobs to be done simultaneously.

## General Performance ecs-sync 3.0 OVA With Validation

Filesize | No. Sync Servers | Jobs per Sync Server | No. of Access Nodes | Thread Count | 24-hour Throughput/Server | Total/Day |
-------- | ---------------- | -------------------- | ------------------- | ------------ | ------------------ | ---
1 - 3MB  | 2                | 1                    | 2                   | 30           | 7.6TB              | 15.2TB
30KB     | 4                | 1                    | 2                   | 30           | 2.3M clip          | 9.2M Objects

## Real World Examples
Data Application | Avg. File Size | No. Sync Servers | No. of Access Nodes | 24-hour Throughput/Server | Total Migrated
---------------- | -------------- | ---------------- | --------------------| ------------------------- | --------------
PACS             | 1-3 MB         | 4                | 2                   | 8TB                       | 48TB 
Enterprise Vault | 300KB          | 8                | 2                   | 1.5M Clips                | 12M Objects