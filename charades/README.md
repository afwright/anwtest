# Family charades

One-phone party game. Two modes: phone on the forehead (dip down = correct, tip up = pass) and
classic charades with one actor and a secret card. Each player gets cards at their own level.

- `index.html`: the whole game. Words are in `DECK`; add as `word|picture-name`, or just `word`.
- `pictures.js`: drawings from Microsoft's Fluent Emoji (MIT), keyed by name.

- `manifest.webmanifest`, `sw.js`, `icon-*.png`, `fonts/`: make it installable and playable offline.

Lives at: https://businessmind.ai/anwtest/charades/ (deployed from `main` by the Whistler workflow,
which publishes both apps; a failed Whistler scrape therefore also holds back a charades update).

iPhone: open it in Safari, Share, Add to Home Screen. The installed app has its own storage, so add
photos there and not in Safari. Tilt needs HTTPS and motion permission; without it the game falls
back to tapping. When adding a file, list it in `sw.js` too.
