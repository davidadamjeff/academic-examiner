# Academic Examiner

**Most AI feedback on academic drafts is polite, vague, and too generous.**

Academic Examiner is an agent skill that turns your AI assistant into a rubric-driven reviewer for theses, dissertations, research proposals, and course assignments. Instead of generic praise, it ties every critique to exact passages in your draft, checks whether your conclusions match your methodology, and prioritizes what to fix first.

[Try a sample review](#try-a-sample-review) · [Install for Claude Code](#claude-code) · [Install for Codex](#codex) · [Install for Antigravity](#antigravity)

## Install

**Fastest way:** Ask your AI client to install it for you:

> Install the skill from https://github.com/davidadamjeff/academic-examiner

Or set it up manually with Git (these commands assume the destination folder does not already exist; update an existing clone with `git pull --ff-only`):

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

### Antigravity

```sh
mkdir -p "$HOME/.gemini/config/skills"
git clone https://github.com/davidadamjeff/academic-examiner.git "$HOME/.gemini/config/skills/academic-examiner"
```

Start a new Antigravity conversation and ask it to run `academic-examiner` on your draft and course criteria.

The skill consists of Markdown instructions and supporting files. It requires no additional packages.

## Use it

After invoking the skill in your assistant, use any of the prompts below. Attach the draft and assignment instructions, or give your assistant access to the relevant files. Include the grading rubric if available. For a revision review, include the previous version and the feedback you received.

| Mode | Example prompt |
| --- | --- |
| Quick review | `Quickly check my report for missing requirements before I submit it.` |
| Full assessment | `Assess my thesis against the attached rubric. What grade does the evidence support? Include questions for my defense.` |
| Methodology review | `Can my sampling strategy and analysis answer both research questions? Show me where the design falls short.` |
| Revision review | `Compare both drafts with the instructor's comments. Which issues remain unresolved?` |

## Try a sample review

Paste this fictional excerpt after invoking the skill.

> Give me a methodology review. Which sentence should I revise first, and why?
>
> **Criterion** — Draw conclusions that the study design can support.
>
> **Methods** — I interviewed eight new employees immediately after training. I asked how prepared they felt to handle a complaint.
>
> **Findings** — Six said they felt ready. I did not collect follow-up data.
>
> **Conclusion** — Training improved employee retention.

### What useful feedback looks like

| Part of the review | Example feedback |
| --- | --- |
| Evidence | Six of eight interviewees reported feeling ready immediately after training. |
| Priority | Revise “Training improved employee retention.” The interviews measured perceived readiness. No one tracked who stayed. |
| Possible revision | “Six of the eight employees said they felt ready to handle a complaint after training.” |
| Defense question | What would you need to measure, and what would you compare it with, to make a claim about retention? |

**Try a revision.** Change the conclusion to “Training increased confidence.” Would that fix the problem? Look for a review that asks how confident participants felt *before* training. A single interview after the course cannot establish a change.

## What to expect

A full review includes a criterion-by-criterion assessment with text evidence, a prioritized revision plan and oral defense questions. Reviews are read-only by default and written in English unless you request another language.

The skill uses the course's own grading rules and calibrates its revision plan to the actual scale—including pass/fail courses, where it separates binding pass requirements from optional polish to help avoid unnecessary rework. If the rubric is missing, it gives a provisional review and identifies what is needed for a grade estimate. An estimate covers only the work available for review. Its predictive accuracy has yet to be established across courses.

The approach draws on the two-stage assessment described in [PEMUTA](https://doi.org/10.26599/AIR.2026.9150013). The [review instructions](SKILL.md), [methodology guide](references/methodology.md) and [revision guide](references/revision-review.md) explain how the skill applies it to coursework.

## Optional: Independent second opinion

For high-stakes drafts or a blind second opinion from a different model family, `academic-examiner` pairs with [`cross-agent`](https://github.com/davidadamjeff/cross-agent). Your local assistant checks files, layout, and original sources while sending a de-identified text packet to another subscribed CLI (Claude Code, Codex, or Antigravity) without sharing its own conclusions first.

## Development approach

I used Claude, Claude Code, ChatGPT, Codex, and Antigravity (Gemini) to develop and test this skill. I want students to be able to ask, “Which words in my draft and which part of the rubric justify this feedback?” The [revision guide](references/revision-review.md) carries that question into the next draft.

Changes are listed in the [changelog](CHANGELOG.md).
