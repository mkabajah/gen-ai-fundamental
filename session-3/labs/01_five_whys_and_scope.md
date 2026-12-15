# Lab 01 · 5 Whys & SCOPE (no code)

**Covers:** the FDE discovery engine · **Time:** ~45 min, plus your interview with Eastech · **Deliver:** answer sheet section 01 (individual) + discovery notes (team)

Clients ask for solutions. Your job is to find the problem underneath, then ask the questions that turn it into requirements.

## Part 1 · Practise the 5 Whys (individual, 15 min)
For each request below, write a chain of "why?" questions until you reach a root cause you could actually fix. Then write one sentence: **what should we build instead, or as well?**

The requests are **fictional** practice, not Eastech's real requests.

1. "Add a button that imports a candidate's LinkedIn profile."
2. "We want AI to write all our job descriptions."
3. "Send every candidate a WhatsApp reminder the day before their interview."

*Worked example (from the slides):*

| Step | Answer |
|---|---|
| Request | "We need an AI chatbot on our careers page." |
| Why? | Recruiters are flooded with candidate emails. |
| Why? | Candidates keep asking: "What's my status?" |
| Why? | After applying, they hear nothing back for weeks. |
| Why? | Recruiters screen every CV by hand, so updates wait. |
| **Root** | **Manual, slow screening.** A chatbot alone would only hide the symptom. Faster screening (Match) plus automatic status updates (Place) fixes the cause. |

**Tip:** if your answer to "why?" is a feature ("because we don't have X"), you haven't gone deep enough. Keep asking.

## Part 2 · Plan your discovery interview (team, 20 min)
Before you talk to Eastech staff, write **10 questions** for your subsystem. Map each one to a SCOPE letter:

| Letter | What you need to learn | Example question |
|---|---|---|
| **S** · Success | What measurable result must improve? | "If this works, what number changes, and by how much?" |
| **C** · Current workflow | How is the work done today, step by step? | "Walk me through the last CV you screened, from inbox to decision." |
| **O** · Owners | Who uses it, who approves it, who pays for it? | "Who says yes before we release this?" |
| **P** · Problems | What constraints block improvement? | "What data are we never allowed to use?" |
| **E** · Evidence | What data will prove the solution worked? | "Where can we see today's numbers?" |

Then add **2 edge-case questions** that *provoke* requirements instead of just asking for them. Remember from the slides: you can never be sure you have every requirement just by asking.
*Examples:* "What should happen if the same person applies twice under two emails?" · "What if a CV is in Arabic and the job post is in English?"

**Rules for good questions**
* Ask about the past ("the last time…"), not the future ("would you like…"). People describe the past accurately and the future optimistically.
* Never put the answer in the question ("Wouldn't AI ranking help?").
* Ask for numbers and where they come from.

## Part 3 · Run it and write it up (team, during your Eastech session)
After the interview, fill this table with **real answers**. Mark anything you're unsure of as *assumption, to confirm*.

| SCOPE | What Eastech said | Source (who / which data) | Confirmed or assumption? |
|---|---|---|---|
| Success | | | |
| Current workflow | | | |
| Owners | | | |
| Problems | | | |
| Evidence | | | |

Finish with the **root problem in one sentence** and the **3 biggest open questions**, each with an owner and a date.

## Before you submit
- [ ] Part 1: three 5-Whys chains, each ending in a root cause and a "build this instead" line
- [ ] Part 2: 10 SCOPE questions + 2 edge-case questions
- [ ] Part 3: SCOPE table filled from the real interview, with sources
- [ ] Root problem in one sentence, and 3 open questions with owners
