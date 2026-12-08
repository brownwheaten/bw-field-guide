# B+W Field Guide

Private field app for Brown + Wheaten's ground game: today's plan, where-am-I, quick capture (notes, photos, voice notes, conversations, drop-offs) and follow-ups.

- Static site (GitHub Pages). Works offline once loaded; captures wait on the device until they can be sent.
- Reference data (`data.enc`) is encrypted with AES-GCM; it unlocks only with the owner's passphrase.
- Captures and day plans go to B+W's own backend (Google Apps Script → BigQuery and Drive). No data is stored in this repository.

## Places tab (phase 1, branch `places-v1`)

A place card for any district, corridor, ZIP, tract or neighborhood, or the tracts around where you stand: who lives here, who works here,
what's opening and closing, property and money, food access and a small health section. Every survey figure shows its margin and a verdict
(solid, rough, inside the margin) using the packet builder's rules.

- `places-core.js`: the margin rules (a copy of the packet builder's survey rules). `test/places_gate.mjs` rebuilds the built packets' survey
  figures from the snapshot files and fails on any unexplained mismatch.
- `places.js`, `places.css`: the tab, loaded only when it opens.
- Data: snapshot files are built outside this repository and kept in the owner's Google Drive; the backend action `placesFile` serves them to a
  signed-in device, which keeps them encrypted for offline use. No figures are stored in this repository.

## Places phase 2a (branch `places-v2`, app 1.7.0)

- `places-records.js`: Philadelphia address records (licenses, permits, parcels, deeds, SBA loans, storefront grants) counted for any
  corridor (its address rule, as the packets count), district (inside the City boundary), tract or neighborhood, or the true circle around
  Here. Counts by year, no yearly average unless the run is steady, no direction words, and the packets' gates shown as tags.
- `test/places_gate.mjs` now also rebuilds the packets' records figures and the district tables' counts from the point snapshots.
- Districts with a published corridor carry a corridor line and its tract list; area districts stay on the boundary rule, marked desk only.
- The point snapshots, like the rest, are built outside this repository and kept in the owner's Google Drive.

## Places phase 2b (branch `places-v3`, app 1.8.0; stacked on phase 2a)

- `places-work.js`: jobs and commuting from LEHD LODES (jobs here by sector, earnings and age; where workers live and where residents work, by
  distance band and county; a daytime estimate labeled as a B+W estimate with its method), transit boardings by stop (SEPTA stops counted by
  distinct stop code at 60 m of a corridor line with the 40 m and 80 m second paths, inside a district, in tracts or in a true circle; stations
  listed beside the stops and never added to them; MBTA and PATH the same way), SNAP store openings and closings by year (years listed, no
  direction words), the below-poverty-not-receiving-SNAP survey share, and Pennsylvania WIC stores and community-eligibility schools.
- `test/places_gate.mjs` also checks the new files against the phase 1 tract file and the packets' jobs and transit figures and the district
  tables; phase 1 and 2a checks are unchanged.
- The new snapshot files, like the rest, are built outside this repository and kept in the owner's Google Drive.

## Places phase 2, final pass (branch `places-v4`, app 1.9.0; stacked on phases 2a and 2b)

- Review fixes for phase 2a: snapshot files are versioned (the meta lists each file's sha256 and a revision; a saved copy that differs from the
  one in Drive is fetched again, and an older app's meta or area file is never trusted while there is signal); permit sentences obey CL-19;
  address rules use the packet builder's own matcher (CL-36, CL-38); deeds count once per deed with medians on single-property deeds; meeting
  mode never shows a run that ends below its start and labels the part year; SBA counts made by map position are floors ("at least N").
- County card (QCEW employment and pay by sector, LAUS unemployment, CRA small-business lending, business ownership, Map the Meal Gap, the Food
  Environment Atlas, farms), ZIP extras (CDC PLACES by ZIP, the decade change where the ZIP area did not change, ZIP outlines, jobs by ZIP in
  Pennsylvania), address search (Philadelphia from the saved parcels; elsewhere the backend action `placesGeocode`), a side-by-side view of two
  pinned places (internal), and meeting mode with two settings (district meeting, food-access meeting).
- `backend/Code.gs`: the read-only `placesGeocode` action (the City property file in the warehouse for Philadelphia; the Census Bureau's public
  geocoder, no key, elsewhere).
- `test/places_gate.mjs`: a "final pass" block checks the fixes against references kept outside the repo.
- Combined review fixes (app 1.9.1): the app checks the snapshot file list against the files it downloads and shows a banner and withholds
  records when Drive serves an older list; a saved copy is kept when a fetch fails; meeting mode shows no falling run, median deed price or
  signed change and keeps one-line warnings; county sectors missing from the latest BLS file show the year before, labeled, never "withheld".
- Owner names: only non-individual owners (firms, institutions, government) are named; individuals read "Private owner (individual)", with
  the parcel count kept. Names are stripped when the snapshot is built, so they never reach a device. Each listed owner and each Philadelphia
  address links to the City's property site by OPA account number (no name in the link).

## Charlotte trip (app 1.10.0, Dec 2026)

- Today tab: extra area tiles for the Charlotte metro (Mecklenburg and the surrounding NC counties, York and Lancaster SC) and the 135 NC and
  6 SC districts as corridors. They are not in this repository: they sit in the owner's Drive folder beside the Places snapshot files
  (`places_fgt_index.json.gz`, `places_fgt_<x>_<y>.json.gz`), are fetched through the backend action `placesFile` by a signed-in device and are
  kept on the device encrypted with the device key. The index is read when the app starts; `tiles/*.enc` are unchanged.
- Places tab: NC (37) and SC (45) tract and outline files and county entries. "Here" fetches a state that is not saved when the point falls
  inside the state box the meta lists. Job flows, food history (openings, closings, SNAP gap), local food points, the decade change, WIC and
  school meals, transit and the Philadelphia records are not held for NC and SC: those rows say "not held" (a file the meta does not list is
  never requested). Data status has Save NC and Save SC.
- 1.10.1: storefronts for any metro on demand. `CALL national_insights.fg_osm_add_metro(name, west, south, east, north)` appends that box's
  OpenStreetMap places (same categories as the corridor build) to `fg_osm_pois`; the backend needs no change. Charlotte metro loaded Dec 8
  (8,629 places). Empty storefront tiles saved on a device are asked again after a day, so a newly loaded metro shows up.
- 1.11.0: SBA 7(a) borrower pins outside the mailing list (blue diamonds, "SBA borrower" pill, no mail status). They travel in the same
  Drive area tiles as the Charlotte layer (`sba` items: business name, address, loan years, NAICS description; business type
  INDIVIDUAL dropped). Charlotte metro (11 counties) loaded Dec 8: 2,230 businesses, 2,467 loans. Any metro whose borrower addresses
  have been through the Census geocoder (12 footprint states + SC) can be added the same way.
- 1.12.0: nearest districts everywhere. When you are not inside a district the app holds, Today lists the districts within 5 miles
  (straight-line distance to the line or boundary) from `places_fgd_districts.json.gz`: the 913 current district shapes in the warehouse
  (`internal_district_geom_current_2026_11`, 13 states), simplified to 30 m, fetched through `placesFile` and kept encrypted on the device.
- 1.13.0: CATS scheduled trips on Places cards in the Charlotte area, labeled "scheduled trips, not riders" (weekday stop visits on
  Nov 25, 2026 from the CATS GTFS schedule; CATS publishes no boardings by stop). The transit file carries a `gtfs` section any
  agency can be added to; SEPTA, MBTA and PATH entries are unchanged. NC and SC now also have food files (SNAP store openings and
  closings 2005 to Nov 13, 2026, and the SNAP gap).
- 1.14.0: Mecklenburg County records on Places cards (Charlotte): property records by use with assessed value, last recorded sale
  by year, and building permits by year from the County's new (Accela, 2024 on) and old (2021 to Oct 2026) systems, shown as separate
  rows and never added. Counted by 2020 tract from `places_recs_NC.json.gz` (saved with NC). No owner names are held.
