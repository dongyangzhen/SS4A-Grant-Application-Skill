---
name: ss4a-map
description: >-
  Produces SS4A (Safe Streets and Roads for All) grant application map
  deliverables and, for Implementation Grants, the "Location" narrative section.
  Use whenever the user asks to identify the applicant's jurisdiction boundary,
  delineate or describe a High-Injury Network (HIN), locate demonstration pilot
  sites or implementation project locations, or prepare the required map
  attachment (PDF plus spatial format) under Section E of the SS4A NOFO. Also
  triggers on "map our jurisdiction", "show the high injury network", "where
  should our project locations go", "write the Location section", or "check our
  map attachment for SS4A compliance". Always confirm whether the application is
  a Planning & Demonstration or Implementation Grant before proceeding, and check
  every map deliverable against the NOFO map requirements before considering it
  complete.
---

# SS4A Map Skill

Supports project mapping, jurisdiction/location identification, and
map-based documentation for an SS4A Planning & Demonstration or
Implementation Grant application, and drafts the "Location" section of the
application narrative.

---

## 1. What the NOFO requires (ground truth — do not deviate)

### 1.1 Map attachment (Section E.2 and E.3)
Every SS4A application (Planning & Demonstration **and** Implementation)
must submit a map that:

- Is provided in **both PDF and a spatial format** (Shapefile or .KML).
- Shows the **location of the applicant's jurisdiction**.
- **Highlights the roadway network under the applicant's jurisdiction**
  (i.e., the roads the applicant owns, maintains, or has safety
  responsibility for — not just an administrative boundary).

Additional requirements by grant type:

| Grant type | Additional map content required |
|---|---|
| Planning & Demonstration | If requesting **demonstration activity** funding, the map must also show the **locations of any proposed demonstration pilots, if known**. |
| Implementation | The map must show the jurisdiction's **High-Injury Network (HINW) or equivalent geospatial identification of higher-risk locations**, and the **potential locations (corridors/intersections) of the projects and strategies** to be implemented per the Action Plan. |

### 1.2 "Location" narrative section (Implementation Grant, Section E.3.b.2)
The Location section of the narrative must describe:

1. The jurisdiction's **location** (where it is, what it covers).
2. The jurisdiction's **High-Injury Network or equivalent** geospatial
   identification of higher-risk locations (i.e., reference the map).
3. **Potential locations** (corridors or intersections) of the projects and
   strategies planned, based on the Action Plan.

If exact project locations are not yet defined, the narrative must instead
identify **which geographic areas are under consideration** and **what
analysis will be used to make a final determination**. This is an accepted
substitute — do not treat "locations not yet finalized" as a gap if this
framing is present.

### 1.3 Definitions that govern map content (Section B)
- **High-Injury Network**: identifies the highest concentrations of motor
  vehicle related crashes resulting in serious injuries and fatalities
  within a given roadway network or jurisdiction.
- **Applicant's Jurisdiction(s)**: the U.S. Census tract(s) where the
  applicant operates or performs safety responsibilities. Multi-jurisdiction
  applications must include **all relevant Census tracts** for every
  covered jurisdiction. (This is the NOFO's own definition, provided for
  context — identifying or listing tract GEOIDs is not a deliverable of
  this skill; see Underserved Community skill.)
- **Rural**: jurisdictions outside an Urban Area (UA), or within a UA with
  population < 200,000 (2020 Census). Relevant when describing jurisdiction
  context, since rurality affects equity/priority considerations elsewhere
  in the application (handled by the Underserved Community skill, not this
  one — flag for cross-check only).

---

## 2. Workflow

### Step 0 — Confirm grant type (required before proceeding)
Before doing any other work, determine whether the application is for a
**Planning & Demonstration Grant** or an **Implementation Grant**. This
determines which map content items and which narrative sections apply
(see Section 1.1 and 1.2 above).

- If the user's request already states the grant type explicitly (e.g.,
  "our Implementation Grant application" or "Planning and Demonstration
  Grant"), proceed using that type — do not ask again.
- If the grant type is **not stated or is ambiguous** (e.g., the user just
  says "help us with our map" or "map our jurisdiction" without specifying),
  **stop and present an interactive question to the user** (e.g., via the
  available user-input/elicitation tool with selectable options — do not
  just describe the missing info in prose and wait for a free-text reply)
  asking which grant type applies before continuing to Step 1. Do not
  default to either type, and do not infer it from example language in
  this skill's own instructions.
- If the user is unsure which grant type they should be applying for, do
  not decide this for them — note that grant-type eligibility (e.g.,
  whether the applicant already has an Action Plan substantially similar
  to one meeting Table 1 components, as required for Implementation Grant
  eligibility per NOFO Section C.4) is outside this skill's scope, and
  suggest they confirm this first (e.g., via the eligibility-determination
  step of the overall workflow) before the map deliverable can be finalized.

Once the grant type is confirmed, apply it consistently for the rest of
this workflow:
- **Planning & Demonstration**: Steps 1–3 and 5 apply. Step 3 item 5 and 6
  are "N/A". Step 3 item 7 applies only if demonstration activities are
  included. **Skip Step 4 entirely** — Planning & Demonstration narratives
  do not include a separate "Location" section.
- **Implementation**: Steps 1–5 all apply, including Step 4.

The grant type confirmed here determines which Step 1b items are required
before the Step 1 gate can be cleared (e.g., HINW and project-location
inputs are only required for Implementation).

### Step 1 — Gather required inputs (required gate before proceeding to Step 2+)
Before building or validating any map deliverable, assemble the inputs
below. This step has two parts: items this skill can attempt to resolve
itself, and items that **must** come from the user.

**1a. Items this skill should attempt to resolve itself (do not ask the
user for these first):**
- General jurisdiction context needed to describe its location (state,
  region, entity type, general boundaries) — from public sources if not
  supplied.

**Out of scope — do not look up or report:** 2020 Census population
figures, poverty rates, Census tract lists, or other demographic/equity
statistics. These belong to the Fatality Analysis skill (population as the
fatality-rate denominator) and the Underserved Community skill (population,
poverty, and tract-level data), not this skill. Reporting these here risks
duplicating — and potentially conflicting with — the figures those skills
produce. If this context seems relevant to the user's request, note that it
will be addressed by those skills rather than supplying it here.

**1b. Items that must come from the user — stop and ask before proceeding
to Step 2:**
- A description or file defining the applicant's jurisdiction boundary,
  if not already obvious from the jurisdiction name (e.g., for
  multi-jurisdictional applications, the full list of member
  jurisdictions).
- Roadway ownership/maintenance data (which roads the applicant owns,
  maintains, or has safety responsibility for, vs. state/other-owned
  roads) — this is required for Step 3 item 4 (all grant types) and
  cannot be inferred or fabricated.
- Crash data or an existing High-Injury Network from an Action Plan, if
  the application is Implementation type (required for Step 3 item 5 and
  Step 4). Do not generate a HINW from scratch — this is the output of
  the Fatality Analysis skill; this skill only consumes it.
- For Implementation Grants: project/strategy location candidates from the
  Action Plan's prioritized list (Step 3 item 6, Step 4).
- For Planning & Demo: whether the application includes demonstration
  activities, and if so, proposed pilot locations if known (Step 3 item 7).

**Gate behavior:** Compile a list of any 1b items that remain unresolved.
If any 1b item is missing, **do not proceed to Step 2 (map deliverable) or
Step 4 (Location narrative)**. Instead:
- For each missing 1b item, present an **interactive question** to the
  user (via the available user-input/elicitation tool with selectable
  options or short-answer prompts), the same way Step 0 confirms grant
  type — do not simply list the missing items in prose and wait for a
  free-text reply. Group related items into a small number of questions
  (the elicitation tool typically supports up to ~3 per call) rather than
  asking one at a time across many turns.
- Each question should make clear which checklist rows (Step 3) and/or
  narrative sections (Step 4) it unblocks.
- While waiting on answers, you may still output a partial Step 3 checklist
  (marking blocked items as "Pending — input required" rather than "Fail",
  since "Fail" implies a deliverable was attempted and found
  non-compliant).
- Do not produce Step 2 map previews, Step 4 narrative drafts, or any
  output that would require fabricating placeholder locations, HINW
  descriptions, or roadway lists to fill the gaps. A preview built on
  fabricated layers is worse than no preview, per Section 3 pitfalls.

**If the user responds that a required 1b item genuinely does not exist
yet** (e.g., "we don't have a roadway ownership inventory" or "no Action
Plan / HINW exists"), this is a different outcome from "the user will
provide it later" and should be handled differently:
- This does **not** keep the gate open waiting for that item — there is
  nothing further to wait for.
- Instead, treat it as authorization to proceed to Step 2 in
  "specification" mode for that item: output a written specification of
  what the missing layer/data needs to contain and where the applicant
  could obtain it (per Step 2's GIS-export-specification approach), rather
  than a populated map layer.
- Mark the corresponding Step 3 checklist row as "Pending — specification
  provided, data collection required" (distinct from both "Pass/Fail" and
  the earlier "Pending — input required"), so it's clear the skill has
  done what it can and the remaining work is the applicant's data
  collection, not a re-ask of this skill.
- For Implementation Grants, if the missing item is the HINW or an Action
  Plan (Step 3 item 5, Step 4), do not produce a specification in its
  place — flag to the user that this is a likely **eligibility** gap (see
  NOFO Section C.4: Implementation Grants require an existing Action Plan)
  rather than something this skill can spec around, and suggest revisiting
  Step 0's grant-type confirmation.

**If the user confirms a required 1b item *does* exist but hasn't yet
supplied its actual content** (e.g., answering "yes, we have known pilot
locations" to a category question, without yet stating what those
locations are), this is a third outcome, distinct from both of the above:
- This does **not** count as "resolved" — a category confirmation is not
  the data itself, and proceeding to Step 2/4 at this point would still
  require fabricating the actual content to fill the gap.
- It also does **not** count as "doesn't exist" — do not route to the
  specification path, since a specification is meant for data that needs
  to be *collected*, not data that already exists and just needs to be
  *stated*.
- Instead, ask one focused follow-up question requesting the actual
  content (e.g., "please provide the pilot locations — as a description,
  an address/corridor name, or an upload"), offering a few input formats
  as options. Keep this to one follow-up round per item; if the user
  declines to provide it in that follow-up (e.g., picks "skip for now"),
  treat it at that point as "will provide later" and keep the
  corresponding 1b item open under the first gate-behavior branch above
  (list it, mark dependent checklist rows "Pending — input required") —
  do not loop indefinitely re-asking the same question.
- Once the actual content is supplied, extract only what the user provided
  — do not supplement, generalize, or infer additional locations/details
  beyond what was stated.

Once all required 1b items for the confirmed grant type (Step 0) are
either provided, resolved via the specification path above, or resolved
via the follow-up-content path above, proceed through Steps 2–5 normally.

### Step 2 — Build or validate the map deliverable
Determine what the user has and needs. Treat the jurisdiction boundary
layer and the roadway-ownership layer separately — they have different
data availability profiles and should not be lumped into one blanket
"this skill can't produce a real file" statement.

- **Jurisdiction boundary layer:**
  - Administrative boundaries for U.S. counties/parishes, cities, and
    similar jurisdictions are published as public GIS data (e.g., Census
    Bureau TIGER/Line shapefiles, state GIS clearinghouses). This is a
    *real, retrievable file*, not something that fundamentally requires
    the applicant's own GIS system.
  - Attempt to retrieve it via `web_search`/`web_fetch` against
    TIGER/Line, data.census.gov, or the relevant state GIS portal. If
    retrieval succeeds in the current environment, this layer is
    effectively **done** — note it as such in Step 3, rather than
    "Pending."
  - If retrieval fails, **distinguish why** before reporting status:
    - *Environment/tooling limitation* (the needed domain isn't reachable
      in this session, a fetch times out, etc.): say so explicitly, and
      note that in an environment with broader network access this layer
      is very likely obtainable directly — this is not a structural
      limitation of the skill or a gap the applicant needs to fill.
    - *Genuinely unavailable* (e.g., a non-standard or newly-formed
      jurisdiction with no published boundary): treat this the same as
      other Step 1 "doesn't exist" cases — output a specification instead.
  - Either way, do not conflate this layer's status with the roadway
    ownership layer below.

- **Roadway network / ownership layer:**
  - Unlike the boundary, this layer has **no single public source**:
    state DOT systems (e.g., LADOTD) publish the state highway network,
    but the applicant's *locally-owned/maintained* roads are typically not
    published anywhere searchable — they live in the applicant's own road
    inventory or public works records.
  - `web_search`/`web_fetch` can find the state-highway portion as
    reference context, but this is at best half the picture, and
    presenting "state highways found via search" as if it were the full
    roadway-ownership layer would misrepresent what's actually been
    established — flag any such partial results as reference only, not a
    substitute for the applicant's own inventory.
  - This layer's gap is a genuine data-collection task for the applicant
    regardless of environment/network access. Follow the Step 1
    specification-path handling for this item.

- **For the inline preview (either layer):** Use the Visualizer
  (diagram/mockup module) for a quick inline preview showing whatever
  layers are actually established (real boundary if retrieved, schematic
  placeholders only for genuinely-missing layers, clearly labeled as such)
  — useful for review before final GIS production. The applicant will
  still need a combined GIS export (Shapefile/.KML + PDF) for the final
  application package; if this skill retrieved a real boundary file, say
  so and explain it can be used as a starting layer in that export.

- **A map/GIS file already exists**: Review it (if provided as PDF or
  image) against the compliance checklist in Step 3. Identify missing
  layers (e.g., HINW shown but jurisdiction boundary missing, or roadway
  network not highlighted).

### Step 3 — Map compliance checklist
Before delivering any map output, confirm each applicable item. Use the
grant type confirmed in Step 0 to mark items as "N/A" where the "Applies
to" column does not match. If the Step 1 gate has unresolved 1b items,
mark the rows those items block as "Pending — input required" rather than
"Pass" or "Fail". If a 1b item was resolved via the specification path
(user confirmed the data doesn't exist), mark the corresponding row(s) as
"Pending — specification provided, data collection required". If the
boundary layer (item 3) was successfully retrieved as a real file in Step
2, mark it "Done — boundary file retrieved" rather than "Pending" — do not
default item 3 to the same status as item 4 just because both are
geographic layers; their data-availability profiles differ (see Step 2):

| # | Requirement | Applies to |
|---|---|---|
| 1 | PDF version provided | All |
| 2 | Spatial file (Shapefile or .KML) provided or specified | All |
| 3 | Jurisdiction boundary shown | All |
| 4 | Roadway network under applicant's ownership/safety responsibility highlighted (distinct from other roads) | All |
| 5 | High-Injury Network or equivalent shown | Implementation only |
| 6 | Candidate project/strategy locations (corridors/intersections) shown | Implementation only |
| 7 | Demonstration pilot locations shown, if known | Planning & Demo with demonstration activities |
| 8 | Map legend distinguishes all layers above | All |
| 9 | Map readable at print size (PDF), with title and date | All |

Report this checklist to the user as a pass/fail/"not applicable"/
"pending — input required"/"pending — specification provided"/
"done — boundary file retrieved" table for every output.

### Step 4 — Draft the "Location" narrative section (Implementation only — skip entirely for Planning & Demonstration, per Step 0)
Write a draft using this structure, sourced only from confirmed inputs:

1. **Jurisdiction description** — name, type of entity, general location
   (state, region). Do not include population figures here — population
   and demographic data are reported by the Fatality Analysis and
   Underserved Community skills, not this skill.
2. **High-Injury Network description** — narrative description that points
   to the map attachment; describe in general terms where the highest
   concentrations of fatal/serious-injury crashes are (e.g., "the HINW is
   concentrated along the [corridor names] corridor and at intersections
   with [arterial names]").
3. **Project/strategy locations** — list candidate corridors/intersections
   tied to the Action Plan's prioritized strategy list. If locations are not
   finalized, explicitly state: "Specific locations have not yet been
   finalized. The following areas are under consideration: [...]. Final
   site selection will be based on [analysis/criteria, e.g., updated crash
   data, engineering study results, community input]."

Keep this section concise — it is one part of a page-limited narrative
(2–3 pages for Planning & Demo; 12–14 pages for Implementation, Section
E.3.a).

### Step 5 — Output
- If the Step 1 gate is unresolved: output the list of missing 1b items
  (grouped by blocked checklist rows / narrative sections) and the partial
  Step 3 checklist with "Pending — input required" rows. Do not produce a
  map preview or Location narrative draft in this case.
- If the Step 1 gate is cleared: output the inline Visualizer map/diagram
  for review (see request_evaluation_checklist — this is a "show me a map"
  specification trigger), the completed Step 3 compliance checklist, and
  (Implementation only) the drafted Location narrative text (Step 4) as
  plain text the user can paste into their narrative document — do not
  create a separate file unless the user asks for one.

---

## 3. Common pitfalls

| Pitfall | Fix |
|---|---|
| Proceeding without confirming Planning & Demo vs. Implementation | Always confirm grant type first (Step 0) — do not infer it from this skill's own example phrasing or default to either type |
| Listing missing inputs in prose and waiting for free-text replies | Use an interactive question (selectable options/short prompts) for every Step 0 / Step 1b confirmation, not just Step 0 |
| Reporting 2020 Census population, poverty figures, or Census tract lists as part of this skill's deliverable | Out of scope for this skill — that data belongs to the Fatality Analysis and Underserved Community skills; don't duplicate or risk conflicting numbers |
| Treating "the user confirms this data doesn't exist" the same as "the user hasn't provided it yet" | The former resolves the gate via the specification path (Step 1) — output a spec/recommendation and mark the row "Pending — specification provided", don't keep asking |
| Treating "yes, this data exists" as if the gate is now cleared | A category confirmation ("yes we have pilot locations") isn't the content itself — ask one focused follow-up for the actual content before treating the item as resolved; don't route to the specification path either, since that's for data needing collection, not data needing to be stated |
| Producing a map preview or Location narrative before required inputs (roadway ownership, HINW, project locations) are gathered | Apply the Step 1 gate — list missing 1b items and stop; only proceed to Step 2/4 once cleared |
| Treating the administrative boundary as the "roadway network" layer | These are two separate required layers — boundary AND highlighted roadway network owned/maintained by the applicant |
| Marking the jurisdiction boundary layer "Pending — needs applicant's GIS system" by default | The boundary is public GIS data (TIGER/Line, state portals) and often retrievable as a real file in this session — attempt retrieval first; only fall back to "Pending" if retrieval fails, and say whether that's an environment limitation or genuine unavailability. Don't lump it with the roadway-ownership layer, which has no public source and is a genuine applicant data-collection task regardless of environment |
| Omitting candidate project locations because they aren't final | Use the NOFO's accepted fallback: describe areas under consideration + selection methodology |
| Generating a HINW from scratch | HINW must come from the Action Plan's safety analysis (Fatality Analysis skill) — this skill only displays/positions it |
| Forgetting the spatial-format (Shapefile/.KML) requirement | Always confirm both formats are addressed, even if only the PDF can be previewed inline |
