
https://youtu.be/ghdleRvGExg

Http://showcase.with google.com/cloud-sql ( test do r&d )

https://cloud.withgoogle.com/next (data modernization) 

https://cloud.withgoogle.com/next (data modernization) 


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

When a high availability setup is enabled We setup region wise redundant standby db created in another zone b and primary at zone a for synchronous replication it automatically failover to another zone it uses static ip and just if application retries to reconnect it connects to failover dB so for app it may look like dB is down for few millisecond. As part of workflow the IP address and dB name of primary database is set to standby dB and all dbs operation the data is written to both primary and standby instances.

5. Offers cross region replication - guard against regional failure, secure private network, global vpc, create rep,Inca in another region without much configuration.

6. Offers asynchronous replication in multiple zones where primary returns txns before replica writes are complete, this is to help develop performant system, so replicas may be few milliseconds lag. This replicas can be used to generate reports or as reporting system.

Recommendation -

a. daily backups and millisecond point in time recovery.
b. Consider taking more on demand backup during schema changes.
C. Enable in region high availability (synchronous) configuration.
D. Use in region and cross region replication (asynchronous). 
Helps to have near real-time standby db for reporting and accessible with less RTO.


**HA for Compute (Learn with Mahesh : GCP Professional cloud architect certification)**

**Compute Engine **- Workload to be deployed in 2 different zones so if 1 goes down another can serve.


**Solution** : Create a Managed instance group - select multi zone option so that it deploys in multiple zones.
               Also enable auto scaling and have 3 zones minimum.


**Kubernetes Engine -**  Containerized by default - location type in zonal - if we select zonal - we get 1 master and 3 nodes. 
so no HA if master goes down however if we  select "Regional here so that we get 3 masters and can select number of nodes ==3 
meaning we get 3 worker nodes in every zone.  By selecting region we are restricted to one region however we can setup 
"a multi cluster" ingress by this we can have 2 clusters in 2 regions with this multi cluster ingress setup we can have 
2 clusters in different regions so even if one region goes down we still can  serve from another region.


