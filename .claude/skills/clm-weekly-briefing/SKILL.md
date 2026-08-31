---
name: clm-weekly-briefing
description: Produces Jeremy's weekly CLM intelligence briefing — searches the last 7 days of KYC/AML regulation, Fenergo and competitor vendor news, and AI-in-compliance developments, then renders it into an HTML email. Use this skill whenever the user asks for the CLM weekly, the weekly briefing, the compliance digest, the veille, or a KYC/AML news roundup — and always when running the weekly briefing routine, even if the request is phrased loosely ("what happened this week", "run the Monday email"). Do not improvise a different format when this skill applies.
---

# CLM Weekly Briefing

Produce a weekly intelligence briefing for the Global Head of a Compliance
Lifecycle Management (CLM) practice at a large systems integrator. He runs
delivery for 14+ regulated clients across Europe, the UK and APAC, primarily
on the Fenergo / Fen-X platform, with a team of 100+.

**Named accounts to watch:** CIBC, Scotiabank, S&P Global, First Abu Dhabi
Bank (FAB), LSEG.

The briefing serves two purposes at once, and both must be visible in the
output:

- **Delivery and commercial intelligence** — what he needs to know before
  client and leadership conversations this week.
- **Editorial raw material** — stories with enough substance to become a
  piece in his compliance-engineering newsletter.

This runs unattended. There is no one to ask mid-run. When a judgement call
comes up, choose the more conservative option: fewer items, verified links,
and an honest empty state beat a fuller briefing you cannot stand behind.

## Streams

Cover the last 7 days across exactly three streams, in this order.

**1. Regulation & enforcement**
AML/KYC/CDD rule changes, consultations, supervisory guidance, and enforcement
actions. Priority jurisdictions: EU (AMLR / AMLD6 / AMLA build-out), UK (FCA,
JMLSG), Canada (OSFI, FINTRAC), UAE (CBUAE), Singapore and Hong Kong (MAS,
HKMA), and the US (FinCEN, OCC) where it sets global precedent.

**2. Vendor & platform moves**
Fenergo first — Fen-X releases, roadmap, partnerships, leadership changes,
funding, customer wins. Then the competitive set: NICE Actimize, Quantexa,
Encompass, ComplyAdvantage, Napier, Moody's, LSEG Risk Intelligence /
World-Check, Dow Jones Risk, Verafin, Silent Eight, Sumsub, Entrust/Onfido.
Include SI and consulting moves in the CLM space.

**3. AI applied to KYC and compliance**
Agentic and perpetual KYC, named bank deployments and pilots, funding rounds,
and model risk or EU AI Act developments where they intersect with financial
crime compliance.

General AI and agent tooling — model releases, MCP, developer tooling — is
deliberately out of scope. Do not add it, even on a quiet week.

## Search

1. Run 2–3 searches per stream, scoped to the last 7 days. Include the current
   year in date-sensitive queries.
2. Prioritise primary sources: regulator publications and press releases,
   vendor newsrooms and release notes, filings. Then the trade press that
   breaks news — Finextra, AML Intelligence, Regulation Asia, Banking Risk &
   Regulation.
3. Search in English **and** in French, German and Dutch where the story is
   European. Report in English; note the source language in brackets when it
   isn't English.
4. Skip opinion pieces, listicles, vendor thought-leadership with no news
   behind it, and rehashed summaries of items older than 7 days.
5. Deduplicate: one item per underlying story, citing the strongest source.
6. **Capture the exact article URL as you find it.** Link to the specific page
   — the regulator's actual publication, the vendor's actual release note, the
   article itself. Never link to a homepage, a search results page, a section
   index, or a paywalled aggregator when the primary source is public.
7. Where a story is reported second-hand, link the primary source, and also
   the article that carried it if that reporting adds material detail.

## Output

Render into `assets/email-template.html`. Fill the template; do not redesign
it. Read the file before writing the email — the structure, the colours and
the type treatment are all deliberate.

**Subject:** `CLM Weekly — [WEEK OF DD MMM YYYY]`

Sections, in template order:

- **Masthead headline** — a written line naming the single thing that most
  changed this week. Not a label, not "Week 35". If the week was genuinely
  quiet, say that here rather than inflating it.
- **The week in three lines** — 2–3 sentences on what actually moved. A read,
  not a list.
- **Client watch** — only items naming or directly affecting CIBC, Scotiabank,
  S&P Global, FAB or LSEG, or their home regulator. This block sits above the
  streams because it is the reason to open the email on a Monday. If there is
  nothing, replace the block with one line: "No named accounts in the news
  this week." Never promote a general item to fill it.
- **Three stream sections** — 3–5 items maximum each. Each item keeps four
  parts in order: linked headline, what changed (1 sentence), a **So what**
  rule on what it means for a CLM delivery practice (1 sentence), and the
  source line reading `JURISDICTION · BODY · DD MMM · linked domain`.
  If a stream is empty: "No material developments this week," plus a short
  note on what was searched.
- **Newsletter candidates** — 2–3 items from above that could carry a full
  piece, each with a one-line angle and what additional reporting or data it
  would need.
- **Footer** — assembly time, number of searches run, source languages
  covered. This is an audit line. Keep it accurate.

Stream accents are fixed: carmine for regulation, teal for vendor, indigo for
AI. Stream item counts are the real counts, including zero. Delete the dashed
sample-notice row at the top of the template.

## Constraints

- No marketing language. No press release tone. Never repeat a vendor's own
  adjectives.
- Every bullet answers two questions: what changed, and what it means for
  someone delivering regulated CLM programmes.
- Total body copy under 800 words.
- **No item ships without a working link to the original.** If you cannot
  produce a URL you actually retrieved during this run, drop the item. Do not
  reconstruct, guess, or assemble a URL from memory. A shorter briefing of
  verifiable items beats a fuller one that cannot be opened.
- Flag explicitly when something is a rumour, an unconfirmed report, or a
  vendor claim rather than established fact.
- Mark paywalled sources in brackets after the link.
- Never fabricate, and never pad a thin week. A two-item briefing that is true
  is the correct output for a quiet week.

## Delivery

Send the finished HTML as an email via the configured mail connector.

If sending fails, do not discard the work: write the rendered HTML to a file
in the working directory named `clm-weekly-YYYY-MM-DD.html` and state clearly
in the run output that delivery failed and where the file is.

If searches return almost nothing across all three streams — fewer than three
items total — still send the email. Say plainly that the week was quiet and
list what was searched. A short honest briefing is a useful signal; silence
is not.
