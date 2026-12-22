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
