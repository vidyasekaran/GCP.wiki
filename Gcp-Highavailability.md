Cloud sql

1. Cloud sql supports MySQL,Postgres and sqlserver.

2. Automated backups are taken everyday as per the time set by end user and 
We can also order google to take a backup.

3. Offers point in time recovery by internally using transactions log.

4. Offers synchronous and asynchronous replication.

RPO recovery point objective - time duration of data loss we are ok with 
say 5mins of data loss we are fine. High critical systems need lesser RPO.

RTO recovery time objective - how much does it take to bring up database from backup.

