<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-17: 2 pages have no description for search results

Filed from the crawl of 2026-12-17, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix:** Give each page a <meta name="description"> of a sentence or two saying what it offers.

**Where:**

- https://www.adaptiveinsurance.com/blog/why-fast-insurance-payouts-matter-for-small-businesses: no meta description
- https://www.adaptiveinsurance.com/old-pages/electronic-agreement: no meta description

## Items expected open

- `SITE-17-bbe3801e` /old-pages/electronic-agreement: has no description for search results (since 2026-12-17)
- `SITE-17-fe4ef5f8` /blog/why-fast-insurance-payouts-matter-for-small-businesses: has no description for search results (since 2026-12-17)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
