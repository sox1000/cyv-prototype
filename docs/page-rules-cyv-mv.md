# Page rules: ChooseYourVenue and Meeting Venues

Agreed with Ben, 24 Nov 2026. This sets which page type owns which kind of
search, so CYV pages don't compete with each other or with Meeting Venues.

## The split

**ChooseYourVenue (CYV)** is the established, trusted domain, so it ranks
**venues** for every occasion: social, family and corporate (conferences,
Christmas parties, summer parties, team building, awards, gala dinners).

**Meeting Venues (MV)** ranks **individual rooms** for meetings and
training: meeting rooms, boardrooms, training rooms, day delegate rate
searches.

CYV keeps its room pages, which get traffic, but as part of each venue. It
does not run room results pages.

### What the CYV Search Console data shows (Aug to Nov 2026)

| Page type | Pages in top 1,000 | Clicks | Avg position | Decision |
|---|---|---|---|---|
| Venue results `/hire/...` | 655 | 7,410 | 35.6 | Main ranking target. Most of the gains are here. |
| Venue page `/venues/{venue}` | 146 | 1,321 | 10.1 | Keep |
| Room page `/venues/{venue}/room-hire/{room}/{id}` | 118 | 1,134 | 9.7 | Keep, and add FAQs (docs/specs/room-page-faqs.md) |
| Venue × occasion `/venue/{venue}/{eventType}` | 37 | 339 | – | Keep where it has its own content (policy engine) |
| Offers `/venue-offers/...` | 16 | 188 | – | Keep |
| Room results `/room-hire/...` | 0 | 0 | – | Retire: 301 to `/hire` |

Searches for meetings and conferences bring CYV almost nothing: 4 clicks
from 1,250 impressions ("corporate venue hire" at position 40). Christmas
searches do work. "Function room hire near me" and "pubs with function
rooms near me" (about 290 clicks) are party searches, and they stay with CYV.

## Who owns which search

| Search intent | Owner | Page type |
|---|---|---|
| {occasion} venues in {place}, including conference, Christmas party, summer party | CYV | `/hire/{country}/{county}/{city}/{category}` |
| function rooms / party rooms / rooms to hire in {place} | CYV | `/hire/...` for the closest occasion (birthday party or private party) |
| {venue name}, {venue} events | CYV | `/venues/{venue}` |
| {room name} {venue} | CYV | room page |
| {venue} Christmas party, {venue} wedding | CYV | `/venue/{venue}/{eventType}` |
| {venue} Christmas menu / package / deal | CYV | `/venue-offers/details/{id}/{seoUrl}` |
| meeting rooms / boardroom / training room hire in {place} | MV | MV room results |
| day delegate rate {place} | MV | MV room results |
| conference venues in {place} | CYV | `/hire/.../conference` (MV can list the same venues but doesn't target this phrase) |

## Rules by page type (CYV)

### Venue results `/hire/...`
- Venue cards only, never room cards. Corporate occasions use the same
  template as social ones, written for that audience (occasion config).
- Card facts for corporate occasions: largest theatre capacity, number of
  rooms, lowest day delegate rate.
- One contextual link to Meeting Venues on meeting-type occasions
  (conference, meeting, training) for people who only need one room. No
  site-wide links to MV, and no MV links on social occasions.
- Indexing follows the page policy engine (docs/page-policy-engine-spec.md).

### Venue page `/venues/{venue}`
- The main page for the venue name. Lists every room, each linking to its
  room page.
- Canonical to itself.

### Room page `/venues/{venue}/room-hire/{room}/{id}`
- Stays indexed. Canonical to itself. It must link up to the venue page and
  across to the venue's other rooms.
- Auto-generated FAQs from room data (docs/specs/room-page-faqs.md) keep each
  page unique.
- Title leads with the room and venue name, not the city plus "room hire",
  so it doesn't compete with results pages.

### Venue × occasion `/venue/{venue}/{eventType}`
- Indexed only when the venue has content specific to that occasion
  (package, menu, offer, or a description of that event). Otherwise
  noindex, canonical to `/venues/{venue}` (current policy engine states).

### Offers `/venue-offers/details/{id}/{seoUrl}`
- Targets the specific offer ("{venue} Christmas party nights 2026"), not
  the general occasion search.
- Must link to the matching venue × occasion page when one exists, so the
  two don't compete for "{venue} Christmas party".
- Expired offers: 301 to the venue × occasion page, or to the venue page if
  there isn't one.

### Retiring `/room-hire` results
- Every `/room-hire/{country}/{county}/{city}/{category}` 301s to
  `/hire/{country}/{county}/{city}/{category}`.
- If that /hire page doesn't exist, it 301s to the nearest one that does,
  in this order: the county page for that category, then the city page for
  that category, then `/event-types/{category}`.
- Remove `/room-hire` from the sitemap (DynamicSitemap.cs) and from all
  internal links.
- Checked in Search Console (12 months to 24 Nov 2026): the 27 `/room-hire`
  results pages with clicks earned 83 between them, the largest being
  international (Durban, Laval, Malta). The pattern redirect covers them;
  check that each target /hire page exists and is indexed.
- Room pages (`/venues/{venue}/room-hire/...`) are not affected.
- Older addresses `/{county}/{city}/{category}/room-hire-and-event-space`
  (and `/{county}/{category}/room-hire-and-event-space`) currently 301 to
  `/room-hire/...` (RoomController). Change that redirect to point straight
  at `/hire/{country}/{county}/{city}/{category}`, so there is one hop, not
  two. These still matter: 149 of them earned 751 clicks in the 12 months
  to Nov 2026, against 83 clicks for the 27 `/room-hire` results pages.
- Category slugs stay as they are in the event type and venue style tables
  (e.g. `funeral-wake`, `birthday-party`, `bars-and-pubs`). Lower-case the
  target (`/Hotels` becomes `/hotels`).

## Birthday milestones (18th, 21st, 30th ... 100th)

Agreed with Ben, 12 Dec 2026, from Search Console (3 months to 12 Dec
2026, top 1,000 queries and pages).

### What the data shows
- Birthday searches: 21,180 impressions, 327 clicks. Only 9% name an age
  (1,962 impressions), and half of those are 18ths (1,055). 21st 255,
  40th 220, 50th 171, 30th 127, 16th 48, 60th and older about 50 together.
- Birthday results pages earned about 1,900 clicks, almost all on the
  main `/hire/.../birthday-party` pages. Only five city milestone pages
  reached the top 1,000 (Dubai 18th, 21st and 40th, Lincoln 18th,
  Cramlington 18th), under 900 impressions between them.
- The blog posts on planning a 30th, 50th and 70th rank at about
  position 5, so national content per age works; city pages per age do not.
- Anniversary, engagement and retirement pages and searches do not reach
  the top 1,000. No sub-pages for them for now. Christmas sub-types
  (office party, party nights) belong to ChristmasVenues.com.

### Rules
The city milestone URLs stay as they are on the live site:
`/hire/{country}/{county}/{city}/birthday-party/{nth}-birthday-party`.
Each is one of three states, set by the policy engine:

| State | When | What the page does |
|---|---|---|
| Indexed | 18th, 21st, 30th, 40th and 50th (the big milestone searches), in cities where at least 5 venues have ticked that age; start with the larger cities, then add more as Search Console shows impressions. 16th, 60th and 70th join a city only once it shows steady impressions | 200, `index,follow`, canonical self, its own intro (what suits that age), in the sitemap |
| Filter view | Every other age and city | 200, `index,follow`, **canonical to the city birthday page**, results filtered to that age, not in the sitemap, not linked from link lists |
| Redirect | No venue in the city has ticked that age | 301 to the city birthday page |

- Do not combine `noindex` with a canonical to another page; Google treats
  them as conflicting signals. Filter views use the canonical alone.
- National pages, one per age (16th to 100th), stay indexed; 80th, 90th and 100th are national only (no indexed city pages) with their own
  copy on what suits that age, and link to the matching blog post. Keep the
  live URL for them.
- On the city birthday page, the ages show as **filter chips** (see the
  prototype `/hire/uk/hampshire/southampton/birthday-party`), not as a
  "Top searches" list of links. A chip for an indexed age links to its
  page; the others apply the filter in place.
- The age options come from the CMS field Venue Caters For > Birthday
  Party dropdown, so filter values always match what venues ticked. One
  list everywhere: 16th, 18th, 21st, 30th, 40th, 50th, 60th, 70th, 80th,
  90th, 100th. (Replaces the two different lists in
  occasion-config-filter-registry-spec.md.)
- Headings and titles never put two numbers together ("12 18th birthday
  party venues"). When the occasion label starts with a number, write
  "{count} venues for {occasion} in {place}" in the results heading, and
  "{Occasion} Venues in {Place}: {count} to Compare" in the title.
- CYV's own Search Console figures undercount 30th, 40th and 50th: the site ranks around position 25 to 30 for them, and the export shows only the top 1,000 searches. Judge demand from a keyword tool as well.
- Review the indexed set every quarter from Search Console: an age and city
  with steady impressions moves up to Indexed; one with none for two
  quarters drops to Filter view.

### Live bug to fix now
The Southampton birthday page shows a block headed "Top Searches for
Funeral Wake in Birmingham". The heading takes the wrong occasion and the
wrong city. Until the chips replace it, the heading must use the page's own
occasion and city.

## Location links: event type, county, town

Agreed with Ben, 12 Dec 2026. Every occasion has a complete path down and
back up, so Google can crawl every indexed page and visitors can widen or
narrow the area.

| Page | Links down | Links up |
|---|---|---|
| Event type hub `/event-types/{occasion}` | "{Occasion} venues by county": every county with an indexed county page, grouped under region headings, with venue counts; plus popular towns | Event types index |
| County `/hire/{country}/{county}/{occasion}` | "{Occasion} venues by town in {County}": every town with an indexed town page, with counts | Breadcrumb to the hub; "nearby counties"; "All counties" (hub, #by-county) |
| Town `/hire/{country}/{county}/{city}/{occasion}` | Area pages where they exist (transport-and-areas.md) | Breadcrumb to county and hub; "All of {County}"; nearby towns |

- **Regions are headings, not pages.** The live URLs go country, county,
  town, with no region level. Region pages would be another set of thin
  pages, so regions only group the county list on the hub.
- **Only indexed pages are linked** (policy engine Status = indexed). Towns
  below the threshold are not linked; their venues still appear in the
  county results.
- Counts are venues for that occasion in that place, from the same query
  as the results.
- Every breadcrumb level links (the live Hampshire link was empty).
- Prototype: `/event-types/christening-party#by-county`,
  `/hire/uk/hampshire/christening-party`, and the Southampton christening
  page linking back up.

## International

CYV is a global directory, but almost every paying venue is in the UK, and
the plan is to grow the network abroad.

- UK pages come first in navigation, the home page and the sitemap order.
- The international tree stays (`/hire/{country}/...`, for example
  `/hire/malta/christmas-party`, which already gets clicks). The same policy
  engine applies: an overseas page is indexed only when it reaches the
  venue threshold. Thin country and city pages stay noindex until they have
  enough venues, so they don't drag down the domain.
- Overseas pages use the same templates and URL shape as the UK, so adding
  a country is data, not new code.
- Meeting Venues follows the same approach, on its own domain.

## Checks before launch
- No `/room-hire/` results URL returns 200.
- No internal link points to a `/room-hire/` results URL.
- Every room page links to its venue page.
- Sitemap holds venue results, venue pages, room pages, indexed venue ×
  occasion pages, indexed birthday milestone pages and live offers only.
- Birthday milestone filter views carry a canonical to the city birthday
  page and are not in the sitemap.
