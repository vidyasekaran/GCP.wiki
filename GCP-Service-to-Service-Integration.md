
Which GCP Service integrate with other service and how?




***
      Source            |      Destination    |   Integration Method
***

      AppEngine                CloudLogging       For example, apps running on App Engine automatically 
                                                  log the details of each request and response to 
                                                  Cloud Logging. You can also write custom logging 
                                                  messages to stdout and stderr, which Cloud Logging 
                                                  automatically collects and displays in the Logs Viewer.
***

     ComputeEngine/GKE        CloudLogging        Cloud Logging provides a logging agent, based on fluentd, 
                                                  that you can run on virtual machine (VM) instances hosted 
                                                  on Compute Engine as well as container clusters managed 
                                                  by GKE. The agent streams log data from common 
                                                  third-party apps and system software to Cloud Logging.

***


      Cloud Storage     |      BigQuery       |   An app outputs batch CSV files 
                                                  to the object store of Cloud Storage.       
                                                  From there, the import function 
                                                  of BigQuery, an analytics data warehouse, 
                                                  can pull the data in for analysis and querying.
***
* https://cloud.google.com/architecture/data-lifecycle-cloud-platform
* https://cloud.google.com/bigquery
***







**Migrating From On-Prem to GCP: Storage (Cloud Store, Database, VMs (Velostrata), **

https://bluemedora.com/migrating-from-on-prem-to-gcp-storage/

Decision as to which service to use for storage

https://cloud.google.com/architecture/data-lifecycle-cloud-platform

