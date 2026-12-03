# Weekly Report Automation — OneNote to Email to SharePoint (Power Automate)

Power Automate Template: (https://make.powerautomate.com/environments/Default-70ebe3a3-5b30-435d-9d67-7716d74ca190/flows/b6edeefa-0669-4a20-b160-a098349b64d2?v3=true)

Two Power Automate cloud flows that together produce and file a weekly report:

```
OneNote page ──► Flow 1: build + send email ──► Outlook rule ──► Flow 2: save to SharePoint
```

| Flow | What it does | Guide |
|---|---|---|
| **Flow 1 — OneNote to Email** | Reads the latest page in a OneNote section, builds a branded HTML report email, and sends it | [docs/onenote-to-email.md](docs/onenote-to-email.md) |
| **Flow 2 — Email to SharePoint** | Watches an Outlook folder and saves attachments (or the email itself as `.html`) to a SharePoint library | [docs/step-by-step.md](docs/step-by-step.md) |

![Flow overview](docs/images/flow-overview.png)

## Flow 1: OneNote to Email

- Runs on a weekly schedule (OneNote has no "new page" trigger)
- Pulls the newest page from a `Weekly Reports` OneNote section
- Fills an email template with a summary, stat cards (Total / In Progress / Open / On-Hold) and the engagement table
- Sends it, with `Weekly Report` kept in the subject so Flow 2 picks it up

Team members maintain the OneNote page by following [docs/onenote-template.md](docs/onenote-template.md). To seed a new notebook, paste [flow/onenote-template.html](flow/onenote-template.html) into a OneNote page.

```mermaid
flowchart TD
    A[Recurrence<br/>weekly] --> B[List pages in a section<br/>newest first]
    B --> C[Get page content]
    C --> D[Compose: clean HTML + count statuses]
    D --> E[Compose: fill email template]
    E --> F[Send an email V2]
```

## Flow 2: Email to SharePoint

A cloud flow that watches an Outlook mailbox and saves incoming content to a SharePoint document library:

- **Email has attachments** → each attachment is saved to SharePoint as its own file.
- **Email has no attachments** → the email itself is saved to SharePoint (as an `.html` file).

### Example use case

The reference build files weekly status reports into a customer project library:

- Outlook rule moves report emails into a dedicated folder
- Trigger fires only on emails with **Weekly Report** in the subject
- Attachments are saved as `Weekly Report - <attachment name>`
- Emails without attachments are saved as `<Subject>_<date>.html`

```mermaid
flowchart TD
    A[When a new email arrives V3] --> B{Condition<br/>Does the email match the filter?}
    B -- No --> Z[Do nothing]
    B -- Yes --> C{Condition 2<br/>Has attachments?}
    C -- Yes --> D[For each attachment]
    D --> E[Get Attachment V2]
    E --> F[Create file in SharePoint]
    C -- No --> G[Create file in SharePoint<br/>from the email body]
```

| Step | Connector | Purpose |
|---|---|---|
| When a new email arrives (V3) | Office 365 Outlook | Trigger on each new message in the chosen folder |
| Condition | Built-in | Only process emails that match your filter (sender, subject, etc.) |
| Condition 2 | Built-in | Branch on whether the email has attachments |
| For each 1 | Built-in | Loop through every attachment on the email |
| Get Attachment (V2) | Office 365 Outlook | Retrieve the attachment content |
| Create file | SharePoint | Write the attachment (or the email) to the document library |

## Prerequisites

- A Microsoft 365 account with a Power Automate license that includes the standard OneNote (Business), Outlook and SharePoint connectors
- The OneNote notebook stored in OneDrive for Business or SharePoint (not a personal account)
- Access to the Outlook mailbox you want to send from and monitor
- Contribute (edit) permission on the target SharePoint site and document library

## Quick start

1. Set up the OneNote page using [docs/onenote-template.md](docs/onenote-template.md).
2. Build Flow 1 with [docs/onenote-to-email.md](docs/onenote-to-email.md). Start with Version A (minimal), then upgrade to Version B (templated).
3. Build Flow 2 with [docs/step-by-step.md](docs/step-by-step.md).
4. Copy the expressions from [docs/expressions.md](docs/expressions.md) — they are the part people most often get wrong.
5. Run Flow 1 once to yourself, then confirm Flow 2 files it in SharePoint.
6. If something fails, see [docs/troubleshooting.md](docs/troubleshooting.md).

## Repository structure

```
.
├── README.md                       # This file
├── docs/
│   ├── onenote-to-email.md         # Flow 1 build guide (OneNote -> email -> send)
│   ├── onenote-template.md         # OneNote page template and rules
│   ├── step-by-step.md             # Flow 2 build guide (email -> SharePoint)
│   ├── expressions.md              # Every expression used in Flow 2
│   ├── troubleshooting.md          # Common errors and fixes
│   └── images/
│       └── flow-overview.png       # Screenshot of the finished flow
├── flow/
│   ├── email-template.html         # HTML email template with placeholders
│   ├── onenote-template.html       # Paste-into-OneNote seed table
│   ├── definition-reference.json   # Readable reference of Flow 2's actions
│   └── README.md                   # How to export/import the real flow package
├── CHANGELOG.md
├── LICENSE
└── .gitignore
```

## Customizing

- **Filter logic** — change *Condition* in Flow 2 to match sender domain, subject keywords, or importance.
- **Folder per sender or date** — build the SharePoint folder path dynamically (see [expressions.md](docs/expressions.md)).
- **Save the original email as `.eml`** — swap the no-attachment branch to use *Export email (V2)*; see the step-by-step guide.
- **Email look and feel** — edit [flow/email-template.html](flow/email-template.html) (team name, customer name, colors).
- **Approval before sending** — add *Start and wait for an approval* ahead of the send step in Flow 1.

## Before you publish screenshots or exports

Power Automate screenshots and exported packages often contain your email address, SharePoint tenant URL, site names, and customer or project folder names. Crop or blur those before committing, and use placeholders like `https://YOURTENANT.sharepoint.com/sites/YOURSITE` in docs.

## Contributing

Issues and pull requests are welcome. If you add a variation of the flow, please include a screenshot and update the docs.

## License

[MIT](LICENSE)
