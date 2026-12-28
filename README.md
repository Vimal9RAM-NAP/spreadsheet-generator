<div align="center">
  <img src="assets/logo-banner8.png" alt="ActiveTabs — Parse, Process, Organize" width="100%">
</div>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/SheetJS-217346?style=flat-square&logo=microsoftexcel&logoColor=white">
</p>

**Turn raw text into structured spreadsheets.**

*ActiveTabs is a lightweight, browser-based tool that transforms raw text, Markdown tables, delimited data, and JSON arrays into structured spreadsheet data. Preview your results, organize multiple tables into separate sheets, and export your data in commonly used formats.*

## Features

- **Multiple Input Formats** — Parse Markdown tables, JSON arrays, and delimited text.
- **Automatic Delimiter Detection** — Detect comma, tab, semicolon, and pipe-separated data.
- **Live Data Preview** — See parsed results update as you type or change parsing settings.
- **Multi-Sheet Management** — Create, switch between, and remove individual sheets.
- **Automatic Table Separation** — Detect multiple Markdown-style table blocks and organize them into separate sheets.
- **Flexible Headers** — Choose whether the first row represents column headers.
- **Multiple Export Formats** — Download data as Excel, CSV, or JSON.
- **Browser-Based Processing** — Parse and export data directly in your browser without requiring a backend.

## Supported Formats

| Input | Output |
|---|---|
| Markdown Tables | Excel (.xlsx) |
| JSON Arrays | CSV (.csv) |
| CSV | JSON (.json) |
| TSV | |
| Semicolon-Separated Text | |
| Pipe-Separated Text | |

## Tech Stack

- HTML5
- CSS3
- JavaScript
- SheetJS — Excel workbook generation
- JSZip — Included as a project dependency

## How to Use

1. Open ActiveTabs in your browser.
2. Paste your raw text, Markdown table, delimited data, or JSON array into the input panel.
3. Select a parsing format or use Auto Detect.
4. Configure the header and multi-table detection options.
5. Review the generated spreadsheet in the preview panel.
6. Create additional sheets if needed.
7. Choose Excel, CSV, or JSON from the download menu.

## Running Locally

Clone the repository:

```bash
git clone https://github.com/Vimal9RAM-NAP/ActiveTabs.git
```

Navigate into the project directory:

```bash
cd ActiveTabs
```

Open `index.html` in your browser.

*The project uses CDN-hosted dependencies, so an internet connection is required to load those libraries.*

## Project Structure

```text
ActiveTabs/
│
├── index.html
├── style.css
│
└── js/
    ├── app.js
    ├── parser.js
    └── exporter.js
```

## License

This project is open source and available under the `MIT License`
