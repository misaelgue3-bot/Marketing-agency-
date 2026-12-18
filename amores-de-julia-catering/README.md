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

- The guisos list holds the restaurant's 7 guisos (lengua, birria, costillas, chicharrón en chipotle, pollo en mole negro, frijoles puercos, arroz rojo). To change one, edit its card in the GUISOS section and the matching `ITEMS` entry in the script.
- Guiso cards and the hero buttons use 7 photos generated with Higgsfield (Misa OK'd 3.5 credits, Dec 18). They load from Higgsfield's image host; swap in the kitchen's own photos anytime. The talavera tile shows while a photo loads.
- Whether rice and beans are one pick together or one pick each (now: one each).
- Whether catering is drop-off, or includes staff to serve.

## Photos and logo

The logo and food photos load straight from losamoresdejulia.com, the restaurant's own site.
If that site changes its file names, copy the photos into an `img/` folder here and update the `src` paths.
