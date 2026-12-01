# WakeVenues link on wake pages: integration spec (v1.6, 1 Dec 2026)

## Why

Search Console (3 months to 29 Nov 2026) shows ChooseYourVenue's funeral wake
pages getting steady traffic: 261 clicks from wake and funeral searches, led by
`/hire/uk/norfolk/norwich/funeral-wake` (89), `/hire/uk/hampshire/southampton/funeral-wake` (73)
and `/hire/uk/essex/chelmsford/funeral-wake` (50). WakeVenues, the group's
specialist wake site, ranks for the same searches. One clear link from each
CYV wake page to the matching WakeVenues page sends families to the fuller
listing and passes some ranking strength to WakeVenues.

Prototype: `/hire/uk/hampshire/southampton/funeral-wake` (block after the
results, plus one FAQ).

## Where it appears

| Surface | Content | Conditional |
|---|---|---|
| T1 wake listing, after results and the nearby band | `.sister-link` block: eyebrow, H2 "More wake venues in {placeName} on WakeVenues", one sentence, button | Occasion is `funeral-wake` and `{wakeVenuesUrl}` exists |
| T1 wake FAQ | "Where else can I find wake venues?" with an in-text link | Same |

Never on other occasions, venue pages, room pages, the footer or the menu.
One link target per page (both placements use the same URL).

## Finding the WakeVenues URL

WakeVenues URLs: `/venues/{county}` and `/venues/{county}/{town}` (cities
without a county use `/venues/{city}`, for example `/venues/bristol`).

1. Nightly job fetches `https://www.wakevenues.co.uk/sitemap.xml`. The
   sitemap holds only indexable pages, so a match there means the page is live
   and indexed.
2. Match the CYV place by slug: town first (`/venues/{anyCounty}/{citySlug}`),
   then city (`/venues/{citySlug}`), then county (`/venues/{countySlug}`).
   Store the result in `WakeVenuesLink (PlaceId, Url, MatchedOn, CheckedAt)`.
3. No match: render nothing. Do not fall back to the WakeVenues home page.
4. A county-level match changes the heading to "More wake venues in
   {countyName} on WakeVenues".

## Link rules

- Plain `<a href>`, followed (same owner, editorially relevant), no `nofollow`,
  no UTM parameters, no `target="_blank"`.
- Sombre register: no celebratory language, no prices in the CYV copy.
- No schema changes. If the page later carries `FAQPage`, include the FAQ.
