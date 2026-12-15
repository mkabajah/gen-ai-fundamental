# Lab 02 · Jobs To Be Done, MoSCoW & VALUE (no code)

**Covers:** structuring the need and prioritising it · **Time:** ~40 min · **Deliver:** team backlog (goes into your PRD)

## Part 1 · Write the jobs (15 min)
Write **one JTBD for each user** your subsystem serves. The platform has four kinds of users: **trainees**, **referrers** inside companies, **mock interviewers** from companies, and **Eastech staff**. Write at least three. If a user never touches your subsystem, say so and explain why.

> **When** [circumstance], **I want to** [job], **so I can** [outcome], **without** [pain point].

*Example (trainee, Match):* **When** I finish my Eastech training, **I want to** see the open jobs that fit my skills, **so I can** apply to the right ones within a week, **without** searching 20 company sites by hand.

**Check each JTBD:**
* Is the "job" free of any technology? ("I want a chatbot" is a feature, not a job.)
* Could you measure the outcome?
* Did it come from your Eastech interview, or did you guess? Mark guesses.

## Part 2 · Build the backlog (10 min)
List **10 things** your subsystem could do. Write each as a short capability ("Match each trainee to jobs by required skills"), not a task ("Set up the database").

## Part 3 · Prioritise with MoSCoW, then filter with VALUE (15 min)
Give each item a MoSCoW label, then score it 1–5 on each VALUE dimension.

| # | Capability | MoSCoW | Value | Adoption | Level of effort | Uncertainty | Exposure | Why this label |
|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | |
| … | | | | | | | | |
| 10 | | | | | | | | |

* **MUST:** the release fails without it.
* **SHOULD:** important, but the release still works without it.
* **COULD:** only if time allows.
* **WON'T (this cycle):** agreed with the client, then dropped on purpose.

*Worked example (from the slides, Match subsystem):*

| Capability | MoSCoW | Reason |
|---|---|---|
| Match each trainee to open jobs by required skills | MUST | Without it there is no Match |
| Show a short reason for every match | MUST | Trainees won't trust a match they can't understand |
| Filter by location and remote work | SHOULD | Big time-saver, but matching still works without it |
| Suggest a referrer at the hiring company | SHOULD | High value, but needs the referrer network in place first |
| Suggest stretch jobs plus the training that closes the gap | COULD | VALUE check: uncertainty high, nobody asked for it yet |
| Auto-apply on a trainee's behalf | WON'T | Trust risk. The trainee always decides |
| Message referrers without the trainee's OK | WON'T | Privacy and consent risk |

**The honesty rule:** if more than half your items are MUST, you haven't prioritised. Move some down and write why.

## Before you submit
- [ ] Three JTBDs (or a reason a user doesn't apply), with guesses marked
- [ ] A backlog of 10 capabilities
- [ ] Every item has a MoSCoW label, VALUE scores and a one-line reason
- [ ] At least one WON'T, agreed (or to be agreed) with Eastech
