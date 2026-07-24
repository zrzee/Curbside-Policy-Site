# Curbside Policy — website files

## What's in this folder

- `index.html` — the main site: hero, about, candidate coverage, agenda translator tool, glossary, how-to-vote, Street Level, subscribe.
- `towns.html` — a Towns index page that dynamically reads from `data.json` to render a status card per municipality.
- `data.json` — the data source for towns, seats, and candidates. Edit this file to add towns or candidates; `towns.html` picks up changes automatically on reload.

## Before you host this anywhere

**Keep all three files in the same folder.** `towns.html` fetches `data.json` by a relative path — if they're not sitting next to each other, the Towns page will show a "could not load" message instead of the town cards.

## The Agenda Translator tool (inside index.html)

This tool calls the Anthropic API directly from the browser using a visitor's own API key, typed into a field on the page. That's fine for your own testing, but **not safe to launch publicly** — anyone can view the page source and see how it's built, and asking visitors to bring their own API key isn't realistic.

Before this goes live to real readers, the API call needs to move server-side (a small serverless function, e.g. on Vercel or Netlify, that holds your key privately). Ask me when you're ready to build that piece.

## Editing the data

To add a new town or update a candidate, open `data.json` and edit the `towns` or `candidates` arrays directly — no HTML editing required. Example: to mark Welland as active once real candidates register, change its `election_status` from `"coming_soon"` to `"active"` and fill in its `seats` array.

## Known gaps / next steps

- The Agenda Translator's API key box needs replacing with a server-side setup before public launch (see above).
- Only Fort Erie has real candidate data in `data.json` right now — other towns are placeholders.
- The "How to Vote" section's dates and links should be double-checked against Fort Erie's own election page before publishing.
