# Re-skin checklist (about 30 minutes per order)

Everything a customer changes lives in one place: the `CONFIG` block near the top of the `<script>` in `index.html`. Nothing else needs touching.

| Step | What to change | Where | Time |
| --- | --- | --- | --- |
| 1 | `recipient` - her name (the wax seal initial follows automatically) | CONFIG.recipient | 30 s |
| 2 | `sender` - his name, shown as "Written by" and in the letter sign-off | CONFIG.sender | 15 s |
| 3 | `date` - the date they are counting to, ISO format with timezone, e.g. `"2027-02-14T00:00:00+02:00"` | CONFIG.date | 1 min |
| 4 | `countdownLabel` - "Until our anniversary", "Until we meet", "Until your birthday" | CONFIG.countdownLabel | 30 s |
| 5 | `message` - 5 to 8 lines, one string per line. Paste the customer's words, or write them from their notes | CONFIG.message | 10 min |
| 6 | 8 photos, renamed `01.jpg` ... `08.jpg`, dropped into `photos/` | CONFIG.photos (only if filenames change) | 5 min |
| 7 | `song.mp3` - replace the file. MP3, 60-100 seconds, under 3 MB | song.mp3 | 2 min |
| 8 | `accent` - gold by default; a hex colour for a different mood | CONFIG.accent | 30 s |
| 9 | Captions under photos and the hero subtitle line | `index.html` (gallery + hero markup) | 5 min |
| 10 | Publish: new repo, upload the folder, Settings > Pages > main / root | github.com | 10 min |

## Photo rules that keep it looking expensive
- Portrait crops, 1200x1600 or larger, faces not dead-centre.
- Avoid flash photos and mixed colour temperature; the page is warm and low-light.
- Photos where faces are turned away or in silhouette look best and stay private.
- Keep the first photo wide and calm: it is the full-bleed opening frame.

## After the first order
Steps 1-8 take about 20 minutes once the flow is familiar. The slow parts are choosing the 8 photos and writing the message - both are work the customer can be asked to supply.
