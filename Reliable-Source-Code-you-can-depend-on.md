
https://medium.com/bb-tutorials-and-thoughts/gcp-how-to-subscribe-and-send-pubsub-messages-in-spring-boot-app-b27e2e8863e3

You can perform below 2 labs using above..

Lab : Create a CloudStorage bucket - set notification on a topic so that object created in cloudstorage publish it to a pubsub topic
Lab : How To Subscribe and Send PubSub Messages to another topic in Spring Boot App

We have cloud storage and there is a subscription created on the Bucket folder. As soon as we put any file in the cloud storage the message is sent to the Subscription and the Spring Boot receives the details and does some processing and sends these details as a message to another topic.
