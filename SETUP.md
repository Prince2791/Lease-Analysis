# Aircraft Lease Market v3: setup (about 15 minutes, once)

Two parts: a **Google Sheet with Apps Script** (the server that holds the game) and a **GitHub Pages site** (the pages students and you open). Students need no login.

## 1. Google Sheet + Apps Script (the server)

1. Create a new, empty Google Sheet (e.g. "Lease Market – FSA").
2. **Extensions → Apps Script**.
3. In the editor, replace everything in `Code.gs` with the contents of `server/Code.gs` (one file, nothing else to add).
4. (Nothing to do here: the engine is now inside Code.gs.)
5. Save. In the function dropdown pick **setup** and click **Run**. Approve the permissions (your own account; "Advanced → Go to project" if Google warns). This creates the Config and State tabs.
6. In the Sheet, open the **Config** tab and change the PIN in cell **B2** (default `1234`).
7. **Deploy → New deployment → Select type: Web app**
   - Execute as: **Me**
   - Who has access: **Anyone** (not "Anyone with Google account")
   - Click Deploy and copy the **Web app URL** (it ends in `/exec`).

> If you later change the script, use **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**. Just saving does not update the live URL.

## 2. GitHub Pages (the site)

1. Open `assets/config.js` and paste your `/exec` URL between the quotes:
   `api: 'https://script.google.com/macros/s/AKfy…/exec'`
2. Upload everything **except the `server` folder** to the repository (keep the `assets` folder structure):
   `index.html`, `host.html`, `assets/app.css`, `assets/config.js`, `assets/engine.js`, `assets/story.js`, `assets/qrcode.js`
   If you reuse the old repository, delete the old files first, or upload these over them.
3. Repository **Settings → Pages → Deploy from branch → main / root**. Wait a minute.

Student link: `https://<your-username>.github.io/<repo>/`
Host link: `https://<your-username>.github.io/<repo>/host.html` (enter your PIN once)

## 3. Before class: a 3-minute test

1. Open the host page and enter your PIN. You should see the lobby with the student link and QR code.
2. On your phone open the student link, join as "Test 1". In a private browser window join as "Test 2". One becomes a lessor, the other an airline.
3. Host: **Open market**. Send an offer from one, accept it on the other.
4. Host: **Reset game** (type RESET). You are ready.

Testing several players in one browser: add `?slot=2`, `?slot=3`… to the student link.

## Running the 90-minute session

| Time | Host button | Students |
|---|---|---|
| 0–10 | (lobby) | Open link, join, read dossier |
| 10–40 | **Open market** · 30 min | Negotiate face to face, send / accept offers on phones |
| ~20, ~30 | **News 1, 2, 3** (any order) | React: terms signed afterwards use new rates / caps |
| 40–60 | **Open books** · 20 min | Ind AS 116 entries for their own lease |
| 60–72 | **Analyst stage** · 12 min | EBITDA, PBT, D/E, 8× rule for the airline |
| 72–90 | **Show results** | Leaderboard + debrief prompts on the host screen |

- Roles are assigned automatically and balanced. With more than 6 teams per side, firms repeat with a letter (e.g. "Kaveri Air B").
- Teams that do not sign do the books on the class reference lease (12 years, rent 48) and score −10 for the deal.
- Lost phone or new device: rejoin with the 5-letter code (shown on their screen and in the host's "Players, cards and rejoin codes" list).
- Remove a duplicate or empty registration from that same list (only firms that have not signed).
- Deadlines are enforced by the server: offers, acceptances and answers stop when the timer runs out. Click a phase button again to give extra minutes.
- Results are copied to the **Results** tab of your Sheet; **Players** and **Deals** tabs update live.

## Troubleshooting

- **"This game is not connected yet"** on the student page: `assets/config.js` still has an empty URL, or the upload kept the old file. Check `…/assets/config.js` in the browser.
- **Host says "older version"**: paste the new `Code.gs` and deploy a **new version** (step 1.7 note).
- **"did not return game data"**: deployment access is not "Anyone", or the URL is the `/dev` one rather than `/exec`.
- **"The market is busy"**: many teams pressed at once; tap again. The server handles one change at a time.
- Capacity: tested with 40 teams and 400 offers.

## Fairness note

Each team's private card (target return, IBR, lenders' cap, rival quotes) is sent only to that team, and answers are checked on the server. Card numbers are in `Code.gs`, so keep the Apps Script project private (it is by default).
