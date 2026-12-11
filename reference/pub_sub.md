# GPSLogger to BigQuery Pipeline Setup Guide

This guide builds the complete pipeline from scratch with zero skipped steps:

`GPSLogger -> Cloud Run (Webhook) -> Pub/Sub -> BigQuery (health_stats.gps_stream)`

## Prerequisites & Variables

Open Google Cloud Shell (the `>_` terminal icon in the top-right bar of the Google Cloud Console) or your local terminal with the `gcloud` CLI installed.

Run these commands first to set your project variables so every command below can be copied and pasted verbatim:

```bash
export PROJECT_ID=$(gcloud config get-value project)
export PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format="value(projectNumber)")
export REGION="us-central1"
export WEBHOOK_SECRET="choose-a-strong-password-here"
```

> Verify `echo $PROJECT_ID` prints your actual GCP project ID before continuing. If it is blank, run `gcloud config set project YOUR_ACTUAL_PROJECT_ID` and re-run the four exports above.

## Step 1: Enable Required Google Cloud APIs

Cloud Run, Pub/Sub, Cloud Build (needed to package your Python code), and BigQuery must be enabled on your project:

```bash
gcloud services enable \
  run.googleapis.com \
  pubsub.googleapis.com \
  bigquery.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com
```

## Step 2: Create the BigQuery Table

Create the `gps_stream` table inside your existing `health_stats` dataset (and create the dataset if it doesn't exist yet):

```bash
bq mk --dataset --location=US ${PROJECT_ID}:health_stats 2>/dev/null || true

bq query --use_legacy_sql=false "
CREATE TABLE IF NOT EXISTS \`${PROJECT_ID}.health_stats.gps_stream\` (
  recorded_at TIMESTAMP,
  latitude FLOAT64,
  longitude FLOAT64,
  speed FLOAT64,
  altitude FLOAT64,
  accuracy FLOAT64,
  battery FLOAT64,
  activity STRING
);"
```

## Step 3: Grant BigQuery Permissions to Pub/Sub

When Pub/Sub writes directly into BigQuery, Google Cloud uses an internal service agent (`service-<PROJECT_NUMBER>@gcp-sa-pubsub.iam.gserviceaccount.com`). Grant it permission to write data and read table schemas:

```bash
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-pubsub.iam.gserviceaccount.com" \
  --role="roles/bigquery.dataEditor"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:service-${PROJECT_NUMBER}@gcp-sa-pubsub.iam.gserviceaccount.com" \
  --role="roles/bigquery.metadataViewer"
```

## Step 4: Create the Pub/Sub Topic and BigQuery Subscription

Create the `gps-telemetry` topic and attach a subscription that automatically maps incoming JSON keys to your `gps_stream` table columns:

```bash
gcloud pubsub topics create gps-telemetry

gcloud pubsub subscriptions create gps-to-bigquery-sub \
  --topic=gps-telemetry \
  --bigquery-table=${PROJECT_ID}:health_stats.gps_stream \
  --use-table-schema
```

## Step 5: Create and Deploy the Cloud Run Webhook Receiver

Create a clean directory containing the Python receiver and its dependencies:

```bash
mkdir -p ~/gps-webhook && cd ~/gps-webhook

cat << 'EOF' > main.py
import os
import json
from flask import Flask, request, abort
from google.cloud import pubsub_v1

app = Flask(__name__)
publisher = pubsub_v1.PublisherClient()
topic_path = publisher.topic_path(os.environ["PROJECT_ID"], "gps-telemetry")
SECRET = os.environ["WEBHOOK_SECRET"]

@app.route("/gps", methods=["POST"])
def receive_gps():
    if request.headers.get("X-Webhook-Secret") != SECRET:
        abort(401)

    raw = request.get_json(force=True)
    payload = {
        "recorded_at": raw.get("time"),
        "latitude": float(raw["lat"]),
        "longitude": float(raw["lon"]),
        "speed": float(raw.get("spd") or 0),
        "altitude": float(raw.get("alt") or 0),
        "accuracy": float(raw.get("acc") or 0),
        "battery": float(raw.get("batt") or 0),
        "activity": str(raw.get("act") or "UNKNOWN")
    }
    publisher.publish(topic_path, json.dumps(payload).encode("utf-8")).result()
    return ("", 204)

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))
EOF

cat << 'EOF' > requirements.txt
flask==3.0.3
gunicorn==22.0.0
google-cloud-pubsub==2.23.0
EOF
```

Now deploy it to Cloud Run. When prompted to create an Artifact Registry repository (`Allow unauthenticated invocations` or Docker repository), press `Y`:

```bash
gcloud run deploy gps-webhook \
  --source . \
  --region $REGION \
  --allow-unauthenticated \
  --set-env-vars PROJECT_ID=$PROJECT_ID,WEBHOOK_SECRET=$WEBHOOK_SECRET
```

Retrieve and print your exact webhook URL:

```bash
SERVICE_URL=$(gcloud run services describe gps-webhook --region $REGION --format="value(status.url)")
echo "Your GPSLogger URL is: ${SERVICE_URL}/gps"
```

## Step 6: Test the Pipeline End-to-End Before Touching Your Phone

Send a simulated GPS point to your new Cloud Run URL:

```bash
curl -i -X POST "${SERVICE_URL}/gps" \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: ${WEBHOOK_SECRET}" \
  -d '{
    "time": "2026-11-26T07:30:00Z",
    "lat": 37.7749,
    "lon": -122.4194,
    "spd": 1.4,
    "alt": 15.0,
    "acc": 5.0,
    "batt": 88.0,
    "act": "WALKING"
  }'
```

* **Expected HTTP output:** `HTTP/2 204` (No Content).
* **Verify in BigQuery** (wait ~5 seconds for the stream buffer to flush):

```bash
bq query --use_legacy_sql=false \
  "SELECT * FROM \`${PROJECT_ID}.health_stats.gps_stream\` ORDER BY recorded_at DESC LIMIT 5;"
```

You should see your test coordinates (`37.7749, -122.4194`) in the table.

## Step 7: Configure GPSLogger on Your Phone

Open GPSLogger on Android and go to **Logging details** -> **Log to custom URL**:

1. **Log to custom URL:** Toggle `On`
2. **URL:** Paste the exact `${SERVICE_URL}/gps` printed at the end of Step 5 (e.g., `[https://gps-webhook-xxxx-uc.a.run.app/gps](https://gps-webhook-xxxx-uc.a.run.app/gps)`)
3. **HTTP Method:** `POST`
4. **HTTP Headers:**
   ```text
   Content-Type: application/json
   X-Webhook-Secret: choose-a-strong-password-here
   ```
   *(Replace `choose-a-strong-password-here` with the exact `WEBHOOK_SECRET` you set in the prerequisites.)*
5. **HTTP Body:**
   ```json
   {
     "time": "%TIME",
     "lat": "%LAT",
     "lon": "%LON",
     "spd": "%SPD",
     "alt": "%ALT",
     "acc": "%ACC",
     "batt": "%BATT",
     "act": "%ACT"
   }
   ```

Tap **Start Logging** on the main GPSLogger screen (or tap **Log once** to send a single live point immediately) and re-run the `bq query` from Step 6 to watch your live phone location appear in BigQuery.
