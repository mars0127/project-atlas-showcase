# Earlier rules-based prototype

[See the current walkthrough](USER_JOURNEY.md)

[Project overview](README.md) · [Story and vision](VISION.md) · [Development](DEVELOPMENT.md)

Atlas connects setup, planning, execution and review so that information entered at one stage has a purpose in the next. The screens below show the current local prototype and illustrative states made with its current components. All profiles and training records shown are fictional. Component examples demonstrate the interface with inert saving actions. [Image provenance](SCREENSHOTS.md)

## Discover the product

The homepage introduces off-ice hockey training, then lets visitors explore a sample week, workout interaction, calendar, history and body map. Visitors can understand the training loop before receiving account access.

[![Atlas homepage with product navigation and training photography](screenshots/home.jpg)](screenshots/home.jpg)

The public sample uses demonstration data. It is an introduction to the experience, rather than a personalized prescription for the visitor.

## Get account access

The current pilot uses invitations and a provided email and password. Account identity is separate from training answers. Signing in opens the athlete's saved workspace without asking them to recreate their goals or profile.

[![Invited-user email and password sign-in](screenshots/sign-in.jpg)](screenshots/sign-in.jpg)

Public self-registration is outside the current pilot. Guided training setup begins once an invited user has access.

## Establish the athlete's starting context

### About you

Training experience, recent training, instruction and the current pilot's eligibility questions establish the starting context. Familiarity with exercise and current training consistency are distinct pieces of information. The interface also offers optional presentation preferences.

[![The first profile-setup step with training-background fields](screenshots/setup-about.jpg)](screenshots/setup-about.jpg)

### Your usual week

Availability sits alongside season context, practices or skates, games and team strength work. This helps Atlas account for training outside the application when it considers the off-ice week. A stated zero and an unanswered field remain different facts.

[![Usual-week profile with season, weekly commitments and available days](screenshots/profile-week.jpg)](screenshots/profile-week.jpg)

### Where you train

Each location has its own environment, equipment, space and access days. A gym, home and outdoor field can offer different capabilities. A session should use what is available at its assigned location.

[![Profile locations with a fictional gym and location controls](screenshots/profile-locations.jpg)](screenshots/profile-locations.jpg)

Equipment and space are specific inputs. For example, a trap bar and plates are independent selections, and the planner must not silently combine equipment from different venues. Availability at the venue also needs to overlap the athlete's possible training days.

[![A gym's equipment and access-day configuration](screenshots/location-equipment.jpg)](screenshots/location-equipment.jpg)

Profile navigation connects the three sections. During an active program, plan-dependent answers remain tied to that program. Weekly changes belong in the weekly review, while supported presentation preferences can be edited separately.

## Choose the focus of a program

Program setup presents six priorities.

| Priority | Intended emphasis |
| --- | --- |
| Strength | Building force-producing capacity through strength work |
| Power | Explosive movement |
| Speed | Acceleration and speed work |
| Conditioning | Physical work capacity |
| Muscle development | Muscle-building work |
| All-round development | A balance of strength, athletic work and conditioning |

The athlete chooses one to four training weeks and, where compatible, a secondary focus. The planner checks the selected goal against the supported profile, available schedule and location capabilities before a proposal can be accepted.

[![Main goal cards and one-to-four-week program selection](screenshots/program-goals.jpg)](screenshots/program-goals.jpg)

## Review and accept the proposal

The first proposal brings together session dates, assigned locations, exercises, set targets, effort and rest. The athlete reviews the proposed week before explicitly saving it. An accepted plan retains the profile and policy versions used to create it.

[![The program review interface presenting a fictional native plan before acceptance](screenshots/program-proposal.jpg)](screenshots/program-proposal.jpg)

Plan then becomes the working view of that accepted week, with each workout available from its scheduled entry.

[![A saved training week with its session cards](screenshots/program-week.jpg)](screenshots/program-week.jpg)

An unavailable plan should lead to a specific issue to resolve, such as incompatible availability or an incomplete training context. Unknown equipment or missing training history cannot be treated as confirmed facts to make a proposal fit.

## Know what to do today

Today puts the next workout and the active week's progress in reach. Workout completion reflects explicitly finished sessions. Saved sets remain a separate measure of recorded work.

[![The Today page with a next-workout card and weekly training summary](screenshots/today.jpg)](screenshots/today.jpg)

## Follow a guided workout

### See the order

The workout overview provides the sequence and the remaining work. Warm-up, athletic work, main work, supporting work, conditioning and cool-down appear as the accepted session requires. The order belongs to the prescribed workout.

[![Workout order for a fictional native program](screenshots/session-overview.jpg)](screenshots/session-overview.jpg)

### Prepare for the session

The warm-up presents movement guidance and a completion control. Optional routine completion stays distinct from measured performance in the main workout. Cool-down uses the same guided routine pattern at the end.

[![Warm-up instructions and routine controls](screenshots/session-warmup.jpg)](screenshots/session-warmup.jpg)

### Work through each set

The active exercise shows the current target and the entry appropriate to that task. Strength work can record reps, load and units. Rest and exercise timers support the session, while set indicators show which records have been saved.

[![Native strength exercise with set targets, reps, load and saving controls](screenshots/session-strength.jpg)](screenshots/session-strength.jpg)

A timed hold can use a completion report when that exercise's recording policy permits it. Reporting completion preserves the prescribed target as context. It does not invent a measured duration or load.

[![A timed plank's set-completion interface](screenshots/session-hold.jpg)](screenshots/session-hold.jpg)

Corrections and Undo retain the earlier entry and its relationship to the replacement. Additional sets have their own records and remain separate from the prescribed work.

### Review and finish

The session review summarizes what was recorded and what remains unrecorded. Finishing is an explicit action. Closing a session cannot fill in missing sets or turn an unchecked task into measured performance.

[![Session review and finish controls](screenshots/session-review.jpg)](screenshots/session-review.jpg)

## Explore progress

### Calendar and workout history

Progress gives the training record a calendar context. Selecting a date or workout connects the schedule to the corresponding session history. Exercise records provide another way to revisit saved performance.

[![Progress calendar with scheduled fictional sessions](screenshots/calendar.jpg)](screenshots/calendar.jpg)

In a separate fictional test account, finished workouts show measured sets and completion reports separately. The Exercise records view provides a way to inspect saved work by movement.

[![Finished fictional workouts with measured-set and completion-report totals](screenshots/workout-history.jpg)](screenshots/workout-history.jpg)

### Body map

The interactive map links body regions to associated exercises and training records. Front and back views, region selection and zoom controls make it possible to explore the plan visually. Planned work and recorded work are presented as distinct views.

[![Selected Quads region with associated planned work](screenshots/body-map.jpg)](screenshots/body-map.jpg)

The associations are an experimental navigation aid. A multi-joint exercise can relate to several regions. The display does not measure recovery, muscle growth or readiness for another session.

## Review the upcoming week

The weekly check-in asks how the athlete feels about the coming week and whether their usual context still applies. The athlete can keep the normal week or make a temporary adjustment.

[![Weekly check-in with response and normal-week choices](screenshots/weekly-check-in.jpg)](screenshots/weekly-check-in.jpg)

Adjustments cover the coming week's season context, sport commitments, possible training days and available locations. These answers provide dated planning context while preserving the original profile and earlier accepted weeks.

[![Weekly adjustments with schedule and available-location controls](screenshots/weekly-adjustments.jpg)](screenshots/weekly-adjustments.jpg)

The next proposal considers recorded work, current circumstances and the applicable policy. Progression is evidence-dependent, with holds and review states where the supported rules require them. A changed dropdown or a completed timer alone cannot establish readiness to increase training.

Training weeks use local dates. Upcoming weeks can be previewed, and activation follows the applicable review and session-closure checks. A late continuation can extend the calendar span while preserving earlier dates and records.

## Use it on a phone

Mobile uses the same underlying plan and record, with a compact main navigation and focused workout controls. Desktop makes room for wider calendars and side-by-side information. Both need deliberate testing for navigation, touch interaction, readable targets and stable saving feedback.

| Today on mobile | A set on mobile |
| --- | --- |
| [![Mobile Today page](screenshots/mobile-today.jpg)](screenshots/mobile-today.jpg) | [![Mobile workout set entry](screenshots/mobile-session.jpg)](screenshots/mobile-session.jpg) |

The local prototype continues to receive usability and performance work. These screens show the product's workflow and current interface. They are not evidence of training outcomes in real athletes.
