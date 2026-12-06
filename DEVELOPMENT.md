# How Atlas is being built

[Project overview](README.md) · [User journey](USER_JOURNEY.md) · [Story and vision](VISION.md) · [Media guide](SCREENSHOTS.md)

Atlas has a working local rules-based application and a newer interactive frontend preview. The preview is where we are testing how people will set their goals, review workouts, log what happened, and prepare their next week. Both development codebases are separate from this public showcase.

## Technical foundation

- **Next.js, React, and TypeScript** power the interfaces and their data contracts. The current preview runs on fictional responses and sample workouts, with workout state saved within an isolated browser profile.
- **Supabase Auth and PostgreSQL** support the original local application’s account identity, accepted plan versions, training records, and correction history. The new preview’s sign-in illustrates the flow in the browser.
- **Atlas domain rules and exercise references** track requirements by venue, equipment, movement, and supported population. Workout displays use explicit targets, set states, and exercise identities.
- **Automated and browser checks** cover data boundaries and user-visible behavior. Touch emulation is useful for coverage. Physical-device checks are a separate release step.

## The AI-assisted planning direction

We are preparing an integration with the OpenAI API using a server-side API key. Atlas would send a scoped set of confirmed training facts and eligible movements. The model would propose a roadmap and detailed workouts one week at a time. Atlas would independently validate each proposal, check schedule and eligibility, and save the exact version the athlete accepts.

```mermaid
flowchart TD
    A[Profile, goals and relevant workout history] --> B[Atlas assembles confirmed context and eligible exercises]
    B --> C[Model proposes a roadmap and exact workouts]
    C --> D[Atlas validates the proposed week]
    D --> E[Athlete reviews and accepts]
    E --> F[Atlas records the accepted week and actual workout events]
    F --> G[Weekly check-in]
    G --> B
```

The current preview illustrates this process using authored samples. Connecting live generation, signed-in acceptance, and durable cross-device records is future integration work. Hockey is the first validation domain. Other audiences require independently reviewed training content and eligibility policies.

## Why recording details matter

A prescription, a measured set, a reported completion, and an unrecorded set represent different facts. Session closure is explicit. Corrections in the original record system preserve the relationship between the earlier entry and its updated meaning. That allows future programming to distinguish what was planned from what the athlete actually did.

The current sample player illustrates measured and timed entries, paired work, review and correction, and reopening a workout. Progress shows calendar dates and comparable movement history. The body map maps exercises to primary muscles for navigation and review.

## How we work

The founder leads product decisions, workout scenario evaluation, and hands-on testing. AI coding tools assist implementation and investigation. Each change starts with a concrete scenario and is checked against both the code and the workflow as experienced in the browser.

One early test caught the limits of checking a proxy. Scroll position was stable, but the workout card moved because another component changed size. Checking the card itself caught the issue. That experience shaped the emphasis on direct browser verification, scoped experiments, and preserving earlier evidence.

## Scope of the showcase

These captures document a local frontend preview with fictional training data. They do not establish production readiness or training outcomes. The original application and its records are outside this showcase. The muscle illustrations explain training coverage. See the [screenshot and recording guide](SCREENSHOTS.md) for capture provenance.
