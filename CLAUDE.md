# Blue Cliff Revival website

Static site for bluecliffrevival.com, Jaisan's dad's (Zhanat Beishenov) leather repair business in Woodbridge, VA. Jaisan maintains the site, Google Ads and SEO.

## The business

- Does: leather and vinyl furniture repair (sofas, recliners, chairs), car seats and car interior pieces, some fabric reupholstery. Boat seats are rare, so there's no boat page; don't feature them. Can take dealer and commercial jobs but doesn't have any yet.
- Owner goes by Zhanat or John (reviews mention both).
- Doesn't do: clothing, jackets, bags, purses, shoes, wood refinishing. Never add copy or keywords that suggest these.
- Started 2024/2025. No written warranty. No public prices (every job varies), so pages say "free photo quote" instead.
- Phone (240) 728-6033 takes calls and texts; most customers call first. Email bluecliffrevival@gmail.com.
- Workshop in Woodbridge, VA 22192, by appointment only. Also works at the customer's home or business.
- Service area: Woodbridge, Lake Ridge, Dale City, Dumfries, Manassas, Springfield, Fairfax, Alexandria and nearby. Best customers are within ~30 minutes in higher-income neighborhoods.

## How the site works

- Plain HTML/CSS/JS, no build step. Cloudflare Pages deploys every push to `main` within a couple of minutes and serves clean URLs (`/about` for `about.html`).
- Every file in the repo is publicly served. `_redirects` hides `CLAUDE.md` and `docs/`. Never commit customer names, lead details, or anything private.
- Quote form: Formspree form `mqapyaev` in `contact.html`, posts then redirects to `thanks.html`.
- Google Ads tag `AW-16965823802`. The "Contact" conversion must fire only on `thanks.html` and on `tel:`/`sms:` link taps, never on page load. (It used to fire on every page and wrecked the bidding data.)
- `services/index.html` lives one folder down, so its links need `../`. Root pages must not use `../`.
- Service pages live in `services/` (leather-furniture-repair, car-seat-repair, upholstery). A sticky Call / Text bar on phones is injected by `script.js`.
- SEO basics already in place: LocalBusiness JSON-LD on the homepage, canonical tags with clean URLs, `sitemap.xml`, `robots.txt`. Update `sitemap.xml` and add a canonical tag when you add a page.
- Keep images under ~300 KB (max 1600px, JPEG q80, EXIF stripped) and use `loading="lazy"` on everything except the logo.

## Rules

- Ask Jaisan before pushing site changes or touching the Google Ads account. Exception: the scheduled check-in may add new 4-5 star Google reviews with text to `reviews.html` straight to `main`, one commit per run. It never posts 1-3 star reviews; it flags them.
- After pushing, verify on the live site (add `?v=<date>` to skip cache), not just that the push worked.
- Make changes in separate, clearly named commits so any of them can be reverted on its own. Big batches: note the commit before the batch so `git revert <before>..<last>` undoes it.
- Writing style for site copy: plain and direct, contractions, no em dashes, no hype words (seamless, robust, cutting-edge, transformative).

## Where things live

- Running history (Ads numbers, leads, changes) is in the claude.ai Project "BCR", doc `claude/bcr-checkin-log.md`. Ask Jaisan to paste the latest entry if you need it.
- Reusable prompts: `docs/prompts/`. `site-audit.md` is the full audit + competitor research prompt.
