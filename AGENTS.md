# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, etc.) when working with code in this repository.

## Project Overview

Static site for [makotokw.com](https://makotokw.com), built with two independent toolchains that both write into `dist/`:

- **Eleventy (11ty)** renders `src/site/` (Liquid templates + Markdown) into `dist/`. Config: `.eleventy.js`.
- **webpack** bundles `src/assets/` (TypeScript + Vue 3 SFC + Sass/Bootstrap 5) into `dist/assets/`. Config: `webpack.config.js` → `build/webpack.{common,dev,prod}.js`.

Package manager is **Yarn** (v1, `yarn.lock`). Node version: see `.node-version`.

## Commands

```sh
yarn                  # install
yarn dev              # clean + build:data, then webpack-dev-server + eleventy --watch in parallel
yarn build            # production build (clean + build:data + webpack + eleventy) into dist/
yarn lint             # ESLint over src/, build/, *.js (flat config: eslint.config.mjs)
yarn lint:sass:check  # compile app.scss to verify Sass is valid
yarn deploy           # rsync dist/ to the server; requires MAKOTOKWCOM_DEPLOY_* vars in .env and a prior production build
```

There is no test suite.

`yarn build:data` (part of dev/build) fetches external RSS feeds over the network (`build/scripts/feeds-to-json.js`); it can fail offline.

## Architecture

### Data pipeline: YAML fixtures → generated JSON

`src/assets/fixtures/*.yaml` (site.yaml, portfolios.yaml, portfolio_tags.yaml) are the **human-edited source of truth**. `yarn build:data` runs `build/scripts/`:

- `fixtures-to-json.js` — converts each fixture YAML to `src/site/_data/*.json` for 11ty.
- `fixture-portfolio-to-template-data.js` — writes `*.11tydata.json` next to matching pages in `src/site/_portfolios/` from portfolios.yaml entries.
- `feeds-to-json.js` — fetches blog/Qiita RSS feeds into `dist/data/*.json`, consumed client-side by Vue.

**Do not hand-edit** `src/site/_data/*.json` (except `app.js`/`eleventy.js` there), `*.11tydata.json`, or `src/site/_data/manifest.json` — they are generated. Edit the YAML fixtures instead and rerun `yarn build:data`.

### webpack ↔ 11ty handoff

Production webpack emits hashed bundles (`app-*.js` etc.) and writes `src/site/_data/manifest.json`. The custom Liquid tag `asset_path` (defined in `.eleventy.js`) resolves logical asset names through that manifest in production, and appends `?v=<package.json version>` in development. Because of this ordering, webpack must build before eleventy (`build:all` already sequences this).

### 11ty specifics (`.eleventy.js`)

- Template engine is Liquid with `dynamicPartials: false` (partials are referenced by bare paths, not quoted strings).
- Custom Liquid tags: `asset_path`, `github` (renders a GitHub repo widget div), `download_url`.
- Post collections are created per category: `product`, `programing`, `computing` (note the spelling `programing`) — posts live in `src/site/_posts/` with a `category` front-matter key.
- Japanese pages use a `.ja` suffix convention (`index.ja.html`, `_portfolios/<category>.ja/`).

### Frontend

Entry point is `src/assets/scripts/main.ts` + `src/assets/styles/app.scss` (single webpack `app` entry). Vue 3 is mounted only where needed (home page components under `src/assets/scripts/vue/pages/HomePage/` fetch feed/GitHub data at runtime from `dist/data` JSON and the GitHub API).

## Conventions

- ESLint uses airbnb-extended flat config with separate rule sets for Node build scripts (`build/**`, `*.js`) and TypeScript/Vue sources; run `yarn lint` before committing.
- `specs/` holds planning/research docs for upcoming versions (e.g. `specs/v7.0.0/`), not code.
