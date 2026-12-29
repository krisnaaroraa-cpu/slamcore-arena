# SLAMCORE ARENA

**A 3D seat picker for a basketball arena that does not exist.** Scroll and the camera walks the bowl; pick a section, row and seat, look at the sightline from where you would actually sit, and hold the seat for eight minutes.

Live: https://krisnaaroraa-cpu.github.io/slamcore-arena/

**SLAMCORE ARENA, the Northgate Volt and the Harbor Kings are invented.** This is a design and front-end concept, not a client project. No tickets are sold, no seat is real, and the prices, the schedule and the countdown are part of the demo.

## What it does

- **The bowl.** One WebGL canvas, built in code: the court and its markings, the stands around it, the rim, and the lighting that picks them out (spot, point and area lights, with shadows). Scrolling moves the camera through the room rather than jumping between sections.
- **Seat map.** Section, row and seat, with the camera marking the exact seat you picked, so the view on screen is the view from that seat.
- **The hold.** "Hold this seat" starts an eight-minute countdown on the selected seat. It lives in memory for the length of the visit; reload the page and the seat goes back to the pool.
- **The pass.** The last stage draws a barcode pass on a canvas, the way a phone ticket would look at the gate.

## What is in the repo

| file | what it is |
|---|---|
| `index.html` | the page: seven scroll stages, hero to pass |
| `styles.css` | the layout, the grade, the grain |
| `bundle.js` | three.js r169 bundled in, plus the arena, the camera path and the seat logic |
| `fonts/` | Anton, Inter and a mono face, self-hosted as woff2 (259 KB) |

No build step: what is committed is what is served. Nothing is fetched at runtime - no CDN, no API, no `fetch` call - so the whole thing runs from the folder, offline.

## Notes

- three.js is bundled rather than pulled from a CDN, so the page does not depend on a third party staying up.
- The hold is deliberately not persisted. A concept that remembered your seat across reloads would be pretending to be a booking system.
- Built as a front-end and 3D exercise, not as a product spec: the parts that a real ticketing system would need behind them - inventory, holds that survive a refresh, payment, gate scanning - are not here and are not claimed.
