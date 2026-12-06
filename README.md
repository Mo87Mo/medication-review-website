# Medication Review Australia — website redesign (5 Dec 2026)

A full visual redesign of the site, following the reference design Mo supplied
(pharmacist in a pharmacy, "Medication Review Australia" header, Home / About Us /
Services / Pharmacist / Contact nav, green JOIN OUR TEAM button, green banner).
The reference's text-overlap defect (the "Join our team" card overlapping the
banner text) is NOT reproduced: the green banner is its own band below the photo,
with no card or text over it.

## What changed vs the version currently live

- New header: the real logo emblem (rebuilt from Mo's logo file, transparent
  background, so it displays properly) + "Medication Review Australia" wordmark,
  nav Home / About Us / Services / Pharmacist / Contact, solid green
  JOIN OUR TEAM button.
- New hero: full-width pharmacist-in-pharmacy photo with a solid green banner
  underneath it ("PHARMACIST: JOIN OUR TEAM" + "Partner with us for better
  patient health." + Explore opportunities button).
- Flatter, plainer professional styling throughout: solid colours, thin borders,
  small corner radius, no gradients, no blur, no text overlaid on photos
  (photo captions are bars underneath the images).
- Video poster replaced: the old poster was a video still with a big logo
  watermark and a "Veo" mark. The new poster is a clean frame from Mo's own
  banner video (3-second mark).
- The pharmacist "Join our team" photo is now a real photo (pharmacist
  reviewing a medication list with a patient at home). The old file
  `assets/pharmacist-team.jpg` was the reference mockup itself, not a photo,
  and is no longer used — delete it from the repo if you like.
- The old `assets/hero-poster.jpg` (watermarked still) and
  `assets/pill-overlay.png` are no longer used either.

## What did NOT change

- All words, facts, prices (none), contact details, FAQs (10), JSON-LD,
  robots.txt, sitemap.xml, llms.txt, CNAME.
- The enquiry form: same fields, same FormSubmit endpoint
  (formsubmit.co/ajax/hmr@mymedicationreview.com.au). First real submission
  still needs the FormSubmit activation click in the inbox.
- The banner video file itself is unchanged.

## Image notes (provenance)

- `assets/hero-pharmacist.jpg` — the pharmacist photo cropped out of the
  reference image Mo supplied (the photo part only, no header, banner or text).
  If Mo prefers a different real photo later, swap this one file.
- `assets/logo-emblem.png` — emblem only, cut out of Mo's own logo file
  (workspace copy of logo-medication-review.png), transparent background.
- `assets/video-poster.jpg` — frame from Mo's own banner video.
- Other photos are the site's existing real photos, unchanged.

## How to put it live (same as last time)

Upload the CONTENTS of this folder (not the ZIP itself) to the repo root at
github.com/Mo87Mo/medication-review-website, replacing the existing files
(index.html, CNAME, robots.txt, sitemap.xml, llms.txt and everything in
assets/). Then wait 2–3 minutes for GitHub Pages to rebuild and hard-refresh
(Ctrl+Shift+R) to see it.

## Still to do after upload

- Visual check on desktop and phone.
- Test the enquiry form (first submission triggers FormSubmit activation email).
- Submit the sitemap in Google Search Console.
