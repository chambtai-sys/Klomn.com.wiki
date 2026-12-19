# Getting Started

The fastest way to try Klomn is the hosted playground — nothing to install:

▶ https://chambtai-sys.github.io/Klomn.com/

(The original klomn.com domain is currently down; GitHub Pages hosts the playground.)

## Run locally

Klomn.com 2.0 is a zero-dependency static site: plain HTML, CSS and JavaScript with the Klomn 2.0 engine vendored under `vendor/klomn/`. There is no build step and nothing to `npm install`.

```bash
git clone https://github.com/chambtai-sys/Klomn.com
cd Klomn.com
npm start          # zero-dependency static server → http://localhost:8000
```

`npm start` runs `serve.js`, a tiny Node static file server. Any static server works just as well — or open `index.html` from a local server of your choice. A server (rather than `file://`) is recommended so the ES modules load.

## Run the tests

```bash
npm test           # node --test — playground + engine smoke tests
```

Requires Node 18+ (CI runs Node 20 and 22). The tests cover the vendored engine, every preset, share-link encoding and the static site's wiring.

## Deploy your own copy

Any static host works — upload the repository contents as-is. This repo deploys to GitHub Pages via `.github/workflows/pages.yml` (Settings → Pages → Source: **GitHub Actions**).

## Next steps

- [[Playground Guide]] — presets, inspector, REPL and share links.
- [[FAQ]] — what Klomn can and cannot do.