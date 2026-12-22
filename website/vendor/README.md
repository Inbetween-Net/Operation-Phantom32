# Vendored third-party assets

## esp-web-tools-10.0.1.js

A single-file bundle of [esp-web-tools](https://github.com/esphome/esp-web-tools)
v10.0.1 (Apache-2.0), produced with esbuild from
`esp-web-tools/dist/web/install-button.js` (`--bundle --format=esm --minify`).

It is self-hosted on purpose. Loading it from a CDN with a Subresource Integrity
hash broke the flasher once already: the CDN's `?module` transform output drifted,
the pinned hash stopped matching, and the browser blocked the script site-wide.
Serving our own copy removes the runtime CDN dependency entirely.

To update: `npm i esp-web-tools@<version>`, re-bundle the same way, and bump the
filename + the `<script>` tag in `../index.html`.

## fonts.css + fonts/

Self-hosted web fonts, so the page loads no external stylesheet. These replace the
Google Fonts `<link>` that used to sit in `../index.html`.

- Inter (weights 300-700), Space Grotesk (400-700), JetBrains Mono (400-500)
- Latin subset only (`.woff2`), which covers the page's ASCII, Latin-1 accents,
  and the punctuation/arrows it uses.
- All three are licensed SIL OFL-1.1, which allows redistribution.

Sourced from Fontsource: `@fontsource/inter@5.3.2`,
`@fontsource/space-grotesk@5.3.1`, `@fontsource/jetbrains-mono@5.3.1`. To update,
reinstall those packages and re-run `scripts/gen_fonts.py`-style copy of the
`latin-<weight>-normal.woff2` files, then regenerate `fonts.css`.
