# Lab 02 · Spot the layers (no code)

**Covers:** both sessions · **Time:** ~20 min · **Needs:** your phone or laptop and the AI apps you already use

Every AI product you use is the same thing underneath: a model, plus layers around it. In this lab you become an inspector. No code, no setup.

## Pick 3 AI apps
For example: ChatGPT, Claude or Gemini · GitHub Copilot or Cursor · a bank or telecom chatbot · Google search AI answers · WhatsApp / Instagram AI · a translation app.

## For each app, run these 6 checks
Do them in order. Write down what you saw.

| # | Check | Try this | Which layer? |
|---|---|---|---|
| 1 | **Tokens & context** | Paste a very long text (or a long PDF). Does it complain, cut it, or forget the start? | Context window |
| 2 | **Same question twice** | Ask the exact same open question in two new chats. Same answer? | Next-token sampling, temperature |
| 3 | **Fresh facts** | Ask about something from today’s news. Does it search, cite a link, or guess? | Tools (web search) or hallucination |
| 4 | **Your own documents** | Upload a file and ask about page 3. Does it quote it? Cite it? | RAG |
| 5 | **Memory** | Tell it a preference (“answer me in Arabic”). Open a *new* chat. Does it remember? Can you see or delete what it remembered? | Memory |
| 6 | **Actions** | Ask it to *do* something: set a reminder, send an email, run code, book something. Does it act, ask for permission, or only explain? | Tools, agents, guardrails |

## Your table
Copy this and fill it in.

| App | Context window | Search / fresh data | RAG on files | Memory | Actions | Asks permission? |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

## Think about it (3 short answers)
1. Which app felt the “smartest”? Was it the model, or the layers around it?
2. Find one place where an app **hallucinated** or acted with too much confidence. Which layer could have prevented it?
3. Which app would you trust with your email inbox? Why or why not? (Slide: *Prompt injection: when data gives orders*.)

📸 **S6:** one screenshot of the most surprising thing you found. Put your table and answers in your answer sheet ([ANSWER_SHEET.md](../ANSWER_SHEET.md)).
