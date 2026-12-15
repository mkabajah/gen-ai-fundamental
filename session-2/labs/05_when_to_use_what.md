# Lab 05 · When to use what (no code)

**Covers:** both sessions · **Time:** ~30 min · **Needs:** the slides and this page

This is the most important lab of the week. You don't need to know *how* to build RAG, MCP or an agent yet (each gets its own lecture). You need to know **which one a problem needs, and why**.

## The map you'll use

| Layer | What it gives the model | Reach for it when… | It does **not** fix… |
|---|---|---|---|
| **Prompt** | Clear instructions: role, task, context, example, constraints, output | Wrong format, wrong tone, vague or inconsistent answers | Facts the model doesn't have |
| **Context** | The right information, pasted into this one call | The info is small and you already have it (a contract, an email) | Thousands of documents |
| **RAG** | Finds the right pieces of *your* documents at question time | Many or changing documents; answers must cite a source | Live data, actions |
| **Memory** | Facts about the user, kept across chats | Personalisation: preferences, past decisions | Company knowledge |
| **Tools** | The model *asks*, your code *does* (API, database, calculator) | Live or private data, exact maths, taking an action | Knowing *which steps* to take |
| **MCP** | One standard plug between AI apps and tools/data | The same tools must work in several AI apps | The procedure itself |
| **Skill** | A folder of know-how, loaded only when needed | A repeatable team procedure the model should follow | Access to systems |
| **Workflow** | Fixed steps in code, an LLM call inside some steps | You know the steps in advance | Open-ended problems |
| **Agent** | A loop: the model picks the next tool until done | Steps can't be known in advance | Cheap, fast, predictable tasks |
| **Fine-tuning** | Changes the model's behaviour or style (weights) | Huge volume, fixed format or style, prompting already maxed out | Fresh or changing facts |
| **Guardrails & human approval** | Checks before and after the model; a person approves risky steps | Untrusted input, sending, paying, deleting | Quality of answers |
| **Evals** | A test set that scores the system | Before shipping any change | Anything by itself: it *measures* |

**The rule from the slides:** start with the simplest thing that could work, and only add a layer when you can name the problem it solves.

---

## Part A · 15 scenarios
For each one, write: **(1)** the layer(s) you'd use first, **(2)** why, in one line, **(3)** one thing that would be **overkill**, and why.

Example:
> *“The bot answers in Arabic when users write in English.”*
> **(1)** Prompt. **(2)** It's an instruction problem: add “answer in the user's language” and an example. **(3)** Fine-tuning: weeks of work for a one-line fix.

1. A support bot answers in long paragraphs. The team wants 3 bullet points and a next step, every time.
2. An HR assistant must answer from a 400-page policy manual that changes every month, and show which section it used.
3. Users want the assistant to remember that they prefer Arabic and work in the Nablus office, in every new chat.
4. A banking bot must tell a customer their **current** account balance.
5. Your company wants the same GitHub, Jira and Google Drive connections to work in Claude, in Cursor and in your own internal app.
6. Support has a 12-step refund procedure. Whenever a refund comes up, the assistant must follow it exactly.
7. Every month: read 300 invoices, extract the totals, check them against the purchase orders, enter them into the ERP, email a summary. Same steps every time.
8. A failing build: the cause could be in any of 2,000 files, a dependency or the config. Nobody knows the steps in advance.
9. You classify 50,000 support tickets a day into your company's own 40 categories. Good prompts already reach 85%, you need 95%, and cost per ticket matters.
10. An assistant reads customer emails **and** can send emails on the company's behalf.
11. A user pastes a 2-page contract and asks: “What's the notice period?”
12. Your HR bot answers “10 days” when asked about *leave*, but “I don't know” when asked about *PTO* or *vacation*.
13. You changed the system prompt. Answers *look* better. Your manager asks: “Are you sure it didn't get worse somewhere?”
14. Your agent solves the task but makes 40 tool calls and costs $3 per question, for a job that always has the same 4 steps.
15. Marketing wants every post in the brand's voice. They write 20 posts a month.

## Part B · True or false, and why (one line each)
1. A model with a 1-million-token context window doesn't need RAG.
2. Fine-tuning is the best way to teach a model your company's latest prices.
3. The model learns from my conversation while I'm chatting with it.
4. MCP is a kind of model.
5. An agent is always better than a workflow.
6. If I ask for JSON in the prompt, my code can trust the output without checking.
7. Temperature 0 makes the model always correct.
8. Skills and MCP do the same thing.
9. RAG removes hallucinations completely.
10. With tool calling, the model runs the tool itself.

## Part C · Put them in order
Order from **simplest/cheapest** to **heaviest**, then answer the two questions:

`Agent` · `Prompt` · `Fine-tuning` · `RAG` · `Workflow` · `Context` · `Tools`

1. Why does the rule say to start at the simple end?
2. Pick one jump in your order (for example *Prompt → RAG*). What signal tells you it's time to make that jump?

## Part D · Explain it to a friend (3–5 lines)
Using **one** everyday analogy (a restaurant, a hospital, a library, a new employee…), explain the difference between **RAG**, **memory** and **tools** to a friend who doesn't work in tech. Arabic or English.

---
✍️ Write your answers in your answer sheet ([ANSWER_SHEET.md](../ANSWER_SHEET.md)). We'll go through the scenarios together at the start of the next lecture, so commit to an answer even if you're unsure: being able to defend a choice matters more than being right.
