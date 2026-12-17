# S3 to Snowflake with Snowpipe Auto-Ingest: event-driven loading, step by step

**Load every new JSON file from Amazon S3 into Snowflake about a minute after it lands, with no one running COPY.** Storage integration (no keys), external stage, Snowpipe with `AUTO_INGEST`, S3 event notifications, five failure tests and a monitoring pack.

[![Watch the build on YouTube](https://img.youtube.com/vi/y021hdT58LU/maxresdefault.jpg)](https://youtu.be/y021hdT58LU)

▶️ **Video walkthrough:** [S3 to Snowflake Snowpipe Ingestion: Build it in minutes](https://youtu.be/y021hdT58LU)

---

## What this project does

A seismic network drops small JSON Lines files of earthquake events (USGS format) into S3 every few minutes. This project gets each file into a Snowflake bronze table automatically:

- Snowflake reads S3 through a **storage integration** and an IAM role. No AWS keys are stored in Snowflake.
- An **S3 event notification** tells Snowpipe about every new `.jsonl` file, and the pipe's `COPY` loads it.
- Each row keeps lineage: source file, line number, when the file landed in S3, and when Snowpipe loaded it.
- Tests show what Snowpipe does with duplicates, a broken file, a file in the wrong folder, and a paused pipe.
- `05_monitoring.sql` gives you five checks: health, failures, latency, completeness and cost.

## Architecture

```mermaid
flowchart TB
    L["loader/land_files.py<br/>(plays the source system)"] -->|put_object| S3[("S3 bucket<br/>earthquakes/incoming/*.jsonl")]
    S3 -->|ObjectCreated event| Q[/"Snowflake-owned SQS queue"/]
    Q --> P["Snowpipe<br/>USGS_EARTHQUAKE_PIPE<br/>AUTO_INGEST = TRUE"]
    I["Storage integration<br/>S3_EARTHQUAKE_INT"] -. "sts:AssumeRole<br/>(external ID)" .-> R["IAM role<br/>SnowflakeEarthquakeIngestionRole"]
    R -. read-only .-> S3
    ST["Stage USGS_S3_STAGE"] --- I
    P -->|COPY INTO| B[("BRONZE.EARTHQUAKES_RAW<br/>VARIANT + lineage")]
    ST --> P
    B --> V[["View EARTHQUAKES_LATEST<br/>one row per event"]]
```

## Prerequisites

- A Snowflake account with `ACCOUNTADMIN` (to create the storage integration) in an **AWS region**.
- An AWS account where you can create an S3 bucket, IAM policies, a role and a user. Use the same region as Snowflake.
- Python 3.9+, `boto3` and the [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) to land files. (Or upload in the S3 console.)

## Setup and run order

```bash
git clone https://github.com/deept-agl/s3_automated_snowpipe_ingestion_snowflake.git
cd s3_automated_snowpipe_ingestion_snowflake
python -m pip install boto3
```

The Snowflake scripts and the AWS console steps take turns. Follow this order exactly. [`aws/AWS_SETUP.md`](aws/AWS_SETUP.md) has every click for the AWS parts.

| # | Where | Step | What happens |
|---|---|---|---|
| 1 | Snowflake | `00_setup.sql` | Creates role `EARTHQUAKE_ENGINEER`, warehouse `WH_EARTHQUAKE_INGEST` (XSMALL), database `EARTHQUAKE_DB`, schema `BRONZE`, table `EARTHQUAKES_RAW` and a JSON file format. |
| 2 | AWS | Part A | Bucket with `earthquakes/incoming/`, a read-only policy and the IAM role. Copy the role ARN. |
| 3 | Snowflake | `01_storage_integration.sql` | Paste the role ARN and bucket name. Creates `S3_EARTHQUAKE_INT` and prints `STORAGE_AWS_IAM_USER_ARN` and `STORAGE_AWS_EXTERNAL_ID`. |
| 4 | AWS | Part B | Paste those two values into the role's trust policy. |
| 5 | Snowflake | `02_stage.sql` | Creates the stage and runs `LIST` as the handshake test. Also shows the trap: `CREATE OR REPLACE` on the integration gives it a new external ID and breaks the trust. |
| 6 | Snowflake | `03_pipe.sql` | Creates the pipe (`ON_ERROR = SKIP_FILE`) and prints the `notification_channel` queue ARN. |
| 7 | AWS | Part C | S3 event notification on prefix `earthquakes/incoming/`, suffix `.jsonl`, sent to that queue. |
| 8 | AWS | Part D | An upload-only IAM user and the `snowpipe-uploader` CLI profile for your laptop. |
| 9 | Snowflake + CLI | `04_test_loads.sql` | Six tests. Land each file with `loader/land_files.py` (commands are in the script comments), then run the matching query. |
| 10 | Snowflake | `05_monitoring.sql` | Health, failed files, seconds from landing to load, files the pipe never saw, and Snowpipe credits. |
| 11 | Both | `06_cleanup.sql` + AWS cleanup | Drops everything. |

**Placeholders to replace:** `<AWS_ACCOUNT_ID>` and `<YOUR_BUCKET_NAME>` in `01`, `02` and the JSON policies in `aws/`. No secrets go in this repo: the uploader's access key lives only in your local AWS CLI profile.

### Landing files

Run from the repo root:

```bash
# Test 1: happy path
python loader/land_files.py --bucket <YOUR_BUCKET_NAME> sample_files/01_initial_earthquakes.jsonl

# Keep landing a new file of 5 made-up earthquakes every 30 seconds
python loader/land_files.py --bucket <YOUR_BUCKET_NAME> --stream --every 30
```

All options are in [`loader/README.md`](loader/README.md).

## Expected output

| Test | File | Result |
|---|---|---|
| 1. Happy path | `01_initial_earthquakes.jsonl` | 3 rows about a minute later |
| 2. Wrong folder | `03_...` into `earthquakes/wrong-prefix/` | Nothing loads (still 3) |
| 3. Same events, new file | `02_duplicate_snapshot.jsonl` | 6 raw rows, 4 distinct events. `EARTHQUAKES_LATEST` shows 4. Snowpipe tracks files, not rows. |
| 4. Broken file | `04_invalid_json.jsonl` | Whole file skipped, `Load failed` in `COPY_HISTORY` |
| 5. Pause, land, resume | `03_recovery_earthquakes.jsonl` | Nothing while paused, 1 row after resume |
| 6. Streaming | generated `quakes_<timestamp>.jsonl` | One new file of 5 rows per batch |

Final check: `01 → 3`, `02 → 3`, `03 → 1` rows by source file.

## Troubleshooting

| You see | Usually means |
|---|---|
| `LIST` error about the role or `AssumeRole` | The trust policy principal or external ID doesn't match `DESC INTEGRATION`. Was the integration replaced? Redo AWS Part B. |
| `LIST` says Access Denied | Wrong bucket or prefix in the read policy, or the stage URL isn't inside `STORAGE_ALLOWED_LOCATIONS`. |
| `LIST` works but files never load | Event notification missing, wrong prefix/suffix, or wrong queue ARN. Check `SYSTEM$PIPE_STATUS`. |
| "Configuration overlaps" when saving the notification | Another notification on the bucket covers the same prefix. |
| A file landed before the notification existed | `ALTER PIPE USGS_EARTHQUAKE_PIPE REFRESH;` (looks back 7 days). |
| `land_files.py` fails with credentials errors | Run `aws configure --profile snowpipe-uploader` (AWS Part D). |

Never `CREATE OR REPLACE` a live pipe: the new pipe has no load history, so a refresh could load old files again.

## Cleanup

1. Run `06_cleanup.sql`. It drops the pipe first, then the schema, database, warehouse, storage integration and role.
2. In AWS (see the Cleanup section of [`aws/AWS_SETUP.md`](aws/AWS_SETUP.md)): delete the event notification, the files, the bucket, the IAM role and policy, and the uploader user's access key.

## What you'll learn

- Storage integrations and the STS external-ID handshake, and why you never replace a trusted integration
- Snowpipe auto-ingest with S3 event notifications
- `ON_ERROR = SKIP_FILE` vs `CONTINUE`, and keeping bronze raw
- File-level deduplication and why duplicates still reach bronze
- Monitoring a pipe with `SYSTEM$PIPE_STATUS`, `COPY_HISTORY`, `VALIDATE_PIPE_LOAD` and `PIPE_USAGE_HISTORY`

## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
