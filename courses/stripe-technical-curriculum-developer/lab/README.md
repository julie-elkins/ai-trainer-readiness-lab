# 🧪 Lab: Design a technical learning module

## What you will learn

You will turn a public technical workflow into a bounded learning module with
fundamentals, practice, evidence, assessment, and a trainer handoff.

## Why this matters

A technically accurate explanation can still fail if learners cannot perform
the task, recognize a failure, or show evidence that they understood the
workflow. This lab makes those design decisions visible.

## Starting state

You are designing a 45-minute module for a new backend developer at the
fictional company HarborCart.

The developer needs to reason about a payment flow that may include:

- creating and confirming a payment;
- a status that changes over time;
- a later event delivered to the application;
- a retry or duplicate delivery; and
- a decision about when fulfillment is safe.

Use the [public source pack](../SOURCES.md) for technical grounding. Do not
make live API calls.

## Positive source notes 🔵

These notes are intentionally short. The learner should decide how much belongs
in the module and what evidence the learner must produce.

1. A payment object can move through a lifecycle rather than ending at the
   first request.
2. The application may need to receive a later event before it treats the
   payment as complete.
3. Retried requests and duplicate events require deliberate handling.
4. A technical learning module should connect the workflow to an observable
   learner task.

## Deliberately degraded draft 🔴

> “Send the payment request. If the server returns a successful response, mark
> the order as fulfilled. The learner should copy the example and verify that
> the code runs. Webhooks are an optional advanced topic. Completing the lab
> proves the learner can safely process payments.”

### Your first review question

What is the earliest sentence that stops supporting a trustworthy learning
decision, and what evidence is missing?

## Your task 🎯

Create a one- to two-page module design containing:

1. **Audience and task:** who the learner is and what the learner must do;
2. **Failure cost:** what could go wrong if the learner misunderstands it;
3. **Learning objective:** an observable “Given…, the learner can…” statement;
4. **Fundamentals:** at least three terms with plain-language definitions;
5. **Workflow map:** the successful path and one failure or recovery path;
6. **Hands-on activity:** what the learner does and what they submit;
7. **Assessment rubric:** how a trainer decides whether the evidence is enough;
8. **Trainer handoff:** timing, warm-up, coaching questions, and fallback; and
9. **Maintenance trigger:** what would cause the module to be reviewed.

## Evidence to inspect 📝

Your design should make these visible:

- the learner's real technical task;
- the first observable behavior;
- the difference between a request result and a business outcome;
- the place where asynchronous or duplicate behavior matters;
- what the learner must explain, produce, or verify;
- what a trainer should do when the learner is stuck; and
- the limit of what the lab proves.

## Suggested workflow

```text
🔵 source notes
   ↓
🎯 learner task + failure cost
   ↓
📘 fundamentals
   ↓
👀 positive and degraded examples
   ↓
🧪 practice artifact
   ↓
📝 rubric and evidence
   ↓
🧭 trainer handoff
   ↓
🔄 maintenance trigger
```

## Assessment rubric

| Criterion | 0 — missing | 1 — developing | 2 — ready for this lab |
| --- | --- | --- | --- |
| Audience and task | Feature list only | Learner named, task vague | Learner and observable task are explicit |
| Fundamentals | Terms are unexplained | Some terms defined | Required terms are defined when needed |
| Failure reasoning | No degraded case | Failure named but evidence vague | Degraded path and recovery evidence are clear |
| Practice | Reading or copying only | Activity exists but output is unclear | Learner produces an inspectable artifact |
| Assessment | Completion is the score | Some criteria listed | Evidence and threshold are explicit |
| Trainer handoff | Another trainer would guess | Basic timing only | Timing, tips, fallback, and escalation are usable |
| Maintenance | No update path | Generic “keep current” note | Trigger, owner, and dependency check are named |

### Decision

- **Ready for this activity:** at least 2 on every criterion.
- **Revise:** any criterion is 0, or the degraded example is not caught.

This is a bounded design decision. It is not a hiring decision, certification
decision, or proof of production payment-integration ability.

## Troubleshooting

1. **The objective is too broad.** Replace “understand payments” with one
   observable behavior and one artifact.
2. **The lab became an API tutorial.** Return to the curriculum task: what must
   the learner decide or produce?
3. **The failure case is only “the code errors.”** Name the missing evidence,
   incorrect state assumption, duplicate effect, or unsafe approval boundary.
4. **The source material is too large.** Keep only the claims needed for the
   stated learner task and link the rest as follow-up learning.

## Optional extension 🔄

Create a second version for a different learner, such as a support engineer or
solutions architect. Keep the technical source pack constant and explain which
objective, practice, and evidence changed for the new audience.

## What this lab does not prove ⚠️

It does not prove that the learner can implement a live payment integration,
that the fictional module matches Stripe's internal curriculum, or that the
learner will transfer the design to a production environment without review.

## 🧭 Take this forward

Share the finished design with a technical subject-matter expert and a trainer.
Ask each reviewer a different question:

- **Subject-matter expert:** Is the technical workflow accurate and bounded?
- **Trainer:** Can another instructor deliver it without the author present?
- **Learner:** Is the practice realistic and is the evidence understandable?

