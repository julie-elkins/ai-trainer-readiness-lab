# Technical Curriculum Developer Lab: From API Workflow to Learning Experience

## 🎯 Purpose

This course teaches a curriculum developer to convert technical product
material into a learner-ready module. The focus is not on writing the most
complete documentation. The focus is on making the learner's next technical
decision observable, practiceable, assessable, and maintainable.

The scenario uses a fictional online store called HarborCart and public Stripe
documentation as a source pack. It is independent practice, not official
Stripe curriculum.

## 🧭 Audience and assumptions

- **Primary learner:** technical curriculum developer or technical enablement
  practitioner.
- **Secondary learner:** subject-matter expert or trainer reviewing the design.
- **Assumed background:** basic API vocabulary, reading technical
  documentation, and familiarity with instructional design.
- **Not required:** a Stripe account, live credentials, a deployed application,
  or a payment transaction.
- **Session length:** 45–60 minutes.
- **Static path:** required; the learner can complete the work in Markdown.

## 🎓 Learning objectives

By the end, the learner can:

1. identify the learner, technical task, prerequisites, and failure cost;
2. translate source material into a measurable learning objective;
3. create a fundamentals section that defines essential vocabulary;
4. design a guided lab with a positive and degraded example;
5. specify evidence and an assessment rule; and
6. write a trainer handoff and maintenance plan.

## 📘 Fundamentals

- **API:** an application programming interface, meaning a defined way for
  software to request data or actions from another system. It matters because
  the learner must practice a workflow, not only memorize endpoint names.
- **PaymentIntent:** a Stripe object that tracks a payment through its
  lifecycle, including possible authentication or other status changes. It
  matters because a course must teach state and recovery, not only request
  construction.
- **Webhook:** an HTTP notification sent by a system when an event occurs. It
  matters because some payment outcomes are asynchronous, meaning the final
  result may arrive after the original request.
- **Idempotency:** a property that makes a repeated request safe to retry
  without creating an unintended duplicate effect. It matters because retry
  behavior is part of the real technical task.
- **Assessment evidence:** an observable artifact or behavior used to support a
  learning decision. It matters because finishing a page or watching a demo
  does not prove the learner can complete the workflow.
- **Maintenance trigger:** an event that requires a content review, such as a
  documentation change, lab failure, learner feedback pattern, or API update.
  It matters because technical curriculum is a maintained product.

## 🧭 Course map

```mermaid
flowchart LR
    A["🎯 Learner + task"] --> B["📘 Fundamentals"]
    B --> C["🔵 Source pack"]
    C --> D["👀 Positive + degraded examples"]
    D --> E["🧪 Module design lab"]
    E --> F["📝 Evidence + rubric"]
    F --> G["🧭 Trainer handoff"]
    G --> H["🔄 Feedback + maintenance"]
```

### Visual legend

- 🔵 Source, context, or observation
- 🟠 Evidence, decision, or assessment
- 🟢 Verified continuation
- 🔴 Missing evidence, risk, or escalation
- 🧭 Guidance or handoff
- 🎯 Objective or decision
- 🧪 Practice
- 📝 Assessment
- 💡 Practical tip
- 📚 Resource
- 🔄 Revision

## 🛣️ Learning paths

This course uses four routes:

### Required core path

Learners move from the design brief to fundamentals, source review, positive
and degraded examples, the module-design lab, evidence review, trainer
handoff, and maintenance planning. Each stage produces part of the final
learner-ready module.

### 🧰 Access path

The course is fully static. Learners use the fictional HarborCart scenario,
public Stripe documentation, and Markdown artifacts. No Stripe account, live
credentials, network access, or payment transaction is required.

### 📚 Extension path

Learners who want more depth can compare the Stripe source pack with
Stripe Training & Certification, research a related API workflow, or design an
additional failure case. Extensions must remain bounded and source-backed.

### 🏠 Application path

After the course, the learner applies the design process to one fictional or
approved low-risk technical workflow, verifies one claim against its source,
and records one maintenance or subject-matter escalation trigger.

The final artifact is a learning module with a measurable objective,
fundamentals, practice, failure case, evidence rule, trainer handoff, and
maintenance plan. It does not prove production payment-integration readiness.

## 🔵 Design brief

HarborCart wants to teach a new backend developer how to reason about a
payment workflow. The developer should be able to explain:

1. what starts the payment;
2. which state changes may occur;
3. how the application learns about an asynchronous result;
4. what must be verified before fulfillment; and
5. what the developer should do when the first attempt fails.

The curriculum developer has 45 minutes to design a short module. The module
must include a 10-minute explanation, a 20-minute practice activity, and a
10-minute evidence review.

### Scope boundary

The module does not teach tax, disputes, fraud rules, production deployment,
or live payment processing. Those topics may be named as follow-on learning,
but they are not hidden prerequisites.

## 🧭 Pattern to take forward: design the learner decision

This section taught that a technical module begins with a learner task and a
failure cost, not with a list of product features.

The practical rule is: define what the learner must decide or do before
choosing the concepts, examples, and activities.

When you see a request to “teach the API,” look for the intended learner,
observable task, prerequisites, and consequence of getting the task wrong.

Do not assume that covering more endpoints makes the module more useful.

✅ Try it on a new example:
What should a learner be able to do after a lesson on a different Stripe
workflow?

## 👀 Demonstration

### Positive example

A strong module:

- begins with the developer task and failure cost;
- defines PaymentIntent, webhook, and idempotency before using the terms;
- shows the expected payment-state path;
- asks the learner to identify what evidence is needed before fulfillment;
- includes a retry or duplicate-event case;
- checks the learner's reasoning with a short artifact; and
- states what the exercise does not prove.

### 🔴 Deliberately degraded example

A weak module:

- lists API objects without naming the learner task;
- says “the payment succeeded” because the first request returned 200;
- omits asynchronous events and duplicate delivery;
- asks the learner to copy a code sample without explaining the expected state;
- has no failure case or assessment evidence; and
- claims that completing the lab proves production readiness.

Ask the learner: “Where does this module first stop supporting a trustworthy
learning decision?”

> [!TIP]
> **💡 Curriculum tip:** If the learner can finish the activity by copying
> commands without explaining the state transition or the evidence of success,
> the activity is testing transcription rather than technical understanding.

## 🧭 Pattern to take forward: teach behavior, not vocabulary

This section taught how to distinguish a learner-ready technical example from
a feature list or copy-and-paste exercise.

The practical rule is: every technical term should help the learner perform a
task, interpret a system state, or recover from a failure.

When you review a new example, look for the learner action, expected evidence,
and failure case—not only whether the terminology is correct.

Do not assume that a technically accurate explanation is automatically
teachable.

✅ Try it on a new example:
Which technical term in a new module would be meaningless unless the learner
used it to make a decision?

## 🧪 Hands-on outcome

Complete the [module-design lab](lab/README.md). The learner produces:

- one measurable objective;
- one fundamentals block;
- one learner workflow diagram;
- one positive and one degraded example;
- one hands-on task;
- one assessment rubric;
- one trainer handoff note; and
- one maintenance trigger.

## 📝 Evidence rule

The learner is ready for this bounded activity when the artifact includes all
eight components and the degraded example identifies a concrete missing
evidence or unsafe assumption. A polished document with missing evidence is
not ready.

## 🧭 Pattern to take forward: make learning inspectable

This section taught that a completed document or lab is not enough evidence
that learning occurred.

The practical rule is: define the artifact, behavior, or explanation that will
show the learner can perform the intended task.

When you design a new activity, look for a visible output, a clear threshold,
and a meaningful failure condition.

Do not assume completion, confidence, or polished writing proves technical
understanding.

✅ Try it on a new example:
What would you inspect to decide whether a learner understands a different
asynchronous workflow?

## 🔎 Search before authoring

A **searchable authoring corpus** is a private or approved repository of
previous lessons, labs, examples, rubrics, diagrams, source records, and
trainer notes. Before writing a new module, search the [Course Authoring
Corpus](https://github.com/julie-elkins/course-authoring-corpus) if you have
approved access, then search the approved organization repository or
learning-content library.

Reuse only material cleared for the intended audience. Record the original
source, owner, revision, license, and changes, then re-check technical
accuracy, accessibility, learner fit, and currentness. If no corpus exists,
create one with one Markdown file per lesson or teachable chunk, stable
identifiers, topic and audience metadata, source links, and review status.

> [!CAUTION]
> Do not copy private learner records, unpublished exam content, credentials,
> private prompts, or confidential business information into a public portfolio
> repository.

## 📚 Continue learning

Use the official Stripe source pack in [SOURCES.md](SOURCES.md). The source pack
includes the Stripe API reference, Payment Intents, Checkout, and webhooks
documentation. These sources explain different parts of the workflow: the API
reference covers request and response conventions; Payment Intents covers
payment lifecycle; Checkout covers a hosted or embedded payment-page path; and
webhooks cover asynchronous event delivery and verification.

For continued learning after this practice course, use
[Stripe Training & Certification](https://www.stripe.training/) for optional
role-based and product-focused learning, then return to the
[Stripe Docs](https://docs.stripe.com/) to verify current product behavior and
examples. These are follow-up resources, not prerequisites for completing the
fictional HarborCart activity.

## 🧭 After-training learner package

Use [LEARNER-FOLLOW-UP.md](LEARNER-FOLLOW-UP.md) after the module. It gives the
learner a 20–30 minute review using a low-risk API-design scenario, a
troubleshooting path, a Stripe reference checklist, and an optional study
session. The package extends practice without claiming that the learner is
ready to build or operate a production payment system.

After each delivery, complete the [trainer feedback and delivery
review](TRAINER-FEEDBACK.md). Record what worked, what did not, what learners
enjoyed, where delivery required improvisation, and whether the content still
matches the approved sources. Use the findings to choose the smallest next
change and record it in the revision process.

Before delivery or after a source change, use the [content quality and
currency checklist](../../templates/CONTENT-QUALITY-CHECKLIST.md) to review
deprecated services, API terminology, links, accessibility, privacy, and the
static lab path.

## 🧭 Pattern to take forward: maintain the whole dependency path

This section taught that technical curriculum is a maintained product rather
than a one-time document.

The practical rule is: when a source changes, review the explanation,
demonstration, lab, assessment, handoff, and learner resources together.

When you find a new documentation or API change, look for every learner-facing
place where the old behavior or terminology appears.

Do not assume that updating one paragraph keeps the learning experience
accurate.

✅ Try it on a new example:
What would you check first if a source document changed the behavior of a
workflow used in a learner lab?

## ⚠️ What this proves and does not prove

This activity proves that the learner can design a bounded technical learning
module from public source material. It does not prove Stripe product mastery,
production payment integration ability, learner transfer, or the correctness
of any future product-specific code.

