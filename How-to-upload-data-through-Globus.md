> ⚠️ **Draft / testing guide**
>
> This guide describes the new Globus-based data submission workflow for MorPhiC.
> It is currently shared for early testing and environment validation.
> The legacy morphic-util upload guide remains valid until this workflow is finalised.


# Globus Submission Flow

morphic-util now supports submitting datasets and uploading files directly to EMBL-EBI on-prem private storage via Globus.
This section describes the end-to-end user journey for the Globus-enabled test release.

* Expected version for testers: `morphic-util 1.0.5`
* This version is distributed via TestPyPI for initial DPC testing.

## Testing morphic-util (Globus-enabled branch)

This guide is for DPC users and collaborators testing the current Globus-enabled version of morphic-util.

It assumes:
* no prior local setup, and
* use of a clean Python environment (strongly recommended).

### Prerequisites

Users need:
* Python ≥ 3.10
* pip available
* Internet access
* A Globus account
(institutional login or ORCID-backed account both work)

Verify locally:
```shell script
python3 --version
pip --version
```
### Create a clean environment (strongly recommended)

⚠️ This step is important.
Testing has shown that existing virtual environments or globally installed packages can cause subtle issues.
```shell script
mkdir ~/morphic-test
cd ~/morphic-test
```
```shell script
python3 -m venv venv
source .venv/bin/activate
```

Verify:
```shell script
python -V
pip -V
```

You should now be inside a clean virtual environment.

### Install morphic-util

#### Option A — Install from GitHub branch (current reality) 
This is how internal users should install today:
```shell script
pip install git+https://github.com/ebi-ait/morphic-util.git@feature/globus-api-integration
```

#### Verify installation
```shell script
morphic-util --version
morphic-util --help
```
Expected:
* No traceback
* Version shown: 1.0.5
* Commands include:
`config-globus, globus-login, submit, submit-file, create, select, upload, list, delete, sync, …---`

## 1. Globus Submission Flow – Source Collection Setup

This guide explains how to identify and configure your **Globus source collection**, which is required for uploading files to **MorPhiC private storage** using Globus.

The setup described here is **one-time only**.

---

### What is a “source collection”?

A **source collection** is the Globus collection where your data already lives.

This may be:
- an **institutional HPC or shared server** (most common), or
- a **local machine or personal VM** (via Globus Connect Personal).

`morphic-util` requires the **collection UUID** so it can instruct Globus to transfer files from your location to the MorPhiC private storage.

---

### Choose the correct setup path

#### Use **Option A** if:
- your data lives on an HPC, shared server, or institutional storage
- you have already transferred data using Globus in the past
- you can already browse your data in the Globus web interface

➡️ **No additional installation required**

#### Use **Option B** if:
- your data lives on your laptop or a personal VM
- you do **not** already have a Globus collection

➡️ **Requires Globus Connect Personal (GCP)**

---

### Option A — Institutional Globus collection (GCS / HPC / server)

This is the **recommended and most common** case for DPCs.

If you have previously uploaded data from an HPC or institutional server using Globus, you already have a valid source collection.

#### A1. Retrieve the source collection UUID (Web UI)

1. Open the Globus web app: https://app.globus.org
2. Log in using your institutional or ORCID-backed Globus account.
3. Open **File Manager**.
4. In the collection selector (top left):
    - search for your institutional endpoint, or
    - select a collection you have used before
5. Click the **ⓘ (information)** icon next to the collection name.
6. Copy the **Collection UUID**.

#### A2. Retrieve the source collection UUID (CLI)

```bash
globus login
globus whoami
```

#### Method 1 — From recent transfers

```bash
globus task list --limit 10
globus task show <TASK_ID>
```

Look for **Source Endpoint ID**.

#### Method 2 — Search by name

```bash
globus endpoint search "HPC"
globus endpoint search "Institute"
globus collection list <ENDPOINT_ID>
```

---

### Option B — Globus Connect Personal (GCP)

Use this option **only if your data is not already on an institutional Globus collection**.

#### B1. Install and configure GCP

1. Install Globus Connect Personal: https://www.globus.org/globus-connect-personal
2. Start Globus Connect Personal.
3. Expose the directory that contains your data (e.g. `~/data`, `/mnt/storage/project_x`).

> ⚠️ Only directories explicitly exposed during setup will be accessible.

#### B2. Retrieve the source collection UUID (CLI)

```bash
globus endpoint local-id
```

Optional:

```bash
globus endpoint search "$(hostname)"
```
---

### Summary

| Where your data lives | Setup option | Installation required |
|----------------------|--------------|------------------------|
| Institutional HPC / shared server | Option A (GCS) | ❌ No |
| Previously used Globus | Option A (GCS) | ❌ No |
| Laptop / personal VM | Option B (GCP) | ✅ Yes |
---
## 2. Authentication & Configuration (Globus-only — Cognito no longer required)
As of the new Globus integration, morphic-util no longer uses or requires AWS Cognito.
All authentication for both:
* Provider API access
* File upload/delete using Globus Transfer

is done through Globus Native App Authentication.

Submitters now only need to log in to Globus once.
No Cognito username/password is needed anymore.

### 2.1 Globus Authentication (required for file transfers)
```shell script
morphic-util globus-login
```
This will:
* Open an authentication URL (or print it to the terminal)
* Ask you for the auth code
* Store a long-lived refresh token in ~/.morphic-util/config.json
(used automatically for future runs, no need to re-login each time)

### 2.2 Register your source collection (where your files live)
```shell script
morphic-util config-globus --src-collection-uuid <YOUR_SOURCE_COLLECTION_UUID>
```
* <YOUR_SOURCE_COLLECTION_UUID> is your personal/desktop endpoint (e.g. Globus Connect Personal)
* This value is saved in ~/.morphic-util/config.json under src_collection_uuid
* Destination collection, API URL, and dest root are preconfigured by the service admin (via env/defaults)

Configuration is stored at:
```shell script
~/.morphic-util/config.json
```
---
## 3. Creating a Study, Dataset & Upload Area
### ⚠️ Important: User role requirement

When you first authenticate with **morphic-util**, your account is registered as a **Guest**.
- **Guests can** authenticate and use Globus
- **Guests cannot** create studies, datasets or upload data
- Attempting to create a dataset as a Guest will return **403 Forbidden**

To create datasets and upload files, your account must be upgraded to a **Contributor/ Wrangler**.

➡️ If you encounter a **403 Forbidden** error when creating a dataset, please contact the MorPhiC team (e.g. **alexkoci@ebi.ac.uk**) to have your role upgraded.

### 3.1 Create a Study (optional but recommended)

```shell script
positional arguments:
$ morphic-util submit --type study --file <PATH_TO_STUDY_METADATA_FILE>

  --type         type of metadata being submitted (here it is study)
  --file         path to the file containing the metadata
```

Example with `study.json` (can be minimal):
```shell script
morphic-util submit --type study --file study.json
```

```shell script
{
    "title": "Sample Study",
    "description": "Example study created via morphic-util",
    "contributors": ["Name Surname"],
    "institution": "EMBL-EBI"
}
```
ℹ️ You can create datasets without a study and link them later.

### 3.2 Create a Dataset & Upload Area (with optional Study linking)
```shell script
positional arguments:
$ morphic-util submit --type dataset --file <PATH_TO_DATASET_METADATA_FILE> [--study <STUDY_ID>] [--dataset-type <TYPE>] [--derived-from <PARENT_IDS>]
  --type         type of metadata being submitted (here it is dataset)
  --file         path to the file containing the metadata (optional)
  --study        STUDY_ID obtained in the last step
  --dataset-type: One of raw, filtered, processed, or analysis (required)
  --derived-from: Comma-separated list of dataset IDs this dataset is derived from (required for all except raw)

  Validation rules:
    raw: Must not have --derived-from
    filtered or processed: Must be derived from raw
    analysis: Must be derived from one or more processed datasets
```

Example with `dataset.json`:
If you already have a Study ID, you can link the dataset at creation time:
```shell script
morphic-util submit \
--type dataset \
--file dataset.json \
--study <STUDY_ID> \
--dataset-type raw
```
- The dataset ID is also the upload area name

```json
{
  "title": "Sample Processed Dataset",
  "description": "A processed dataset derived from raw data.",
  "contributors": ["Name Surname"],
  "institution": "EMBL-EBI"
}
```
### 3.3 Create a Dataset & Upload Area (without linking to a Study)
```shell script
morphic-util submit --type dataset --file dataset.json --dataset-type raw
```
- When prompted to link to a study, you may press Enter to skip
---
## 4. Uploading Files with Globus

### 4.1. Select active dataset upload area
```shell script
morphic-util select <DATASET_ID>
```

### 4.2. Upload a single file
```shell script
morphic-util upload myfile.fastq.gz
```

### 4.3 Upload a folder recursively (bulk upload)
You can upload all files within a directory in one command:
```shell script
morphic-util upload path/to/files/
```
This will recursively discover and upload all files under the given folder.

The CLI will:
1. Resolve dataset folder via Provider API
2. Auto-activate Globus endpoints
3. Submit a Globus Transfer Task
4. Stream live progress (bytes, rate, ETA)
5. Confirm completion
---
#### ⚠️ Important constraint on source paths

All files and directories you upload must be located under the source root directory configured during Globus setup
(for example, the root of your GCP or local Globus collection).

- Paths outside the configured Globus collection cannot be accessed
- Absolute paths outside the collection will fail
- Relative paths are resolved within the configured collection root
---

### 4.4. List uploaded files
```shell script
morphic-util list
```

## 5. Submitting Metadata After Upload
Once files are uploaded:
```shell script
morphic-util submit-file \
  --file metadata.xlsx \
  --action ADD \
  --dataset <DATASET_ID>
```
This command performs metadata validation, cross-file validation, and (if successful) ingests the submission into the MorPhiC database, by registering biomaterials, protocols, library preps, and sequencing files.

Notes:
- `metadata.xlsx` is the spreadsheet containing the dataset metadata.
- An example spreadsheet for testing purposes is available [here](https://docs.google.com/spreadsheets/d/1zoRYWwzqoh2Qa17P_tb227rsbZbh267k/edit?gid=45802078#gid=45802078)

### 5.1 What happens during submission

The submission process consists of the following steps:

#### 1.  Metadata content validation
The metadata spreadsheet is first validated for internal consistency and completeness, including:

* required sheets and columns
* valid entity relationships (e.g. biomaterials → library preparations → sequencing files)
* correct identifiers and references between entities

#### 2. Cross-file validation (metadata ↔ uploaded files)

The tool then verifies that files referenced in the spreadsheet are present in the dataset’s upload area on the Globus private storage.

This includes checks for:
* sequencing files listed in the spreadsheet but missing from storage
* uploaded files that are not referenced in the metadata

#### 3. Successful validation and ingestion
If all validation steps succeed:

* the metadata is ingested into the MorPhiC database
* the submitted metadata.xlsx is copied into the dataset upload area
* a submission results spreadsheet (e.g. validation summary) is generated and uploaded alongside it

The dataset is then ready for downstream processing.

## 6. Globus-backed delete
The delete command can use the Provider API + Globus backend for asynchronous deletion of files from the dataset’s upload area.
```shell script
morphic-util delete -g -a
morphic-util delete -g file1 file2
```
Options:
* `-g, --globus`
Use the Globus-backed Provider API delete:
  * Submits an async Globus delete task
  * Prints a summary and task id (server-side)
* `-a`
Delete all contents of the current dataset area
* `PATH [...]`
Delete specific file(s) or subpaths within the dataset area

## 7. Full User Journey Summary
1. Authenticate with Globus (one-time login).
2. Configure the Globus source collection (local machine via GCP or institutional endpoint).
3. Create a Dataset (via UI or CLI) — this provisions the upload area on EMBL-EBI private storage.
4. Select the Dataset as the active upload target.
5. Upload data files via Globus (`morphic-util upload`).
6. Verify uploaded files (`morphic-util list` or via the UI).
7. Submit spreadsheet metadata referencing the uploaded files.