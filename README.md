# The Whispering House

A spooky mystery adventure. Milo wakes up in a mansion that rearranges itself every night.

## Play

Serve the project directory over HTTP (for example, run `python -m http.server 8000` here) and open `http://localhost:8000` in a modern browser. No build or package installation is required.

## Playgama

The game initializes the Playgama Bridge before starting, uses Bridge Storage for settings and progress, and handles platform audio and pause events. Player authorization is not required; the game starts as a guest when the platform does not support authorization. Interstitials are requested between chapters and when returning to the main menu. The Bridge SDK is loaded from its stable CDN, and `playgama-bridge-config.json` must stay beside `index.html` in the submitted game archive. Add any platform-specific ad placement IDs when configuring the publication targets.

The game currently has no in-game purchases or leaderboard feature.

## Project

- `index.html` — the complete game
- `playgama-bridge-config.json` — Bridge ad placement configuration
