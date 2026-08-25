# Invoice generator

**A professional PDF invoice in 60 seconds. No account, no email address, no watermark.**

🔗 **[Live tool →](https://zackfounder.github.io/invoice-generator/)**

## Why

Every free invoice generator is free until the download button, at which point it wants an email address, or a signup, or it stamps its own logo on your invoice. You just need one PDF.

## Features

- Live preview that matches the PDF exactly
- Your business details, tax number and logo are remembered in this browser
- **Save & next invoice** bumps the invoice number and clears the client
- 8 currencies, configurable tax rate and label (VAT / GST / Sales tax…)
- `1 234,56` / `1,234.56` / `1.234,56` number formats
- Multi-page — long item lists flow onto page 2 with repeated headers
- Print directly, or export A4 PDF
- No watermark, ever

## How it works

The PDF is drawn coordinate-by-coordinate with [jsPDF](https://github.com/parallax/jsPDF) — no screenshotting an HTML page, so the text stays selectable and the file stays small. Your details live in `localStorage` and are never transmitted.

## Run it yourself

```bash
python3 -m http.server 8000
```

## Licence

MIT
