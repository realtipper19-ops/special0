# AJAY NEW — Telegram Channel Landing Page

A single-page, mobile-first landing page that promotes the official Telegram channel. Visitors see the channel card (avatar, name, live/free-entry badges, a small stats strip) with two "Join Telegram" buttons, and a countdown ring that automatically redirects them to the Telegram invite link.

## Technologies

- Plain HTML, CSS and vanilla JavaScript in one file (`public/index.html`)
- Google Fonts (Montserrat, Plus Jakarta Sans)
- Hosted on Netlify as a static site, with no build step

## Run locally

Open `public/index.html` in a browser, or serve the folder:

```bash
npx serve public
```

## Editing

- Telegram invite link: `targetLink` in the script, plus the `href` of both join buttons
- Countdown length: `totalTime` in the script (keep the initial `10` text in `#timerCount` and `#timerSec` in sync)
- WhatsApp sponsor link: the `.top-sponsor-link` anchor
