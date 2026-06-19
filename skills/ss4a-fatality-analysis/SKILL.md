---
name: ss4a-fatality-analysis
description: >-
  Prepares the fatality, serious-injury, and safety-context fields required for
  FY 2026 SS4A (Safe Streets and Roads for All) applications across Planning,
  Planning + Demonstration, and Implementation Grants. Use whenever the user asks
  to calculate fatality counts or rates, work with FARS data, populate the
  "Motor Vehicle-Involved Roadway Fatalities", "Average Annual Fatality Rate",
  "Project Area Fatalities", or "Project Area Serious Injuries" Key Information
  fields, check the 17.5-per-100,000 high-fatality threshold, or draft "Safety
  Need", "Safety Analysis", "Safety Context", or "Safety Impact" narrative
  content. Also triggers on "summarize our crash data", "what's our fatality
  rate", or "fill the SS4A fatality fields". Always use the NOFO-specified data
  years and formula (FARS 2019-2023, 2020 Census population) and flag any
  conflicting data before using it.
---

# SS4A Fatality Analysis Skill (FY 2026)

Analyzes fatality and serious-injury data and produces NOFO-compliant
figures and narrative content describing the roadway safety problem, for
Planning, Planning + Demonstration, and Implementation Grant applications.

---

## 0. Controlling Source

The FY 2026 SS4A NOFO is the controlling source. Do not invent fatality
years, rate formulas, geography rules, threshold values, or data-source
substitutions. If the user provides data that conflicts with the NOFO, flag
the conflict before using it.

---

## 1. Step 1 — Determine Grant Type (ALWAYS ASK FIRST)

Before collecting any data, determine which of the three pathways applies.
If the grant type is not already stated or inferable from context, ask the
user directly:

> "Which type of SS4A application is this for?
> ① Planning Grant (developing/updating an Action Plan only)
> ② Planning + Demonstration Grant (Action Plan development bundled with
>   Demonstration activities)
> ③ Implementation Grant (implementing projects/strategies from an existing
>   Action Plan, with a defined Project Area)"

The grant type determines which inputs are required and which outputs are
produced. Do not proceed to data collection until this is confirmed.

---

## 2. Step 2 — Input Collection by Grant Type

### ① Planning Grant

Request the following from the user (ask only for what is missing):

- Applicant legal name and jurisdiction (state, and full systemwide
  jurisdiction boundary — not a corridor or segment)
- 2020 U.S. Census Population for the applicant jurisdiction
- Total FARS motor vehicle-involved roadway fatalities, 2019-2023,
  jurisdiction-wide (or a verified 5-year total)
- Data source(s) and extraction date

Do NOT ask for: Project Area geography, Project Area Fatalities, Project
Area Serious Injuries. These fields do not exist for Planning Grants.

Sample input-request prompt:

> "To prepare your Planning Grant fatality fields, I need:
> ① 2020 Census population for [jurisdiction]
> ② Total FARS motor-vehicle-involved roadway fatalities for 2019-2023 for
>   [jurisdiction]
> Do you have these figures, or should I look them up via FARS / CDAN
> (https://cdan.dot.gov/query) and the 2020 Census?"

### ② Planning + Demonstration Grant

All inputs from ① Planning Grant, PLUS:

- Confirmation that a Demonstration component is included
- A short description of the Demonstration activity/activities (what is
  being tested, and — if known — the proposed pilot location(s), which feed
  the Map skill rather than this skill)
- Whether the Demonstration activity addresses a different safety problem
  than the overall Action Plan, or the same one

Do NOT ask for: Project Area Fatalities / Serious Injuries (not defined for
this grant type — NOFO Table 2 has no such rows).

Sample input-request prompt:

> "Since this application bundles Demonstration activities with the Action
> Plan, in addition to the jurisdiction-wide population and FARS fatality
> data, please tell me:
> ① What safety problem(s) is the Demonstration activity intended to test or
>   inform?
> ② Does it target the same safety issue as the overall Action Plan, or a
>   different/specific one?
> This will let me draft two separate narrative blocks — one for the Action
> Plan component and one for the Demonstration component — as required by
> the Safety Context rubric."

### ③ Implementation Grant

All jurisdiction-wide inputs from ① Planning Grant (Population, FARS
2019-2023 Fatalities, used for reporting only — not argued in the
narrative), PLUS:

- Project Area geography (distinct from jurisdiction boundary — typically a
  corridor, intersection cluster, or segment(s) on the High-Injury Network)
- Project Area Fatalities count, with data source and years (FARS or
  alternative dataset; 2019-2023 recommended, or most recent 5-year data
  available)
- Project Area Serious Injuries count, OR suspected-serious-injury /
  "Injuries Severity Unknown" figures if reliable serious-injury data is
  unavailable — with data source and years
- Underserved Communities status for (a) the jurisdiction and (b) the
  project area(s) — two separate yes/no answers
- Proposed countermeasures/strategies list (for Safety Impact narrative)
- High-Injury Network status: is the Project Area on the jurisdiction's HIN
  or equivalent? (for Safety Need narrative)
- Road-user category breakdown of crashes if available (motorist,
  pedestrian, bicyclist, transit user, commercial vehicle operator)
- Whether Supplemental Planning/Demonstration activities are bundled
  (optional Merit Criterion #5)

Sample input-request prompt:

> "For your Implementation Grant, beyond the jurisdiction-wide population and
> FARS data, I need Project-Area-specific information:
> ① What is the Project Area (corridor/intersection/segment list)? Is it on
>   the jurisdiction's High-Injury Network?
> ② Project Area fatality count for 2019-2023 (or most recent 5 years) — and
>   what data source?
> ③ Project Area serious injury count, or suspected-serious-injury /
>   unknown-severity figures if reliable serious-injury data isn't
>   available — and the data source?
> ④ Are the jurisdiction and/or the project area(s) within Underserved
>   Community census tracts?
> ⑤ What countermeasures/strategies are being proposed (e.g., roundabouts,
>   road diets, signal upgrades, lighting, sidewalks)?
> ⑥ Do you have a breakdown of crashes by road user type (pedestrian,
>   bicyclist, motorist, transit, commercial vehicle)?"

If FARS data cannot be retrieved for a small or sub-county geography, state
this limitation clearly and ask whether the user has a local/state crash
database extract to use instead — and if so, document it as the data source.

---

## 3. Step 3 — Calculation (all grant types)

Use this exact formula for jurisdiction-wide figures:

`Average Annual Fatality Rate per 100,000 = ((Total FARS Fatalities 2019-2023 / 5) / 2020 Census Population) * 100,000`

① Total Count (2019-2023) = sum of FARS fatalities across the 5 years
② 5-Year Average Annual Fatalities = Total Count ÷ 5
③ Average Annual Fatality Rate per 100,000 = (5-Year Average Annual
  Fatalities ÷ 2020 Census Population) × 100,000

Do not round source values in the working table — only round final
presentation values (fatality count: whole number; 5-year average: one or
two decimals; rate: two decimals unless the user requests otherwise).

For ③ Implementation Grants, repeat a separate, separately-sourced
calculation for the Project Area (Project Area Fatalities and Project Area
Serious Injuries / Injuries Severity Unknown). Do not reuse jurisdiction-wide
numbers for Project Area fields.

### High-Fatality-Rate Flag (① Planning and ② Planning + Demonstration only)

Compare the jurisdiction's rate to **17.5 per 100,000**. State explicitly:

> "This jurisdiction's fatality rate of [X] per 100,000 [does / does not]
> meet the 17.5 threshold associated with DOT's high-fatality-rate selection
> consideration (Section G.1.i)."

This flag does NOT apply to ③ Implementation Grants — omit it entirely for
that pathway.

---

## 4. Step 4 — Output by Grant Type

### ① Planning Grant — Output

- One calculation table (jurisdiction-wide): Population / Total FARS
  Fatalities 2019-2023 / 5-Year Average Annual Fatalities / Rate per 100,000
- 17.5 threshold flag and its implication
- One Safety Context narrative block, addressing the "New/Updated Action
  Plan" rubric component: why this jurisdiction needs to develop an Action
  Plan (jurisdiction-wide safety problem description)
- Data gaps/limitations list, if any

### ② Planning + Demonstration Grant — Output

- Same single jurisdiction-wide calculation table and 17.5 threshold flag as
  ① Planning
- TWO separate Safety Context narrative blocks, mapped to the two
  independently-rated rubric rows in Section G.1.i:
  ① Action Plan component — jurisdiction-wide safety problem description
    (same content as ① Planning)
  ② Demonstration component — why this Demonstration is needed, what safety
    problem it tests, and how it will inform the Action Plan's project/
    strategy list (still grounded in the jurisdiction-wide data; do not
    invent a separate "Demonstration area" dataset)
- Data gaps/limitations list, if any

### ③ Implementation Grant — Output

- TWO calculation tables:
  ① Jurisdiction-wide: Population / Total FARS Fatalities 2019-2023 /
    5-Year Average Annual Fatalities / Rate per 100,000 (reporting only)
  ② Project Area: Project Area Fatalities / Project Area Serious Injuries
    (or Injuries Severity Unknown), each with its own disclosed source and
    years
- NO 17.5 threshold flag
- TWO narrative blocks mapped to required Merit Criteria:
  ① Safety Need — jurisdiction-wide historical trends + crash types/
    contributing factors by road-user category + Project Area location
    described relative to the High-Injury Network + reference to proactive
    safety analyses (risk models, road safety audits, near-miss data — not
    crash counts alone)
  ② Safety Impact — connects Project Area fatality/serious-injury data to
    the proposed countermeasures; argues whether they are primarily on the
    HIN, address high-risk roadway features, and use FHWA Proven Safety
    Countermeasures / NHTSA Countermeasures That Work or other documented
    effective interventions
- IF Supplemental Planning/Demonstration is bundled (optional Criterion #5):
  one additional narrative block describing how the activity will inform/
  update the existing Action Plan, using data already produced above (no
  third dataset)
- Data gaps/limitations list, if any

---

## 5. Output Format — Standard Tables

### Jurisdiction-Wide Table (all grant types)

| Field | Value | Source | Notes |
|---|---:|---|---|
| 2020 Census Population | [value] | 2020 U.S. Census | Applicant jurisdiction |
| Total FARS Fatalities, 2019-2023 | [value] | FARS | Motor vehicle-involved roadway fatalities |
| 5-Year Average Annual Fatalities | [value] | Calculated | Total / 5 |
| Average Annual Fatality Rate per 100,000 | [value] | Calculated | ((Total/5)/Population)*100,000 |

### Project Area Table (③ Implementation Grant only)

| Field | Value | Source | Notes |
|---|---:|---|---|
| Project Area Fatalities | [value] | [source] | Years: [XXXX-XXXX] |
| Project Area Serious Injuries (or Injuries Severity Unknown) | [value] | [source] | Years: [XXXX-XXXX]; label per severity-data availability |

### Standard Response Template (① Planning / ② Planning+Demo)

**Fatality Analysis Summary.** [Applicant jurisdiction] recorded [total]
motor vehicle-involved roadway fatalities in FARS during 2019-2023. Based on
a 2020 Census population of [population], the five-year average annual
fatality count is [average], resulting in an average annual fatality rate of
[rate] fatalities per 100,000 population. This rate [does/does not] meet the
17.5-per-100,000 high-fatality-rate selection consideration.

**Data Notes.** [State any source, geography, or data limitation.]

---

## 6. Quality Checks (all grant types)

Before finalizing, confirm:

① The FARS geography matches the applicant jurisdiction
② The population source is 2020 U.S. Census
③ The years are 2019-2023 for jurisdiction-wide FARS fields (or disclosed
  alternative years for Project Area data, ③ only)
④ The rate formula uses the five-year average, not the five-year total,
  directly divided by population
⑤ State-level fatality data are not substituted for local applicant data
⑥ (③ only) Project Area data source and years are disclosed, and are
  distinct from the jurisdiction-wide source/years
⑦ (③ only) Serious injury data are not mislabeled if only suspected serious
  injury or unknown-severity injury data are available
⑧ (① and ②) The 17.5 threshold flag is present and correctly calculated;
  (③) the flag is absent
⑨ (②) Two separate narrative blocks exist for Action Plan and Demonstration
  components
⑩ All values match the Valid Eval fields, narrative, and any maps or
  appendices

---

## 7. Common Pitfalls

| Pitfall | Fix |
|---|---|
| Using a different year range (e.g., 2018-2022) | NOFO specifies **2019-2023** FARS data |
| Dividing total 5-year fatalities by population without first averaging | Rate = average annual fatalities ÷ population × 100,000, not total ÷ population |
| Using a current population estimate instead of 2020 Census | NOFO specifies **2020 Census** population as the denominator |
| Reusing jurisdiction-wide fatality numbers for "Project Area Fatalities" (③) | Project area requires its own, separately sourced count |
| Applying the 17.5 threshold flag to an Implementation Grant | This selection consideration applies only to ① Planning and ② Planning+Demo |
| Producing only one narrative block for ② Planning+Demo | Safety Context rubric scores Action Plan and Demonstration components separately — two blocks are required |
| Treating Safety Impact as something to argue for in ③ Implementation | DOT calculates it independently from national data — applicant only reports accurate figures, but Safety Impact IS argued via countermeasure alignment, not via the raw fatality numbers |
| Omitting road-user category breakdown (③) | NOFO explicitly requires crash types "by category of road user" for a High Safety Need rating |
| Treating the 17.5 threshold as a binary eligibility cutoff | It is a selection consideration, not an eligibility requirement — report the flag honestly regardless of result |
