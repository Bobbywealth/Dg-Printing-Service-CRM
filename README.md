# DG Command Center

A branded, responsive CRM and print-shop operations starter for DG Printing USA. No third-party packages required. Node.js 22+.

## Preview the interface

Open `public/index.html` in a browser and sign in using the prefilled demo fields, or use `/?demo=1` on the running server. The demo has fictitious customers and local browser storage. It is not an authenticated production workspace.

## Run the real owner workspace

```sh
DG_ADMIN_EMAIL=owner@example.com DG_ADMIN_PASSWORD='replace-with-a-long-unique-password' DG_SECURE_COOKIE=false npm start
```

Visit http://127.0.0.1:3000. `DG_SECURE_COOKIE=false` is for localhost HTTP only. For remote hosting, terminate HTTPS using a reverse proxy, leave secure cookies enabled (default), and set `HOST=0.0.0.0` only when needed by your host. Keep the password and webhook secret in environment variables, not in source control. Production starts empty except for the service catalog. Records persist in `data/store.json` (or `DG_DATA_FILE`). Back up that file and run only one server process per data file. Sessions expire after eight hours and after process restart.

## Implemented

- Responsive branded login, sidebar and calculated dashboard.
- Client records, lead pipeline and follow-up dates, call summaries/transcripts, call-to-lead conversion, communication log, global search and CSV exports.
- Service catalog with configurable rate and cost; estimate calculation by square foot, item, linear foot, hourly or flat fee; printable estimate; estimate-to-job workflow.
- Job and production boards, job cost, artwork link/approval tracking, appointment list, inventory/suppliers, invoices/payment recording, tasks, team directory and reports.
- Owner authentication, persistent server storage, authenticated CRUD, idempotent AI call intake.

## AI call integration

Configure `DG_WEBHOOK_SECRET` to a long random value. A trusted adapter for your voice provider can POST normalized call data:

```sh
curl -X POST http://127.0.0.1:3000/api/webhooks/calls \
  -H 'Authorization: Bearer YOUR_SECRET' \
  -H 'Content-Type: application/json' \
  -d '{"callId":"provider-id-123","callerName":"Jane Doe","phone":"555-0100","service":"Awnings","durationSeconds":85,"summary":"Needs storefront measurements","transcript":"Optional transcript","createLead":true}'
```

The endpoint records AI calls, optionally creates a lead, and deduplicates on `callId`. The provider must be configured to send this format; it does not answer calls itself. No real calls are made by the demo. Obtain appropriate recording consent before sending transcripts.

## Test

`npm test` runs the server integration tests for authentication, record creation, invoice validation, webhook authentication and deduplication, lead creation, deletion and logout. `node --check public/app.js` validates frontend syntax.

## Remaining production work

This is an MVP, not a production-certified SaaS. Before real client data: security review, backups, database migration for concurrent workers, user accounts and role-based authorization, audit trail, stronger deployment-level rate limiting, file storage and actual customer portal, SMS/email delivery, payment provider, accounting integration, voice provider adapter, automated follow-up scheduling, and browser/accessibility testing. Team directory entries do not grant login access. Artwork uses file links, not uploads; invoices record payments but do not charge cards. Pricing is intentionally unset, and estimates exclude tax. No customer data or credentials are included.
