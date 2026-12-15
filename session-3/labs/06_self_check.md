# Lab 06 · Self-check: Session 3 in 12 questions (no code)

**Covers:** Session 3 · **Time:** ~10 min · **Needs:** nothing

Answer each question in one or two lines **before** you open the answer. If you got fewer than 9 right, re-read the slides for the ones you missed. Nobody grades this; it is for you.

## The engineer in the AI era

**1.** If AI can write the code, what is an engineering interview testing now?
<details><summary>Answer</summary>Judgment: clarifying an ambiguous problem, designing the system, delegating to an agent, critically reviewing the output, and owning the result. Code is cheap; knowing what to build and whether it's right is not.</details>

**2.** "Use AI to move faster, not to think less." Give one example of each.
<details><summary>Answer</summary>Faster: drafting boilerplate, summarising docs, generating test data. Thinking less: shipping code you don't understand, or accepting a design without checking trade-offs.</details>

## The Forward Deployed Engineer

**3.** What is the difference between the "old bar" and the "new bar" for an engineer?
<details><summary>Answer</summary>Old bar: build the feature and deliver a working prototype. New bar: own the result and deliver an outcome in production that people actually use.</details>

**4.** Why do prototypes that work in the lab die in the enterprise?
<details><summary>Answer</summary>The gap is contextual, not technical: legacy systems, messy data, vague human needs and compliance rules that the lab never saw.</details>

**5.** A client says: "We need an AI chatbot." What do you do first?
<details><summary>Answer</summary>Ask "why?" until you reach the root problem (the 5 Whys). The request is a solution; you need the problem behind it before you commit to building anything.</details>

**6.** What do the letters in SCOPE stand for?
<details><summary>Answer</summary>Success, Current workflow, Owners, Problems, Evidence.</details>

**7.** Is "I want an AI that ranks CVs" a good Job To Be Done? Why or why not?
<details><summary>Answer</summary>No. It names a technology, not a job. A JTBD describes the circumstance, the job, the outcome and the pain: "When hundreds of CVs arrive, I want a ranked shortlist, so I can start interviews in two days, without reading every CV."</details>

**8.** Your backlog has 10 items and 8 are MUST. What's wrong?
<details><summary>Answer</summary>You haven't prioritised. Use VALUE (value, adoption, effort, uncertainty, exposure) to move items down, and agree at least one WON'T with the client.</details>

## Requirements and the PRD

**9.** Functional or non-functional: "P95 page load under 1.5 seconds."
<details><summary>Answer</summary>Non-functional. It's a constraint on how well the system works, not a behaviour. Leave it out of the PRD and it becomes a late-stage blocker.</details>

**10.** What is a "ship gate" for an AI feature?
<details><summary>Answer</summary>A measurable bar the AI must pass before release: a labelled test set plus a pass threshold (e.g. field accuracy on hand-labelled CVs). If you can't measure it, you can't ship it.</details>

**11.** Why are non-goals called a "secret weapon"?
<details><summary>Answer</summary>Writing down what you are NOT doing stops scope creep, ends off-topic debates in review, and keeps the document short.</details>

**12.** Does "the users table has columns id, name, cv_url" belong in the PRD?
<details><summary>Answer</summary>No. That's the <i>how</i>, which belongs in the design doc. The PRD covers the <i>what</i> and <i>why</i>: business rules, success metrics, user flows, edge cases.</details>
