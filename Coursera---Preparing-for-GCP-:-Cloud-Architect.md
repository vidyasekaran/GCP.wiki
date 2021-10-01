# GCP Computing Architecture

Virtualized data centers brought you Infrastructure as a Service, IaaS, and Platform as a Service, PaaS offerings. 

IaaS offerings provide raw compute, storage, and network organized in ways that are familiar from data centers. 

PaaS offerings, on the other hand, bind application code you write to libraries that give access to the infrastructure your application needs. That way, you can just focus on your application logic. 

In the IaaS model, you pay for what you allocate. 

In the PaaS model, you pay for what you use. 

Both sure beat the old way where you bought everything in advance based on lots of risky forecasting. 

As Cloud Computing has evolved, the momentum has shifted towards managed infrastructure and managed services. GCP offers many services in which you need not worry about any resource provisioning at all. We'll discuss many in this course. 

what about SaaS? Of course, Google's popular applications like, Search, Gmail, Docs and Drive are Software as a Service applications in that they're consumed directly over the internet by end users. 

# GCP Network

According to some estimates out there publicly, Google's network carries as much as 40 percent of the world's Internet traffic every day. Google's network is the largest of its kind on earth and the company has invested billions of dollars over the years to build it. It's designed to give its users the highest possible throughput and the lowest possible latencies for their applications. The network interconnects at more than 90 Internet exchanges and more than 100 points of presence worldwide. When an Internet user sends traffic to a Google resource, **Google responds to the user's request** from an **edge network location that will provide the lowest latency**. Google's Edge-caching network sites content close to end users to minimize latency.

# GCP Regions and Zones

### Zone

A zone is a deployment area for Google Cloud Platform Resources. For example, when you launch a virtual machine in GCP using Compute Engine, which we'll discuss later, it runs in a zone you specify. Although people think of a zone as being like a GCP Data Center, that's not strictly accurate because a zone doesn't always correspond to a single physical building. You can still visualize the zone that way, though. 

### Region

Zones are grouped into regions, independent geographic areas, and you can choose what regions your GCP resources are in. All the zones within a region have fast network connectivity among them. Locations within regions usually have round trip network latencies of under five milliseconds. Think of a zone as a single failure domain within a region. As part of building a fault tolerant application, you can spread their resources across multiple zones in a region. That helps protect against unexpected failures. You can run resources in different regions too. Lots of GCP customers do that, both to bring their applications closer to users around the world, and also to protect against the loss of an entire region, say, due to a natural disaster.

###  Multi-Region

 A few Google Cloud Platform Services support placing resources in what we call a Multi-Region. For example, Google Cloud Storage, which we'll discuss later, lets you place data within the Europe Multi-Region. That means, it's stored redundantly in at least **two geographic locations**, separated by at least 160 kilometers within Europe. As of the time of this video's production, GCP had 15 regions. Visit cloud.google.com to see what the total is up to today.

### Compute Pricing

Google was the first major Cloud provider to deliver per second billing for its Infrastructure as a Service Compute offering, Google Compute Engine. Fine-grain billing is a big cost savings for workloads that are bursty, which is a lot of them. Many of the best-known GCP services billed by the second, including Compute Engine and Kubernetes Engine and you'll learn about them and others in this course. 

Compute Engine offers automatically applied sustained use discounts which are automatic discounts that you get for running a virtual machine instance for a significant portion of the billing month. Specifically, when you run an instance for more than **25 percent of a month**, Compute Engine automatically gives you a **discount for every incremental minute** you use for that instance. Compute Engines Custom Virtual Machine types lets you fine-tune virtual machines for their applications, which in turn lets you tailor your pricing for your workloads. Try the online pricing calculator to help estimate your costs.

### Open APIs and open source mean customers can leave

 Google gives customers the ability to run their applications elsewhere, if Google becomes no longer the best provider for their needs. 

Here are some examples of how Google helps its customers avoid feeling locked in. GCP services are compatible with open source products. 

For example, take Cloud Bigtable, a database we'll discuss later. Bigtable uses the interface of the **open source database Apache HBase**, which gives customers the benefit of code portability. 

Another example, Cloud Dataproc offers the open source big data environment Hadoop, as a managed service. 

Google publishes key elements of technology using open source licenses to create ecosystems that provide customers with options other than Google. For example, TensorFlow, an open source software library for machine learning developed inside Google, is at the heart of a strong open source ecosystem. 

Many GCP technologies provide interoperability. Kubernetes gives customers the ability to mix and match microservices running across different clouds, and **Google Stackdriver **lets c**ustomers monitor workload across multiple cloud providers**.

