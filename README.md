# Taurus Polymers — Website v2.0

Production-ready website for Taurus Polymers, industrial plastic crate manufacturer.
Mathur, Pudukkottai, Tamil Nadu – 622 515

---

## File Structure

```
taurus-polymers/
├── index.html          # Homepage
├── about.html          # About Us
├── products.html       # Product Catalog (16 models)
├── contact.html        # Contact & Enquiry Form
├── robots.txt          # SEO – crawler instructions
├── sitemap.xml         # SEO – sitemap for Google
├── assets/
│   ├── style.css       # Global brand stylesheet
│   └── main.js         # Global JavaScript (nav, scroll, counters)
├── logo.jpeg           # Brand logo
├── factory-img.jpg     # Factory photo
├── machine.jpg         # Machine photo
└── tarus-polymers-logo.jpeg  # Original logo (keep for reference)
```

---

## Before Going Live – Checklist

### 1. Formspree (Contact Form)
The contact form on `contact.html` sends submissions via Formspree.
- Go to https://formspree.io and create a free account
- Create a new form, copy your Form ID (looks like `xyzwabcd`)
- In `contact.html`, find this line and replace `YOUR_FORM_ID`:
  ```html
  <form ... action="https://formspree.io/f/YOUR_FORM_ID" ...>
  ```

### 2. Google Maps (Location Section)
Update the Google Maps iframe `src` in `index.html` and `contact.html` with an accurate embed for your factory. Go to:
https://www.google.com/maps → Search your address → Share → Embed a map → Copy the iframe src.

### 3. Replace Product Images
All product card images currently link to an external site. Replace them with your own product photos by:
- Adding your images to the `assets/` folder
- Updating the `img` URLs in the `products` array in `products.html`

### 4. Domain & Canonical URLs
Update all `<link rel="canonical">` tags and `og:url` meta tags to match your actual domain. Currently set to `https://www.tauruspolymers.in`.

### 5. Submit Sitemap to Google
After deploying, go to https://search.google.com/search-console and submit your sitemap:
`https://www.tauruspolymers.in/sitemap.xml`

---

## Technology Stack

| Library        | Version | CDN |
|----------------|---------|-----|
| Tailwind CSS   | latest  | cdn.tailwindcss.com (replace with compiled CSS for production) |
| Alpine.js      | 3.x     | unpkg.com |
| Lucide Icons   | latest  | unpkg.com |
| Google Fonts   | Barlow + Barlow Condensed | fonts.googleapis.com |

### For Production Performance
Replace `<script src="https://cdn.tailwindcss.com">` with a compiled Tailwind CSS build:
```bash
npm install -D tailwindcss
npx tailwindcss -i ./assets/style.css -o ./assets/output.css --minify
```
Then replace the CDN tag with `<link rel="stylesheet" href="assets/output.css">`.

---

## Brand Colors

| Name   | Hex       | Usage |
|--------|-----------|-------|
| Navy   | `#0B2D4D` | Primary brand, headers, footer |
| Orange | `#F26522` | Accents, CTAs, highlights |

## Fonts

- **Barlow Condensed** – Headings (weight 700–900)
- **Barlow** – Body text (weight 400–600)

---

© 2026 Taurus Polymers Pvt. Ltd.
