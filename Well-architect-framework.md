https://cloud.google.com/blog/products/cloud-migration/new-google-cloud-architecture-framework-guide


**Google cloud architecture framework overview**

https://cloud.google.com/architecture/framework


**Security first** - Google has robust internal controls and auditing to protect against insider access to customer data. You receive near real-time logs of Google administrator access on Google Cloud. In addition to continuous security monitoring, all your data stored in Google Cloud is encrypted at rest and in transit by default. You can use Cloud Key Management Service (Cloud KMS) to manage your own encryption keys, using the customer-managed encryption keys (CMEK) feature.

**Open cloud** - Google believes that being tied to a particular cloud shouldn't get in the way of achieving your goals. An open cloud gives you the power to deliver your apps to different clouds while using a common development and operations approach. For example, you can use Kubernetes to manage containers and TensorFlow to build machine learning models on-premises and on multiple clouds.

Analytics and artificial intelligence - Google Cloud's fully managed serverless analytics empower your business while eliminating constraints of scale, performance, and cost. You gain real-time insights that improve your decision-making and accelerate innovation.

You can use the powerful AI Platform capabilities to develop better product recommendations, improve customer service experience and efficiency, and develop more accurate marketing campaigns.


**Global data centers and network**

Choosing Google Cloud, you can build on the same future-proof infrastructure that allows Google to return billions of search results in milliseconds, serve 6 billion hours of YouTube video per month, and provide storage for more than 1 billion Gmail users. Our infrastructure is protected by more than 700 experts in information, application, and network security.

Google Cloud provides fast and consistent performance across the range of computing, storage, and application services. With powerful processing, access to the memory you need, and high IOPS, your application delivers consistent performance to your users. You enjoy the benefits of reduced latency and avoid noisy-neighbor problems.

Finally, Google has one of the largest and most advanced software-defined computer networks. Google's backbone uses advanced software-defined networking, and has edge caching services to deliver fast, consistent, and scalable performance.

This Google Cloud architecture framework helps you evaluate the advantages and disadvantages of design choices and provides guidance on how to optimize, secure, and tune services while controlling the cost of deployment. The framework describes a foundation for building and improving your deployments using 4 principles:

**Operational excellence**


**Security**

**privacy **

**compliance**

**Reliability **

To run a reliable service, your architecture must include the following:

Measurable reliability goals, with deviations that you promptly correct.

Considerations for scalability, high availability, disaster recovery, and automated change management.

Components that self-heal where possible, and code that includes instrumentation for observability.

Operational procedures that run the service with minimal manual work and cognitive load on operators, and that let you rapidly mitigate failures.

https://cloud.google.com/architecture/framework/reliability

**Understand core reliability principles**

https://cloud.google.com/architecture/framework/reliability/principles

Key terminology

Service level indicator (SLI)

A service level indicator (SLI) is a carefully defined quantitative measure of some aspect of the level of service that is being provided. It is a metric, not a target.

Service level objective (SLO)

A service level objective (SLO) specifies a target level for the reliability of your service. 


Service level agreement (SLA)

A service level agreement (SLA) is an explicit or implicit contract with your users that includes consequences if you meet, or miss, the SLOs they contain.

Reliability is defined by the user

For user-facing workloads, measure the user experience. The user must be happy with how your service performs. For example, query the success ratio of user requests, not just server metrics like CPU usage.

For batch and streaming workloads, you might need to measure key performance indicators (KPIs), such as rows scanned per time window. This KPI might help ensure a quarterly report finishes on time, as opposed to server metrics such as disk usage.

Define your reliability goals

The high-level considerations for this section of the Architecture Framework include the following areas:

Choose appropriate SLIs.

Set SLOs based on the user experience.

Iteratively improve SLOs.

Use strict internal SLOs.

Use error budgets to manage development velocity.

Design for scale and high availability

The high-level considerations for this section of the Architecture Framework include the following areas:

Create redundancy for higher availability.

Design a multi-region architecture for disaster recovery.

Eliminate scalability bottlenecks.

Degrade service levels gracefully when overloaded.

Prevent and mitigate traffic spikes.

Sanitize and validate inputs.

Design API calls and operational commands to be retryable.

For robustness, decouple parts of the system to contain the area of impact of failures, 
and architect for defined degradation and downtime of parts.


Performance and cost optimization

https://cloud.google.com/architecture/framework/performance-cost-optimization



Each principle section provides details on strategies, best practices, design questions, recommendations, key Google Cloud services, and links to resources.


