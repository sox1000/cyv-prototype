# Answers for AI search: quick facts on listing pages

Agreed with Ben, 12 Dec 2026. People increasingly ask Google's AI answers,
ChatGPT and similar tools questions such as "how much is a 40th birthday
venue in Southampton?" or "how many guests can christening venues in
Hampshire hold?". These tools quote pages that state the answer plainly,
with numbers, near a clear heading. Every listing page (town, county, area,
event type, birthday age) therefore carries a **Quick facts** block.

## The block
Heading: "{Occasion} venues in {Place}: the facts". A line "From {count}
listed venues, updated {Month Year}". Then a definition list, one row per
question:

| Row | Answers | Source (same query as the results) |
|---|---|---|
| Venues | How many venues are there? | `{count}` within the page's radius |
| Price per person | How much does it cost? | `{ppMin}`, `{ppMax}`, `{ppMedian}` from Venue Caters For › {occasion} › Packages from |
| Room hire | Is there a hire fee? | `{hireFrom}` from Rates & capacities › Room hire from; "often free against a minimum spend" only when 3+ venues show a minimum spend |
| Guest numbers | How many guests can they hold? | `{capMin}` to `{capMax}`, plus the largest venue by name |
| Venue types | What kinds of venue are there? | `{venueTypeCounts}`: top 4 Venue Types by count |
| Occasion rows | What matters for this occasion | Christening: children's facilities, outdoor space, near a church. Wake: near a crematorium, step-free access. Birthday: bar, entertainment, late licence. Corporate: day delegate rate, bedrooms, breakout rooms, nearest station |
| County pages | Where are most venues? | `{topTowns}`: top 3 towns by count |

## Rules
- **Built from data, never typed in.** Every figure comes from the same
  Elasticsearch query as the results, so the block never disagrees with
  the list below it.
- **A row renders only when its data exists** (house rule). Price rows need
  at least 3 venues with a price; the median uses those venues only.
- Round nothing up. Counts are exact; prices are whole pounds.
- One sentence per answer, plain words, the number first.
- The FAQ section on each page answers the same questions in full
  sentences, using the same figures, with FAQPage schema.
- Place the block straight after the results, before "Planning help", so
  visitors reach venues first.
- **Schema:** the ItemList already lists each venue as EventVenue; add
  `maximumAttendeeCapacity` and, where the venue has a package price,
  `priceRange` (for example "£29 to £45 per person").
- **Let AI tools read the site:** keep robots.txt open to Googlebot,
  Google-Extended, OAI-SearchBot, ChatGPT-User, PerplexityBot and
  ClaudeBot unless Ben decides otherwise. Blocking them removes CYV from
  their answers.

Prototype: `/hire/uk/hampshire/southampton/christening-party`,
`/hire/uk/hampshire/christening-party`,
`/hire/uk/hampshire/southampton/birthday-party` and each birthday age page.
