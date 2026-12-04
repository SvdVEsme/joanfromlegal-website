# Joan from Legal — landing page (beta)

A single static page. No build step, no dependencies.

```
index.html            the home page (styles and scripts are inline)
assets/joan-logo.svg  logo, also used as the browser-tab icon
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

## Before launch
- The "around 60% less time per review" figure (1.3) comes from early tests; update it after the pilot.
- The hero demo uses fictitious content (Northwind, Fabrikam, Contoso).
