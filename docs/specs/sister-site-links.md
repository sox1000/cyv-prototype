# Sister-site links on wake, baby shower and prom pages: integration spec (v1.6, 1 Dec 2026)

## Why

Search Console (3 months to 29 Nov 2026) shows ChooseYourVenue's funeral wake
pages getting steady traffic: 261 clicks from wake and funeral searches, led by
`/hire/uk/norfolk/norwich/funeral-wake` (89), `/hire/uk/hampshire/southampton/funeral-wake` (73)
and `/hire/uk/essex/chelmsford/funeral-wake` (50). WakeVenues, the group's
specialist wake site, ranks for the same searches. One clear link from each
CYV wake page to the matching WakeVenues page sends families to the fuller
listing and passes some ranking strength to WakeVenues.

Ben, 1 Dec 2026: the same for baby showers and proms. CYV's baby shower
pages had 144 clicks in the same period (Exeter 18, Aberdeen 15, Hull 12),
and its prom pages 28. BabyShowerVenues and PromVenues are the group's
specialist sites for those occasions.

Prototype: `/hire/uk/hampshire/southampton/funeral-wake` (block after the
results, plus one FAQ). Baby shower and prom pages use the same `.sister-link`
component with the copy below; no separate prototype page.

## Occasion config

Add to `OccasionConfig` (see docs/occasion-config-filter-registry-spec.md), so a
future sister site is a config row, not code:

| CYV occasion slug | Sister site | Base URL | Register | Heading | Sentence | Button |
|---|---|---|---|---|---|---|
| `funeral-wake` | WakeVenues | `https://www.wakevenues.co.uk` | sombre | More wake venues in {placeName} on WakeVenues | WakeVenues lists only venues for funeral receptions and celebrations of life, with crematoriums nearby, sample prices per head and answers to the questions families ask. Enquiries are free. | See wake venues in {placeName} |
| `baby-shower` | BabyShowerVenues | `https://www.babyshowervenues.co.uk` | celebratory | More baby shower venues in {placeName} | BabyShowerVenues lists venues chosen for baby showers, from afternoon tea rooms to private dining, with prices, capacities and ideas for the day. Enquiries are free. | See baby shower venues in {placeName} |
| `prom-and-graduation-ball` | PromVenues | `https://www.promvenues.co.uk` | celebratory | More prom venues in {placeName} on PromVenues | PromVenues is built for schools and prom committees, with price per student, capacities and each venue's arrangements for under-18 guests. Enquiries are free. | See prom venues in {placeName} |

FAQ (one per page, same URL as the block):
- Wake: "Where else can I find wake venues?"
- Baby shower: "Where else can I find baby shower venues?"
- Prom: "Where else can I find prom venues?" (answer mentions under-18 arrangements)

## Where it appears

| Surface | Content | Conditional |
|---|---|---|
| T1 listing, after results and the nearby band | `.sister-link` block: eyebrow "From our sister site", H2, one sentence, button (copy from the config table) | Occasion has a sister site and `{sisterUrl}` exists |
| T1 FAQ | One "Where else can I find…" question with an in-text link | Same |

Never on other occasions, venue pages, room pages, the footer or the menu.
Christening, birthday and the other occasions get nothing.
One link target per page (both placements use the same URL).

## Finding the sister-site URL

All three sites share one URL pattern: `/venues/{county}` and
`/venues/{county}/{town}` (cities without a county use `/venues/{city}`,
for example `/venues/bristol`).

1. Nightly job fetches `{baseUrl}/sitemap.xml` for each sister site. The
   sitemap holds only indexable pages, so a match there means the page is live
   and indexed.
2. Match the CYV place by slug: town first (`/venues/{anyCounty}/{citySlug}`),
   then city (`/venues/{citySlug}`), then county (`/venues/{countySlug}`).
   Store the result in `SisterSiteLink (PlaceId, OccasionSlug, Url, MatchedOn, CheckedAt)`.
3. No match: render nothing. Do not fall back to the sister site's home page.
4. A county-level match uses {countyName} in place of {placeName}.
5. International CYV pages (Dubai, Abu Dhabi and so on) never match, as the
   sister sites are UK only.

## Link rules

- Plain `<a href>`, followed (same owner, editorially relevant), no `nofollow`,
  no UTM parameters, no `target="_blank"`.
- Register per occasion (sombre for wakes); no prices in the CYV copy.
- No schema changes. If the page later carries `FAQPage`, include the FAQ.
