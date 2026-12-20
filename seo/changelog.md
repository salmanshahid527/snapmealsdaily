# Change log

| date | url | change | finding | baseline clicks/impr/ctr/pos (28d) | review on | result |
|---|---|---|---|---|---|---|
| 2026-10-11 | https://snapmealsdaily.com/about, https://snapmealsdaily.com/privacy | About rewritten (97 to about 350 words, unverifiable claims removed); privacy policy now covers cookies, advertising and third-party vendors, analytics, children, rights | adsense-readiness: required_pages, privacy_policy (policy-compliance, shipped during the Sept 2026 spam update) | 0/0/0/n/a (no GSC rows for either page) | 2026-11-08 | pending (check the readiness items, not rankings) |
| 2026-10-16 | https://snapmealsdaily.com/contact | Non-functional contact form and dead "#" social links replaced with an email-based contact page (what to write to which address, links to /about, /privacy, /disclaimer) | adsense-readiness: required_pages (policy-compliance) | 0/0/0/n/a | 2026-11-13 | pending |
| 2026-10-28 | https://snapmealsdaily.com/buffet-finger-food-ideas | Revision package (WordPress post 1875, not yet applied): invented first-person experience and "tested/guaranteed" claims removed, repeated bold phrase cut from 9 uses to 2, three unrelated internal links removed, 50-30-20 shown as a guideline, USDA-cited food-safety timing and allergen note added, answer-first intro. Title, slug and images unchanged | policy-compliance rule 5 and 3 (shipped during the Sept 2026 spam update) | 0/87/0/pos 83.4 (28d to 2026-10-25; page-level) | 2026-11-25 (28 days after the owner applies it) | pending: owner must paste the revision into WordPress; review date counts from that day |

## 2026-12-20: bug fixes (branch `seo/snapmealsdaily/2026-12-20`)

- /about, /contact and /privacy canonicalised to the home page; each now points to itself. Those pages and /disclaimer are in the sitemap.
- Post, category, disclaimer and search titles repeated the site name; the suffix now appears once.
- Bug fix, so the 28-day rule does not apply. Check after deploy: canonical tags and Search Console coverage in 28 days.
