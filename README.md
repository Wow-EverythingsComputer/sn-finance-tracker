# Finance Tracker — a Standard Notes editor

A lightweight spreadsheet-style editor for Standard Notes. When you add a new entry it
**auto-fills the Date with today's date** — and you can always type over it.

Default columns: **Date · Description · Amount · Category · Notes**, with a running total
at the top. Data is stored as JSON inside the note (encrypted & synced like any other note).

---

## 1. Put the files online (free, with GitHub Pages)

You only need to host two files: `index.html` and `ext.json`.

### Option A — GitHub website (no command line)
1. Go to <https://github.com/new> and create a **public** repo named `sn-finance-tracker`.
2. On the new repo page, click **uploading an existing file**.
3. Drag in `index.html`, `ext.json` (and this `README.md` if you like). Click **Commit changes**.
4. Open **Settings → Pages**. Under **Source**, choose **Deploy from a branch**, pick branch
   **main** and folder **/ (root)**, then **Save**.
5. Wait ~1 minute. Your install link will be:

   ```
   https://wow-everythingscomputer.github.io/sn-finance-tracker/ext.json
   ```

### Option B — command line (git + GitHub CLI)
```bash
cd ~/Projects/sn-finance-tracker
git init && git add . && git commit -m "Finance Tracker plugin"
gh repo create sn-finance-tracker --public --source=. --push
```
Then enable Pages: **Settings → Pages → Deploy from a branch → main → /(root)**.

---

## 2. Install it in Standard Notes
1. Open **Standard Notes → Preferences**.
2. Scroll to the bottom to **Install Custom Plugin** (some versions: *Advanced Options →
   Install External Package*).
3. Paste your link:
   ```
   https://wow-everythingscomputer.github.io/sn-finance-tracker/ext.json
   ```
4. Click **Install**.

---

## 3. Use it
1. Create a new note (or open your finance note).
2. Open the editor menu for that note and switch it to **Finance Tracker**.
3. Click **+ Add entry** — the Date fills with today automatically. Type over it for a different date.

---

## Customise
Edit the `CONFIG` block near the top of `index.html`:
```js
const CONFIG = {
  columns: ["Date", "Description", "Amount", "Category", "Notes"],
  dateColumn: "Date",            // which column auto-fills with today's date
  amountColumn: "Amount",        // which column is summed for the total
  currency: "£",                 // change to "$", "€", or "" for none
  suggestColumns: ["Category"],  // columns that auto-suggest previously used values
};
```
Tip: use a **negative** Amount (e.g. `-3.50`) for expenses so the total nets out.
After editing, re-upload / commit the file so GitHub Pages picks up the change.

---

## Import existing entries
Your data lives as JSON in the note, shaped like this:
```json
{ "v": 1, "rows": [
  { "Date": "2026-06-01", "Description": "Coffee", "Amount": "-3.50", "Category": "Food", "Notes": "" }
] }
```
If you already have a finance spreadsheet, hand it over and I'll convert it to this shape.

---

## A note on privacy
For simplicity this editor loads its helper library (`sn-extension-api`) and a theme stylesheet
from public CDNs (esm.sh, jsDelivr) when it opens. If you'd rather it load **nothing** external,
those files can be vendored into the repo so everything is fully self-contained — ask and I'll
do that. Third-party plugins aren't reviewed by Standard Notes, so only install ones whose source
you trust; the entire source of this one is the two files in this repo.
