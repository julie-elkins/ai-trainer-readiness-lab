# Trainer feedback and delivery review

Complete this after each class, workshop, lab, or training delivery. The
purpose is to improve the next version while keeping learner experience,
trainer experience, technical accuracy, and maintenance evidence separate.

Do not record learner names, personal information, confidential business
information, credentials, private prompts, or unapproved customer content.

## Delivery record

- **Course or lab:**
- **Version or commit:**
- **Delivery date:**
- **Trainer:**
- **Audience and approximate learner count:**
- **Delivery format:** in person / virtual / self-paced / other
- **Feedback reviewed by:**
- **Next review date:**

## ✅ What worked well?

Which explanation, example, activity, visual, prompt, checklist, or support
helped the class move forward?


## ⚠️ What did not work?

Where did timing, instructions, tooling, accessibility, examples, or
facilitation create friction?


## 🌟 What did learners enjoy or find engaging?

Record repeated themes, not identifying comments. Note which activity or
example learners chose to discuss, practice, or extend.


## 🧭 Where did learners get stuck?

What prerequisite, term, step, failure case, or decision boundary needed more
explanation or support?


## 🧑‍🏫 Trainer experience

- What was easy to deliver?
- What required improvisation?
- What question could another trainer struggle to answer?
- Was the timing realistic?
- Did the fallback path work?
- What would make the next delivery easier or more enjoyable for the trainer?


## 🔍 Accuracy and currentness check

Check the course against its approved sources after delivery, especially when a
learner or trainer reports a technical issue.

- [ ] The fundamentals and terminology are still accurate.
- [ ] The demonstration or example still matches the source.
- [ ] The lab steps and expected output still work.
- [ ] The assessment and rubric still measure the intended objective.
- [ ] Links and product instructions still work.
- [ ] The trainer handoff and fallback path still match the course.
- [ ] No unsupported claim, stale instruction, or accidental private content was
      identified.

Evidence or source that was checked:


## 🔄 Changes made or needed

### Changes made during delivery

Record any adjustment made in the moment and why it was necessary.


### Changes needed before the next delivery

For each proposed change, name the evidence, owner, and review trigger.

| Evidence or issue | Smallest useful change | Owner | Review trigger or date |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |

Choose the next action:

- [ ] Retain
- [ ] Clarify
- [ ] Revise
- [ ] Retry with a controlled change
- [ ] Escalate for technical review
- [ ] Retire or replace the material

Record the decision in the
[workshop revision record](../../templates/workshop-revision-record.md). If
the change affects the technical source, explanation, lab, assessment, or
handoff, review those dependencies together before publishing the next
version.

## 📊 Analyze feedback with the local skill

Use the repository's
[`$trainer-feedback-review` skill](../../skills/trainer-feedback-review/SKILL.md)
when multiple learner or trainer reviews are available. Provide the course
version, feedback files or approved survey export, rubric evidence, and
source-check notes. Ask for:

- repeated themes and important outliers;
- a map from each theme to a course file and section;
- ranked update recommendations with evidence and limitations;
- a proposed smallest next change; and
- a short team or lunch-and-learn summary.

The skill produces a de-identified draft report and does not edit this course
automatically. The content owner or technical reviewer must approve changes
before they are applied and recorded in the revision process. A later version
could run as a GitHub Actions workflow when new de-identified feedback is
added.

## Evidence boundary

Trainer feedback describes delivery conditions and improvement opportunities.
It does not by itself prove learner transfer, product quality, production
safety, business impact, or technical correctness. Use learner artifacts,
rubric evidence, source checks, and pilot results as separate evidence.
