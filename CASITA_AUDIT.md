# Casita.com: SEO and UX audit (10-URL sample)

**Audit date:** 16 Dec 2026 · **Scope:** the 10 sample URLs, plus robots.txt, the sitemaps, the Arabic alternates and URL-variant probes · **Method:** raw HTML fetched with curl, parsed with BeautifulSoup, and rendered in headless Chromium using Pixel 7 emulation.

Severity scale: **P0** (fix now, it is costing rankings or trust), **P1** (high impact), **P2** (worth scheduling), **P3** (polish).
Each finding is marked **Verified** (directly observed) or **Inferred** (a likely consequence that you should check against Search Console).

---

## Summary: top 7

| # | Issue | Pages | Severity |
|---|---|---|---|
| 1 | Arabic property pages show the wrong or old property name and are mostly untranslated, yet hreflang points to them | Property, Arabic | P0 |
| 2 | ~~Listings missing from Google~~ **Revised:** the gap is explained by deliberate `noindex` on non-PBSA listings. What's left is weak internal linking to deep PBSA pages, because pagination is JavaScript-only | City / listing | P2 |
| 3 | Filtered and paginated URLs send conflicting signals: `index,follow` with a canonical to the base page, and hreflang/og:url pointing at the parameter URL | #6 | P0 |
| 4 | The `/student-accommodation` directory ships 5.2 MB of HTML (5.05 MB of it is `__NEXT_DATA__`), and its title and meta description are weak duplicates | #2 | P1 |
| 5 | Title and meta description contradict the page: "750+ rooms from £130/wk" against an on-page "809 properties, from £87.50/week" | #4, #6 | P1 |
| 6 | **Revised:** structured data exists but is injected by client-side JavaScript only (not in the server HTML), and the sold-out property's main entity has no `Offer` | #4, #7, #8 | P2 |
| 7 | Sold-out properties: the price slot reads "FROM Sold Out Per Week", the meta description still says "Book…", and the property ranks #4 in a "price: low" results list | #8, #6 | P1 |

---

## P0: critical

### 1. Arabic alternates contain wrong names and untranslated content (Verified)
- `/ar/student-accommodation/542-iq-sterling-court-london-uk` is titled **"أى كيو رافلز هاوس, لندن"**, which reads "**iQ Raffles House**, London". The same name appears in the H1 and in at least 14 image alt texts. The word "Sterling" appears nowhere in the Arabic page. This looks like an old building name (or a different property) left behind in the translation table.
- The same Arabic property page has about 3.4k Arabic characters against about 7.1k Latin characters, so most of the content is untranslated English.
- Every English property and city page declares `hreflang="ar"` pointing to these pages, which tells Google to show them to Arabic-language searchers.
- **Impact:** Arabic users see the wrong property name, a trust and legal risk on a booking site. Google may also treat the pages as low-quality near-duplicates.
- **Fix:** Sync building names into the translation table from the source of truth, re-syncing on every rename. Emit `hreflang="ar"` only when a translation is complete; otherwise leave the alternate out (and noindex the `/ar` URL, or redirect it). Run a bulk check across all `/ar/` property titles against their English names.

### 2. ~~Most listings are only reachable through JavaScript~~ REVISED: largely explained, now P2
**Update after a follow-up check (16 Dec 2026):** the client confirmed that Private Let listings are deliberately `noindex`. A follow-up check found the same applies to the other non-student-accommodation types:
- All **228** London sitemap URLs are Student Accommodation (PBSA) pages, all `index,follow`, all 200. That matches the PBSA count exactly.
- A sample of **66** non-PBSA London listings, taken from results pages 20–69 (47 Homestays, 8 Co-Living, 11 Private Let), were **all `noindex,nofollow`** and **none were in the sitemap**.
- So the indexable London inventory (~228) is fully covered by the sitemap, and the earlier "~580 missing" concern is withdrawn.

**What remains (P2):**
- Pagination is still JavaScript-only, so most PBSA pages get internal links only from the sitemap and from "similar properties" blocks. That is weak internal linking. Render `<a href="?page=N">` links anyway.
- Homestays and Co-Living are also `noindex`. Confirm that is intentional, not just Private Let: "co-living London" is a searchable market.
- Data inconsistency: the listing JSON has `no_index: false` for these buildings, yet the pages output `noindex`. Keep one source of truth.

### 3. Faceted and paginated URLs give contradictory signals (Verified)
URL #6 (`?page=2&room-types=studio&sort=low&prices=0-250`):

| Signal | Value |
|---|---|
| `meta robots` | `index, follow` |
| `canonical` | `/student-accommodation/uk/london` (the base page) |
| `hreflang` en / ar / x-default | the **full parameter URL** (self-referencing) |
| `og:url` | `/student-accommodation/uk/london?page=2` (a third variant) |
| Title, meta description, H1 | identical to the base London page |
| `?page=999` | 404 (good) · `?utm_source=x` → 200, canonical to base (good) |

- hreflang must point to canonical URLs. Pointing it at a URL whose canonical goes elsewhere invalidates the hreflang cluster. Canonicalising `?page=2` to page 1 also tells Google to ignore page 2's listings, which compounds issue #2.
- **Fix:**
  - Unfiltered pagination (`?page=N`) should be self-canonical and indexable, with a unique title (" – Page 2"), hreflang pointing to its own page-N equivalent, and og:url equal to the canonical.
  - Filter and sort combinations should be `noindex,follow` (or canonical to the base page) with **no** hreflang. Optionally, whitelist a few high-demand facets (e.g. `/london/studios`, `/london/cheap`) as clean, indexable URLs with their own content.

---

## P1: high

### 4. Directory page `/student-accommodation` is huge and has thin metadata (Verified)
- HTML is **5,213,773 bytes** decoded (622 KB transferred); **5.05 MB is the `__NEXT_DATA__` JSON**. In the same lab conditions, LCP was **3.8 s**, against 1.1–1.8 s for every other template.
- Title: "Student Accommodations In Countries" · meta description: identical text · H1: "Explore the world" · **0 H2s** · ~440 words · no hreflang (other templates have it).
- **Fix:** Trim the `getServerSideProps` / `getStaticProps` payload to what the page renders (likely a list of country and city names with counts). Write a real title, e.g. "Student Accommodation Worldwide | 1.5M+ Rooms in 60+ Countries | Casita", plus a unique meta description and H2 sections per region.

### 5. Metadata contradicts the page (Verified)
- London `<title>`/meta description: "**750+ Rooms from £130/wk**". The page itself shows "**809 properties · £87.50 from/week**" (the page data has `min_price: 87.50`).
- The filtered page (#6) reuses the same title and meta description verbatim.
- **Impact:** Inconsistent claims hurt click-through and trust; if Google judges the title inaccurate, it may rewrite it.
- **Fix:** Generate these numbers from the same data as the on-page stats (round down, e.g. "800+ properties from £87/wk"), or remove them from the title.

### 6. Structured data is added by JavaScript only (REVISED: corrected from "missing")
**Correction:** The first pass checked only the server HTML, and wrongly reported that property and city pages have no property schema. After JavaScript runs, the rendered page **does** contain a rich JSON-LD graph:
- **City page:** `CollectionPage`, `BreadcrumbList`, `ItemList` of `Apartment/Product` with `AggregateOffer`, `CollegeOrUniversity`, `FAQPage`.
- **Property page:** `WebPage`, `BreadcrumbList`, `RealEstateListing`, `ApartmentComplex/Product` with address and geo, `Room/Product` + `Offer` (`InStock`/`OutOfStock`), `FAQPage`. No `AggregateRating` (correct, since the ratings come from Google reviews).

**Remaining issues (P2):**
- It's **client-side only**. Google can read JavaScript-injected JSON-LD, but only after rendering, which is slower and less reliable. Other crawlers and AI bots often don't run JavaScript. Move the JSON-LD into the server-rendered HTML.
- **Sold-out property** (London Bridge Residence): the main `ApartmentComplex/Product` has **no `offers`** at all; the only `InStock` offers belong to the "similar properties" list. A `Product` with no offers, review or rating will likely show as invalid in Search Console's Product / Merchant listings reports. Give it an `Offer` with `availability: SoldOut` (or don't type it as `Product`).
- Validate one city URL and one property URL in Google's Rich Results Test, and check the Enhancements reports in Search Console.

### 7. Sold-out property UX and signals (Verified)
- The price block renders "**FROM / Sold Out / Per Week**" (screenshot confirmed).
- The meta description still says "**Book** London Bridge Residence…".
- On the filtered page "studios under £250, sort: price low", the sold-out property is **result #4**, so users who sorted by price land on a sold-out card.
- The page correctly returns 200, stays indexable, shows similar properties and offers a "Contact Us" CTA. Keep that.
- **Fix:** Replace the price slot with "Sold out for 2026/27 – join waitlist / see next intake". Update the meta description template for unavailable properties. Sort sold-out properties below available ones in results. Set `availability: SoldOut` in the Offer schema.

---

## P2: medium

| # | Finding | Evidence | Fix |
|---|---|---|---|
| 8 | Hydration payload bloat on every template | `__NEXT_DATA__` is 366–407 KB decoded, 60–78% of the HTML; London listing data is serialised **twice** (`pageData.buildings` and `buildings`) | Drop the duplicate and strip unused fields per building (e.g. `desc_org`, `provider_desc`, `meta_keywords`) |
| 9 | Sitemaps have no `<lastmod>`, and every entry is `priority 1` | Checked `/sitemap/uk`, `/sitemap/uk/london`; `/sitemap.xml` → 404 (robots.txt correctly points to `/sitemap-index`) | Add accurate `lastmod` values (Google uses them; it ignores `priority`); 301 `/sitemap.xml` → `/sitemap-index` |
| 10 | Contact form accessibility and conversion | Rendered form: no `<label>` on any field (placeholders only), email is `type="text"`, no `autocomplete`, phone required but name and email optional, dates are free-text `DD-MM-YYYY` | Add visible labels, `type="email"`, `autocomplete="name/email/tel"`, date pickers, and require email or name |
| 11 | Inconsistent hreflang coverage | Present on home, country, city and property pages; **missing** on directory, refer and contact pages. Sold-out property has no `ar` alternate, and its `/ar` URL **302s** to English | Apply one rule everywhere (reciprocal en/ar/x-default only when the translation exists); use 301 or 404 instead of 302 |
| 12 | Refer-a-Friend page is weak | Title "Invite Friend \| Casita.com" against og:title "Refer a Friend Terms & Conditions"; meta description "Applicable on selected tenancies"; 296 words; H1 in all caps | Align title and og:title, write a benefit-led description, and add how-it-works and FAQ content |
| 13 | Third-party IP geolocation on property pages | Client-side request to `ipapi.co` | Confirm it fires only after consent (UK GDPR/PECR), or do geolocation at the edge (Cloudflare provides a country header) |

## P3: polish

- **Homepage:** 2 empty `<h2>` tags; 92 of 148 `<img>` have no width/height (lab CLS was 0, so impact is low).
- **Outbound links copied from Google Docs** on London and Melbourne pages carry tracking junk (`?sa=D&source=editors&ust=…&usg=…`), e.g. tfl.gov.uk and numbeo links. Clean them in the CMS.
- **`/index.php` 301s to `http://www.casita.com`**, a protocol downgrade plus an extra hop (HSTS covers browsers, but crawlers follow the chain). Point it straight to `https://www.casita.com/`.
- **Property H1** source text has no space after the comma: "iQ Sterling Court,London". It renders fine visually, but it looks sloppy in extracted text.
- **WhatsApp link** has `href=""` in the server HTML (filled in by JavaScript). Render it server-side.
- **Viewport** `maximum-scale=3` is acceptable, but removing the cap is the better accessibility choice.

---

## What's working (keep it)
- HTTPS with HSTS (2 years, includeSubDomains). Non-www, trailing-slash and uppercase variants all 301 to one canonical form.
- Genuine 404s for unknown cities, unknown properties and out-of-range pages. A wrong property slug 301s to the correct one (`/542-wrong-slug` → `/542-iq-sterling-court…`).
- Content is server-rendered (Next.js SSR), and filters are applied server-side.
- City and country pages have substantial unique content (3.4k–5.1k words) with a sensible H2 structure.
- Every image has alt text; lazy-loading is widespread. First-party lab LCP on city and property templates is 1.1–1.8 s.

---

# Part 2: Site-wide crawl (beyond the 10 URLs)

**Method:** downloaded all **296 sitemaps** (6,314 URLs). Crawled a stratified sample of **695 URLs**: 160 blog, 80 news, 150 property, 80 university, 120 city, 40 country, 40 other, and all 25 static pages. Then checked **1,500 internal links** found on those pages. Percentages below are from the samples and should be confirmed with a full crawl.

## Site-wide summary

| # | Issue | Scale | Severity |
|---|---|---|---|
| S1 | Indexable city and country pages where every listing is `noindex`: thin, "empty shop" pages | 44 countries with empty property sitemaps (43 are indexable and listed in `sitemap-countries`) | P1 |
| S2 | Broken internal links to removed properties | 52 of 1,500 sampled links (3.5%) return 404 | P1 |
| S3 | Fake "last modified" dates on every article | All 70 sampled blog/news posts: `dateModified`/`updated_at` = **15 Sep 2026, 12:09–12:17** | P1 |
| S4 | Blog posts competing with city pages for the same keywords | 204 accommodation-type blogs; London 17, Manchester 17, Sheffield 12, Leicester 11… | P1 |
| S5 | Sitemap hygiene | 44 empty sitemaps; 0 `lastmod`; 15 duplicate entries; 21 non-encoded non-ASCII URLs; `noindex` pages listed | P2 |
| S6 | No author or E-E-A-T signals on articles; news has no Article schema | 0/70 articles have an author; news 0/30 Article schema | P2 |
| S7 | Key static pages are empty without JavaScript, and some have no H1 | `/faqs` 55 words in server HTML (328 rendered) and no H1 even when rendered; `/how-it-works` 56 → 167 | P2 |
| S8 | Outdated evergreen content | e.g. "UCAS Clearing 2021", "UK University Entry in January 2019", "London Cost of Living 2025" | P2 |
| S9 | Inconsistent room counts | Japan page: "Tokyo – Find 127+ rooms"; the Tokyo page data has 39 listings | P2 |
| S10 | Redirecting internal links | 11 of 1,500 (0.7%), including city pages linking to blogs that 301 back to **the same city page** | P3 |
| S11 | Duplicate titles and descriptions on US listings | e.g. 3 different properties titled "Private Room in Shared 4 bed/3 bath home at The Maison on Edgecombe…" | P3 |
| S12 | Mixed URL case | 15 blog URLs with capitals (`/blog/Should-You-shift-majors`). The lowercase version 404s, while `/Student-Accommodation/...` 301s to lowercase. Inconsistent rules | P3 |

## Details

### S1. "Empty shop" city and country pages (P1, Verified)
- 44 per-country property sitemaps contain **0 URLs** (India, Japan, Brazil, China, Switzerland, Sweden, Mexico, and others).
- 43 of those country pages are still `index, follow` and listed in `/sitemap-countries`. India is the only one set to `noindex`.
- Their city pages are also `index, follow`, but every property listed on them is `noindex,nofollow` (Homestays or Private Let). Checked: Tokyo (39 homestays), Geneva (95 private lets), Bratislava (2 homestays).
- Several country pages are template-thin: Slovakia, Slovenia, Luxembourg, Cyprus, Nepal, Egypt and Israel have 105–193 words; Slovakia's meta description is "Find the best student accommodation Slovakia".
- **Why it matters:** Google sees hundreds of pages promising "student accommodation in X" that can't deliver a single indexable option. These are classic thin or doorway-like pages, and they can drag down how Google rates the whole site.
- **Fix:** Apply one rule: a country or city page is indexable only if it has at least N indexable listings (or real unique content). Otherwise `noindex,follow`, or remove it from navigation and sitemaps. Then decide whether homestay and private-let pages should stay `noindex`; if those markets matter, make the listings indexable instead.

### S2. Broken internal links (P1, Verified)
- 52 of 1,500 sampled internal links (3.5%) return **404**, almost all to removed properties. Examples:
  - `/student-accommodation/182950-nortons-student-living-edinburgh-uk`, linked from 4 pages including `/blog/student-studio-room-edinburgh-sge`
  - `/student-accommodation/111923-gillows-lancaster-uk`, linked from `/student-accommodation/uk/lancaster`
  - `/student-accommodation/243829-racines-refuge-boston-usa`, linked from `/student-accommodation/usa/boston`
- Extrapolated to the 6,098 unique internal links seen, that's roughly 200 broken links, **Inferred**.
- **Fix:** When a property is removed, 301 its URL to the city page (or the closest replacement) rather than returning 404, and strip dead links from the CMS (blog body links are hard-coded). Run a monthly broken-link crawl.

### S3. Auto-bumped "last modified" dates (P1, Verified)
- Every sampled post shows `dateModified` (and the `updated_at` field) on **15 Sep 2026 between 12:09 and 12:17**, including posts published in 2017–2021. This pattern is consistent with a bulk database update, not real editorial changes.
- Google explicitly warns against changing dates without substantive content changes; it can stop trusting the site's dates altogether.
- **Fix:** Drive `dateModified` from a dedicated "content last edited" field, not the database row's `updated_at`.

### S4. Keyword cannibalisation between the blog and city pages (P1, Inferred; verify in GSC)
- 204 blog posts target "student accommodation/housing in <place>" queries that the city pages are built to rank for (London 17 posts, Manchester 17, Sheffield 12, Leicester 11, Birmingham 10).
- 93 blog slugs end in `-sge` (e.g. `/blog/student-studio-room-edinburgh-sge`), which suggests a batch of programmatic or AI-assisted posts.
- Casita has already started consolidating (e.g. `/blog/private-student-accommodation-leeds-sge` 301s to the Leeds city page), but the city pages still link to these redirected URLs.
- **Fix:** In GSC, for each city query, check which URLs swap rankings. Merge the overlapping posts into the city page (301), or give them a clearly different intent (e.g. "how to choose" guides) that link to the city page.

### S5. Sitemap hygiene (P2, Verified)
- 44 empty `<urlset>` sitemaps are still listed in `/sitemap-index`.
- **No `<lastmod>`** in any of the 296 sitemaps.
- 15 duplicate URLs (e.g. `/student-accommodation/uk/stoke-on-trent` appears twice).
- 21 URLs with raw non-ASCII characters (`/germany/münster`, `/italy/rome/libera-università-…`). Sitemaps must percent-encode them, and the pages' own canonicals already use the encoded form (`universit%C3%A9…`), so sitemap and canonical don't match.
- `noindex` pages listed in sitemaps: `/services`, `/request-call`, `/contract-renewal`, `/new-marketing-landing`, `/student-accommodation/usa/corvallis`, a Bruges university page (6 of 695 sampled).
- Internal or test-looking pages are in the sitemap: `/marketing-landing`, `/new-marketing-landing`, `/agoda`, bank partner pages (`ICIC Bank`, `AXIS Bank`).

### S6. Weak E-E-A-T on articles (P2, Verified)
- 0 of 70 sampled articles name an author, in schema or in the page data. News posts have no `Article`/`NewsArticle` schema in the server HTML at all (0/30); blog posts have it (40/40), but without an author.
- **Fix:** Add real author bylines with short bios (accommodation experts, editors), and `author` plus `publisher` in the schema. Add `NewsArticle` to news posts.

### S7. Static pages that need JavaScript (P2, Verified)
- `/faqs` serves 55 words and no H1 in its server HTML; once rendered it has 328 words but **still no H1**. `/how-it-works` goes from 56 to 167 words, and `/become-partner` from 55 to 941. Google can render these, but slower and less reliably, and many AI crawlers don't render at all.
- **Fix:** Server-render this content, and add an H1 to `/faqs`.

### S8–S12
See the table above. For each: update or redirect dated posts (S8); compute room counts from the same query everywhere (S9); update internal links to point at the final URLs (S10); make templated US listing titles unique, e.g. add the street or building ID (S11); pick one case rule, so 301 every mixed-case URL to lowercase including the blog (S12).

---

## Limitations and what to verify next
- **Sample size:** 10 URLs plus targeted probes. Template-level issues (1, 3, 5, 7) almost certainly repeat site-wide; confirm with a full crawl (Screaming Frog / Sitebulb with JS rendering).
- **No field data:** The PageSpeed Insights API quota was exhausted, so there is no CrUX data. Lab timings came from an unthrottled data-centre connection, with GTM and Cloudflare Insights **blocked**, so real mobile performance will be **worse** than reported here. Check CrUX / Search Console's Core Web Vitals report.
- **No Search Console access:** Indexing impacts in issue 3 are inferred. Verify with GSC's Pages report and URL Inspection on a deep listing page and on `?page=2`.
- Snapshot of a single day. Prices and availability change.
