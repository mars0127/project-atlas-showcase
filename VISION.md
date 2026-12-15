# Why I built Atlas

[Overview](README.md) · [Walkthrough](USER_JOURNEY.md) · [Gallery](SCREENSHOTS.md) · [Founder story](VISION.md) · [How it works](DEVELOPMENT.md)

## One question for two kinds of training

What should I do with the time I have this week? Someone trying to get stronger might have three evenings and a pair of dumbbells. An athlete might have a full gym and only two free days between practices. I want Atlas to help both people see a plan they can follow, record what happened and decide how to approach the next week.

[![A general fitness example with strength, muscle building and cardio ranked in order](screenshots/current/goals-desktop.webp)](USER_JOURNEY.md#choose-a-training-path)

## Where the idea came from

When I played AAA and Junior A hockey, getting stronger was only one part of the job. I wanted to get faster, build endurance and still have enough left for the next game. A workout could look great on paper and be a poor fit for the week I actually had.

Shoulder rehabilitation changed the way I looked at progress. I started paying attention to individual weaknesses and small improvements that were easy to miss when I only thought about the end goal.

I wanted someone to consider all of that together. Individual coaching was expensive, and the fitness apps I tried rarely accounted for my sport, season and equipment in the same plan.

**Could I make that kind of planning more accessible, especially for someone training on their own?**

[![A sample hockey session with field access, warm-up movements and a workout preview](screenshots/current/hockey-preview-desktop.webp)](USER_JOURNEY.md#choose-a-training-path)

## What I want Atlas to remember

A person can have a usual gym and spend next week somewhere else. They can plan four sets and finish three. They can complete everything and still feel that the week was too difficult.

Those differences matter to me. I want someone to be able to tell Atlas what changed, look back at what they actually did and understand the next plan before they commit to it.

The original version used a rules-based planner. The current pilot brings AI-assisted planning together with a workout log, exercise history and a weekly check-in. General fitness and athlete training share those tools. The athlete path adds sport-specific choices, starting with hockey.

## Where I want to take it

- **More sports.** Work with athletes and coaches to understand the demands of each sport, from competition schedules to the spaces people train in.
- **Everyday fitness.** Make it easier to keep going through a busy week, a change in equipment or time away from training.
- **People with disabilities.** Design the experience alongside the people who will use it, from accessible controls to exercise choices that reflect individual capabilities.
- **People returning after injury.** Explore that work with qualified professionals and separate clinical oversight. The current pilot does not provide rehabilitation or medical clearance.

## Building it while learning

I started with high-school Python and little experience building a full application. I use AI coding tools to help implement and investigate ideas. I decide what the product should do, test the experience and challenge the results.

One test taught me a lesson I still use. It said the page stayed still after saving a set. On the phone, the workout card jumped. We had measured the scroll position, but the content above the card had changed height. The better question was whether the next control stayed where the user expected it.

[Try the sample week →](https://atlas-private-pilot-flame.vercel.app/#workout) · [How Atlas works](DEVELOPMENT.md)
