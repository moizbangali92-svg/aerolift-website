# Off-site listings and link acquisition

Scope: getting `aerolift-cranes.com` cited and linked **from** third-party
sites. Outbound links from this site to others are a separate question and are
not an acquisition tactic — authority flows out through a link, not in.

Written 2026-12-18. Everything below is either measured from this repository,
or taken from search results and marked as unverified. Nothing here is invented.

---

## 0. Where this starts from

- **No independent listing of Aerolift was found anywhere.** A search across
  UAE B2B and crane directories returned only this site's own pages. The
  off-site footprint is effectively zero, not weak.
- **Every measured backlink points at the root**, none at an inner page
  (recorded in `DEPLOY.md`). So inner pages have to earn their own, which is
  what the insights articles and their cross-links are for.
- **Old Wix URLs are already mapped.** `/about-us`, `/contact-us`,
  `/overhead-cranes*` and the rest 301 to current routes via `_redirects`. A
  link landing on one of those is not wasted. No action needed.
- **Search indexes still hold the pre-rewrite site** — old address, old
  capacity in the hoists title, old phone numbers. That resolves on its own as
  pages are recrawled. Do not "fix" it.

## 1. Canonical NAP — settle this before submitting anywhere

Every directory form asks for name, address, phone. If the answers differ
between submissions you manufacture the inconsistency that damages local
ranking. One canonical block, copied byte-identically into every form.

| Field | Value | Status |
|---|---|---|
| Legal name | Aerolift L.L.C. | confirmed |
| Phone | +971 55 702 9550 | confirmed — matches all 27 `tel:` links and the `LocalBusiness` JSON-LD |
| Email | sales@aerolift-cranes.com | confirmed |
| Locality | Dubai Investment Park | confirmed |
| Region / country | Dubai / AE | confirmed |
| Website | https://www.aerolift-cranes.com/ | confirmed |
| **Street address** | — | **BLOCKED ON OWNER.** The site gives a district, not an address. `streetAddress` is absent from the JSON-LD for the same reason. Directory forms require a building and street. |
| **Postal / PO box** | — | **BLOCKED ON OWNER.** |
| **Trade licence no.** | — | **BLOCKED ON OWNER.** Required by chamber and several directories. |
| **Opening hours** | — | **BLOCKED ON OWNER.** Needed for Google Business Profile; also feeds `LocalBusiness.openingHours`. |

Do not submit a single listing until the four blocked rows are filled. A
listing with a guessed address is worse than no listing.

## 2. Do these before acquiring anything

These cost nothing and are worth more than the entire directory list below.

1. **Claim the Google Business Profile.** Not a backlink. The single largest
   factor for "crane supplier Dubai" and the one thing on this page nothing in
   the repo blocks. Owner action, roughly 20 minutes plus postcard verification.
2. **Fix the catalogue PDF.** `src/assets/aerolift-catalogue-2026.pdf` prints
   **+971 52 865 1180**, which matches nothing on the site. It is the document
   handed to buyers and it will contradict every listing created from section 1.
   Owner action — the PDF is a binary, not repo source we can edit cleanly.
3. **Account for the third number.** **+971 55 782 0054** appears in search
   results attributed to this company but is in no file in this repository. It
   is live somewhere off-site. Find where and correct or remove it, or it will
   keep seeding bad citations.

   *Checked again 2026-12-30: a direct search for the number in quotes returns
   nothing — no directory, no listing, no cached page. Either it has already
   been purged, or it survives only where search does not index. It is not
   worth more time until something surfaces it; treat it as dormant rather than
   urgent, and watch for it on any listing created from section 1.*

4. **Settle the name collision — added 2026-12-30, and the most concrete
   evidence on this page that the NAP work is urgent rather than tidy-up.**

   There is a second Dubai company trading as Aerolift: **Aero Lift Machinery
   L.L.C.**, at **aerolift.ae** — equipment rental, manlifts, scissor lifts,
   mobile cranes, forklifts and generators, #212 Makateb Building, Port Saeed,
   04 252 5099. Adjacent industry, same city, and it holds the shorter domain.

   Search engines are already blending the two. A search for this company
   returns a profile carrying Aerolift L.L.C.'s products and its correct mobile
   number **+971 55 702 9550**, alongside an **Al Quoz** address and
   **"equipment rentals"** as a service. Neither is true of this company: the
   address is Dubai Investment Park, and the words "rental", "hire" and "Al
   Quoz" appear nowhere in this repository. The Al Quoz line also showed up in
   an earlier check, together with the retired Wix URLs `/about-us` and
   `/contact-us`, so part of it is a stale index — but a rental service is not
   something this site has ever claimed, and the other Aerolift does exactly
   that.

   This is what inconsistent and absent citations produce. With no authoritative
   third-party listing for Aerolift L.L.C. anywhere, search engines are
   assembling an identity for it from whatever is nearby, and what is nearby is
   a company with a similar name in a similar trade. The fix is section 1 —
   one byte-identical name, address and phone, published in enough places to
   be unambiguous. There is nothing clever to do instead.

   What this does **not** warrant: contacting the other company, filing a
   complaint, or anything targeting them. They have the better claim to the
   `.ae` domain and no obligation to anyone. The work is making this company's
   own data unambiguous.

## 3. Earned links, ranked by actual value

### 3a. Manufacturer / principal distributor pages — highest value available

If Aerolift is an authorised dealer for any hoist or crane brand, that brand's
"find a distributor" page is the best link obtainable: topically exact, hard to
fake, normally a clean dofollow, and on a domain with real authority.

**BLOCKED ON OWNER: which brands is Aerolift authorised to sell or represent?**

With that answer the work is: name the principal on the relevant product page,
then email their channel contact asking for the distributor listing. A draft of
that email goes here once the brands are known.

The MT-series hoists carry a model naming convention (MT305–MT525) that implies
an OEM relationship. Identifying that manufacturer is probably the single
highest-return question on this page.

### 3b. Dubai Chambers membership

`https://dubaichambers.com/join` — membership is open to mainland and free-zone
companies. Whether the member directory is publicly crawlable could not be
confirmed; the public search tool was not findable from outside. Worth it for
the credential regardless of the link.

*Unverified: whether a member profile is indexable or carries a followed link.*

### 3c. Content-earned links

The ten insights articles are the only pages with a realistic chance of
attracting a link on merit. Nobody links to a product page. The FEM duty
classification and crane capacity pieces are the two with reference value.
This is slow and cannot be forced.

### 3d. No trade association found

No UAE or Dubai lifting / material-handling trade body with a member directory
could be confirmed. Dubai Municipality publishes technical guidance on crane
examination and certification, but it is a regulator, not a membership body
with a directory. If the owner holds a membership we do not know about, it
belongs here.

## 4. Directory targets

**Read this before working the list.** Most free directory listings are
`nofollow` and pass no authority. Their value is **citation consistency** — the
same name, address and phone appearing across the web, which is what local
search weighs — not PageRank. Treat them as address records, not links.
Dofollow status below is unverified in every case.

All URLs confirmed to exist by search on 2026-12-18. Listing terms, pricing and
quality are each site's own claim and are not independently checked.

### Tier A — crane-specific categories, strongest topical fit

`yellowpages-uae.com` carries category pages that match this business almost
exactly, several of them thinly populated:

| Category page | Listings today |
|---|---|
| `/uae/crane-suppliers` | 8 |
| `/uae/crane-manufacturers` | 15 |
| `/uae/overhead-cranes` | — |
| `/uae/crane-installation` | 9 |
| `/uae/crane-repair` | 13 |
| `/uae/crane-parts` | 30 |
| `/uae/crane-components` | 5 |
| `/uae/crane-500-ton` | 3 |
| `/uae/lifting-equipment` | 134 |
| `/uae/material-handling-equipment` | 59 |

A category with 8 entries is worth being in. `/uae/crane-500-ton` has three,
and the range is now accurate on this site to 500 t.

Note the domain: **yellowpages-uae.com**, not `yellowpages.ae`. Two other
similarly named sites exist (`uae-yellowpages.ae`, `yellowpagesae.com`) and are
separate operations.

### Tier B — general UAE B2B directories

| Site | Relevant category | Notes (self-reported) |
|---|---|---|
| `dcciinfo.com` | `/uae/dubai/cranes/12413`, `/uae/all/industrial-equipment/698502` | ~167 Dubai crane listings; ~70 industrial equipment |
| `listgcc.com` | industrial suppliers | free listing, claims buyer enquiry routing |
| `reachuae.com` | `/uae/lifting-and-material-handling-equipment-c275` | large supplier index |
| `bizlist.ae` | industrial | free standard profile, paid featured tier |
| `haiuae.com` | industrial | free tier |
| `sio365.com` | `/uae/industrial-equipment-and-supplies/` | thin entries, low effort |
| `publikpages.com` | general | low priority |
| `fyind.com` | `/uae/en/machinery/cranes` | sourcing platform, promotional listings |

### Tier C — conditional

| Site | Condition |
|---|---|
| `shipserv.com` | Marine supplier network. Only if Aerolift serves ports, shipyards or vessel operators. **BLOCKED ON OWNER: do you?** |

## 5. What we will not do

Paid link packages, private blog networks, guest-post farms, blog comment
links, forum signatures, and reciprocal link exchanges. Excessive reciprocal
exchange is named in Google's link spam policy. For a company whose product can
kill someone when it fails, a manual action on the domain is not a trade worth
making for a temporary ranking gain.

Also not this: submitting to every directory that exists. Twenty listings with
one consistent address beat eighty with four.

## 6. Order of work

1. Owner fills the four blocked rows in section 1.
2. Owner claims the Google Business Profile.
3. Owner names the brands Aerolift is authorised to sell → distributor outreach
   drafted and sent.
4. Catalogue PDF phone corrected; the stray +971 55 782 0054 traced.
5. Tier A categories submitted, one per week, using the canonical block verbatim.
6. Tier B as capacity allows.

Record each submission below as it goes in, so a later audit can check the
address that was actually used.

| Date | Site | URL of listing | Address string used | Followed? |
|---|---|---|---|---|
| | | | | |
