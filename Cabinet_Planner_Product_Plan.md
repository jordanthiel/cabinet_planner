# Cabinet design for fitted built-ins

**Product research and development plan · December 18, 2026**

## A cabinet planner for fitted built-ins

Build a browser-based planner for independent cabinetmakers. Start with one measured wall and carry the same dimensions through the client drawing, the shop cut list, and the next revision.

### Start with the job you can test in your own shop

For Scribe House, the first job is a pantry, mudroom, or office built-in. A builder knows the opening and how they build a box. They need to decide where the leftover width goes, see the proportions, and hand someone parts they can cut.

| Left filler, fixed | B01, fixed | B02, fixed | B03, fixed | Right filler, follows wall |
| --- | --- | --- | --- | --- |
| 1 1/2 in | 24 in | 18 in | 30 in | 1 13/16 in |

This example uses your pantry’s 75 5/16 in back wall. The three independent cabinet widths and two fillers are illustrative. They fit exactly. On a remeasure, the maker has already told the software which piece may change.

### The first customer and deliverables

- **First customer.** A solo builder or small custom shop cutting rectangular casework on a table saw or track saw, often working from a Mac or Windows laptop.

- **First useful output.** One dimensioned wall drawing, a parts list for both plywood and hardwood, and a per-cabinet shop sheet. Each carries the same project revision.

- **Reason to switch.** When the opening or plywood thickness changes, the builder can see which parts changed and explain the new size before committing material.

**A Scribe House handoff.** Approve the elevation with the client, print the birch plywood and poplar parts on separate pages, and reopen that same job when site measurements change. Keep the client’s approved revision available for comparison.

## Inside Cabinet Planner 6

Version 6.0 sells a production workflow at a low one-time price. Its public screens already show elevation editing, a 3D cabinet editor, illustrated part reports, and sheet layouts. [^1] [^2] [^3] [^4]

| Workflow | Published evidence | Opportunity to test |
| --- | --- | --- |
| Set up a job | The download page anticipates experimentation with construction settings. The first-cabinet walkthrough begins in a Standards menu. [^2] [^5] | Offer an editable face-frame preset. Show a section drawing beside each setting and distinguish shop defaults from job and cabinet overrides. |
| Place and edit | The current screenshots show dimensioned cabinets and grouped editor settings alongside a drawing. The FAQ directs Mac users to a Windows emulator. [^4] [^12] | Open a sample wall in the browser. Edit a displayed dimension by keyboard or pointer and immediately see what stays fixed. |
| Revise standards | The published manual says saved cabinets retain their original standards and that some changes require replanning the cabinet. Its version is unclear. [^6] | Preview a scoped change across one cabinet or the job. Show affected parts, preserve local overrides, and allow one-step undo. |
| Prepare to cut | Reports group parts beside a drawing. The optimizer shows kerf, trim, and rotation. A user sought help printing face-frame stock through the panel layout. [^4] [^13] | Give the builder named outputs for sheet parts, hardwood rails and stiles, and per-cabinet drawings. Preview the printed pages before export. |

### What one working cabinetmaker said

A part-time builder valued the sheet-good and face-frame lists, wanted better modeling and CNC, and found a large recurring fee hard to justify. That is one account to test with other shops. [^7]

**Research basis.** Reviewed public documentation and screenshots. The current v6.0 download offers a two-week trial. Some manual pages describe older behavior, so the pilot should benchmark the installed v6 release.

## The alternatives and their prices

A small shop can already choose a low-cost desktop tool, a browser configurator, or free cabinet CAD. The commercial question is whether an easier revision saves enough shop time to justify switching.

| Product | Public U.S. pricing | What a customer can already get |
| --- | --- | --- |
| Cabinet Planner | US$69.95 standard or $199 CNC, one time. [^1] [^3] | Room plans, elevations, 3D, shop plans and panel optimization. The CNC edition adds machining information in DXF and G-code output. [^1] [^2] [^4] |
| CabinetPlans.io | One-cabinet free tier, then $9 or $24/month. [^8] | Runs in a browser. Supports face-frame and frameless construction, parts, 2D wall drawings and printable cut sheets. A direct small-shop competitor. [^8] |
| WoodWright | Free desktop CAD. Optional Pro is $29/month per shop. [^9] | Plan, elevation, 3D, sheet nesting, labels, reports and DXF are included in the free CAD. A credible comparison even for a budget-conscious builder. [^9] |
| Mozaik Manufacturing | $125/month billed monthly, with a 3-month paid trial or an annual commitment. [^10] | Designed for table-saw shops. Includes shop drawings, assembly sheets, cut lists, labels, and pricing estimates. A reference for production depth. [^10] |
| SketchUp + OpenCutList | Free extension for compatible Mac and Windows versions of SketchUp. [^14] | Generates cut lists, diagrams, and labels from modeled components and their materials. A practical baseline for a maker with existing SketchUp models. [^14] |

### Test willingness to pay on the next real job

Give the pilot shops a complete sample packet. After they use their own job, offer a $19 project pass with revisions or $24/month for repeat jobs and saved shop profiles. These are price tests. Ask which option they will actually buy and record the paid choice.

**Commercial decision.** If makers prefer an existing free tool and finish the same revision just as quickly, revisit the fit and change-review workflow before expanding paid features. Track how many bring a second job and pay to issue its packet.

## Design on the elevation

Open directly into the measured wall. Keep the selected part, exact dimensions, and build rules in view when switching between elevation, floor plan, and 3D. The pantry example shows the state after remeasurement.

**Screen concept.** The header shows Pantry / Back wall and Build packet. Beneath it are Elevation, Plan, 3D, and Add cabinet. The elevation contains the 24, 18, and 30 in cases. Selecting the right filler reveals its fit rule, minimum scribe width, finished target, and a “Why this width?” link. A review strip identifies the changed part and its previous size.

### The path from a blank job to the shop

- **Measure.** Choose “Start with a wall” or open the sample. Enter wall length, height, usable depth, and obstructions. Record widths at relevant heights and explicitly choose the measurement that governs the run.

- **Arrange.** Add a cabinet from a visual catalog or by keyboard, then type dimensions on the drawing. Let the builder assign one piece per run to “Fill remainder” and fix the other widths. Show each filler as the user edits.

- **Inspect.** Click a drawer, rail, or filler to see its inputs in section. Tab through dimensions, type fractions or millimeters, undo a change, and keep the same selection when switching views.

- **Issue the packet.** Choose Client drawing or Shop packet. Client pages show the dimensioned elevation and a simple 3D view. Shop pages expose part IDs, materials, the revision, and any pieces to scribe on site.

Organize the workspace by project, room, wall, cabinet, then part. Recent projects show the last issued revision. Label fixed and flexible dimensions in text. At the bench, open the exported project file on a tablet and filter its issued parts by cabinet or stock, with large, high-contrast dimensions.

## Show why a part has that size

Two independent edits expose the difference between a nice drawing and a usable cabinet plan. They also make small, exact acceptance tests for the first implementation.

### Test 1  /  A wall comes back 1/4 in narrower

| Item | Before | After | Rule |
| --- | --- | --- | --- |
| Wall opening | 75 5/16 in | 75 1/16 in | Builder enters the revised field dimension. |
| B01 / B02 / B03 | 24 / 18 / 30 in | 24 / 18 / 30 in | All three cabinet widths are fixed. |
| Left filler | 1 1/2 in | 1 1/2 in | Builder fixed the left filler. |
| Right filler | 1 13/16 in | 1 9/16 in | Takes the remainder. Shop sheet labels it for field scribing. |

A minimum right scribe of 1 1/2 in still fits. A further 1/8 in reduction leaves 1 7/16 in. Highlight the filler, report a 1/16 in shortfall and let the maker choose which constraint to revise. Keep the layout editable and mark the packet as draft until resolved.

### Test 2  /  Nominal plywood and measured plywood differ

B01 has a 24 in outside box width, flush outer faces, and a butt-jointed bottom between two full-height sides. At 3/4 in per side the bottom is 22 1/2 in. Enter measured 23/32 in plywood and the bottom becomes 22 9/16 in. Clicking the bottom should show the calculation, the originating side-thickness setting, and its part ID.

**B01 bottom  ·  finished cut width.** 24 in − 23/32 in − 23/32 in = 22 9/16 in. The 1/16 in increase belongs on this bottom and every part governed by the same rule. Apply kerf between cuts when laying out the sheet.

Keep fitted filler width and oversize scribe blank as separate fields. For drawers, record the slide model, mount plane, setback, and manufacturer clearance. For example, Accuride’s 3832E sheet lists 1/2 in side space per side with a +1/32 in tolerance. Offer final drawer parts for verified configurations. [^11]

The section view should explain slide blocking, too. A 2 in face-frame stile with its outside edge flush to a 23/32 in box side projects 1 9/32 in past the inside face. Label that offset separately from the clearance the slide requires.

## What to ship first

Release a complete workflow for one straight wall of rectangular, face-framed built-ins. Add more construction systems when the pilot shops can reproduce the first system from the packet.

| Area | First usable release | Expansion after the pilot |
| --- | --- | --- |
| Room and cabinets | One straight wall, rectangular obstructions, fixed and flexible fillers. Door base, drawer base, upper, and tall/open cabinet families. Dimensioned elevation, simple plan and 3D. | L- and U-shaped rooms, corners, islands, overlapping runs, and more complex openings. |
| Construction | Face frame, inset slab or five-piece Shaker fronts, adjustable stiles, rails, reveals, and toe kick. Butt-jointed case and applied 1/4 in back included in finished depth. Measured plywood, floating-panel allowance, and one verified side-mount slide. | Frameless and overlay presets, dado/rabbet variants, undermount slides, applied ends, and more hardware catalogs. |
| Shop and client | Dimensioned client PDF. Shop PDF, CSV, and tablet parts view with cabinet IDs, quantities, finished sizes, stock, grain, scribe allowances, and sheet-part versus solid-stock groups. Material and hardware counts. | Saw-friendly sheet layouts with grain, kerf, trim and cut order. Add printable labels, stock costs, quotes, and read-only client approvals. |
| Saving and reuse | Browser autosave on the device, undo/redo, project-file import/export, and a saved shop preset. PDFs and CSVs carry the same immutable revision. | Cloud backup and sync, quotes and approvals. For CNC demand, start with part DXF and qualify each machine-specific G-code postprocessor separately. |

### Build the calculation engine before the editor grows

- **One project model.** Use a typed TypeScript core for walls, runs, cabinet instances, versioned shop rules, materials, hardware, and overrides. Stable part IDs connect each part to every view and export.

- **One source for dimensions.** Parse inch fractions and millimeters into exact rational lengths. Compute the parts once per revision. React with SVG for measured drawings and Three.js for 3D can consume the same result as PDF and CSV.

- **Recoverable work.** Pin the rules used by each job. Save atomically in IndexedDB, provide a portable project file, and preview changes before applying a newer preset. A prior issued packet retains its inputs and revision.

For sheet layouts, verify that every part fits inside the trimmed sheet, grain locks hold, and the rip and crosscut sequence can produce the pieces with the selected kerf. Show exact part counts and net material area. Offer a sheet purchase count once a feasible layout exists.

## A 12-week private pilot

Planning estimate for one experienced full-time product engineer with a cabinetmaker available each week to verify construction rules. The first milestone is a tested decision about the workflow.

| Timing | Deliverable | Exit test |
| --- | --- | --- |
| Weeks 1–2 | Watch five independent builders revise a recent job. Benchmark the same pantry in the v6 Windows trial and CabinetPlans.io. Prototype the measured wall and change review. | Record time, assistance, mistakes and manual recalculation. Check that makers understand which part absorbed the change. |
| Weeks 3–5 | Build one repeatable door-base template and a filler. Use three instances for the pantry widths. Connect the elevation, part details, saved job, and PDF/CSV packet. | A cabinetmaker independently calculates the reference parts. Both pantry edits produce the expected dimensions after save and reopen. |
| Weeks 6–9 | Add the other three cabinet families, front construction, verified drawer profile, release history, and the client drawing. Compare outputs with shop-approved reference jobs. | All supported dimensions, quantities, identifiers, and grain match the signed-off fixtures across drawing, PDF and CSV. Verify a dry-fit physical box and drawer. |
| Weeks 10–12 | Pilot on a Scribe House job and jobs from two outside shops. Run the same timed tasks with five makers. Offer the two paid options on their next project. | Review usability, discrepancies, assembled results, and actual purchases. Prioritize the first expansion from observed lost jobs. |

### Release criteria

- **First useful packet.** At least 4 of 5 makers go from wall measurement to a correct three-cabinet packet in 10 minutes without coaching. Record their current-method times for comparison.

- **Revision confidence.** At least 4 of 5 identify the one changed filler and issue the new revision within 60 seconds. Each can trace a cut width to its inputs. Check that hard fit conflicts block issuing a final packet.

- **Fabrication and demand.** Zero unexplained part-size or quantity discrepancies on the approved fixtures, matched PDF/CSV revisions, and a successful physical dry fit. Target two paid follow-on jobs or subscriptions from the five makers.

**Next implementation task.** Build the 75 5/16 in wall, its three fixed cabinets, and its adjustable right filler. Ship that change through an elevation, a part record, and a revisioned PDF before expanding the library.

## Sources

[^1]: [Cabinet Planner overview](https://www.cabinetplanner.com/)
[^2]: [Version 6.0 download](https://www.cabinetplanner.com/download.html)
[^3]: [Cabinet Planner pricing](https://www.cabinetplanner.com/ordering.html)
[^4]: [Official editor and report screenshots](https://www.cabinetplanner.com/screenshots.html)
[^5]: [First-cabinet walkthrough](https://www.cabinetplanner.com/manual_1.html)
[^6]: [Editing a saved job](https://www.cabinetplanner.com/manual_3.html)
[^7]: [Part-time cabinetmaker’s account](https://www.reddit.com/r/cabinetry/comments/1t771ca/feedback_on_my_opensource_project_for_the/)
[^8]: [CabinetPlans.io features and pricing](https://www.cabinetplans.io/)
[^9]: [WoodWright pricing and features](https://woodwright.app/pricing/)
[^10]: [Mozaik Manufacturing](https://www.mozaiksoftware.com/mozaik-products/mozaik-manufacturing)
[^11]: [Accuride 3832E technical sheet](https://www.accuride.com/media/amasty/amfile/attach/516dd0135bf3d6a5f7d76cafd3f74da0.pdf)
[^12]: [Cabinet Planner Mac support FAQ](https://www.cabinetplanner.com/faq.html)
[^13]: [Face-frame printing support thread](https://cabinetplanner.com/forum/showthread.php?pid=142&tid=79)
[^14]: [SketchUp OpenCutList listing](https://extensions.sketchup.com/extension/00f0bf69-7a42-4295-9e1c-226080814e3e/op)
