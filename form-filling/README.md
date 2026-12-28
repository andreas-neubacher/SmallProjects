# CSV Form Filler

Standalone page (`form-filling.html`) that renders a form from a JSON definition and appends the entered row to a CSV file. Works on mobile browsers.

## Usage

Tap **Select form…** and pick a form JSON file from the device. It is stored in the browser and loaded automatically on every start, also in the installed app.

The app keeps its own copy of the CSV in the browser (IndexedDB) – browsers, especially Chrome on Android, can't reliably edit existing files in place.

- **Save** appends the entered row to the app's copy (created with the header row on first save, named after the form's `csv` property).
- **Import CSV…** loads an existing CSV file as the app's copy (replaces the current copy). If the browser can't read the file (`NotReadableError`), use **Paste CSV…** instead: copy the content from any text viewer and paste it.
- **Share CSV** sends the file to another app (Drive, mail, Files…) via the system share sheet; **Download CSV** saves it to the device (a `(1)` suffix is added if the name exists). Export regularly – clearing the browser data deletes the copy.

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

Any modern browser (the app only needs IndexedDB and file input). **Share CSV** uses the Web Share API where available and falls back to a download.

## Install on mobile (GitHub Pages)

The page ships a web manifest, icons and a service worker, so it can be installed as an app.

1. Repo Settings → Pages → Source: **GitHub Actions** (a workflow deploys on every push to `main`).
2. Open `https://andreas-neubacher.github.io/SmallProjects/form-filling/form-filling.html` on the phone.
3. Browser menu → *Install app* / *Add to Home screen*.

