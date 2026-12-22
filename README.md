# comptegrity.com

Static mirror of the live comptegrity.com WordPress site — captured for static hosting on Cloudflare Pages. No build step.

## Files

- `index.html` — full page mirrored from the live site (CSS is inlined in the HTML)
- `wp-content/` — images, theme assets, scripts
- `wp-includes/` — vendored jQuery

## Local preview

From this folder:

```
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deployment

Hosted on Cloudflare Pages, pulling from this repository.
