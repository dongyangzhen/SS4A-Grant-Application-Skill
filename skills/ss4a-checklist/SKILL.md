---
name: ss4a-checklist
description: >
  Check submission readiness for FY 2026 Safe Streets and Roads for All (SS4A)
  applications, including UEI/SAM.gov status, Valid Eval access and fields,
  standard forms, narrative, budget, maps, self-certification worksheet,
  attachments, supporting documents, and final QA consistency.
---

# SS4A Checklist Skill

## Purpose

Use this skill to review whether an SS4A application package is ready for submission. The skill checks completeness, consistency, and submission risk across the full package.

This is a standalone submission-readiness skill. It does not replace the Budget Skill, Narrative Skill, or Map/GIS Skill. When it finds a budget, narrative, or map problem that needs deeper work, route that item to the corresponding specialized skill.

## When to Use

Use this skill when the user asks to:

- check SS4A submission readiness;
- prepare a final application checklist;
- verify UEI, SAM.gov, Valid Eval, required forms, attachments, or supporting documents;
- create a missing-items list before submission;
- check Planning and Demonstration vs Implementation package requirements;
- run final QA before Valid Eval upload;
- produce a go/no-go submission recommendation.

## Required Inputs

Ask for or infer the following inputs when available:

1. Grant type:
   - Planning and Demonstration Grant; or
   - Implementation Grant.
2. Lead applicant name.
3. UEI and, if available, CAGE code.
4. SAM.gov registration status evidence.
5. Valid Eval account/access status.
6. Application narrative.
7. Budget workbook or budget table.
8. SF forms.
9. PDF map and spatial file.
10. Support letters and coordination proof.
11. Action Plan or Self-Certification Eligibility Worksheet, if applicable.
12. List of uploaded/submission-ready filenames.
13. Final values to be checked across documents:
    - project title;
    - applicant name;
    - UEI;
    - eligible entity type;
    - jurisdiction population;
    - fatality count;
    - fatality rate;
    - project dates;
    - Federal request;
    - non-Federal match;
    - total SS4A project cost;
    - other Federal funds, if any.

## Core Review Logic

### 1. Determine grant type

Classify the package as one of:

- Planning and Demonstration Grant;
- Implementation Grant;
- unknown / conflicting.

If grant type is conflicting across documents, mark as `ERROR`.

### 2. Check applicant and portal readiness

Check whether the package includes evidence for:

- active UEI;
- SAM.gov active registration;
- correct legal entity name;
- no SAM.gov expiration or lapse issue;
- Valid Eval account created;
- correct Valid Eval application portal selected;
- approved team members added, if needed.

Do not claim that SAM.gov is active unless the user provides evidence or a live lookup result. If not provided, mark as `MISSING EVIDENCE`.

### 3. Check required standard forms

Planning and Demonstration Grant package must include:

- SF-424;
- SF-424A;
- SF-424B;
- SF-LLL.

Implementation Grant package must include:

- SF-424;
- SF-424C;
- SF-424D;
- SF-LLL.

Check whether funding values in the SF-424 match the budget and Valid Eval key fields. Amounts should be whole dollars.

### 4. Check core application materials

For Planning and Demonstration Grant, check:

- Valid Eval key information questions;
- narrative PDF and page limit;
- budget template;
- PDF map;
- spatial file such as KML or shapefile;
- self-certification worksheet if applying only for supplemental planning and/or demonstration activities based on an existing Action Plan;
- coordination proof when developing a new Action Plan in an overlapping SS4A planning area;
- support letters, if applicable.

For Implementation Grant, check:

- Valid Eval key information questions;
- implementation narrative;
- detailed project activity schedule;
- existing Action Plan or equivalent;
- Self-Certification Eligibility Worksheet;
- map in PDF and spatial format;
- implementation supplemental estimated budget;
- roadway ownership, maintenance, safety responsibility, or agreement evidence;
- support letters and partnership/implementation agreements, if applicable.

### 5. Run cross-document consistency checks

Compare the following fields across SF forms, narrative, budget, Valid Eval entries, maps, and attachments:

- lead applicant name;
- legal entity name;
- UEI;
- project title;
- grant type;
- eligible entity type;
- jurisdiction and project area;
- population;
- FARS fatality count;
- fatality rate;
- serious injury count, if used;
- underserved community status;
- Federal request;
- non-Federal match;
- total project cost;
- other Federal funds;
- project period and schedule;
- demonstration locations;
- Action Plan title/date/coverage;
- file names and signatures.

Classify mismatches as:

- `ERROR`: likely prevents submission or creates material inconsistency;
- `WARNING`: likely needs clarification, evidence, or cleanup;
- `INFO`: useful note but not a blocker.

### 6. Check readiness status

Use the following readiness labels:

- `Ready`: all required items are present and internally consistent.
- `Ready with minor fixes`: no material blockers, but small cleanup remains.
- `Not ready`: missing required item, unresolved eligibility issue, conflicting values, or missing required evidence.
- `Cannot determine`: user has not supplied enough information.

### 7. Produce outputs

Always produce:

1. Submission Readiness Report
2. Missing Items Tracker
3. Final Upload Manifest
4. Consistency Check Summary
5. Go/No-Go Recommendation

When generating files, save them in a project folder and provide links.

## Error Rules

Mark as `ERROR` if:

- grant type is unclear or conflicting;
- required SF forms do not match the selected grant type;
- SF-424 funding values conflict with the budget;
- Federal request/match/total values are missing or inconsistent;
- required narrative, budget, map, or spatial file is missing;
- Implementation application lacks an Action Plan/Self-Certification evidence path;
- Planning/Demo application applies only for supplemental/demo activities but lacks required Action Plan eligibility evidence;
- SAM.gov/UEI evidence is missing close to final submission;
- Valid Eval portal is wrong or not accessed;
- required signatures are missing;
- uploaded file names are ambiguous or point to wrong version.

## Interaction with Other SS4A Skills

- Use Budget Skill for itemized budget generation or detailed 80/20 match calculations.
- Use Narrative Skill for rewriting or completing the project narrative.
- Use Map/GIS Skill for map and spatial file generation.
- Use Data Skill for FARS, Census, fatality rate, serious injury, and underserved community checks.

This skill should still flag problems in those areas, but it should not attempt to fully regenerate specialized work unless asked.

## Final Response Format

Return a concise summary:

- readiness status;
- number of errors;
- number of warnings;
- top missing items;
- created files or updated trackers;
- any assumptions or evidence gaps.

Do not state that SAM.gov, UEI, or Valid Eval status is verified unless direct evidence was supplied or checked.
