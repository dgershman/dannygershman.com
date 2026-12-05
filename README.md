# dannygershman.com

Personal portfolio site for Danny Gershman: engineering leader, security executive, and co-author of *Before The Commit*.

A single static `index.html` with no build step, served by GitHub Pages at [dannygershman.com](https://dannygershman.com).

## Local preview

Open `index.html` in a browser, or run:

```sh
python3 -m http.server 8000
```

## Analytics

The site uses Google Analytics 4 (gtag.js), loaded `async` from `<head>`.

- **Measurement ID:** set once, in `const GA_MEASUREMENT_ID` near the top of `<head>` in `index.html`. It is currently the placeholder `G-XXXXXXXXXX`. To go live, replace it with the real ID from the GA4 web stream for `https://dannygershman.com`.
- **Placeholder guard:** while the ID is the placeholder (or not a valid `G-…` ID), the gtag script is never requested, so no data goes to Google and nothing errors.
- **Events:** GA4 enhanced measurement records page views and outbound clicks. On top of that, one delegated click listener sends a `key_link_click` event with `link_name` and `link_url` for the key links:

  | `link_name` | Links |
  |---|---|
  | `book` | *Before The Commit* on Amazon |
  | `podcast` | Before The Commit podcast on Riverside |
  | `github` | `github.com/dgershman` |
  | `github_project` | Any other GitHub repo link (Crow, Corveil plugins, project repos) |
  | `x` | `x.com/dannygnc` |
  | `email` | The `mailto:` contact link. The address isn't sent: `link_url` is just `mailto:` |
  | `linkedin` | Any LinkedIn link. The site has none today |

  Mark `key_link_click` as a key event in GA4 if you want it in conversion reports, and register `link_name` as an event-scoped custom dimension to break it down.
