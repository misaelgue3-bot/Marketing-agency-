# El Riqui Catering — website

One-page, bilingual (English/Spanish) site for the El Riqui ceviche trailer
(catering under the El Riqui marisquería brand). It is a single static file
(`index.html`) with no build step and no server, separate from the LocalLift
agency app in the rest of this repo. The folder keeps its old name
`el-ricky-catering/` so earlier links still work.

## Page outline

1. **Header** — El Riqui wordmark, section links, EN/ES switch, "Get a quote" button
2. **Hero** — headline, short pitch, two buttons, trailer illustration
3. **How it works** — tell us about your event → pick your menu → we roll up and serve
4. **Menu** — dishes taken from the El Riqui restaurant menu (ceviches, aguachiles, tostadas, aguas frescas)
5. **Packages** — La Fiestita / La Pachanga / El Fiestón (quoted, no listed prices)
6. **The trailer** — what we bring, what the host needs, photo slots
7. **Our story** — catering from the El Riqui family
8. **FAQ** — travel area, booking lead time, cost, allergies, rain
9. **Quote form** — sends the request as a ready-to-send WhatsApp message (or email)

## Look

Colors and lettering follow the El Riqui restaurant site (mariscos de carreta):
red `#DE0031`, yellow `#FFE73B`, ocean blue `#006B90`, sky blue `#35A5BB`,
dark maroon text `#2A0D08`. Headings are Montserrat Black, labels Oswald,
body Lato. All colors are CSS variables at the top of `index.html`.
The real El Riqui logo file is not in the page yet; the header uses a text wordmark.

## Before launch

Everything below is draft content to confirm or replace:

- [ ] Confirm the name and spelling: **El Riqui**.
- [ ] Fill in the `SITE` block at the bottom of `index.html`
      (WhatsApp, phone, email, Instagram, restaurant link, service area).
      Until a WhatsApp number or email is set, the quote form cannot send.
- [ ] Pick which restaurant dishes the trailer serves (menu section).
- [ ] Set the real **package** contents and guest sizes (and prices, if you want them shown).
- [ ] Add real **photos** of the trailer and food in the three photo slots and, ideally, the hero.
- [ ] Add the El Riqui logo file if the restaurant can share it.
- [ ] Confirm the FAQ answers match how you actually operate.

## Preview

Open `index.html` in a browser, or run `npx serve el-ricky-catering`.

## Domain (last step, needs the restaurant owner's OK)

The site works on any static host (Render static site, Cloudflare Pages,
Netlify, GitHub Pages). To put it on a subdomain of the restaurant's domain,
for example `catering.mariscoselriqui.com`:

1. Deploy this folder to the static host and add the subdomain as a custom domain there.
2. The host shows a DNS target. Whoever manages the restaurant's domain adds one
   **CNAME** record: name `catering`, value = that target.
   The restaurant site is built on Wix, so if the domain was bought through Wix,
   the record is added in Wix under Domains → Manage DNS records → CNAME.
   If the domain is at another registrar (GoDaddy, Google/Squarespace, etc.),
   it is added there instead.
3. Wait for DNS and the HTTPS certificate (usually minutes to a few hours), then test the form.

Adding a subdomain does not change anything on the restaurant's existing website.
