# Editorial plan — what to write next, and what not to write again

Written 2026-12-30, after the insights section reached twenty articles. The
question is no longer whether a supplied article is good. It is whether the
subject is one the site has not already covered three times.

Hand this to whoever writes the articles. Section 3 is the list to write from.

---

## 1. The evidence

Twenty articles are live. Sorted by subject:

| Subject | Articles | Which |
|---|---|---|
| Specifying or selecting equipment | **9** | capacity, FEM duty, double girder, single girder, outdoor gantry, wall jib, 10 t hoist, headroom, pillar jib price |
| Maintenance, uptime and repair | **4** | what an AMC should cover, preventive maintenance, uptime improvement, emergency repair |
| Installation and commissioning | **3** | installation checklist, commissioning requirements, semi-gantry installation |
| Testing | **2** | hoist load testing, brake testing |
| Procurement and asset decisions | **2** | choosing a supplier, modernization versus replacement |

Those twenty articles contain **125 sections**, excluding Related Reading. Of
those:

- **11 are a version of the same point** — plan the maintenance before the
  crane enters service. It appears as "Plan Maintenance Before the Crane Enters
  Service", "...Before the Crane Enters Production", "...Before the First
  Production Lift", "Plan the First Maintenance Visit Before Production
  Starts", "The Maintenance Plan Should Be Set Before Commissioning", "Plan
  Access and Maintenance Before Commissioning", "Specify the Service Plan at
  the Same Time", and four more.
- **10 open with the same move** — "Start With the Load", "Start With the
  Lift", "Start With the Maximum Gross Lifted Load", "Start With the Approved
  Crane Specification" (twice), "Start With the Lift, Not the Catalogue",
  "Start With the Lift, Not the Crane Capacity", and others.

One section in six is one of two templates. That is not a writing problem — the
articles are individually good — it is a subject-selection problem.

---

## 2. What not to commission again

**Another specification or selection article.** Nine are live. Any new one
would restate capacity, duty class, span, headroom and runway, because those
are the only five variables and all five are already covered in depth.

**Another general maintenance, uptime or breakdown article.** Four are live and
the newest three were written within a week of each other. `CONTENT-BRIEF.md`
section 6 sets out how far they already overlap.

A new article on either subject is not wasted effort only if it is **narrower
than anything live** — a single component, a single failure mode, a single
decision — rather than another survey of the whole field.

---

## 3. Write these next — nothing blocks them

Ranked. Each needs no fact the owner has not already published.

### 3.1 The crane runway — what the building has to carry

**The clearest gap on the site.** The word "runway" appears in **18 of the 20
articles**, 112 times, and in sentences like "Building Structure and Runway
Design Cannot Be Assumed", "Check the Runway Before Finalising the
Calculation", "Verify Runway and Building Readiness". The site tells the reader
the runway decides the job, eighteen times, and never explains it.

Cover: what a runway beam carries that the crane datasheet does not mention,
why an existing building's steelwork is rarely a given, rail alignment and what
misalignment does to wheels and drives, what a structural assessment involves,
and what the reader should measure before asking for a quotation.

Target reader: someone who wants a crane in a building that was not built for
one. That is a large share of UAE enquiries and the site has nothing for them.

**Must not say:** any load figure, deflection limit, span-to-depth ratio or
tolerance. Those are structural engineering values, they vary per building, and
a reader applying a published figure to their own steelwork is the same failure
mode as a published brake setting. Describe what is assessed, not what the
answer is.

### 3.2 Which crane do you actually need — EOT, gantry or jib

**No page on the site answers this.** A search for a crane-type comparison
returns nothing. Every product page assumes the reader already knows which
product page they want, and the nine specification articles each assume the
crane type is settled.

Cover: the three or four questions that decide it — can the building carry a
runway, is the work at one station or across a bay, indoors or in a yard, how
often — and where each type stops being the right answer.

Target reader: the top of the funnel, the one who does not yet know the
vocabulary. This is the only article here that could reasonably link out to
every product page, which also makes it the most useful internal link on the
site.

**Must not say:** a price or a price range for any type.

### 3.3 Chain hoist or wire rope hoist

Chain hoists are mentioned on **seven pages** and explained on none. The hoists
product page covers the wire rope MT series only. A reader who has been told a
chain hoist might suit them has nowhere to go.

Cover: duty and lift height as the real dividing line, headroom, speed,
maintenance differences, where each is the wrong choice.

**Must not say:** that Aerolift supplies a chain hoist range unless it does —
check the product pages first. If it does not, the article should say which
applications it would recommend one for and be honest that the MT series is a
wire rope series.

### 3.4 Moving a crane to a new facility

Relocation appears as a trigger event in **four articles** — it resets load
testing, it changes the commissioning requirement, it is a modernization
decision point — and has no page. It is also a real service enquiry: companies
move premises.

Cover: what survives a move and what does not, why the new building is a new
structural problem, what has to be re-tested, and why dismantling without a
plan costs more than the move.

**Must not say:** what re-testing is legally required after a relocation. That
is section 4 territory. Say that the requirement is re-established and that it
depends on the equipment and the site.

### 3.5 Crane spare parts — identifying the right one

Already on `CONTENT-BRIEF.md`'s not-started list as
`crane-spare-parts-lead-times-uae`. The spare parts product page lists six
categories; no article explains how a part is identified on an unfamiliar
crane, why a visually identical component is often wrong, what has a long lead
time, or what obsolescence looks like before it bites.

This is the most transactional subject in the list — someone searching for a
crane part is ready to buy — and the argument is already made in fragments
across the emergency and uptime articles. It deserves its own page.

**Must not say:** a lead time in weeks for any named part, unless the owner
supplies it. Lead times are a commitment.

---

## 4. Blocked on the owner — higher value than anything in section 3

These are worth more than the five above and none can be written yet. They are
listed here so the ranking is not forgotten when an unblocked article is easier
to produce.

| Page | Blocked on | Where the questions are |
|---|---|---|
| **Crane load testing in the UAE** — who requires it, how often, what proof load, certificate validity, who may test | Answers from Aerolift's engineers. Scaffold parked in `src/_drafts/insights/crane-load-testing-uae/` | `CONTENT-BRIEF.md` §3a |
| **Third-party crane inspection in the UAE** — what counts as third party, whether the maintainer may inspect, accreditation | Same. Scaffold parked in `src/_drafts/insights/third-party-crane-inspection-uae/` | `CONTENT-BRIEF.md` §3b |
| **MT-series model pages**, five of them | Manufacturer datasheets | `CONTENT-BRIEF.md` §1 |
| **Sector pages** — precast, steel fabrication, logistics, marine | Which sectors Aerolift actually serves, and project references that are real | `CONTENT-BRIEF.md` §5, and the no-invented-proof rule in `CLAUDE.md` |

The two regulatory pages are the highest-value writing left on this site, by a
wide margin. They answer a question every crane owner in the UAE has, that
competitors answer vaguely, and that Aerolift is paid to satisfy. Twenty
articles of good general advice do not substitute for one page that answers
"does the law require this of me, and how often".

The published articles on load testing and brake testing **do not** cover this
and must not be edited to try — see the head comment on each page.

---

## 5. Rules any brief must carry

Repeated from `CLAUDE.md` because this document may be read on its own.

- **No invented proof.** Client names, logos, testimonials, counts,
  certifications, ratings and project references come from the owner or do not
  appear.
- **No UAE regulatory content.** Inspection intervals, load-test frequencies,
  accrediting authorities, certificate validity, enforcement consequences. If
  supplied copy contains one, it is published as the owner's statement and
  flagged back — it is not quietly removed, and it is not quietly kept.
- **No engineering figure on a general article.** Air gaps, hold times,
  stopping distances, proof-load percentages, deflection limits, lead times.
  A reader applies a published figure to equipment it was never derived from.
  Figures belong on a page tied to a named model or a named building.
- **No response-time or call-out commitment.** The 24-hour figure used
  site-wide is a *quotation* turnaround. How long until an engineer reaches a
  stopped bay has never been supplied. See `CONTENT-BRIEF.md` §4.
- **Every article carries a meta description under 160 characters and a title
  under 60.** Several arrived without one; they were written in-house and that
  is noted on the page, but it is better supplied.

---

## 6. Where the real ceiling is

Writing is no longer the constraint on this site. Four things are, in order:

1. **The regulatory answers** — section 4. One afternoon with the engineers.
2. **The owner facts in `BACKLINKS.md`** — street address, trade licence,
   opening hours, authorised brands. Nothing can be submitted to a single
   directory until these exist, and the brands question also unblocks the
   strongest inbound link available.
3. **Photography.** Sixteen usable photographs, all assigned since article
   five; every article since has reused one. Wide landscape photography is the
   single highest-value thing the owner could commission.
4. **Google Business Profile**, still unclaimed, blocked by nothing.

A twenty-first article does not move any of those.
