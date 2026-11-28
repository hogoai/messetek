# Messetek

Website for **Messetek** – technical consulting and support for exhibitors and stand builders at German trade fairs (stand registration, structural/load calculations, fire safety and sprinkler design, on-site coordination, regulations, procurement guidance for rigging and electrical equipment).

Trilingual: English · Deutsch · 中文 (switcher in the header; the choice is remembered in the browser, first visit follows the browser language).

## Structure

- `index.html` – the complete site: HTML, CSS, JavaScript and the isometric stand drawing (inline SVG). Only Google Fonts load from outside.
- `CNAME` – custom domain `messetek.de` (for GitHub Pages).
- `.nojekyll` – serve files as-is on GitHub Pages.

## Editing texts

All texts live in the `T` object in the script at the bottom of `index.html`, one block per language (`en`, `de`, `zh`). Change a string in all three blocks to keep the languages in sync.

## Before going live

- Replace the sample address `info@messetek.de` (and remove the "sample address" note) if it is not the real mailbox.
- Add **Impressum** and **Datenschutzerklärung** pages – required for German websites. The footer currently only shows their names.
- The contact form does not send anything; it builds a text the visitor copies into an email. Connect a form service if direct sending is wanted.

## Publishing with GitHub Pages

1. Repository → Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
2. At your DNS provider for `messetek.de`, add A records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (and a `www` CNAME to `hogoai.github.io`).
3. Once the certificate is issued, enable *Enforce HTTPS*.
