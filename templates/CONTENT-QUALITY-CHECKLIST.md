# Content quality and currency checklist

Use this checklist before a new delivery, after a product or documentation
change, and when feedback suggests that a course may be stale. A content
currency check verifies that the course still matches its approved sources,
current terminology, supported services, and intended learner task.

This checklist produces a review record. It does not silently rewrite course
content or prove that every product claim is correct.

## Review record

- **Course or lab:**
- **Version or commit:**
- **Reviewer:**
- **Technical reviewer:**
- **Review date:**
- **Next review date:**
- **Trigger:** scheduled / source change / learner feedback / lab failure /
  product release / other

## 🔵 Source and claim currency

- [ ] Every product or technical claim has an approved source.
- [ ] Each source link resolves or has a documented replacement.
- [ ] The source was checked on the recorded access date.
- [ ] The source is still current for the intended product version.
- [ ] Deprecation, end-of-life, migration, and version notes were reviewed.
- [ ] Older service names, API versions, commands, SDKs, and terminology were
      searched for and either updated or intentionally retained with context.
- [ ] Examples, expected output, and screenshots still match the source.
- [ ] The source owner and next review date are recorded where practical.

Evidence or source notes:


## 🔗 Links and references

- [ ] Links use HTTPS where available.
- [ ] Redirects and moved documentation were reviewed rather than accepted
      blindly.
- [ ] Links point to the intended product, version, and audience.
- [ ] Follow-up learning links are clearly marked as optional or required.
- [ ] No private, credentialed, or access-dependent link is required for the
      static path.

Broken, redirected, or changed links:


## 🧪 Learner path and lab smoke test

- [ ] The learner can complete the static or fallback path.
- [ ] The stated prerequisites are still accurate.
- [ ] The hands-on task still produces inspectable evidence.
- [ ] The positive example still works.
- [ ] The degraded example still exposes the intended failure.
- [ ] The rubric still measures the intended objective.
- [ ] Expected output and troubleshooting steps still match the activity.
- [ ] Timing was tested from a clean checkout or fresh copy.

Observed issue or test result:


## ♿ Accessibility and usability

- [ ] Headings and labels are meaningful and ordered.
- [ ] Images, diagrams, and recordings have text alternatives.
- [ ] Captions or transcripts are available where needed.
- [ ] Instructions do not rely on color, sound, speed, or live product access.
- [ ] The fallback path supports the same learning objective.
- [ ] The trainer can explain the activity in plain language and technical
      language.

## 🔐 Privacy and release safety

- [ ] No credentials, tokens, secrets, or private prompts are present.
- [ ] No learner, employee, customer, or confidential business information is
      present.
- [ ] Examples are synthetic, public, or approved for the intended audience.
- [ ] Feedback is de-identified before it enters a report or repository.
- [ ] The repository's privacy setting and intended audience are correct.

## 🔄 Evidence and update decision

- [ ] Learner feedback was reviewed separately from performance evidence.
- [ ] Trainer feedback was reviewed separately from learner feedback.
- [ ] Repeated themes and important outliers are distinguished.
- [ ] Proposed changes link to evidence and a specific course location.
- [ ] A content owner and technical reviewer are named.
- [ ] The smallest useful next change is recorded.
- [ ] The next review trigger or date is recorded.
- [ ] The `$trainer-feedback-review` skill was used when enough feedback
      existed to support a theme review.

Decision:

- [ ] Retain
- [ ] Clarify
- [ ] Revise
- [ ] Retry with a controlled change
- [ ] Escalate for technical review
- [ ] Retire or replace

## Recommended automation path

Run deterministic checks in pull requests first: required files, unresolved
placeholders, source metadata, link syntax, secrets, and accessibility
markers. Run network-dependent link and source checks on a schedule because
they can fail transiently. Generate a report and require human review before
course content changes are merged.

A future GitHub Actions workflow—GitHub's automated repository job—can run this
check when course files change and on a scheduled cadence. The workflow should
report risks, not auto-publish or silently rewrite the course.
