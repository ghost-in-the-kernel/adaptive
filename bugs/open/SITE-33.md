<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-33: 2 links to other sites lead nowhere: the pages are gone

Filed from the crawl of 2026-12-17, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Sites move and close: a visitor who follows one of these links meets an error page, or nothing at all, on someone else's site, reached from this one.

**Likely fix:** Point each link at where the page lives now, or take it out. The suite's link report asks every one again on each run, and fails when one that answered stops.

**Where:**

- https://app.elly.ai/job-board/cmrdl3zs100f702l28szwe5o1/cmrdq40x900ua02lb8b03wf8b: answered 404; linked from /careers
- https://app.elly.ai/job-board/cmrdl3zs100f702l28szwe5o1/cmrdlhktx008m02if0820odl2: answered 404; linked from /careers

## Items expected open

- `SITE-33-abe23636` https://app.elly.ai/job-board/cmrdl3zs100f702l28szwe5o1/cmrdq40x900ua02lb8b03wf8b: answers 404 (linked from /careers) (since 2026-12-17)
- `SITE-33-f310dd94` https://app.elly.ai/job-board/cmrdl3zs100f702l28szwe5o1/cmrdlhktx008m02if0820odl2: answers 404 (linked from /careers) (since 2026-12-17)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
