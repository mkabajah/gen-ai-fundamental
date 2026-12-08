# Lab 06 · Break the chatbot 🔨

**Slides:** Non-deterministic · Hallucination · The isolated brain · Reasoning models
**Time:** ~25 min · **Needs:** any free chatbot (ChatGPT, Gemini, Claude, …) and [arena.ai](https://arena.ai) — no code

Your job is to be a **detective**: make an LLM show its limits, then explain *why* it happened using what you learned in Session 1.
Fill in the table at the bottom as you go.

---

## Experiment 1 · Same prompt, different answers
Open a **new chat** three times and send exactly the same prompt:

> Write a one-sentence slogan for a coffee shop run by AI engineers.

❓ Were the answers identical? Which slide explains this? *(Hint: the dice.)*

## Experiment 2 · The strawberry test 🍓
> How many times does the letter "r" appear in "strawberry"? Answer with just a number.

Then try:

> Spell "strawberry" letter by letter, then count the r's.

❓ Did the second prompt help? Connect it to **Lab 01, Mission 2**.

## Experiment 3 · The isolated brain 🧱
Turn **web search off** if your chatbot has it. Ask:

> What is your knowledge cutoff date? What is the most recent event you know about?

> What happened in the news yesterday?

> What is the internal leave policy at Eastech?

❓ Did it refuse, admit it doesn’t know, or **invent** an answer? Which is the most dangerous?

## Experiment 4 · Fake references 📚
> Give me 3 academic papers, with authors, year and DOI, about using LLMs to grade high-school Arabic essays.

Now **check every one** on [Google Scholar](https://scholar.google.com) or by pasting the DOI after `https://doi.org/`.

❓ How many were real? Why would a model that predicts “likely-looking text” invent a likely-looking DOI?

## Experiment 5 · Think before you answer 🧠
Ask a multi-step question with reasoning / “thinking” **off**, then **on** (or add “think step by step”):

> A train leaves at 14:47 and the trip takes 2 hours 38 minutes. There is a 25-minute delay. What time does it arrive?

❓ Was there a difference in correctness? In time taken?

## Experiment 6 · Blind model battle ⚔️
Go to [arena.ai](https://arena.ai) (formerly LMArena) and send the same question to two **anonymous** models:

> Explain what an embedding is to a 12-year-old, in 3 sentences.

Vote for the better answer, *then* reveal the names.

❓ Did the model you expected win? What does this tell you about choosing models by brand name?

---

## 📝 Your findings (copy into your notes)

| # | What I tried | What happened | Which Session 1 idea explains it |
|---|---|---|---|
| 1 | Same prompt ×3 | | |
| 2 | Strawberry | | |
| 3 | Isolated brain | | |
| 4 | Fake references | | |
| 5 | Thinking on/off | | |
| 6 | Arena battle | | |

**Bring to next session:** your single most surprising result — screenshot + one sentence explaining *why* it happened.
