# Security Policy

## Supported versions

Tulip Typer is a single static HTML file. The latest commit on `main` is the
supported version.

## Reporting a vulnerability

If you find a security issue, please **do not open a public issue**. Instead:

1. Open a private report via GitHub **Security → Advisories → Report a vulnerability**
   on this repository, or
2. Contact the maintainer through GitHub: [@Avdh512](https://github.com/Avdh512)

You can expect an acknowledgement within a few days. Please include steps to
reproduce and any screenshots you can.

## Scope

This project is a client-side game with **no backend, no accounts and no data
collection**. It makes no network requests at runtime except loading the
Fraunces font from Google Fonts (the page falls back to Georgia offline).

Things that are out of scope:

- issues in browsers themselves
- the Google Fonts CDN
- social engineering

## Secrets

No API keys, tokens or credentials belong in this repository. The site is
deployed as static files to GitHub Pages and Surge. If you ever see a secret
committed here, please report it privately so it can be rotated and removed.
