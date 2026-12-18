# Yalda CTF — یلدا CTF

A single-file, browser-only CTF game built for the Yalda (شب یلدا) event.
Players solve a chain of ten encrypted stages; the last flag unlocks a
victory payload from which the game generates a signed verification code
that the winner shares with the organizer to appear on the leaderboard.

No build step, no dependencies, no server-side code in this repository —
everything runs in the browser.

## What's in this repository

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: stages, encrypted flag chain, victory screen and verification-code generator (self-contained, images inlined as base64) |
| `leaderboard.html` | The public leaderboard page; verifies and displays submitted codes |
| `winners.json` | Fallback leaderboard data used when the leaderboard API is unreachable |
| `robots.txt` | Crawler rules |

## Running it

It is a static site — open `index.html` in a browser, or host the
repository on any static host (GitHub Pages works as-is).

The leaderboard pages talk to an external Cloudflare Worker
(`yalda-leaderboard.mot13832004.workers.dev`, referenced in both HTML
files); the Worker's source lives outside this repository. Without it the
game itself still works — only the live board is unavailable, and
`leaderboard.html` falls back to `winners.json`.

## How scoring works

The 0–100 score shown on the victory screen and on the leaderboard is
computed from the completion time and the number of hints used. The
implementation lives in `index.html` (victory screen) and
`leaderboard.html` (`calcScore100`) and both copies must stay in sync.

## License

Released under the [MIT License](LICENSE).
