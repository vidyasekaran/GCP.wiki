
https://medium.com/bb-tutorials-and-thoughts/gcp-how-to-subscribe-and-send-pubsub-messages-in-spring-boot-app-b27e2e8863e3

Flow : File uploaded to cloudstorage bucket is notified to a topic and springboot app consumes the object and publish it to another topic.


You can perform below 2 labs using above..

git source : git clone https://github.com/bbachi/spring-boot-gcp-pubsub.git

Learn - 

1. Create a topic and set notification on cloudstorage bucket

gsutil notification create -t vidya-practise2-topic -f json gs://vidya-practise2

2. listing notifications on the bucket

gsutil notification list gs://my-dummy-bucket

3. Write springboot app to consume object from a subscription.

### Lab : Create a CloudStorage bucket - set notification on a topic so that object created in cloudstorage publish it to a pubsub topic


### Lab : How To Subscribe and Send PubSub Messages to another topic in Spring Boot App

We have cloud storage and there is a subscription created on the Bucket folder. As soon as we put any file in the cloud storage the message is sent to the Subscription and the Spring Boot receives the details and does some processing and sends these details as a message to another topic.

### Maven commands to build and run

mvn clean install
mvn spring-boot:run
mvn -DskipTests=true clean install