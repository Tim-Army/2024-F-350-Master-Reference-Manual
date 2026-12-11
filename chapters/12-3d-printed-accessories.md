# 12. 3D-Printed Accessories

## Design library

- Preferred materials for interior vehicle parts: PETG, ASA, or ABS rather than PLA because of heat exposure.
- Candidate projects: center-console organizer/divider, under-seat modular bins, fuse kit, trailer-adapter holder, recovery-gear organizer, compressor organizer, hitch-pin rack, and bed tool clips.
- Document each design with project ID, material, printer settings, hardware, STL/CAD filename, revision notes, fitment, and installation photos.

## Threaded 3-inch vent grills

**14 approved designs, all approved 11 December 2026.** Each is a round grill with a threaded sleeve that pushes through a 3 in hole and is held by a retaining ring screwed on from behind. One ring fits every grill, so designs can be swapped. The STL files are in `imports/3in-threaded-vent-approved-all.zip` (local only, gitignored); the previews below are in `references/3in-vent/`.

| # | Preview | Design | Description | Open area (airflow) | Grill file |
| --- | --- | --- | --- | --- | --- |
| 01 | <img src="../references/3in-vent/01-laptop.png" alt="Laptop grill" width="96"> | **Laptop** | Open laptop; prompt and trackpad cut through, keys engraved | ~28% | `01-Laptop-grill-APPROVED.stl` |
| 02 | <img src="../references/3in-vent/02-lightning-bolt.png" alt="Lightning bolt grill" width="96"> | **Lightning bolt** | Zig-zag bolt over horizontal bars | ~46% | `02-Lightning-bolt-grill-APPROVED.stl` |
| 03 | <img src="../references/3in-vent/03-wizard-hat.png" alt="Wizard hat grill" width="96"> | **Wizard hat** | Bent-tip hat; stars and moon cut through, band engraved | ~42% | `03-Wizard-hat-grill-APPROVED.stl` |
| 04 | <img src="../references/3in-vent/04-orthodox-bible.png" alt="Orthodox Bible grill" width="96"> | **Orthodox Bible** | Book seen from the front; three-bar Orthodox cross and ORTHODOX / BIBLE cut through (stencil bridges) | ~31% | `04-Orthodox-Bible-grill-APPROVED.stl` |
| 05 | <img src="../references/3in-vent/05-hot-air-balloon.png" alt="Hot-air balloon grill" width="96"> | **Hot-air balloon** | Balloon with panel seams, basket on ropes, three clouds | ~45% | `05-Hot-air-balloon-grill-APPROVED.stl` |
| 06 | <img src="../references/3in-vent/06-wi-fi.png" alt="Wi-Fi grill" width="96"> | **Wi-Fi** | Three signal arcs and a dot | ~49% | `06-Wi-Fi-grill-APPROVED.stl` |
| 07 | <img src="../references/3in-vent/07-anchor.png" alt="Anchor grill" width="96"> | **Anchor** | Ship's anchor with ring, crossbar and curved flukes | ~49% | `07-Anchor-grill-APPROVED.stl` |
| 08 | <img src="../references/3in-vent/08-cross.png" alt="Cross grill" width="96"> | **Cross** | Flared cross, halo and 40 sunburst rays (1.2 mm) | ~48% | `08-Cross-grill-APPROVED.stl` |
| 09 | <img src="../references/3in-vent/09-touring-motorcycle.png" alt="Touring motorcycle grill" width="96"> | **Touring motorcycle** | Touring bike: fairing, windscreen, two-up seat, backrest, trunk, saddlebag, open-spoke wheels | ~39% | `09-Touring-motorcycle-grill-APPROVED.stl` |
| 10 | <img src="../references/3in-vent/10-ground-symbol.png" alt="Ground symbol grill" width="96"> | **Ground symbol** | Electrical earth-ground symbol | ~50% | `10-Ground-symbol-grill-APPROVED.stl` |
| 11 | <img src="../references/3in-vent/11-nine-planets.png" alt="Nine planets grill" width="96"> | **Nine planets** | Orbits with planets, enlarged twice (largest 9.6 mm, Pluto 4.6 mm) | ~51% | `11-Nine-planets-grill-APPROVED.stl` |
| 12 | <img src="../references/3in-vent/12-pine-tree.png" alt="Pine tree grill" width="96"> | **Pine tree** | Four-tier pine with trunk | ~38% | `12-Pine-tree-grill-APPROVED.stl` |
| 13 | <img src="../references/3in-vent/13-happy-cloud.png" alt="Happy cloud grill" width="96"> | **Happy cloud** | Smiling cloud with the sun and rays behind | ~36% | `13-Happy-cloud-grill-APPROVED.stl` |
| 16 | <img src="../references/3in-vent/16-happy-face.png" alt="Happy face grill" width="96"> | **Happy face** | Round smiley; oval eyes and smile cut through, cheeks engraved | ~31% | `16-Happy-face-grill-APPROVED.stl` |
| - | <img src="../references/3in-vent/3in-threaded-vent-ring.png" alt="Retaining ring" width="96"> | **Retaining ring** | Fits every grill; two grip tabs | - | `3in-threaded-vent-ring.stl` |

Design numbers 14 and 15 were not approved, so they are absent.

### Fit dimensions

| Item | Size |
| --- | --- |
| Hole | 3 in (76.2 mm) round, e.g. a 3 in hole saw |
| Thread | 75.6 mm (2.976 in) OD, 2.5 mm pitch, right-hand - slips into the 3 in hole |
| Flange | 4.0 in (101.6 mm) OD, 1.6 mm thick: 1/2 in overlap past the hole on every side |
| Sleeve | 30 mm behind the flange: walls up to **3/4 in (19 mm)**, e.g. 1/2 in drywall or RV paneling |
| Ring | 6 mm thick, ~89 mm OD, 95 mm across the two grip tabs |
| Thread clearance | 0.5 mm per side (can be changed for a tighter or looser ring) |

**You need access to the back of the wall:** the ring goes on from behind.

### Printing

| Setting | Value |
| --- | --- |
| Material | PLA indoors; **PETG** in the truck, a garage or anywhere hot (PLA softens); **ASA** facing outdoors or in sun |
| Orientation | Grill: flange and design face **down**, sleeve up. Ring: flat, either side down |
| Supports | Off - neither part needs them |
| Layer height | 0.2 mm (0.4 mm nozzle) - keeps the threads clean |
| Walls | At least 2 (3 for the ring) |
| Infill | 20-30% |
| Brim | Optional; helps the thin flange stay flat |
| Other | Turn on "detect thin walls" if the slicer has it |
| Filament | ~25-30 g per grill, ~13 g per ring |

**Test the fit first.** Print the ring and only the bottom ~12 mm of one grill, then thread the ring on by hand. Smooth: print the full grills. Too tight: lower the flow slightly or use the slicer's XY hole compensation. Too loose: have the ring regenerated with less clearance.

### Installing

1. Cut a 3 in hole with a hole saw and clean up the edge.
2. From the room side, push the sleeve through until the flange sits flat. Turn the design upright.
3. From behind, start the ring on the sleeve (either side facing the wall) and turn it clockwise, as seen from behind, until snug.
4. **Hand-tight only**, using the grip tabs - no tools on plastic threads.
5. Check the design is still straight; if it turned, loosen the ring, straighten the grill and retighten.

Optional: a small bead of clear caulk under the flange stops air leaks. **To swap designs**, unscrew the ring, pull the grill out the front and fit another. Clean with mild soap and water only; no solvents, and keep PLA out of a hot dishwasher.

### Credits and license

These are remixes of two Thingiverse designs:

- "3 inch ventilation grill" by tomandrew10, [thing:6624290](https://www.thingiverse.com/thing:6624290) - Creative Commons Attribution-ShareAlike.
- "Threaded Air Vent" by OTandAT, [thing:5222375](https://www.thingiverse.com/thing:5222375) - the threaded sleeve and retaining ring idea; Creative Commons Attribution.

Because the original grill is ShareAlike, the remixed files are also **CC BY-SA**. If you share them, credit both designers and keep the same license.

## Design record template

| Field | Record |
| --- | --- |
| Project ID / name | |
| Material / color | |
| File and revision | |
| Hardware / installation | |
| Fitment / lessons learned | |
