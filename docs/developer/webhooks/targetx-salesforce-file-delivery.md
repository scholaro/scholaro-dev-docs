# TargetX / Salesforce File Delivery

Use this setup to deliver Scholaro files to TargetX or Salesforce through the Scholaro webhook configuration page.

## Prerequisites

Before configuring Scholaro, make sure you have:

- A Salesforce developer account
- An external client app created in Salesforce

## Configure the external client app

If you do not already have an external client app, create one in Salesforce.

### External Client App Policies

Under OAuth policies:

- Enable Client Credentials Flow
- Set "Run As" to the Salesforce user Scholaro should act as

Both are required. Scholaro signs in with the Consumer Key and Consumer Secret only, and Salesforce then runs every request as the "Run As" user. If Client Credentials Flow is on but no "Run As" user is selected, Salesforce rejects the sign-in and no files are delivered (see [Troubleshooting](#troubleshooting)).

The "Run As" user needs:

- API access
- Read access to Contacts, so Scholaro can find the applicant
- Permission to create files and to share them with a Contact

Files that Scholaro uploads are owned by this user. Many institutions use a dedicated integration user rather than a staff member's account.

Sandboxes are set up separately from production. An external client app, its "Run As" user and its Consumer Key and Secret in a sandbox do not carry over to production, so repeat these steps when you go live.

### External Client App Settings

Under OAuth scopes, add:

- Manage User Data via APIs (`api`)
- Full access (`full`)
- Perform Requests at any time (`refresh_token`, `offline_access`)

Also make sure Enabled Client Credentials Flow is turned on.

Then copy the following values from the OAuth settings section:

- Consumer Key
- Consumer Secret

## Configure the Scholaro webhook page

In Scholaro, open the developer webhooks page and enter the following values:

- **CRM Type**: TargetX
- **Hosted Endpoint**: your Salesforce My Domain URL, including `https://`. For a sandbox, use the sandbox's My Domain URL (it ends in `.sandbox.my.salesforce.com`)
- **Consumer Key**: the value from the Salesforce external app OAuth settings
- **Consumer Secret**: the value from the Salesforce external app OAuth settings

Leave **Basic Authentication** off. Scholaro does not use a Salesforce username or password for file delivery, so there is no need to enter one.

Then tick the `(pdf)` events you want delivered. Only `(pdf)` events put files in Salesforce. `(data)` events send JSON to the Hosted Endpoint, which Salesforce does not process, so they are not needed for this setup.

## Contact matching requirements

Create a Salesforce contact that matches an applicant on one of your GPA reports or digital evaluations.

Name matching should follow this rule:

- The first name must be only the first word of the applicant's name
- The last name must contain all remaining words

### Example

For an applicant named `Jon Franklin James Doe`:

- **First Name**: `Jon`
- **Last Name**: `Franklin James Doe`

Matching uses the name only. If no contact matches, the file is still uploaded to Salesforce but is not attached to a contact; it appears in the "Run As" user's files. If more than one contact has the same name, the file is attached to one of them.

## File delivery behavior

Files are not uploaded at the moment a report is created. Scholaro generates the PDF when a ticked `(pdf)` event occurs, then uploads it to the matching contact in Salesforce in the next scheduled run. Runs are twice a day, at 04:00 and 16:00 UTC, so allow up to 12 hours. See [PDF Delivery Events](pdf-delivery-events.md) for which events to tick and what to expect.

## Troubleshooting

**No files arrive, and the delivery list shows no PDF rows.** Salesforce is rejecting the sign-in, so the run stops before any file is sent. A rejected sign-in does not add a row to the delivery list. Check, in this order:

1. Client Credentials Flow is enabled on the external client app.
2. A "Run As" user is selected. When it is missing, Salesforce answers `invalid_grant: no client credentials user enabled`.
3. The Consumer Key and Consumer Secret on the Scholaro webhook page are the ones from this app, in this Salesforce org (sandbox and production have different values).
4. The Hosted Endpoint is the My Domain URL of the same org.

Once the sign-in works, PDFs generated in the previous 7 days are delivered on the next run. Older ones are not sent; see [PDF Delivery Events](pdf-delivery-events.md).

**A `(data)` row shows 200, but there is no file.** A `(data)` row is not a file delivery. Salesforce answers a `(data)` event with a web page and a 200 status without storing anything, so that row does not show the integration is working. Look for rows from `(pdf)` events instead. **Resend Reports** sends `(data)` events only and never sends a file.

**The row says the file was uploaded, but it is not on the contact.** No contact matched the applicant's name, or the "Run As" user could not share the file with the contact. The file is in the "Run As" user's files. Check the contact's first and last name against the rule above, and the user's permissions.

**A file from more than 12 hours ago has not arrived.** Files go out at 04:00 and 16:00 UTC. If two runs have passed, work through the first item above.

## Related docs

- [Webhooks Overview](overview.md)
- [PDF Delivery Events](pdf-delivery-events.md)
- [Bulk Import: Behavior and Troubleshooting](../bulk-import.md)