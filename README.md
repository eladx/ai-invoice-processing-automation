# AI Invoice Processing Automation

## What This Does

Automatically reads vendor invoice emails, extracts key data (vendor, invoice number, amount, due date) using AI, logs everything to a tracking spreadsheet, and sends a Slack alert for any invoice due within 7 days.

## How It Works

1. Watches a labeled Gmail inbox for incoming vendor emails
2. Extracts PDF attachments from matching emails
3. Uploads the PDF and sends it to Gemini AI for structured data extraction
4. Compares the due date against today — flags anything due within 7 days
5. Logs every invoice to Google Sheets with a status (Due Soon / Upcoming)
6. Sends a Slack alert for urgent invoices only

## What This Does NOT Do

- Does not pay invoices automatically — this is tracking/alerting only
- Does not handle non-PDF attachments (images, Word docs) in its current version
- Requires the vendor email to be manually labeled, or auto-labeled via a Gmail filter based on keyword/sender

## Setup Requirements

- Gmail account with a filter routing vendor invoices to a dedicated label
- Google Sheets tracker with columns: Vendor, Invoice #, Amount Due, Due Date, Status
- Slack workspace connection for alerts
- Google Gemini API access (via Make.com's native integration)

## Known Limitations

- Relies on Gemini correctly reading the PDF — unusual invoice formats may need manual review
- Currently tested with English-language, single-page invoices

## Automation Flow

```
Gmail (Watch Emails, labeled "Vendor Invoices")
        │
        ▼
Gmail (List Attachments)
        │
        ▼
Google Drive (Upload File) ──► Gemini (Upload File)
        │
        ▼
Gemini (Extract Structured Data)
   → vendor_name, invoice_number, amount_due, due_date
        │
        ▼
     Router
    ┌───┴────┐
    ▼        ▼
Due Soon   Not Urgent (fallback)
(< 7 days)
    │        │
    ▼        ▼
 Sheets    Sheets
 + Slack   (log only)
  alert
```

## Tech Stack

Make.com · Gmail · Google Drive · Google Gemini AI · Google Sheets · Slack
