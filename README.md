# Google Cloud IoT Pipeline: MQTT & HTTP Ingestion into BigQuery

A small end-to-end data ingestion project on **Google Cloud Platform**. A simulated IoT device sends sensor readings (temperature, humidity, pressure) to the cloud through two different paths, and every reading ends up stored in **BigQuery**, ready for analysis.

> Academic project developed as part of the Master's in Computer Engineering (Data Engineering and Data Science) at the **Universidad de Málaga (UMA)**.

---

## Architecture

```
                    ┌──────────────────────────────┐
                    │   Simulated IoT device       │
                    │   (Python scripts)           │
                    └───────┬──────────────┬───────┘
                            │ HTTP POST    │ MQTT publish
                            │ (JSON)       │ topic: device1/data
                            ▼              ▼
              ┌────────────────────┐   ┌────────────────────────────┐
              │  Cloud Functions   │   │  Compute Engine VM         │
              │  (HTTP trigger,    │   │  Mosquitto MQTT broker     │
              │   Python 3.10)     │   │  + Python subscriber       │
              └─────────┬──────────┘   └─────────────┬──────────────┘
                        │ insert_rows                │ insert_rows
                        └──────────────┬─────────────┘
                                       ▼
                             ┌───────────────────┐
                             │     BigQuery      │
                             │  dataset.mytable  │
                             └───────────────────┘
```

Two ingestion paths are implemented:

1. **HTTP path (serverless):** a Python script sends JSON over HTTP to a Cloud Function, which inserts the row into BigQuery.
2. **MQTT path (streaming):** a publisher sends messages to a Mosquitto broker running on a Compute Engine VM. A Python subscriber on the VM listens to the topic and inserts each message into BigQuery.

## GCP services used

| Service | Role in the project |
|---|---|
| **BigQuery** | Dataset and table that store the sensor readings |
| **Cloud Functions (2nd gen)** | Serverless HTTP endpoint that receives JSON and writes to BigQuery |
| **Compute Engine** | VM hosting the Mosquitto MQTT broker and the subscriber script |
| **VPC firewall & static external IP** | Network access to the broker (ports 1880–1883 and 8000) |

**Other tools:** Python, `paho-mqtt`, `google-cloud-bigquery`, `requests`, Mosquitto, VS Code.

## BigQuery table schema

| Field | Type | Mode |
|---|---|---|
| `temperature` | FLOAT | REQUIRED |
| `humidity` | FLOAT | REQUIRED |
| `pressure` | FLOAT | REQUIRED |
| `when` | DATETIME | REQUIRED |

## Repository structure

```
.
├── cloud_function/
│   ├── main.py                       # Cloud Function (entry point: hello_http)
│   └── requirements.txt
├── http_cloud_function.py            # Client that sends HTTP POST requests
├── mqtt_publisher_bigquery.py        # MQTT publisher (runs on the device)
├── mqtt_subscriber_bigquery.py       # MQTT subscriber (runs on the VM)
├── docs/
│   └── Google_Cloud_IOT_report.pdf   # Full report with screenshots
└── README.md
```

## How it works

### 1. BigQuery dataset and table
Create a dataset (`dataset`) and a table (`mytable`) with the schema above.

### 2. HTTP path: Cloud Function
- Runtime: Python 3.10, 2nd gen, HTTP trigger, region `europe-west1`, 256 MiB.
- Entry point: `hello_http`.
- The function reads the JSON body, adds a `when` timestamp (`datetime.now()`), and inserts the row with `client.insert_rows(table, rows_to_insert)`.

`http_cloud_function.py` generates random readings (temperature 25–30, humidity 50–100, pressure 900–1100) and sends one POST request every `period` seconds (10 s by default). The function URL is set in `FUNCTION_URL`.

### 3. MQTT path: broker and subscriber
- A Compute Engine VM runs **Mosquitto**.
- A firewall rule allows inbound TCP traffic on ports `1880-1883` and `8000`, and the VM uses a static external IP.
- `mqtt_subscriber_bigquery.py` runs on the VM, subscribes to the topic `device1/data`, parses each JSON message and inserts it into BigQuery.
- `mqtt_publisher_bigquery.py` runs on the device and publishes simulated readings. It also listens on a `command` topic, so the publishing period can be changed remotely by sending `{"period": <seconds>}`.

### Message format

```json
{"temperature": 26, "humidity": 85, "pressure": 1004, "when": "2024-04-28 19:33:08.322347"}
```

## Setup and usage

> Replace the placeholders (`YOUR_PROJECT`, `YOUR_BROKER_IP`, etc.) with your own values. Never commit credentials or service account keys.

**Prerequisites**
- A GCP project with billing enabled and the BigQuery, Cloud Functions and Compute Engine APIs activated
- Python 3.10+
- `gcloud` CLI authenticated (`gcloud auth application-default login`)

**1. Create the BigQuery dataset and table**
```bash
bq mk --dataset YOUR_PROJECT:dataset
bq mk --table YOUR_PROJECT:dataset.mytable \
  temperature:FLOAT,humidity:FLOAT,pressure:FLOAT,when:DATETIME
```

**2. Deploy the Cloud Function**
```bash
gcloud functions deploy function-1 \
  --gen2 --runtime=python310 --region=europe-west1 \
  --source=./cloud_function --entry-point=hello_http \
  --trigger-http --allow-unauthenticated
```

**3. Send data over HTTP**
```bash
pip install requests
# Set FUNCTION_URL in http_cloud_function.py, then:
python http_cloud_function.py
```

**4. Set up the MQTT broker (on the VM)**
```bash
sudo apt update && sudo apt install -y mosquitto mosquitto-clients
python3 -m venv myenv && source myenv/bin/activate
pip install paho-mqtt google-cloud-bigquery
python mqtt_subscriber_bigquery.py
```

**5. Publish data from the device**
```bash
pip install paho-mqtt
# Set MQTT_HOSTNAME / MQTT_PORT in mqtt_publisher_bigquery.py, then:
python mqtt_publisher_bigquery.py
```

**6. Check the results**
```sql
SELECT * FROM `YOUR_PROJECT.dataset.mytable` ORDER BY `when` DESC LIMIT 20;
```

## Results

The pipeline was tested end to end: both the HTTP requests (status `200`) and the MQTT messages were stored in BigQuery with no insertion errors (hundreds of rows). Screenshots are available in the [full report](docs/Google_Cloud_IOT_report.pdf).

## Limitations and possible improvements

This was a learning project, so some choices are deliberately simple. For a production setup I would:

- Replace the self-managed broker with **Cloud Pub/Sub**, and add **Dataflow** for streaming transformations, to get a fully managed and scalable pipeline.
- Remove the single point of failure that the broker VM represents.
- **Partition** the BigQuery table by date and add data validation and dead-letter handling for failed inserts.
- Secure the MQTT broker with **TLS and authentication**, and restrict firewall rules to known IP ranges.
- Protect the HTTP endpoint with authentication (IAM) instead of leaving it public.
- Orchestrate batch workloads with **Airflow (Cloud Composer)**.
- Manage the infrastructure as code with **Terraform**.

## Author

**Brahim Er Rahmaouy**
Data Scientist | Data Engineer | Machine Learning
[LinkedIn](https://www.linkedin.com/) · brahim.errahmaouy15@gmail.com
