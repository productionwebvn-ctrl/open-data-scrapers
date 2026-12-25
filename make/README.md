# Make.com scenario blueprints for our Apify Actors

Three scenario blueprints that mirror the n8n templates in `../n8n/`. Each file is a Make
"blueprint" (`name` + `flow` + `metadata`) that you import into an empty scenario. Connections
are never part of a blueprint, so every Apify / Google Sheets / Slack module asks you to pick a
connection after import.

| File | Flow | Schedule to set |
|---|---|---|
| `new-jobs-to-slack.json` | Apify **Run an Actor** (company-jobs-tracker, `onlyNew: true`) → Apify **Get Dataset Items** → Slack **Create a Message** (filter: title exists) | every 12 h |
| `grants-to-google-sheets.json` | Apify **Run an Actor** (grants-gov-scraper, `onlyNew: true`) → **Get Dataset Items** → Google Sheets **Add a Row** (tab `Grants`) | weekly, Monday 08:00 |
| `contacts-to-verified-emails.json` | Apify **Run an Actor** (website-contact-finder) → Apify **Run an Actor** (email-validator, `inputDataset` = dataset of step 1, `emailField: "emails"`) → **Get Dataset Items** → Google Sheets **Add a Row** (tab `Emails`, filter: score ≥ 70) | on demand / daily |

Differences from the n8n versions: Make's "Get Dataset Items" already returns one bundle per
item, so no Iterator or Code node is needed. In the contacts flow the validator reads the contact
finder's dataset directly (`inputDataset` + `emailField: "emails"`, `keepSourceFields: true`),
so the company (`source.website`, `source.companyName`) travels with every verdict; the n8n
version needed a Code node and an Aggregate node for that. The grants flow appends rows (Make
has no "append or update"); duplicates are avoided by the Actor's `onlyNew: true`, not by the sheet.

## Import

1. In Make: **Scenarios → + Create a new scenario** (leave it empty).
2. Top toolbar, three dots (⋯) → **Import blueprint** → **Choose File** → the `.json` → **Save**.
   (Alternative: open the JSON in a text editor, copy it, right-click the canvas → **Paste**.)
3. Click each module and select a connection:
   * Apify modules: **Add** → sign in with OAuth or paste an API token from
     https://console.apify.com/settings/integrations.
   * Google Sheets: Google account; then re-select the **Spreadsheet** (the placeholder
     `REPLACE_WITH_YOUR_SPREADSHEET_ID` must be replaced) and keep the **Sheet** name
     (`Grants` / `Emails`). The first row of that tab must contain headers, because
     `includesHeaders` is on. Suggested headers are below.
   * Slack: a bot connection whose bot is a member of the target channel; re-select the
     **Channel** (placeholder `REPLACE_WITH_YOUR_CHANNEL_ID`).
4. Open the first Apify module and check that the Actor is selected and the **Input JSON**
   shows our example input. If the Actor picker shows "Apify Store Actors" but the field is
   empty, search the Actor by name and paste the input again (see "Input JSON" below).
5. Click **Run once** with the tiny test input (below). Open each module's output bubble to see
   the bundles.
6. Set the schedule (clock icon on the first module → **Schedule setting**): every 12 hours,
   or weekly Monday 08:00, as in the table. Turn the scenario **ON**.

### Sheet headers

* `Grants`: `opportunityNumber | title | agency | status | openDate | closeDate | awardCeiling | url`
* `Emails`: `email | status | score | risk | reason | website | company`

### Input JSON (copy into the Apify module if the import loses it)

```json
{ "companies": ["stripe", "https://boards.greenhouse.io/vercel", "https://jobs.lever.co/plaid"],
  "keywords": ["engineer", "data"], "onlyNew": true, "maxItems": 200, "descriptionFormat": "text" }
```
```json
{ "keywords": ["climate", "water", "rural health"], "statuses": ["posted", "forecasted"],
  "onlyNew": true, "includeDetails": true, "maxItems": 200 }
```
```json
{ "websites": ["https://www.shopify.com", "https://www.notion.so", "https://www.basecamp.com"],
  "maxPagesPerWebsite": 5, "verifyEmails": true, "onlyWithContacts": true }
```
Second Actor of the contacts flow (the mapping `{{1.defaultDatasetId}}` must stay a mapped value):
```json
{ "inputDataset": "{{1.defaultDatasetId}}", "emailField": "emails", "keepSourceFields": true,
  "checkDns": true, "removeDuplicates": true }
```

## Test with a tiny input

* Jobs: `companies: ["https://boards.greenhouse.io/vercel"]`, `keywords: ["engineer"]`,
  `maxItems: 10`, and **`onlyNew: false`** for the very first test, otherwise the second test run
  returns nothing (the Actor remembers what it already returned). Expect ≤ 10 Slack messages.
* Grants: `keywords: ["water"]`, `maxItems: 10`, `includeDetails: false` for the first test
  (details make the run longer). Expect ≤ 10 rows.
* Contacts: `websites: ["https://www.basecamp.com"]`, `maxPagesPerWebsite: 3`. Expect one contact
  row → a handful of verdict rows, of which those with score ≥ 70 land in the sheet.

Each run costs Apify compute only (fractions of a cent at these sizes) plus Make operations:
1 per module execution, i.e. roughly 2 + number of items.

## Limits to know

* **Synchronous runs are capped at 120 s** by the Apify app for Make ("Run synchronously" waits at
  most 120 s). Keep `maxItems` small (≤ 200 jobs, ≤ 100 grants with details, ≤ 10 websites per
  run). For bigger jobs use the asynchronous pattern: schedule the Actor in Apify Console and
  start the Make scenario with the Apify trigger **Watch Actor Runs** → **Get Dataset Items**
  (`{{1.defaultDatasetId}}`) → same destination module.
* **Get Dataset Items** returns at most `limit` items per run (set to 200 / 500 / 1000). Raise it
  or add a second call with **Offset** for larger datasets.
* The `scheduling` block in the JSON is informational; Make keeps the schedule in the scenario
  settings, so set it in the UI after import (step 6).
* The blueprints were written from Make's documentation and from exported blueprints shared in
  the Make community; they were **not imported into a Make account yet**. If a module shows a
  warning after import, open it, re-select the same option and save — the mapped values stay.
* Google Sheets **Add a Row** needs the header row to exist; it does not create the tab.
* Slack: the bot must be invited to the channel (`/invite @YourBot`), otherwise Make reports
  "Channel not found".
