# Offers placement and rotation (v1.23, 3 Dec 2026)

Ben, 3 Dec 2026: spread offers across more venues, one offer per venue, rotate,
and show offers on the relevant event type and location pages too.

## Where offers appear

| Page | Which offers | How many |
|---|---|---|
| Homepage lime band | The season's offer type (admin sets the type for each month, for example Christmas party Oct to Dec, January deals Jan, summer party Apr to Jul), UK-wide | 3 |
| Event type hub `/event-types/{category}` | Offers tagged with that event type, UK-wide | 3 |
| Listing `/hire/{country}/{county}/{city}/{category}` | Offers tagged with the page's event type, venue in the page's area (town page: the town; county page: the county) | Up to 3 |
| Offers by place `/venue-offers/{country}/{county}/{city}` | All live offers in the place (existing page) | All, paged |
| Venue page | That venue's own live offers (existing) | All |

Each strip links to the matching offers page ("All offers in Southampton" goes to
`/venue-offers/uk/hampshire/southampton`). A strip is hidden when nothing matches;
never pad it with offers from other places or event types.

## Rules

1. **Live only:** start date has passed and end date has not; the venue is
   active and listed on CYV.
2. **One offer per venue per strip.** If a venue has several matching offers,
   take its most relevant one (exact event type first, then the one ending
   soonest).
3. **The pool:** all venues with a matching offer, premium venues first. Free
   venues fill the remaining places, ordered by offer enquiries in the last 90
   days.
4. **Rotation is hourly, not daily.** With 50 matching offers and 3 slots, a
   daily change would show each offer for one day in every 17. Changing every
   hour gives 72 slots a day, so every offer is seen most days.
   - **Mechanics:** shuffle the pool with a seed of the page plus the current
     hour (`hash(pageKey + yyyyMMddHH)`), then take the first 3. Pages stay
     cacheable for an hour, and every visitor in that hour sees the same set.
   - **Premium weighting:** premium venues take 2 places in the shuffled list,
     so they appear about twice as often. They are never guaranteed every slot.
5. **Labelling:** a premium slot carries a small "Featured" label, as paid
   placements must be identifiable (CMA and ASA guidance).
6. **Headline price** on the homepage band ("from £35 per guest") is the lowest
   per-person price among live offers of the season's type. When no offer has a
   per-person price, the band says "Christmas party offers" without a price.
7. **Tracking:** record an impression per offer per page view (batched), and
   clicks, so venues can see what their offer got. This also feeds the "offer
   enquiries in the last 90 days" ordering.

## Card fields

`{OfferName}` `{VenueName}` `{TownOrArea}` `{HeadlineValue}` `{OfferImage}`
(the offer's own image, else the venue's main image) `{EndsOn}` (shown when
within 14 days) `{OfferUrl}` = `/venue-offers/details/{id}/{seoUrl}`.

Prototype: homepage band, `/hire/uk/hampshire/southampton/christening-party`,
`/hire/uk/hampshire/southampton/conference`, `/event-types/christening-party`.

## Every offer card links to its own offer page (v1.30)

Offer cards on the home page, event type hubs and listings link to the
offer's detail page, `/venue-offers/details/{OfferId}/{OfferSeoUrl}`, never
to the offers index. "All offers in {Place}" links to the place's offers
listing. Enquire buttons carry `?offer={OfferId}` so the venue sees which
offer was asked about.
