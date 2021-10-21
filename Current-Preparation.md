1. GCP Compute Services

a. Compute Engine - 

               creation of vm using startup script / instance template /custom image
               Machine Configuration - Machine Family (General Purpose/Compute Optimized/Memory Optimized/GPU)
               Choosing OS - we need to select Boot disk image - 
               Different machine families are available for different workloads
               
               1st select Machine Family based on your app : General Purpose (E2,N1,N2)/Memory Optimized (M2,M1) / Compute Optimzed (C2) 
               
               2nd select Machine Type (how much CPU/Memory/Disk you want?) - 
               e2-standard-2 (has 2 cpus, Memory - 8gb), e2-standard-4 (4 cpus, Memory - 16 gb)

               3rd select OS 

WebServer Setup with Compute engine Startup - Management - put in startup script

Simplify VM Creation with instance template - You mention VM Instance details (Machine type, image, labels, startup script and other properties)
                                            - We can create a single VM instance or Group (Managed Instance Group)
                                            - can be used to create vm or mig in different regions/zones.

Reduce launch time with custom image - installing softwares via startup script at launch of VM instances increases boot time. so we can use custom image.

We can create custom image from vm instance, a persistent disk, a snapshot, another image or file in cloud storage.

Best practice is to create an image with all corporate security standards inbuilt and create an image.

Prefer custom image compared to startup script.

Once image is created then go ahead create an instance from the image. You can create instance template from the image also.

Select disk attached to vm and click on 3 dots to select create image (others are create snapshot, clone disk, create instance). we need to 
stop the instance and create image. we need not install softwares now as its already part of the image.



b. App Engine - its PAAS, serverless, support preconfigured runtimes, connects to variety of gcp storage, auto LB and Scaling, 
Managed platform updates and App Health Monitoring, App versioning and traffic splitting.

Standard - When you want to run app in language specific sandboxes (Java, Go, PHP, Python etc).
           App within sandbox is completely isolated from OS,VM and other apps.

Flexible - Runs within docker container, it uses virtual machines, support any runtime, provide access to background processes and local disks.

Application Component hierarchy - One project can contain multiple services (microservices also) and each service can have multiple versions.
option to rollback and split traffic available. Application is a container that holds all services and its versions.

App Engine Comparision

Feature            Standard                   Flexible

Pricing            Instance                   vcpu, memory and persistent disk
scaling            Manual/Basic/Automatic     Manual/Automatic
Scaling to 0       Yes                        No. Min 1 instance
Instance startup   seconds                    Minutes
Rapid scaling      yes                        no
max timeout        1 to 10 mins               60 mins
local disk         mostly. can write to disk  yes, ephermal new disk on each start
SSH for debug      No                         Yes

Scaling - 

Automatic - scale based on cpu utilization, throughput utilization, max concurrent request
basic (supported by standard only) - recommended for adhoc workload, tries to keep cost low, high latency is possible
Manual - configure specific number of instances to run, adjust number of instances manually based on load.

c. Cloud Functions - U want to execute code when an event happens ex: file uploaded to cloud storage, log written to cloud logging
error message arrives to pub/sub. 

Run code in response to events, no need to worry about scalability and availability. 

Pay only for what you use - number of invocations, compute time of invocation, amount of memory and cpu provisioned. 

Time Bound - default 1 min and max 9 minutes (540 sec)

Each execution runs in a separate instance.

**Event** - Upload object to Cloud Storage

**Trigger** - which function to trigger when this event occured

**Function** - Take event data and perform action.

Events can be triggered from CloudStorage, FireStore, Firebase, pub/sub, HTTP GET, PUT,POST, Stack driver logging.


d. Cloud Run - Fully managed server less platform for containerized apps, 
               Pay per use (CPU, Memory, Request and Network), easily portable to any containerized platforms, no limitation in binary,
               dependencies, and language, you can maintain multiple versions of service, check logs, setup ingress requests, can split
               traffic to different services.

Cloud Run for Anthos - Deploy your workload to anthos cluster

Instance Groups

Managed Instance Group - Idential VMs created using an instance template.

Important Features:

Maintain certain number of instances if an instance crashes, MIG launches another.

Detect App failures using health checks (Self Healing) 

Increase and decrease instances based on load (AutoScaling)

Add load balancer to distribute load

Create instances in multiple zones (regional MIGs)
  - Regional MIGs provide higher availablity compared to zonal MIGs

Release new app versions without downtime
  - Rolling updates 
  - Canary Deployment

UnManaged Instance Group 

No Self healing, autoscaling support but can have different VM config.

2. Cloud Load Balancers -

Cloud Load Balancing

Distributes user traffic across instances of an application in single region or multiple regions

-> Fully distributed, s/w defined managed service

Important features : 

   Health check - route to healthy instances (recover from failures)
   Auto Scaling 
   Global load balancing with single anycast ip (also supports internal load balancing)

Enables: HA, AutoScaling, Resiliency.

Cloud Load Balancing - Choosing Load Balancer

https://cloud.google.com/load-balancing/images/choose-lb.svg

External - HTTP/HTTPS - HTTP(S) LB
External - TCP traffic - SSL Offload Yes - SSL Proxy
External - TCP Traffic - SSL Offload No  - Global LB or IPV6 - yes - Tcp proxy
External - TCP Traffic - SSL Offload No  - Global LB or IPV6 - No - Preserve client ip - No - Tcp proxy
External - TCP Traffic - SSL Offload No  - Global LB or IPV6 - No - Preserve client ip - Yes - Network TCP/UDP LB


Internal - TCP traffic --Internal TCP/UDP LB
Internal - UDP traffic --Internal TCP/UDP LB
Internal - HTTP or HTTPS --Internal HTTPS LB

Configuring Https LB

HTTPS LB has 3 parts:

1. Backend config - Directs incoming traffic to an instance group. You can use a storage bucket to serve content.

  Backend Service - Group of backends 
  Backend         - MIG 

2. Host and path rules - Determine how your traffic will be directed. if you dont specify any rules, traffic
will be sent to default backend service. 

3. Frontend config - Your ip address, protocal and port. This is the IP to which your client requests will come in to.

3. GCP Storage Services

Cloud Storage (Object Storage) - 

Block Storage (Persistent disk) - 

Local SSD -

FileStore - 

4. GCP Database 

Cloud SQL - Regional RDBMS DB for upto few TBs, it scales vertically only.

Cloud Spanner - Global RDBMS for upto multiple PBs and 99.999% availability with horizontal scaling. 

Cloud BigQuery - OLAP db use columnar storage, high compression, distributes data to multiple cluster nodes, execute single query across multiple nodes


NoSQL 



Cloud Datastore - Managed Serverless nosql document database, support ACID transactions, sql like queries, indexes

Cloud firestore  (next version of datastore) - Serverless managed nosql document db,  consistency mobile and web client libs.

Both Datastore and Firestore are for apps that need 0 to few TBs.

Cloud BigTable - NOT Serverless but Managed Nosql wide column db, Recommended for data size > 10 tb to several petabytes, not suitable
for transaction workload as it only supports single row transactions only and not multiple row transactions. Store timeseries data.

MemoryStore - in memory db, 2 options redis and memcache, used to store persistent data in memory, quicker to retrieve.

MongoDB Atlas -

GCP Networking

4. VPC - Virtual Private Cloud - its our own isolated network in GCP, we can secure resource from unauthorized access, and secure
communication between your cloud resources, its a global resource, it contains multiple subnets each subnet belong
to a specific region.

VPC Subnets - 

private ip address 

Class A  10.0.0.0  - 10.255.255.255

Class B 172.16.0.0 - 172.31.255.255

Class C 192.168.0.0 - 192.168.255.255

Classless interdomain range (CIDR) 192.168.0.0/20

CIDR Notation - 192.168.4.12/20  - /20 is subnet mask

192.168.0.0/20 = 32-20 = 12

Number of host = 2 ^ 12 = 4096

Each VPC reside in project
one project can contain upto 5 VPC network
subnet is a smaller network within VPC -
IP address is assigned within a subnet not VPC
firewall rules inside vpc control ingress and egress traffic
shared vpc allows to create sharable resources across multiple VPC in same project
vpc n/w peering allows connecting with other vpc in different project or organization
for hybrid connectivity we need to use Cloud VPN / Cloud interconnect / partner interconnect
Flow log enables monitoring of traffic in VPC
Firewall audit logs enable monitoring and debugging of VPC Firewall rules