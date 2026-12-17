# Los Amores de Julia Catering

One-page catering site for Los Amores de Julia (Chef Misael Guerrero's Mexican restaurant).
English and Spanish, no prices and no payment: customers pick up to 6 guisos (rice and beans count
as picks; handmade tortillas are included) and send a quote request.

## Fill in before it goes live

Open `index.html` and edit the `SITE` block near the bottom:

- `bookingUrl`: Google Calendar booking page link. When set, the quote form is replaced by the calendar.
- `whatsapp` or `email`: where quote requests go. Without one of these, the form can't send.
- `phone`, `instagram`: optional, shown under "Rather talk directly?".
- `serviceAreaEn` / `serviceAreaEs`: which cities or locations do catering.

Also confirm:

- The guisos list. It is a SAMPLE: edit the cards in the GUISOS section and the matching `ITEMS` list in the script.
- Whether rice and beans are one pick together or one pick each (now: one each).
- Whether catering is drop-off, or includes staff to serve.

## Photos and logo

The logo and food photos load straight from losamoresdejulia.com, the restaurant's own site.
If that site changes its file names, copy the photos into an `img/` folder here and update the `src` paths.
