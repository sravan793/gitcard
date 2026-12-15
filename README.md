# GitCard

**Your GitHub, as a card.** Type a username, get a clean card with their stats, main languages and bio — then download it as an SVG.

[![Live demo](https://img.shields.io/badge/live%20demo-sravan793.github.io%2Fgitcard-6e40c9?style=for-the-badge)](https://sravan793.github.io/gitcard/)
[![No dependencies](https://img.shields.io/badge/dependencies-none-2ea44f?style=for-the-badge)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)

**[Open it →](https://sravan793.github.io/gitcard/)**

---

## Why

GitHub's own stats cards are all third-party services that can go down, rate-limit you, or disappear. GitCard is one HTML file that reads the public GitHub API in the browser and draws the card itself — including a real SVG you can download and keep.

## What it does

- Type any GitHub username and get a card: avatar, name, handle, location, bio
- Stats that matter: public repos, followers, and total stars across their repositories
- Top languages, weighted by repository size, shown as a single bar with a legend
- **Download SVG** — a standalone vector file, no screenshot needed
- Light and dark themes that follow your system and remember your pick
- Shareable links: `?u=username` loads a card straight away
- Honest errors: unknown user, GitHub rate limit, no connection

## How it works

```
GET https://api.github.com/users/{username}
GET https://api.github.com/users/{username}/repos?per_page=100&sort=updated
```

No frameworks, no bundler, no server, no tracking. The SVG is built as a string and handed to the browser as a blob, so the download works offline once the card is drawn.

## Run it locally

Open `index.html` in a browser. That's the whole setup.

## Limits

- The unauthenticated GitHub API allows 60 requests an hour per IP. The app says so when it hits that wall instead of failing silently.
- Language shares are weighted by repository size and skip forks, so they're an approximation, not GitHub's own numbers.

## License

MIT — see [LICENSE](LICENSE).

---

Built by [Sravan Samudrala](https://github.com/sravan793).
