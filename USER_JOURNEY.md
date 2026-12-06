# The Atlas user journey

[Project overview](README.md) · [Screenshot guide](SCREENSHOTS.md) · [Story and vision](VISION.md) · [Development](DEVELOPMENT.md)

This gallery follows the running December 2026 frontend preview. The desktop and phone examples use fictional profiles and sample data. Individual screenshots can show different sample programs or weeks.

## 1. Set up an athlete profile

A fictional pilot sign-in opens setup. Choose Athlete and Hockey, or explore the General fitness pathway. Add training background, then confirm access, equipment, and usable space for each venue. The setup keeps the equipment at each place separate.

<p align="center">
  <a href="screenshots/current/locations-desktop.webp"><img src="screenshots/current/locations-desktop.webp" width="590" alt="Desktop location editor with training days, equipment categories, and venue access"></a>
  <a href="screenshots/current/training-path-phone.webp"><img src="screenshots/current/training-path-phone.webp" width="205" alt="Phone training-path choice with Athlete selected and Hockey shown"></a>
</p>

## 2. Set priorities and review Week 1

Choose preferred days and rank the goals that matter. Goals can tie. Select a program length. The week preview lets you open workout sections and read the proposed targets before saving a sample week.

<p align="center">
  <a href="screenshots/current/week-preview-desktop.webp"><img src="screenshots/current/week-preview-desktop.webp" width="590" alt="Desktop first-week proposal with sessions and main-work targets"></a>
  <a href="screenshots/current/goal-ranking-phone.webp"><img src="screenshots/current/goal-ranking-phone.webp" width="205" alt="Phone goal ranking with two priorities tied at the first rank"></a>
</p>

## 3. Open Today, Plan, and Roadmap

Today presents the selected session with Start, Resume, or Results where appropriate. The body map shows which groups the planned main work targets. Plan gives each session separate Preview and Start actions. Roadmap shows completed, current, and upcoming weeks in sequence.

<p align="center">
  <a href="screenshots/current/plan-desktop.webp"><img src="screenshots/current/plan-desktop.webp" width="590" alt="Desktop Plan view with workout sections and separate Preview and Start controls"></a>
  <a href="screenshots/current/roadmap-phone.webp"><img src="screenshots/current/roadmap-phone.webp" width="205" alt="Phone roadmap with completed, current, and upcoming weeks"></a>
</p>

## 4. Start or resume a workout

Read the full workout or start with the optional readiness check. You can work through the exercises, leave, and resume. The preview keeps one active workout in its browser state. Opening another session still gives you a path back to the workout you started.

<p align="center">
  <a href="screenshots/current/workout-preview-desktop.webp"><img src="screenshots/current/workout-preview-desktop.webp" width="590" alt="Desktop full workout preview with warm-up, support and main-work sections"></a>
  <a href="screenshots/current/resume-phone.webp"><img src="screenshots/current/resume-phone.webp" width="205" alt="Phone Today screen with a Resume prompt for an active workout"></a>
</p>

### Sets, timers, and supersets

Strength cards capture reps and weight. Timed exercises have a timer and confirmation step. A prescribed rest timer can be expanded, paused, and resumed. A superset lets you switch between the two exercise cards within one round.

<p align="center">
  <a href="screenshots/current/rest-desktop.webp"><img src="screenshots/current/rest-desktop.webp" width="590" alt="Desktop expanded paused rest timer within the workout card"></a>
  <a href="screenshots/current/superset-phone.webp"><img src="screenshots/current/superset-phone.webp" width="205" alt="Phone superset card with a switch to the paired side plank"></a>
</p>

## 5. Review the workout and see results

Review what was recorded, make corrections where needed, and explicitly finish. The results retain the recorded work and show incomplete work as such. A set with no entry supplies no measured result.

<p align="center">
  <a href="screenshots/current/workout-results-desktop.webp"><img src="screenshots/current/workout-results-desktop.webp" width="590" alt="Desktop workout results with incomplete status and recorded squat sets"></a>
  <a href="screenshots/current/workout-review-phone.webp"><img src="screenshots/current/workout-review-phone.webp" width="205" alt="Phone workout review with recorded progress, edit access, and Finish workout"></a>
</p>

## 6. Review Progress

Select a date in Calendar to find a saved workout. In Records, browse primary-muscle rankings or select a region on the body map. Open an exercise to compare historical sets, tap a chart point to inspect a workout, and swipe to the next movement. The recordings use seeded fictional history to show those comparisons.

<p align="center">
  <a href="screenshots/current/progress-chart-desktop.webp"><img src="screenshots/current/progress-chart-desktop.webp" width="590" alt="Desktop Progress view with Quads selected and a squat trend chart"></a>
  <a href="screenshots/current/progress-calendar-phone.webp"><img src="screenshots/current/progress-calendar-phone.webp" width="205" alt="Phone calendar highlighting a date with a saved fictional workout"></a>
</p>

[Desktop Progress recording](recordings/progress-desktop.mp4) · [Phone Progress recording](recordings/progress-phone.mp4) · [All Progress screenshots](SCREENSHOTS.md#progress)

## 7. Check in and prepare the next week

After the sample sessions close, rate the week's difficulty and review the next week's setup. Keep the usual schedule or make temporary edits to preferred days and venue access. Preview the next week before saving it. The same walkthrough can continue through a subsequent sample program.

<p align="center">
  <a href="screenshots/current/check-in-desktop.webp"><img src="screenshots/current/check-in-desktop.webp" width="590" alt="Desktop weekly check-in showing workout difficulty and next-week preference"></a>
  <a href="screenshots/current/next-week-setup-phone.webp"><img src="screenshots/current/next-week-setup-phone.webp" width="205" alt="Phone next-week setup with temporary schedule and equipment changes"></a>
</p>

## 8. Revisit Profile

Profile separates display preferences and training setup. The preview shows the current plan’s inputs with a lock, so you can read what the active program is based on. A weekly setup edit applies to that week.

<p align="center">
  <a href="screenshots/current/profile-desktop.webp"><img src="screenshots/current/profile-desktop.webp" width="590" alt="Desktop Profile with separate preferences and locked training setup"></a>
  <a href="screenshots/current/profile-phone.webp"><img src="screenshots/current/profile-phone.webp" width="205" alt="Phone Profile showing the active program's locked setup and display preferences"></a>
</p>

The preview uses fixed sample workouts and local browser records. The planned OpenAI integration would propose new work through an independently validated workflow. Real authentication, durable cross-device records, and production deployment remain separate work. [Technical direction](DEVELOPMENT.md)
