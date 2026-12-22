# Teak Stays — Tulsa Bhawan

A responsive React + Vite property website using the supplied property photographs.

## Run locally
1. Install Node.js 18+.
2. Run `npm install`.
3. Run `npm run dev` and open the local URL printed by Vite.
4. Run `npm run build` for production output in `dist/`.

## Important setup before launch
- In `src/main.jsx`, replace `WHATSAPP_NUMBER = '91XXXXXXXXXX'` with the property's WhatsApp number (country code + number, digits only).
- Confirm the Google Maps search result and update its URL to the exact property pin if available.
- Confirm room inventory, rates, check-in/check-out policy and any additional amenities before publishing.

The enquiry form opens WhatsApp with check-in, check-out, guest count and room preference pre-filled. It does not collect payment or confirm availability automatically.
