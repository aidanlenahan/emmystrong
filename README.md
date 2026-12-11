# EmmyStrong Foundation website

Source for [emmy-strong.org](https://emmy-strong.org/), the site of the EmmyStrong Foundation, a 501(c)(3) that runs bone marrow registry drives and makes 100-Day Milestone Charts for transplant patients.

Plain HTML, CSS and JavaScript, served by GitHub Pages. No build step.

## Run it locally

```sh
python -m http.server 8000
```

Then open http://localhost:8000. Pages link to clean URLs (`/about`), which GitHub Pages resolves to `about.html`; with the plain Python server, open `/about.html` directly or use any static server that tries `.html` as a fallback.

## Layout

| Path | What it is |
|---|---|
| `index.html`, `about.html`, `donate.html`, ... | One file per page |
| `partials/navbar.html`, `partials/footer.html` | Shared nav and footer, fetched by `js/script.js` on every page |
| `css/style.css` | All styles. Colors and spacing are CSS variables at the top |
| `js/script.js` | Partials, mobile menu, clean URLs, news cards |
| `media/` | Logos, favicon, and images pulled in by the feeds |
| `events.ics` | Public calendar feed behind "Subscribe to calendar" |

## Content that updates itself

Three GitHub Actions rebuild parts of the site and commit the result. Nobody needs to edit HTML to post news or events.

| Workflow | Schedule | Source | Updates |
|---|---|---|---|
| `events-feed.yml` | hourly | Google Calendar (`GCAL_ICS_URL` secret) | `events.html`, `past-events.html`, `events.ics` |
| `news-feed.yml` | hourly | Google Sheet published as CSV (`NEWS_CSV_URL` secret) | `news.html`, `media/news/` |
| `instagram-feed.yml` | daily | Instagram API (`IG_ACCESS_TOKEN` secret) | Instagram strip on the home, events and news pages, `media/instagram/` |

- **Events:** add or edit the event in the EmmyStrong Google Calendar.
- **News:** add a row to the news sheet. Columns are documented at the top of `.github/scripts/update_news.py` (Date, Title, Text, Link, Image, Show, ...). A future date keeps the post hidden until that day.
- Each script can run locally against a file, e.g. `python .github/scripts/update_news.py --csv news.csv`.

The generated regions sit between marker comments such as `<!-- EVENTS:START -->` and `<!-- EVENTS:END -->`. Hand edits inside those markers get overwritten on the next run.

## License

MIT, see [LICENSE](LICENSE).
