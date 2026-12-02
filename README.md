# ConvertPDF.pro — Invoice PDF to JSON API Examples

Ready-to-use workflows and code snippets for extracting structured JSON (vendor, invoice number, dates, totals, and line items) from PDF invoices using [ConvertPDF.pro](https://www.convertpdf.pro).

- **Free API Trial:** 25 pages free, no credit card required ([Get started](https://www.convertpdf.pro/automation))
- **Pricing:** Pay-as-you-go packs starting at $14.99 for 500 pages ($0.03/page) — [View Pricing](https://www.convertpdf.pro/pricing)
- **No-Code Guides:** [Zapier](https://www.convertpdf.pro/zapier) · [Make](https://www.convertpdf.pro/make) · [n8n](https://www.convertpdf.pro/n8n)

## How the API works

One endpoint, JSON in and JSON out — there is no file-upload (multipart) endpoint:

- `POST https://www.convertpdf.pro/api/v1-extract`
- Header: `Authorization: Bearer YOUR_API_KEY` — a paid key (`cpk_...`) or a free trial key (`tpk_...`, 25 pages), created on the [Automation page](https://www.convertpdf.pro/automation)
- Body (JSON): `{ "template": "invoice", "pdfBase64": "<the PDF as base64 text>" }`
- Response: one JSON object with `ok`, `data.vendor`, `data.invoice_number`, `data.invoice_date`, `data.due_date`, `data.currency`, `data.total`, `data.line_items`, plus `needs_review` and `remaining_pages`.

## Quick Start (cURL)

The API takes the PDF as base64 inside a JSON body, so first build the request body, then POST it:

```bash
printf '{"template":"invoice","pdfBase64":"%s"}' "$(base64 < invoice.pdf | tr -d '\n')" > request.json

curl -s https://www.convertpdf.pro/api/v1-extract \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d @request.json
```

You get back one JSON object with the invoice values under `data` (`vendor`, `invoice_number`, `invoice_date`, `total`, `line_items`, and more).

## Included Workflows

### `n8n-gmail-invoice-to-sheets.json` — Gmail PDF Invoice to Google Sheets

An importable n8n workflow with four nodes in a chain:

1. **Gmail Trigger (Invoice PDFs)** — watches Gmail for incoming emails matching `has:attachment filename:pdf invoice` and downloads the PDF attachment.
2. **Extract From File (PDF to Base64)** — "Move File to Base64 String": converts the PDF attachment (binary field `attachment_0`) into a base64 string in the `data` field. The ConvertPDF.pro API accepts JSON only, so this step is required — the workflow does **not** upload the file itself.
3. **ConvertPDF.pro Extract JSON** — HTTP Request (POST) to `https://www.convertpdf.pro/api/v1-extract` with the `Authorization: Bearer` header and a JSON body of `{ "template": "invoice", "pdfBase64": <base64 from step 2> }`. Structured invoice JSON comes back.
4. **Append to Google Sheets** — appends one row per invoice with `vendor`, `invoice_number`, `invoice_date`, `due_date`, `currency`, `total`, `needs_review`, and `remaining_pages`.

### Before you import / Setup

1. **Get an API key** on the [Automation page](https://www.convertpdf.pro/automation) (free trial key = 25 pages, no credit card). In the workflow, replace `YOUR_CONVERTPDF_PRO_API_KEY` in the "ConvertPDF.pro Extract JSON" node header with your key — or better, store the key in an n8n Header Auth credential and select it on that node, rather than leaving the key typed into the node.
2. **Replace `YOUR_GOOGLE_SHEET_ID`** in the "Append to Google Sheets" node with your Google Sheet's ID.
3. **Create a sheet named `Invoices`** in that spreadsheet, with this header row in row 1 (it matches the workflow's column mapping):

   `vendor | invoice_number | invoice_date | due_date | currency | total | needs_review | remaining_pages`

   If n8n prompts you to map columns when you first open the Sheets node, map each column to the matching field from the ConvertPDF.pro response (`data.vendor`, `data.invoice_number`, etc.).
4. **Connect your credentials in n8n** — a Gmail credential on the trigger node and a Google Sheets credential on the Sheets node.
5. **Binary field name:** the workflow expects the Gmail attachment under the binary field `attachment_0`, and the Extract From File node is set to read exactly that field. If your Gmail node names the attachment binary field differently, change the "Input Binary Field" on the Extract From File node to match — that is the only field you need to touch.
6. Run one test invoice through the workflow before relying on it.

## Links

- Live Interactive Invoice Demo: https://www.convertpdf.pro
- Pricing & Credit Packs: https://www.convertpdf.pro/pricing
- Automation / API Keys: https://www.convertpdf.pro/automation
