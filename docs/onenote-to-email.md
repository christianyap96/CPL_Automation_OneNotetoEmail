# OneNote to Email — Power Automate Flow

This is the **upstream** half of the automation. It builds and sends the weekly report email; the existing flow in this repo (see [step-by-step.md](step-by-step.md)) then picks that email up and files it in SharePoint.

```
OneNote page  ──►  Power Automate (this doc)  ──►  Email  ──►  Outlook rule  ──►  Email-to-SharePoint flow
```

The flow:

1. **Grabs** the content of a OneNote page
2. **Generates** an HTML email (header, summary, stat cards, engagement table) from a template
3. **Sends** it

---

## Choose your version

| Version | What you get | Effort |
| ------- | ------------ | ------ |
| **A. Minimal** | OneNote page content sent as the email body, as is | ~10 minutes |
| **B. Templated** (recommended) | Branded report layout with the OneNote content dropped into it, plus auto-counted stat cards | ~30 minutes |

Build A first to prove the plumbing works, then upgrade to B.

---

## How it works

```mermaid
flowchart TD
    A[Recurrence<br/>Mondays 8:00 AM] --> B[List pages in a section<br/>newest first, top 1]
    B --> C[Get page content]
    C --> D[Compose: extract body + clean HTML]
    D --> E[Compose: count statuses]
    E --> F[Compose: fill template placeholders]
    F --> G[Send an email V2]
```

| Step | Connector | Purpose |
| ---- | --------- | ------- |
| Recurrence | Schedule (built-in) | Starts the flow on a schedule. OneNote has no "new page" trigger, so the schedule is the trigger. |
| List pages in a section | OneNote (Business) | Finds the most recent page in your reports section |
| Get page content | OneNote (Business) | Returns the page as HTML |
| Compose (several) | Data Operation (built-in) | Cleans the HTML, counts statuses, fills the template |
| Send an email (V2) | Office 365 Outlook | Sends the finished HTML |

## Prerequisites

- A Microsoft 365 account with Power Automate (standard connectors: OneNote (Business), Office 365 Outlook)
- The notebook must be stored in **OneDrive for Business or SharePoint**. The OneNote (Business) connector cannot see notebooks saved to a personal Microsoft account.
- A OneNote page (or a section of weekly pages) that contains your report content, ideally a **table** with columns: Action Item, Status, Priority, Next Steps, Owner
- Permission to send from the mailbox you plan to use

---

## Step 0 — Prepare the OneNote page

Keep it simple so the flow stays reliable:

1. Create a section called `Weekly Reports`.
2. Add a page per week, titled e.g. `Weekly Report 2026-11-30`.
3. On the page, put the engagement list in **one OneNote table**. Use the exact status words `In Progress`, `Open`, `On-Hold` (the stat cards in Version B count them).
4. Optional: put a one-paragraph summary in a line above the table. If you would rather write the summary in the flow, skip this.

> **Tip:** Avoid pasted images and embedded files on this page. OneNote returns images as protected links that will not display in a received email.

---

## Version A — Minimal (grab, send)

### 1. Trigger: Recurrence

- **Add a trigger** → *Recurrence*
- Interval `1`, Frequency `Week`
- On these days: `Monday`, at these hours: `8`, minutes: `0`
- Time zone: your local zone

For first tests, create a separate **Manually trigger a flow** version, or just use the **Test** button on the Recurrence flow.

### 2. List pages in a section

- **Add an action** → *OneNote (Business)* → **List pages in a section**
- Notebook Key: pick your notebook
- Section ID: pick `Weekly Reports`
- Order By: `lastModifiedDateTime desc`
- Top Count: `1`

### 3. Get page content

- **Add an action** → *OneNote (Business)* → **Get page content**
- Notebook Key / Section: same as above
- Page: choose **Enter custom value**, then in the expression tab use:

```
first(outputs('List_pages_in_a_section')?['body/value'])?['id']
```

If your connector version names the output differently, open the run history once and use the dynamic content picker to select the page **ID** from the list action. The step name inside `outputs('...')` must match your action name, with spaces replaced by underscores.

> **Simpler alternative:** if you reuse one living page every week, skip step 2 and pick that page directly from the dropdown in step 3.

### 4. Send an email (V2)

- **Add an action** → *Office 365 Outlook* → **Send an email (V2)**
- To: yourself for testing
- Subject: see expressions below
- Body: switch the editor to **code view (`</>`)** and insert the **Page content** dynamic value from step 3. Code view keeps the HTML intact.

Subject expression:

```
concat('Weekly Report - ', formatDateTime(utcNow(), 'MMMM d, yyyy'))
```

Run it with **Test → Manually**. Expect the OneNote page to arrive in your inbox, though possibly with odd spacing. Version B fixes that.

---

## Version B — Templated email

Start from Version A (steps 1–3), then **replace step 4** with the steps below.

### 4. Compose — `Body_Only`

OneNote returns a full HTML document. Extract only what is inside `<body>`:

```
substring(
  first(split(last(split(body('Get_page_content'), '<body')), '</body>')),
  add(indexOf(first(split(last(split(body('Get_page_content'), '<body')), '</body>')), '>'), 1)
)
```

If `body('Get_page_content')` returns nothing in your tenant, switch to the **Page content** dynamic value in its place.

### 5. Compose — `Clean_Body`

OneNote positions elements absolutely, which breaks email layout. Neutralize that:

```
replace(replace(replace(outputs('Body_Only'), 'position:absolute', 'position:static'), 'position: absolute', 'position:static'), 'width:', 'max-width:')
```

Optional extras, chain more `replace()` calls to restyle the OneNote table:

| Find | Replace with | Why |
| ---- | ------------ | --- |
| `<table ` | `<table width="100%" cellpadding="8" style="border-collapse:collapse;color:#e6e6e6;" ` | Full width, padding, light text on dark |
| `<td ` | `<td style="border-bottom:1px solid #555;vertical-align:top;" ` | Row dividers |

### 6. Compose — stat counts

Create four Compose actions (or four *Initialize variable* actions). Each counts how many times a status word appears in the page:

| Name | Expression |
| ---- | ---------- |
| `Count_InProgress` | `sub(length(split(outputs('Clean_Body'), 'In Progress')), 1)` |
| `Count_Open` | `sub(length(split(outputs('Clean_Body'), '>Open<')), 1)` |
| `Count_OnHold` | `sub(length(split(outputs('Clean_Body'), 'On-Hold')), 1)` |
| `Count_Total` | `add(add(outputs('Count_InProgress'), outputs('Count_Open')), outputs('Count_OnHold'))` |

> **Caveat:** this counts text matches, so the words `In Progress`, `Open`, or `On-Hold` must not appear anywhere else on the page (for example in Next Steps notes). `>Open<` matches only a table cell that contains just that word. If counts look off, tighten the match string or keep the counts in a SharePoint list or Excel table instead.

### 7. Compose — `Template`

Open [`flow/email-template.html`](../flow/email-template.html), copy the whole file, and paste it into a **Compose** action named `Template`. It contains these placeholders:

`[[DATE]]` `[[SUMMARY]]` `[[TOTAL]]` `[[INPROGRESS]]` `[[OPEN]]` `[[ONHOLD]]` `[[NEW]]` `[[UPDATED]]` `[[CONTENT]]`

Also edit the template's `YOUR TEAM NAME` and `CUSTOMER NAME` text for your engagement.

### 8. Compose — `Final_HTML`

Fill the placeholders:

```
replace(replace(replace(replace(replace(replace(replace(replace(replace(
  outputs('Template'),
  '[[DATE]]', formatDateTime(convertTimeZone(utcNow(), 'UTC', 'Central Standard Time'), 'MMMM d, yyyy')),
  '[[TOTAL]]', string(outputs('Count_Total'))),
  '[[INPROGRESS]]', string(outputs('Count_InProgress'))),
  '[[OPEN]]', string(outputs('Count_Open'))),
  '[[ONHOLD]]', string(outputs('Count_OnHold'))),
  '[[NEW]]', 'None'),
  '[[UPDATED]]', 'None'),
  '[[SUMMARY]]', concat('This week shows a total of ', string(outputs('Count_Total')), ' active tickets. ', string(outputs('Count_InProgress')), ' are in progress, ', string(outputs('Count_Open')), ' remain open, and ', string(outputs('Count_OnHold')), ' are on hold.')),
  '[[CONTENT]]', outputs('Clean_Body'))
```

Notes:

- Expressions accept line breaks, but if the editor complains, collapse it to one line.
- Change `'Central Standard Time'` to your time zone (Power Automate uses Windows time zone names).
- `[[NEW]]` and `[[UPDATED]]` are hard-coded to `None` here. Replace them with real values later (for example, text pulled from a second OneNote page or a SharePoint list).

### 9. Send an email (V2)

- **To:** recipients (start with yourself)
- **Subject:**

```
concat('Weekly Report - CUSTOMER NAME - ', formatDateTime(utcNow(), 'MMMM d, yyyy'))
```

- **Body:** in code view (`</>`), insert the output of `Final_HTML`
- **Advanced options → Importance:** Normal

> **Important for the SharePoint flow:** the existing filing flow only triggers on emails with **`Weekly Report`** in the subject. Note that "Weekly Engagement Report" does **not** match. Keep the literal phrase `Weekly Report` in the subject line, as above.

---

## Connecting this to the SharePoint flow

If you send the email **to yourself**, it lands in your inbox. Then:

1. Create (or reuse) the Outlook rule that moves emails with `Weekly Report` in the subject into your dedicated folder.
2. The Email-to-SharePoint flow triggers on that folder and saves the email as an `.html` file (no attachments, so it takes the body branch).

If you send to a distribution list that includes you, add yourself explicitly so a copy arrives in your mailbox. Outlook does not always deliver a sender copy of list mail the way the rule needs.

Alternatively, if you only want a record in SharePoint and no inbox hop, add a SharePoint **Create file** action after step 8 using `Final_HTML` as the file content, and skip the rule entirely.

---

## Testing checklist

1. Run the flow with **Test → Manually**.
2. Open **Run history** and confirm every action is green.
3. Click into `Body_Only` and `Final_HTML` outputs. If `Body_Only` is empty, the extraction expression did not match your page output.
4. Check the received email in **Outlook web** and **Outlook desktop**. Desktop Outlook ignores some CSS (rounded corners may appear square), which is expected.
5. Once happy, change **To** from yourself to the real recipients and turn on the schedule.

## Troubleshooting

| Symptom | Likely cause | Fix |
| ------- | ------------ | --- |
| Notebook doesn't appear in dropdown | Stored in a personal account, or on a SharePoint site you do not have access to | Move it to OneDrive for Business / SharePoint, or use **Enter custom value** with the notebook key |
| `Body_Only` is empty | Wrong action name inside `body('...')` | Match the name exactly (spaces become underscores), or use the dynamic content picker |
| Email shows raw HTML tags | Body editor was in text mode | Use code view (`</>`) in the Send action, or set Is HTML to Yes in the classic action |
| Layout is squashed or overlapping | OneNote absolute positioning left in the HTML | Make sure `Clean_Body` runs before the template fill |
| Stat counts are wrong | Status words appear elsewhere on the page | Tighten the `split` match strings, or source counts elsewhere |
| Images are broken | OneNote images are authenticated links | Avoid images on the page, or attach them as files |
| Existing SharePoint flow never fires | Subject does not contain `Weekly Report`, or the Outlook rule did not move it | Fix subject text; check the rule and the folder the trigger watches |
| Flow sends but "unauthorized" on OneNote | Connection signed in as a different account | Re-create the OneNote connection under the right account |

## Customizing

- **Send as a shared mailbox** — swap the action for *Send an email from a shared mailbox (V2)*.
- **Approval before sending** — insert *Start and wait for an approval* before the send step, and make the send conditional on *Approve*.
- **AI-written summary** — replace the hard-coded `[[SUMMARY]]` with an AI Builder prompt action that summarizes `Clean_Body` (requires a license that includes AI Builder).
- **Multiple customers** — loop over several sections, one per customer, using *List sections in a notebook* and *Apply to each*.

## Before you publish screenshots or exports

Same rule as the rest of this repo: blur or crop tenant names, customer names, email addresses, and ticket details before committing, and use placeholders like `CUSTOMER NAME`.
