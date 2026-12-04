# investigateai.org

For December 2026 this site serves the **AI Safety Advent Calendar**, a single page (`index.html`) with one AI incident behind each door. Doors open the day after their date, and each incident is checked claim by claim against its public sources.

The previous AI Investigations resource site (link map, playbooks, case files, frameworks and more) has been taken offline. Its last version is commit `3dc921c` on `main` and can be restored from the git history at any time.

## Files

- `index.html` is the whole calendar, self-contained apart from Google Fonts.
- `404.html` points retired links back to the calendar.
- `favicon.*`, `apple-touch-icon.png`, `robots.txt`, `sitemap.xml` and `llms.txt` support the site.

## Adding a day

Incidents live in the `DAYS` object inside `index.html`. Add the next day in the same schema; the page validates every entry on load (see "How it's made").
