# Invoice Parsing Automation

An n8n workflow that reads new PDF invoices from Google Drive, logs the details in Google Sheets and emails the billing team.

## Demo
https://github.com/user-attachments/assets/a9583dfb-30d2-4cc5-855d-d16895b80f9d

## Step by step

### 1. Google Drive Trigger
Checks a chosen Drive folder every minute and starts the workflow when a new file is added.

### 2. Download file
Downloads the new invoice from Drive.

### 3. Extract from File
Pulls the text out of the PDF.

### 4. Information Extractor
Uses Google Gemini to find the invoice number, vendor name, invoice date, due date, total amount and currency.

- **Google Gemini Chat Model:** the AI model connected to this step.

### 5. Add Invoice to DB
Adds the extracted details as a new row in the `Invoices` tab of a Google Sheet.

### 6. Message a model
Asks Gemini to write a short email saying a new invoice needs review.

### 7. Send a message
Sends that email to the billing team through Gmail.

## Tools
n8n, Google Drive, Google Sheets, Gmail, Google Gemini

## Setup
1. Import `invoice_parsing_workflow.json` into n8n.
2. Create a Drive folder for invoices and select it in the trigger.
3. Add an `Invoices` tab with these headers: `invoice_number`, `vendor_name`, `invoice_date`, `due_date`, `total_amount`, `currency`.
4. Select your Google Sheet and replace `BILLING_TEAM@example.com`.
5. Connect Google Drive, Sheets, Gmail and Gemini credentials.
6. Upload a sample invoice and run the workflow.

## Limitations
- Works with PDFs that have selectable text, not scanned images.
- Extracted amounts should be checked by a person.
