# Weekly growth evidence — 2026-12-13 (draft; no release)

## Official owner-native GSC data
Source: [Search Analytics for Sheets export](https://docs.google.com/spreadsheets/d/1ipsD0vgGjRNzpNJcX6VFPvwso0fDVz9Tphd1OJdSKoU/edit), Web search, Backup Totals. Latest data 2026-12-11; workbook modified 2026-12-13T02:36:22Z. Two calendar days' lag; final/dataState flag not exposed. Weighted position uses rounded daily position. Query×page data is partial, NOT whole-page totals.

| Window | Clicks | Impressions | CTR | Approx. weighted position |
|---|---:|---:|---:|---:|
| Nov 14–Dec 11 (28 days) | 36 | 7206 | 0.50% | 14.71 |
| Nov 14–27 | 17 | 3456 | 0.49% | 13.88 |
| Nov 28–Dec 11 | 19 | 3750 | 0.51% | 15.48 |
| Nov 28–Dec 4 | 6 | 2038 | 0.29% | 15.81 |
| Dec 5–11 | 13 | 1712 | 0.76% | 15.10 |

Independent 14-day periods: clicks +11.8%, impressions +8.5%, position worsened (higher) by 1.61; last week versus previous week clicks rose 6 to 13 while impressions fell 16.0%. Small samples and mix changes; no causal assertion. Previous Nov 29 rolling report 28/6328/~15.15 overlaps current 28-day window.

## New change in visible demand: carrier investigation before rewriting
Read every dated query×page tab Nov 28–Dec 11: first week visible 0 clicks/816 impressions vs property 6/2038; second week 4/640 vs property 13/1712. Combined 4/1456 vs property 19/3750. Privacy suppression and row availability prevent treating rows as full page/query totals.

| Visible page/term | Nov 28–Dec 4 impressions / clicks / pos | Dec 5–11 impressions / clicks / pos |
|---|---|---|
| Carrier guide | 39 / 0 / 16.25 | 3 / 0 / 4.67 |
| Scratching post guide | 9 / 0 / 15.33 | 29 / 0 / 23.21 |
| Health hub | 310 / 0 / 7.60 | 244 / 2 / 9.50 |
| Vet costs hub | 126 / 0 / 57.83 | 109 / 0 / 50.04 |
| Vancouver trainers guide | 54 / 0 / 36.81 | 37 / 0 / 27.54 |
| Puppy potty training guide | 25 / 0 / 59.72 | 30 / 0 / 48.60 |

Previous report Nov 14–27 carrier guide 460 visible impressions vs 42 Nov 28–Dec 11, ~90.9% lower visible impressions. Main term cat carrier 33 visible impressions Nov 28–Dec 4 (13.90 avg), not among leading terms in last week; do not claim zero true search exposure or deindexing. Last week scratching post term 16 impressions/0 clicks/~22.82; useful test candidate but not a proven replacement. Last week's health-club branded-like terms (107 pet health club canada, 69 pet health club, 23 pethealth club canada impressions; 2 clicks on middle term) may be other-brand navigational intent; do not count as qualified buyer traffic. Only four named-query clicks visible, all on brand-like terms.

### Technical and SERP triage (read-only)
- /guides publicly lists carrier and scratcher pages. Direct carrier retrieval failed twice in web extraction, then following the Guides link retrieved current full carrier HTML text today, including Nov 6 update, two merchant links, hard/soft grid and size worksheet. This is not a confirmed outage nor a Google index verdict. Some other retrieved public pages have crawl snapshots 1–4 weeks old. Main MDX carrier matches decision guidance; no duplicate or blind title change during drop diagnosis.
- Competitor: [PetSmart Canada carrier buying guide](https://www.petsmart.ca/learning-center/cat-care/what-kind-of-cat-carrier-should-i-buy/A0107.html) gives common hard/soft distinctions; differentiate with Canadian airline operator checks, exact-model limitations and measured fit. [CFIA transport guidance](https://inspection.canada.ca/en/importing-food-plants-animals/pets/transporting-pets) supports room to stand, lie, turn, safe ventilation and operator-specific requirements. Current scratcher guide already covers usable area, footprint, orientation and assembly; [VCA Canada scratching behaviour](https://vcacanada.com/know-your-pet/behavior-) and [Best Buy Canada scratching post category](https://www.bestbuy.ca/en-ca/shop/home-living/scratching-posts) reinforce buyer checks. No fabricated review/testing.
- [Google diagnosing traffic drops](https://developers.google.com/search/docs/monitor-debug/debugging-search-traffic-drops): verify affected page/query, search demand, crawl/indexing, data anomalies and algorithm timeline before editing. [Official status history](https://status.search.google.com/summary?hl=ca) records Dec 8–9 spam update; Nov 24 announcement of Dec core update is informational, not proof of rollout. Carrier visible decline predates Dec 8. No penalty or algorithm causation asserted. [People-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) and [qualified outbound links](https://developers.google.com/search/docs/crawling-indexing/qualify-outbound-links) apply; no paid ranking credit.
- Current main tree 4e28f51034f8c0ad9e69a55411d1f571ae8909ce; read carrier, scratcher, community category route and offers registry. Vet Costs route still selects first four related published guides; public extraction still shows generic resources and not priority written-estimates guide in first slots. Existing #35/#42 overlap; no duplicate implementation.
- Page Indexing: ONLY official snapshot 2026-10-22, 66 indexed/32 not indexed (52 days old). Need one current Page Indexing export and stored URL Inspection for /guides and /guides/choosing-a-cat-carrier-in-canada (Google-selected canonical, crawl date, indexing state). If available, page-only GSC Performance last 28 days and preceding 28 days for carrier, to distinguish actual page impressions from hidden queries; whole-property export is already available. No sitemap or impression proxy for index counts.

## Revenue path, new primary-source prospect
[Tuft & Paw partner program (CA)](https://www.tuftandpaw.com/en-ca/pages/partner-program) explicitly separates publisher applications from social creators (partnerships@tuftandpaw.com). [Creator community](https://www.tuftandpaw.com/pages/collab) accepts US/Canada, describes gifting, codes, content creation, affiliate and usage rights. [Separate affiliate page](https://www.tuftandpaw.com/en-ca/pages/affiliates) advertises 12% and 60-day cookie, but names ShareASale; treat as potentially legacy, current network/payout/eligibility and cash terms unverified until current agreement. No offer, sample, paid fee or agreement confirmed. Existing #52 creator pitches can be adapted for a cat scratching/space UGC video. Proposed deliverable: 20–30 sec real cat lifestyle video, demonstrate observed scratching orientation and compare usable surface and footprint; no medical/test claims, no forced cat behavior. Separate production fee, usage licence, exclusivity, commission terms, disclosures; do not send without owner approval. Existing affiliate disclosures pending legal review; no ad purchase.
- Main registry still shows two Amazon Catit entries verified Oct 9, reviewBy Nov 8, account final review pending. Do not extend dates. #71 prior isolated 441 browser cases passed; remote deployment mapping still blocked.
- Vercel read-only domain-to-project lookup on Dec 13 returned 403 forbidden, no access to this domain; no unchanged retry or scope bypass. No remote preview/production QA. Ahrefs metadata accessible, Free workspace units 0, no paid add-ons. GSC Wizard indexing tracker payment_required. No subscription purchase.

## Existing drafts and non-overlap
13 open PRs checked: #76 raincoat (new since last report; in-review/noindex), #71 safety, #70 reports, #66 editorial overlap, #65 audit, #52 commercial research, #50 preview crawl, #49 export, #42/#35 community, #31 comparison title, #30 Guides, #11 puppy. #76 remains untouched. This addition is documentation only on existing #70; no executable change, publication state, canonical, robots, affiliate placement, sitemap, outreach, payment or production release. CI exact head and readback to be checked separately; no deployed QA claimed.

## Next three highest priorities
1. Diagnose carrier exposure change: fresh Google URL Inspection and page-only performance, compare query/country/device and prior interval; confirm deployed canonical/indexability, then decide whether to alter title or links. No major rewrite while evidence incomplete.
2. Verify Vercel production target and deployed preview; preserve #71 safety fixes, recheck current merchant account/expiry and exact-head QA before explicit owner-approved release.
3. Verify current TikTok analytics and brand identity, prepare one paid-UGC/affiliate proposal for Tuft & Paw or existing shortlisted brand, obtain approved terms and send consent. Use scratcher guide as a potential buyer-intent test; no paid links or fabricated claims.
