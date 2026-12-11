# Lab 05 · Self-check: both sessions in 12 questions (no code)

**Covers:** Session 1 + Session 2 · **Time:** ~10 min · **Needs:** nothing

Answer each question in one or two lines **before** you open the answer. If you got fewer than 9 right, re-read the slides for the ones you missed. Nobody grades this; it is for you.

## Session 1 · The model itself

**1.** What does an LLM actually do when it “answers”?
<details><summary>Answer</summary>It predicts the next token, adds it to the text, and repeats. Everything else is built on top of that loop.</details>

**2.** What is the difference between a token ID and an embedding?
<details><summary>Answer</summary>The ID says <i>which</i> piece of text it is (a number in the vocabulary). The embedding is a vector that says what it <i>means</i>, so similar meanings sit close together.</details>

**3.** Why does a model hallucinate?
<details><summary>Answer</summary>It produces likely-sounding text; it doesn’t look facts up. If the right fact isn’t in its weights or in its context, it can still produce a confident answer.</details>

**4.** Does the model learn from your chat while you talk to it?
<details><summary>Answer</summary>No. The weights are frozen while it answers. It only “knows” your chat because the chat is sent again inside the context window on every call.</details>

## Session 2 · The layers around it

**5.** A colleague says: “The bot gives a different format every time.” Which layer, and what would you try first?
<details><summary>Answer</summary><b>Prompt engineering.</b> State the output format, give one or two examples (few-shot), and validate the result in code if code reads it.</details>

**6.** Why not just paste the whole 3,000-page policy library into every prompt?
<details><summary>Answer</summary>The context window is finite, every token costs money and time, and the important part gets diluted (lost in the middle). That is the job of <b>context engineering</b>: choose what goes in.</details>

**7.** In one sentence: what does RAG do?
<details><summary>Answer</summary>At question time it finds the relevant pieces of your own documents and puts them in the context, so the model answers from them (and can cite them) without retraining.</details>

**8.** RAG or fine-tuning: “The bot must know today’s job openings.”
<details><summary>Answer</summary><b>RAG.</b> The data changes daily. Fine-tuning changes behaviour and style; it is slow and expensive to redo for fresh facts.</details>

**9.** Name one thing an assistant should never store in memory, and why.
<details><summary>Answer</summary>Secrets (passwords, keys) or sensitive facts about other people. Memory is re-injected later, possibly where it shouldn’t be; good memory needs privacy rules, expiry and an “edit my memory” button.</details>

**10.** With tool calling, who actually runs the tool: the model or your code?
<details><summary>Answer</summary><b>Your code.</b> The model only asks (a structured request). Your code validates it, decides whether to run it, and sends the result back.</details>

**11.** MCP vs a skill, in one line each.
<details><summary>Answer</summary><b>MCP</b> = access: one standard way to connect AI apps to tools and data. <b>Skill</b> = know-how: a folder with your team’s procedure, loaded only when needed.</details>

**12.** What are the three legs of the “lethal trifecta”, and what is the simplest defence?
<details><summary>Answer</summary>Access to private data + exposure to untrusted content + a way to send data out. Remove one leg, and require a human’s approval before anything leaves.</details>

---
**Bonus (no answer given):** pick any AI product you use. Which of the layers above can you *see* it using? Which one do you think it is missing?
