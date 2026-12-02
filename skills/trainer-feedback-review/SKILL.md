---
name: trainer-feedback-review
description: Review learner and trainer feedback and produce evidence-linked course update recommendations.
---

# Trainer Feedback Review

Use this skill when the user provides learner feedback, trainer delivery
reviews, pilot notes, survey exports, or course-quality observations and wants
themes, recommended updates, an evidence report, or an interview-ready
explanation of the review process.

The outcome is a report that helps a team decide what to change while keeping
the recommendation traceable to the feedback and the affected course section.
Do not change course content automatically. Draft proposed changes and wait for
explicit approval before editing course files.

## Inputs

Accept the files the user provides or identifies, including:

- Markdown feedback forms;
- CSV or spreadsheet exports from a survey;
- trainer delivery reviews;
- pilot summaries;
- rubric or assessment summaries; and
- the course repository or selected course files.

If the user gives a repository, first identify the course version or commit and
the feedback locations. Do not assume that every comment is feedback: separate
source material, instructions, raw learner comments, trainer observations, and
prior revision decisions.

## Privacy and scope

Before synthesizing, check for names, email addresses, credentials, customer
information, employee information, private prompts, confidential business
content, or other sensitive data. Keep raw feedback local when possible and
use de-identified excerpts or paraphrases in the report. If sensitive content
cannot be safely separated, stop and explain what must be redacted.

Do not treat a single enthusiastic or negative comment as a trend. Record it as
an isolated signal unless there is a strong accuracy, safety, accessibility, or
policy concern.

## Review workflow

1. Inventory the inputs and record the course version, delivery date, audience,
   and feedback source.
2. Normalize equivalent wording without erasing important differences.
3. Classify each signal as learner experience, trainer experience, performance
   evidence, technical accuracy/currentness, accessibility, access friction, or
   maintenance.
4. Group repeated themes and record counts where the sample supports counting.
5. Identify contradictions, outliers, missing evidence, and claims that need
   source verification.
6. Map each theme to a specific file and section. If no location is known,
   label the mapping as unresolved rather than guessing.
7. Rank proposed updates using frequency, learner or trainer impact, accuracy
   risk, dependency scope, and implementation effort.
8. Produce the report described in
   [report-schema.md](references/report-schema.md).
9. State which recommendation is the smallest useful next change and what
   evidence should be collected after it.
10. If the user is preparing for an interview, add a concise explanation of
    the investigation, evidence, decision, and follow-up without claiming
    measured impact that the inputs do not support.

## Recommendation rules

Each recommendation must include:

- the proposed change;
- the evidence supporting it;
- the course file and section affected;
- confidence and evidence limitations;
- an owner or reviewer;
- a review trigger or date; and
- the expected learner, trainer, accuracy, or maintenance benefit.

Keep these decisions separate:

- learner enjoyment is not proof of learning;
- confidence is not proof of performance;
- trainer improvisation is evidence of a handoff or timing issue, not
  automatically a learner failure;
- a technical complaint requires source verification before being labeled
  inaccurate; and
- a popular activity may still need revision if it produces weak evidence.

## Output boundary

The default output is a proposed report only. Do not:

- edit the course;
- close an issue;
- publish feedback;
- send a message;
- create a GitHub issue or pull request; or
- upload raw feedback to an external service

unless the user explicitly requests that separate action after reviewing the
report.

## Future GitHub Actions path

The current skill is local and manually invoked. A later GitHub Actions
workflow—GitHub's automated repository job—could run when new de-identified
feedback is added, generate a draft report as an artifact, and open no content
changes automatically. Any future implementation should preserve the same
privacy scan, evidence links, version capture, and human approval boundary.
