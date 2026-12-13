# Destination pins (16)

Each pin must sit ON its street/intersection at high zoom. "Served by" is what the
map labels on the pin.

Coordinates verified by Claude (Opus, Max effort) on 2026-12-13 from Baltimore
City DOT street centerlines/intersection centers, checked against the MTA bus
stop inventory and the 2026 Charm City Circulator timetable. Full session record:
data/claude-geometry-session-2026-12-13.md.

1. Cross Street Market — 39.276670, -76.614353 — S Charles St at E Cross St. Served by: 94, Cherry, Silver, 67 (Purple stopped serving this stop June 23, 2024; Cherry took it over)
2. Maryland Science Center — 39.280567, -76.612728 — Light St & Key Hwy. Served by: Banner, Purple, Cherry (Cherry SB stop "Light St - Maryland Science Center"; nearest Purple stop is Light & Key Hwy, ~90 m south)
3. American Visionary Art Museum — 39.280763, -76.607154 — Key Hwy & Covington St. Served by: Banner
4. Inner Harbor / Harborplace — 39.286549, -76.613552 — E Pratt St & Light St. Served by: Silver, Purple, Banner, Cherry, 67, CityLink Green
5. Oriole Park at Camden Yards — 39.285255, -76.620677 — W Camden St at the Eutaw St line (Eutaw Street gate). Served by: 94 (its stops are Pratt & Howard SB and Lombard & Howard NB, not at Camden St), CityLink Green (terminus at Charles St & Camden St)
6. Lexington Market — 39.291513, -76.621062 — N Eutaw St & W Lexington St. Served by: 94
7. Mt. Vernon / Washington Monument — 39.297613, -76.615381 — N Charles St at Mount Vernon Pl (not Monument St; Monument St begins east of St. Paul St). Served by: Purple, Silver, CityLink Green
8. Penn Station — 39.307844, -76.616351 — N Charles St at the station frontage. Served by: Purple, Silver, CityLink Green (94 is NOT nearby; nearest 94 stop is Howard & North Ave, ~1.6 km away)
9. Charles Village — 39.325776, -76.617434 — N Charles St & E 31st St. Served by: Purple, Silver
10. Hampden (The Avenue) — 39.331109, -76.632657 — W 36th St at Roland Ave. Served by: 94
11. Fort McHenry — 39.265441, -76.583565 — End of E Fort Ave at Wallace St / Constellation Plaza. Served by: Banner, 94
12. McHenry Row — 39.271090, -76.599698 — E Fort Ave & Key Hwy (pin at the Fort Ave entrance; Whetstone Way runs south from Fort Ave between Key Hwy and Lawrence St). Served by: Banner, Cherry, 94
13. MedStar Harbor Hospital — 39.251328, -76.614977 — S Hanover St at the hospital's mid-block NB stop (SB buses use Potee St / Hanover & Cherry Hill Rd). Served by: Cherry, Silver, 67
14. Johns Hopkins Hospital — 39.295232, -76.594079 — Broadway & Orleans St (SW corner at Orleans St & N Wolfe St). Served by: none of the original six routes. Silver's "Hopkins" is the Johns Hopkins University Homewood campus, ~2.9 km north. CityLink Orange (added Dec 13, 2026) serves the hospital area via Broadway (Fayette St & Broadway). Nearest buses: 65 and 21 on Orleans St / Broadway; Blue line at Johns Hopkins Hospital station.
17. Towson Town Center — Dulaney Valley Rd & Fairmount Ave, Towson (mall bus bay; street-snap at build time, coordinate to be verified). Served by: CityLink Green (terminus). Added Dec 13, 2026.
15. Morgan State University — 39.341158, -76.587575 — Hillen Rd (west roadway) at the Silver terminal stop, ~80 m north of Havenwood Rd (the terminus is Hillen Rd at Havenwood Rd, NOT Cold Spring Ln & Hillen Rd). Served by: Silver (terminus)
16. Sinai Hospital — 39.353545, -76.664359 — W Belvedere Ave at the 94 terminal stop on the Sinai side, ~70 m east of the Lanier Ave junction. Served by: 94 (terminus)

Resolved problem pins (flagged in the last live-map pass):
- Cross Street Market: was fine as specified.
- MedStar Harbor Hospital: was off by about 50 m; corrected to the Hanover St
  centerline coordinate above.
