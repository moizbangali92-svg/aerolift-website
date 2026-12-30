# Content brief — facts required before these pages can publish

Everything here is blocked on information only Aerolift has. Nothing on this
list can be researched from the open web with enough confidence to publish,
because a wrong answer on any of it is one a customer could act on.

Templates live in `src/_drafts/` and are excluded from the build, so none of
this can ship by accident. See `src/_drafts/README.md` for how to publish one.

---

## 1. MT-series hoist models — BLOCKED ON DATASHEETS

**Routes:** `/products/hoists/mt305/`, `mt308/`, `mt312/`, `mt316/`, `mt525/`

The current hoists page lists five **configurations** with capacities, and
separately lists five **model numbers**. It does not connect them. So the very
first fact each page needs — what an MT305 actually *is* — is unknown.

Per model, from the manufacturer datasheet:

| Field | Why it's needed |
|---|---|
| Which configuration this model is | foot-mounted / monorail low-headroom / monorail normal-headroom / double-rail trolley / true vertical lift |
| Rated capacity | The site says the range is 1–500 t; which part is this model? |
| Headroom class | Decides whether it fits an existing bay |
| Reeving | Only the 1.5 t true-vertical-lift unit is documented (4/2) |
| Lifting speeds, main and creep | |
| FEM duty classification | The single most load-bearing spec for a buyer |
| Motor ratings | |
| Hook path / lifting height | |
| Dimensions and dead weight | Decides whether the runway can carry it |

**Also needed:** one sentence per model on *which job it does that its
neighbour does not*. If that can't be answered for all five, these should stay
one page — five pages that differ only by a number rank worse than one good one.

---

## 2. Emirate landing pages — CANCELLED

Not being built. UAE keyword data shows roughly 20 searches a month for
geo-modified crane terms, which does not justify five pages that would each need
genuinely distinct local facts to avoid being doorway pages.

The template that existed for them has been deleted. If this is ever revived,
the requirements are in the git history of this file.

---

## 3. Aftermarket insights cluster — BLOCKED ON REGULATORY SOURCES

Two of the six are **published**: `/insights/fem-duty-classification-explained/`
and `/insights/what-an-amc-should-cover/`. Neither depends on an external
authority.

Two more have **scaffolding built** and are blocked on the questions below:
`src/_drafts/insights/crane-load-testing-uae/` and
`.../third-party-crane-inspection-uae/`. The remaining two
(`overhead-crane-inspection-checklist`, `crane-spare-parts-lead-times-uae`) are
not started.

> These two pages state legal obligations, published by the company the reader
> would pay to satisfy them. A wrong interval or a wrong authority can cause a
> real operator to skip a real test. **Answers must come from Aerolift's
> engineers.** Do not source them from competitor sites or general web search —
> the point is not to find *an* answer, it is to publish one Aerolift will stand
> behind. Where an answer is "it depends", that is a publishable answer; where it
> is "I think so", it is not.

**Update 2026-12-30 — two new articles touch this ground and unblock nothing.**
`/insights/hoist-load-testing/` and `/insights/how-to-test-crane-brakes/` were
published that day from owner-supplied copy. Both are written carefully around
the gap rather than into it: the load-testing article states plainly that
"there is no responsible one-size-fits-all percentage to apply to every hoist",
and the brake article refuses to give an air gap, a hold time or a stopping
distance, deferring each to the manufacturer's permitted values.

Neither answers a single question below. No authority is named, no interval is
given, no proof load as a percentage of SWL, no certificate validity, no
competency requirement, no consequence of not testing. **The two scaffolds stay
parked.** If anyone later assumes the subject is covered because two
load-related articles are live, it is not: those pages explain how a test works,
these answer whether the law requires one of you and when.

Do not resolve the gap by adding a figure to the published articles. A
percentage or an interval on a general article is applied by readers to
equipment it was never derived from; the failure mode is a dropped load. Figures
belong here, sourced from Aerolift's engineers, with each claim carrying its
source in the visible text (section 3c).

**The field version of 3a and 3b is `QUESTIONS-FOR-ENGINEERS.md`.** Same
questions, written to be handed to an engineer and answered rather than read by
a developer: each one has a space for the answer and a space for the source,
and it states up front that "it varies", "I don't know" and "we can't do that"
are all acceptable answers. It also carries the section 4 service-page facts,
since the same meeting can capture them. Keep the two files in step — if a
question changes here, change it there.

### 3a. Questions for the engineers — crane load testing

1. **Which authority requires load testing of overhead cranes, and does it
   differ by emirate?** Name each one that applies to customers Aerolift serves.
   1a. Do free zones (JAFZA, DIP, Hamriyah, SAIF, KIZAD) fall under their own
       authority rather than the municipality? Which ones differ?
   1b. Is there a federal requirement (MOHRE or other) that applies regardless
       of emirate?
2. **How often must a load test be carried out?** State the interval.
   2a. What is the interval keyed to — crane capacity, duty class, crane type,
       age, or industry?
   2b. What events reset or trigger it outside the normal cycle — installation,
       relocation, major repair, change of ownership?
3. **What does the test physically involve?**
   3a. What proof load is applied, as a percentage of SWL, and does that figure
       differ between a commissioning test and a periodic one?
4. **What does the customer receive afterwards?**
   4a. How long is the certificate valid, and does validity differ from the test
       interval?
   4b. Who accepts it — the municipality, the insurer, the customer's own
       auditor, all three?
5. **Who is legally permitted to carry out the test?**
   5a. What competency or accreditation must the tester hold, and who issues it?
6. **What are the consequences of not testing?** Only answer if it can be stated
   factually — enforcement action, insurance invalidation, liability. If this
   cannot be sourced precisely, the section will be cut rather than softened.

### 3b. Questions for the engineers — third-party inspection

7. **What does "third party" mean in this context?**
   7a. **The crux:** may the company that installed or currently maintains a
       crane also perform its statutory inspection? This defines both the
       reader's obligation and what Aerolift is permitted to do for an existing
       AMC customer.
8. **Who must be accredited, and by whom?**
   8a. Is accreditation recognised across all emirates, or must it be held per
       emirate or per free zone?
9. **How does a statutory third-party inspection differ from a scheduled
   maintenance inspection?** Customers routinely assume a quarterly AMC visit
   satisfies the statutory requirement. Does it? If not, saying so plainly is
   the most valuable sentence on the page.
10. **What must the inspection report contain?**
    10a. How long must it be retained, and who has to produce it on demand?
11. **How often is third-party inspection required, and is it the same event as
    the load test** or a separate one?
12. **Given the answer to 7a — what can Aerolift do for a customer whose crane
    it already maintains, and what must be referred elsewhere?** If there are
    cranes Aerolift cannot independently inspect, the page will say so.

### 3c. Standing rules for both pages

- Every claim carries its source **in the visible text**, not a code comment. A
  reader checking a compliance obligation needs to see where it came from.
- Never publish one emirate's rule as "the UAE".
- Where the honest answer is that it varies, publish the variation rather than
  the simplification.

## 4. Service page facts — BLOCKED ON THE OWNER

Added 2026-12-16. The SEO audit found the four service pages carrying 167–274
words of main content each, against ~1,600 on a blog article — the highest
commercial-intent pages on the site were the thinnest. They have been expanded
to 548–768 words, but **entirely with general crane engineering**, because none
of the facts below have ever been supplied. Each new section carries a comment
saying so.

The copy is honest and publishable as it stands. It is also generic, and
generic is its ceiling. These answers are what would make it specific:

| Fact | Page it unblocks | Why it matters |
|---|---|---|
| Response-time commitment, split by emirate and by AMC vs non-AMC | `/services/emergency-breakdown-repair/` | The page says response time is the real cost of a breakdown and then names no figure |
| What the service vans carry as standard; what is held in Dubai stores | breakdown, after-sales | The page says "the repair is only as fast as the part" and names no stock |
| Engineers on the call-out rota; hours genuinely covered | breakdown | "24/7" is currently an unqualified claim |
| Whether breakdown cover really spans all seven emirates, or only scheduled work | breakdown, services hub | Stated site-wide, never qualified |
| First-visit fix rate | breakdown | Only if known. Do not estimate it. |
| One nameable project — industry, emirate, crane type, capacity, scope | about, gallery, services | The client name can be withheld; the specification cannot be invented |

Where an answer is "it depends", that is publishable. Where it is "I think so",
it is not — the same rule as section 3.

**Update 2026-12-21 — do not confuse these two figures.** The *quotation*
turnaround of 24 hours is confirmed by the owner and was already stated
site-wide before the insights articles existed: home page, `/contact/`,
`/about/`, `/products/` and all four product pages, `/services/`, the AMC page,
the 404 page and four meta descriptions, plus the CTA label "Get a Quote in 24
Hours". `/insights/choosing-10-ton-wire-rope-hoist/` repeats it. Nothing is
outstanding there.

The first row of the table above is a different promise: how long until an
engineer physically attends a stopped bay. That has never been supplied, and
24 hours is not the answer to it. Do not let the quotation figure migrate onto
`/services/emergency-breakdown-repair/`; a quotation turnaround presented as a
call-out time would be a safety-adjacent claim nobody has made.

---

## 5. Not blocked on facts — outstanding from earlier phases

| Item | Status |
|---|---|
| **Quote form endpoint** | No backend by decision. The dead Formspree id is removed; the form now opens a pre-filled email in the visitor's own mail client. Enquiries are no longer lost, but anyone without a configured mail client cannot submit. A working Formspree id restores a real backend in two minutes — see `src/partials/quote-form.html`. |
| **Email authentication** | SPF was broken and has since been fixed — one correct Microsoft 365 record as of 2026-12-15. DMARC is published at `p=none` (reporting only). **DKIM is still not enabled**: the `selector1`/`selector2._domainkey` records do not exist, so outbound mail aligns on SPF alone and fails once forwarded. See `DEPLOY.md`. |
| **Catalogue PDF** | Still prints the old phone number `+971 52 865 1180`. Needs reissuing. |
| **Full street address** | Blocks completing `LocalBusiness` schema, a map embed, and the Google Business Profile. |
| **Client logos + signed-off testimonial** | Blocks restoring `src/partials/clients-trust-band.html`. |
| **Team photos, names, roles** | Blocks restoring `src/partials/team-band.html`. |
| **Google Business Profile** | Likely the single biggest lever on inbound enquiries, and entirely outside this repo. |
| **Old number purge** | `+971 55 782 0054` is likely still live across UAE directories. Inconsistent NAP suppresses local pack eligibility. |
| **Authorised brands** | Which hoist or crane manufacturers Aerolift is an authorised dealer or representative for. Blocks naming the principal on the product pages, and blocks the distributor-listing request that is the strongest inbound link available. The MT305–MT525 naming implies an OEM relationship we cannot identify from outside. |
| **Trade licence number** | Required by Dubai Chambers membership and by several directory submission forms. |
| **Opening hours** | Required by Google Business Profile; also completes `LocalBusiness.openingHours`. |
| **Postal address / PO box** | Required by directory forms alongside the street address above. |
| **Marine and port clients** | Whether Aerolift serves ports, shipyards or vessel operators. Decides whether the marine supplier networks are a relevant listing target or noise. |

The off-site listing targets these unblock, with the submission order and the
rule about one byte-identical address everywhere, are in `BACKLINKS.md`.

---

## 6. Article and service-page overlap — an editorial call, not a blocked fact

Added 2026-12-24, after publishing `/insights/emergency-crane-repair-uae/` and
`/insights/preventive-overhead-crane-maintenance/`. Nothing here blocks
publishing; it needs a decision rather than a fact, and the decision is the
owner's.

**The duplicate heading is resolved.** As supplied,
`/insights/emergency-crane-repair-uae/` closed with an H2 reading "What to
Have Ready When You Call" — byte-identical to an H2 on
`/services/emergency-breakdown-repair/`, covering the same ground: make,
capacity, what the crane was doing, whether a load is suspended, the fault
code. On the owner's instruction, 2026-12-24, the article's heading was
changed to "Before the Technician Arrives", taken from that section's own
opening sentence. No paragraph was altered. **The service page keeps the
original heading** and should stay the page that ranks for the transactional
query; do not retitle the article back, and do not move the original heading
off the service page.

**Update 2026-12-30 — the overlap widened.**
`/insights/crane-uptime-improvement/` was published six days after the two
articles below, and restates a good deal of both. "Maintenance must follow duty,
not the calendar alone" repeats the preventive article's "Set the Maintenance
Interval by Duty, Not Habit", down to the same example of a lightly used jib
crane against a production-critical double-girder EOT. "Critical spares reduce
the real cost of response time" repeats the emergency article's "Parts
Availability Is Part of Response Time", including the same argument that
response time is only half of recovery. Its electrical and service-data sections
overlap the preventive article too.

It was published as supplied. The framing is genuinely different — this one
addresses someone managing availability as a number, the others someone
maintaining or repairing a crane — but that is now five live pages circling the
same subject, and three of them were written within a week.

**This is worth a decision before the next article, not after.** The insights
section is at twenty articles. The useful question is no longer "is this one
good", it is "what is still missing".

That audit was done on 2026-12-30 and lives in **`EDITORIAL-PLAN.md`**: which
subjects are saturated and why, the five uncovered subjects that need no fact
the owner has not already published, and the blocked pages that are worth more
than all five. In short — the two parked regulatory pages (section 3 above) are
the highest-value writing left on this site, and more general articles on
maintenance, repair and uptime will mostly compete with what is already live.

**Three pages now cover crane maintenance.**
`/services/annual-maintenance-contract/` sells the contract,
`/insights/what-an-amc-should-cover/` explains how to read one, and
`/insights/preventive-overhead-crane-maintenance/` explains the underlying
work. They are distinguishable to a reader. Whether a search engine
distinguishes them is less certain, and the risk is that they split the same
query between them instead of one ranking well.

The split is defensible as it stands — a service page is written for someone
ready to call, an article for someone still working out what is wrong — and
the articles do link to the service pages. Two options remain open, neither
urgent:

1. ~~Retitle the article's closing section.~~ **Done 2026-12-24.**
2. Link from each service page to its matching article. No service page
   currently links to any insights article, so this would be a new pattern,
   but it is the clearest signal of which page is meant to rank for the
   transactional query. Not done — it changes four service pages, and the
   owner has not asked for it.
3. Leave the maintenance overlap and watch. If the three maintenance pages, or
   the two emergency pages, start trading positions in Search Console for the
   same query, act then rather than now.

Neither remaining item should be done by guessing at the owner's preference.
