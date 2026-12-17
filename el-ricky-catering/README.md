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
9. **Booking** — visitors pick a date on a Google Calendar booking page embedded here, and the
   booking lands on the owner's calendar. Until a booking link is set, a quote form shows instead
   (it sends a ready-to-send WhatsApp message or email).

## Look

Colors follow the El Riqui restaurant site: red header and footer `#DE0031`,
ocean-blue sections `#0077A1` / `#016484` with white text, sky blue `#33A2BA`,
yellow `#FFE73B` buttons with red text, navy `#0B2A3A` outlines.
Lettering follows El Riqui's vintage menu and promo art: Titan One headings with a
red and navy offset, Yellowtail script for small labels, Lato for body text.
All colors are CSS variables at the top of `index.html`.

Images in `img/` come from El Riqui's own website and printed menu: the logo
(`logo-white.png`, `logo-color.jpg`), the mascot menu cover, and food photos.
Some menu photos are low resolution; swap in real photos from catering events
when you have them (same file names, or edit the `<img>` tags).

## Before launch

Everything below is draft content to confirm or replace:

- [x] Name confirmed: **El Riqui**.
- [ ] Make the Google Calendar booking page (steps below) and paste its link into `bookingUrl`.
- [ ] Fill in the rest of the `SITE` block at the bottom of `index.html`
      (phone, email, Instagram, restaurant link). Service area is set to the Inland Empire; change it if needed.
- [ ] Check the menu: it lists El Riqui restaurant dishes; remove any the trailer won't serve.
- [ ] Set the real **package** contents and guest sizes (and prices, if you want them shown).
- [ ] Add a real photo of the trailer, and sharper food photos from your own events.
- [ ] Add the El Riqui logo file if the restaurant can share it.
- [ ] Confirm the FAQ answers match how you actually operate.

## Online booking (Google Calendar)

Bookings go straight onto a Google Calendar through a free appointment schedule.
It has to be made on a computer, not the phone app.

1. On a computer, make the calendar first: in Google Calendar, next to **Other calendars**
   click **+** → **Create new calendar**, name it "El Riqui Catering", time zone Pacific → **Create calendar**.
   Then go back to Google Calendar → **Create** → **Appointment schedule**.
2. Title: "El Riqui Catering". Duration: custom, for example 3 hours per event.
   Set the days and hours the trailer can work, a minimum lead time
   (for example 7 days) and **Maximum bookings per day: 1**.
3. Under **Calendars**, pick **El Riqui Catering** for the bookings, and under
   **Check calendars for availability** tick both it and your main calendar so busy days are hidden.
4. Location: **In-person meeting**. Booking form: add questions for event address,
   number of guests, type of event and package. Tick **Require email verification**.
5. Save, then **Share** → copy the booking page link and paste it into
   `bookingUrl` in the `SITE` block of `index.html`.

When `bookingUrl` is set, the quote section turns into the embedded booking page,
and every "Get a quote" button becomes "Book your date".

## Preview

Open `index.html` in a browser, or run `npx serve el-ricky-catering`.

## Domain (last step)

The site works on any static host (Render static site, Cloudflare Pages,
Netlify, GitHub Pages). It can go on its own domain, or on a subdomain of the
restaurant's domain, for example `catering.mariscoselriqui.com`:

1. Deploy this folder to the static host and add the subdomain as a custom domain there.
2. The host shows a DNS target. Whoever manages the restaurant's domain adds one
   **CNAME** record: name `catering`, value = that target.
   The restaurant site is built on Wix, so if the domain was bought through Wix,
   the record is added in Wix under Domains → Manage DNS records → CNAME.
   If the domain is at another registrar (GoDaddy, Google/Squarespace, etc.),
   it is added there instead.
3. Wait for DNS and the HTTPS certificate (usually minutes to a few hours), then test the form.

Adding a subdomain does not change anything on the restaurant's existing website.
