# orda.chat website

Marketing site and legal pages for Orda. Built with Astro, deployed to Cloudflare Pages.

## Develop

```bash
yarn install
yarn dev
```

Opens a local dev server on port 4321.

## Build

```bash
yarn build
```

Outputs static HTML to `dist/`.

## Deploy

Cloudflare Pages auto-deploys from `master`. The build settings are:

- **Build command:** `cd frontend/web && yarn install && yarn build`
- **Build output directory:** `frontend/web/dist`
- **Node version:** 25

## Structure

```
src/
├── components/    Nav, Footer, DownloadButton (used by all pages)
├── layouts/       BaseLayout (HTML wrapper)
├── pages/         Routes — index, download, about, contact, privacy.md, terms.md
└── styles/        global.css
public/            Favicons (copied from frontend/efes/src-tauri/icons)
```

The download buttons fetch `https://releases.orda.chat/latest.json` at runtime
to populate platform-specific download URLs.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). Legal review of `privacy.md` and
`terms.md` is especially welcome.

## License

Dual-licensed:

- **Code** (Astro components, build config, JS, CSS): MIT — see [LICENSE](./LICENSE)
- **Prose content** (privacy, terms, page copy): CC0 1.0 (public domain) — see [LICENSE-CONTENT.md](./LICENSE-CONTENT.md)

If you want to reuse the privacy or terms language for your own project, take it. No credit needed.
