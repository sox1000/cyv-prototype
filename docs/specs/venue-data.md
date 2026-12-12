# Venue data: how we fill the detail without asking venues everything

Agreed with Ben, 12 Dec 2026. The listing pages, filters and Quick facts
need detail for every event type (ages hosted, late licence, children's
facilities, near a church and so on). Asking every venue every question
would never get answered. Instead, each piece of data comes from the first
of these sources that has it, and venues are asked only for what is left.

## Order of sources

1. **Fields the CMS already holds.** Venue Caters For › {occasion} (Max
   Capacity, Packages from, description, Birthday Party dropdown), room
   capacities by layout, Venue Facilities ticks, Venue Types, rates,
   ECOsmart. See filter-field-mapping.md for the field behind each filter.
2. **Worked out, never asked.** Distance to the nearest crematorium, church,
   station and airport (venue postcode against the POI tables). Price
   ranges, medians and counts in Quick facts (from packages). "Step-free"
   from Disabled Access. Venue type groupings.
3. **Suggested by AI from what the venue has already written, then
   confirmed by the venue.** Descriptions, Venue Caters For text, the
   venue's own website, menus and PDFs often say "late licence until 1am",
   "children welcome", "we host 18ths with door staff". An AI pass reads
   them and stores **suggestions**, each with the sentence it came from.
   The venue confirms or corrects each one with a click ("We think you
   have a late licence until 1am. Is that right?"). **Only confirmed
   answers appear on the site or in filters.** Suggestions are never shown
   as facts.
4. **Group answers.** For groups (Village, Hilton, Showcase, Hand Picked
   and so on) a question answered once at group level fills every venue in
   the group; a venue can override it.
5. **Asked, a little at a time.** What is still missing is asked as one or
   two questions in the dashboard or a short tick-box email, never as a
   long form.
6. **Filled in by the team for premium and featured venues**, from a call
   or the venue's website, because those venues show first.

## Rules for asking

- Ask only about occasions the venue already caters for. A conference
  centre never sees christening questions.
- Ask in order of search demand: 18th before 100th, conference before
  product launch. Search Console decides the order each quarter.
- At most 3 to 5 questions per occasion (below). Everything else comes from
  sources 1 to 3.
- Show a completeness score in the dashboard with the reason to act
  ("Venues that answer these get more enquiries"), and the questions still
  open.
- Never block a listing for missing answers. A missing answer only means
  that filter or Quick facts row does not show for the venue (house rule:
  render only when data exists).
- Store each answer with its source (cms, computed, ai-confirmed, group,
  venue, team) and the date, so stale answers can be asked again yearly.

## Questions per occasion

| Occasion | Questions (yes/no or pick) | Field |
|---|---|---|
| Birthday | Which ages do you host? | Birthday Party dropdown (exists) |
| | Late licence after midnight? | new tick: Late licence |
| | Dance floor or DJ? | new tick: Dance floor |
| | Parties for under-18s? | new tick |
| Christening, baby shower, naming | Children's facilities? | exists |
| | Your own cake allowed? | new tick |
| | Daytime hire? | new tick: Daytime hire |
| Funeral wake | Bookings at short notice (within 7 days)? | new tick: Short-notice bookings |
| | Daytime hire? | new tick: Daytime hire |
| | Buffet price per person | Venue Caters For › Funeral Wake › Packages from (exists) |
| Christmas party | Shared party nights, private parties, or both? | two new ticks |
| | Late licence? | new tick |
| Conference, meeting | Day delegate rate | exists |
| | Bedrooms on site | Total Bedrooms (exists) |
| | Breakout rooms | Total Event Spaces (exists) |
| Every occasion | Private room for exclusive use? | new tick: Private-hire room |

The new ticks are the ones already listed in filter-field-mapping.md under
"Not in the CMS yet", plus "Own cake allowed" and "Parties for under-18s".

## WakeVenues does this already

WakeVenues emails venues with gaps in their listing and rewrites the page
with AI once they reply (src/app/api/admin/venue-content-nudge). The same
pattern, with the confirm step above, suits CYV.
