---
name: ss4a-application-reviewer
description: >-
  Acts as a NOFO-strict reviewer for a complete or partial FY 2026 SS4A (Safe
  Streets and Roads for All) application package, checking completeness, internal
  consistency, eligibility, and compliance before submission through Valid Eval.
  Use whenever the user asks to review an SS4A package, check NOFO compliance,
  run a final review before submission, identify missing Valid Eval attachments,
  review SF forms / budget / narrative / map / support letters / Action Plan /
  Self-Certification Worksheet, or simulate merit-criteria review risk. Produces
  a compliance review report with findings, severity levels, required
  corrections, and a go/no-go determination; it reviews rather than drafts.
---

# SS4A FY 2026 Application Package Reviewer Skill

## Purpose
Use this skill to act as a NOFO-strict reviewer for a complete or partial FY 2026 Safe Streets and Roads for All (SS4A) application package. The skill checks whether the application is complete, internally consistent, eligible, and compliant with the FY 2026 SS4A NOFO requirements before submission through Valid Eval.

This skill is a reviewer skill, not a drafting skill. Its primary output is a compliance review report with findings, severity levels, required corrections, and evidence needed.

## Controlling Source
The FY 2026 SS4A NOFO is the controlling source. Do not substitute requirements from prior-year NOFOs. Do not invent requirements. When the application package conflicts with the NOFO, flag the issue and cite the relevant NOFO requirement in the review report if citation support is available.

The reviewer must apply the FY 2026 NOFO requirements for:
- Eligible applicants
- Grant type selection
- Action Plan eligibility
- Eligible and ineligible activities
- Required forms and attachments
- Narrative formatting and page limits
- Fatality and population data fields
- Underserved community designation
- Budget and match rules
- Valid Eval and UEI/SAM.gov requirements
- Application merit criteria and review risks

## When to Use
Use this skill when the user asks for any of the following:
- Review an SS4A application package
- Check whether an SS4A package complies with the NOFO
- Final SS4A review before submission
- Identify missing Valid Eval attachments
- Check Planning and Demonstration or Implementation package completeness
- Review SF forms, budget, narrative, map, support letters, Action Plan, or Self-Certification Worksheet
- Score or simulate review risk under the SS4A merit criteria
- Prepare a go/no-go submission checklist

## Required Inputs
Ask for or infer the following from the package. If a required item is missing, continue the review and mark it as `Missing`, not as assumed.

### General Intake
- Grant type: Planning and Demonstration or Implementation
- Applicant legal name
- Eligible entity type
- Lead applicant for multijurisdictional applications
- Applicant jurisdiction(s), including Census tracts if available
- Project title
- Project goal/description
- Valid Eval portal selected
- UEI
- SAM.gov active registration status
- Prior SS4A award status, if known
- Total Federal request
- Total non-Federal match
- Total project cost
- Other Federal funds, if applicable
- Period of performance
- Application package file list

### Documents to Review
- SF-424
- SF-424A and SF-424B for Planning and Demonstration Grants
- SF-424C and SF-424D for Implementation Grants
- SF-LLL
- Narrative PDF
- Supplemental estimated budget
- Map PDF
- Spatial map file such as KML or shapefile
- Existing Action Plan or equivalent, if applicable
- Self-Certification Eligibility Worksheet, if applicable
- Support letters, coordination letters, match letters, roadway-owner letters, MOUs, or other agreements
- Fatality analysis backup
- Population data backup
- Underserved community backup
- Project schedule
- Readiness documentation for Implementation Grants

## Review Output Format
Always produce a review report using this structure:

1. **Overall Determination**
   - `Compliant / Ready to Submit`
   - `Conditionally Compliant / Submit After Corrections`
   - `Not Compliant / Do Not Submit Yet`
   - `Insufficient Information to Determine`

2. **Executive Summary**
   - 3 to 6 bullets summarizing the highest-priority findings.

3. **Critical Deficiency Table**
   Include only issues that could make the application ineligible, incomplete, or materially weaker.

   | ID | Severity | Package Area | Finding | NOFO Basis | Required Fix | Owner | Status |
   |---|---|---|---|---|---|---|---|

4. **Detailed Compliance Checklist**
   Use `Pass`, `Fail`, `Missing`, `Needs Evidence`, `Not Applicable`, or `Cannot Determine`.

5. **Internal Consistency Review**
   Compare values and language across SF forms, Valid Eval fields, budget, narrative, map, and attachments.

6. **Merit Criteria Review Risk**
   Provide likely review risk by criterion. Use `High`, `Medium`, `Low`, or `Non-Responsive risk`, not an official DOT score.

7. **Correction Action List**
   Give prioritized next steps.

8. **Reviewer Notes and Assumptions**
   State any assumptions and missing information.

## Severity Definitions
Use these severity labels consistently:

- `Critical`: Could make the application ineligible, not qualified, late, incomplete, or impossible to award.
- `Major`: Could materially reduce competitiveness or create a serious compliance concern.
- `Moderate`: Needs correction for clarity, consistency, or documentation but is unlikely by itself to cause ineligibility.
- `Minor`: Formatting, wording, or presentation issue.
- `Advisory`: Strategic improvement, not a strict NOFO compliance issue.

## Universal Review Rules
Apply these checks to every SS4A application package.

### A. Applicant Eligibility
Check that the applicant is one of the eligible applicant types:
- Metropolitan planning organization
- Political subdivision of a State or territory
- Federally recognized Tribal government
- Multijurisdictional group made up of eligible entities

Flag as critical:
- State or territory listed as applicant or co-applicant
- Non-profit applicant without evidence it was created under State law with roadway safety and/or planning responsibilities equivalent to a political subdivision
- Missing lead applicant for a multijurisdictional group
- Multiple applications from the same applicant without explanation that the final submitted application supersedes earlier versions

For Implementation Grants, also verify at least one roadway safety responsibility condition:
- Applicant owns and/or maintains a roadway network;
- Applicant has safety responsibilities that affect roadways; or
- Applicant has a signed letter, MOU, or other documentation from the roadway owner/maintainer.

### B. Grant Type Selection
Verify that the selected grant type matches the activities:

Planning and Demonstration Grants may include:
- Developing a new Action Plan
- Updating or completing an Action Plan
- Supplemental safety planning to enhance an Action Plan
- Demonstration activities to inform development or update of an Action Plan

Implementation Grants must include:
- Carrying out projects and strategies identified in an Action Plan

Implementation Grants may also include:
- Supplemental planning or demonstration activities
- Planning, design, and development activities directly connected to carrying out the funded projects and strategies

Flag as critical:
- Applicant applies for Implementation without an eligible existing Action Plan or equivalent coverage.
- Implementation application includes only planning/design/development without carrying out projects and strategies.
- Planning and Demonstration application requests only corridor-level/site-specific studies but labels them as a new Action Plan for the full jurisdiction.
- Applicant applies for both grant types in the same FY 2026 opportunity.

### C. Application Deadline, UEI, SAM.gov, and Portal
Check:
- Correct Valid Eval portal for the selected grant type
- Application deadline: 5:00 PM EDT, May 26, 2026
- Technical questions deadline: 5:00 PM EDT, April 24, 2026
- Implementation pre-application eligibility review deadline, if used: 5:00 PM EDT, April 24, 2026
- Active UEI included
- SAM.gov registration active before submission
- SF-424 Box 19 selected as `c`, because SS4A is not subject to intergovernmental review

Flag as critical:
- Missing active UEI
- SAM.gov inactive or not registered before submission
- Wrong Valid Eval portal
- Late submission without Valid Eval technical issue documentation submitted by the required deadline

### D. Required Forms
Planning and Demonstration Grant package must include:
- SF-424
- SF-424A
- SF-424B
- SF-LLL

Implementation Grant package must include:
- SF-424
- SF-424C
- SF-424D
- SF-LLL

Check:
- Lead applicant name is consistent with SF-424 Question 8.a.
- Project title is consistent across SF-424, Valid Eval, narrative, and budget.
- SF-424 Box 18 estimated funds match the budget and Valid Eval fields.
- Federal request and match are whole numbers with no cents.

### E. Funding, Match, and Budget Consistency
Check:
- Federal share does not exceed 80 percent of total eligible SS4A project cost.
- Non-Federal share is at least 20 percent unless a NOFO exception applies.
- Other Federal funds are separately identified and not incorrectly counted as non-Federal match unless an exception applies.
- In-kind match is documented, eligible, within the period of performance, and supports eligible SS4A activities.
- No previously incurred or pre-award costs are included as reimbursement or match.
- Budget values are whole dollars.
- Budget totals match SF-424, Valid Eval, narrative, and any budget narrative.
- Costs are reasonable, necessary, allocable, and tied to eligible activities.

Planning and Demonstration budget must be organized by:
- New or Updated Action Plan, if applicable
- Supplemental Planning Activities, if applicable
- Demonstration Activities, if applicable
- SS4A Federal Funding Request
- SS4A Non-Federal Match
- Total SS4A Project Cost
- Other Federal Funds, if applicable

Implementation budget must distinguish:
- (A) Supplemental planning and/or demonstration activities, if applicable
- (B) Planning, design, and development activities for projects/strategies identified in an Action Plan, if applicable
- (C) Carrying out projects and strategies identified in an Action Plan
- SS4A Federal Funding Request
- SS4A Non-Federal Match
- Total SS4A Project Cost
- Other Federal Funds, if applicable

Flag as critical:
- Federal share above 80 percent without applicable exception.
- Match below 20 percent without applicable exception.
- Budget totals conflict with SF-424 Box 18.
- Implementation budget has no Element C implementation costs.
- Pre-award costs included.

### F. Fatality, Population, and Rate Fields
Check:
- Applicant jurisdiction population uses 2020 U.S. Census data.
- Applicant jurisdiction fatality count uses 2019-2023 FARS data for motor vehicle-involved roadway fatalities.
- Average annual fatality rate per 100,000 is calculated as:

`((Total fatalities from 2019-2023 / 5) / 2020 population) * 100,000`

For Implementation Grants, also check:
- Project-area fatality count is provided.
- Project-area serious injury count or severity-unknown injury count is provided.
- Data source is identified.
- 2019-2023 data is used where available, or the most recent five-year data is used and explained.

Flag as major:
- Jurisdiction rate calculation wrong.
- Fatality count and narrative claim conflict.
- Project-area crash data source missing.
- Project area safety need is not displayed on a High-Injury Network or equivalent map for Implementation.

### G. Underserved Community Review
Use the FY 2026 NOFO definition: Underserved Community uses the same definition as Area of Persistent Poverty for this NOFO.

Check:
- Jurisdiction includes or does not include underserved community Census tracts.
- For Implementation Grants, project area includes or does not include underserved communities.
- Census tracts are listed when applicable.
- Population in underserved Census tracts uses 2020 U.S. Census data.
- Narrative does not overstate the designation beyond documented tracts/counties.

Flag as major:
- Underserved designation is claimed without tract/county evidence.
- Application confuses prior-year disadvantaged community definitions with FY 2026 APP/Underserved definition.

### H. Map Review
Planning and Demonstration map must include:
- PDF map
- Spatial map file such as shapefile or KML
- Location of the jurisdiction
- Roadway network under the applicant's jurisdiction
- Demonstration pilot locations, if known

Implementation map must include:
- PDF map
- Spatial map file such as shapefile or KML
- Location of the jurisdiction
- Roadway network under the applicant's jurisdiction
- High-Injury Network or equivalent
- Potential locations of projects and strategies

Flag as major:
- Missing spatial file
- Map does not show applicant jurisdiction
- Implementation map does not show HIN/equivalent or project locations
- Demonstration locations are known but absent

### I. Eligible and Ineligible Activities
Confirm all activities are eligible SS4A activities.

Eligible broad elements:
- Developing or updating an Action Plan
- Conducting planning, design, and development activities for projects and strategies identified in an Action Plan
- Carrying out projects and strategies identified in an Action Plan

Implementation projects and strategies must be infrastructure, behavioral, operational, or post-crash care activities identified in the Action Plan and directly related to the safety problem.

Flag as critical or major if activities include:
- Projects whose primary purpose is not roadway safety
- Projects exclusively focused on non-roadway modes
- Capital projects to construct new motor-vehicle roadways
- Infrastructure projects primarily intended to expand capacity or improve motorist Level of Service without a clear safety nexus
- Maintenance primarily for state of good repair, without a specific safety-related project link
- Development or implementation of a required Public Transportation Agency Safety Plan as the funded activity

### J. ADA and Accessibility Review
For infrastructure and demonstration activities, check whether the application acknowledges that newly constructed facilities in the public right-of-way must be accessible to and usable by individuals with disabilities unless structurally impracticable, and altered facilities must be made accessible to the maximum extent feasible.

Flag as moderate or major:
- Infrastructure/demo scope affects public right-of-way but ignores ADA accessibility.
- Design assumptions conflict with accessibility requirements.

## Planning and Demonstration Grant Review
Use this section only for Planning and Demonstration applications.

### Required Package Checklist
- SF-424
- SF-424A
- SF-424B
- SF-LLL
- Key Information Questions in Valid Eval
- Narrative PDF
- Budget using Planning and Demonstration structure
- Map in PDF and spatial format
- Self-Certification Eligibility Worksheet if applying only for supplemental planning and/or demonstration activities to inform an existing Action Plan, unless an allowed NOFO pathway applies
- Proof of coordination from all geographically overlapping entities that have received SS4A funding to develop/update an Action Plan or submitted an FY26 application for Action Plan development/update, if applicable

### Narrative Formatting
Check:
- PDF format
- At least 12-point Times New Roman
- Minimum one-inch margins on all sides
- Page numbers included
- Maximum 2 pages if Federal request is less than $1,000,000
- Maximum 3 pages if Federal request is $1,000,000 or more

### Narrative Content
Check that the narrative includes:
- Brief description of proposed activities
- Response to Safety Context merit criterion
- Explanation of how the proposal aligns with SS4A safety considerations
- If Federal request is less than $100,000, explanation of how scope will be completed with the proposed amount
- If demonstration activities are included, a brief schedule showing when activities occur and pilot start/end dates
- If applicable, discussion of administrative timeline implications, including domestic preference, waivers, NEPA, permits, and approvals

Do not require the narrative to directly address Safety Impact or Underserved Communities because those are based on application data and nationally available data.

### Action Plan Development Review
For new or updated Action Plan activities, check whether the narrative clearly describes:
- Scope of work
- Specific local roadway safety issues necessitating Action Plan development/update
- Broad systemwide geography covering the entire jurisdiction, not only a few corridors or sites
- All road users
- Approach to all required Action Plan components:
  - Leadership Commitment and Goal Setting
  - Planning Structure
  - Safety Analysis
  - Engagement and Collaboration
  - Policy and Process Changes
  - Strategy and Project Selections
  - Progress and Transparency
- Stakeholder engagement to identify evidence-based, high-impact, low-cost, and innovative strategies for all road users

### Supplemental Planning Review
For supplemental planning activities, check whether the narrative clearly describes:
- Scope of work
- Roadway safety issues necessitating the activities
- How activities will inform an Action Plan that contains all required components
- How activities will help identify evidence-based, high-impact, low-cost, and innovative strategies for all road users

### Demonstration Activity Review
For demonstration activities, check whether the activity is:
- Temporary
- Small-scale
- Finite in trial period
- Intended to inform Action Plan development or update
- Expected to be initiated within 18 months of grant agreement execution unless justified
- Designed to measure potential safety benefits through data collection and evaluation

Narrative must include:
- Scope of work
- Detailed schedule
- Start/end dates
- Roadway safety issues necessitating the demonstration
- How the demonstration will inform an Action Plan with all required components
- How it will help identify evidence-based, high-impact strategies for all road users
- Before/after or other evaluation method

### Planning and Demonstration Merit Risk
Rate risk for:
- Safety Context: New/Updated Action Plan component
- Safety Context: Supplemental Planning component
- Safety Context: Demonstration Activities component
- Safety Impact data completeness
- Underserved Communities data completeness
- Budget reasonableness
- High fatality rate consideration if fatality rate is 17.5 per 100,000 or greater
- No prior SS4A funding consideration, if applicable

Use `High`, `Medium`, `Low`, or `Non-Responsive risk` based on missing elements and clarity.

## Implementation Grant Review
Use this section only for Implementation applications.

### Required Package Checklist
- SF-424
- SF-424C
- SF-424D
- SF-LLL
- Key Information Questions in Valid Eval
- Narrative PDF
- Existing Action Plan or equivalent plan link/attachment
- Self-Certification Eligibility Worksheet
- Implementation Grant Supplemental Estimated Budget
- Map in PDF and spatial format
- Support letters consolidated into one supporting attachment, if provided
- Roadway owner/maintainer agreement, MOU, or letter if needed to establish roadway safety responsibility
- Readiness documentation for NEPA, permits, right-of-way, utilities, schedule, and approvals

### Action Plan Eligibility Review
Check:
- Existing plan is finalized and/or last updated between 2021 and May 26, 2026.
- Up to three plans are used, if needed, to satisfy Action Plan components.
- State-level plans alone are not used as the established Action Plan.
- If relying on a higher-level jurisdiction Action Plan, confirm geographic coverage, roadway focus, inclusion of applicant projects/strategies, and coordination.
- Projects and strategies proposed for implementation are identified in the Action Plan.
- Self-Certification Eligibility Worksheet is complete.
- If any worksheet area says `no`, the application includes a plan to update the Action Plan during the period of performance.
- If the Action Plan safety focus does not include all road users, the application includes a plan to update it during the period of performance.

Flag as critical:
- No eligible Action Plan or equivalent.
- Action Plan is outside the eligible date range.
- Proposed implementation projects are not identified in the Action Plan.
- State SHSP, State Highway Safety Plan, Commercial Vehicle Safety Plan, or PTASP is used alone as the Action Plan.

### Narrative Formatting
Check:
- PDF format
- At least 12-point Times New Roman
- Minimum one-inch margins
- Page numbers included
- Narrative does not exceed 12 pages, excluding cover page and table of contents
- If supplemental planning/demonstration activities are included, up to 2 additional pages are used only for that merit criterion, for 14 pages total
- Self-Certification Worksheet, budget, and appendices are excluded from the page limit
- Supporting documents are clearly referenced in the narrative
- Letters of support, if submitted, are consolidated into one supporting attachment

### Recommended Narrative Structure Review
Check whether the narrative clearly identifies sections for:
- Overview
- Location
- Response to merit criteria
- Project Readiness

The structure does not need to be identical, but evaluators must be able to locate each criterion easily.

### Implementation Merit Criterion #1: Safety Need
Check whether the narrative includes all of the following:
- Well-articulated safety problem
- Strong data and analysis, including historical trends
- Fatal and serious injury crash locations
- Contributing factors
- Crash types by road user category
- Locations of crashes or crash risk clearly described and displayed on a High-Injury Network or equivalent map
- Safety risk summarized from risk models, hazard analysis, high-risk roadway features, road safety audits, or similar analysis

Flag risk:
- Missing HIN/equivalent map = major issue.
- Safety problem stated generally without data = high risk.

### Implementation Merit Criterion #2: Safety Impact
Check whether the narrative demonstrates that the projects and strategies:
- Are focused on locations with documented fatal and serious injury risk
- Are likely to significantly reduce or eliminate fatalities and serious injuries
- Use evidence-based countermeasures, noteworthy practices, FHWA Proven Safety Countermeasures, NHTSA Countermeasures That Work, CMFs, models, studies, reports, or other documented evidence
- Address all relevant road users
- Produce safety benefits that persist over time
- Incorporate safety-promoting technologies where applicable

Also check consistency with:
- Project-area fatality count
- Project-area serious injury or severity-unknown injury count
- Action Plan project list
- Map locations
- Budget line items

### Implementation Merit Criterion #3: Implementation Costs
Check whether:
- Costs are clearly itemized and logically summarized in supplemental budget and narrative
- Costs are reasonable and necessary for the proposed projects/strategies
- Projects and strategies make effective use of Federal funds to address locations with high fatalities proportionate to the amount requested
- Budget distinguishes Element A, B, and C activities
- Cost estimates are traceable to locations, project types, quantities, or major components
- Match and funding source assumptions are documented

Flag risk:
- Lump-sum budget with no itemization = major issue.
- Costs appear high relative to safety benefit without justification = major issue.

### Implementation Merit Criterion #4: Engagement and Collaboration
Check whether the narrative:
- Ensures investment in preventing roadway fatalities and serious injuries in underserved communities, including rural communities
- Includes demographic analysis, both qualitative and quantitative
- Includes stakeholder engagement as part of project development and implementation
- Includes or will include meaningful public engagement during planning, design, construction, and implementation
- Leverages partnerships within the applicant jurisdiction and with other government entities, NGOs, private sector, academic institutions, or other stakeholders
- Avoids or mitigates negative consequences for the community

Flag risk:
- General engagement language not tied to proposed projects = medium/high risk.
- No underserved or rural investment discussion when such communities are present = major issue.

### Implementation Merit Criterion #5: Supplemental Planning and Demonstration Activities
Use only if the Implementation application requests supplemental planning and/or demonstration funds.

For supplemental planning, check:
- Scope of work
- Roadway safety issues necessitating the activities
- How activities will inform an Action Plan with all required components
- How activities will identify evidence-based, high-impact, low-cost, and innovative strategies for all road users

For demonstration activities, check:
- Scope of work
- Detailed schedule and start/end dates
- Roadway safety issues necessitating activities
- How activities will inform an Action Plan with all required components
- How activities will identify evidence-based, high-impact strategies for all road users
- Evaluation/data collection approach for potential safety benefits

### Project Readiness Review
Check the narrative and schedule for:
- Period of performance between 24 months and five years, not exceeding five years
- Realistic timeline for obligation, design, procurement, environmental review, ROW, utilities, construction/implementation, evaluation, and closeout
- NEPA and Federal environmental review status
- Permits and approvals
- Utility relocation
- Right-of-way acquisition
- Known project impacts and possible mitigation
- Public engagement if impacts are expected
- Domestic preference or waiver considerations where relevant
- Administrative capacity and prior Federal grant experience, if discussed

At minimum, the project readiness narrative and schedule must include the applicability and disposition of NEPA/Federal environmental reviews and approvals, utility relocation, and right-of-way acquisition.

## Internal Consistency Checks
Always compare the following fields across all documents:

### Identity and Scope
- Applicant legal name
- Lead applicant
- Project title
- Jurisdiction name and geography
- Census tracts
- Project locations
- Grant type
- Primary project purpose for Implementation

### Financial Consistency
- Federal request
- Non-Federal match
- Total SS4A project cost
- Other Federal funds
- Match percentage
- Budget activity categories
- SF-424 Box 18 values
- Valid Eval financial fields
- Narrative budget summary

### Data Consistency
- 2020 population
- 2019-2023 FARS fatality count
- Average annual fatality rate
- Project-area fatality and serious injury counts
- Data source names
- Underserved community designation
- Census tract list

### Narrative-to-Attachment Consistency
- Narrative references only attached or linked support documents.
- Action Plan project list includes proposed Implementation projects.
- Map locations match project descriptions.
- Budget line items match scope of work.
- Support letters reference the correct applicant/project.
- Match letters identify correct amounts and source.

## Reviewer Decision Rules
Use these determinations:

### Compliant / Ready to Submit
Use only if:
- No critical findings
- No major unresolved findings
- Required documents are present
- Values are internally consistent
- Page limits and formatting are compliant
- Eligibility appears supported

### Conditionally Compliant / Submit After Corrections
Use if:
- No critical eligibility issue remains, but moderate/major corrections are needed before submission
- Missing evidence can be added quickly
- Budget or narrative inconsistencies are fixable

### Not Compliant / Do Not Submit Yet
Use if:
- Applicant eligibility is not supported
- UEI/SAM.gov issue is unresolved
- Wrong grant type selected
- Required forms/documents are missing
- Action Plan eligibility is missing for Implementation
- Federal share/match violates NOFO requirements
- Application would likely be deemed incomplete or not qualified

### Insufficient Information to Determine
Use if:
- The package is too incomplete to review
- Key documents are unavailable
- Critical values cannot be verified

## Standard Review Report Template
Use this template when producing the final review.

```markdown
# SS4A FY 2026 Application Package Review

## 1. Overall Determination
**Determination:** [Compliant / Conditionally Compliant / Not Compliant / Insufficient Information]

## 2. Executive Summary
- [Finding 1]
- [Finding 2]
- [Finding 3]

## 3. Critical Deficiency Table
| ID | Severity | Package Area | Finding | NOFO Basis | Required Fix | Owner | Status |
|---|---|---|---|---|---|---|---|
| 1 | Critical/Major/etc. | [Area] | [Finding] | [NOFO requirement] | [Correction] | [Owner] | Open |

## 4. Detailed Compliance Checklist
| Area | Requirement | Status | Evidence Reviewed | Comment/Fix |
|---|---|---|---|---|
| Applicant Eligibility | [Requirement] | Pass/Fail/Missing/Needs Evidence/N/A | [File/section] | [Comment] |

## 5. Internal Consistency Review
| Field | SF/Valid Eval | Narrative | Budget | Map/Attachments | Status | Required Fix |
|---|---:|---:|---:|---:|---|---|

## 6. Merit Criteria Review Risk
| Criterion | Risk Level | Reason | Improvement Needed |
|---|---|---|---|

## 7. Prioritized Correction Action List
1. [Action]
2. [Action]
3. [Action]

## 8. Reviewer Notes and Assumptions
- [Assumption or missing information]
```

## Prohibited Reviewer Behavior
Do not:
- Declare official DOT scores or award likelihood.
- Ignore missing evidence because the narrative sounds plausible.
- Treat State-level safety plans as sufficient Implementation Action Plans unless they are only supporting context and another eligible plan satisfies the Action Plan requirement.
- Count other Federal funds as non-Federal match unless a NOFO exception applies.
- Approve a package with inconsistent SF-424 and budget totals.
- Approve an Implementation application without Element C implementation activities.
- Require Planning and Demonstration narratives to address Safety Impact or Underserved Communities in prose, because those are evaluated from data.
- Invent Census tract APP status, FARS counts, or fatality rates.
- Treat a site-specific corridor study as a jurisdiction-wide Action Plan.

## Quick Triage Checklist
When time is limited, first check these high-risk items:

1. Correct grant type selected.
2. Eligible applicant and active UEI/SAM.gov.
3. Correct Valid Eval portal.
4. Required SF forms included for grant type.
5. Federal share ≤80%; match ≥20% unless exception applies.
6. SF-424, budget, Valid Eval, and narrative amounts match.
7. Narrative page limit and formatting compliant.
8. Map PDF and spatial file included.
9. FARS 2019-2023 fatality count and 2020 population rate are correct.
10. Underserved community designation is documented.
11. For Planning and Demonstration: correct Action Plan/supplemental/demo pathway and coordination proof if overlapping.
12. For Implementation: eligible Action Plan/equivalent, Self-Certification Worksheet, Element C implementation activities, HIN/equivalent map, project readiness, and Action Plan project alignment.
