# Sample audit report (fictional)

> This is an invented example that shows the expected format. The business, URLs and findings are not real, and no website was audited. It is shortened: a real report follows all 14 sections in `templates/audit-report.md`.

**Domain:** shop.example
**Scope:** Sampled crawl, 25 of 140 discovered URLs, English
**Tools:** Web browser only. Search Console, analytics and keyword tools were not connected.

## Executive summary

Two product pages are excluded from search by a `noindex` tag, which is the most urgent fix. Several category pages also share one title. Rankings, traffic and search volume are Unknown because no data provider was connected.

## Critical and high-priority findings

| ID | Severity | Category | URL(s) | Evidence | Impact | Recommended fix | Acceptance criteria | Effort | Dependency | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| T-01 | Critical | Indexability | `/products/oak-desk`, `/products/pine-desk` | Observed: `<meta name="robots" content="noindex">` in page source | Pages cannot appear in search results | Remove `noindex` after confirming it is unintended | Live HTML has no `noindex` in meta tags or headers | S | Owner confirmation | High |
| O-01 | High | Titles | `/desks`, `/chairs`, `/shelves` | Observed: all three use the title "Shop" | Titles do not describe the pages | Write a unique title for each category | Three unique, accurate titles are live | S | None | High |

## Keyword gaps and opportunities

| Keyword | Volume | Difficulty | Gap type | Recommended action | Confidence |
|---|---|---|---|---|---|
| solid oak standing desk | Unknown | Unknown | Hypothesis | Validate with a keyword provider before creating a page | Low |

## GEO / AI-search readiness

- **Observed:** The About page does not state the company's location or founding details.
- **Recommended:** Add verified business facts supplied by the owner.
- **Unknown:** AI-answer citations were not tested.

## 30/60/90-day roadmap

- **0-30 days:** Fix T-01 and O-01.
- **31-60 days:** Improve category copy and complete the crawl.
- **61-90 days:** Connect Search Console, validate keyword ideas and re-audit.

## Unknowns

Rankings, traffic, backlinks, Core Web Vitals field data, index status, and 115 URLs that were not crawled.
