# GPA Report Integration Guide

The Scholaro GPA Report integration supports multiple submission methods depending on how your team receives and processes transcripts.

> Note: If you are configuring downstream file delivery or event-based processing, see the [Webhooks](webhooks.md) section and the [Slate Integration Setup](integrations/slate-integration-setup.md) guide.

> Note: For how bulk imports are processed, where imported reports appear in Scholaro Premium, and troubleshooting, see [Bulk Import: Behavior and Troubleshooting](bulk-import.md).

## Integration methods

=== "Single API"

    Best for real-time processing, one transcript at a time.

=== "Bulk API"

    Best for ZIP uploads with a `manifest.csv` file.

=== "SFTP"

    Best for automated file-based workflows and higher-volume processing.

!!! note
    All methods use the same underlying processing and produce the same GPA report output.

## Authentication

Include your API key in every request.

```http
X-API-Key: your_api_key_here
```

Developer dashboard:

```text
https://www.scholaro.com/app/developer/webhooks
```

## Single Report API

### Endpoint

```http
POST https://www.scholaro.com/appAPI/api/gpa-report
```

> Note: For single GPA report requests, use the current `POST /appAPI/api/gpa-report` endpoint. Do not use the older `/new` path.

### Request format

Send data as `multipart/form-data`.

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | Yes | Country of study |
| `file` | PDF file | Yes | Transcript file |
| `applicant_name` | string | No | Applicant name |
| `report_name` | string | No | Custom report name |
| `date_of_birth` | string | No | Available if enabled |
| `custom_field_1` | string | No | Optional |
| `custom_field_2` | string | No | Optional |
| `custom_field_3` | string | No | Optional |

### Example request

```bash
curl -X POST https://www.scholaro.com/appAPI/api/gpa-report \
  -H "X-API-Key: your_api_key_here" \
  -F "country=India" \
  -F "applicant_name=Jane Smith" \
  -F "report_name=Fall 2024 GPA Report" \
  -F file=@/path/to/transcript.pdf
```

### Example response

The response includes report metadata, GPA totals, and the `grades` array for the evaluated coursework.

```json
{
  "message": "string",
  "url": "string",
  "gpa_report": {
    "report_id": 123456,
    "applicant_name": "string",
    "report_name": "string",
    "country": "string",
    "institution": "string",
    "total_credits": 0.0,
    "total_points": 0.0,
    "gpa": 0.0,
    "grades": [
      {
        "class": "string",
        "grade_points": 0.0,
        "credits": 0.0,
        "grade": "string"
      }
    ]
  }
}
```

!!! note
    The transcript file must be a valid PDF.

!!! note
    This API is available only to institutional Premium users.

## Bulk API Upload

### Endpoint

```http
POST https://www.scholaro.com/appAPI/api/gpa-report/bulk
```

### Upload requirements

Send `multipart/form-data` with a single ZIP file.

```text
file: bulk-upload.zip
```

Requirements:

- Must be a `.zip` file
- Max size: 200 MB
- Must include `manifest.csv`
- Must include transcript files in PDF, JPG, JPEG, or PNG format

!!! warning
    The ZIP must not contain any other files. A ZIP created with macOS **Compress** includes hidden `.DS_Store` files and a `__MACOSX` folder, and is rejected. See [Bulk Import troubleshooting](bulk-import.md#the-bulk-api-rejected-a-zip-created-on-a-mac).

### manifest.csv format

Each row represents one transcript file. A row creates a GPA report unless its `report_type` says otherwise (see [Report types](#report-types)).

```csv
file_name,country,applicant_name,report_name,date_of_birth,custom_field_1,custom_field_2,custom_field_3,report_type,evaluation_name
brazil-transcript.pdf,Brazil,Jane Smith,Fall 2024 Report,01/15/1995,Field1,Field2,Field3,,
india-transcript.pdf,India,John Doe,Spring 2024 Report,,,,,de_with_gpa,
```

### Fields

| Field | Required | Description |
| --- | --- | --- |
| `file_name` | Yes | Name of transcript file in ZIP |
| `country` | Yes | Country for GPA conversion. Must match the country name used in Scholaro exactly, for example `India` |
| `applicant_name` | No | Extracted automatically if empty |
| `report_name` | No | Name of the GPA report. If empty, the report is named `GPA Report` |
| `date_of_birth` | No | If enabled. Use the `YYYY-MM-DD` format |
| `custom_field_1` | No | Optional field. Used only if custom fields are enabled for your organization |
| `custom_field_2` | No | Optional field. Used only if custom fields are enabled for your organization |
| `custom_field_3` | No | Optional field. Used only if custom fields are enabled for your organization |
| `report_type` | No | What the row creates: `gpa`, `de` or `de_with_gpa`. If empty, a GPA report. See [Report types](#report-types) |
| `evaluation_name` | No | Name of the Digital Evaluation, for rows that create one. If empty, the evaluation is named `Equivalency Report` |

### Report types

The optional `report_type` column chooses what a row creates from its file. It works the same for the Bulk API, SFTP and the **Bulk Import** window in Scholaro Premium.

| `report_type` | Creates |
| --- | --- |
| empty, or `gpa` | A GPA report |
| `de` | A Digital Evaluation |
| `de_with_gpa` | A GPA report and a Digital Evaluation, linked to each other |

- A manifest without the column creates GPA reports only, as before.
- Values are not case-sensitive. `de-with-gpa` and `de with gpa` are also accepted.
- Any other value rejects the whole upload, and nothing is created.
- `de` and `de_with_gpa` need Digital Evaluations to be enabled for your organization. If they aren't, the whole upload is rejected.
- `applicant_name`, `country` and the custom fields apply to both the report and the evaluation.
- Only rows that create a GPA report count toward your subscription's report limit.

For how the evaluation is created and linked, and what happens when it can't be, see [Digital Evaluations from a bulk import](bulk-import.md#digital-evaluations-from-a-bulk-import).

### CSV formatting rules

- The first row must be a header row with the field names above. Field names are not case-sensitive, and the columns can be in any order. Columns with other names are ignored.
- Separate values with commas, and save the file as UTF-8.
- **Put any value that contains a comma in double quotes.** Without quotes, the comma starts a new column and every value after it moves one column to the right.
- To include a double quote inside a quoted value, write it twice (`""`).
- Rows without a `file_name` or `country` are skipped.
- `file_name` must match the transcript's file name. Matching is not case-sensitive. Don't include a folder path.

For example, this row has a name that contains a comma, and a report name that contains quotes:

```csv
file_name,country,applicant_name,report_name,date_of_birth,custom_field_1,custom_field_2,custom_field_3
smith-transcript.pdf,India,"Smith, Jane","Fall 2024 ""Priority"" Report",1995-01-15,Field1,,
```

Spreadsheet programs such as Excel add the quotes for you when you save as **CSV UTF-8**.

### Accepted response

```json
{
  "batch_id": "5797602d-f05f-495b-8cb9-220c8e2c5df5",
  "total_items": 5,
  "status_url": "/api/gpa-report/bulk/{batch_id}"
}
```

### Example request

```bash
curl -X POST https://www.scholaro.com/appAPI/api/gpa-report/bulk \
  -H "X-API-Key: your_api_key_here" \
  -F file=@/path/to/bulk-upload.zip
```

### Common error responses

| Status | Description |
| --- | --- |
| `400` | Invalid request, missing ZIP, manifest, files, an unrecognized `report_type`, or limits exceeded |
| `401` | Unauthorized, invalid API key |

## Batch Status

### Endpoint

```http
GET https://www.scholaro.com/appAPI/api/gpa-report/bulk/{batch_id}
```

### Example response

```json
{
  "batch_id": "5797602d-f05f-495b-8cb9-220c8e2c5df5",
  "status": "Completed",
  "total_items": 5,
  "completed_items": 3,
  "failed_items": 2,
  "created_on": "2024-12-15T10:30:00Z",
  "completed_on": "2024-12-15T10:35:00Z",
  "items": [
    {
      "file_name": "brazil-transcript.pdf",
      "status": "Completed",
      "report_ids": [737271],
      "evaluation_ids": [113945],
      "error_message": null
    }
  ]
}
```

`report_ids` lists the GPA reports the file created and `evaluation_ids` the Digital Evaluations. Either can be empty. An item can be `Completed` and still have an `error_message`, when part of what the row asked for could not be created (see [A file completed with a message](bulk-import.md#a-file-completed-with-a-message)).

### Status values

Batch status values:

- `Processing`
- `Completed`
- `Cancelled`
- `Failed` (an SFTP upload that was rejected before processing started)

Item status values:

- `Pending`
- `Processing`
- `Completed`
- `Failed`
- `Cancelled`

!!! note
    `Completed` means every file has finished processing, not that every file succeeded. Check `failed_items` and each item's `error_message`, including on `Completed` items. For what each message means, see [Bulk Import troubleshooting](bulk-import.md#troubleshooting).

## SFTP Upload

### Connection details

| Setting | Value |
| --- | --- |
| Host | `scholaronorthussftp.blob.core.windows.net` |
| Port | `22` |
| Protocol | `SFTP` |
| Username | Provided by Scholaro |
| Password | Provided by Scholaro |

### Upload steps

Scholaro sets up your organization for one of two upload formats: a single ZIP file, or individual files. Contact Scholaro if you're not sure which one your organization uses. An upload in the other format isn't processed.

=== "ZIP upload"

    Upload a single ZIP file containing `manifest.csv` and all referenced transcript files. Uploading the ZIP triggers processing.

    Requirements:

    - Must include `manifest.csv` at the root of the archive
    - Must include every transcript file referenced in the manifest
    - Transcript files must be PDF, JPG, JPEG, or PNG
    - Manifest format matches the [Bulk API manifest](#manifestcsv-format)

=== "Individual files"

    Upload the transcript files and `manifest.csv` to the top-level SFTP folder, with **`manifest.csv` last**. Uploading `manifest.csv` triggers processing.

    Requirements:

    - Upload every transcript file referenced in the manifest. If a file hasn't arrived, Scholaro waits up to 15 minutes for it after `manifest.csv` is uploaded, then rejects the upload.
    - If a file from an earlier batch isn't uploaded again, Scholaro waits up to 15 minutes, then uses the copy already in the folder.
    - Don't use subfolders. List each file in `file_name` by its name only.
    - Transcript files must be PDF, JPG, JPEG, or PNG
    - Manifest format matches the [Bulk API manifest](#manifestcsv-format)

### Example session

=== "ZIP upload"

    ```bash
    sftp scholaronorthussftp.myuser@scholaronorthussftp.blob.core.windows.net
    put bulk-upload.zip
    ```

=== "Individual files"

    ```bash
    sftp scholaronorthussftp.myuser@scholaronorthussftp.blob.core.windows.net
    put brazil-transcript.pdf
    put india-transcript.pdf
    put manifest.csv
    ```

!!! note
    If `manifest.csv` is missing from the ZIP, or any file referenced in the manifest is missing, the upload is rejected. Scholaro records the rejected upload as a batch with status `Failed`, and sends a `bulk_upload.completed` event whose items explain why.

!!! note
    Uploading the ZIP (or `manifest.csv`) triggers processing. Subscription limits apply — if the batch would exceed the report limit, the upload is rejected in the same way.

!!! warning
    Do not upload multiple batches for the same organization concurrently. Only one active batch per org is processed at a time, and an upload that arrives while another batch is processing is skipped.

For what happens after the upload, where the reports appear, and what to check when an upload doesn't work, see [Bulk Import: Behavior and Troubleshooting](bulk-import.md).
