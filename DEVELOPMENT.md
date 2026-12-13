# How Atlas is being built

[Project overview](README.md) · [User journey](USER_JOURNEY.md) · [Story and vision](VISION.md) · [Media guide](SCREENSHOTS.md)

Atlas started as a local rules-based application. The [hosted pilot](https://atlas-private-pilot-flame.vercel.app/) now connects account sign-in, training plans, workout logging and progress. The [shared demo](README.md#try-the-live-app) lets visitors explore one saved week. The private application code and the public media collection are maintained separately.

## Technical foundation

- **React and TypeScript** power the workout interface. The pilot serves the app and its server functions on Vercel.
- **Supabase Auth and PostgreSQL** handle sign-in and account-specific training records. Visitors using the same demo login share those records.
- **Atlas domain rules and exercise references** track requirements by venue, equipment, movement, and supported population. Workout displays use explicit targets, set states, and exercise identities.
- **Automated and browser checks** cover data boundaries and user-visible behavior. Touch emulation is useful for coverage. Physical-device checks are a separate release step.

## How planning works

For accounts with AI access, Atlas checks the account’s planning permissions and reserves a budget before contacting OpenAI. The model receives relevant training facts and eligible movements. Atlas checks the proposed roadmap and weekly workouts before offering a plan for review.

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

The public demo starts with a saved week and stops there. The [recorded walkthrough](USER_JOURNEY.md#watch-the-workflow) shows the longer flow, including check-in, with fictional data. Hockey is the first validation domain. Other audiences require independently reviewed training content and eligibility policies.

## Why recording details matter

A prescription, a measured set, a reported completion, and an unrecorded set represent different facts. Session closure is explicit. Corrections in the original record system preserve the relationship between the earlier entry and its updated meaning. That allows future programming to distinguish what was planned from what the athlete actually did.

The current sample player illustrates measured and timed entries, paired work, review and correction, and reopening a workout. Progress shows calendar dates and comparable movement history. The body map maps exercises to primary muscles for navigation and review.

## How we work

The founder leads product decisions, workout scenario evaluation, and hands-on testing. AI coding tools assist implementation and investigation. Each change starts with a concrete scenario and is checked against both the code and the workflow as experienced in the browser.

One early test caught the limits of checking a proxy. Scroll position was stable, but the workout card moved because another component changed size. Checking the card itself caught the issue. That experience shaped the emphasis on direct browser verification, scoped experiments, and preserving earlier evidence.

## Scope of the showcase

These captures document a local frontend preview with fictional training data. They do not establish production readiness or training outcomes. The original application and its records are outside this showcase. The muscle illustrations explain training coverage. See the [screenshot and recording guide](SCREENSHOTS.md) for capture provenance.
