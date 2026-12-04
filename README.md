# medication-review-website

Medication Review Australia — Home Medicines Review (HMR) service website.
Live at https://www.mymedicationreview.com.au/ (GitHub Pages).

## Upgrade — December 2026

- Fixed broken hero image (`assets/pill-overlay.png`, extracted from the logo).
- Optimised images: logo 3.4 MB → 600 px version; photos resized to 1600 px wide and compressed; lazy loading and width/height attributes added; hero video now has a poster image.
- Added favicon and Apple touch icon (from the logo emblem).
- SEO: improved title and meta description, canonical link, Open Graph and Twitter cards, `robots.txt`, `sitemap.xml`, and JSON-LD (`MedicalBusiness` + `FAQPage`).
- AI search: added `llms.txt` and expanded the FAQ from 4 to 10 questions.
- Accessibility and mobile: skip-to-content link, darker muted text for contrast, and a visible Refer button on mobile.
- Fixed the enquiry-form thank-you typo and made the vCard download link relative.

The enquiry form posts via FormSubmit to hmr@mymedicationreview.com.au — the
owner must confirm the FormSubmit activation email for submissions to arrive.
