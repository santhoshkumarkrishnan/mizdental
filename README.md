# MIZ Dental Clinic — Website

A single-page, SEO-friendly site built with HTML, Bootstrap 5 (grid/utilities) and a custom design system on top.

## Before you publish — must-do checklist

1. **Phone / WhatsApp number**
   Search the project for `XXXXXXXXXX` and `91XXXXXXXXXX` and replace with the real number:
   - `js/main.js` → `CLINIC_WHATSAPP_NUMBER` (digits only, with country code, e.g. `919876543210`)
   - `index.html` → every `tel:+91XXXXXXXXXX` link
   - `index.html` → the JSON-LD `"telephone"` field near the top of `<head>`

2. **Domain**
   The site is configured for `https://mizdental.in/` in `index.html` (canonical, Open Graph, JSON-LD), `sitemap.xml`, and `robots.txt`.

3. **Keep photos current**
   The site includes clinic and patient photos. Add new, authentic clinic/team photos as they become available, compress them for fast loading, and use accurate alt text.

4. **Reviews**
   The site links visitors to the Google listing rather than displaying unverified sample testimonials. Only publish genuine patient feedback with permission, and do not offer incentives or selectively ask only happy patients for reviews.

5. **Instagram feed**
   Right now there's a "Follow us" card linking out to @mizdental. To show live posts embedded on the site, you'd need a third-party embed tool (e.g. SnapWidget, Elfsight, or Instagram's own Basic Display API) since Instagram doesn't allow free direct embedding without one. Let me know if you want this wired in.

## SEO already set up

- Descriptive `<title>` and meta description targeting "dentist HRBR Layout / Kalyan Nagar Bengaluru"
- Open Graph + Twitter card tags
- `Dentist` structured data (JSON-LD) — clinic description, address, coordinates, service area, hours, map, and price range
- Semantic HTML5 (`header`, `section`, `footer`, proper heading hierarchy)
- `sitemap.xml` + `robots.txt`
- Fast-loading: no heavy images, system-friendly fonts, minimal JS

### Google Business Profile work (outside this codebase)
- Verify the profile and keep its real-world business name, address/map pin, phone, website, and hours consistent with the site.
- Choose **Dentist** as the primary category if it accurately describes the business. Add secondary categories only when they accurately represent services offered and are available in Google's category picker; do not add keywords to the business name.
- Keep the profile's services and photos complete and current. Ask all patients neutrally for an honest review after a visit; never buy reviews, offer incentives, or gate review requests.
- Reply helpfully to reviews while protecting patient privacy. Review pace and local ranking cannot be guaranteed by website changes.

### Hosting
- Host on a fast platform (Netlify/Vercel/GitHub Pages all work well with this static setup).

## Structure

```
index.html      Main page and service directory
services/       One SEO-friendly detail page per treatment
style.css       Shared design system and page styling
main.js         Nav, booking modal -> WhatsApp handoff, scroll reveals
robots.txt
sitemap.xml     Homepage plus all service detail URLs
```

Each treatment page uses a descriptive static URL such as `services/root-canal-treatment.html`, with a unique title, meta description, treatment explanation, FAQ content and links back to the main site. Add new service pages to both the homepage service grid and `sitemap.xml`.

## Local preview

Just open `index.html` in a browser — no build step needed.
