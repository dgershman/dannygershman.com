# dannygershman.com

Personal portfolio site for Danny Gershman: engineering leader, security executive, and co-author of *Before The Commit*.

Static HTML with no build step, served by GitHub Pages at [dannygershman.com](https://dannygershman.com):

- `index.html`: the portfolio and resume.
- `links/index.html`: the links page at [dannygershman.com/links](https://dannygershman.com/links), for social bios. GitHub Pages redirects `/links` to `/links/`. Its styles are a cut-down copy of the homepage's, inline. Add or remove links only from an approved list (issue #6), and give every new link a `data-link-name`.
- `sitemap.xml` and `robots.txt`: for search engines. Add any new page to `sitemap.xml`.

## Local preview

Open `index.html` in a browser, or run this and open `http://localhost:8000/` and `http://localhost:8000/links/`:

```sh
python3 -m http.server 8000
```

## Analytics

The site uses Google Analytics 4 (gtag.js), loaded `async` from `<head>`.

- **Measurement ID:** set in `const GA_MEASUREMENT_ID` near the top of `<head>` in `index.html` and `links/index.html`, so change both. It is `G-NHF63G0E53`, the GA4 web stream for `https://dannygershman.com`.
- **Placeholder guard:** if the ID is ever set back to the placeholder `G-XXXXXXXXXX` (or not a valid `G-…` ID), the gtag script is never requested, so no data goes to Google and nothing errors.
- **Events:** GA4 enhanced measurement records page views and outbound clicks. On top of that, one delegated click listener sends a `key_link_click` event with `link_name` and `link_url` for the key links:

  | `link_name` | Links |
  |---|---|
  | `book` | *Before The Commit* on Amazon |
  | `podcast` | Before The Commit podcast on Riverside |
  | `github` | `github.com/dgershman` |
  | `github_project` | Any other GitHub repo link (Crow, Corveil plugins, project repos) |
  | `x` | `x.com/dannygnc` |
  | `email` | The `mailto:` contact link. The address isn't sent: `link_url` is just `mailto:` |
  | `linkedin` | Any LinkedIn link (the profile link in the footer) |
  | `corveil` | Any `corveil.com` page, including `/docs` and `/x-ray` |
  | `lockoutwatch` | `lockoutwatch.com` |

  Mark `key_link_click` as a key event in GA4 if you want it in conversion reports, and register `link_name` as an event-scoped custom dimension to break it down.

- **Links page:** `links/index.html` uses the same tag and listener, but every link there has a `data-link-name`, which takes precedence. So every click on `/links` sends `key_link_click`. Names shared with the homepage mean the same link: `book` (*Before The Commit* paperback), `podcast` (Riverside), `github`, `x`, `linkedin`, `corveil`, `lockoutwatch`. The others are `pndr`, `pndr_mcp`, `lockoutwatch_newsletter`, `btc_site`, `podcast_apple`, `podcast_spotify`, `podcast_youtube`, `radius_method`, `resume_site`, `book_kindle`, `book_audiobook`, `notable_past_kindle`, `notable_past_paperback`, `instagram`, `threads` and `facebook`. Filter on `page_location` to separate `/links` clicks from homepage clicks. Hrefs carry no UTM parameters, because the page sits in more than one bio. Tag a bio link itself (for example `https://dannygershman.com/links/?utm_source=instagram`) if you want to tell bios apart.
