# Claude geometry session, 2026-12-13

Chat: https://claude.ai/chat/a9c1514c-c2c8-4b95-aa68-123d57ca3bfa ("Baltimore bus map co-development")
Account: tormentedthinker@gmail.com, Claude Pro. Model: Opus, effort Max.
Brief: tasks/claude-geometry-brief.md (six current routes; ExpressLink 164 and the
old Purple routing were already corrected before this session).

## Task 1, destination pins: DONE

Verified coordinates and served-by corrections are folded into
data/destinations.md. Headlines:

- Cross Street Market pin was fine. MedStar Harbor Hospital was off by ~50 m and
  is corrected (on the S Hanover St centerline).
- Johns Hopkins Hospital is NOT served by any of the six routes. Silver's
  "Hopkins" is the JHU Homewood campus, ~2.9 km north of the hospital.
- Add 67 to Cross Street Market, Inner Harbor, MedStar Harbor Hospital.
- Add Cherry to Maryland Science Center. Add Silver to Penn Station and Charles
  Village (and drop "94 nearby" from Penn Station). Add 94 to McHenry Row.
- Morgan State terminus is Hillen Rd at Havenwood Rd, not Cold Spring Ln.
- Mt. Vernon cross street is Mount Vernon Pl, not Monument St.

## Task 2, route path audit: PARTIAL, use with care

Claude produced street-by-street paths and a 168-checkpoint CSV in the chat, but
could NOT reach the official MTA / Circulator GTFS feeds in this session, so it
worked from Baltimore City DOT street centerlines, the MTA stop inventory, and
the 2026 Circulator timetable. It produced no GeoJSON. Segments Claude itself
marked UNCERTAIN:

- Silver northbound through Federal Hill (an August 2024 MTA notice put Silver
  on Light St through Federal Hill permanently, yet Silver still appears at the
  Charles & Cross stop in the Winter 2026 stop inventory; Claude drew it on
  Charles St).
- Cherry's Port Covington and Cherry Hill stretches.

Claude's "fix first" list from its closing summary:

- Hanover Street Bridge: Hanover St bends at Cromwell St; a straight line from
  Wells St to the south end of the bridge misses the bend.
- Banner gets to Fort Ave on Lawrence St, not via Key Hwy all the way.
- Purple: nothing south of Montgomery St; the north end is a loop (33rd St,
  Greenmount Ave, 33rd St again). (Already reflected in the live map.)

## Nova's verification notes (do not skip)

- The 67, Banner, and Cherry street lists in Claude's route-paths file repeat
  the 94's downtown-to-Sinai tail verbatim after their Federal Hill portions.
  That is a copy error in Claude's output: the 67 terminates downtown, Banner is
  Inner Harbor to Fort McHenry, and Cherry is Inner Harbor to Cherry Hill. None
  of them go to Sinai Hospital. Do NOT redraw any route line from those tails.
- Claude's 94 path (Fort Ave, Key Hwy, Hanover St, Cross St, then Charles St)
  conflicts with the MTA pattern recorded in data/routes.md (Fort Ave, Charles
  St NB / Light-St. Paul SB). Unresolved; needs a GTFS shape check before the
  94's line is redrawn.
- Claude offered a follow-up: if the GTFS hosts (mdotmta-gtfs.s3.amazonaws.com,
  transportation.baltimorecity.gov) are allowed in its Settings > Capabilities,
  it can settle the UNCERTAIN segments from the official route shapes and
  produce the GeoJSON files the brief asked for.
- Live map status: destination pins and served-by labels updated from Task 1 on
  2026-12-13. Route lines were NOT redrawn from this audit.
