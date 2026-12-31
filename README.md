# Dudhai website

Marketing site for Dudhai, a cattle and buffalo feed plant in Lingnur, Gadhinglaj (Kolhapur district). Visitors can order or ask for a quote by WhatsApp, phone or inquiry form, in English, Marathi or Kannada.

The whole site is one file, `index.html`. There is no build step and nothing to install.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>. You need to be online for the fonts, which load from jsDelivr.

## Publish it

Any static host works. For GitHub Pages: **Settings > Pages > Deploy from a branch**, then choose `main` and `/ (root)`.

## Change contact details

Phone numbers, WhatsApp, email and links are in the `CONFIG` block at the top of the main script in `index.html`:

| Key | Used for |
| --- | --- |
| `phoneFarmer` | Farmer & Sample Desk, and every "Call" button |
| `phoneBulk` | Bulk / Distributor Desk |
| `whatsapp` | Every WhatsApp button and the inquiry form |
| `email` | Footer email link |
| `maps` | "Get Directions" button |
| `brochure` | Link to your own PDF. If empty, the page generates a one-page English PDF |
| `formEndpoint` | URL that accepts a JSON POST. If empty, the inquiry form opens WhatsApp |

With `formEndpoint` set, the form sends `name`, `phone`, `role` (`farmer`, `owner` or `dist`), `mt` and `lang`.

## Change text or translations

All text is in the `translations` object in `index.html`, under `en`, `mr` and `kn`. Each language must have the same keys.

- Plain text uses `data-i18n="key"`.
- Attributes such as placeholders use `data-i18n-attr="placeholder:key"`.
- Address, service districts and hours are `foot.addr`, `foot.brand`, `foot.districts` and `foot.hours`.
- The English text is also written into the HTML, for search engines and for browsers without JavaScript. When you change an English string, change it in both places.

The chosen language is saved in `localStorage` as `dudhai-lang`. On a first visit the site follows the browser language if it is Marathi or Kannada, and otherwise shows English.

## Ration calculator

The daily feed per animal is a rule-of-thumb estimate:

- Cows: 2 kg + 400 g per litre of milk
- Buffaloes: 2 kg + 500 g per litre of milk

A bag is 50 kg and a month is 30 days. To change the formula, look for "Ration calculator" in the script.

## Before launch

- [ ] Confirm the email address. Gmail does not allow hyphens in usernames
- [ ] Set a separate `phoneBulk` number if there is one
- [ ] Replace `maps` with the plant's exact Google Maps link
- [ ] Have the plant confirm all nutrition values, lab limits, certifications, order terms and capacity figures
- [ ] Have a nutritionist approve the calculator formula
- [ ] Have native Marathi and Kannada speakers review the translations
