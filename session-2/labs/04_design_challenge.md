# Lab 04 · Design challenge: an AI recruitment assistant (no code)

**Covers:** both sessions · **Time:** ~45 min · **Deliver:** 2–4 pages or about 8 slides

This is the skill the whole session was about: **hear a requirement → name the layer it needs.** You don’t build anything. You design it and defend every choice.

## The scenario
A recruitment company wants an AI assistant for its recruiters.
* 100,000+ CVs, mostly PDFs, in Arabic and English
* Thousands of open jobs, changing every day
* Each recruiter has preferences (“I only want candidates who can start this month”)
* Company policies: privacy rules, which data may never be used to rank people
* Existing systems: an ATS (applicant tracking system), email and calendar
* Multi-step work: shortlist candidates → email them → book interviews

## Part 1 · Map the requirements (the core of the homework)
For **each** requirement below, fill one row.

| Requirement | Problem | Layer / technology | Why this one | Trade-off or next limitation |
|---|---|---|---|---|
| Answers must follow the recruiter’s format every time | | | | |
| Search 100,000 CVs by meaning, not keywords | | | | |
| Jobs change daily | | | | |
| Remember each recruiter’s preferences | | | | |
| Read and update the ATS | | | | |
| The same ATS connection is needed by 3 different AI apps | | | | |
| Shortlisting must follow the company’s screening procedure | | | | |
| “Shortlist, email and book interviews” in one go | | | | |
| Never email a candidate without a human’s OK | | | | |
| Know whether the system is getting better or worse | | | | |

*Example row:* Jobs change daily → the model’s knowledge is frozen → **RAG** over the jobs database → retrieval brings today’s jobs into context without retraining → re-index on every change, and bad retrieval means a confident wrong answer.

## Part 2 · Draw the architecture
One picture. Start from the *master architecture* slide: user → harness → model, with your choices around it. Label every box with the requirement it serves.

## Part 3 · Bonus
Remove one component. What breaks? Can something else partly replace it?

## How it will be reviewed
| Criterion | Weak | Strong |
|---|---|---|
| **Requirement → layer** | Lists technologies | Every component points to a requirement in Part 1 |
| **Why** | “Because it’s best practice” | Names the limitation of the simpler option |
| **Trade-offs** | None, or “it may be slow” | Specific: cost, latency, privacy, failure modes |
| **Safety** | Not mentioned | At least one guardrail and a human approval point |
| **Quality** | “We’ll test it” | At least 3 test questions and what a correct answer looks like (evals) |

## Before you submit
- [ ] All 10 rows in Part 1 are filled, including the trade-off column
- [ ] Every box in the drawing has a label that points to a requirement
- [ ] You marked where a human must approve
- [ ] You wrote 3 test questions that would catch a lazy design

## What a strong answer looks like
* Every component is there **because of a requirement**, not because it sounds advanced.
* Trade-offs are honest: cost, latency, privacy, things that can go wrong.
* At least one guardrail and one way to measure quality (evals).

You’ll build pieces of this for real in the RAG, MCP and agents lectures later in the course.
