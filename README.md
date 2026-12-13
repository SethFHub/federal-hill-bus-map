# Federal Hill Bus Map

Data and geometry for a custom interactive bus map for Federal Hill, Baltimore, MD:
the routes that run on the Charles St / Light St corridor (plus the Fort Ave / Key Hwy
Circulator routes), drawn street-accurately with direction-of-travel arrows and
popular destinations.

The live map is a hosted page maintained separately; this repo is the shared
workspace for the route geometry and data behind it. Claude (high-thinking mode)
and Nova co-develop here: Claude works the geometry/data problems, Nova integrates
the results into the live map and verifies.

## Routes covered

MTA Maryland:
- LocalLink 94 — Fort McHenry ↔ Sinai Hospital, via Fort Ave, Charles St (NB),
  downtown, Station North, Hampden, Mt. Washington
- CityLink Silver — Curtis Bay ↔ Morgan State University, via Hanover St, Light St (SB) /
  Charles St (NB), downtown, The Alameda / Loch Raven
- LocalLink 67 — Downtown ↔ Marley Neck (Energy Pkwy), via Light St, Wells St,
  Hanover St, Cherry Hill Rd, Patapsco Ave, Hawkins Point, Fort Smallwood Rd
- (ExpressLink 164 was discontinued by MTA in fall 2021 and is NOT mapped;
  LocalLink 67 covers that corridor.)

Charm City Circulator (free):
- Purple — Montgomery St ↔ 33rd St / Greenmount Ave, via Charles St (NB) and
  St. Paul / Light (SB). Since June 23, 2024 it no longer runs south of
  Montgomery St; the Cherry Route took over its Federal Hill stops.
- Banner — Inner Harbor ↔ Fort McHenry, via Light St, Key Highway, Fort Ave
- Cherry — Inner Harbor ↔ Cherry Hill, via Charles St, Light St, Fort Ave,
  Cromwell St, Cherry Hill Rd; serves MedStar Harbor Hospital, McHenry Row

## Key orientation

Charles St and Light St are a one-way pair: northbound buses run up Charles St,
southbound buses run down Light St (St. Paul St does the southbound job downtown).

## Files

- `data/routes.md` — per-route spec: termini, streets by segment, direction pattern
- `data/destinations.md` — the 16 destination pins and the street/intersection each belongs on
- `tasks/claude-geometry-brief.md` — the current work brief for Claude
- `geometry/` — street-accurate GeoJSON per route (the deliverable)

## Rules for geometry

- Lines must follow the actual streets the buses run on, terminus to terminus,
  no straight-line corner cutting.
- Every destination pin must sit on its actual street/intersection, not between streets.
- Coordinate order encodes direction of travel; NB/SB segments must be on the
  correct street of the one-way pair.
- Prefer official sources: MTA Maryland GTFS shapes and Charm City Circulator
  route maps over hand-drawn approximations.
