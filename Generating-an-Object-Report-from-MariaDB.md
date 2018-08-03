Note: you should always provide a DB table name for any production migration job.  This ensures that the tracking/audit table sticks around after the job is archived.  If you don't do this, you may lose your database table, which contains all of your object information for that migration.

When a migration finishes, you may wish to have a report of all objects that were transferred.  If you are using the UI, there is an option on the job details page that appears when a job finishes.  It is in the top-right corner and looks like a document with a down arrow:

![Complete Object Report](http://130753149435015067.public.ecstestdrive.com/images/ecs-sync-object-report-icon-2.png)

This will generate a CSV file with the entire contents of the tracking database for that migration job.  Note that this may be quite large for migrations with millions of objects, so make sure you have enough local disk space to store it.

However, this option goes away once the job is archived.  If you find yourself in this situation (and you specified a DB table name as mentioned above), you still have all your tracking/audit data in the table and you can generate a similar CSV file by using the following procedure:

1. login to the ecs-sync VM or OVA
2. start a mysql session
    * `$ mysql -p ecs_sync`
3. run the following query (this assumes your table name is `production_migration`):
```
SELECT
    'Source ID', 'Target ID', 'Directory', 'Size', 'Last Modified',
    'Status', 'Transfer Start', 'Transfer Complete', 'Verify Start', 'Verify Complete',
    'Retry Count', 'Error Message', 'Source Deleted'
UNION ALL
SELECT
    source_id, target_id, is_directory, size, mtime,
    status, transfer_start, transfer_complete, verify_start, verify_complete,
    retry_count, REPLACE( IFNULL(error_message, ''), '"' , '""' ) AS error_message, is_source_deleted
FROM production_migration
INTO OUTFILE 'production-migration-report.csv'
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
ESCAPED BY ''
LINES TERMINATED BY '\r\n';
```
4. copy the file out
    * in this example, the resulting CSV file is `/var/lib/mysql/ecs_sync/production-migration-report.csv`
    * note that you may need to be root to read or copy this file