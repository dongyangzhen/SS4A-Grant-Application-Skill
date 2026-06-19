---
name: ss4a-underserved-community
description: >-
  Determines whether an FY 2026 SS4A applicant jurisdiction and, for
  Implementation Grants, the project area include Underserved Communities /
  Areas of Persistent Poverty (APP) as defined by the FY 2026 SS4A NOFO.
  Calculates the Merit Criterion #3 population percentage, produces the Key
  Information Table field answers for Valid Eval, and (for Implementation Grants)
  drafts Engagement and Collaboration narrative language. Use whenever the user
  asks about "underserved communities", "equity", "Areas of Persistent Poverty",
  "APP", "historically disadvantaged communities", the "Inclusion of Underserved
  Communities" field, Merit Criterion #3, or census tract qualification. Always
  begin with the intake step and use the NOFO's Underserved Community definition
  exactly; do not substitute a Justice40, HUD, or colloquial equity definition.
---

# SS4A Underserved Community Skill

Determines Underserved Community / Area of Persistent Poverty (APP) status
for an SS4A application, calculates the related population percentage, and
produces all downstream outputs needed for Valid Eval and the narrative —
using only the NOFO's eligibility logic and the data sources it specifies.

---

## 0. Interactive Intake (always do this first)

Before doing any research or calculation, ask the user the following
questions. Present them as short, tappable questions (one question at a
time, or grouped if the interface supports it) rather than a long form.
Do not proceed to Step 1 until the grant type is known — everything else
branches on this answer.

**Question 1 — Grant type (required, ask first):**
> "Which type of SS4A application is this for?"
- Planning Grant (developing/updating an Action Plan only)
- Planning + Demonstration Grant (Action Plan work plus demonstration activities)
- Implementation Grant

**Question 2 — Jurisdiction (required, all grant types):**
> "What is the applicant jurisdiction? (e.g., city, county, MPO region, or
> Tribal area name — or provide the census tract list if you already have it)"
- Free text / file upload (not a button question — accept any description)

**Question 3 — Project area (ask ONLY if Implementation Grant was selected
in Question 1):**
> "What is the project area for this Implementation Grant? Please describe
> the location(s) or provide the project-area census tract list. Note: this
> may be smaller than, and different from, the jurisdiction."
- Free text / file upload

**Question 4 — Territory/possession status (required, all grant types):**
> "Is the applicant located in a U.S. territory or possession (e.g., Puerto
> Rico, Guam, U.S. Virgin Islands, American Samoa, Commonwealth of the
> Northern Mariana Islands)?"
- Yes
- No
- Not sure / need to check

**Question 5 — Existing tract data (required, all grant types):**
> "Do you already have a list of 2020 Census tract GEOIDs for the
> jurisdiction (and project area, if applicable)?"
- Yes, I'll provide it
- No, please identify them from the jurisdiction description

**Question 6 — Narrative drafting (ask ONLY if Implementation Grant):**
> "Would you like a draft Engagement and Collaboration narrative paragraph
> on underserved-community investment?"
- Yes — and I can share funding-by-location info / rural status / existing
  engagement materials
- Yes — draft generally, I don't have funding-by-location detail yet
- No, just the designation tables and field answers

**Question 7 — Demonstration site context (ask ONLY if Planning +
Demonstration was selected):**
> "Do you have specific locations planned for the demonstration activities?
> (Optional — used only to add context, not a required field.)"
- Yes, I'll provide them
- No / not yet known

If any required answer is missing or the user skips a question, proceed
using the most conservative assumption (see Decision Logic, Step 2.5) and
clearly mark the resulting designation as "Preliminary."

---

## 1. What the NOFO requires (ground truth — do not deviate)

### 1.1 Definition (Section B)
**Areas of Persistent Poverty (APP)** are defined as:

1. Any **county** that has consistently had **≥20% of the population living
   in poverty during the 30-year period preceding November 15, 2021**, as
   measured by the 1990 and 2000 decennial census and the most recent annual
   Small Area Income and Poverty Estimates (SAIPE) from the Census Bureau; OR
2. Any **Census tract** with a **poverty rate ≥20%** as measured by the
   **2014–2018 5-year American Community Survey (ACS)**; OR
3. Any **territory or possession of the United States**.

**Underserved Community** uses the **same definition as APP** for purposes
of this NOFO. There is no separate, broader definition — do not apply HUD,
Justice40, or other federal equity definitions instead.

### 1.2 Where this feeds into the application

| Location in application | What's needed |
|---|---|
| Key Information Table — Planning & Demo (Table 2) | "Inclusion of Underserved Communities Census Tract(s)": whether the jurisdiction(s) covered are, or include, underserved communities |
| Key Information Table — Implementation (Table 4) | Two separate fields: "Inclusion of Underserved Communities in Jurisdiction(s)" AND "Inclusion of Underserved Communities in Project Area(s)" — these are distinct and must both be answered |
| Merit Criterion #3: Underserved Communities (Planning & Demo) | DOT calculates **the percentage of the jurisdiction's population residing in an Underserved Community Census tract**, using **2020 Census population data**. The narrative does **not** need to separately address this criterion — DOT computes it from nationally available data. This skill still calculates it so the applicant can verify DOT's number and consider whether jurisdiction boundaries should be adjusted/clarified. |
| Merit Criterion #4: Engagement and Collaboration (Implementation) | Narrative must address "ensures investment in preventing roadway fatalities and serious injuries in underserved communities including rural communities" — qualitative, not just the percentage |
| SRT Favorable Considerations (Section G.2.iv) | Higher **percentage of Implementation Grant funds spent in / providing safety benefits to** Census tracts designated as underserved communities is a favorable factor — this is about **where funds are spent**, distinct from where the jurisdiction is located |

### 1.3 Authoritative data source
DOT maintains a list of Areas of Persistent Poverty and Historically
Disadvantaged Communities (referenced as footnote 14 in the NOFO). This is
the **first source to check** — DOT has already pre-computed the qualifying
tract list. Use `web_fetch` / `web_search` for the current DOT/USDOT page
before attempting independent ACS/SAIPE calculations.

If the DOT list is unavailable or does not cover the needed geography, fall
back to:
- County-level: U.S. Census Bureau Small Area Income and Poverty Estimates
  (SAIPE), most recent annual release as of the 30-year window ending
  Nov 15, 2021.
- Tract-level: ACS 2014–2018 5-year estimates, poverty rate table (e.g.,
  S1701 or B17001), poverty rate ≥20%.
- Territory/possession status: American Samoa, Guam, Northern Mariana
  Islands, Puerto Rico, U.S. Virgin Islands qualify automatically under
  criterion 3.

---

## 2. Workflow

### Step 1 — Get the jurisdiction's (and project area's) Census tract list
Use the intake answers from Step 0:
- If the user provided a tract list (Question 5 = Yes), use it directly.
- Otherwise, identify the 2020 Census tracts intersecting the jurisdiction
  described in Question 2.
- **For Implementation Grants**, repeat this separately for the project area
  from Question 3 — jurisdiction-level and project-area-level census tract
  lists are tracked independently and may not overlap fully.

### Step 2 — Check the DOT pre-computed list first
1. `web_fetch`/`web_search` the DOT Areas of Persistent Poverty /
   Historically Disadvantaged Communities list page.
2. Cross-reference each Census tract GEOID (and county FIPS code) from
   Step 1 against this list.
3. Mark each tract as **Underserved (APP)** or **Not designated**, noting
   which criterion applies (county-level 30-yr poverty / tract-level ACS
   2014-2018 / territory status).

### Step 2.5 — Decision Logic
Apply this logic conservatively when determining Yes/No/Preliminary:
- If any qualifying tract is within the jurisdiction → **Yes** for
  jurisdiction inclusion.
- If any qualifying tract is within the project area → **Yes** for
  project-area inclusion (Implementation only).
- If the county itself qualifies as APP → **Yes** for the jurisdiction
  and for the project area located within that county, unless official
  mapping indicates otherwise.
- If Question 4 = Yes (territory/possession) → **Yes** automatically
  (criterion 3), regardless of poverty data.
- If data are incomplete or the user skipped intake questions →
  **Preliminary**, and explain exactly what must be confirmed before final
  submission.
- If no qualifying county, tract, or territory status is identified →
  **No** — do not add unsupported underserved-community narrative.

### Step 3 — Fall back to independent calculation only if needed
If a tract or county is not findable on the DOT list:
- Tract-level: pull ACS 2014-2018 5-year poverty rate for that tract.
  Apply the ≥20% threshold exactly — do not round in the applicant's favor
  (e.g., 19.6% does NOT qualify).
- County-level: pull SAIPE poverty rate history; the 30-year window ending
  Nov 15, 2021 spans roughly 1991/1992 through 2021. The NOFO specifically
  cites the **1990 and 2000 decennial census** plus the **most recent
  annual SAIPE** — use those anchor points if a full annual series isn't
  available, and state exactly which years' data were used.
- Document data vintage and source for every tract — required to defend
  eligibility claims if questioned.

### Step 4 — Calculate the population percentage (Merit Criterion #3)
For the jurisdiction (and, for Implementation Grants, separately for the
project area):

1. Sum **2020 Census population** of all tracts designated as Underserved
   Community.
2. Sum **2020 Census population** of all tracts in the jurisdiction (or
   project area).
3. Percentage = (Underserved tract population ÷ total population) × 100.

### Step 5 — Answer the Key Information Table fields
Based on grant type from Question 1:

- **Planning Grant** and **Planning + Demonstration Grant**: answer
  "Inclusion of Underserved Communities Census Tract(s)" (Table 2) →
  Yes/No + list of qualifying tracts.
- **Implementation Grant**: answer BOTH
  - "Inclusion of Underserved Communities in Jurisdiction(s)" (Table 4)
  - "Inclusion of Underserved Communities in Project Area(s)" (Table 4)
  → Yes/No + list for each, calculated independently. Do not assume they
  match.

### Step 6 — Draft equity-related narrative content (Implementation only,
and only if requested in Question 6)
For **Engagement and Collaboration** (Implementation), draft 2–4 sentences
per the NOFO's required components:

- Explicitly name which underserved Census tracts/areas are within the
  jurisdiction and/or project area (use Step 4/5 results — do not write
  generic "we serve diverse communities" language).
- If the user provided funding-by-location info (Question 6), state the
  percentage of Implementation Grant funds that will benefit underserved
  tracts, and flag this as a favorable SRT consideration.
- If the jurisdiction includes Rural areas (per the NOFO's Rural definition
  — outside a UA, or UA population < 200,000), note this explicitly, since
  "underserved urban and rural communities" is a stated SS4A priority and
  rural status is a separate favorable SRT consideration.
- Note any demographic analysis or stakeholder engagement specific to these
  communities **only if the user has provided it** — never fabricate
  engagement activities.

For **Planning** and **Planning + Demonstration**: the narrative does not
need to address this merit criterion. Keep any related language brief and
source-based, used only for project context if useful. If Question 7
(demonstration sites) was answered, note whether those sites fall within
underserved tracts as supplementary context only.

### Step 7 — Output
Produce all of the following, scoped to the grant type from Question 1:

- Tract-level table(s) with population and underserved designation
  (jurisdiction; and project area, for Implementation).
- Percentage calculation(s), clearly labeled "applicant-calculated
  estimate — DOT will calculate the official Merit Criterion #3 value from
  nationally available data" (Planning / Planning+Demo only; Implementation
  may note fund-allocation percentage instead, see Step 6).
- Key Information Table answer(s) (Step 5).
- Draft narrative paragraph(s), if requested (Step 6).
- A short flag list of any tracts where data was inconclusive or required
  the fallback calculation in Step 3, and any "Preliminary" determinations
  still requiring confirmation.

---

## 3. Output Templates

### 3.1 Standard Designation Table

**Underserved Community Designation.** Based on the FY 2026 SS4A NOFO
definition, [jurisdiction/project area] [does/does not/preliminarily
appears to] include an Underserved Community because [county/tract/
territory basis].

| Field | Determination | Basis | Source | Notes |
|---|---|---|---|---|
| Jurisdiction Includes Underserved Community | [Yes/No/Preliminary] | [basis] | [source] | [notes] |
| Project Area Includes Underserved Community | [Yes/No/Preliminary/N/A] | [basis] | [source] | Implementation only |
| Qualifying Census Tracts | [tracts] | [poverty rate/APP/territory] | [source] | [notes] |
| Qualifying County | [county] | [APP county basis] | [source] | [notes] |

**Compliance Note.** Use this designation only if the cited county or census
tract qualification is confirmed before Valid Eval submission.

### 3.2 Tract-Level Population Table (Step 4)

| Tract GEOID | County | 2020 Population | Underserved (Y/N) | Basis |
|---|---|---|---|---|
| ... | ... | ... | ... | County 30-yr poverty / Tract ACS 2014-18 / Territory |

Followed by: `Total population: X | Underserved population: Y | Percentage: Z%`

---

## 4. Common Pitfalls

| Pitfall | Fix |
|---|---|
| Using a broader/general "underserved" or "equity" definition (e.g., Justice40, EJScreen) | The NOFO defines Underserved Community = APP exactly; use only the three criteria in Section B |
| Conflating jurisdiction-level and project-area-level underserved status | Implementation Grants require **both**, calculated separately — project areas are typically smaller than the full jurisdiction |
| Rounding a 19.6% tract poverty rate up to "qualifies" | Threshold is ≥20% — apply exactly as stated; never round in the applicant's favor |
| Assuming DOT will use the applicant's self-calculated percentage | Merit Criterion #3 is calculated by DOT from nationally available data; the applicant's calculation is for internal QA/positioning only |
| Forgetting territories automatically qualify | Any U.S. territory or possession qualifies under criterion 3 regardless of poverty rate |
| Treating "Rural" and "Underserved Community" as the same thing | They are separate definitions/considerations in the NOFO — both matter, but do not merge them |
| Skipping the Interactive Intake and assuming grant type | Always run Step 0 first — the required output fields differ materially by grant type |

---

## 5. Quality Checks (run before finalizing)

- The census tract list is complete and matches the jurisdiction or project
  area map.
- The designation uses the NOFO APP/Underserved Community definition only.
- The designation is not based solely on minority population, age,
  disability, rurality, income level outside the APP definition, or general
  disadvantage.
- Jurisdiction-level and project-area-level fields are not confused
  (Implementation Grants).
- The same tract list is used consistently across Valid Eval, the map, the
  narrative, and supporting documents.
- Any "Preliminary" designation is resolved and explicitly flagged for
  confirmation before final submission.
