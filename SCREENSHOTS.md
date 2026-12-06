# Screenshot guide

This page documents the earlier rules-based application. See the [approved frontend and proposed planning direction](USER_JOURNEY.md) for the new design.

[Project overview](README.md) · [Full user journey](USER_JOURNEY.md)

The refreshed gallery was prepared on November 29, 2026. It combines captures of the running local application with examples rendered from current application components. Every account, profile, workout and performance value shown is fictional. Different images show different demonstration states, rather than one person's continuous training history.

## Running application

The homepage and sign-in captures use public routes. The signed-in views use an existing isolated fictional account and read-only navigation. The capture did not save training answers, start a workout, record a set or finish a session. Ordinary authentication created a test login session.

| Image | View |
| --- | --- |
| [Homepage](screenshots/home.jpg) | Public introduction and product navigation |
| [Homepage calendar](screenshots/home-calendar.jpg) | Interactive sample calendar and workout history |
| [Homepage body map](screenshots/home-body-map.jpg) | Public exercise-library exploration |
| [Sign-in](screenshots/sign-in.jpg) | Invited email and password access |
| [Today](screenshots/today.jpg) | Next workout and active-week overview |
| [Saved program](screenshots/program-week.jpg) | Accepted fictional week and session cards |
| [Workout order](screenshots/workout-order.jpg) | Available session in the running application |
| [Calendar](screenshots/calendar.jpg) | Signed-in Progress calendar |
| [Recorded workouts](screenshots/workout-history.jpg) | Finished sessions in a separate fictional test account |
| [Selected body region](screenshots/body-map.jpg) | Planned work associated with Quads |
| [Mobile Today](screenshots/mobile-today.jpg) | Phone-width layout of the same application |

## Component examples

These screens use the application's current components, styles and fictional data with inert persistence actions. They let the gallery show setup, review and session states without changing the existing account. They demonstrate interface behavior and do not independently prove database acceptance.

The workout and proposal examples render an actual accepted fictional plan read from the current local backend. The intake, location, goal and weekly-answer examples use a separate fictional profile. The weekly-answer example illustrates the current form without issuing or saving a successor plan.

| Image | View |
| --- | --- |
| [About you](screenshots/setup-about.jpg) | Initial guided intake |
| [Your usual week](screenshots/profile-week.jpg) | Season, sport commitments and availability |
| [Where you train](screenshots/profile-locations.jpg) | Location overview |
| [Gym equipment](screenshots/location-equipment.jpg) | Expanded location, capabilities and access days |
| [Program goals](screenshots/program-goals.jpg) | Training priority and duration selection |
| [Proposal review](screenshots/program-proposal.jpg) | Review interface rendering the fictional native plan |
| [Session overview](screenshots/session-overview.jpg) | Workout order before entering a task |
| [Warm-up](screenshots/session-warmup.jpg) | Routine guidance and controls |
| [Strength set](screenshots/session-strength.jpg) | Target, reps, load and saving control |
| [Timed hold](screenshots/session-hold.jpg) | Plank target and completion reporting |
| [Session review](screenshots/session-review.jpg) | Summary and explicit finish |
| [Weekly check-in](screenshots/weekly-check-in.jpg) | Current response and normal-week choice |
| [Weekly adjustments](screenshots/weekly-adjustments.jpg) | Upcoming schedule and location changes |
| [Mobile session](screenshots/mobile-session.jpg) | Phone-width set entry |

## Earlier development gallery

The original October 3–4, 2026 captures remain available as a record of the interface's development. The current tour uses the refreshed gallery above.

| Earlier image | View |
| --- | --- |
| [Athlete setup](screenshots/athlete-setup.jpg) | Earlier intake layout |
| [Week review](screenshots/week-review.jpg) | Earlier first-week proposal |
| [Today and map](screenshots/today-body-map.jpg) | Earlier dashboard and body visualization |
| [Strength session](screenshots/strength-session.jpg) | Earlier logging layout |
| [Speed and power](screenshots/speed-power.jpg) | Earlier acceleration and jump examples |

All images link to their full-size files. Body-map illustrations are exercise-navigation aids and are not measurements of an individual's anatomy, recovery or training response. Asset information is summarized in [Development](DEVELOPMENT.md#visual-assets).
