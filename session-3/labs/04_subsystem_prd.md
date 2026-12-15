# Lab 04 · Subsystem PRD v0.1 (team)

**Covers:** everything in Session 3 · **Time:** ~2–3 h as a team · **Deliver:** one PRD per team, PDF or link

Write the first version of the PRD for **your** subsystem of the Eastech Recruitment System, using the [PRD template](../templates/PRD_TEMPLATE.md). Version 0.1 doesn't need to be perfect. It needs to be **clear, honest about what you don't know yet, and built on evidence from Eastech.**

## What goes in (and where it comes from)
| PRD section | Built from |
|---|---|
| TL;DR | 2–4 sentences a busy Eastech manager can read in 30 seconds |
| Problem statement | Lab 01: the root problem + evidence from your interview |
| Users & jobs | Lab 02 Part 1: your JTBDs |
| Goals | Measurable outcomes, each with a number, a deadline and a source |
| Non-goals | Lab 02: your WON'Ts, plus anything you're explicitly *not* changing |
| Functional requirements | Lab 02 MUSTs and SHOULDs, written like Lab 03 (numbered, active, MUST) |
| Non-functional requirements | Performance, security & privacy, reliability, and for AI: observability, evaluation (the ship gate), safety |
| Interfaces | What you read from and write to the **shared database**, and which other subsystems depend on you |
| Success metrics | Primary, secondary and guardrail metrics |
| Edge cases & fallbacks | Lab 01 Part 2 edge-case questions, answered |
| Open questions | Each with an owner and a date |

## The boundary rule
A PRD says **what** and **why**. It does not say **how**. No database tables, no framework choices, no API code. Those go in the design doc next session. *(One exception: the data your subsystem shares with others, described in plain words, belongs under Interfaces, because the other four teams depend on it.)*

## Splitting the work (team of 5)
A suggestion, not a rule. Everyone reviews everything at the end, and **never review in private**: review together, out loud.
* **Discovery lead:** problem statement, evidence, open questions
* **User lead:** users & jobs, edge cases
* **Requirements lead:** functional requirements
* **Quality lead:** non-functional requirements and the ship gate
* **Integration lead:** interfaces with the other four subsystems, and the TL;DR

## How it will be reviewed
Eastech staff and your instructor review it together.

| Criterion | Weak | Strong |
|---|---|---|
| **Evidence** | "Users want…" | Every problem and goal points to something Eastech said or showed you |
| **Goals vs features** | "Goal: add AI ranking" | "Goal: 60% of each cohort get a first interview within 8 weeks of graduating (today: unknown, Eastech to share data)" |
| **Scope** | Everything is in | Clear non-goals and at least one WON'T agreed with Eastech |
| **Requirements** | Vague, passive, untestable | Numbered, active, each one testable |
| **AI quality & safety** | "The AI will be accurate" | A ship gate (test set + pass bar), at least one safety rule, and a human approval point |
| **Interfaces** | Not mentioned | Says what it reads and writes, and who depends on it |
| **Honesty** | Guesses written as facts | Unknowns sit under Open questions with an owner |

## Before you submit
- [ ] TL;DR fits in 4 sentences
- [ ] Every goal has a number, a deadline and a source
- [ ] At least 3 non-goals
- [ ] Every requirement is numbered (FR-x / NFR-x) and testable
- [ ] A ship gate for the AI part, and at least one human approval point
- [ ] Interfaces with the shared database and other subsystems
- [ ] Open questions with owners and dates
- [ ] No "how" (no schemas, no frameworks) except the shared data in plain words
