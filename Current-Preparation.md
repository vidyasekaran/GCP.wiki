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

---

25/10/2021

Google Kubernetes Engine

container orchestration - provide cluster mgmt - 1 cluster - many vm servers.
Features -  Autoscaling,service discovery, load balancer, self healing, 0 downtime deployments
Managed kubernetes service - minimize operations with auto-repair (repair failed nodes) and
auto-upgrade (use latest version of k8s always) features.
provides pod and cluster autoscaling 
enable cloud logging and cloud monitoring with simeple configuration.

lab : create a cluster and deploy a microservice

1. Create a kubernetes cluster with the default node pool.
   gcloud container clusters create or use cloud console

2. from cloud shell set project id
   gcloud config set project my-kubernetes-project-304910

3. connect to cluster - go to cluster click on 3 dots - click on connect you will get command
gcloud container clusters get-credentials vidya-cluster-1 --zone us-central1-c --project iaptest-328809


4. create deployment 
kubectl create deployment hello-world-rest-api --image=in28min/hello-world-rest-api:0.0.1.RELEASE

5.Check deployment 

kubectl get deployment

6. Expose it you actually are creating a service

kubectl expose deployment hello-world-rest-api --type=LoaderBalancer --port=8080

7.kubectl get services (check the service which runs)

you create a deployment and expose it via  a service.

8. kubectl get services --watch (check and get external ip and test it )

http://ip:8080/hello-world

9. Scale pods from 1 to 3 instances

kubectl scale deployment hello-world-rest-api --replicas=3

check once again > kubectl get services

watch curl url

10. kubectl get pods

NOTE: you cannot increase pod to say 1000 for that you 1st need to increse number of nodes

11. Increase number of nodes in your kubernetes cluster:

gcloud container clusters resize vidya-cluser-1 --node-pool default-pool --num-nodes=2 --zone=us-central1-cgcloud container clusters get-credentials vidya-cluster-1 --zone us-central1-c

12. Instead of manually scaling pods and nodes we can automatically
Setup auto scaling for your microservice:

    kubectl autoscale deployment hello-world-rest-api --max=10 --cpu-percent=70
    (Also called horizontal pod autoscaling -HPA -kubectl get hpa)

13. We cannot just keep increase pods as we also need to increase number of nodes so
Setup autoscaling for your kubernets cluster

gcloud container clusters update cluster-name --enable-autoscaling --min-nodes=1 --max-nodes=10

14. Add some app config in config maps for your microservice

config map - kubectl create configmap todo-web-app-config --from-literal=RDS_DB_NAME=todos

kubectl get configmap

kubectl get configmap hello-world-config

kubectl describe configmap hello-world-config 

For config map refer : https://phoenixnap.com/kb/kubernetes-configmap-create-and-use

15. add password config for your microservice

kubernetes secrets -  kubectl create secret generic todo-web-application-secrets-1 
--from-literal=RDS_PASSWORD=dummytodos

kubectl get secret

kubectl describe secret todo-web-application-secrets-1 


----

Kubernetes Secrets – How to Create, Use and Access Secrets
https://phoenixnap.com/kb/kubernetes-secrets 


16. Exploring kubernetes deployments with YAML declarative config
    go to gcp - cluster - workload you can get yaml which you can modify and save 
    it can bring down pod or increase node. you can also run command and achieve same result

    kubectl apply -f deployment.yaml



Encryption in GCP using KMS

Lab: Attaching a boot disk encrypted with CMEK to a new VM
Lab: Attaching a CMEK to a new CloudStorage bucket

Exploring Object Storage in GCP - Cloud Storage


Objects & Buckets, Storage Classes, Versioning, Lifecycle Management, Encrypting Cloud Storage,
MetaData, bucket lock

Lab: Create a Cloud Storage bucket and store objects.
Lab: Add a rule to delete object after 30 days 
Lab : Add data retention policy and locking it.
Lab : Transfer data online using gsutil to cloudstorage
Lab : Allow user limited time access to your object using Signed URL.
      Create key for service account/user with desired permission
      create signed url with key and upload to cloud store
      gs://vidya-practise-bucket/Resumes/cloud-dna-mas-29e62a008168.json

      gsutil signurl -d 10m gs://vidya-practise-bucket/Resumes/cloud-dna-mas-29e62a008168.json gs://vidya-practise-bucket/Resumes/GCP_StudyPlan.txt

--

PubSub -Reliable, Scalable, fully managed asynchrounous messaging service.

Advantages - Decoupling, Availability, Scalability, Durability
Supports both pull and push 
Publisher sender of message
Subscrier receiver of message - both pull and push

pull - subscriber makes HTTPS requests to pubsub.googleapis.com
push - subscriber provide web hook endpoint at the time of registration
when message is recd on topic, a https post request is sent to web hook 

Lab: Create a topic and a publisher and 2 subscriber, publish message and receive it in subscribers
 

Cloud DataFlow
--------------

Lab: Create a dataprocessing pipeline using cloud dataflow with help of word count.

cloud-dna-mas-29e62a008168.json allows access to your cloud resources, so store it securely. Learn more
C:\Users\vidyasekaran.duvar\Downloads\cloud-dna-mas-29e62a008168.json

create service account refere
https://cloud.google.com/iam/docs/creating-managing-service-account-keys#creating_service_account_keys


---

Understanding Pods in kubernetes

Its a smallest deployable unit in kubernets

List pods

kubectl get pods

Pods is where our microservices run. Single pod can have multiple containers but mostly one pod have one container inside of which
a microservices run.

To check in how many pod our microservice run

kubectl get deployment

kubectl get pods -o wide (shows external ip address also)

All containers in a pod share

ip address
port
network
volumes
storage

Deploy new version of image to kubernetes

kubectl set image deployment hello-world-rest-api hello-world-api=in28min/hello-world-rest-api:0.0.2.RELEASE

To get the url of above deployment

kubectl get services



A deployment is created for each microservice:
Deployment represents a microservice (with all its releases)
Deployment manages new releases ensuring zero downtime.

Replica set ensures that a specific number of pods are running for a specific microservice version

To See which version of microservice the replicaset runs

kubectl get replicasets

kubectl get pods

kubectl delete pod 

if you delete a pod replicaset will bring up the number of pods it runs

If you want only one pod to run instead of 2 then 

kubectl scale deployment hello-world-rest-api --replicas=1

kubectl get replicasets


Deploy V2 of microservice - Creates a new replica set

kubectl set image deployment m1 m1=m1:v2

v2 replica set is created

Deployment updates V1 replicaset and V2 replica set based on the release strategies


### Usually you create a deployment and expose it via LoadBalancer like below..However this way you need to have so many loadbalancers
exposing your microservices which is not desirable..thats where you will expose all your microservices as NodePort and use ingress
to expose it to outside world###

kubectl create deployment hello-world-rest-api --image=in28min/hello-world-rest-api:0.0.1.RELEASE

Check deployment

kubectl get deployment

Expose it you actually are creating a service

kubectl expose deployment hello-world-rest-api --type=LoaderBalancer --port=8080

---

Kubernetes Services

Each pod has its own ip address

### How do you ensure that external users are not impacted when:

A pod fails and is replaced by replica set

A new release happens and all existing pods of old release are replaced by ones of new release.


Create Service

kubectl expose deployment name --type=LoadBalancer --port=80

Expose PODs to outside world using a stable IP address
Ensure that external world doesnot get impacted as pods go down and come up

3 Types :

ClusterIP : Exposes service on a cluster-internal IP
Usecase: you want your microservice only to be available inside the cluster (Intra cluster communication)

LoadBalancer: Expose service externally using a cloud providers load balancer
UseCase : you want to crate individual LoadBalancers for each microservice

NodePort: Exposes service on each nodes ip at a static port (the nodeport)
UseCase: You do not want to create an external Load Balancer for each microservice (You can create one ingress component to
load balance multiple microservices)


We have Deployments, Services (ClusterIP, NodePort, LoadBalancer) and Ingress

Kubernetes Ingresses are collection of rules for routing external HTTP(S) traffic to Services. 
You can create ingresses using the services tab.


Ingress

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: gateway-ingress
  namespace: dev
spec:
  rules:
  - http:
      paths:
      - path: /currency-exchange/*
        backend:
          serviceName: currency-exchange
          servicePort: 8000
      - path: /currency-conversion/*
        backend:
          serviceName: currency-conversion
          servicePort: 8100

Recommended approach for providing external access to services in a cluster

Provides load balancing and SSL termination.
Control traffic by defining rules on the ingress resource.
Recommendation: NodePort service for each microservice.  Expose using an ingress.
Advantage: One load balancer can serve multiple microservices!

Reference :

https://matthewpalmer.net/kubernetes-app-developer/articles/kubernetes-ingress-guide-nginx-example.html



Labels and selectors

apiVersion: v1
kind: Pod
metadata:
 name: label-demo
 labels:
  environment: production
  tier: frontend

Application storage in kubernetes cluster

Volume is abstraction over filesystem and blockstorage..You can create and attached a volume to a pod it acts as a directory all containers
within that pod can access the storage.

2 types of volume - Ephemeral Volume (destroy with POD start/restart) and Persistent Volume - its like persistent disk attached to 
compute engine vm instance. Persistent volume is not lost due to vm restarts.

kind: PersistentVolume
apiVersion: v1
metadata:
  name: pv0001
  labels:
    type:local
spec:
 capacity:
   storage: 10Gi
 accessModes:
    -ReadWriteOnce
    hostPath:
     path: "/tmp/data01"

Cluster Types

Single Zone - 

Multi zone - 

Regional - 



command to select this

kubectl get pods -l environment=production,tier=frontend

Understanding Best Practices - Docker Image


Deleting GKE delete it in below order

Service - loadbalancer - deployment (kubectl)- cluster (gcloud)- project


kubectl delete service hello-world-rest-api

kubectl delete deployment hello-world-rest-api

gcloud container clusters delete my-cluster --zone us-central1-c

Lab : Create Kubernetes Cluster thru GCP Console

Lab : Create Kubernetes Cluster using gcloud and kubectl command

Lab : Deploy ngnix server to Kubernetes cluster and expose it with loadbalancer.


11/1/

Todays Tasks (1/11)


Theory :  

1. Cloud Monitoring, Cloud Logging, Auditing, Cloud Debugger, Cloud Profiler, Cloud Error Reporting.

2. Release Management in GCP : Deployment Approach - Recreate, Canary and A/B Testing, Rolling and 
   Rolling with Additional Batch Blue Green and Shadown Testing, Exploring Deployment Approaches 
   for MIGs, App Engine and GKE.

3. CI/CD Pipeline, Deployment manager.



Monitoring - Tools to monitor your infra

Measure key aspects of service (Metrics)
Create Visualizations (Graphs and Dashboard)
Configure Alerts (when metrics are not healthy)

Define Alerting Policies (Conditions, Notifications - multiple channels, documentation)



Cloud Monitoring Workspace - Workspaces are needed to organize monitoring information.
Workspace allows you to see monitoring information from multiple projects.

Step1: Create workspace in a specific project i.e host project
Step2: Add other GCP Projects (or AWS accounts) to the workspace


Cloud Logging - Logs Explorer (Search, Sort & analyze using flexible queries).

Logs Dashboard - Rich Visualization

Logs Metrics - Capture metrics from logs (using queries/matching strings)

Log Router  - Route different log entries to different destinations.

Most managed services send logs directly to cloud logging.

GKE
App Engine
Cloud Run

Ingest logs from GCE Vms

install logging agent (based on fluentd)
Run logging agent on all VM instances

Ingest logs from on premises: Use BindPlane tool from Blue medora
Use cloud logging API

Cloud Audit Logs

Admin Activity logs - 
Data Access Logs - 
System event logs - 
Policy deinied logs

Lab : Create a cloud bucket and write a cloud function for file creation and log some details. Upload some files and check logs.

Lab : Use Cloud Logging - Logs Explorer - Filter log by Search for log based on log information used in Cloud Function for logging.

      1. You can filter the logs based on Resource, Log Name and Severity.
      2. From log entries click on 3 dots to filter based on matching entries or matching substring.
      3. Click on log each log entry to see details about which resrouce loged it, its severity, textPayload detail, timestamp etc.
      4. Check Logs Storage (required, default), Logs Router which routes log based on fiters 
      5. You can use Logs Router and add Sinks and build inclusion filters to send log to any destination example :  Cloud Storage bucket, Pub/Sub

Lab : Explore Cloud Monitoring - Dashboard, Alerting, Uptime check, Metrics explorer

Lab :Deploy a sample application to a Google Kubernetes Engine (GKE) cluster. Create a trace by sending an HTTP request to the sample application.
Use the Cloud Trace interface to view the latency information of the trace you created.

https://cloud.google.com/trace/docs/quickstart
https://github.com/GoogleCloudPlatform/python-docs-samples/blob/master/trace/cloud-trace-demo-app/app/app.py

Lab : Create a Managed Instance Group and perform canary testing using Peform Rolling update to deploy new version of software.

Lab : Deploy a VM instance using Deployment Manager.

Lab : Use BigQuery Public Dataset and view data from cloud console.
https://www.freecodecamp.org/news/google-bigquery-beginners-guide/

Lab : Create Own Dataset, create table schema and query data in BigQuery tables from CloudConsole.
      use bq utility to select data
      bq query --nouse_legacy_sql 'SELECT firstname,lastname FROM vidya_practise_bq_dataset1.address_table'