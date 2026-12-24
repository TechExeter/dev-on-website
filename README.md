# Dev.On website

The promotional site for **Dev.On 2027**, a one-day tech conference for Devon at Exeter Castle on Tuesday 16 March 2027.

It's a plain static site (HTML + CSS, no build step), hosted on GitHub Pages.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The home page |
| `communities/index.html` | Sends old links to the communities section of the home page |
| `styles.css` | Styles (Inter, background `#F9F9F8`, green/black/white) |
| `assets/devon-icon.png` | Glossy Devon-flag icon with drop shadow (transparent PNG, cut from the original logo) |
| `assets/devon-wordmark.png` | "Dev.On" wordmark with the power-symbol O |
| `assets/devon-logo.png` | Full lockup (icon + wordmark + tagline) |
| `assets/og-image.png` | 1200×630 social preview image |
| `dev-on-2027.ics` | "Add to calendar" file |
| `favicon.*`, `apple-touch-icon.png` | Browser and home-screen icons |
| `404.html` | Not-found page |
| `*.webp` in `assets/` | Smaller copies of the PNG logos, which the pages load. Replace both if a logo changes |
| `assets/fonts/` | The Inter font (Open Font License), served from the site itself |
| `robots.txt`, `sitemap.xml` | Help search engines find the pages. Add new pages to `sitemap.xml` |

To preview locally, open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Publishing on GitHub Pages

1. Merge to `main`.
2. In the repo, go to **Settings → Pages**, set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
3. The site appears at `https://techexeter.github.io/dev-on-website/` within a minute or two.

## Adding the custom domain later

When the domain is bought:

1. Add a `CNAME` file in the repo root containing just the domain (for example `devon.example`).
2. At the domain registrar, point DNS at GitHub Pages: four `A` records for the apex (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and/or a `CNAME` record for `www` pointing to `techexeter.github.io`.
3. In **Settings → Pages**, enter the custom domain and tick **Enforce HTTPS** once the certificate is issued.
4. Change the `og:image` URL in `index.html` to the full `https://<domain>/assets/og-image.png` so link previews work everywhere.

All links in the site are relative, so nothing else needs to change.

## When tickets go on sale

Search `index.html` for `Tickets on sale end of January` / `Tickets coming end of January` and swap those buttons for links to the Eventbrite page. Update the `offers` block in the JSON-LD at the top of the page with the Eventbrite URL and set `availability` to `https://schema.org/InStock`.
