# Project Atlas

**Personalized physical development, connected from the first profile to the next training week.**

Atlas brings an athlete's background, goals, schedule, equipment and recorded training into one workflow. The first pilot focuses on hockey off-ice performance. The longer-term ambition is to make individualized training more accessible across sports, general fitness and adaptive physical activity.

[Explore the full user journey](USER_JOURNEY.md) · [The story and vision](VISION.md) · [How it is built](DEVELOPMENT.md) · [Screenshot guide](SCREENSHOTS.md)

[![Today on a phone and desktop](walkthrough/Light/v10-active.webp)](USER_JOURNEY.md)

Atlas is a working local prototype under active development. This showcase uses fictional profiles and demonstration states. Training policies are experimental and still require qualified review before real-athlete use.

## Built from an athlete's experience

I started Atlas after competing in hockey at the AAA and Junior A levels. Training involved more than getting stronger. Speed, power, conditioning, mobility, recovery and the demands of the hockey season all had to fit together.

During shoulder rehabilitation, I became more aware of how individual limitations and small improvements shape a larger goal. I wanted that same attention to detail in everyday training, but personalized coaching was expensive and the apps I tried did not reflect enough of my circumstances. Atlas began as an attempt to close that gap. [Read the project story](VISION.md)

## Current direction

The approved screens in the walkthrough pair phone and desktop views. They use fictional examples. Some frames illustrate intended interactions or future services. The connected frontend currently uses example workouts and browser-local saves. Account access, cloud sync and AI-assisted planning are future work.

The proposed planner would build a roadmap and Week 1 together. Each subsequent week would use the latest check-in, available equipment and saved training history. Atlas would validate proposals and ask the user to review them before saving. Earlier accepted weeks would remain intact.

[Browse all ten chapters](USER_JOURNEY.md)

## Earlier rules-based prototype

The screens and sign-in workflow below document the separate, earlier application.

```mermaid
flowchart LR
    A[Discover Atlas] --> B[Account access]
    B --> C[Build a profile]
    C --> D[Choose goals]
    D --> E[Review a program]
    E --> F[Train and record]
    F --> G[Review progress]
    G --> H[Weekly check-in]
    H --> E
```

### Start with the person

Invited users sign in with their email and password, then establish their training context through three connected sections. **About you** covers training background. **Your usual week** captures availability and sport commitments. **Where you train** records each location's own equipment, access days and usable space.

| Account access | Guided profile setup |
| --- | --- |
| [![Atlas email and password sign-in](screenshots/sign-in.jpg)](screenshots/sign-in.jpg) | [![The About you step of Atlas profile setup](screenshots/setup-about.jpg)](screenshots/setup-about.jpg) |

### Turn context into a plan

Program setup offers a main training focus, compatible secondary priorities and a choice of one to four training weeks. The planner checks the supported context and prepares a proposal for the athlete to review before saving. The accepted plan becomes the reference for execution and future review.

| Goals and program length | A saved training week |
| --- | --- |
| [![Six training priorities and program length choices](screenshots/program-goals.jpg)](screenshots/program-goals.jpg) | [![The signed-in Plan page with a saved fictional training week](screenshots/program-week.jpg)](screenshots/program-week.jpg) |

### Follow the session, one task at a time

The session interface brings workout order, warm-up guidance, exercise targets, set entry and timers together. Reps and loads, reported completion and unrecorded work retain their own meanings. Athletes can revisit entries, correct mistakes and explicitly finish a session.

[![Atlas workout interface showing an exercise target and set-entry controls](screenshots/session-strength.jpg)](screenshots/session-strength.jpg)

### See the week and the work behind it

**Today** highlights the next workout. **Plan** organizes the accepted week. **Progress** combines a calendar with workout history and exercise records. The interactive **body map** connects muscle regions to planned and recorded work, making training coverage easier to explore.

| Training calendar | Interactive body map |
| --- | --- |
| [![The Atlas Progress calendar](screenshots/calendar.jpg)](screenshots/calendar.jpg) | [![A selected muscle region and its associated planned work](screenshots/body-map.jpg)](screenshots/body-map.jpg) |

The map illustrates exercise associations. Its totals describe training records and planned sets. They do not establish muscle growth, fatigue, injury risk or readiness.

### Review before the next week

The weekly check-in lets the athlete report their current response and update the coming week's availability, sport commitments and locations. The next proposal uses the saved context and training evidence, while earlier accepted weeks and correction history remain available.

[![Atlas weekly check-in with response and usual-week controls](screenshots/weekly-check-in.jpg)](screenshots/weekly-check-in.jpg)

The [earlier walkthrough](EARLIER_JOURNEY.md) covers location setup, program review, warm-ups, timed holds, session closure, mobile use and weekly adjustments.

## Hockey first. A wider purpose.

Hockey provides a concrete starting point for developing the planning, recording and review loop. Atlas separates these shared foundations from sport-specific content and training policies.

The long-term vision includes athletes in other sports, fitness enthusiasts, people with disabilities and people returning to activity after injury. These audiences need their own research, co-design, accessibility work and professionally reviewed policies. Injury-related and rehabilitation offerings would require separate clinical governance. [Explore the roadmap and boundaries](VISION.md#the-long-term-direction)

## Building and learning

I lead the product direction, requirements, training-scenario review and hands-on testing. My background began with high-school Python, and Atlas has become a way to learn how interfaces, software architecture, databases and reliable workflows fit together. AI coding tools, including ChatGPT and Codex, assist with implementation and investigation.

The application uses **Next.js, React, TypeScript, Supabase and PostgreSQL**. Its planning logic is programmed and versioned. AI-assisted development and the application's runtime are separate parts of the project. [Read the development approach](DEVELOPMENT.md)

## Project status

Local workflows include account access, profiling, program preview and acceptance, workout logging, progress views and weekly continuation. Their quality, performance and integration continue to be refined. Qualified programming review, broader usability testing and production release preparation remain ahead.

This repository presents the product and development story. The application source is maintained separately. The images combine the running local application with clearly identified examples rendered from its current components. They represent several fictional states. Image provenance and the earlier gallery are documented in [the screenshot guide](SCREENSHOTS.md).
