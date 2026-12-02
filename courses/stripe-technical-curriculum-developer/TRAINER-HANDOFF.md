# Trainer handoff

## 🧭 What this session teaches

This session helps a learner design a technical learning module from public
API documentation. The learner is not being trained to process a live payment.
The learner is practicing curriculum judgment: audience, task, fundamentals,
practice, evidence, assessment, and maintenance.

## Before delivery

- Read [GUIDE.md](GUIDE.md) and [FUNDAMENTALS.md](FUNDAMENTALS.md).
- Review the four sources in [SOURCES.md](SOURCES.md).
- Search the approved authoring corpus and organization learning repository
  before creating or changing supporting material.
- Use the fictional HarborCart materials only.
- Rehearse the positive and degraded examples.
- Prepare the static path; no account, credentials, network, or live API is
  required.
- Decide who can answer product-specific questions if the learner goes beyond
  the scope boundary.

## Suggested timing

### 0–5 minutes — 💡 Warm up

Ask:

> “Think of a technical course or lab you have used. What made you trust that
> you had actually learned the skill rather than just followed the steps?”

Optional light opener:

> “A lab can be technically correct and still be a terrible teacher. Today we
> are going to find the part that makes the difference.”

Use the opener to surface learner experience, then move quickly to the task.

### 5–12 minutes — 🎯 Frame the design problem

Explain that the curriculum developer is designing for a backend developer who
needs to reason about a payment workflow, not memorize API nouns. Name the
failure cost: a learner may treat a successful request as proof that the
business outcome is complete, or may ignore duplicate and asynchronous events.

### 12–20 minutes — 📘 Teach the fundamentals

Define API, state, asynchronous event, webhook, idempotency, and assessment
evidence. Ask the learner to explain one term in plain language.

### 20–30 minutes — 👀 Show two module designs

Show the positive example, then the degraded example. Ask:

1. What learner task is visible?
2. What evidence would a learner produce?
3. Where does the degraded design make an unsupported claim?
4. What would you change first?

### 30–50 minutes — 🧪 Run the lab

The learner completes the artifact in [lab/README.md](lab/README.md). Coach
with questions, not solutions:

- What must the learner do after the lesson?
- What is the smallest practice task that exposes the behavior?
- What would count as evidence?
- What does the activity not establish?

### 50–60 minutes — 📝 Review and close

Use the rubric in the lab. Ask the learner to explain the most consequential
design choice and name one maintenance trigger.

## Facilitation tips

- Start with the job task, not the product feature list.
- If the learner adds more content, ask what evidence the extra content
  enables.
- If the learner writes a generic objective such as “understand payments,” ask
  for an observable behavior.
- If the learner uses a real credential or customer example, stop and replace it
  with the fictional scenario.
- If a product question is outside the source pack, say “I do not know yet,”
  record it, and route it to a subject-matter partner.

## Accessibility and fallback

- Provide the lab as plain Markdown or a printable document.
- Read the scenario and source notes aloud for learners who prefer audio.
- Accept a written, spoken, or diagram-based response.
- Do not rely on colors; the labels and emojis carry the same meaning in text.
- If a browser or product account is unavailable, use the static source pack.

## Evidence and decision

The learner meets the activity threshold when the submitted artifact includes:

- a named audience and task;
- a measurable objective;
- at least three defined fundamentals;
- positive and degraded paths;
- a learner practice activity;
- a rubric with observable evidence;
- a trainer or support note; and
- a maintenance trigger.

This threshold applies only to this design activity. It is not a hiring
decision, production-readiness decision, or proof of Stripe expertise.

## After delivery

Search the approved authoring corpus before creating a follow-up lesson. Reuse
cleared material with attribution and record the source, owner, revision,
license, and changes. If the content is new, add it to the team's searchable
corpus with topic, audience, source, and review-status metadata.

Collect learner feedback separately from trainer observations. After each
delivery, complete the [trainer feedback and delivery
review](TRAINER-FEEDBACK.md) to record what worked, what did not, what learners
enjoyed, where delivery required improvisation, and whether the content still
matches the approved sources.

Use the feedback to choose the smallest next change and record it in a
revision record. Review the explanation, source pack, examples, lab, rubric,
and handoff together when technical documentation changes.

