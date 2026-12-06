# Why Atlas exists

[Project overview](README.md) · [User journey](USER_JOURNEY.md) · [Development approach](DEVELOPMENT.md)

## From competitive hockey to a software problem

I played hockey at the AAA and Junior A levels, where physical development involved balancing strength, power, acceleration, endurance, mobility and recovery around practices and games. A training plan had to make sense within the rest of the week.

Shoulder rehabilitation changed how I thought about that process. It made me more attentive to individual weaknesses, small improvements and the way separate pieces of work contribute to a larger goal. I carried that perspective back into training and became more deliberate about what I needed to improve.

Finding affordable training that reflected those circumstances was difficult. Personal coaching could be expensive, and the fitness apps I tried did not offer the sport-specific personalization I wanted. I wanted a system that could consider experience, equipment, season, schedule and previous performance together.

That became the starting question for Atlas. Could software make personalized training more accessible while remaining clear about the information it uses and the limits of its recommendations?

## A connected development process

Atlas is intended to support an ongoing relationship between a person and their training. A profile establishes context. A program organizes the work. Session records document what happened. A review then gives the next week a better starting point.

This requires care with small details. Equipment must belong to the right venue. A prescribed load and a recorded load are different facts. Missing work must remain missing. A correction should preserve the original record. These decisions affect whether future recommendations have a trustworthy basis.

Accessibility and affordability remain part of the motivation. The original Atlas uses programmed planning rules. The next version explores AI-assisted planning with independent checks so an athlete can see how training fits their goals and circumstances. The goal is a practical system whose recommendations can be examined and improved.

## Why begin with hockey?

Hockey offers a concrete first domain, informed by my own experience. It has recognizable seasonal demands, sport commitments and off-ice goals against which a training workflow can be examined.

Starting with one domain also makes the limits easier to state. Rules that make sense for a hockey pilot need evidence before they are applied to another sport or population. The shared platform handles identity, profile facts, scheduling, records and versioning. A domain package supplies the content and policies for a particular context.

## The long-term direction

The wider ambition is individualized physical development for people with different goals, bodies, abilities and circumstances.

| Future audience | What expansion would involve |
| --- | --- |
| Athletes in other sports | Sport-specific goals, season demands, exercise content and workload policies |
| Fitness enthusiasts | Reviewed pathways for goals such as strength, muscle development, conditioning and everyday activity |
| People with disabilities | Co-design, accessible interaction and exercise options grounded in individual capabilities and qualified review |
| People returning to activity after injury | Clear professional ownership, clinical governance where appropriate, privacy review and escalation pathways |

These are future directions. The current pilot remains focused on hockey off-ice performance. Each expansion would move through research, co-design, specification, expert review, scenario testing and a closed pilot before release. Rehabilitation would require its own clinical framework and professional oversight.

## My role

I began with high-school Python and limited experience building full-stack applications. AI coding tools made it possible to explore the idea while learning, but they also exposed how much judgment a project still needs from its owner.

I define the product direction and requirements, review generated workouts against realistic scenarios, test the interface and challenge results that do not match the intended experience. ChatGPT, Codex and other coding tools assist with implementation, investigation and iteration.

One lesson has been that a passing test is only as useful as the behavior it measures. In one workout-navigation investigation, the scroll position stayed stable while the card itself moved because surrounding content changed. The test had passed while the user-visible problem remained. Experiences like that have made direct observation and precise acceptance criteria central to how I work.

Atlas has strengthened my interest in computer science, engineering, software architecture and product development. It is an ongoing project through which I am learning to design and evaluate complex systems with greater independence.
