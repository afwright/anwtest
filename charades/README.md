# Family charades

One-phone party game. Two modes: phone on the forehead (dip down = correct, tip up = pass) and
classic charades with one actor and a secret card. Each player gets cards at their own level.

- `index.html`: the whole game. Words are in `DECK`; add as `word|picture-name`, or just `word`.
- `pictures.js`: drawings from Microsoft's Fluent Emoji (MIT), keyed by name.

Tilt needs HTTPS and a phone browser (iPhone asks for motion permission). Without a sensor the game
falls back to tapping. The Pages workflow publishes only `whistler/`, so this folder is not deployed.
