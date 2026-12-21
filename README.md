# QuietDesk — `fogstudiokr-lgtm.github.io`

The GitHub Pages home of QuietDesk, a small shelf of free tools that run entirely in the browser.

- `/` — hub page (`index.html`)
- `/cleartake/` — ClearTake: freelance take-home & invoice rate calculator
- `/clearmeta/` — ClearMeta: EXIF/GPS metadata remover and batch image resizer
- `/redactsafe/` — RedactSafe: client-side PDF redactor
- `/bindsafe/` — BindSafe: browser-only PDF merger, splitter and page organizer

Every tool is a single self-contained `index.html` plus its `og.png`. No CDN, no server-side code.
When adding a new tool folder, add its card to the root `index.html` and its URL to `sitemap.xml`, and make sure the tool's `canonical`, `og:url`, `og:image` and `twitter:image` point to `https://fogstudiokr-lgtm.github.io/<slug>/`.
