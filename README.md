# OdyRush

A Tampermonkey userscript that selects seats in IMAX Theater 12 at Grand Cinema Sunshine Ikebukuro. It picks adjacent seats for 1–6 people, accepts the site's terms of use, and continues to the ticket-type page. You choose the ticket type and pay yourself.

## Features

- Keeps your group together in one row, never split by an aisle
- Searches the central area or the whole theater, with or without Premium Class and Grand Class seats
- Handles several tabs for the same screening: one selects seats at a time, and the next takes over if it fails
- Can close background tabs that hit an error, congestion, or cookie-restriction page

## Installation

Requires Chrome.

1. Install [Tampermonkey](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo).
2. Open `chrome://extensions`, click **Details** under Tampermonkey, and turn on **Allow User Scripts**. If your version of Chrome doesn't have that option, turn on developer mode ([instructions](https://www.tampermonkey.net/faq.php?locale=en&q=Q209)).
3. Open [OdyRush.user.js](https://raw.githubusercontent.com/wjin999/OdyRush/main/OdyRush.user.js) and click **Install**. To update later, open the same link again.

If the link only shows source code, copy it into a new script in Tampermonkey and save.

## Usage

1. Open or reload the [schedule page](https://www.cinemasunshine.co.jp/theater/gdcs/#schedule) and choose your settings in the OdyRush panel at the top right.
2. Find your Theater 12 screening. If you need to log in as a member, do it now.
3. When sales open, `Ctrl`+click the screening's purchase link several times to open it in background tabs. Stay on the schedule page, because failed tabs close only in the background.
4. Switch to the tab whose title starts with ✅. Check the screening, seats, and price, then choose the ticket type and pay.

## Settings

Settings are saved automatically. The panel is in Chinese, so the settings and options below follow the order they appear in there.

| Setting | Options | Default | Notes |
| --- | --- | --- | --- |
| Number of seats | 1–6 | 2 | Consecutive seats in one row |
| Area | Central / Whole theater | Central | Central is the middle block of rows G–R |
| Premium seats | Off / On | Off | Allows Premium Class (center of rows G and N) and Grand Class (center of row R), which cost extra |
| Auto-select | On / Off | On | When off, start with the blue button on the seat page |
| Failed tabs | Close / Keep | Close | Affects only background tabs opened with `Ctrl`+click |

The red button on the seat page stops a run. Seats that are already selected stay selected.

## Seat selection

Seats are ranked by row and by distance from the center line, and the middle of row M ranks highest. In an empty theater, two people get M20 and M21. If the central area has no suitable seats, the script stops and doesn't widen the search.

The ranking is a viewing preference, not an official rating. For the full rules and formula, see [docs/selection-rules.md](docs/selection-rules.md) (in Chinese).

## Limitations

- Works only with Theater 12. The script stops if the seat map has a different layout or doesn't load within 30 seconds.
- Stops if a CAPTCHA or site message appears, a chosen seat has been taken, or seats are already selected. Continue manually from there.
- Doesn't bypass congestion pages, CAPTCHAs, or logins, and doesn't pay for you.
- After one tab succeeds, the script won't select seats for the same screening again for 15 minutes.
- Depends on the site's current page structure, so a site update can break it.

## Development

Requires Node.js 18 or later. There are no dependencies to install.

```bash
npm test                      # run the tests
node --check OdyRush.user.js  # check the syntax
```

The tests use a synthetic seat map and a simulated browser, not the live site. When you release a new version, update `@version` and `VERSION` in `OdyRush.user.js` and `version` in `package.json`.
