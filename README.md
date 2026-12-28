# Academic Examiner

A Codex skill for reviewing a thesis, dissertation, research proposal or course assignment against its grading criteria. It connects each judgment to a passage in the draft and explains which changes matter most before submission.

## Install

To install for your user account on macOS or Linux, run these commands in a terminal with Git installed.

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/davidadamjeff/academic-examiner.git "${CODEX_HOME:-$HOME/.codex}/skills/academic-examiner"
```

Start a new Codex conversation and invoke `$academic-examiner`. The skill consists of Markdown instructions and interface metadata. It has no package dependencies.

## Use it

Attach the draft and assignment instructions, or point Codex to the relevant files. Include the grading rubric if available. For a revision review, include the previous version and the feedback you received.

| Mode | Example prompt |
| --- | --- |
| Quick review | `$academic-examiner Quickly check my report for missing requirements before I submit it.` |
| Full assessment | `$academic-examiner Assess my thesis against the attached rubric. What grade does the evidence support? Include questions for my defense.` |
| Methodology review | `$academic-examiner Can my sampling strategy and analysis answer both research questions? Show me where the design falls short.` |
| Revision review | `$academic-examiner Compare both drafts with the instructor's comments. Which issues remain unresolved?` |

## What to expect

A full review includes a criterion-by-criterion assessment with text evidence, a prioritized revision plan and oral defense questions. Reviews are read-only by default and written in English unless you request another language.

The skill uses the course's own grading rules. If the rubric is missing, it gives a provisional review and identifies what is needed for a grade estimate. An estimate covers only the work available for review. Its predictive accuracy has yet to be established across courses.

The approach draws on the two-stage assessment described in [PEMUTA](https://doi.org/10.26599/AIR.2026.9150013). The [review instructions](SKILL.md), [methodology guide](references/methodology.md) and [revision guide](references/revision-review.md) explain how the skill applies it to coursework.
