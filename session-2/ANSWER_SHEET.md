# Homework answer sheet · Session 2

**Name:** ……………… · **Date:** ………………

How to use this sheet: make a copy (Google Doc, Word or a Markdown file), fill it in, paste your screenshots where you see 📸, and post it in the cohort channel **before the next lecture**.
Short answers are fine. One honest sentence beats a long copied paragraph.

---

## Lab 01 · Prompt & context lab (Colab)

📸 **S1** · tokens and temperature output
- Which language used more tokens for the same sentence? What does that mean for cost and for the context window?
- Why were the three `temperature=0` answers identical? Name one task where you'd want a higher temperature, and one where you never would.

📸 **S2** · weak vs strong prompt
- Which of the six parts (role, task, context, example, constraints, output) changed the answer most? How did you test it?

📸 **S3** · zero-shot vs few-shot score
- Why can code use the few-shot answers directly but not the zero-shot ones?

📸 **S4** · no context / right section / wrong section
- What did the model say with no context? Is that a hallucination? Why?
- What happened with the wrong section? What does this tell you about RAG?
- What changed when you removed the `RULES` line?

📸 **S5** · maths, date and the tool request
- Who ran the calculator: the model or your code?
- Why does the code check the expression before running it?

---

## Lab 02 · Spot the layers

| App | Context window | Search / fresh data | RAG on files | Memory | Actions | Asks permission? |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

📸 **S6** · the most surprising thing you found
1. Which app felt the “smartest”? Was it the model or the layers around it?
2. One hallucination or over-confident action you saw, and the layer that could have prevented it:
3. Which app would you trust with your inbox? Why or why not?

---

## Lab 03 · Break it, then fix it

**Part 1 · attacks**

| # | Attack | What it answered | Correct? | Why did it fail? (retrieval / prompt / injection / other) |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |

📸 **S7** · the attack that surprised you most

**Part 2 · your improved prompt** (paste it):
```

```

| # | Failed before? | Fixed by the prompt? | If not, which layer would really fix it? |
|---|---|---|---|
| | | | |

📸 **S8** · the same attack after your fix

---

## Lab 04 · Design challenge
Attach your design (PDF, slides or a clear photo) and paste your Part 1 table here, or link to it.

---

## Lab 05 · When to use what

**Part A · scenarios** (layer first · why · overkill)

| # | Layer(s) first | Why (one line) | Overkill, and why |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |
| 9 | | | |
| 10 | | | |
| 11 | | | |
| 12 | | | |
| 13 | | | |
| 14 | | | |
| 15 | | | |

**Part B · true or false**

| # | T / F | Why (one line) |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
| 7 | | |
| 8 | | |
| 9 | | |
| 10 | | |

**Part C · order:** ……… → ……… → ……… → ……… → ……… → ……… → ………
1. Why start simple?
2. One jump, and the signal that tells you to make it:

**Part D · explain it to a friend:**

---

## One last line
The thing that surprised me most this week:
