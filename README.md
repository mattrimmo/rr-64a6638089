# Listen Up Radio Reports

Builds UK Radio, International Radio and Club reports from the Inflyte stats export (.docx) and the Warm export (.xlsx), with notes saved per campaign and per service.

## Setup (GitHub website)
1. Create a **private** repo, e.g. `radioreports` (GitHub Pages on a private repo needs GitHub Pro).
2. Upload `index.html`, `README.md` and the `data` folder (with `campaigns.json` inside). Check the folder survived the upload.
3. Settings > Pages > Deploy from branch > `main` / root.
4. Create a fine-grained token: this repo only, **Contents: read and write**. Each person pastes it once in the page's Settings.

## How Inflyte is sorted
- No slash (just a name) = Club
- Slash with UK, United Kingdom etc. after it, or a known UK station (BBC, Capital, Kiss, Gaydio, Select...) = UK Radio
- Slash with anything else = International Radio
- Anything it can't tell is marked "?". Click the tag to move it; the choice is saved for that station for everyone.

## Report
Excel, matching the current template: logo, title, notes, then DJ | Rating | Feedback per section on the "Support" tab, and Warm plays newest first on the "Full Airplay" tab.
