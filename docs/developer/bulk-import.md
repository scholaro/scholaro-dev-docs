# Bulk Import: Behavior and Troubleshooting

This page explains what happens after you submit a bulk import through the [Bulk API](gpa-report-integration-guide.md#bulk-api-upload) or [SFTP](gpa-report-integration-guide.md#sftp-upload): how a batch is processed, how a row can also create a Digital Evaluation, where the reports appear, which webhook events are sent, and what to check when something goes wrong.

For upload requirements and the `manifest.csv` format, see the [GPA Report Integration Guide](gpa-report-integration-guide.md#manifestcsv-format).

## How a bulk import is processed

1. **Scholaro checks the upload.** It reads `manifest.csv` and checks that every file it names is present, that the file names are valid, that every `report_type` is recognized, and that the batch fits within your subscription's report limit.
2. **A batch is created.** If the checks pass, Scholaro creates a batch with status `Processing` and one item per manifest row, and sends `bulk_upload.started`. The Bulk API returns the `batch_id` in its response.
3. **Each file is processed.** Files are processed in the background, several at a time. Each item moves from `Pending` to `Processing`, then to `Completed` or `Failed`. A file that takes longer than 10 minutes fails with `Processing timed out after 10 minutes.`
4. **The batch finishes.** When every item has finished, the batch status becomes `Completed` and Scholaro sends `bulk_upload.completed` with the result of each file.

Some things to know:

- **`Completed` means the batch has finished, not that every file succeeded.** Check `failed_items` and each item's `status` and `error_message`.
- **One file can create more than one report.** If a transcript contains more than one credential, Scholaro creates a report for each one. Their IDs are listed in the item's `report_ids`. The item is `Completed` if at least one report or evaluation was created.
- **A `Completed` item can still have an `error_message`.** That happens when a row created some, but not all, of what it asked for. See [When part of a row can't be created](#when-part-of-a-row-cant-be-created).
- **A blank `applicant_name` is filled in from the transcript.** If no name can be read, the applicant is named `Unknown`.
- **A blank `report_name` becomes `GPA Report`.**
- **If an SFTP upload fails the checks in step 1,** Scholaro records a batch with status `Failed` and sends `bulk_upload.completed` (with no `bulk_upload.started` before it). Each item's `error_message` says why the upload was rejected. A Bulk API upload that fails the checks gets a `400` response instead, and no batch is created.
- **Only one SFTP batch per organization is processed at a time.** An SFTP upload that arrives while another batch is still processing is skipped. Upload it again after the current batch finishes.

## Digital Evaluations from a bulk import

A row can also create a Digital Evaluation from its file, alone or together with a GPA report. Set the optional `report_type` column in `manifest.csv`:

| `report_type` | Creates |
| --- | --- |
| empty, or `gpa` | A GPA report |
| `de` | A Digital Evaluation |
| `de_with_gpa` | A GPA report and a Digital Evaluation, linked to each other |

Send one row and one file per applicant. A `de_with_gpa` row creates and links the pair by itself, so you don't send two submissions and nothing is matched across rows or batches. For the column details, see [Report types](gpa-report-integration-guide.md#report-types).

### How the evaluation is filled in

Nobody reviews an import as it runs, so Scholaro saves what the **New Digital Evaluation** page would have suggested:

- **Degree:** the credential named in the document, matched against the degrees Scholaro lists for the row's country.
- **Institution:** the best match in Scholaro's institution list, or the name as written on the document when there is no match.
- **Program length:** the standard length of the matched degree.
- **Applicant name:** `applicant_name`, or the name read from the document, or `Unknown`.
- **Evaluation name:** `evaluation_name`, or `Equivalency Report`.

A file with more than one credential creates one evaluation for each credential.

### How the pair is linked

For a `de_with_gpa` row, each evaluation is linked to the GPA report created for the same credential in the same file:

- A file with one credential: its report and its evaluation are the pair.
- A file with several credentials: each evaluation is paired with the report for the same credential. A report for a different credential in the file is never linked.

The pair must also pass the rules that apply when you link a GPA report in Scholaro Premium: both are for the same country, the report isn't a combined report, and the report isn't already linked to another evaluation.

### When part of a row can't be created

- **The evaluation can't be created.** The GPA report is kept. The item is `Completed`, `evaluation_ids` is empty, and `error_message` says why.
- **The evaluation is created but can't be linked.** Both are kept, unlinked. The item is `Completed` and `error_message` gives the reason.
- **Nothing can be created.** The item is `Failed`.

So check `error_message` on `Completed` items too. See [A file completed with a message](#a-file-completed-with-a-message).

!!! warning "Sending a file again creates new records"
    Scholaro doesn't match an upload against earlier ones. If you send a row again, it creates a new GPA report and a new evaluation, even if the first attempt already created them. Send a row again only if its item was `Failed`. For a `Completed` item with a message, finish it in Scholaro Premium instead.

## Where imported reports appear

Reports created by a bulk import appear in Scholaro Premium under **My Assessments > GPA Reports**, alongside reports created in Scholaro:

- Every user in your organization can see them, not only the person who set up the integration.
- The list shows the newest reports first. If you don't see a report, check the timeframe filter above the list (it defaults to **Past 6 Months**) and set it to **All Time** if needed.
- Bulk-imported reports aren't marked differently from other reports. Use the report ID from the `report_ids` in the batch status or the `bulk_upload.completed` event to find a specific report.
- Digital Evaluations created by a bulk import appear under **My Assessments > Digital Evaluations**. Use the ID from `evaluation_ids` to find a specific one. A linked evaluation shows its GPA report when you open it.

While a batch is processing, the **Bulk Import** button on the GPA Reports toolbar shows its progress (for example, *Bulk import: 3/10 processed*) and a **Cancel** link. This applies to SFTP batches too. While a batch is creating evaluations, the Digital Evaluations toolbar shows the same progress, counting only the rows that create an evaluation. Scholaro Premium doesn't list past batches or per-file errors. Use the [Batch Status](gpa-report-integration-guide.md#batch-status) endpoint or the `bulk_upload.completed` event for those.

## Webhook events sent during a bulk import

If you have webhooks set up, a bulk import sends these events, in this order:

| Event | When | Sent |
| --- | --- | --- |
| `bulk_upload.started` | The batch is accepted | Once per batch |
| `gpa_report.created` | A report has been created from a file | Once per report, as each file finishes |
| `digital_evaluation.created` | An evaluation has been created from a file | Once per evaluation, as each file finishes, after the file's `gpa_report.created` events |
| `bulk_upload.completed` | Every file has finished, or an SFTP upload was rejected | Once per batch |

- Each event is sent only if it is ticked under **Events to Send** in the [Developer dashboard](https://www.scholaro.com/app/developer/webhooks).
- Failed deliveries of these events are not retried automatically (see [Reviewing deliveries](webhooks/overview.md#reviewing-deliveries)). PDF deliveries are different: see the note below.
- `integrity_score` and `integrity_risk` are always `null` in `gpa_report.created` and `digital_evaluation.created` events from a bulk import, because a bulk import doesn't run the Document Integrity Check.

For every field in these payloads, see the [Events Reference](webhooks/events-reference.md#bulk-upload).

!!! note "PDF delivery for bulk-imported reports"
    If `gpa_report.created (pdf)` is ticked under **Events to Send**, Scholaro automatically generates a PDF for each report created by a bulk import, whether the batch came through SFTP or the Bulk API. You don't need to open the reports or do anything else. The PDFs are not sent at that moment: they go to Slate or Salesforce in the next scheduled run, twice a day (04:00 and 16:00 UTC), so allow up to 12 hours after the batch completes. See [PDF Delivery Events](webhooks/pdf-delivery-events.md#how-it-works).

    **When to use Find Missing Reports.** Use it only if `gpa_report.created (pdf)` wasn't ticked when the batch ran: tick the event, then click **Find Missing Reports** in the Developer dashboard. It generates the PDFs for reports created in the last 14 days that don't have one, and they are sent in the next scheduled run. You don't need it for a batch that ran with the event ticked, and it doesn't make PDFs arrive sooner.

    **Digital Evaluations.** If `digital_evaluation.created (pdf)` is ticked, a PDF is generated for each evaluation in the same way. For a linked pair, that one PDF contains the evaluation and its GPA report, so the GPA report's own PDF isn't also sent when both `(pdf)` events are on the same endpoint. The GPA report's PDF is still sent by itself when the row's evaluation couldn't be created, when `digital_evaluation.created (pdf)` isn't ticked, or when the two events are on different endpoints.

## SFTP processing and webhook delivery

These are two separate steps, and a problem in one doesn't mean a problem in the other:

| | SFTP processing | Webhook delivery |
| --- | --- | --- |
| What it is | Scholaro picks up your upload and creates GPA reports and Digital Evaluations from it | Scholaro sends events about the batch and its reports to your endpoint |
| Direction | Your system → Scholaro | Scholaro → your system |
| Where to check it | The `bulk_upload.completed` event, the [Batch Status](gpa-report-integration-guide.md#batch-status) endpoint, and **GPA Reports** in Scholaro Premium | The delivery list in the [Developer dashboard](https://www.scholaro.com/app/developer/webhooks) |
| What a failure looks like | A `Failed` batch, or `Failed` items with an `error_message` | A delivery with a non-`200` response, or no delivery at all |

For example:

- **Reports were created, but your system didn't receive them.** Processing worked and delivery didn't. Check the delivery list for the response your endpoint returned, and check that the events are ticked.
- **No events arrived and no reports were created.** The upload was probably never processed. See [An SFTP upload did nothing](#an-sftp-upload-did-nothing) below.

## Troubleshooting

### An SFTP upload did nothing

If no `bulk_upload` event arrived and no reports appeared:

- **Check what you uploaded.** Your organization is set up for either ZIP uploads or individual-file uploads (see [SFTP Upload](gpa-report-integration-guide.md#sftp-upload)). An upload in the other format isn't picked up. Contact Scholaro if you're not sure which one your organization uses.
- **Individual files: upload `manifest.csv` last.** Uploading `manifest.csv` is what starts processing.
- **Another batch may still be processing.** Wait for its `bulk_upload.completed` event, then upload again.
- **Check that the events are ticked** under **Events to Send** and that your endpoint is enabled, then look for the reports under **GPA Reports**.

### The batch was rejected

A rejected SFTP upload is recorded as a `Failed` batch, and each item's `error_message` explains why:

| Message | What to do |
| --- | --- |
| `{zip} does not contain manifest.csv.` | Add `manifest.csv` to the root of the ZIP. |
| `manifest.csv has no rows with both file_name and country.` | Check the header row spelling and that every row has a `file_name` and a `country`. |
| `manifest.csv line {n}: a quoted field is never closed.` | A value on that line opens a double quote without closing it. See [CSV formatting rules](gpa-report-integration-guide.md#csv-formatting-rules). |
| `{file} is not in {zip}.` | Add the file to the ZIP, or correct its `file_name` in the manifest. |
| `{file} was not found in the container.` | Individual-file uploads: the file wasn't uploaded within 15 minutes of `manifest.csv`. Upload the file, then upload `manifest.csv` again. |
| `{file} is not a plain file name at the top of the SFTP folder.` | Put the file in the top-level folder and list it in `file_name` without a folder path. |
| `Batch not started: {n} reports would exceed the subscription limit ({used} of {max} used).` | Upload fewer files, or contact Scholaro about your subscription. |
| `Batch not started: report_type must be gpa, de or de_with_gpa (blank means gpa). Not recognized: {values}`, and on the rows at fault `report_type "{value}" is not recognized. ...` | Correct the `report_type` values in the manifest. See [Report types](gpa-report-integration-guide.md#report-types). |
| `Batch not started: Digital Evaluations are not enabled for this organization, so rows with report_type de or de_with_gpa cannot be imported.` | Contact Scholaro to enable Digital Evaluations, or remove the `report_type` column. |

The Bulk API returns the equivalent message in a `400` response.

### A file failed

| Message | Cause and fix |
| --- | --- |
| `Country {name} not found.` | The `country` value must match the country name used in Scholaro exactly, for example `India`. Check spelling, and that a comma inside another value didn't shift this column (see below). |
| `Only .pdf files are allowed.` | Individual-file uploads: the file isn't a PDF, JPG, JPEG or PNG. |
| `No courses were found.`, `No credential data was found.` or `No reports were created from this file.` | Scholaro couldn't read coursework from the document. Check that the file is a complete, readable transcript. |
| `Processing timed out after 10 minutes.` | Upload the file again in a new batch. If it keeps failing, contact Scholaro with the `batch_id`. |

### A file completed with a message

A `Completed` item with an `error_message` created some, but not all, of what its row asked for. Several messages for one file are separated by ` | `. Don't send these rows again: that would create a second GPA report.

| Message | What happened | What to do |
| --- | --- | --- |
| `Digital evaluation was not created: no degree in {country} matches "{credential}". Create it in Premium and choose the degree.` | The GPA report was created. The credential on the document isn't in Scholaro's degree list for that country. | Create the evaluation in Scholaro Premium, choose the degree, then link the GPA report. |
| `Digital evaluation: no degree in {country} matches "{credential}", so the closest degree of the same level was used: "{degree}". Check the degree in Premium.` | The evaluation was created, but its degree was chosen from the credential's level, not its name. | Open the evaluation and confirm or change the degree. |
| `Digital evaluation was created but not linked to a GPA report: {reason} Link them in Premium if they belong together.` | Both were created. The link was refused, for example because the two name different institutions. | Open the evaluation and link the GPA report, or leave them unlinked. |
| `Digital evaluation was not created: the row ran out of processing time. Create it in Premium.` | The GPA report was created. The file's 10 minutes ran out before the evaluation was created. | Create the evaluation in Scholaro Premium and link the GPA report. |
| `Digital evaluation did not finish and may not have been created. Check Premium before creating it.` | The evaluation step didn't finish in time. The evaluation may or may not exist. | Look for it under **Digital Evaluations** by applicant name before you create one. |
| `Digital evaluation was created but could not be finished. Check it in Premium. Error ID: {id}` | The evaluation exists, but a later step failed. | Open it and check its details and link. If something is wrong, contact Scholaro with the error ID. |
| `Digital evaluations were created but could not be listed on this batch; find them in Premium.` | The evaluations exist but are missing from `evaluation_ids`. | Find them under **Digital Evaluations** by applicant name. |
| `Digital evaluation: custom fields were not included because your organization does not have them enabled.` | The evaluation was created without the row's custom field values. | Turn on custom fields for your organization. Records that already exist aren't updated. |
| `Credential {n} ({name}): ...` | One credential in the file didn't produce a GPA report. The others did. | Check the document, and create that report in Scholaro Premium if you need it. |

When a file has more than one credential, the messages say `Digital evaluation 1`, `Digital evaluation 2` and so on.

### Names or other values are in the wrong column

A value that contains a comma, such as `Smith, Jane`, must be in double quotes (`"Smith, Jane"`). Without quotes, the comma starts a new column and every value after it moves one column to the right. That can put the wrong name on a report, put a custom field value in the wrong field, or put a name in `country` so that the file fails. See [CSV formatting rules](gpa-report-integration-guide.md#csv-formatting-rules).

### The Bulk API rejected a ZIP created on a Mac

A ZIP created with macOS **Compress** includes hidden `.DS_Store` files and a `__MACOSX` folder, and Scholaro rejects any ZIP that contains files other than transcripts and `manifest.csv`. Create the ZIP from the command line instead, leaving those files out:

```bash
zip -r bulk-upload.zip . -x ".*" -x "__MACOSX/*"
```

### Reports were created, but no webhook arrived

- Check that `gpa_report.created`, `digital_evaluation.created`, `bulk_upload.started` and `bulk_upload.completed` are ticked under **Events to Send**, and that the endpoint they're assigned to is enabled.
- Check the delivery list in the Developer dashboard for the response your endpoint returned. Deliveries that failed are not retried automatically. Select them and use **Resend Reports**.
- Webhook events are only sent for reports created within the last 14 days.

### PDFs didn't reach Slate or Salesforce

- PDFs are sent in a scheduled run twice a day, not when the batch completes. Allow up to 12 hours.
- Check that `gpa_report.created (pdf)` is ticked under **Events to Send**, and that the endpoint it's assigned to is enabled. For evaluations, check `digital_evaluation.created (pdf)`.
- A GPA report linked to an evaluation doesn't get a PDF of its own when both `(pdf)` events are on the same endpoint. Look for the evaluation's PDF, which contains it.
- If the event wasn't ticked when the batch ran, tick it and then use **Find Missing Reports** in the Developer dashboard.
- Check the delivery list in the Developer dashboard. Each PDF has a row for every run it was sent in, with the response your endpoint returned. A PDF your endpoint didn't accept is sent again on each run for up to 7 days; it can't be re-sent with **Resend Reports**.

See [PDF delivery for bulk-imported reports](#webhook-events-sent-during-a-bulk-import).

### The batch seems stuck

Check the batch with the [Batch Status](gpa-report-integration-guide.md#batch-status) endpoint. Each file can take up to 10 minutes. If a batch is still `Processing` after several hours, contact Scholaro. You can also cancel it with **Cancel** next to the **Bulk Import** button in Scholaro Premium.

## Round trip with Slate

To send transcripts from Slate and get a combined PDF back on the Slate record without opening Scholaro Premium:

1. **Set up the endpoint once.** On your Slate endpoint in the [Developer dashboard](https://www.scholaro.com/app/developer/webhooks), tick `digital_evaluation.created (pdf)` and `gpa_report.created (pdf)`. With both ticked on the same endpoint you get one combined PDF for a linked pair, and the GPA report's PDF by itself for a row whose evaluation couldn't be created. See [Slate Integration Setup](integrations/slate-integration-setup.md).
2. **Export from Slate.** Send one file per applicant and a `manifest.csv` with `file_name`, `country`, `applicant_name`, `report_type` set to `de_with_gpa`, and your Slate reference in a custom field so the returned file can be matched to the record.
3. **Upload** over [SFTP](gpa-report-integration-guide.md#sftp-upload).
4. **Scholaro creates and links** the GPA report and the Digital Evaluation for each row.
5. **The PDFs return to Slate** in the next scheduled run, twice a day (04:00 and 16:00 UTC).
6. **Check the batch** with `bulk_upload.completed` or the [Batch Status](gpa-report-integration-guide.md#batch-status) endpoint. Any item with an `error_message` needs attention:

| Item | Where to fix it |
| --- | --- |
| `Failed` | In Slate. Correct the row or the file and send that row again. |
| `Completed` with a message | In Scholaro Premium. Don't send the row again. See [A file completed with a message](#a-file-completed-with-a-message). |

A correction made in Scholaro Premium doesn't send the created PDF again. To receive a new PDF after a change, also tick the `updated (pdf)` events (see [PDF Delivery Events](webhooks/pdf-delivery-events.md#created-and-updated-events)).

## Contacting Scholaro

If you need help with a bulk import, include:

- the `batch_id`, if a batch was created
- the name of the ZIP or `manifest.csv` you uploaded, and when you uploaded it (with your time zone)
- the `file_name` and `error_message` of any failed items

## Related docs

- [GPA Report Integration Guide](gpa-report-integration-guide.md)
- [Webhooks Overview](webhooks/overview.md)
- [Events Reference](webhooks/events-reference.md)
- [PDF Delivery Events](webhooks/pdf-delivery-events.md)
