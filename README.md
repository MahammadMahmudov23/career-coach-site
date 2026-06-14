# [Name] — Career Growth Coach

A premium single-page website for an independent career coach. Confident, motivating, results-driven — credible, never hustle-bro.

- **Identity:** warm paper `#F7F4EC` + ink `#16181D` + a controlled "sunrise" ascent gradient (`#FF8A1E → #FF477E`). Type: **Clash Display** + **Satoshi** (Fontshare).
- **Signature:** a rising "trajectory" curve that draws on scroll + count-up result stats.
- **Stack:** static HTML/CSS/JS · GSAP + ScrollTrigger · Lenis · no build step.

## Run locally
Open `index.html`, or serve it: `python3 -m http.server 8000`.

## Sections
Home (trajectory + stats) · About & credentials · Programs (3 packages, ₼ prices) · Results band (count-up metrics) · Process (4 steps) · Resources (+ example article modal) · Client wins · FAQ · Booking (→ WhatsApp + email, free discovery call) · Contact · closing CTA. Floating WhatsApp button on every screen.

## (a) Placeholders to replace
- `[Name]` — the coach's name (in `index.html`)
- `[Street Address]`, `[District]`, `[industry]`, `[12]`
- `hello@example.az` — email (in `index.html` **and** `js/app.js`)
- `994000000000` — WhatsApp number (in `js/app.js` and every `wa.me/` link)
- `+994 00 000 00 00` / `tel:+994000000000` — phone
- Prices (₼ values) and program details in the Programs section
- The stats in the Results band (`data-count` values) and the hero
- Testimonials (names, roles, result tags) and the `*` disclaimer
- Social links (`href="#"` — LinkedIn / Instagram)
- The map: replace the `.map .ph` block with a Google Maps `<iframe>`

## (b) Adding real photos
Each photo slot is a `.ph` block with `aria-label="IMAGE: …"`. Replace it with:
```html
<img src="assets/portrait.webp" alt="Portrait of [Name]" loading="lazy"
     style="width:100%;height:100%;object-fit:cover">
```
Sizes: about portrait 1000×1250, article cover 1200×675.

## (c) Change the WhatsApp number
In `js/app.js`, set `const WA = '994000000000'` to the real number (digits only). Then find-replace `994000000000` across `index.html` for the static `wa.me/` links.

## Deploy (GitHub Pages)
```bash
git init && git add . && git commit -m "Coach site"
gh repo create career-coach-site --public --source=. --push
# Settings → Pages → Deploy from a branch → main → /root → Save
```

> Stat figures and testimonials are illustrative placeholders — replace with real, verifiable results before launch. Coaching supports your effort; it does not guarantee outcomes.
