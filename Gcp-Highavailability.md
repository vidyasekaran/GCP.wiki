
https://youtu.be/ghdleRvGExg

Cloud sql

1. Cloud sql supports MySQL,Postgres and sqlserver.


Support for data protection (backups) and disaster recovery (RPO settings during dB config)
Offers Automated /Manual backups

2. Automated backups are taken everyday as per the time set by end user and 
We can also order google to take a backup.

3. Offers point in time recovery by internally using transactions log.

4. Offers synchronous and asynchronous replication.

RPO recovery point objective - time duration of data loss we are ok with 
say 5mins of data loss we are fine. High critical systems need lesser RPO. 

**Cloud sql offers us to 2 types of mechanisms for disaster recovery **

a. Time stamp based recovery

Allows to set RPO IN MILLISECONDS upto 7 days to recover database hit by a disaster. Meaning from backup we can expect to get recovered upto few milliseconds before a disaster took place.

b. Transactions based recovery 

Allows us to set number of transactions based recovery.

RTO recovery time objective - how much does it take to bring up database from backup.


High availability

High availability - usually involves replication, health check and workflow management to auto recover dB in an event of an incident.

Ha involves setting redundancy also called cluster setup and required by gcp to comply with their SLA.

We can setup ha at region wise we’re we get a redundant db created in another zone b and primary at zone a for synchronous replication


