# How Atlas works

[Overview](README.md) · [Walkthrough](USER_JOURNEY.md) · [Gallery](SCREENSHOTS.md) · [Founder story](VISION.md) · [How it works](DEVELOPMENT.md)

The general fitness and athlete paths use the same workout player and history. A gym user can plan around available equipment. An athlete can also enter the demands of a sport.

**Follow one set through Atlas.** The plan calls for a barbell back squat. You log five reps at 140 lb. Later, you can open the workout by date and see what you lifted. The target and the entry each have a job.

| System | What it does for you |
| --- | --- |
| Profile and planning | Brings your priorities, usual schedule and locations together. On eligible accounts, AI helps draft a roadmap and weekly sessions. Atlas checks the proposal before you review it. |
| Exercise library | Connects a movement to its equipment, space and logging controls. A squat takes reps and weight. A bike interval gets a timer. |
| Workout player | Keeps your place as you log sets, move between paired exercises or resume a session. You can review entries before finishing. |
| Training history | Connects completed work to the calendar, muscle map and exercise charts. The map shows training activity, not a measurement of muscle growth. |
| Weekly check-in | Pairs the training record with your feedback and any temporary schedule changes. You preview the proposed week before starting it. |

[![A set saved at 140 pounds, with the next squat set ready to enter](screenshots/current/saved-desktop.webp)](USER_JOURNEY.md#start-a-workout-and-come-back-to-it)

## Behind the screen

The web app runs on Vercel. Supabase handles sign-in and stores training records. For accounts with planning enabled, Atlas uses the OpenAI API to help draft programs. The shared Showcase 1 login uses an existing plan with AI generation switched off.

This repository contains the public tour and media. The application source, exercise catalogue and planning logic stay private.

[Explore the live sample](https://atlas-private-pilot-flame.vercel.app/#workout) · [See the full journey](USER_JOURNEY.md)
