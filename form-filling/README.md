# CSV Form Filler

Standalone page (`form-filling.html`) that renders a form from a JSON definition and appends the entered row to a CSV file. Works on mobile browsers.

## URL parameters

`form-filling.html?form=form.json&csv=data.csv`

- `form`: URL of the JSON form definition (relative to the page). Default `form.json`.
- `csv`: CSV file name (suggested name in the save dialog). Default `data.csv`.

Both can be edited on the page; the URL is updated so it can be bookmarked again.

## JSON format

```json
{
  "title": "Expenses",
  "fields": [
    { "name": "date", "label": "Date", "type": "date" },
    { "name": "note", "label": "Note", "type": "text", "required": true },
    { "name": "category", "label": "Category", "type": "select", "options": ["Food", "Travel"] },
    { "name": "tags", "label": "Tags", "type": "multiselect", "options": ["Work", "Private"] }
  ]
}
```

| Property | Applies to | Meaning |
|---|---|---|
| `name` | all | CSV column header (required) |
| `label` | all | Label shown in the form (defaults to `name`) |
| `type` | all | `date`, `text`, `select`, `multiselect` (default `text`) |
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
2. Open `https://andreas-neubacher.github.io/SmallProjects/form-filling/form-filling.html?form=form.json&csv=data.csv` on the phone.
3. Browser menu → *Install app* / *Add to Home screen*.

Put your own form JSON next to the page (or use a full URL in `form`) and bookmark/install with that URL parameters.
