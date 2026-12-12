# How to add YOUR files — only you can add them

Placeholders were removed. Work Samples and Credentials start empty.
**You** add your own files with the owner-only ADMIN button.

## Easiest way: the ADMIN button (owner only)

1. Open `index.html`.
2. Bottom-right corner: click **🔒 ADMIN**.
3. First time only: create your admin password (at least 4 characters,
   typed twice). Remember it — it is saved only in this browser.
4. Click **🔓 ADMIN** again later and enter your password to unlock.
5. Once unlocked, add buttons appear **only for you** in:
   - **06 Accomplishments** → `+ ADD ACCOMPLISHMENT`
   - **07 Work Samples** → `+ ADD WORK SAMPLE / DOCUMENT`
   - **08 Credentials** → `+ ADD DOCUMENT / CERTIFICATE`
6. Fill in title/description, choose a file (PDF, photo, video, document)
   **or** paste a link (Canva, Drive, etc.), then SAVE.
7. Added items are listed at the bottom under **YOUR ADDED ITEMS**,
   where you can DELETE them. Click **🔓 ADMIN · LOG OUT** to hide
   all add buttons again. Visitors never see any add button.

### Important — where “saved” means

Admin-added files are saved in **this browser on this device**
(IndexedDB). They reappear when you open this page here again, but
they do **not** travel with the HTML file to another phone/computer.
To show a file to other people anywhere, also keep it in the
`assets/` folders below (or send it to me and say “wire up my files”).

## Permanent way: assets/ folders + one line of code

```
Portfolio/
├── index.html
├── assets/
│   ├── samples/        ← WORK SAMPLES (OJT photos, reports, videos…)
│   └── credentials/    ← DOCUMENTS (diploma, TOR, licenses, certificates…)
└── ADD-YOUR-FILES.md
```

Save the file in the right folder (names without spaces, e.g.
`tesda-nc2.pdf`, `ojt-day1.jpg`), then get one line added in the
`FILES` / `CREDENTIALS` lists inside `index.html` — or just tell me
“wire up my files” and I will add the lines for you.

Clicking a card opens PDFs/photos/videos inside the page; links
open the original in a new tab.

## Print / PDF

Click **PRINT / PDF** (top right) → “Save as PDF”.
Admin buttons never appear in print.
