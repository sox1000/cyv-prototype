# City guides: content and venues (v1.23, 3 Dec 2026)

Template: T6d, `/destinations/{city}` (prototype: `/destinations/birmingham`).
This spec answers two questions: where each part of the page comes from so it
stays up to date, and which venues the guide shows.

## 1. Rule: facts from data, words from AI, a person approves

AI writes the prose. It never supplies a number, a name or a claim that is not
in the fact sheet it is given. Every figure on the page comes from a database
field with a date, so it can be refreshed without rewriting anything.

| Part of the page | Source | Refresh |
|---|---|---|
| Venue count, featured venues, popular searches | Search index (live) | Every page build (cached 24 hours) |
| Nearest stations, metro, airport and distance | POI table, NaPTAN (see `transport-and-areas.md`) | Quarterly |
| Airport rail links ("15 minutes by train") | Curated Airport links table (`transport-and-areas.md` §1.2) | When rail timetables change |
| Population | ONS mid-year estimates (city or local authority) | Yearly |
| Convention bureau, flagship venues, annual events | `Destination` record, edited by the team | When it changes |
| Intro, "Why {city}", "Conferences and meetings" paragraphs | AI draft from the fact sheet, approved by the team | Quarterly, or when facts change |
| FAQs | Templates filled from the fact sheet (no AI) | With the data |

Taxi firms are dropped: there is no reliable source, and naming firms reads as
an endorsement. Coach stations come from NaPTAN (`BCS`) if wanted.

## 2. The fact sheet

One JSON document per city, rebuilt before each AI run:

```json
{
  "city": "Birmingham",
  "region": "West Midlands",
  "population": { "value": 0, "source": "ONS mid-year estimate", "year": 0 },
  "venueCount": 231,
  "venueTypes": { "hotel": 0, "stadium": 0, "conference-centre": 0, "bar": 0 },
  "flagshipVenues": [
    { "name": "The ICC", "rooms": 0, "maxCapacity": 0 },
    { "name": "NEC Birmingham", "rooms": 0, "maxCapacity": 0 }
  ],
  "transport": {
    "rail": ["Birmingham New Street", "Birmingham Moor Street", "Birmingham Snow Hill"],
    "metro": "West Midlands Metro",
    "airport": { "name": "Birmingham Airport", "miles": 0, "railMinutes": 0 }
  },
  "conventionBureau": "Meet Birmingham",
  "teamNotes": "German Christmas market mid-November to Christmas Eve."
}
```

Zeros are placeholders: each value is filled from its source at build time.
`maxCapacity` and `rooms` come from the venues' own listings, so figures
change when the venue updates them.

## 3. Generating the text

- Use the Anthropic API with the model set in one config value (never written
  into the code), as on WakeVenues.
- **Prompt rules:**
  - British English, no dashes, 120 to 180 words per section;
  - use only facts in the sheet, and quote figures exactly;
  - no superlatives that the sheet does not support ("largest", "best").
- **Checks before saving:**
  - every number in the output must appear in the fact sheet;
  - every venue name must be a listed venue in that city.

  A failed check reruns once, then goes to the team marked "needs review".
- **Stored as a draft** (`Destination.DraftIntro`, `DraftGeneratedAt`). The
  team approves it in admin, and only then does it replace the live text. A
  hand-edited section is locked and never overwritten by later runs.
- **Shown on the page as "Updated {month year}"**, from the approval date.
- **Cost:** about 25 city guides today, 3 sections each, quarterly: well under
  £5 a year.

Do not let the AI browse the web for city facts. Web answers are often out of
date and cannot be checked automatically, which is the problem this spec
exists to avoid.

## 4. Which venues the guide shows

**Not all of them.** A guide listing every venue in the city duplicates the
`/hire/uk/{county}/{city}` results page and competes with it in Google. The
guide shows a selection and sends people to the results for the full list.

| Block | Venues | Order |
|---|---|---|
| Featured venues (8, or 12 for London) | Premium (Growth/paid) venues in the city first, labelled "Featured" | Premium by enquiries in the last 90 days, then the best-rated free venues to fill |
| Flagship venues | Named in the fact sheet (ICC, NEC) | Fixed |
| Venues by area (cities with areas) | Up to 4 per area, premium first | As above |
| Map | Every venue in the city as a pin, premium pins highlighted | All |
| "See all {count} venues" | Link to `/hire/uk/{county}/{city}` | |

**Premium placement:**
- **It's a selling point for the paid plan:** "Featured on the {city} guide".
- **The label:** paid placements must be clearly labelled ("Featured") under
  CMA and ASA rules on paid ranking.
- **Rotation:** if more premium venues exist than slots, rotate them daily so
  each gets a fair share.

## 5. Schema

BreadcrumbList, TouristDestination (name, geo, image), ItemList of the
venues shown, and FAQPage when the FAQs show.
