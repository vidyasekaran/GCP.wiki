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

### GCP Networking

4. **VPC** - Virtual Private Cloud - its our own isolated network in GCP, we can secure resource from unauthorized access, and secure
communication between your cloud resources, its a global resource, it contains multiple subnets each subnet belong
to a specific region.

**VPC Subnets -** 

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


Smaller n/w within VPC - it cannot go beyond a single region, each subnet has a route
we can have subnet for dev or testing environments. You can control traffic for each
subnets independently. Say if 10.20.0.0/24 is assigned to a subnet then the resources
within the subnet will get ip address within the CIDR range.

For high availablity you can create a resource say compute engine in 2 different 
zones within a subnet.

**Custom VPC **

created explicitly, 2 modes - automode & custom mode
auto mode is like a template to create subnet in your vpc & create subnets in all regions
In auto mode subnets are assigned IP address range from predefined IP address range 10.128.0.0/9
Default firewall rules can also be created using auto mode VPC
Auto mode VPC also has default subnet routes created inside it to allow communication via internal ip
Route to allow internet access via internet gateway is also created by auto mode VPC

Custom mode VPC is most flexible VPC and majorly used in prod
no default subnets are created in case of custom mode VPC
No default firewall rule in case of Custom VPC
Default routes are created to allow internet access from VM inside VPC
Default route for internal communication between VM via interal ip

Custom VPC with Auto mode (here subnet, firewall rules and routes are auto created)

Custom VPC with Custom mode ( we need to create manually the subnet, firewall rules and routes)

The secondary alias ip address range  while container load balancing in GKE Cluster.


Premium and standard n/w services - standard support regional Load balancer only where as
premium supports global and regional lbs.

High performance and low latency go for premium

if u want global lb then use premium tier

if your users are spread across globe and want to minimize internet hops then go with premium

**Shared VPC**

Same organization only.

When we want to share the resources within VPC with different projects want to access 
then we go for shared VPC.

A host project can have a Shared VPC network and one or more service projects can be
attached to the subnet present in the shared vpc.

If you are building a web app and want to reuse some UI from different GPC Projects
then you can share those projects using shared VPC and proceed with building the UI

**VPC Peering**

Can be same or different organization. we use this to route traffic between 
2 VPCs that enable to route traffic b/w them privately. You will need to 
configure 2 VPCs for VPC peering however the IPs should not overlap.

Once VPC Peering is setup between 2 VPCs then the routes are copied
across both VPCs.

**Bastion host** - it has internal and also external ip address. When we have only
internal ip addresses assigned for all our compute instance and if we want
to access those compute servers to login then we need to 
setup bastion host.

**NAT Gateway** - Regional resource; if our private compute instances want to access internet
to download software then we need NAT Gateway, it gets an external ip address
so we are not exposing internal vms to outside world. 

if you want 2 VPC to talk then it uses external network. If you want 2 VPCs to 
talk using internal ips then use VPC Peering.

Pricing

No charge for VPC Creation

Ingress traffic is free

Comm b/w VM in same zone is free.

Egress traffic charged (b/w 2 regions or a region and internet).
charging for different region is different

Premium tier n/w service is charged higher

External IP address is chargeable

Flow logs and firewall logs are chargeable

Hybrid Networking Introduction

Connect Onprem and Google CloudPlatform

Cloud Interconnect - 

Dedicated Interconnect - connect your onprem n/w to your google cloud VPC n/w by
connecting a new fiber to your equipment. uses internal ip addresses. 

features

High Availablity
Low Latency
Private Google Acess
Reliability
No VPN
Internal IP communication

Data is secure as we avoid public internet. VPN tunnel or NAT to connect from onprem to 
Google Cloud since its internal ips. if latency is primary req go for this as 
data replication, data transfer or DR etc

For dedicated interconnect you need a colocation facility

Dedicated interconnect can be used only when your n/w meet google dedicated interconnect colocation
Communication happens via Internal IP
Preferred to use for very low latency application
Provide connection speed to 10 Gbps or 100 Gbps


GCP (Compute + Cloud Router) ---Colocation (Google peer edge (BGP)) ---Onprem router

**Partner Interconnect -**

Your n/w might not meet Google cloud dedicated interconnect facility
Communication happens through service provider network, not via public internet
Preferred to use for very low latency app
Provide connection speed 50 mbps gbps or 50 gbps

**Direct Peering -** 

Direct connection b/w on prem n/w and GCP

Connect to Google edge location

Direct access to G Suite and Google Services

No upfront setup cost

Discounted egress rate charges

Need to contact Google to enable discount rates

Need to contact Google for change in destination IP range

Standard egress charges for other destination


**Carrier Peering -**

Connection b/w on prem n/w and Google cloud via 3rd party carrier

Access to Google App

No upfront setup cost

Need to pay for both egress traffic and service provider fee


**Direct Peering ** 	

**Cloud VPN**

IPSec VPN connection is established between networks
Data is encrypted
Data travels over internet
HA VPN provides 99.99% availablity
classic VPN provides 99.9% availablity
2 pair of connection is establishes with Peer VPN Gateway @ onprem and  Cloud VPN Gateway and Cloud Router on GCP Side.

**Cloud Router**

Fully manged gcp service that manages dynamic routes and scales with network traffic. 
Cloud router works with legacy and vpc network. Cloud router can be used in GCP side
where hybrid connectivity is made between  onprem and GCP.

Cloud router can be used with Cloud VPN and Cloud interconnect option. 
Cloud router is not supported for direct peering or carrier peering options.

In a hybrid connectivty between onprem and GCP CloudRouter connects Google VPN Gateway on GCP 
side and Peer Gateway on on prem sideand it uses  VPN tunnel, BGP session to publish the new 
IP addresses to on prem.

Default and subnet routers are static routes...in Auto VPC these are automatically created.
These routes determine how data packets travel from source to destination. Static routes
need to be updated manually in routing table. its suitable for smaller network and it
is also not fault tolerant.


**Cloud DNS**

kinda DB which stores IP Address and other data, it provides to query ip address based on name.
Authoritative server holds DNS records like A,AAAA,CNAME
Non Authoritative server construct a cache file based on previous query

A records - is a mapping between a DNS resource and a domain name. Each individual DNS record
has a type (name and number), an expiration time (time to live) and type-specific data.
Some of the commonly used record types are:

A     : Address record, which maps host names to their IPV4 address.
AAAA  : IPV6 Address record, which maps host names to their IPV6 Address.
CNAME : Cannonical name record which specifies alias name.


**Cloud CDN**

What is CDN (Content delivery network) - Say video streaming - all user request should be
served in minimum latency. Suppose a user is far way from server then latency is too large
this is where CDN can help. In CDN we have Origin Server and Google Edge location.
Data from origin server is cached in the Edge location and its servered, if data is not
present in edge location then another edge location is invoked and if no data returned
then orgin server is contacted.

Features

Global Presence
Any cast single IP address
Highly optimized
Supports Cloud monitoring
SSL Supported
Support for signed cookie 

**Cloud IAM**

Resource - Anything you create in cloud. 

Resource location -
                       Zone         - VM, Persistent Disk
                       Region       - CloudSQL
                       Dual Region  - Cloud Storage Bucket
                       Multi Region - CloudSpanner
                       Global       - Disk Image, Snapshot, network

Qutos - define resouce limits


IAM - Member

Used by application or vm instance
Not used by person
Have no password
Used RSA key pairs for authentication
Not member of GSuite


IAM - Permission

Most granular operation that can be performed on a 
cloud resource
Follows the pattern service.resource.verb
example:  pubsub.subscription.publish
Permissions are not assigned directly
Multiple permission grouped into role


IAM - Role

Collection of permission
Controls level of access for cloud resource


Primitive Role

Project level role, viewer, editor, owner
viewer - read only permissions
editor - both read and write permissions
owner - read, write and management permissions like
access control and billing mgmt.

Predefined Role

Provide granualar access for a specific resource
Managed by Google Cloud
Multiple roles can be assigned to single user/identity

example :   roles/bigquery.jobUser