# QuietDesk

QuietDesk is a small shelf of free, browser-only tools. Every tool is a single self-contained HTML page that does its work inside your browser tab: your files are never uploaded, there is no account, and there is no server-side code. It covers PDF to image conversion, JPG to PDF conversion, invoices and receipts, time cards, PDFs, photos, freelance rates, insurance certificates, restaurant vendor price tracking, and restaurant plate costs and menu margins.

**Live site:** https://fogstudiokr-lgtm.github.io/

## Tools

| Tool | What it does | Page |
| --- | --- | --- |
| ClearTake | Freelance take-home pay calculator: work backward from the take-home you want to the invoice amount, fees, tax reserve and hourly rate you need. | [/cleartake/](https://fogstudiokr-lgtm.github.io/cleartake/) |
| ClearMeta | Removes EXIF, GPS, XMP and IPTC metadata from JPG, PNG and WebP photos, then batch resizes, converts and zips them. | [/clearmeta/](https://fogstudiokr-lgtm.github.io/clearmeta/) |
| RedactSafe | Redacts a PDF for real: each page is flattened to pixels with the boxes burned in, rebuilt as a new PDF with zero recoverable text, and checked. | [/redactsafe/](https://fogstudiokr-lgtm.github.io/redactsafe/) |
| BindSafe | Merges, splits, reorders, rotates and extracts PDF pages on one thumbnail board. | [/bindsafe/](https://fogstudiokr-lgtm.github.io/bindsafe/) |
| SignSafe | Signs and fills a PDF: draw, type or upload a signature, add initials, dates, text and checkmarks, strip metadata, then download a verified signed copy. | [/signsafe/](https://fogstudiokr-lgtm.github.io/signsafe/) |
| Clockwick | Time card calculator with lunch and overtime: daily totals in h:mm and decimal, punch rounding, weekly or daily overtime, estimated gross pay, print and CSV. | [/clockwick/](https://fogstudiokr-lgtm.github.io/clockwick/) |
| Duenook | Free invoice and receipt generator: line items, discount, tax, shipping, logo, live preview and a real Letter or A4 PDF download with selectable text. | [/duenook/](https://fogstudiokr-lgtm.github.io/duenook/) |
| Snapwick | JPG to PDF converter for JPG, PNG and WebP photos: reorder, rotate, Fit to image / Letter / A4 / Legal, margins, Original/High/Medium/Small quality and downscale, with EXIF and GPS metadata stripped before embedding. | [/snapwick/](https://fogstudiokr-lgtm.github.io/snapwick/) |
| PagePress | PDF to JPG, PNG and WebP converter: page thumbnails with selection, 1x / 2x / 3x (72 / 144 / 216 dpi), quality 40–100, file name prefix, single downloads or one ZIP built in the browser. | [/pagepress/](https://fogstudiokr-lgtm.github.io/pagepress/) |
| CertNook | COI expiry tracker for subcontractors and vendors: GL, Workers' Comp and Auto expiry dates and limits, expired / 7 / 14 / 30 day status, limit shortfall flags, renewal email drafts, CSV import with column mapping, Renew +1 year, audit CSV, JSON backup, 1-page print. Saved in this browser's localStorage. | [/certnook/](https://fogstudiokr-lgtm.github.io/certnook/) |
| StayAudit | OTA commission statement checker: Booking.com or Expedia CSV export or pasted table with column auto-detection and manual mapping, contract rate 10–25%, flags cancelled stays, no-shows, duplicates, tax or breakfast in the base and above-rate fees, objection letter with copy, flagged CSV and print report. | [/stayaudit/](https://fogstudiokr-lgtm.github.io/stayaudit/) |
| CrateWatch | Vendor price creep tracker for restaurants: upload or paste distributor invoices (auto column detection + manual mapping), flags unit price increases at a 5% or 10% threshold, shrinkflation via pack-size math, and new or raised delivery/fuel/small-order fees; annual added spend, renegotiation email with one-click copy, editable ledger, CSV report, ledger CSV, print report and JSON backup. Saved in this browser's localStorage. | [/cratewatch/](https://fogstudiokr-lgtm.github.io/cratewatch/) |
| PlateMargin | Restaurant plate cost and menu margin calculator: ingredient purchase price, pack size, unit conversion (lb, oz, kg, g, L, ml, fl oz, cup, qt, gal, ea, dozen), usage and yield %, plate cost, food cost % at your price, suggested menu price for a 25–35% target with .50 / $1 / .99 / .49 rounding, contribution margin, weekly to monthly sales, menu mix summary with weighted food cost, menu and recipe CSV, JSON backup, 1-page recipe cost sheet and menu summary. Saved in this browser's localStorage. | [/platemargin/](https://fogstudiokr-lgtm.github.io/platemargin/) |

## How it works — and how to check it yourself

1. Open any tool and add a file.
2. Open your browser's developer tools (F12) and pick the Network tab.
3. Do the work: nothing is uploaded. Once a page has loaded, the tool also keeps working with your connection switched off.

There are no CDNs, no third-party scripts and no analytics. Fonts, icons and the PDF engines are bundled into each page.

## Repository layout

- `index.html` — the QuietDesk hub
- `cleartake/`, `clearmeta/`, `redactsafe/`, `bindsafe/`, `signsafe/`, `clockwick/`, `duenook/`, `snapwick/`, `pagepress/`, `certnook/`, `stayaudit/`, `cratewatch/`, `platemargin/` — the thirteen tools (each a single `index.html` plus `og.png`)
- `about.html`, `privacy.html` — project and privacy pages
- `sitemap.xml`, `robots.txt`, IndexNow key file, `404.html`, `.nojekyll`

## Development notes

The site is served by GitHub Pages from `main`. When adding a tool folder, add its card to the root `index.html`, add its URL to `sitemap.xml`, and make sure the tool's `canonical`, `og:url`, `og:image` and `twitter:image` point to `https://fogstudiokr-lgtm.github.io/<slug>/`. Tool pages also carry a "More free tools from QuietDesk" section and footer links to Privacy and About; keep both on new pages.

## License

MIT — see [LICENSE](LICENSE).
