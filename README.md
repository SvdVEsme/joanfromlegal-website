# Joan from Legal — landing page (beta)

A single static page. No build step, no dependencies, and no requests to other sites.

```
index.html            the home page (styles and scripts are inline)
assets/joan-logo.svg  logo, also used as the browser-tab icon
assets/fonts.css      the fonts, served from this site rather than from Google
assets/fonts/         font files (latin + latin-ext) and their licences (SIL OFL)
CNAME                 the custom domain for GitHub Pages
```

## Publishing
The site is served by GitHub Pages from the `main` branch, folder `/ (root)`, at
https://www.joanfromlegal.com. A push to `main` publishes it within a minute or two.

- `CNAME` holds the custom domain; keep it in the root.
- DNS is at TransIP: `www` is a CNAME to `svdvesme.github.io.`, and the bare
  `joanfromlegal.com` has A records for GitHub Pages (185.199.108.153, .109.153,
  .110.153, .111.153), which redirect to www.
- `app.joanfromlegal.com` is the app, hosted separately on Google Cloud.
