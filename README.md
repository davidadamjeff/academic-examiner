# Academic Examiner

An agent skill for reviewing a thesis, dissertation, research proposal, or course assignment against its assessment criteria. It ties feedback to passages in the draft and prioritizes revisions.

## Install

Choose the setup for your assistant. These commands require Git and assume the destination folder does not already exist. For an existing Git installation, update it with `git pull --ff-only` from that folder.

### Claude Code

```sh
mkdir -p "$HOME/.claude/skills"
git clone https://github.com/davidadamjeff/academic-examiner.git "$HOME/.claude/skills/academic-examiner"
```

Open Claude Code and enter `/academic-examiner`. See the [Claude Code skills guide](https://code.claude.com/docs/en/skills).

### Codex

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/davidadamjeff/academic-examiner.git "$HOME/.agents/skills/academic-examiner"
```

Start a new Codex conversation and enter `$academic-examiner`. See the [Codex skills guide](https://developers.openai.com/codex/skills).

The skill consists of Markdown instructions and supporting files. It requires no additional packages.

## Use it

Attach the draft and assignment instructions, or give your assistant access to the relevant files. Include the grading rubric if available. For a revision review, include the previous version and the feedback you received.

| Mode | Example prompt |
| --- | --- |
| Quick review | `$academic-examiner Quickly check my report for missing requirements before I submit it.` |
| Full assessment | `$academic-examiner Assess my thesis against the attached rubric. What grade does the evidence support? Include questions for my defense.` |
| Methodology review | `$academic-examiner Can my sampling strategy and analysis answer both research questions? Show me where the design falls short.` |
| Revision review | `Compare both drafts with the instructor's comments. Which issues remain unresolved?` |

## Try a short example

Give the skill a fictional draft that says, “The interviews show that the training improved retention.” Add a rubric criterion that asks for conclusions supported by the study design. If the interviews only covered participants’ impressions, look for feedback that points to the gap and suggests a conclusion limited to those impressions.

## What to expect

A full review includes a criterion-by-criterion assessment with text evidence, a prioritized revision plan and oral defense questions. Reviews are read-only by default and written in English unless you request another language.

The skill uses the course's own grading rules. If the rubric is missing, it gives a provisional review and identifies what is needed for a grade estimate. An estimate covers only the work available for review. Its predictive accuracy has yet to be established across courses.

The approach draws on the two-stage assessment described in [PEMUTA](https://doi.org/10.26599/AIR.2026.9150013). The [review instructions](SKILL.md), [methodology guide](references/methodology.md) and [revision guide](references/revision-review.md) explain how the skill applies it to coursework.
