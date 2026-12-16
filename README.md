# AI Trainer Readiness Lab

A public, provider-neutral course for designing, delivering, assessing, and
improving hands-on AI workshops.

The lab is built for learning and instruction leaders, technical enablement
practitioners, community trainers, and AI practitioners who need to teach more
than product features. Learners practice turning an AI capability into a
bounded workflow, checking the result, explaining the limitation, and teaching
the workflow to someone else.

This is an independent portfolio project. It is not an OpenAI product and is
not affiliated with or endorsed by OpenAI.

## Why this project

An AI workshop is not ready because the slides are finished. A trainer-ready
program needs:

- an audience and competency map;
- a hands-on task with a safe failure boundary;
- a positive and degraded demonstration;
- a visible assessment rubric;
- facilitator calibration;
- accessibility and responsible-use boundaries; and
- a revision loop based on learner evidence.

The lab makes those elements inspectable in one public package.

## Start here

Read the complete [GUIDE.md](GUIDE.md), then use the templates. The guide uses
the [course visual system](course/VISUAL-SYSTEM.md) so diagrams, emoji
signposts, and color cues carry consistent meanings.

1. [Learner worksheet](templates/learner-worksheet.md)
2. [Facilitator scorecard](templates/facilitator-scorecard.md)
3. [Workshop revision record](templates/workshop-revision-record.md)
4. [Learner feedback](templates/learner-feedback.md)
5. [Trainer feedback and delivery review](templates/trainer-feedback.md)
6. [Pilot protocol](docs/pilot-protocol.md)
7. [Pilot summary](templates/pilot-summary.md)
8. [Trainer subject-matter readiness checklist](templates/trainer-readiness-checklist.md)
9. [Optional ChatGPT setup and official learning resources](docs/chatgpt-setup.md)
10. [Trainer resource-sharing guide](docs/trainer-resource-sharing.md)
11. [Reusable course and lab template](templates/COURSE-LAB-TEMPLATE.md)
12. [Course and lab release checklist](templates/COURSE-LAB-CHECKLIST.md)
13. [Stripe Technical Curriculum Developer practice course](courses/stripe-technical-curriculum-developer/README.md)
14. [Trainer feedback review skill](skills/trainer-feedback-review/SKILL.md)
15. [Content quality and currency checklist](templates/CONTENT-QUALITY-CHECKLIST.md)
16. [Post-training learner follow-up package](templates/learner-follow-up.md)
17. [Delayed transfer check](docs/delayed-transfer-check.md)

Run the contract check from the repository root:

```bash
python3 scripts/check_course.py
```

The older [course guide path](course/COURSE_GUIDE.md) remains as a
compatibility link, but `GUIDE.md` is the single reading path and source for
the course text.

The required path is offline and synthetic. A live model, a product account,
network access, and provider credentials are not required.

## Reusable course and lab template

The [course and lab template](templates/COURSE-LAB-TEMPLATE.md) captures the
recurring structure used across Julie's courses: fundamentals, explicit core,
access, extension, and application paths, emoji and text signposts, a positive
and deliberately degraded example, a hands-on activity, assessment evidence,
trainer handoff, tips, accessibility, official learning resources, student
follow-up, learner feedback, trainer feedback, and maintenance.

Use the [release checklist](templates/COURSE-LAB-CHECKLIST.md) before sharing a
new course or lab. The template is an authoring starting point; it does not
replace technical review, learner feedback, or current documentation checks.

The [Stripe practice course](courses/stripe-technical-curriculum-developer/README.md)
is the first example built from this template. It is an independent portfolio
project and is not official Stripe training.

Before starting a new course, search an approved **authoring corpus**, meaning
a searchable repository of prior lessons, labs, rubrics, diagrams, source
records, and trainer notes. Julie's private example is the
[Course Authoring Corpus](https://github.com/julie-elkins/course-authoring-corpus).
Trainers should also search the approved organization repository or
learning-content library, reuse only cleared material, and record the source,
owner, revision, license, and changes.

## Related reusable resources

Use these resources selectively; they are references and examples, not hidden
prerequisites for every course:

- [Course Corpus](https://github.com/julie-elkins/course-corpus) — searchable
  public reuse index.
- [AI Teaching Strategies](https://github.com/julie-elkins/ai-teaching-strategies)
  — reusable instructional patterns.
- [Driftwood](https://github.com/julie-elkins/driftwood) — documentation drift
  detection.
- [Evidence Ledger](https://github.com/julie-elkins/evidence-ledger) —
  auditable evidence and provenance.
- [LLM Evaluation Validity](https://github.com/julie-elkins/llm-eval-validity)
  — evaluation validity examples for advanced evaluation courses.

## The capstone

Design and deliver a 60-minute workshop called **From AI output to verified
workflow**.

The capstone package must contain:

1. an audience and competency map;
2. a facilitator guide with timings and accessibility options;
3. a synthetic practice task;
4. a positive example and a degraded example;
5. a learner evidence worksheet;
6. a scoring rubric;
7. a five-minute teach-back;
8. a learner feedback form;
9. a trainer feedback and delivery review;
10. a revision record based on observed learner evidence and feedback themes;
11. a bounded pilot protocol and summary.

Another facilitator should be able to run the workshop without the author
present.

## Course boundaries

The course teaches transferable workflow judgment. ChatGPT, Codex, reusable
skills, and workspace agents can be used as optional product examples, but no
product feature is a hidden prerequisite.

The examples must remain synthetic. Do not add private learner records,
unpublished exam material, production traces, credentials, provider-private
prompts, or internal project identifiers.

## Pilot boundary

The [pilot protocol](docs/pilot-protocol.md) is a small first-delivery
procedure for finding course problems. It is not a validation study, a
credential trial, or evidence of learner transfer.

## Related public work

- [AI Teaching Strategies](https://github.com/julie-elkins/ai-teaching-strategies)
  provides reusable teaching and adoption strategies.
- [Agent Evaluation Learning Path](https://github.com/julie-elkins/agent-evaluation-learning-path)
  sequences the broader technical learning route.
- [Agent Assurance Harness](https://github.com/julie-elkins/agent-assurance-harness)
  provides metadata-only assurance controls for agent workflows.
- [Julie Elkins' portfolio](https://julie-elkins.github.io/)
  presents the projects and research narrative.

## Current first-party learning references

These are optional learning and product references for facilitators, not
prerequisites. The [complete learning map](GUIDE.md#-first-party-learning-map)
explains how to choose only the sources needed for a lesson.

- [OpenAI Academy](https://openai.com/academy)
- [ChatGPT setup for the optional practice path](docs/chatgpt-setup.md)
- [Anthropic Academy](https://www.anthropic.com/learn)
- [Llama Learn](https://www.llama.com/learn/)
- [OpenAI prompting guide](https://platform.openai.com/docs/guides/prompting)
- [Anthropic prompt engineering](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Llama documentation](https://www.llama.com/docs/)
- [OpenAI Academy workspace agents](https://openai.com/academy/workspace-agents/)
- [Codex changelog](https://developers.openai.com/codex/changelog?type=general)
- [Codex general availability announcement](https://openai.com/index/codex-now-generally-available)

Verify product documentation before each delivery because product capabilities
and names can change.

## Verification

The repository check verifies that the course guide, templates, safety
boundaries, and first-party reference links are present. It does not validate
learner outcomes, product quality, credential validity, or production safety.

## License

The course text and templates are licensed under the MIT License. See
[LICENSE](LICENSE).
