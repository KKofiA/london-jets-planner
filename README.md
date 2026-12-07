# London Jets Marketing Planner

An internal marketing planning tool. It scores customers on recency, frequency and
monetary value, groups them, prices a campaign against its own cost, and runs a
controlled pilot with a significance test on the result.

Built for BANA 620 Capstone Phase III, Group 3.

## Files

```
index.html                                     the whole application
img/airport.png                                hero illustration
data/customers.csv                             3,000 anonymised London Jets case records
template/LondonJets_Customer_Import_Template.xlsx   import template for staff
template/customer_import_template.csv          the same template as plain CSV
```

Everything runs in the browser. There is no build step and no server. Two scripts load
from a CDN: a Google Fonts stylesheet, and SheetJS, which is what lets staff upload an
.xlsx file instead of a CSV. If a network blocks those, the page still works and the
import falls back to CSV with a message saying so.

## Hosting on GitHub Pages

### The quick way, no terminal

1. On GitHub, click **New repository**. Give it a name such as `london-jets-planner`,
   set it to **Public**, and leave every "Initialize with" box unticked.
2. On the empty repository page, click **uploading an existing file**.
3. Unzip this bundle, then drag `index.html`, `README.md`, `.nojekyll` and the three
   folders (`data`, `img`, `template`) onto the page together. Keep the folder structure
   exactly as it is. Commit.
4. Go to **Settings → Pages**. Under "Build and deployment" choose **Deploy from a
   branch**, pick `main` and `/ (root)`, and save.
5. Wait a minute or two. The site appears at
   `https://<your-username>.github.io/<repo-name>/`.

If the drag-and-drop misses the folders, upload `index.html` and `.nojekyll` first, then
use **Add file → Upload files** once per folder.

### The command line way

```bash
cd london-jets-planner           # the unzipped folder
git init -b main
git add .
git commit -m "London Jets Marketing Planner"
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then set Settings → Pages as in step 4 above.

### Things that will bite you

- **Keep the folder names exactly as they are.** GitHub Pages is case-sensitive, so
  `Data/` or `IMG/` will serve a page with no customers and no picture.
- **`.nojekyll` must be in the upload.** It is a hidden file, so some unzip tools and
  file pickers skip it. Without it GitHub runs the files through Jekyll, which is
  unnecessary here and can drop things. If your tools will not upload it, create it
  directly on GitHub with **Add file → Create new file**, name it `.nojekyll`, leave it
  empty, and commit.
- **Private repositories do not publish Pages on a free account.** Make the repository
  public, or upgrade.
- **The first deploy takes a minute or two.** A 404 straight after saving the Pages
  setting is normal. Reload after a couple of minutes.
- **Opening `index.html` by double-clicking it will not load the sample data.** Browsers
  block `fetch` on `file://` URLs. To test locally, run `python3 -m http.server 8000` in
  the folder and open `http://localhost:8000`.

## How the scoring works

Customers are sorted on each measure in turn and split into fixed bands. The most
recently purchasing fifth scores 5 for recency, the next fifth 4, down to 1. Frequency
is banded the same way. Spending is split into three bands scoring 5, 4 and 3, which is
the convention the London Jets case specifies.

A second engine using midpoint-rank quintiles is available from the Customers screen for
files whose row count is not a multiple of five. The two agree on roughly a quarter of
customers, so the course rules are the default.

## Importing your own data

One row per customer, never one row per transaction. Upload a `.csv`, `.xlsx` or `.xls`.
The template in `template/` uses the same column names a customer export already
produces (`CustID`, `Num_Games`, `Tot_Sales`, `LastTransYear`, `LastTransMonth` and so
on), so in most cases a file pastes straight in. The planner reads four fields and lets
you correct the matching before it scores anything:

| Field | What it looks for |
|---|---|
| Customer ID | `CustID`, `customer_id`, anything with an account or id in the name |
| Recency | a days-since column, or a year column and a month column it works the days out from |
| Frequency | `Num_Games`, `purchases`, visits, orders, transactions |
| Monetary | `Tot_Sales`, `total_spend`, revenue |

If the file has no days-since column but does carry the year and month of the last
transaction, the planner works the days out itself, counting back from the first of the
month after the latest transaction in the file.

It also picks up optional columns when they are present: customer type
(Personal/Business), average seats, fan club membership, sex, marital status, age, car
ownership and magazine subscription. These drive the filters, the dashboard tiles and
the Patterns screen. Income is read too, but only ever shown as a quartile band, never
as a figure against a customer.

Columns holding personal information are never read. Loading the raw case export with
names, addresses, phone numbers and income in it reproduces the sample figures exactly
and touches none of those fields.

## Limits worth stating

Scores are relative to whichever file is loaded, so a 5 means top fifth of that file
rather than an absolute standard. The campaign screen projects from assumptions you set
and is not a forecast. Only the controlled pilot measures what actually happened.
