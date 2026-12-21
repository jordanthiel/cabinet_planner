# Building the AI cabinet planner

**Implementation plan · December 18, 2026**

The first usable build lets a cabinetmaker take a room photo, type or dictate what they want, and open a populated design they can edit. The room, openings, cabinets, drawers, and fillers are selectable objects. A builder can finish the job by dragging, typing exact dimensions, or giving another instruction. The same project produces the client drawing and the shop cut list.

Use Scribe House’s pantry as the first end-to-end job. Target a working demonstration in two weeks and a private pilot in 16 weeks. These are planning estimates for one experienced full-time product engineer, with a cabinetmaker available weekly to verify assemblies and access to two outside shops.

## The experience to build

| Moment | What the builder does | What the product does |
| --- | --- | --- |
| Start a room | Tap **Create from photo**, take or upload a picture, then type or hold the microphone. Optional photos can cover other walls. | Accept a room description, a cabinet brief, or both in one submission. Transcribe voice, preserve the original wording of measurements, and open the draft on the canvas. |
| Review the room | Compare the photo with the floor plan or selected wall elevation. Tap a detected window, drag a corner, change a door swing, or type a measurement. | Draw an editable room footprint, walls, ceiling height, openings, and relevant obstructions. Distinguish visible features, builder-supplied facts, and assumed geometry. Link a feature to its location in the source photo where available. |
| Generate cabinets | Say “Put drawers in the center, double doors on the right, and open shelves above.” A combined initial request can skip this step. | Place catalog cabinets, shelves, and fillers on the requested walls. Open the best feasible layout directly in the canvas. Summarize which dimensions came from the brief and which choices came from the shop preset. |
| Refine | Select a cabinet and say “Give this one four drawers.” Drag an upper, type a width, lock a filler, or request another layout. | Update the selected objects across plan, elevation, and 3D. Preserve manual choices when regenerating. Preview changes to existing work, support one-step undo, and keep alternative layouts as separate drafts. |
| Build | Enter the remaining site measurements, select the material and hardware profile, and choose **Issue shop packet**. | Identify the specific measurements or fit conflicts affecting that run. Generate a dimensioned PDF and a CSV cut list from the same revision. Concept drawings remain available throughout. |

Keep the canvas central. On a phone, put the camera, microphone, and the next measurement within thumb reach. On desktop, show the reference photo beside the drawing and the selected object’s properties. A builder who already supplied a measured wall width can confirm it in place without entering it again.

## First demonstration

Use a real pantry photo and the same brief in typed and recorded form. The cabinet configuration below is illustrative.

> “This is my pantry. The back wall measures 75 and five sixteenths inches. Put a 24-inch door base on the left, an 18-inch three-drawer base in the middle, and a 30-inch two-door base on the right. Use inset Shaker fronts. Leave an inch and a half on the left and scribe the right.”

1. Open the project with the room drawn and all three base cabinets placed. The back wall shows **75 5/16 in**, the left filler **1 1/2 in**, and the right filler **1 13/16 in**. Depth and unseen walls can remain estimated.
2. Select the center cabinet, change it to four drawers by voice, and verify that its width, the outside cabinets, and the fillers retain their values. Make a second edit by typing in the elevation.
3. Remeasure the wall at **75 1/16 in**. With the three widths and left filler fixed, the right filler becomes **1 9/16 in**. The review panel names that part and shows the old and new target widths.
4. Set the shop’s minimum right filler to **1 1/2 in** and try another **1/8 in** reduction. Report a **1/16 in shortfall**. Offer to resize a named cabinet or revise a filler rule. Keep the prior valid revision available.
5. Reopen the saved project. The selected cabinet’s identity, all manual edits, the original photo, and measurement status round-trip according to the project’s media settings.

## How the AI creates a room

**Capture.** Accept one photo plus text or a short recording, with additional photos optional. Normalize orientation and supported phone formats. Let the builder mark the wall they mean or pin the two ends of a known span. Preserve editable text even if a recording or upload needs a retry.

**Extract observations.** Send the photos and written brief to an image-capable model. Request structured observations for visible wall faces, floor and ceiling boundaries, doors, windows, obstacles, and existing cabinetry. Give observations a photo ID and image-relative coordinates. Extract explicit measurements separately, with the exact text, unit, wall or opening reference, and whether the speaker called them approximate. Keep existing cabinetry in a reference layer so it can be retained or replaced intentionally.

**Construct the room.** Application code turns observations into connected corners, walls, and wall-relative openings. Begin with rectangular rooms and right-angle recesses. Reconcile repeated views of the same opening. If a single photo shows one wall, build that wall immediately and show a provisional room outline with dashed unseen edges. A stated depth or a second view can refine the outline. The builder can split, delete, or reposition walls as soon as the draft opens.

**Establish scale.** Ask first for the wall width that controls the requested run. A known span can constrain the corresponding wall. Room depth, offsets on other planes, and hidden features retain their own evidence and review status. Single-view geometry has scale ambiguity, and vision models have documented limits in precise spatial localization. [Single View Metrology](https://robots.ox.ac.uk/ActiveVision/Publications/criminisi_etal_ijcv2000/criminisi_etal_ijcv2000.html) · [OpenAI vision limitations](https://developers.openai.com/api/docs/guides/images-vision)

| Dimension state | Example | Allowed use |
| --- | --- | --- |
| Estimated | A window sill inferred from a photo or a room depth supplied by a template | Layout and client concept, visibly labeled |
| Entered | The transcript says “the back wall measures 75 5/16 inches” | Use the value immediately in the draft and offer inline confirmation |
| Confirmed | The builder identifies the measured span, value, and unit | Can govern the relevant shop output |
| Derived | Filler target computed from governing wall and cabinet widths | Inherit the status of all inputs and retain the calculation |

A ready-to-cut run requires its governing measurements, relevant obstruction clearances, material thickness, and supported hardware rules. An unrelated estimated wall can stay in the room. If “fifteen” and “fifty” are plausible or two sources disagree, surface the competing values beside the affected dimension. The builder can continue designing while that value is open.

## How the AI generates and revises cabinets

1. **Interpret intent.** Convert language into the target wall or run, ordered cabinet families, requested widths, alignment, style, and priorities. Distinguish hard constraints such as “keep the 18-inch drawer base” from preferences such as “as symmetrical as possible.” Resolve “this cabinet” from selection and “left” from the named wall elevation. If “center cabinet” could mean two objects, highlight those two and ask which one.
2. **Fit a layout.** A deterministic solver reserves wall intervals for fixed cabinets, openings, appliances, and corner footprints. Evaluate overlap at the correct height so a base can sit below a suitable window. Enumerate catalog choices for the remaining space, enforce filler minimums and the shop profile, then rank feasible layouts by requested order, alignment, storage preferences, and fewest changes to existing work. Use a stable tie-breaker so repeating a request produces a reproducible draft.
3. **Create editable instances.** Instantiate the chosen cabinets with stable IDs, local dimensions, front configuration, mounting height, and template version. Allow a continuous range of custom widths where the template supports it. One named piece per run can absorb remaining width. Wall and base runs can have separate rules. A failed fit returns the shortfall, the conflicting constraints, and specific feasible changes.
4. **Apply a bounded edit.** On a fresh project, populate the working draft automatically. On an existing project, target the selected cabinet, run, or room and show the difference before replacing existing work. Mark builder-edited fields as protected for subsequent AI revisions. When an instruction explicitly targets a protected value, show its old and proposed values and let the builder approve it. An accepted group of changes is one undoable action.

The pilot can draft multiple straight runs in the same room, including adjoining walls with an explicitly reserved corner. A corner unit becomes eligible for production once its construction template and shared-wall clearance tests have been verified. This allows a whole-room concept early and a clear manufacturing scope for each issued run.

## Technical design

```mermaid
flowchart TD
  P["Room photos"] --> R["Room observations"]
  B["Typed or transcribed brief"] --> R
  B --> I["Cabinet intent"]
  R --> G["Editable room geometry"]
  G --> F["Catalog and fit solver"]
  I --> F
  G --> V["Validate project changes"]
  F --> V
  M["Manual edits"] --> V
  V --> J["Project revision"]
  J --> D["Plan, elevation and 3D"]
  J --> C["Measurement and construction checks"]
  C --> O["Shop PDF and CSV"]
```

| Component | Implementation decision |
| --- | --- |
| Web editor | Next.js, React, and TypeScript. Use SVG for selectable, dimensioned 2D views and Three.js for simple 3D. Persist the same object selection across views. Keep drag, numeric editing, validation, and undo local. |
| Geometry and cabinet rules | A pure TypeScript package shared by the editor and export code. Store lengths as exact rational values in a canonical unit. Store image coordinates separately. Use floating point only for display geometry. Version face-frame, joinery, reveal, panel, and hardware rules. |
| AI and speech | A server-side adapter calls transcription, image interpretation, and cabinet-intent extraction. OpenAI’s Responses API accepts images, its transcription endpoint accepts completed recordings, and Structured Outputs supports a defined JSON schema. Pin the model configuration that passes the evaluation set. Validate dimensions, catalog references, permissions, and fit in application code. [Image inputs](https://developers.openai.com/api/docs/guides/images-vision) · [File transcription](https://developers.openai.com/api/docs/guides/speech-to-text) · [Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs) |
| Projects and media | In the pilot, IndexedDB holds the editable project and revision history, with portable project-file export/import. Use a dedicated Supabase backend for authenticated AI jobs and private project media. Scope storage access to the project owner and use expiring access for processing. Let the user retain reference photos and discard raw audio after transcription by default. Keep home images and transcripts out of routine application logs. [Supabase private buckets](https://supabase.com/docs/guides/storage/buckets/fundamentals) |
| Issued output | Derive parts from cabinet instances and versioned construction rules. Give each part a stable ID, quantity, stock, grain direction, finished dimensions, and any scribe allowance. Generate client drawings and shop PDFs/CSVs from an immutable revision. Keep a part’s calculation accessible from the drawing. |

### Domain and service contracts

| Record or operation | Minimum contract |
| --- | --- |
| Room and measurement | Connected wall IDs and corners, opening or obstacle ID, wall-relative position and height, length and unit, evidence reference, confirmation state, and the revision in which it changed. Keep original spoken or typed text for entered measurements. |
| Cabinet and run | Wall ID, local run origin, facing direction, cabinet/template ID, version, family, dimensions, mounting height, fronts and shelves, fillers, field protections, and shop-profile version. |
| AI request | Task type, request ID, base revision, selected object IDs, referenced media IDs, text or transcript, active catalog, and current constraints. Send only the project context relevant to the request. |
| AI proposal | Schema version, base revision, evidence references, proposed observations or operations, assumptions, unresolved questions, and scope. The server resolves references and validates the proposal. Only a user action can confirm a field measurement. |
| Apply and issue | Atomically apply validated commands to the matching base revision. Repeating a job ID or apply request is idempotent. If a manual edit occurs while AI is working, recompute the proposal against the latest revision and show the new diff. Preserve the earlier revision and any unissued changes. |

A resolved edit for the spoken instruction “Give this cabinet four drawers” can be this small. The fit and parts engines determine the new front and box dimensions.

```json
{
  "baseRevisionId": "pantry-r3",
  "scope": { "cabinetIds": ["B02"] },
  "operations": [
    { "type": "setDrawerCount", "cabinetId": "B02", "count": 4 }
  ]
}
```

Use one TypeScript workspace. Put the editor and API routes in `apps/web`, the shared geometry, fit, and parts code in `packages/planner-core`, and model adapters and response schemas in `packages/ai`. Keep repeatable acceptance cases under `fixtures/pantry`.

| Service entry point | Responsibility |
| --- | --- |
| `POST /api/media/uploads` | Authorize a private upload for a project and return a short-lived upload URL and a media ID. |
| `POST /api/transcriptions` | Accept a recording reference and return editable text. A combined capture job can invoke the same adapter internally. |
| `POST /api/design-jobs` | Accept a base revision and a task of `create_room`, `create_room_and_layout`, `generate_layout`, or `revise_layout`. Return a job ID immediately. |
| `GET /api/design-jobs/{id}` | Return progress, the partial room when available, the validated proposal, or a recoverable error. The editor applies each accepted proposal against the matching local revision. |

A combined job preserves the original revision while the builder previews the intermediate room. If the builder changes that room while cabinets are being fitted, revalidate the layout against the edited room before offering it. Retry an incomplete provider response once, then keep the usable draft and offer a targeted correction or manual edit.

## Build sequence

| Timing | Work to deliver | Milestone demonstration |
| --- | --- | --- |
| Weeks 1–2 | Create the project schema, exact-length parser, one wall editor, parameterized door and drawer base templates, and a filler rule. Connect live photo interpretation, recorded speech, and layout intent to this small catalog. | Run the pantry example with a real photo, once typed and once spoken. Open actual editable objects, change a drawer count, and show the filler update on remeasurement. Save and reopen. |
| Weeks 3–5 | Add camera/upload flows, optional additional views, transcript correction, room topology, evidence overlays, openings, and scale calibration. Implement scoped media access and idempotent AI jobs. | Create a room from an unfamiliar photo. Move a detected opening, confirm the controlling wall, and correct one misheard fraction without restarting. Verify a partial draft works with a single poorly lit photo. |
| Weeks 6–8 | Complete the run solver, base/upper/tall catalog, adjacent-run corner reservations, plain-language revisions, field protections, and visual diffs. Add linked plan, elevation, and 3D. | Generate a second layout from a brief, preserve a manually edited cabinet, and explain a deliberately infeasible request. Verify base and upper runs respect their own height ranges. |
| Weeks 9–12 | Implement the first production profile. Include inset slab and Shaker fronts, an applied back, measured plywood, and one verified side-mount slide. Build per-cabinet and material-grouped PDF/CSV exports, client views, revision recovery, and tablet parts review. | Match hand-calculated parts for the pantry and a drawer fixture. Assemble a test box and drawer. Confirm that changing 3/4 in sides to 23/32 in changes the bottom of a 24 in butt-jointed box from 22 1/2 in to 22 9/16 in. |
| Weeks 13–16 | Run Scribe House and two outside shops through real intake, design changes, and shop packets. Collect task time, corrections, failed fits, inference cost, and discrepancies. Fix the failures that affect issue-ready jobs. | Five makers attempt the same unaided tasks. Review the acceptance targets below and decide which additional room shapes, cabinet families, or hardware to qualify next. |

### Validation and release targets

Prepare 30 measured rooms with matching photos and human-labeled openings. Reserve 10 whole rooms for evaluation. Include clutter, mirrors, occlusion, multiple windows, and partial walls. Record the same briefs as text and speech, including noisy clips, inch fractions, feet-and-inches, metric units, and “about” measurements. Run at least 50 revision instructions against saved projects with known locks and expected changes.

| Test | Private-pilot target |
| --- | --- |
| Room capture | Correct wall count and connectivity on fully specified rectangular fixtures. On the held-out rooms, at least 90% precision and 90% recall for visible doors and windows attached to the correct wall. Count extra and missed openings separately. Every photo-only or assumed dimension stays visibly estimated. |
| Voice and layout | All confirmed test measurements round-trip exactly across units and reopen. A typed brief and a correctly transcribed equivalent produce the same required cabinet families, order, locked widths, and fit outcome. |
| Revisions and manufacturing | Zero silent changes to protected fields across the 50 edit fixtures. Infeasible requests identify the conflict. A stale or retried request cannot overwrite a newer design. Every issued PDF/CSV matches the same validated parts snapshot. |
| Builder usability | At least 4 of 5 makers go from photo and brief to a correct, verified three-cabinet packet in 10 minutes without coaching. At least 4 of 5 revise the wall and identify the affected filler in 60 seconds. |
| Responsiveness and cost | Target a first populated draft within 30 seconds at the 95th percentile for up to three photos and a one-minute recording, measured after upload. Track upload time separately, along with API cost per successful draft including retries. Direct dimension edits should redraw within 150 ms on the pilot laptop. |

### First implementation ticket

Build the pantry scenario as a complete round trip. Commit the example brief, a permission-cleared room photo, a matched voice recording, and the expected room, cabinet, and part fixtures. Implement the domain operations and fit checks before wiring in the model. End the ticket by executing both input paths against the live provider, editing the result by hand, and comparing the saved project with the expected dimensions. This produces a demo the shop can judge before the broader catalog is built.
