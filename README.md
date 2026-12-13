# Saif Textiles — Static Website

A three-page, responsive website for Saif Textiles, built with plain HTML, CSS and JavaScript. It is suitable for GitHub Pages and does not require a build process or backend.

## Files

- `index.html` — Home page, fabric range, services and business-model overview
- `about.html` — Company background, loom capacity and detailed business model
- `contact.html` — WhatsApp contact action and Gaibi Nagar, Bhiwandi map
- `assets/css/style.css` — All styling and responsive layouts
- `assets/js/main.js` — WhatsApp link configuration and mobile navigation

## Before publishing

1. Open `assets/js/main.js`.
2. Replace `91XXXXXXXXXX` in `WHATSAPP_NUMBER` with the Saif Textiles WhatsApp Business number. Use digits only, including India's country code `91` (example format: `919876543210`).
3. Add your fabric photographs (instructions below).
4. Review the business details and wording, especially capacity, loom widths, lead time and service scope.

## Add your fabric photographs

The Home page has three fabric-photo panels in the **What We Weave** section. These are styled placeholders, so the website will not show broken image icons before you add photos.

To use your own photographs:

1. Create `assets/images/`.
2. Copy your images into that folder, for example `cotton-fabric.jpg`, `polyester-fabric.jpg` and `pc-fabric.jpg`.
3. In `index.html`, find each `<div class="fabric-photo ...">` panel and replace that panel with an image element. Example:

```html
<img class="fabric-photo" src="assets/images/cotton-fabric.jpg" alt="Plain cotton fabric woven by Saif Textiles">
```

Use the matching file and a meaningful `alt` description for each fabric. You can also add a real factory or fabric photograph to the hero area by replacing the `.hero-visual` placeholder with an `<img>` element and adjusting its CSS if needed.

## Publish on GitHub Pages

1. Create a GitHub repository, for example `saif-textiles-website`.
2. Upload **all files and folders inside this project** to the repository root. Keep `index.html` at the root level.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. GitHub will display the public website URL on the Pages settings screen after deployment.

For a custom domain, add the domain in **Settings → Pages → Custom domain**, then configure the DNS records at your domain provider as GitHub instructs. Do not put the website inside a subfolder unless you also configure the publishing source accordingly.

## Important notes

- This is a static website. It has no admin panel, database, order form or server-side functionality.
- The Google Map embed is placed only on the Contact page and points to a search for Gaibi Nagar, Bhiwandi. Adjust it to the exact unit location when you have the full address or map pin.
- The website describes Saif Textiles as a raw-fabric weaving unit. It states clearly that dyeing, printing and finishing are not offered.
- The initial monthly capacity is presented as approximately 80,000–100,000 metres, with expansion subject to confirmed demand and production planning.
