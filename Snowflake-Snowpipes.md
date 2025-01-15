# Event Driven Pipelines

The major alternative to Time-Driven Pipelines are Event-Driven Pipelines and they are made possible by a Snowflake object called a Snowpipe.

## Cloud-based services
Modern data pipelines depend on cloud-based services offered by major cloud providers like Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP). 

Creating an Event-Driven Pipeline in Snowflake depends on 3 types of services created and managed by the cloud providers.  See next diagram.
* Storage
* Publish & Subscribe notification service
* Message service

![image](https://github.com/user-attachments/assets/3d33084c-1706-46fd-ad48-751091e0b3aa)

### STORAGE

* AWS - S3 Buckets
* Azure - Blob Storage
* GCP - GCS Buckets

### PUBLISH & SUBSCRIBE NOTIFICATION SERVICES (Hub & Spoke)

* AWS - Simple Notification Services (SNS)
* Azure - Azure Web PubSub and Azure Event Hub
* GCP - Cloud Pub/Sub

### MESSAGE QUEUING  (Linear Messaging)

* AWS - Simple Queue Services (SQS)
* Azure - Azure Storage Queues and Azure Service Bus Queues
* GCP - Cloud Tasks

## Spoke patterns
Publish and Subscribe services are based on a Hub and Spoke pattern. The HUB is a central controller that manages the receiving and sending of messages. The SPOKES are the solutions and services that either send or receive notifications from the HUB. 

If a SPOKE is a PUBLISHER, that means they send messages to the HUB. If a SPOKE is a SUBSCRIBER, that means they receive messages from the HUB. A SPOKE can be both a publisher and a subscriber. 

![image](https://github.com/user-attachments/assets/0cdc028a-901d-4fb7-b4b3-132abd68f60b)

With messages flowing into and out of a Pub/Sub service from so many places, it could get confusing, fast. So Pub/Sub services have EVENT NOTIFICATIONS and TOPICS. A topic is a collection of event types. A SPOKE publishes NOTIFICATIONS to a TOPIC and subscribes to a TOPIC, which is a stream of NOTIFICATIONS. 

![image](https://github.com/user-attachments/assets/349656e3-fe51-4293-ba6a-e5ec6431eef3)

