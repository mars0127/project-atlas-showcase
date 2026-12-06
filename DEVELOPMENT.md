# How Atlas is being built

This page documents the earlier rules-based application. See the [approved frontend and proposed planning direction](USER_JOURNEY.md) for the new design.

[Project overview](README.md) · [User journey](USER_JOURNEY.md) · [Story and vision](VISION.md)

Atlas is a full-stack local prototype. The public showcase explains its product behavior and development approach. Application source, private test infrastructure and account material are maintained separately.

## Technical foundation

| Layer | Purpose |
| --- | --- |
| Next.js and React | Public pages, signed-in workflows and interactive training screens |
| TypeScript | Explicit contracts between profile, planning, execution and history |
| Supabase Auth | Account identity and authenticated access |
| PostgreSQL | Profile revisions, accepted plans, workout records and correction relationships |
| Programmed planning policies | Eligibility, scheduling, exercise selection and evidence-dependent progression |
| Automated checks and browser review | Scenario coverage, integration checks and direct verification of the user experience |

AI coding tools assist development. The planning runtime uses programmed rules and versioned contracts. This provides a way to trace a recommendation back to the facts and policy that produced it.

## How profile facts reach a plan

```mermaid
flowchart TD
    A[Saved profile facts and revisions] --> D[Versioned input mapping]
    B[Goals and dated weekly context] --> D
    C[Effective workout history] --> D
    D --> E[Eligibility and scheduling]
    E --> F[Program proposal]
    F --> G[Independent validation and source checks]
    G --> H[Explicit acceptance]
    H --> I[Versioned plan and guided execution]
    I --> J[Raw records and linked corrections]
    J --> C
```

The mapping preserves the original answers while deriving the information needed for planning. Unknown equipment cannot become confirmed equipment. Missing history cannot establish consistent training. Location capabilities must be evaluated within the assigned venue.

The proposal and accepted record carry their relevant versions. Validation checks consequential plan decisions and source consistency before acceptance. Historical programs keep the interpretation under which their records were created.

## Recording what actually happened

Atlas separates prescribed targets, measured entries, reported completion and unrecorded work. Session closure is explicit. Corrections and Undo link to earlier events so that the history can explain both the original entry and its replacement.

This matters when an athlete reports finishing a hold, adds an extra set, corrects a load or leaves part of a session incomplete. Those actions have different meanings for later review. Retry behavior also needs to preserve one intended command when a save response is lost.

## Development practice

The workflow has evolved from short implementation prompts into a more structured process.

1. Define the user problem and the observable outcome.
2. Inspect the owning source and the affected workflow.
3. Translate the intended behavior into a bounded implementation brief.
4. Implement with AI coding assistance and engineering review.
5. Run the relevant source, type, scenario, component or database checks.
6. Verify the actual browser behavior on desktop and mobile.
7. Preserve the result, its evidence and any remaining failure or limitation.

The owner leads product decisions, training-scenario review and hands-on testing. Automated reports inform that review, and their conclusions are checked against what the application actually does.

## Problems that shaped the project

**A program can be valid without being useful.** A schema-valid workout still needs a realistic balance of exercises, dose, frequency, recovery and time for its athlete context. Training-policy decisions require qualified review in addition to software checks.

**The interface is a connected workflow.** A successful save must lead to the right next step. A session must be resumable. A calendar entry and a Today link must refer to the same workout. Mobile controls need their own layout and interaction checks.

**Tests need to measure the intended outcome.** Checking scroll position alone missed a visible workout-card shift. Direct observation exposed the gap and led to more relevant verification of the element's position.

**History is part of the product.** Replacing a program, correcting an entry or renewing a week must preserve the earlier accepted context and training record. Data integrity influences both the architecture and the experience.

## Current verification limits

Local account access, program acceptance, set recording, corrections, session closure and weekly continuation have been exercised through focused checks. Coverage belongs to specific versions, scenarios and test states. A passing isolated suite does not establish complete application readiness, acceptable hosted performance or training effectiveness.

Performance, wider regression coverage, usability and production installation remain active engineering concerns. The project has not established public deployment, external adoption or comprehensive validation of its training policies. The screenshot gallery demonstrates software behavior with fictional inputs and does not represent athlete outcomes.

## Visual assets

The body illustration is a navigation aid. MakeHuman Community graphical assets used by the application are distributed under CC0. The application also includes Three.js-related attribution. Original asset notices remain with the application. This gallery does not reproduce an individual's body scan or medical data.

The [screenshot guide](SCREENSHOTS.md) records how each published image was produced, including the distinction between the running application, component examples and the earlier development gallery.
