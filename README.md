# Form-to-CRM Lead Capture (n8n)

An n8n workflow that receives website form submissions, validates them, creates or updates the contact in HubSpot, opens a deal, logs every submission to Google Sheets, notifies a sales rep, and sends the lead an automatic reply. Failures trigger an email alert.

> Built as a portfolio project with fake test data only. No real customer data is included.

## The problem

Small businesses often receive website enquiries by email and copy them into a CRM by hand. Leads get lost, duplicated, or answered late. This workflow removes the manual step and makes bad input visible instead of silent.

## Architecture

```
Form / cURL
    | POST JSON
    v
[Webhook] -> [Code: validate + normalise] -> [IF valid?]
                                                |            |
                                              true          false
                                                v            v
                                  [HubSpot: upsert contact]  [Sheets: log "invalid"]
                                                v            v
                                  [HubSpot: create deal]     [Respond 400 + errors]
                                                v
                                  [Sheets: log "saved"]
                                                v
                                  [Gmail: notify rep]
                                                v
                                  [Gmail: auto-reply to lead]
                                                v
                                  [Respond 200 + lead]

Any failure -> [Error workflow: Error Trigger -> Gmail alert]
```

## Tools

n8n (self-hosted, Docker/local), Webhook, Respond to Webhook, IF, Code (JavaScript), HubSpot node (service key), Google Sheets, Gmail, Error Trigger.

## Behaviour

| Rule | How it works |
|---|---|
| Validation | Name needs at least 2 characters, email must be valid, phone must have at least 7 digits if given. Invalid input returns HTTP 400 with the reasons. |
| Normalisation | Email is lower-cased and trimmed; phone keeps digits and `+`; name is split into first and last name. |
| De-duplication | HubSpot "Create or Update" keyed on email, so the same email creates one contact. |
| Logging | Every submission, valid or invalid, is appended to a Google Sheet with a status column. |
| Notifications | The rep gets an email summary; the lead gets an acknowledgement. |
| Error handling | A separate workflow sends an email with the failed node and the error message. |

## Setup

1. Import `lead-capture.workflow.json` into n8n (credentials are not included).
2. Create credentials: HubSpot (service key with `crm.objects.contacts.read/write` and `crm.objects.deals.read/write`), Google Sheets OAuth2, Gmail OAuth2.
3. Create a Google Sheet named `Leads Log` with columns: `received_at | status | name | email | phone | message | source | hubspot_contact_id | error`.
4. Select the sheet in both Sheets nodes and set the notification address in the Gmail nodes.
5. Import and publish the error workflow, then select it under Workflow Settings > Error workflow.
6. Publish the main workflow.

## Test it

```bash
# valid lead
curl -X POST "http://localhost:5678/webhook/lead-capture" \
  -H "Content-Type: application/json" \
  -d '{"name":"Ahmed Ali","email":"Ahmed@Example.com","phone":"+20 100 123 4567","message":"I need a quote","source":"website"}'

# invalid lead (expects HTTP 400)
curl -X POST "http://localhost:5678/webhook/lead-capture" \
  -H "Content-Type: application/json" \
  -d '{"name":"A","email":"not-an-email"}'
```

## Test results

| # | Case | Input | Expected | Actual (fill in) |
|---|---|---|---|---|
| 1 | Valid lead | Full valid payload | 200, one HubSpot contact + deal, Sheets row `saved`, two emails | Passed. Response `ok: True` with the normalised lead (lower-cased email, cleaned phone). Contact and deal visible in HubSpot, row logged, notification and auto-reply emails received. |
| 2 | Duplicate email | Same payload sent twice | One contact (updated), two log rows | Passed. Payload sent twice; HubSpot showed a single contact for the email. A second deal is created on each submission (known limitation, see below). |
| 3 | Invalid email | `{"name":"A","email":"not-an-email"}` | 400 with errors, Sheets row `invalid` | TODO: run this case and record the HTTP status and the Sheets row before publishing. |
| 4 | Forced failure | `name: "CRASH"` (temporary test line) | Execution fails, alert email received | Passed. Execution failed in production; alert email `FAILED: Project 1 - Lead Capture` arrived containing the test error message. The test line was then removed. |

## Known limitations and next steps

- Each valid submission creates a new deal, even for an existing contact. A production version should check for an open deal first.
- Retries are configured per node, but there is no queue for long outages.
- The Google OAuth app is in Testing mode, so tokens expire after about 7 days.
- Production additions: monitoring dashboard, credential rotation plan, data retention policy, rate limiting on the webhook, and consent handling for personal data.

## Result

Manual process: about 5 minutes per lead (estimate). Automated: a few seconds per lead. These figures are estimates, not measurements.
