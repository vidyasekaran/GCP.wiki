am taking notes from below links for case studies in an intention to provide solutions

https://cloud.google.com/certification/guides/professional-cloud-architect/
https://services.google.com/fh/files/blogs/master_case_study_ehr_healthcare.pdf


EHR HealthCare - Provides electronic health record software to the medical industry. Its a SAS to multinational medical offices, hospitals etc.

Solution Concept - They need to scale their environment, adapt DR recovery plan, and roll out continuous deployment capabilities to update
their software at a fast pace. 

Existing Technical Environment - 

1. Currently hosted in multiple colocation facilities. 
2. Customer facing apps are web based containerized to run in GCK in multiple clusters.
3. Data is stored in MYSQL, MYSQL Server, Redis and MongoDB.
4. EHR is hosting multiple legacy interfaces with insurance providers on prem. No plan to upgrade to new system now. 
5. Users are managed in MS Active Directory and monitoring done via opensource tools.

Business Requirement

1. On-board new insurance providers as quickly as possible.
2. Provide minimum 99.9% availability for all customer facing systems.
3. Provide centralized visibility and proactive action on system performance and usage. 
4. Increase ability to provide insights into healthcare trends.
5. Reduce latency to all customers.
6. Maintain Regulatory compliance.
7. Decrease infra admin cost.
8. Make predictions and generate report on industry trends based on provider data.

Technical Requirements

1. Maintain Legacy interface with insurance providers with connectivity to on prem systems and cloud providers.
2. Provide consistent way to manage customer facing apps that are container based. 
3. Provide Secure and high performance connection between on prem and gcp cloud.
4. Provide consistent logging, log retention, monitoring and alerting capabilities.
5. Maintain and manage multiple container based environments.
6. Dynamically scale and provision new environments
7. Create interfaces to ingest and process data from new providers.

Executive statement

Their on prem worked well for years but major investment and training team on distinctly different systems, managing 
similar but separate environments, and responding to outages have been result of misconfigured systems, inadequate 
capacity to manage spikes in traffic, and inconsistent monitoring practices. they want to use GCP to leverage
scalability, resilient platform that can span multiple environments and provide consistent stable user experience
that positions for future growth.


Solution
--------

Let me start from technical requirement first 

1. Maintain Legacy interface with insurance providers with connectivity to on prem systems and cloud providers.

--> Its a hybrid architecture having systems and platforms in on prem and also in GCP. We can have Cloud Interconnect with backup connectivity
between  onprem and GCP.

2. Provide consistent way to manage customer facing apps that are container based. 

--> We can use Cloud Run 

Refer : https://repository-images.githubusercontent.com/222889627/468d8800-0b93-11ea-8c42-c8c137f589b0




 
