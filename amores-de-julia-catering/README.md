# Los Amores de Julia Catering

One-page catering site for Los Amores de Julia (Chef Misael Guerrero's Mexican restaurant).
English and Spanish, no prices and no payment: customers add trays or a package to "My order"
and send a quote request.

## Fill in before it goes live

Open `index.html` and edit the `SITE` block near the bottom:

- `bookingUrl`: Google Calendar booking page link. When set, the quote form is replaced by the calendar.
- `whatsapp` or `email`: where quote requests go. Without one of these, the form can't send.
- `phone`, `instagram`: optional, shown under "Rather talk directly?".
- `serviceAreaEn` / `serviceAreaEs`: which cities or locations do catering.

Also confirm:

- Which dishes go on the catering menu (taken from the restaurant's dinner menu) and the tray sizes.
- The three sample packages (La Comida, La Fiesta, El Gran Amor) and what each includes.
- Whether catering is drop-off, or includes staff to serve.

## Photos and logo

The logo and food photos load straight from losamoresdejulia.com, the restaurant's own site.
If that site changes its file names, copy the photos into an `img/` folder here and update the `src` paths.
