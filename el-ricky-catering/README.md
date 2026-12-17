# El Ricky Catering — website

One-page, bilingual (English/Spanish) site for the El Ricky ceviche trailer.
It is a single static file (`index.html`) with no build step and no server,
separate from the LocalLift agency app in the rest of this repo.

## Page outline

1. **Header** — logo wordmark, section links, EN/ES switch, "Get a quote" button
2. **Hero** — headline, short pitch, two buttons, trailer illustration
3. **How it works** — tell us about your event → pick your menu → we roll up and serve
4. **Menu** — ceviches, aguachile, tostadas, aguas frescas
5. **Packages** — La Fiestita / La Pachanga / El Fiestón (quoted, no listed prices)
6. **The trailer** — what we bring, what the host needs, photo slots
7. **Our story** — catering from the El Ricky restaurant family
8. **FAQ** — travel area, booking lead time, cost, allergies, rain
9. **Quote form** — sends the request as a ready-to-send WhatsApp message (or email)

## Before launch

Everything below is draft content to confirm or replace:

- [ ] Fill in the `SITE` block at the bottom of `index.html`
      (WhatsApp, phone, email, Instagram, restaurant link, service area).
      Until a WhatsApp number or email is set, the quote form cannot send.
- [ ] Replace the sample **menu** with the real catering menu.
- [ ] Set the real **package** contents and guest sizes (and prices, if you want them shown).
- [ ] Add real **photos** in the three photo slots and, ideally, the hero.
- [ ] Match the colors and logo to the restaurant's brand (CSS variables at the top of the file).
- [ ] Confirm the FAQ answers match how you actually operate.

## Preview

Open `index.html` in a browser, or run `npx serve el-ricky-catering`.

## Domain (last step)

The site works on any static host (Render static site, Cloudflare Pages,
Netlify, GitHub Pages). To put it on a subdomain of the restaurant's domain,
for example `catering.<restaurant-domain>`:

1. Deploy this folder to the static host and add the subdomain as a custom domain there.
2. The host shows a DNS target. Whoever manages the restaurant's domain adds one
   **CNAME** record: name `catering`, value = that target.
3. Wait for DNS and the HTTPS certificate (usually minutes), then test the form.

This does not change anything on the restaurant's existing website.
