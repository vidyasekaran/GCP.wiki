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