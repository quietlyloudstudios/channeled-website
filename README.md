# Channeled — band website

One file (`index.html`) plus a `media/` folder. No build step.

## Add your stuff (drop files into `media/` with these exact names)
| File | What it does |
|---|---|
| `media/logo.png` | Your NN logo (transparent PNG). Replaces the drawn NN in the hero. |
| `media/channeled.mp3` | The song that plays when someone presses "Turn the sound on". |
| `media/hero.mp4` | Optional: an MP4 copy of the music video. Plays smoother than YouTube. If missing, the YouTube video plays instead. |
| `media/member1.jpg` … `member4.jpg` | Band photos (portrait, about 4:5). |

## Change the words, dates and links
Open `index.html`, find `const CONFIG` near the bottom. Edit the bio, members, shows, releases,
socials and contact emails there. Set `SAMPLE = false` when done to hide the "sample" notes.

## Contact + newsletter forms
Make a free form at formspree.io and paste its URL into `formEndpoint` in CONFIG.

## Hosting (free)
- **Netlify Drop**: drag the whole folder onto app.netlify.com/drop. Done.
- **GitHub Pages**: push the folder to a repo, turn on Pages.
- Then point your own domain (e.g. channeledband.com) at it.
Google Sites can't run a custom site like this — it only allows small embedded blocks.

## Managing tour dates with Google Sheets
1. Google Sheets → File → Import → Upload `tour-dates-template.csv` → "Replace spreadsheet".
2. Keep the header row exactly: Date | Event | Venue / details | Ticket link | Status
   - Date: 21/11/2026 (or 2026-11-21, or 21 Nov 2026)
   - Status: Tickets (needs a ticket link), On sale soon, Sold out, Free
3. File → Share → Publish to web → choose the tab → "Comma-separated values (.csv)" → Publish → copy the link.
4. Paste that link into `showsSheetCsv: ""` in index.html (CONFIG section). Re-upload to Netlify once.
After that: edit the sheet, and the site updates within ~5 minutes. Past dates move to "Recent shows" by themselves.
