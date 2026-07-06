# PDF Builder — Visual Mail-Merge PDF Generator (Windows)

Design a fixed-layout document once, connect it to your data (CSV, Excel, or a
Teradata SQL query), and generate one pixel-perfect US-Letter PDF for every row
— named however you want, delivered as a zip.

## Getting started

1. Download `PDFBuilder-win64.zip` and **extract the whole folder** (don't run
   from inside the zip).
2. Double-click **`PDFBuilder.exe`** inside the extracted `PDFBuilder` folder.
3. A console window opens (that's the app's engine — keep it open) and your
   browser opens the builder at a local address like `http://127.0.0.1:8000`.
4. To quit, close the console window.

> **Windows SmartScreen:** the app is unsigned, so the first launch may show
> "Windows protected your PC." Click **More info → Run anyway**.

## Requirements

- Windows 10/11, 64-bit.
- Microsoft Edge or Google Chrome installed (used for PDF rendering — Edge is
  preinstalled on Windows, so normally nothing to do).
- No Python, Node, or other installs needed — everything is bundled, including
  the Teradata SQL driver (`teradatasql`) and ODBC support (`pyodbc`).

## Using the app

**1. Load data (left panel)**
- *Upload CSV / Excel*: pick a file; for multi-sheet workbooks choose the sheet.
- *Teradata*: two connection modes:
  - **Native** — enter host, username, password (uses the bundled Teradata SQL
    driver; nothing to install).
  - **System DSN** — pick a Teradata ODBC DSN already configured in Windows
    (requires the Teradata ODBC driver installed on your machine; the app
    lists your Teradata DSNs automatically).
  - Write your SQL in the query box and click *Run query*. One statement at a
    time; results are capped at 5,000 rows.
  - The *mock connector* checkbox serves built-in demo rows — handy for trying
    the app without any database.

**2. Design the layout (canvas)**
- *+ Text* / *+ Image* add boxes; drag to move, drag edges to resize.
- Style text in the right panel: font, size, bold/italic/underline/strikethrough,
  color, highlight, alignment, box fill.
- Insert `{Column_Name}` placeholders from the dropdown — they appear as chips
  that styling can't break apart.
- Multi-page templates: use the page tabs above the canvas.
- *Save JSON / Load JSON* in the top bar saves and restores your template; work
  is also auto-saved in the browser.

**3. Images**
- Upload images in the left panel. To show a different image per row, your
  dataset needs a column containing image filenames (e.g. `Logo_Path` column
  with values like `acme.png`), and you bind the image box to that column.
- Scaling options per image box: stretch, contain, or cover.

**4. Generate**
- Pick which column names the PDF files (or use row numbers).
- *Preview* renders a single row as a PDF so you can check the layout first.
- *Generate* builds every row's PDF and gives you a **Download zip** link.
- If some rows fail (e.g. a missing image), they're listed individually — the
  rest of the batch still completes.

## Where files live

Uploaded data, images, templates, and generated PDFs are stored under
`%LOCALAPPDATA%\PDFBuilder` (e.g. `C:\Users\you\AppData\Local\PDFBuilder`).

## Troubleshooting

- **Browser didn't open** — look at the console window for the
  `http://127.0.0.1:<port>` address and open it manually.
- **"No Chromium-based browser available"** — install Microsoft Edge or Google
  Chrome.
- **Teradata DSN mode shows no DSNs** — the Teradata ODBC driver and a System
  DSN must be configured in Windows (ODBC Data Sources, 64-bit).
- **Port in use** — the app automatically picks the next free port; check the
  console for the actual address.
