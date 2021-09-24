https://cloud.google.com/blog/products/cloud-migration/new-google-cloud-architecture-framework-guide


**Google cloud architecture framework overview**

https://cloud.google.com/architecture/

# Overview 

## Principles of system design

https://cloud.google.com/architecture/framework/design-considerations

This Google Cloud architecture framework helps you evaluate the advantages and disadvantages of design choices and provides guidance on how to optimize, secure, and tune services while controlling the cost of deployment. The framework describes a foundation for building and improving your deployments using 4 principles:

### Operational excellence

### Security, privacy, and compliance

### Reliability

### Performance and cost optimization

Each principle section provides details on strategies, best practices, design questions, recommendations, key Google Cloud services, and links to resources.


# Google Cloud system design considerations 

* Geographic zones and regions

* Resource management

* Identity and access management

In IAM, you grant access to members. Members can be of the following types.

Google account

Service account

Google group

Google Workspace domain

Cloud Identity domain

### Authorization

When an authenticated member attempts to access a resource, IAM checks the resource's IAM policy to determine whether the action is allowed. The entities and concepts involved in the authorization process are described below.

**Resources**

You can grant access to users for a Google Cloud resource. Some examples of resources are projects, Compute Engine instances, Cloud Storage buckets, and so on. 

**Permissions**

Permissions determine what operations are allowed on a resource. In the IAM world, permissions are represented in the form of service.resource.verb. You don't assign permissions to users directly. Instead, you assign them a role that contains one or more permissions.

**Roles**

A role is a collection of permissions. When you grant a role to a user, you grant them all the permissions that the role contains. There are three kinds of roles in IAM:

Basic roles. Owner, Editor, and Viewer.

Predefined roles. Predefined roles are IAM roles that give finer-grained access control than basic roles.

Custom roles. Roles that you create to tailor permissions to the needs of your organization when predefined roles don't meet your needs.

**IAM policies**

You can grant roles to users by creating an IAM policy, which is a collection of statements that define who has what type of access. A policy is attached to a resource and is used to enforce access control whenever that resource is accessed. An IAM policy is represented by the IAM policy object.

**Policy hierarchy**

You can set an IAM policy at any level in the resource hierarchy: organization, folder, project, or the resource level.

Resources inherit the policies of their parent resource. Set a policy at the organization level to have it automatically inherited by all its children folders and projects. Set a policy at the project level to have it inherited by all the project's child resources. The effective policy for a resource is the union of the policy set at that resource, and the policy inherited from higher up in the hierarchy.

**Compute**

Most solutions use compute resources in some form, and the selection of compute for your application needs is critical. On Google Cloud, compute is offered as Compute Engine, App Engine, Google Kubernetes Engine (GKE), Cloud Functions, and Cloud Run. You should evaluate your application demands and then choose one of the following compute offerings.

**Choosing right compute **

https://cloud.google.com/blog/products/compute/choosing-the-right-compute-option-in-gcp-a-decision-tree

**Networking**

**Key services**

Virtual Private Cloud (VPC)

Cloud Load Balancing

Cloud CDN (Content Delivery Network) 

Cloud DNS

Cloud Interconnect

# Storage

https://cloud.google.com/blog/topics/developers-practitioners/map-storage-options-google-cloud


Cloud Storage 

Persistent Disk

Filestore

# Database

# Operational excellence

Operational excellence helps you build a foundation for another critical principle, reliability. 

Strategies

Use these strategies to achieve operational excellence.

Automate build, test, and deploy. Use continuous integration and continuous deployment (CI/CD) pipelines to build automated testing into your releases. Perform automated integration testing and deployment.

Monitor business objectives metrics. Define, measure, and alert on relevant business metrics.

Conduct disaster recovery testing. Don't wait for a disaster to strike. Instead, periodically verify that your disaster recovery procedures work, and test the processes regularly.

**Best practices**

Follow these practices to achieve operational excellence.

Increase software development and release velocity.

Monitor for system health and business health.

Plan and design for failures.

The following sections cover the best practices in detail.


Increase development and release velocity

Monitor system health and business health

Design for disaster recovery

# Google Cloud Architecture Framework: Reliability

https://cloud.google.com/architecture/framework/reliability


To run a reliable service, your architecture must include the following:

Measurable reliability goals, with deviations that you promptly correct.

Considerations for scalability, high availability, disaster recovery, and automated change management.

Components that self-heal where possible, and code that includes instrumentation for observability.

Operational procedures that run the service with minimal manual work and cognitive load on operators, and that let you rapidly mitigate failures.

# In this Architecture Framework category, you learn how to do the following:

### Reliability principles 

# Design and operational principles

To maximize system reliability, the following design and operational principles apply. Each of these principles is discussed in detail in the rest of the Architecture Framework reliability category.

Define your reliability goals
https://cloud.google.com/architecture/framework/reliability/define-goals

The high-level considerations for this section of the Architecture Framework include the following areas:

# Choose appropriate SLIs.

The type of service you run also determines what SLIs to monitor, as shown in the following examples.
Refer this for more detail : https://cloud.google.com/architecture/framework/reliability/define-goals

The following SLIs are typical in systems that serve data: Availability, Latency, Quality.

The following SLIs are typical in systems that Data processing systems: Coverage, Correctness, Freshness, Throughput.

The following SLIs are typical in systems that Storage systems: Durability, Throughput and latency are also common SLIs for storage systems.

# Choose SLIs and set SLOs based on the user experience

If possible, instrument the mobile or web client.

If that's not possible, instrument the load balancer.

A measure of reliability at the server should be the last option.

If you can't measure the customer experience and define goals around it, you can run a competitive benchmark analysis. If there's no comparable competition, measure the customer experience, even if you can't define goals yet.

# Iteratively improve SLOs

SLOs shouldn't be set in stone. Revisit SLOs quarterly, or at least annually, and confirm that they continue to accurately reflect user happiness and correlate well with service outages. Make sure that they cover current business needs and new critical user journeys. Revise and augment your SLOs as needed after these periodic reviews.

Iteratively improve SLOs.

Use strict internal SLOs.

Use error budgets to manage development velocity.

# Build observability into your infrastructure and applications 

Observability includes monitoring, logging, tracing, profiling, debugging, and similar systems.

# Design for scale and high availability 