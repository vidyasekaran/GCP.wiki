
GCP Compute when to use what compute services

                    **Compute Engine** ** GKE**          ** AppEngine**   **CloudFunctions**

                          **Highly Customizable**                  ** Highly Managed**
                   <-----------------------------------  ------------------------------------->

Google Compute Engine - Compute Engine is our most flexible computing product, and allows you the most freedom to configure and manage your VMs however you like.

If you're used to managing VMs and want a similar experience in the cloud, pick Compute Engine.

**App Engine** -  If you want to focus on your code and avoid the infrastructure pieces entirely, use App Engine.

**Cloud Functions** - Are you already looking at “serverless” or “Functions as a Service” solutions? Look no further than Cloud Functions. 
Also if you want to focus purely on code and build microservices that expose API endpoints for your applications use Cloud Functions.

GKE - Are you looking to build a container-based system? Do you require orchestration? 

What are all the different GCP Services we can use to provide a solution is the idea of this document?

Cloud Functions - Is a Server less service - Run code in response to events
 
URL : https://cloud.google.com/functions/  &   https://cloud.google.com/functions/docs/

UseCases - https://cloud.google.com/functions#section-6

Concepts :  

Events - Upload object to cloud storage
Triggers - Respond to event with a function call 
Functions - Take event data and perform action

Events are triggered from

Cloud Storage, 

Cloud pub/sub, 

HTTP Get,Post,delete,put, options

FireBase,

Cloud FireStore,

Stack Driver logging


**Cloud Run**  

https://cloud.google.com/run/docs/

Cloud Run is a managed compute platform that enables you to run containers that are invocable via requests or events. Cloud Run is serverless: it abstracts away all infrastructure management, so you can focus on what matters most — building great applications.


UseCases : https://cloud.google.com/run/docs/#use-cases


