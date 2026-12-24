# NFC Cards Site — GitHub Pages Setup

## What's inside

```
index.html        ← hub page listing all cards
jitu/index.html   ← Jitu Magar's card
card2/index.html  ← second card (placeholder)
```

## Go live in 5 steps (free)

1. Create a free account at github.com (if you don't have one).
2. Click **+ → New repository**. Name it exactly: `YOURUSERNAME.github.io` (replace with your GitHub username). Keep it Public → Create.
3. Click **uploading an existing file**, drag in everything inside this folder (index.html + the jitu and card2 folders), then **Commit changes**.
4. Go to **Settings → Pages** → under Branch pick `main` → Save.
5. Wait ~1 minute. Your site is live at `https://YOURUSERNAME.github.io`

Card URLs:
- `https://YOURUSERNAME.github.io/jitu/`
- `https://YOURUSERNAME.github.io/card2/`

## Write to your NFC card

1. Install the free **NFC Tools** app (Android/iPhone).
2. Write → Add a record → URL → paste your card URL → Write → tap the card.

## Edit a card

Open the card's `index.html` and edit the `PROFILE` and `LINKS` sections near the top of the `<script>` — name, photo, phone, and all links are there.

## Add a new person

1. Copy the `jitu` folder, rename it (e.g. `sita`).
2. Edit its `index.html` PROFILE/LINKS.
3. Add a line to the root `index.html` grid: `<a href="sita/">Sita ...</a>`
4. Upload the new folder to GitHub (Add file → Upload files).

## Profile Studio — make a new client profile in minutes

Open **https://g2theforce.github.io/studio/** (hidden from Google).

1. Fill in the form: name, photo, phone, socials, about, YouTube links, reels (paste the link and add a cover screenshot), theme. The phone on the right updates live.
2. Check the **page link** (e.g. `sita-rai`). This becomes `https://g2theforce.github.io/sita-rai/`. Never change it after the card is written.
3. Click **⚡ Publish**. The first time, click **⚙** and paste a GitHub fine-grained token with *Contents: Read and write* on this repo only. It stays in your browser.
   No token? Click **⬇ Download HTML** and upload it as `sita-rai/index.html` on GitHub.
4. Wait about a minute, tap **Copy** next to the link and write it to the NFC card. **▦ Card QR** saves a print-ready QR for the back of the card.
5. To edit later: **Open… → Load from GitHub** with the page link, change things, Publish again.

Every studio page keeps its own data inside it, so it can always be reopened and edited in the studio. Drafts autosave in your browser.
