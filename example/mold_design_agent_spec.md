# Agent spec: designing molds for the PRÖS thermoform press

You are designing a mold pair for the PRÖS press: a bottom (cavity) part and a top (plug) part that form a heated
printed blank. Units are mm, angles degrees, forces N.

Every interface number is in this file. Do not invent interface numbers; if one you need is missing, stop and ask the
press owner.

Labels used throughout:
- **[GATE]**: a hard pass/fail rule;
- **[TARGET]**: the design aim;
- **[DEFAULT]**: a process default you may change;
- **[UNKNOWN]**: not established by the press owner; do not assume a value.

## 0. Intake: do this first

Work through these in order and write the answers at the top of your report.

1. **Blank.** This spec covers ONE blank family: the press's printed band-and-mesh blank (section 6.6). The blank is
   printed in PLA, 4.0 thick: a solid band round the outline with an open mesh inside.
   - **Plain sheet (e.g. 0.75 PETG, any solid sheet): UNSUPPORTED.** No sheet clamp, sheet plane, forming gap or
     heating data exists for it. Do not design for it from this spec.
2. **Route.** Choose A (a native pair) or B (the holder kit, for an adopted bottom part or minimal plastic).
   See section 4.
3. **Input geometry.**
   - Route A: the plan outline and the depth function of the cavity.
   - Route B with an adopted part: you need
     - a 3D model or a measured profile of its underside AND of its forming surface;
     - its forming plane (the z where the blank lies);
     - whether it is a cavity (female) or a plug (male);
     - which top part forms against it.
   - Overall dimensions alone (e.g. "Ø90 × 40 tall") are not enough for route B. Ask for the profile.
4. **Licence** of any adopted geometry (section 12).
5. **Reference data available to you?** Two gates need the press reference geometry, which this file does not
   contain (section 10). Decide now which checks you can run. The rest are reported as NOT RUN.
6. **Safety limits** (section 3). Read them before you hand anything over.

## 1. Frames, terms and the bed frame

| Frame | Origin | +x | +y | +z |
|---|---|---|---|---|
| **Mold frame** (bottom parts) | On the carrier's tray floor, on the press axis (carrier at the press position) | Toward the REAR of the press, away from the user | To the user's LEFT, seen from the front | Up |
| **Plate frame** (top parts) | On the press axis, at the plug-attach face of the top-mold plate | Same as the mold frame | Same | Up; the plug hangs toward −z |
| **Bed frame** (printing) | Front-left corner of the 256 × 256 bed | To the right | Toward the BACK of the printer (y 0 front, y 256 back; centre line y 128) | Up from the bed |

- At full press (collar at notch 0), plate-frame z = 0 sits at mold-frame z 73.0.
- The press's FRONT is mold −x. The bottom part's −x face carries the latch notch, which also keys orientation.

**Terms:**

| Term | Meaning |
|---|---|
| e2 pins | The top-mold plate's 2 tapered pins that align the TOP part to the BOTTOM part (sections 5.4, 7) |
| e2 sockets / towers | Where the e2 pins enter: bored in a route-A block, or at the top of the holder's 2 towers (route B) |
| ALIGN pins | The plunger crosshead's 4 pins into the carrier's corner holes (plunger to carrier); not on your parts |
| key pins | The holder's and risers' Ø6 / Ø8 pins: stacking and orientation of route-B pieces |
| dowels | 2 Ø10 pins between the plunger carriage and the top-mold plate |
| parked | The thumb bolts unscrewed 8.0 into their park position (held in the carriage), for a top-mold swap |
| SF | Safety factor = allowable stress / computed stress |
| p5 / median | 5th / 50th percentile (linear interpolation) of a Monte Carlo sample |
| scarf seam | A slicer seam that ramps the wall start/end instead of a butt joint |

## 2. The machine in 5 lines

1. A carrier slides on two rails from the load position (front) to the press position under a gantry. It holds the
   bottom part in a square pocket, 142.0 × 142.0, with its floor at mold z 0.
2. A cam latch on the carrier's front wall swings its lobe into the bottom part's front notch. The lobe pushes the
   part to the pocket's rear wall and holds it down.
3. A square plunger rod comes straight down (−z), with the top-mold plate bolted under its carriage. Return bands lift
   it back.
   - Stroke: the plate face travels 76.0 from rest (mold z 149.0) to its stop (mold z 73.0) at notch 0.
4. A stop collar on the rod sets the stop (table below).
5. The press's form-depth limit is 65.0. The hand forming push is rated at 500 N; that is a design estimate,
   [UNKNOWN] as a measured maximum.

**Stop collar.** The collar clamps anywhere on the rod. Marks every 5.0, from −4 to +4 around notch 0, are reference
lines; fractional settings are allowed. Moving the collar toward the handle = more stroke = a lower stop. The handle
limits it to +14.0 (+2.8 marks).

| Mark | −4 | −3 | −2 | −1 | 0 | +1 | +2 | +2.8 (max) |
|---|---|---|---|---|---|---|---|---|
| Stroke | 56.0 | 61.0 | 66.0 | 71.0 | 76.0 | 81.0 | 86.0 | 90.0 |
| Plate face stops at mold z | 93.0 | 88.0 | 83.0 | 78.0 | 73.0 | 68.0 | 63.0 | 59.0 |

- Collar setting tolerance: [UNKNOWN] (set by eye to the mark).
- A required stop outside 59.0 … 93.0 is not reachable: change the design.
- A native pair always uses notch 0.

## 3. Safety and operating limits

What the press owner has established, and what is not known:

| Topic | Known | [UNKNOWN]: do not assume |
|---|---|---|
| Heating | The blank is heated before loading ("lay the heated blank in the bottom mold"). The press has no heater | Heating method, blank temperature, heating time, forming window |
| Tool temperature | Tools are printed PETG; the blank is printed PLA | A qualified maximum tool temperature. Generic PETG softens near 70–80 °C and PLA near 55–65 °C; these are generic data-sheet ranges, NOT measured on this press |
| Load | Hand push, design estimate 500 N; parts are sized to it (e.g. holder kit SF 30 in buckling) | A measured peak force; off-centre or repeated-use limits; fatigue |
| First run | Dry run first, with no heat: check movement only (slide, latch, stroke, return) | — |

**Hands and pinch points:**
- between the plate/plug and the bottom part on the stroke;
- between the carrier and the gantry while sliding;
- in the latch lever's swing.

Keep hands out of the pocket and from under the plate whenever the handle is moved. Load and unload only with the
carrier at the FRONT stop and the plunger at rest.

**Hot removal:** handle the formed blank with gloves or a tool. Cooling time in the mold is [UNKNOWN].

**STOP and do not force when:**
- the latch will not close (the part is not down, or turned round);
- the e2 pins hit the socket mouths or the tower caps instead of entering;
- anything binds or needs more than a steady hand push;
- a part cracks, softens, shifts in the pocket or holder, or leaves marks it did not leave dry;
- the collar lands somewhere other than where you set it.

Your deliverable is **NOT ready to form** until every [GATE] in section 10 is PASS and the owner has done a DRY
TEST-FIT.

## 4. Pick a route

| | **Route A: native pair** | **Route B: holder kit** |
|---|---|---|
| Use when | You design the shape; the full forming area is needed | You adopt an existing bottom part, or want minimal plastic (no 70-tall block) |
| Bottom side | One block, 141.1 × 141.1 × 70.0, in the carrier pocket | The holder (printed once) + kit risers (printed once) + your insert, or a seat carrying the adopted part |
| Top side | Your plug fused to the top-mold plate (section 5.3) | The same |
| Bottom-to-top alignment | e2 sockets bored in your block | The holder's e2 towers; your insert or seat is LOCATED on them by sleeves (section 7) |

The examples in this file are our own: the tray, the test bowl and the Christmas tree.

## 5. Envelope tables

### 5.1 Route A: bottom block

| Item | Value (mold frame) |
|---|---|
| Carrier pocket | 142.0 × 142.0, walls at x ±71.0, y ±71.0, floor z 0 |
| Block plan | 141.1 × 141.1: x −70.1 … +71.0, y −70.55 … +70.55 |
| Block fit | y: 0.45 per side. x: 0 at the rear, 0.9 at the front (the latch pushes the block rearward; the REAR face is the x datum) |
| Block top face | z 70.0 |
| Bottom perimeter edge | Lead-in chamfer: 0.5 inset at z 0, rising to the full block at z 1.0 (~27° off vertical). The holder uses the same |
| Blank pocket floor (the forming plane) | z 68.8 (the top face less the 1.2 pocket) |
| [GATE] Outline | 2 × the largest \|x\| or \|y\| of the cavity outline's bounding box about the press axis ≤ 125.4. This is an initial bound: also pass the pocket-wall and socket rows below |
| [TARGET] Pocket wall (our recommendation, not a code gate) | The code's gate is the 125.4 outline, derived from the 142 pocket. To keep the full 2.0 wall in the seated 141.1 block, keep the blank pocket (section 6.6) ≥ 2.0 from every block edge (x −70.1, +71.0; y ±70.55): for a centred outline, 2 × max \|x\| ≤ 123.6 and 2 × max \|y\| ≤ 124.5 |
| [GATE] Socket keep-out | The pocket, the cavity and the plug stay outside r 7.6 round (−63, +63) and (+63, −63) |
| [GATE] Depth | See section 6.3 |
| Rim radius | 2.0 at the cavity edge |

**Tray support under the block.** The block's underside rests on these; put the block's ribs over them. Mold-frame
rectangles, all at z 0:

| Support | x | y |
|---|---|---|
| End ledges | −71.0 … −63.0 and +63.0 … +71.0 | −71.0 … +71.0 |
| Shoe tops (flush with the tray floor) | −71.0 … +71.0 | −71.0 … −45.0 and +45.0 … +71.0 |
| Side ribs | −63.0 … +63.0 | −45.0 … −37.0 and +37.0 … +45.0 |
| Cross ribs | −41.0 … −29.0 and +29.0 … +41.0 | −37.0 … +37.0 |
| Centre rib along x | −63.0 … +63.0, outside r 30 | −3.0 … +3.0 |
| Centre rib along y | −3.0 … +3.0 | −37.0 … +37.0, outside r 30 |
| Vent ring | Annulus r 30.0 … 34.0 round the axis | |
| OPEN (no support) | The Ø60 centre hole (r < 30) and the bays between the rows above | |

Block rib lines (route A): x = −35, 0, +35 and y = −41, 0, +41, each 1.2 thick, from the floor up to the cavity
shell.

**Latch notch, cut into the block's FRONT face. [GATE] for route A:**

| Item | Value (mold frame, in the seated block) |
|---|---|
| Notch plan | x −70.1 (the face) … −64.5 (the back wall): 5.6 deep; y −10.97 … +4.00 |
| Notch floor | z 14.52 at the face, rising inward at 55° to z 22.52 at the back |
| Notch ceiling | z 33.37 at the face, falling inward at 55° to z 25.37 at the back (back wall 2.85 tall) |
| Solid boss round the notch | x −70.1 … −62.5, y −12.97 … +6.00, z 0 … 38.08 (≥ 2.0 of solid round the notch; it stands on the bed) |

**e2 sockets, bored in the block's top face [GATE] (route A):**

| Item | Value |
|---|---|
| Positions (x, y) | (−63.0, +63.0) and (+63.0, −63.0) |
| Lead-in | 45° cone from Ø9.2 at z 70.0 to Ø7.2 at z 69.0 |
| Throat | Ø7.2 (the Ø7.0 pin root + 0.10 per side), z 69.0 … 65.0 |
| Clear bore | Ø8.0 below the throat, down to the pin tip at closure − 1.0 (z 73.0 − L − 1.0; L in section 5.4) |

### 5.2 Route B: holder kit

| Item | Value (mold frame) |
|---|---|
| Holder plan | 141.1 × 141.1, the same box as a route-A block; an open frame |
| Holder deck (top of its ribs) | z 8.0 |
| Holder ribs (support lines; risers repeat them) | 2.4 wide: along y at x ±35 (full inside length), along x at y 0 (risers: from the latch-tower keep-out to the rear wall) |
| Key pins on the deck and on every riser top | Ø6.0 at (−35, 0) and Ø8.0 at (+35, 0), 3.0 tall, 0.5 × 45° tip, on Ø12 solid bosses |
| Key-pin holes, standard (risers, a keyed seat) | Pin Ø + 2 × 0.15 (Ø6.3 / Ø8.3), a full-diameter cylinder 3.5 deep from the underside, then a 45° cone roof |
| Key-pin holes, LOOSE (a sleeve-located part) | Pin Ø + 2 × 0.6 (Ø7.2 / Ø9.2), same depth and roof: they carry, never locate |
| Risers | 5 / 10 / 20 tall; the kit is 5, 10, 20, 20 (sums 0–55 in steps of 5) |
| Seat or insert base | 4.0 … 9.0 thick (the part of your piece below its own features, on the top riser) |
| e2 towers | Tubes r 11.0, wall 2.4, at (−63, +63) and (+63, −63), from the floor to z 70.0. The top 10.0 (z 60–70) is solid with the socket of section 5.1 bored in it; below z 60 the tube is hollow (inner r 8.6), so long pins pass freely |
| Strength, full kit stacked, 500 N (computed) | Rib buckling SF 30; stack squeeze 0.125; key pin SF 14.1; tower tip deflection 0.079 under 10 N side load |

**Riser rule** [GATE]. Let H = (your piece's underside z) − 8.0.
- Risers = the largest multiple of 5 ≤ H − 4.0 that the kit can make, in the fewest pieces.
- On a tie, use the larger pieces, top-down in any order: every riser has identical pins top and bottom.
- Your piece's base takes the rest, which must be 4.0 … 9.0.
- H < 4.0: the piece is too low. Make the piece taller, or design route A.
- H − 4.0 > 55: the kit is too short; print another 20.
- Examples (underside z → risers, base): 20 → 5, 7.0 · 31 → 10 + 5, 8.0 · 43 → 20 + 10, 5.0 · 48.8 → 20 + 10 + 5, 5.8 ·
  50 → 20 + 10 + 5, 7.0.

**Route B keep-outs [GATE]** (each piece alone):

| Keep-out | Region (mold frame) |
|---|---|
| Latch tower | x −71.1 … −61.5, y −13.97 … +7.00, everything below z 38.08 |
| e2 towers | r 12.0 round each tower axis, full height. Exception: your locating sleeves (section 7), which sit 0.15 off the tower |
| Holder box | Inside x −70.1 … +71.0, y −70.55 … +70.55. Clip sleeves and arms to 0.5 inside this |
| Socket mouths | Above z 70, r 7.6 round each tower axis (the e2 pins pass here) |

### 5.3 Top part: the top-mold plate (both routes)

| Item | Value (plate frame) |
|---|---|
| Plate | 8.0 thick (z 0 … 8). The attach face is z 0; outside it, the underside is relieved 2.0 (to z 2.0) |
| Attach face / body | Round plug: face r 64.0, body r 67.0. Shaped plug: face = the plug's footprint at z 0, body = footprint + 3.0. The attach face must stay inside the blank band's inner edge (free rim, section 6.6) |
| Always in the body | The carriage seat, 80.0 × 70.0 (x ±40, y ±35); 4 bolt bosses; 2 pin arms (section 5.4) |
| Bolt bosses | r 11.0 at (−55.5, ±27.0) and (+55.5, ±26.0). Each is joined to the carriage seat by a web as wide as the boss (22.0), straight along x to x = −39.0 (front bosses) / +39.0 (rear bosses) |
| Bolt taps | M12 × 2.0, tapped 6.0 from the top face (printed tap 13.2 major / 10.82 minor; printed bolt 12.0 / 9.83). The drill point runs out through the underside unless a plug lies under it |
| Thumb bolts used | 2 of the 4: left-front (−55.5, +27.0) and right-rear (+55.5, −26.0); 5.5 of thread engaged |
| Dowel holes | Ø10 dowels at (±25.0, 0): hole 3.5 deep, dowel 3.0 in; 0.10 per side. The FRONT hole (−x) is round; the REAR (+x) is a slot 0.3 longer along x. Blind ends step in at 45° to an 8.0 flat |
| Plug | Exposed height below the attach face = cavity depth + 1.2; plus 0.5 overlapping up into the plate (not counted in the 1.2). Re-cut the taps and dowel holes AFTER fusing the plug |
| ALIGN-pin keep-out (crosshead) | r 9.0 round (±77, ±77), for every top-part feature |

### 5.4 e2 pins (hang from the plate, both routes)

| Item | Value (plate frame) |
|---|---|
| Arms | From the plate body along the diagonal: the hull of an r 7.5 disc at (∓30.0, ±30.0) and the r 7.5 pin boss |
| Pin profile | Ø7.0 root from inside the plate down to z −8.0; a straight taper Ø7.0 → Ø4.0 from z −8.0 to z −(L − 0.5); a 0.5 × 45° tip chamfer to z −L |
| Length | L = min(4.0 + depth + 3.0, 65.0): depth 10 → 17 · 18 → 25 · 30 → 37 · 45 → 52 · 55 → 62 · ≥ 58 → 65 (capped) |
| Engage before first contact | min(3.0, 61 − depth): 3.0 at depth ≤ 58 · 2.0 at 59 · 0.0 at 61 · −2.8 at 63.8 · −4.0 at 65 |

The approach on the stroke, at notch 0:
- The tip enters the 45° lead-in first; the taper centres it.
- The Ø7.0 root enters the Ø7.2 throat only in the last 4.0 of stroke (plate face from mold z 77.0 to 73.0).
- At the stop, the root fills the throat (0.10 per side).

## 6. Forming rules

1. **Gap [GATE].** Plug = the cavity air eroded by the gap: a TRUE normal offset, never a scale. Standard gap 3.0
   for the 4.0 mesh blank.
   - Rule of thumb (not a code rule): a 4.0 mesh stretched ~33 % in area is ~3.0 thick.
   - Erosion removes any cavity detail narrower than 2 × gap (6.0) from the plug. List the features lost in your
     report.
   - A self-intersecting offset is invalid: use erosion, not a surface offset.
2. **Draft [GATE] ≥ 5.0°** from vertical, measured on the cavity surface everywhere, including the rim radius and
   the blends.
   - No undercuts: the cavity and the plug are height fields over the plan (one z per x, y).
   - They separate along z.
3. **Depth [GATE].**
   - Depth = the forming plane (z 68.8) minus the deepest cavity point.
   - Inscribed width = the diameter of the largest circle that fits inside the plan outline.
   - Rules:
     - depth ≤ 0.5 × inscribed width;
     - depth < 61 with the standard e2 pins (at 61 the engage is 0: FAIL);
     - [TARGET] depth ≤ 58 (3.0 engage).
   - Other limits: the generator's cavity limit is 63.8; the press's form-depth limit is 65.0.
4. **Radii.** Rim radius 2.0. Round every convex outline corner. A sharp corner gets a corner vent (rule 5).
5. **Vents [DEFAULT]** (route A): Ø2.5 straight down through the cavity shell.
   - **Low floor** = where the cavity is within 0.5 of its deepest point. A vent counts only where a disc of r 1.75
     (the vent + 0.5) lies wholly inside it.
   - **Grid vents:** at the points of a 30.0 grid centred on the press axis (x, y ∈ {−60, −30, 0, 30, 60}) that lie in
     the low floor, ≥ 15.0 from any other vent.
   - **Corner vents:** at each convex outline corner with an interior angle ≤ 150° AND a floor radius < 4.0. Put the
     vent at the nearest low-floor point.
   - If none qualifies, put one vent at the deepest point.
   - **Move vents off ribs:** keep each centre ≥ 2.65 from a rib line (Ø2.5 / 2 + 1.2 / 2 + 0.8). Drop a vent that
     then leaves the low floor; even the deepest-point fallback can vanish this way, so report the vent count.
   - **No vents** within the latch notch box + 2.25.
   - **Air path:** vents open into the hollow cells under the shell. The cells join through windows at the rib feet,
     then the tray's open centre (Ø60).
6. **Blank and clamping.** The printed band blank:
   - a solid band 6.0 wide round the cavity outline, 4.0 thick, with the open mesh inside;
   - it lies in a pocket = band outline + 0.3 per side, 1.2 deep, in the bottom part's top face;
   - the pocket floor is the forming plane (z 68.8), so the band's top is at z 72.8;
   - **free rim [DEFAULT]:** at the stop, the top stays ≥ 2.0 above the band. The relieved plate underside is at
     z 75.0 (2.2 over the band top). The plug clears the band's inner edge by ~2.75 (measured on our tray 2.78,
     tree 2.75, bowl 2.78): no separate rule, it follows from the 3.0 gap round the 2.0 rim;
   - **clamped rim:** the plate bears on the band top.
7. **Two-part (mirror-half) ornaments.**
   - A half turned over is the mirror image of the other.
   - Outline symmetric about an in-plane axis: one pair forms both halves; flip one blank about that axis.
   - Asymmetric outline: build a second pair from the mirrored outline and depth (x → −x).
   - Keep any hanger tab on the same edge of both halves.

### 6.8 Worked closure, route A: the Christmas tree pair (depth 18.0, gap 3.0)

| State (notch 0) | Plate face (mold z) | Plug tip | Blank / cavity | e2 pin tip (L 25.0) |
|---|---|---|---|---|
| Rest | 149.0 | 129.8 | band top 72.8 | 124.0 |
| e2 engage: tip at the socket mouth (stroke 54.0) | 95.0 | 75.8 | — | 70.0 |
| First contact: plug tip on the blank top (stroke 57.0) | 92.0 | 72.8 | blank top 72.8 | 67.0 (3.0 in) |
| Stop (stroke 76.0) | 73.0 | 53.8 | cavity deepest 50.8: gap 3.0 | 48.0; block bore bottom 47.0 |

- Checked: outline 103.83 across (≤ 125.4; blank pocket 116.4); inscribed width 45.65, so ratio 0.394 (≤ 0.5); draft 20°.
- First contact is at plate face z = 74.0 + depth: the band top 72.8 plus the plug's exposed 1.2 over the depth.
- The bore depth follows the pair's pin: a native block is bored for its own L (here to z 47.0). The holder's towers
  are bored once for the longest pin (L 65: bore bottom z 7.0), so every route-B design fits them.

## 7. Locating rules

1. **Exactly ONE joint LOCATES your bottom piece in x, y and rotation [GATE].** Other joints may carry it vertically
   but must not locate it.
   - Route A: the block in the pocket, with its own e2 sockets.
   - Route B: the holder's 2 e2 towers, through two half-sleeves on your insert or seat. The risers stay keyed to
     the deck (they carry the load), and your piece's key holes are LOOSE (0.6 per side).
2. **Sleeves (route B):**
   - each is a 180° half-ring on the INWARD side of its tower (facing the press axis);
   - inner r 11.15 (0.15 per side), wall 2.4, 12.0 tall from your piece's underside up;
   - a 0.5 × 45° lead-in round the bottom inner edge;
   - each on an 8.0-wide arm, straight along the diagonal from the sleeve to your piece;
   - clip the sleeves and arms to the holder box less 0.5 (x −69.6 … +70.5, y ±70.05). The clipped sleeves still
     wrap ~165–171° at the bearing face.
3. **An adopted part dropped into a seat** needs its OWN capture in the seat: a lip (0.3 per side, wall 1.6, 0.6
   margin) for a round part. A part whose rotation matters (any non-round cavity) also needs a clocking feature, its
   own key or a flat. The sleeves locate the seat, not the part in it.
4. **Measured reason** (the Christmas tree in the holder, 3.0 gap, our Monte Carlo of 300 stacks): pins only (4 keyed
   joints) gave worst 2.15 / median 2.83. Sleeve-located (1 joint) gave worst 2.77 / median 2.92.
5. **Pin engage [GATE]:** the e2 tips must be inside the socket mouths before first contact (> 0). [TARGET] 3.0.
   - Route A: section 5.4.
   - Route B: compute it from your own first-contact height (section 6.8 method) and report it.
6. **Printed fits, per side (tested in PETG):**
   - vertical holes: 0.10 slip, 0.00 press;
   - lying (horizontal) holes: 0.15 slip, 0.05 press;
   - kit key pins and tower sleeves: 0.15 (a design choice for easy drop-in);
   - e2 throat and dowel holes: 0.10.

### 7.7 Worked example, route B: the Christmas tree as a holder insert (built and checked)

Input: the tree's measured cavity (a height field), deepest point 18.0 below the forming plane, outline 102 × 110 in
plan.

| Step | Numbers |
|---|---|
| Insert body | The pair's own cavity and blank pocket in a block only 3.0 round the pocket; top face z 70.0, so the forming plane (68.8), stroke and collar match the native pair |
| Underside | Floor 2.0 under the deepest cavity point: 68.8 − 18.0 − 2.0 = z 48.8 |
| Riser rule | H = 48.8 − 8.0 = 40.8. Risers = 35 (20 + 10 + 5); base 5.8 (within 4.0 … 9.0) |
| Insert size | 101.0 × 110.2 × 21.2 (z 48.8 … 70.0) |
| Locating | Two half-sleeves from the insert's underside (z 48.8) on arms to the towers; key holes LOOSE 0.6; the risers keyed (0.15) on the deck |
| Keep-outs | Latch tower, e2 towers, socket mouths, holder box: all 0.0 mm³ |
| Centring (300-stack Monte Carlo) | Worst 2.77, p5 2.86, median 2.92 (gap 3.0); lock 0.148 / ±0.096° |
| Pin engage | 3.0 before first contact (engage at stroke 54.0, contact at 57.0) |
| Removal (top swap) | Drop 5.0; least gaps along the removal slide: crosshead 3.5, gantry/plunger rod 5.0, beam centre span 15.0, parked bolts 7.5, dowels 2.0 |
| Print | Insert 59.9 g / 1h37; no supports; TEST-FIT DRY over the towers |

The same rule for a separate seat under a dropped-in part:
- the seat's base takes the riser remainder;
- the lip captures the part (rule 3);
- the sleeves sit on the seat.

## 8. Printability (Bambu X2D, PETG)

| Rule | Value |
|---|---|
| Bed (bed frame) | 256 × 256 × 261. [GATE] ≥ 3.0 from the bed edges, ≥ 5.0 between parts. [TARGET] 15.0 from the edges where there is room |
| Bed adhesion [GATE] | The PEI holds poorly in the front third (bed y < 85.3). Compute the area-weighted mean of the bounding-box centres of the big parts on a plate (all but small pins and bolts): its y must be ≥ 128.0. [TARGET] keep tall, small-footprint parts out of the front third entirely |
| Process [DEFAULT] | "0.20mm Standard @BBL X2D", 3 walls, gyroid 15 %. 10 % works for forming parts (our practice) |
| Orientation | Bottom pieces upright as they sit. The top: the plate's top face on the bed (plug and pins up). Holder, risers and inserts as they sit |
| Supports [GATE] | None. Self-supported slopes ≥ 45° from horizontal ([TARGET] 55°). Flat bridges ≤ 8.0 (PETG); wider roofs get 45° chamfers or corbel fins |
| Bed edges | Route-A block and the holder: the pocket lead-in of section 5.1 (0.5 inset over 1.0 height, ~27° off vertical); this is the only bottom chamfer in the press code. Other parts (inserts, seats, the plate): 0.5 × 45° on bed-side outer edges, our practice against elephant foot |
| Material | Minimal height and plastic. Route A: a 3.0 cavity shell, 1.6 outer walls, 1.2 ribs over the tray supports, open cells (not a solid block). Route B: risers instead of a tall solid base |
| Seams [DEFAULT] (our practice) | Per object: `seam_position = back`, `seam_slope_type = all`, `override_filament_scarf_seam_setting = 1` (without the override the scarf is ignored). Turn each part so the back seam falls on a non-forming feature |
| Fit clearances | Section 7.6. Block in the pocket: 0.45 per side in y, 0.9 at the front in x. Seat lip 0.3 |
| Easing after a dry fit | Only key-pin holes, seat lips and sleeve faces may be eased, ≤ 0.2 per side. Re-run the centring check with the eased play. Never ease the e2 throat, the dowel holes or the block's outer walls |

## 9. Tolerance method (for section 10)

This is the press check's model.
- **Joints.** Each locating joint (2 pins or 2 sleeves) is a rigid-body play (T, θ): a shift T in plan and a yaw θ
  about the joint's centre.
  - It is drawn UNIFORM over the coupled feasible set: \|T + θ ẑ × p\| ≤ c at BOTH pins p (c = per-side
    clearance).
  - Sample it by rejection from a square in T and a range in θ.
  - Joints are independent. The top's e2 play (0.10) is taken off at the same towers.
- **Gap metric:** the exact least distance between the plug and the cavity, evaluated per 6.0 column over the
  forming surface, with the bottom moved rigidly by the stack.
- **Worst case:** 16 pure-shift directions plus shift/yaw mixes on the feasible set.
- **Monte Carlo:** 300 stacks (200 is acceptable for an adapter), seed 1 (state it). Report the min, the p5 and the
  median (linear-interpolated percentiles).

## 10. Verification and release status

For each row report PASS / FAIL / NOT RUN, with its value.
- Volumes count as zero below 0.001 mm³; report distances to 0.01.
- Any [GATE] that is FAIL makes the deliverable FAIL.
- Any [GATE] that is NOT RUN makes it **PROVISIONAL: not ready to form**.

| Check | Level | Threshold | Needs |
|---|---|---|---|
| Outline (125.4), socket keep-out, depth, draft, depth ratio | [GATE] | Sections 5.1, 6.2, 6.3 | This file |
| Pocket wall ≥ 2.0 in the 141.1 block | [TARGET] | Section 5.1 | This file |
| Overlap of each piece with every keep-out (sections 5.1–5.4), each alone | [GATE] | 0 mm³ | This file |
| Pieces vs each other at the stop | [GATE] | 0 mm³ (touching allowed) | This file |
| Forming gap at the stop, nominal | [GATE] | ≥ gap − 0.05 (2.95 for 3.0) | Your own model |
| Gap uniformity | [TARGET] | ≤ gap + 0.05 over the forming surface | Your own model |
| Free rim at the stop | [GATE] | ≥ 1.95 (nominal 2.0); clamped: the plate on the band | Your own model |
| Centring, worst case (section 9) | [GATE] | ≥ 2.5 for the 3.0 gap (the press's floor). Other gaps: [TARGET] ≥ gap − 0.5 (our recommendation) | Your own model |
| Centring, Monte Carlo p5 / median | [TARGET] | Median within 0.1 of the gap; below gap − 0.05 is a known warning on every pinned pair | Your own model |
| e2 engage before first contact | [GATE] | > 0 ([TARGET] 3.0) | This file (section 6.8 method) |
| Collar | [GATE] | The stop is reachable (59.0 … 93.0); state the mark | This file |
| Motion sweeps (carrier slide, stroke, latch swing) | [GATE] | 0 collisions; first contact at the expected stroke | Press reference geometry: NOT in this file; ask the owner, else NOT RUN |
| Top-mold swap (removal) | [GATE] | Bolts parked; plate lowered 5.0 (dowel 3.0 + 2.0); slid out the FRONT (−x) to 1.0 past every gantry and plunger part; 0 mm³ on the whole path | Press reference geometry, as above |
| Formed-part release | [GATE] | No undercut (section 6.2) | This file |
| Slice | [GATE] | No supports, no warnings; time and grams per plate | Slicer |
| Dry test-fit by the owner | [GATE] | Drops in by hand, latches, strokes and returns with no binding | The printed parts |

## 11. Deliverables

1. **Files** (Bambu Studio project 3mf; tested with 02.09):
   - **Route A:**
     - `<shape>-mold-bottom` and `<shape>-mold-top` (one plate, or one plate each);
     - `<shape>-blank-band` + `<shape>-blank-mesh`, the band blank: one object, 2 parts, on its own plate in PLA.
   - **Route B:**
     - `<shape>-insert`, or `<shape>-seat` plus the owner's adopted part;
     - `<shape>-mold-top`;
     - the blank.
     - The holder and risers are kit dependencies: list them (holder × 1; risers 5, 10, 20, 20) but do not ship them.
   - Also an STL of each new part, in print pose.
2. **Filament:** a placeholder variable `FILAMENT_SLOT`. Assign every press part to one filament index and say so in
   the report. Do not hard-code the owner's AMS layout.
3. **Images:**
   - the pieces in the carrier or holder;
   - an exploded view;
   - two sections at the stop: through the press axis along x (y = 0), and along the e2 diagonal through both
     towers.
   - For licensed adopted geometry, images stay private (section 12).
4. **Report:**
   - the intake answers (section 0);
   - every section 10 row with its status and value;
   - the riser stack (route B);
   - the collar mark;
   - the features lost to the plug erosion;
   - the overall status: PASS, PROVISIONAL or FAIL.

## 12. Licensing

1. Identify the licence of any downloaded or third-party geometry, and record what it permits:
   - modification;
   - personal use;
   - sharing of derivatives;
   - sharing of images;
   - attribution.
2. Follow those terms, including attribution.
3. If the licence is missing or unclear, treat it as NO permission to share. Keep the adapted files and the renders
   private and local, and say so in the report.
4. Share a derivative or its renders only when the licence explicitly allows it.
5. Your own original designs carry the licence you choose.

## Final checklist

- [ ] Intake answered: blank = printed band/mesh; route; input geometry; licence; reference data; safety read.
- [ ] Depth ≤ 0.5 × inscribed width; depth < 61 ([TARGET] ≤ 58); draft ≥ 5.0° everywhere; no undercuts.
- [ ] Route A: outline ≤ 125.4 (bbox); [TARGET] pocket ≥ 2.0 from the block edges; sockets clear; latch notch and
      boss in the seated-block coordinates.
- [ ] Route A: vents placed by rule; ribs over the tray supports.
- [ ] Route B: riser rule; ONE locating joint (sleeves 0.15 + 0.5 lead-in, clipped); loose key holes 0.6; an adopted
      part captured (and clocked) in its seat.
- [ ] Plate: bosses + webs, taps, dowel holes (rear slotted), pin arms, attach face inside the band; cuts re-applied
      after the plug.
- [ ] Section 10 filled; every [GATE] PASS, or the deliverable marked PROVISIONAL.
- [ ] Prints without supports; edge chamfers; ≥ 3.0 from the bed edges, 5.0 apart; centroid y ≥ 128.
- [ ] Files, images and report delivered; licence respected; DRY TEST-FIT noted.

## Appendix (optional): If you have the PRÖS source

- `press_params.py`: MOLD, FORM_DEPTH, MOLD_H, MOLD_OUTER, MESH_GAP, BLANK_T, BAND_*, POCKET_*, SHAPE_MAX,
  derive() (stroke).
- `molds.py`:
  - SHAPES (tray, bowl, xmas_tree), make_pair(), checks(), vent_points(), rib_lines();
  - mold_holder(), riser(), riser_stack(), insert_seat(), HOLDER / RISER / SEAT, tower_keepout(), latch_notch().
- `gantry.py`: top_mold_plate(), plate_bosses(), plate_pin_arms(), mold_plate_cuts(), MOLD_PIN, mold_pin_len(),
  mold_pin_socket(), collar_setting().
- `carrier.py`: latch_notch_dims(), floor_bays(), tray_floor(), MOLD_BOTTOM_CHAMFER, FORMING_FORCE.
- `build/molds/xmas_tree/xmas_tree_study.py`: SLEEVE, tower_sleeves(), loose_key_holes(), holder_parts().
- The press's motion checker runs the sweeps and the removal check against the reference geometry.
