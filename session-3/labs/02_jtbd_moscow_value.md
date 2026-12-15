# Lab 02 · Jobs To Be Done, MoSCoW & VALUE (no code)

**Covers:** structuring the need and prioritising it · **Time:** ~40 min · **Deliver:** team backlog (goes into your PRD)

## Part 1 · Write the jobs (15 min)
Write **one JTBD for each of the three users** your subsystem serves: a **candidate**, a **recruiter** and a **hiring manager**. If one of them never touches your subsystem, say so and explain why.

> **When** [circumstance], **I want to** [job], **so I can** [outcome], **without** [pain point].

*Example (recruiter, Match):* **When** a new job opens and hundreds of CVs arrive, **I want to** get a ranked shortlist of the strongest candidates, **so I can** start interviews within two days, **without** reading every CV by hand.

**Check each JTBD:**
* Is the "job" free of any technology? ("I want a chatbot" is a feature, not a job.)
* Could you measure the outcome?
* Did it come from your Eastech interview, or did you guess? Mark guesses.

## Part 2 · Build the backlog (10 min)
List **10 things** your subsystem could do. Write each as a short capability ("Rank applicants against must-have skills"), not a task ("Set up the database").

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
| Rank applicants against the job's must-have skills | MUST | Without it there is no Match |
| Show a short reason for every ranking | MUST | Recruiters won't trust a rank they can't check |
| Filter by start date and location | SHOULD | Big time-saver, but ranking still works without it |
| Suggest other open jobs that fit a candidate | COULD | VALUE check: uncertainty high, nobody asked for it yet |
| Auto-reject without a human review | WON'T | Fairness and trust risk. A human always decides |

**The honesty rule:** if more than half your items are MUST, you haven't prioritised. Move some down and write why.

## Before you submit
- [ ] Three JTBDs (or a reason a user doesn't apply), with guesses marked
- [ ] A backlog of 10 capabilities
- [ ] Every item has a MoSCoW label, VALUE scores and a one-line reason
- [ ] At least one WON'T, agreed (or to be agreed) with Eastech
