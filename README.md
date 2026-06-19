# SS4A Grant Application Skills

A collection of [Claude Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for preparing a complete **FY 2026 Safe Streets and Roads for All (SS4A)** grant application — from fatality analysis and narrative drafting through budget generation, mapping, support letters, and final submission review.

The **FY 2026 SS4A Notice of Funding Opportunity (NOFO)** is the controlling source for every skill. Skills do not invent page limits, forms, cost categories, or eligibility rules; when application content conflicts with the NOFO, they flag it.

## Repository layout

```
.
├── README.md
├── skills/                       # 8 installable Claude skills (each has a SKILL.md)
│   ├── ss4a-fatality-analysis/   # FARS fatality counts, rates, safety-context fields
│   ├── ss4a-underserved-community/ # Underserved Community / APP determination
│   ├── ss4a-map/                 # Map deliverables + Implementation "Location" section
│   ├── ss4a-narrative/           # Narrative drafting & review (page limits, formatting)
│   ├── ss4a-budget/              # Budget generation & review (DOT Excel templates)
│   ├── ss4a-support-letters/     # Support, coordination & match commitment letters
│   ├── ss4a-checklist/           # Submission-readiness checklist & missing-items tracker
│   └── ss4a-application-reviewer/ # NOFO-strict full-package compliance review
├── dist/                         # Packaged .skill files (one per skill) for easy install
├── examples/                     # Worked demos & test cases
│   ├── East_Feliciana_SS4A_Planning_Demo/
│   └── St_Helena_Test_Case/
├── reference/                    # Shared source material
│   ├── SS4A-FY26-NOFO.pdf
│   ├── SS4A_Progress_Checklist_General_Operations.docx
│   └── Skills_Checklist.xlsx
└── archive/                      # Superseded drafts & original packaged copies
    ├── source_drafts/            # Pre-frontmatter drafts of narrative/letters/reviewer
    └── original_skill_packages/  # Original .skill zips (map/underserved/fatality)
```

Every folder under `skills/` is a self-contained, spec-compliant skill: it has a `SKILL.md`
with YAML frontmatter whose `name` matches the folder name (lowercase, hyphenated) and whose
`description` is under the 1024-character limit and states *what* the skill does and *when* to
use it. The budget and checklist skills also bundle supporting `references/`, `templates/`,
`examples/`, `checklists/`, `prompts/`, `schemas/`, and `outputs/` files.

## The skills

| Skill | Use it to… |
|---|---|
| **ss4a-fatality-analysis** | Calculate FARS 2019–2023 fatality counts/rates, check the 17.5-per-100k threshold, and draft Safety Need / Safety Context content. |
| **ss4a-underserved-community** | Determine Underserved Community / Area of Persistent Poverty status, the Merit Criterion #3 percentage, and Valid Eval field answers. |
| **ss4a-map** | Produce the required PDF + spatial map attachment, delineate a High-Injury Network, and write the Implementation "Location" section. |
| **ss4a-narrative** | Draft and review Planning & Demonstration or Implementation narratives within the correct page limits and formatting. |
| **ss4a-budget** | Convert a narrative/scope into a completed DOT Excel budget workbook and run NOFO match/eligibility checks. |
| **ss4a-support-letters** | Draft and review support, coordination, roadway-owner, public-safety, and match commitment letters. |
| **ss4a-checklist** | Run a submission-readiness review and produce a missing-items tracker and final upload manifest. |
| **ss4a-application-reviewer** | Perform a NOFO-strict compliance review of the full package with severity-rated findings and a go/no-go call. |

## Suggested workflow

1. **ss4a-fatality-analysis** and **ss4a-underserved-community** — establish the safety data and equity fields first; they feed everything else.
2. **ss4a-map** — produce the map deliverables and location content.
3. **ss4a-narrative** — draft the narrative using the data above.
4. **ss4a-budget** — generate the budget workbook aligned to the narrative scope.
5. **ss4a-support-letters** — draft any support/coordination/match letters.
6. **ss4a-checklist** — confirm everything required is assembled.
7. **ss4a-application-reviewer** — final NOFO compliance review before Valid Eval submission.

## Installing a skill

**Option A — from a packaged `.skill` file (easiest).** In Cowork, open the `dist/` folder and use the **Save skill** button on any `.skill` file, or drag it into the chat. Each `.skill` is a zip of the matching `skills/<name>/` folder.

**Option B — from the source folder.** Copy the desired `skills/<name>/` directory into your skills location:

- Claude Code / Cowork (personal): `~/.claude/skills/<name>/`
- Project-scoped: `<project>/.claude/skills/<name>/`

A skill is "installed" when its `SKILL.md` sits at `<skills-dir>/<name>/SKILL.md`. Claude reads the `description` and loads the full skill only when a request matches.

To repackage after editing a skill:

```bash
cd skills && zip -r "../dist/<name>.skill" "<name>" -x '*.DS_Store'
```

## Notes

- `reference/` holds the source NOFO and intake documents shared across skills; it is provenance, not part of any single skill.
- `examples/` contains a worked Planning & Demonstration budget demo (East Feliciana) and a full test-case package (St. Helena) for validating skill behavior.
- `archive/` preserves earlier drafts and the original packaged copies; nothing there is needed to run the skills.
