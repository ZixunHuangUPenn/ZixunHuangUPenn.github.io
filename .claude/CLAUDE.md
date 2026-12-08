# Working preferences

- Be proactive: when a question can be answered from clues already given (an airline + route + rough time, a hotel name, a booking screenshot, a URL), search the web yourself, cross-check the results, and use the confirmed answer. Don't ask the user for facts you can look up.
- Only ask the user about decisions that are genuinely theirs, or when searching truly cannot settle the fact. When search results conflict, say which source you trust and why, and flag that it should be confirmed in the official app/site.
- Reply in Chinese when the user writes in Chinese.

# Costa Rica trip page (`costa-rica/index.html`)

- Single-file page (Leaflet from unpkg, OSM tiles). Attraction data lives in the `SPOTS` array; main spots are numbered in visiting order.
- The page is public: never put booking numbers, names, emails or flight numbers on it.
- Test locally with Playwright (serve Leaflet from a local npm install, stub tiles) before pushing; open a new PR per change on the dev branch.
