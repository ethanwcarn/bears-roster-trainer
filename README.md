# Know your Bears

A phone-friendly study game for learning the Chicago Bears roster: names, faces, jersey numbers and positions.

It's one self-contained file (`index.html`). Open it in any browser, or host it on any static host (GitHub Pages, Vercel, Netlify).

## Features

- **Flashcards**: see a face, a number or a name and recall the rest, then rate it Missed it, Got it or Easy.
- **Match**: a 6-pair board (number to name, or face to name once 6 players have photos), with a best-time tracker.
- **Write it**: type the player's name (typo-tolerant, last name accepted when unique) or his jersey number.
- **Spaced review**: each player moves through New, Learning, Review and Learned. Misses come back sooner.
- **Levels**: Level 1 is the 26 starters. Level 2 (all 53 active players) unlocks at 21 starters learned.
- **Photos**: bulk upload on the Roster tab. Files named by player (`caleb_williams.jpg`, `caleb-williams.png`) or by jersey number (`18.jpg`) are matched automatically. Photos are resized to 256px thumbnails in the browser.
- **Trivia**: Bears history facts and player facts throughout.
- **Backup**: copy a backup code (progress, optionally photos) and restore it on another device.

## Data

- Roster: chicagobears.com active roster, Dec 10, 2026.
- Starters: ESPN depth chart (Malik Muhammad II listed at RCB in place of Tyrique Stevenson Sr., who is no longer on the roster).
- To update the roster, edit the `ACTIVE` and `STARTERS` arrays near the top of the script.

## Storage and security

- Everything is stored in the browser's `localStorage`. Nothing is sent anywhere.
- All roster and user text is HTML-escaped before rendering.
- Restored backups are validated: unknown player IDs are dropped, numbers are clamped, and photos must be base64 JPEG, PNG or WebP data URLs.
- Uploaded images are redrawn through a canvas and re-encoded as JPEG.

Fan-made study tool. Not affiliated with the Chicago Bears or the NFL. No player photos are included in this repository.
