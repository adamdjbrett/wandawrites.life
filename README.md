[![Deploy to XMIT](https://github.com/adamdjbrett/wandawrites.life/actions/workflows/xmit-deploy.yml/badge.svg?branch=master)](https://github.com/adamdjbrett/wandawrites.life/actions/workflows/xmit-deploy.yml)
Deployed to [xmit.co](https://xmit.co)

# wandaWrites.life

Official site of Wanda C. Brett, built with Build Awesome (Eleventy) on Node 24. The design is adapted from David Darnes’s Alembic theme.

## Project structure

- `src/` pages, posts, and templates for the feed, sitemap, and search index
- `src/_data/` shared site data
- `src/_includes/` Nunjucks layouts
- `src/public/` static files copied to the root of the generated site
- `_site/` generated output for XMIT or any static web server

## Commands

- `npm ci` installs the locked dependencies
- `npm run build` generates the static site in `_site/`
- `npm start` starts the local development server
