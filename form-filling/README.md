# CSV Form Filler

Standalone page (`form-filling.html`) that renders a form from a JSON definition and appends the entered row to a CSV file. Works on mobile browsers.

## Usage

Tap **Select form…** and pick a form JSON file from the device. It is stored in the browser and loaded automatically on every start, also in the installed app.

**Select CSV…** chooses the CSV to write to; **Save** then appends the entered row to it.

- Desktop Chrome/Edge: the existing file is opened directly and written in place (the browser asks to allow editing once per session; choose "Allow on every visit" if offered).
- Android Chrome (can't open files for writing): the file's content is imported into an in-app copy; **Save** appends to that copy and **Download CSV** exports the full file (the download may get a `(1)` suffix if the name exists).
- **Paste CSV…** is a fallback when the browser refuses to read the file (`NotReadableError`): copy the file content from any text viewer and paste it; it becomes the in-app copy, named after the form's `csv` property.
- Without a selected CSV, **Save** creates one (save dialog where supported, otherwise an in-app copy).

The **Entries** list at the bottom of the page shows the rows of the selected CSV (oldest first) and refreshes after every save.

The form and CSV selection are remembered and restored on the next start.

The optional top-level `"csv"` property sets the suggested CSV name; otherwise it is the JSON file name with `.csv`.

## JSON format

```json
{
  "title": "Expenses",
  "fields": [
    { "name": "submitted", "type": "submissiondate" },
    { "name": "date", "label": "Date", "type": "date" },
    { "name": "note", "label": "Note", "type": "text", "required": true },
    { "name": "category", "label": "Category", "type": "select", "options": ["Food", "Travel"] },
    { "name": "tags", "label": "Tags", "type": "multiselect", "options": ["Work", "Private"] }
  ]
}
```

| Property | Applies to | Meaning |
|---|---|---|
| `type: "submissiondate"` | – | Not shown in the form; automatically filled with the current date (`YYYY-MM-DD`) when the row is appended. Use it next to a normal `date` field to tell the date entered by the user from the submission date. |
| `name` | all | CSV column header (required) |
| `label` | all | Label shown in the form (defaults to `name`) |
| `type` | all | `date`, `text`, `select`, `multiselect`, `submissiondate` (default `text`) |
| `required` | all | Value must be non-empty |
| `default` | all | Initial value (`date` defaults to today) |
| `options` | select, multiselect | List of allowed values |
| `multiline` | text | Use a multi-line text area |
| `separator` | multiselect | Joins selected values (default `\|`) |

## CSV format

- One column per field, in field order; header row = field `name`s.
- Date as `YYYY-MM-DD`; multiselect values joined with `|`.
- Cells containing `,`, `;`, quotes, or line breaks are quoted (`"` doubled); lines end with CRLF.
- A header row is written only if the file is empty/new; otherwise the row is appended.

## Browser support

Browsers with the File System Access API (Chrome/Edge, desktop and Android) ask once for the CSV file and append to it directly. Other browsers (e.g. iOS Safari, Firefox) collect rows in the page and offer "Download collected CSV".

If the page is opened from a local file, `fetch` of the JSON may be blocked; use "Choose JSON from device…" or serve the folder over HTTP.

## Install on mobile (GitHub Pages)

The page ships a web manifest, icons and a service worker, so it can be installed as an app.

1. Repo Settings → Pages → Source: **GitHub Actions** (a workflow deploys on every push to `main`).
2. Open `https://andreas-neubacher.github.io/SmallProjects/form-filling/form-filling.html` on the phone.
3. Browser menu → *Install app* / *Add to Home screen*.

