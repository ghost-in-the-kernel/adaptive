# Automated site review: `www.adaptiveinsurance.com`

30 pages of `https://www.adaptiveinsurance.com`, read on 2026-12-17 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

## Links that need a look (2)

Each of these links answered an error or did not answer. A person is to look at every one, whatever the site means by it: nothing here is cleared by a rule. A link leaves this list only when the team lists it, with the status it answers, in the suite's expected-links block.

- `https://app.elly.ai/job-board/cmrdl3zs100f702l28szwe5o1/cmrdq40x900ua02lb8b03wf8b` answered 404; linked from /careers; broken (SITE-33)
- `https://app.elly.ai/job-board/cmrdl3zs100f702l28szwe5o1/cmrdlhktx008m02if0820odl2` answered 404; linked from /careers; broken (SITE-33)

**2 major, 4 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on.

## What this review checked

Of 41 checks, 38 ran on this crawl; 3 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 186 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (5 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source: not confirmed

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 31 addresses. 1 address of them was not linked from any page the crawl read. By kind of address, the most unseen first:

- `/*` 12 listed, 11 read, 0 linked but not read, 1 not seen; e.g. `/adaptive-agents-resource-center`
- `/product/*` 8 listed, 8 read, 0 linked but not read, 0 not seen
- `/blog/*` 5 listed, 5 read, 0 linked but not read, 0 not seen
- `/who-we-help/*` 4 listed, 4 read, 0 linked but not read, 0 not seen
- `/` 1 listed, 1 read, 0 linked but not read, 0 not seen
- `/old-pages/*` 1 listed, 1 read, 0 linked but not read, 0 not seen

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-07 At least 6 links and buttons on 6 pages have nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 \(Name, Role, Value\), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details open>
<summary>6 links and buttons listed</summary>

- `/blog/the-u-s-power-grid-is-changing---heres-what-it-means-for-your-business` \`\<a href="\#"\>\`, on 5 pages: /blog/the-u-s-power-grid-is-changing---heres-what-it-means-for-your-business, /blog/why-fast-insurance-payouts-matter-for-small-businesses, /blog/how-to-know-if-your-flood-insurance-coverage-is-enough and 2 more
- `/about` \`\<a `` href="https://montaukcap.com/">` ``
- `/about` \`\<a `` href="https://www.congruentvc.com/">` ``
- `/about` \`\<a `` href="https://generation.space/">` ``
- `/about` \`\<a `` href="https://iagfiremarkventures.com/">` ``
- `/about` \`\<a `` href="https://sunna.vc/">` ``

Up to 3 more may not be listed: the crawl notes the first 5 different ones on each page \(/about showed 8, 5 listed\).

</details>

## major SITE-33 2 links to other sites lead nowhere: the pages are gone

**Why it matters.** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix.** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

<details open>
<summary>2 links</summary>

- `https://app.elly.ai/job-board/cmrdl3zs100f702l28szwe5o1/cmrdq40x900ua02lb8b03wf8b` answered 404; linked from /careers
- `https://app.elly.ai/job-board/cmrdl3zs100f702l28szwe5o1/cmrdlhktx008m02if0820odl2` answered 404; linked from /careers

</details>

## minor SITE-15 5 pages have no main heading

**Why it matters.** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix.** Give each page one h1 naming what it shows; the site's name in the header is not it.

<details open>
<summary>5 pages</summary>

- `/site-map` no h1 with words shown
- `/solutions` no h1 with words shown
- `/who-we-help` no h1 with words shown
- `/wind-hail-deductible-calculator` no h1 with words shown
- `/careers` no h1 with words shown

</details>

## minor SITE-17 2 pages have no description for search results

**Why it matters.** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix.** Give each page a \<meta name="description"\> of a sentence or two saying what it offers.

<details open>
<summary>2 pages</summary>

- `/blog/why-fast-insurance-payouts-matter-for-small-businesses` no meta description
- `/old-pages/electronic-agreement` no meta description

</details>

## minor SITE-41 1 form field on 30 pages has no visible label, only a placeholder

**Why it matters.** A screen reader reads the placeholder out, so the field is named; but the placeholder vanishes once typing starts, so a visitor who looks back cannot see what the field was for, and placeholder text is often too faint to read. Accessibility audits flag it.

**Likely fix.** Give each field a visible \<label for="its id"\>; keep the placeholder, if at all, as an example of what to type.

<details open>
<summary>1 form field</summary>

- `/` \`\<input name="email"\>\`, on every page

</details>

## minor SITE-16 1 link on 1 page points to a part of the page that is not there

**Why it matters.** A visitor clicks and nothing happens: the link names a \#part no element on the page has.

**Likely fix.** Give the part it means the id the link names, or point the link at the right one.

<details open>
<summary>1 link</summary>

- `/blog` \`\<a href="\#blog-posts"\>\`

Each line stands for every one alike on a page: /blog has 5 like the one listed.

</details>

## minor SITE-24 2 security headers no page sends: unconfirmed \(what every free site checker reports\)

**Why it matters.** Each header closes off one way the site could be misused \(a downgrade to http, a script slipped in, the site framed in another to trick a click\). A missing one is a weaker defence, not a sign the site has been attacked; security reviews ask for them, and each costs a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Content-Security-Policy.

<details open>
<summary>2 missing headers</summary>

- `/` no page of the site sends Content-Security-Policy \(without it, nothing limits which scripts a page may run\)
- `/` no page of the site sends X-Frame-Options or frame-ancestors \(without it, another site can frame the page to trick a click\)

</details>

## minor SITE-29 The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

## info SITE-39 2 links to other sites did not answer the crawler: unconfirmed \(many sites block automated visitors\); open each in a browser

**Why it matters.** Many sites block an automated visitor, or answer it slowly, while they answer a person: the crawler cannot tell a site that turned it away from one that is down, so this is not said as a fact.

**Likely fix.** Open each in a browser. If it does not load there either, point the link at where the page lives now, or take it out.

<details open>
<summary>2 links</summary>

- `https://app.elly.ai/job-board/cmrdl3zs100f702l28szwe5o1/cmx3x06hf002702l52faxj3ca` answered 500, asked twice; linked from /careers
- `https://app.elly.ai/job-board/cmrdl3zs100f702l28szwe5o1/cmw0xzm5o000e02l21vzgia8x` answered 500, asked twice; linked from /careers

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
