
https://cloud.google.com/architecture/building-a-streaming-video-analytics-pipeline?hl=en

Creating a Pub/Sub notification for Cloud Storage
-------------------------------------------------

**How do you send the files uploaded to DataStore to PubSub Subscribers?**

You create a pub/sub topic "gcs-notification-topic" and create a subscription "gcs-notification-subscription" for 
that topic "gcs-notification-topic" and then you create a Pub/Sub notification for the bucket. The system sends 
a Pub/Sub message to the topic ("gcs-notification-topic") that you created every time you upload a file to the bucket.

export REGION=us-central1

export GCS_NOTIFICATION_TOPIC="gcs-notification-topic"

export GCS_NOTIFICATION_SUBSCRIPTION="gcs-notification-subscription"


export PROJECT=$(gcloud config get-value project)

export VIDEO_CLIPS_BUCKET=${PROJECT}_videos

In Cloud Shell, create a Pub/Sub topic:

gcloud pubsub topics create ${GCS_NOTIFICATION_TOPIC}

**Create a Pub/Sub subscription for the topic:**

gcloud pubsub subscriptions create ${GCS_NOTIFICATION_SUBSCRIPTION} --topic=${GCS_NOTIFICATION_TOPIC}

**Create a bucket to store the input video clips:**

gsutil mb -c standard -l ${REGION} gs://${VIDEO_CLIPS_BUCKET}

**Create a Pub/Sub notification for the bucket:**

gsutil notification create -t ${GCS_NOTIFICATION_TOPIC} -f json gs://${VIDEO_CLIPS_BUCKET}

Now that you have configured notifications, the system sends a Pub/Sub message to the topic that you created every time you upload a file to the bucket.
