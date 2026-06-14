# Google Sheet → Gmail Automation

No-code n8n pipeline that reads a Google Sheet and automatically sends personalised emails — zero manual effort.

## Tech Stack
n8n · Google Sheets API · Gmail API · Workflow Automation

## How It Works
1. **Schedule Trigger** — runs every 5 minutes
2. **Read Google Sheet** — fetches all rows
3. **Filter** — only processes rows where `Status = "Send"`
4. **Gmail Node** — sends personalised email using Name, Email, Subject, Message columns
5. **Update Sheet** — marks row as `Sent` to prevent duplicate sends

## Google Sheet Format
| Name | Email | Subject | Message | Status |
|------|-------|---------|---------|--------|
| Sara | sara@email.com | Hello | Your message here | Send |

## Setup
1. Import `workflow.json` into your n8n instance
2. Connect Google Sheets and Gmail credentials
3. Replace `YOUR_GOOGLE_SHEET_ID` with your sheet's ID
4. Activate the workflow ✅

---
*BS Artificial Intelligence — BIIT Rawalpindi · 2026*
