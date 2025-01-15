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
