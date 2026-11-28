# AGENTS.md

## Architecture
Static, single-file site. Everything (markup, styles, countdown/redirect script) lives in `public/index.html`. `netlify.toml` publishes `public/` with no build command. No framework, no package.json, no server code.

## Key files
- `public/index.html`: the landing page
- `netlify.toml`: publish directory config

## Conventions
- Keep it dependency-free and in one file unless the owner asks otherwise.
- The Telegram invite URL appears in three places (two button `href`s and `targetLink` in the script). Update all three together.
- `totalTime` in the script controls the redirect delay. The initial "10" text in the markup is shown until the first tick, so keep it in sync when changing the delay.
- Content is in Hindi and English (`lang="hi"`), so keep the Devanagari text intact.
