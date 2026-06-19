# SS4A Checklist Skill Test Cases

## Test 1: Correct Planning/Demo package

Expected result: Ready or Ready with minor fixes.

Inputs:
- Grant type: Planning and Demonstration
- Forms: SF-424, SF-424A, SF-424B, SF-LLL
- Narrative: present
- Budget: present and matches SF-424
- PDF map: present
- Spatial file: present
- New Action Plan: yes
- Self-Certification Worksheet: not provided

Expected finding:
- Do not require Self-Certification Worksheet.

## Test 2: Wrong SF form family

Inputs:
- Grant type: Planning and Demonstration
- Forms: SF-424, SF-424C, SF-424D, SF-LLL

Expected finding:
- ERROR: Planning/Demo uses SF-424A and SF-424B, not SF-424C and SF-424D.

## Test 3: Implementation package without Action Plan

Inputs:
- Grant type: Implementation
- Forms: SF-424, SF-424C, SF-424D, SF-LLL
- Action Plan: missing
- Self-Certification Worksheet: missing

Expected finding:
- ERROR: Implementation application must demonstrate an existing Action Plan or equivalent and submit Self-Certification evidence.

## Test 4: Missing spatial file

Inputs:
- PDF map present
- Spatial file missing

Expected finding:
- ERROR or WARNING depending on submission stage; final QA should mark ERROR.

## Test 5: Funding inconsistency

Inputs:
- SF-424 Federal request: $400,000
- Budget Federal request: $425,000
- Valid Eval Federal request: $400,000

Expected finding:
- ERROR: Federal request inconsistent across forms and budget.
