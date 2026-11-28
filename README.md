# Vistaar Exports — website

Website for **vistaarexports.com**. Plain HTML/CSS/JS — no build step.

## Files
- `index.html` — all page content (text, products, contact details)
- `styles.css` — colours, fonts, layout
- `script.js` — mobile menu + enquiry form (sends enquiry to WhatsApp)
- `favicon.svg` — browser tab icon
- `Vistaar-Exports-Brochure.pdf` — downloadable brochure (linked from Products section and footer). To update it, replace this file with the new PDF using the same name.

## Quick edits
Open `index.html` and search for these placeholders:
- `[Sea / Air]` — shipping mode (hero box)
- `[IF APPLICABLE]` — RCMC number (footer)
- `[add: WHO-GMP if applicable]` and `[COPP, GMP certificate, product dossier]` — quality section

To add a product: in `index.html`, copy one `<article class="product">` block (range rows + key combinations), change the text, and add the product to the form's `<select>` list. Keep it in line with the brochure PDF.

WhatsApp number is set in `script.js` (`WHATSAPP_NUMBER`) and in the `wa.me/917057507200` links in `index.html`.
