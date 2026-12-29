# A&N Serviços

Static Portuguese website for a cleaning business in Florianópolis and region. Includes seven service pages covering cleaning and gardening, a searchable 18-product catalog, contact forms, and a calendar that prepares booking requests for WhatsApp.

## Preview

To open the website on your computer:

1. Open PowerShell or a terminal in this project folder (`A&N cleaning`).
2. Start the local web server:

```powershell
python -m http.server 5173 --bind 127.0.0.1
```

3. Leave that terminal running and open `http://127.0.0.1:5173` in your browser. The homepage is `index.html`.
4. When you are finished, return to the terminal and press Ctrl+C to stop the server.

If `python` is not recognized, try `py -m http.server 5173 --bind 127.0.0.1`. No npm install or build step is required.

## Maintain

- `index.html` owns the shared navbar, booking dialog, and footer. After editing shared markup, run `python scripts/complete_site.py` to copy it to the service, shop, and information pages.
- `booking.js` owns provisional working hours, the Brasília-time calendar, and WhatsApp requests. Change `bookingHours` there, then run the synchronization script to update the static hours tables too.
- `Index.js` handles the menu and homepage contact form. `compra.js` handles catalog filtering; edit products in `compra.html`.
- Social icons without business profile URLs remain unavailable. Replace those spans in the homepage footer with links and accessible labels once the URLs are supplied, then synchronize.
- Requests are sent by the visitor in WhatsApp. There is no booking database, automatic reservation, payment processing, or live team calendar. Availability must be confirmed by the business.

## Verify

```powershell
python scripts/verify_site.py
node scripts/verify_flows.cjs
node --check Index.js
node --check booking.js
node --check compra.js
```

Checks cover local routes/assets, labels and controls, shared booking/hours, metadata, calendar time boundaries, WhatsApp message creation, and product search. Browser layout and real WhatsApp handoff should also be checked on desktop and mobile.

## Before launch

The generated sharing image is `cleaning.img/Images/an-social-preview-v2.png`. To finish WhatsApp/Open Graph link previews, run `python scripts/configure_sharing.py --site-url https://YOUR-PUBLIC-DOMAIN/` with the real website URL, then deploy the updated HTML and image. The command saves the domain in `sharing.json`, writes absolute image URLs and canonical page URLs, and preserves page-specific titles/descriptions. Until a domain is configured, the metadata uses a local image path and the public preview remains unverified.

Confirm official working hours, social profile URLs, and any additional business contact details. Hours are currently labeled provisional. Add genuine reviews and client logos only with appropriate approval; demonstration testimonials and logos have been removed.

Set the production domain before adding canonical URLs, absolute social preview images, and a sitemap. Upload the static files and assets to the chosen host, and configure it to serve `404.html` for missing routes. Review `privacidade.html` whenever forms, providers, analytics, or hosting behavior changes.
