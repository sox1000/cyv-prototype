# Churches for "Near your church": data spec (v1.10, 2 Dec 2026)

The christening filter "Near your church" and the card line "0.4 miles from
St Mary's" need a table of churches with coordinates. This uses the same
`Poi` table as crematoriums (occasion-config spec, section 4) with
`Type = 'church'`, so no new code is needed beyond loading the rows.

## Source: OpenStreetMap

There is no national open list of UK churches. The Church of England's
A Church Near You covers Anglican churches only and is not published as
open data. Council "places of worship" files on data.gov.uk cover a few
areas only. OpenStreetMap is the only free source that covers the whole UK
and every denomination.

- Download: the Geofabrik Great Britain extract (`great-britain-latest.osm.pbf`),
  plus the Ireland and Northern Ireland extract for NI.
- Keep: `amenity=place_of_worship` with `religion=christian` and a `name`.
  Roughly 40,000 to 50,000 rows for Great Britain.
- Store: name, denomination (`denomination` tag: anglican, catholic,
  methodist, baptist, ...), lat/lng (centre point for buildings), postcode
  and town (from `addr:*` tags, or postcode lookup from lat/lng via ONS
  Postcode Directory), and the OSM id so refreshes update rather than duplicate.
- Refresh: quarterly, matching the transport POI job.
- Licence: ODbL. Show "Church locations © OpenStreetMap contributors" in
  small text under the filter or wherever a church distance appears.
  Showing results is fine; if CYV ever publishes the church list itself as
  a download, it must be shared under ODbL too.

## Table

```sql
-- Same Poi table as crematoriums, extra columns for churches
ALTER TABLE Poi ADD Denomination varchar(40) NULL, Postcode varchar(10) NULL,
                    SourceId varchar(30) NULL, IsVerified bit NOT NULL DEFAULT 0;
-- Type = 'church'; SourceId = 'osm:way/67888622'
```

## How the filter uses it

1. The family types a town, postcode or church name; the "Choose a church"
   box suggests churches within 5 miles of the page's town, most-used first.
2. Distance choices: within 1, 3 or 5 miles (straight line, from venue lat/lng).
3. Elasticsearch: `geo_distance` from the chosen church's point. No per-venue
   precomputation needed; the nearest church per venue is optional
   (`nearest_church_miles`, nightly) for the card line.
4. Show the filter only on christening pages (and later naming days,
   weddings if added), and only when the page's town has 3 or more churches.

## Quality

- OSM names are good but not perfect. Venue owners and families can report a
  wrong or missing church (link under the filter); fixes are made in CYV's
  copy and flagged `IsVerified = 1` so the quarterly refresh keeps them.
- Venues often name their nearest church in their description. A one-off
  check of venue text against church names in the same town finds gaps.
- Optional later: the Church of England's Parish Church dataset via a data
  request to their Research and Statistics team, for Anglican service times
  and parish names.

## Order of work

1. Load OSM churches into `Poi` (Type 'church'), town and postcode filled.
2. Add the ES field and wire `near_poi` for christening (already in FilterRegistry).
3. Card line "0.4 miles from St Mary's" when a church is chosen.
4. Later: "Christening venues near {church}" pages for the most-searched
   churches only (policy engine decides; noindex below the venue threshold).
