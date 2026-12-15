# Lab 03 · Fix the requirements (no code)

**Covers:** writing requirements engineers can build and test · **Time:** ~30 min · **Deliver:** answer sheet section 03

Each statement below is broken. For each one:
1. Say **what's wrong** (passive / vague / a feature pretending to be a goal / opinion instead of evidence / untestable / missing a non-functional constraint).
2. Say **what kind of statement it should be**: functional requirement (FR), non-functional requirement (NFR), goal, non-goal, or problem statement.
3. **Rewrite it** in active, system-specific voice, numbered (FR-1, NFR-1…), so an engineer could build it and a tester could check it.

All statements are about a fictional version of the Eastech platform. Where you need a number, invent a reasonable one and mark it *(to confirm)*.

| # | Broken statement |
|---|---|
| 1 | The CV should be parsed. |
| 2 | Users need a better experience. |
| 3 | Goal: add AI ranking. |
| 4 | The system should be fast. |
| 5 | Trainees' data must be handled properly. |
| 6 | The chatbot should answer questions about jobs. |
| 7 | Staff think matching trainees to jobs takes too long. |
| 8 | It would be nice if Eastech could see which training works. |
| 9 | The AI should be accurate. |
| 10 | We will build everything in the first version. |

*Worked example:*

| Broken | What's wrong | Type | Rewrite |
|---|---|---|---|
| "The data should be validated." | Passive: validated by whom, when? Untestable. | FR | **FR-7:** The server validates the email format before creating an account. If it is invalid, the API returns 422 with the message "Please enter a valid email address." |

**Hints**
* #3 and #10 aren't requirements. One is a feature pretending to be a goal; the other needs a non-goal.
* #4, #5 and #9 are non-functional. They need a number, a measurement and a condition.
* #7 is an opinion. What evidence would turn it into a problem statement?

## Before you submit
- [ ] All 10 rows: what's wrong, type, rewrite
- [ ] Every FR uses MUST and names the system part that does it
- [ ] Every NFR has a number and says how it's measured
- [ ] Invented numbers are marked *(to confirm)*
