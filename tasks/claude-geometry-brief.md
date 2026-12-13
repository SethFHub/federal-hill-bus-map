# Brief for Claude: street-accurate geometry pass

Context: This repo holds the data behind a live interactive bus map for Federal Hill,
Baltimore (see README.md, data/routes.md, data/destinations.md). The live map's lines
were recently rebuilt from street-routed geometry and are much better, but two things
still need a careful pass. This is the deep-geometry work; take your time and be exact.

## Task 1: Verify and correct the 16 destination pins
For each pin in data/destinations.md, determine the correct latitude/longitude so the
pin sits on its actual street or intersection when the map is zoomed all the way in.
Output a table: name, lat, lng, the street/intersection it is pinned to, and a one-line
justification. Flag any pin whose "served by" routes look wrong.

Priority checks: Cross Street Market (must be on S Charles St at Cross St) and
MedStar Harbor Hospital (3001 S Hanover St) were flagged as possibly still misplaced.

## Task 2: Audit each route's street path
For each of the 7 routes, list the exact street-by-street path, terminus to terminus,
in direction of travel, separating northbound and southbound where they differ
(Charles St NB vs Light St / St. Paul St SB). Call out any segment where a simplified
line would likely cut a corner or leave the street (river crossings, the Fort Ave /
Key Highway turns, the Hanover St bridge, loop turnarounds at Fort McHenry and
33rd St). Prefer MTA Maryland GTFS shapes and official Circulator maps as sources
and cite which source each path came from.

## Deliverable format
- Pin table as Markdown (also fine as CSV in geometry/destinations.csv)
- Route paths as Markdown lists in this file's PR/issue thread, or as
  geometry/route-paths.md
- GeoJSON per route in geometry/ if you can produce it: one Feature per route,
  LineString coordinates in direction-of-travel order, properties:
  {route, name, direction_pattern, color}

## Ground rules
- Do not invent stops or streets; if a segment is uncertain, mark it UNCERTAIN
  rather than guessing.
- Coordinates in WGS84, 5+ decimal places.
- The map's home base (Cross St & Charles/Light) is a reference point only;
  no personal data belongs in this repo.
