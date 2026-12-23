# Leave By

A quick itinerary timer. List the steps of a trip (errands, a workout, transit transfers, a travel day) and see the ETA for every stop, the total time, and when you need to leave to arrive on time.

**Live:** https://bigreader.github.io/itinerary/

## Using it

- **Add steps** by typing a name then a time: `bank 15`, `walk 1h20`, `train 25 @3:10`. Commas add several at once.
- **Leave at / Arrive by** switches between working forward from a departure (defaults to now) and backward from an arrival time.
- **Fixed times:** tap a step's time to fix it (like a train departure), then drag the time to move it. The timeline shows waits when you're early and flags steps you'd be late for.
- **Gestures:** drag a step sideways to change its length (past zero deletes, with undo), hold a step to reorder it, drag the header time to shift it by 5 minutes.
- **Keyboard:** ←/→ change length, Alt+↑/↓ move, P fixes the time, Enter edits, Delete removes.
- **Recent:** plans save automatically in your browser and stay in Recent until you remove them. **New** starts a fresh plan; **Copy** puts the itinerary on your clipboard as text.

Plans live in this browser's local storage only: they don't sync between devices, and clearing site data removes them.

## Development

One self-contained `index.html` with no build step or dependencies (Overpass loads from Google Fonts). Gesture sensitivity is in the `TUNE` object at the top of the script.

Served by GitHub Pages from the root of `main`.
