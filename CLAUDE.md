# CYE Prototype — project brief for Claude Code

Static clickable prototype of the chooseyourvenue.com redesign. Folder paths mirror
production URLs. This repo is the design handover for a .NET/SQL Server/Elasticsearch
integration by external developers — every page converts to a Razor view.

## House rules (do not deviate)
- Every page: URL-mirroring folder + index.html; link /assets/tokens-cyv.css then /assets/base.css
- NO colours/fonts outside tokens files; components go in base.css, never per-page (small page-specific styles allowed in a <style> block only while experimental, then migrate)
- `{braced}` values = data slots for view models; realistic sample values on screen with the slot name in an HTML comment
- All schema (JSON-LD) server-rendered in <head>; abbreviated loops marked with comments
- British English everywhere; occasion register per docs/occasion-config-filter-registry-spec.md (celebratory/corporate/sombre)
- Conditional sections: render only when data exists (see room page FAQs/pricing pattern)
- Every new page must be linked from the click journey the same session it's created
- CYV is UK-first but global: international pages use the same templates and are indexed only above the venue threshold
- Accessibility: text colours meet WCAG AA (olive text #667200/#5E6900, never the lime #C4D82E as text); links in running text underlined; focus ring = dark outline + lime halo; phone menu is <details> (no JS)
- Performance: no JS, one font pair, eager+fetchpriority only on LCP images, lazy+dimensions everywhere else
- Yellow .proto-note boxes explain prototype-only behaviour
- URLs match the live .NET routes exactly (sox1000/chooseyourvenue, RouteConfigExtensions.cs + controller attributes), no trailing slashes, so launch keeps every indexed URL: /hire/{country}/{county}/{city}/{category}, /venues/{venue}, /venues/{venue}/room-hire/{room}/{id}, /venue/{venue}/{eventType}, /room-hire/{country}/{county}/{city}/{category} (retired: 301s to /hire, see docs/page-rules-cyv-mv.md), /event-types/{category}, /blog, /blog/{category}, /blog/{newsId}/{slug}, /about-us, /contact-us, /advertising, /venue-styles, /venue-offers, /venue-offers/{country}/{county}/{city}, /venue-offers/details/{id}/{seoUrl}, /destinations, /destinations/{city}. Blog page 2+ proposed as /blog?page={n} (live has load-more only)

## Build status
DONE: home / event-types index / christening hub / venue listing (banded results,
glance card, ECOsmart) / conference venue listing (corporate register, replaces the room listing) / wake listing (crematoriums,
sombre register) / venue detail (12 rooms, ECOsmart, sticky aside) / venue×occasion
×2 (indexed + noindex policy states) / room detail (layout gallery, pricing, auto-FAQs) /
blog index T8 (/blog) + article T9 (/blog/612/how-to-plan-a-christening-party) — v0.8 URLs match live routes /
offers index T10a (/venue-offers) + detail T10b (/venue-offers/details/4127/christmas-party-nights-2026) — v0.9 /
static set: /about-us, /contact-us, /advertising (sample copy to confirm) — v1.0 /
CYV vs Meeting Venues split: page rules doc, /room-hire results retired, corporate event types, room FAQs tied to live fields — v1.1 /
venue styles: /venue-styles index (inspiration), cinema hub /venue-styles/cinemas-and-screening-rooms, cinema venue /venues/vue-cinema-northampton (screens as rooms, party packages) + venue×occasion /venue/vue-cinema-northampton/birthday-party, product launch /hire/uk/bristol/bristol/product-launch (unusual venues + Longleat nearby) — v1.2 /
virtual tours /matterport-venue-virtual-tours (by style, occasion, region), groups index /groups (URL to confirm) + /group/showcase-cinemas; nav matches live menu (adds Virtual Tours, Groups, Christmasvenues.com) — v1.3 /
destinations hub T6b at /venue-directory (decided 24 Nov 2026: keeps the live URL, replaces Map Search; Venue Search in the menu points here) — v1.4 /
transport and areas: "Getting there" on venue detail, station/airport Near filter and card line on listings, area variant of T1 at /hire/uk/east-london/shoreditch/conference (nearby areas, other areas of London), "Popular area searches" on /venue-directory — v1.5 /
WakeVenues link on wake pages: sister-site block after results + one FAQ on /hire/uk/hampshire/southampton/funeral-wake, shown only when WakeVenues has an indexed page for the place — v1.6 /
christening hub hero: Popular locations moved beside the search card to fill the empty left column (`.hub-popular`, stacks under the card on phones): v1.8 /
enquiry flow: /enquiry/new/2245 (venue, offer line), /enquiry/new/2245/room/27076 (room), /enquiry/new/3112 (package), /shortlist (one enquiry to saved items), /enquiry/thanks; every Enquire and Add to shortlist button wired, package and offer buttons added; live-site review in docs/specs/enquiries.md: v1.10 /
results map: "View on map" on the Southampton christening and conference listings opens a map above the results (#map + :target, no JS; drawn stand-in for the live map provider, pins from venue lat/lng): v1.9 /
phone listings: results first, filters after them ("Filter results" jump link, "Back to results"), Update button colour fixed: v1.11 /
homepage rebuilt: 3-field search + popular searches, occasions (8), popular locations, seasonal offer band, venue styles, featured venues, planning guides, virtual tours + groups, why CYV, our sites, FAQs; WebSite/Organization/FAQPage schema: v1.12 /
homepage colour bands (`.hband`): white band for occasions + locations, full-width lime offer band, venue styles mosaic, pale lime guides band with a feature guide, ink and olive promo cards, ink "Why use" band with numbers: v1.13 /
home hero: one large featured-venue photo with a caption card linking to the venue ({heroFeature} = first MainSlideshow slide), replacing the two floating photos and stat bubble; search fields use the site font: v1.14 /
home hero background flat white (lime fade removed): v1.15 /
home hero full-width photo like the live site but ONE image (no slideshow), dark fade behind the text, white labelled search panel, stats + "Featured venue" card linking to the venue ({heroFeature}): v1.16 /
home uses live images: Red Bull Racing MK-7 hero, partner logo row under the hero (12 groups from the live slider, static, greyscale until hover), location photo tiles (London, Birmingham, Manchester, Glasgow, Cardiff, Reading) + chips, featured = venue of the month + recent venues, guides = real blog posts; live URLs noted in comments: v1.17 /
home hero copy: "Find the right venue for every occasion" + hotels, conference centres, restaurants, bars, unusual spaces for meetings, conferences, parties, celebrations; title and meta updated; occasion tiles (home + /event-types) use the live event-type images: v1.18 /
live style images: /venue-styles tiles use the live images and slugs; cinema hub moved to the live URL /venue-styles/cinemas-and-screening-rooms; Showcase group and cinema hub use real Showcase venue photos; home mosaic = Showcase (cinemas), unusual and unique, country houses and mansions, hotels with function rooms: v1.19 /
home groups card about brands ("Brands you know and trust"), "Why use" 04 = Sustainable events (ECOsmart and Green Tourism); listing filter "Accreditations" renamed Sustainability with Green Tourism (Accreditations table in filter-field-mapping.md): v1.20 /
city guide T6d at /destinations/birmingham (live URL and title kept): photo hero with stats, why the city, conferences, 8 featured venues (live images), popular searches into /hire, key facts + getting there aside, FAQs (FAQPage, TouristDestination, ItemList), nearby destinations: v1.22 /
offers everywhere: homepage lime band shows 3 offer cards (one per venue, rotated hourly, premium first); offer strips on Southampton christening and conference listings and the christening hub; rules in docs/specs/offers-placement.md; homepage "Featured venues" becomes "Recently added venues" (4 newest, one per group, New badge): v1.23 /
"Our sites" = CYE Group (ChristmasVenues, ChooseYourWedding, ChooseYourEvent); The Mémoire Collective is a separate company, shown as "Partner sites" (Meeting Venues, PromVenues, WakeVenues): v1.24 /
launch guides: 12 "Venue finding" articles at /blog/701 to /blog/712 (choosing a venue, questions to ask, room layouts with diagrams, day delegate rates, costs, booking lead times, site visits, enquiries, contracts, accessibility, sustainability, Christmas parties), category page /blog/venue-finding, series list in the article aside, linked from /blog, the homepage guides band and "Planning help" on the Southampton listings: v1.25 /
one footer on every page: Find venues, Planning guides (5 guides + all guides), For venues, Company; 2 columns on phones; menu "News" renamed "Guides and news" (URL /blog unchanged): v1.26 /
birthday milestones: /hire/uk/hampshire/southampton/birthday-party with "Which birthday?" chips (16th to 100th, from the CMS Birthday Party dropdown) replacing the live "Top Searches" link list; 18th page indexed with its own copy, 40th as a filter view (canonical to the city birthday page); Birthday filter group; rules from Search Console in docs/page-rules-cyv-mv.md (Birthday milestones); one age list in the filter registry; home and /event-types birthday tiles link here: v1.27 /
location links: "Christening venues by county" on the hub (counties under region headings, regions are not pages), county listing /hire/uk/hampshire/christening-party (towns row with counts, nearby counties, breadcrumb up), Southampton links up to Hampshire; rules in docs/page-rules-cyv-mv.md (Location links); `.area-index` in base.css: v1.28 /
every birthday age page built (18th, 21st, 30th, 40th, 50th indexed with their own copy; the rest filter views); no two numbers together in headings ("12 venues for 18th birthday parties"); Quick facts block for AI answers (venues, price per person, room hire, guest numbers, venue types, occasion rows) on the Southampton christening, Hampshire christening and every birthday page, built only from results data; rules in docs/specs/ai-answers.md; `.quick-facts` in base.css: v1.29 /
offer links: every offer card (home, christening hub, Southampton and Hampshire listings, offers index, More offers) opens its own offer page; 9 offer detail pages added from the T10b template (/venue-offers/details/5210 to 5218 and 4131); venue data plan in docs/specs/venue-data.md (CMS first, computed, AI suggestions confirmed by the venue, group answers, 3 to 5 questions per occasion): v1.30

TODO (in order): per-template integration specs
into docs/specs/ (fields consumed, conditionals, ES queries per docs/occasion-config
spec, schema blocks)

## Key docs (in /docs)
occasion-config-filter-registry-spec.md — filters/occasions are CONFIG, not code
page-policy-engine-spec.md — indexability rules; band-2 never counts
page-rules-cyv-mv.md — which page type owns which search; CYV ranks venues (incl. corporate), Meeting Venues ranks rooms; international rules
specs/room-page-faqs.md — room page FAQ templates, one per field
specs/filter-field-mapping.md — CMS field behind each filter; filter set per occasion; fields to add
specs/venue-occasion-copy.md — venue × occasion copy order: venue text, then occasion × style template filled with data, then generic
specs/wakevenues-link.md — one link from CYV wake pages to the matching WakeVenues town/county page; sitemap match, conditions
specs/enquiries.md — live-site enquiry review (abuse, lost room/offer/package, silent failures) + enquiry and shortlist placement per page
specs/city-guides.md — city guide content: facts from data (search, NaPTAN, ONS), AI writes prose from a fact sheet, team approves; premium venues first and labelled, link to /hire for the full list
specs/offers-placement.md — where offers show (home, event type hubs, listings), one per venue, hourly rotation with premium weighting, Featured label, tracking
specs/venue-data.md — how venue detail is filled: CMS fields, computed, AI suggestions the venue confirms, group answers, then 3 to 5 questions per occasion
specs/ai-answers.md — Quick facts block on listing pages for AI search answers: rows, data sources, render rules, schema, AI crawlers in robots.txt
specs/churches.md — church list for "Near your church": OpenStreetMap (ODbL), Poi table Type church, quarterly refresh
specs/transport-and-areas.md — NaPTAN POI table, nearest station/metro/airport rules (airports corporate only), area pages under city subdivisions, phase-2 station/airport pages
room-tree-eligibility-43-occasions.md — SUPERSEDED by page-rules-cyv-mv.md (/room-hire results retired)
urgent-seo-fixes + template-architecture — background/audit context
DynamicSitemap.cs — sitemap implementation for the developer

## Deploy
Cloudflare (Workers & Pages) — drag folder into New deployment, or connect this
repo to Pages for auto-deploy. Verify with hard refresh.
