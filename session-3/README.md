# Session 3 · From discovery to a PRD

**The engineer in the AI era · The Forward Deployed Engineer · SCOPE & the 5 Whys · Jobs To Be Done · MoSCoW + VALUE · AI requirements · Writing a PRD**

When AI can write the code, the scarce skill is knowing **what** to build and writing it down so a team can build it. Session 3 was about that path, from a vague request to a document engineers can work from:

| Technique | The problem it fixes |
|---|---|
| **5 Whys** | The client asks for a *solution* ("we need a chatbot"), not the problem behind it |
| **SCOPE** | You don't know what success looks like, how the work is done today, who owns it, what blocks it, or what evidence would prove it worked |
| **Jobs To Be Done** | Requirements written as features, not as the job a real person is trying to get done |
| **MoSCoW + VALUE** | Everything feels important, so nothing ships |
| **Functional vs non-functional** | The team builds the behaviour and forgets speed, safety and quality until it's too late |
| **AI requirements & the ship gate** | You can't tell whether the AI part is good enough to release |
| **The PRD** | Product, design and engineering pull in different directions because nothing is written down |

## The projects
* **Team project · Eastech Recruitment System.** A platform that connects jobs at partner companies with the people Eastech trains: it crawls jobs, helps trainees find the right ones, improves and evaluates their CVs, connects them with referrers inside companies, runs mock interviews with company volunteers, and shows Eastech which training to provide next.
  Teams of 5. Each team owns one subsystem. All five share one database.

  | Subsystem | What it does | Used by |
  |---|---|---|
  | **Intake** | Crawl open jobs from partner companies and job boards; onboard trainee profiles | Eastech staff, trainees |
  | **Enhance** | Improve CVs, evaluate skills, show each trainee their gaps | Trainees |
  | **Match** | Match trainees to jobs; connect them with referrers inside the company | Trainees, referrers |
  | **Coach** | Mock interviews with volunteers from companies; interview prep and scheduling | Trainees, mock interviewers |
  | **Place** | Track applications and hires; metrics that show which training Eastech should provide | Eastech staff |

  Your client is **Eastech staff and your instructor**. The project runs until the end of the course and you present it at **Demo Day**.
* **Personal project · your website.** Your proof of work for recruiters. It runs in parallel, at your own pace. Ship it as early as you can, and no later than Demo Day.

## Homework (this week)
No code this week. You practise every technique from the session on **your** subsystem, then put it together in a PRD.

**Start here:** copy the [answer sheet](ANSWER_SHEET.md). Every lab tells you which part of it to fill in.

| Lab | What you do | You practise | Time | Who | |
|---|---|---|---|---|---|
| [01 · 5 Whys & SCOPE](labs/01_five_whys_and_scope.md) | Dig under 3 requests, then plan and run your discovery with Eastech | 5 Whys · SCOPE · edge cases | 45 min + interview | Team | **Must** |
| [02 · JTBD, MoSCoW & VALUE](labs/02_jtbd_moscow_value.md) | Write the jobs, build a backlog of 10, prioritise it | JTBD · MoSCoW · VALUE | 40 min | Team | **Must** |
| [03 · Fix the requirements](labs/03_fix_the_requirements.md) | Rewrite 10 bad requirements so an engineer could build and test them | FR / NFR · active voice · goals vs features | 30 min | Individual | **Must** |
| [04 · Subsystem PRD v0.1](labs/04_subsystem_prd.md) | Write your team's PRD from the template | Everything above | 2–3 h | Team | **Must** |
| [05 · Website one-pager](labs/05_website_one_pager.md) | Write the one-page PRD for your personal website | Problem · goals · non-goals · metric | 30 min | Individual | **Must** |
| [06 · Self-check](labs/06_self_check.md) | 12 quick questions with answers | Everything | 10 min | Individual | Optional |
| [07 · Ship-gate test set](labs/07_stretch_ship_gate.md) | Write 10 test cases that decide whether your AI feature can ship | Evals · ship gate | 30 min | Team | Stretch |

Templates: [PRD template](templates/PRD_TEMPLATE.md) · [one-pager template](templates/ONE_PAGER_TEMPLATE.md)

**Suggested order:** do Lab 03 and the first part of Lab 01 on your own first. Then meet as a team for Labs 01 (interview plan), 02 and 04.

## Ground rules
* **Eastech is a real client.** Don't invent their answers. If you don't know something yet, write it under *Open questions* with an owner and a date.
* **Numbers need a source.** Every metric in your PRD says where it comes from (Eastech, your own measurement, or "assumption, to confirm").
* **Use AI to move faster, not to think less.** You may use AI tools to draft, but every line must be something your team understands and can defend.
* **The examples in these labs are illustrative.** They show the shape of a good answer, not Eastech's real situation.

## How to submit
Before the next lecture:
* **Each team** posts one PDF or link in the cohort channel with: the Lab 01 discovery notes, the Lab 02 backlog, and the **Subsystem PRD v0.1** (Lab 04).
* **Each student** posts their filled [answer sheet](ANSWER_SHEET.md) (Labs 03 and 05).

The next lecture, **From Requirements to Plan**, starts from your PRDs. Eastech staff and your instructor will give feedback on them.

## Read more
* [Know Your Customers' "Jobs to Be Done"](https://hbr.org/2016/09/know-your-customers-jobs-to-be-done) · Clayton Christensen et al., Harvard Business Review
* [EARS: the Easy Approach to Requirements Syntax](https://alistairmavin.com/ears/) · Alistair Mavin
* [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · Anthropic
