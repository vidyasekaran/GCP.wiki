
**Authentication overview**

This page provides an overview of authentication in Google Cloud's platform for application developers. It describes principals, application credentials, and various ways to authenticate calls to Google Cloud APIs.

https://cloud.google.com/docs/authentication


**Authenticating as an end user**

https://cloud.google.com/docs/authentication/end-user


**Authenticating as a service account** 

https://cloud.google.com/docs/authentication/production


**How can I add authentication and identity management to my own app?**

https://youtu.be/OkqRTNluXOg

Select and enable "Identity Platform" (add google grade identity and access management to your applications and services)

You can add many providers here.

Settings ( can enable and monitor user activity logging)

Identity provider app shows UI which has provision to use signing using SAML / ODC / Github/Email/ google

Go to providers and click on application setup where you have code snippet to be used in our code to be configured. Add this javascript code to index.html

If u choose email as provider once you click login you get the token needed to use this token to backend your get authenticated.

For tutorial and reference

https://cloud.google.com/identity-platform/docs
