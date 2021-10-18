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
5. 

