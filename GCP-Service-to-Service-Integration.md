
Which GCP Service integrate with other service and how?




***
      Source Service                |      Destination Service             |   Integration Method
***

      Cloud Storage                 |      BigQuery                            An app outputs batch CSV files 
                                                                               to the object store of Cloud Storage.       
                                                                               From there, the import function 
                                                                               of BigQuery, an analytics data warehouse, 
                                                                               can pull the data in for analysis and querying.
***
Ref : https://cloud.google.com/architecture/data-lifecycle-cloud-platform
      https://cloud.google.com/bigquery
***







**Migrating From On-Prem to GCP: Storage (Cloud Store, Database, VMs (Velostrata), **

https://bluemedora.com/migrating-from-on-prem-to-gcp-storage/

Decision as to which service to use for storage

https://cloud.google.com/architecture/data-lifecycle-cloud-platform

