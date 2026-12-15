# Lab 07 · Stretch: write a rules file for an AI coding assistant (optional, no code)

**Covers:** Prompt · Context · Memory · Skills · **Time:** ~20 min · **Optional**

Coding assistants (Claude Code, Cursor, Copilot, Kiro…) load a project rules file into the context **on every session**: `AGENTS.md`, `CLAUDE.md` or `.cursor/rules`. It is context engineering you can see: a small, permanent piece of the context window that you control.

## Your task
Pick a project you know (a uni project, your graduation project, or the code you write at work). Write an `AGENTS.md` of **at most 40 lines** with these sections:

```markdown
# Project: <name>
## What this project is
<2–3 lines: purpose, users, main tech>

## How to run and test
<the exact commands>

## Rules
<5–8 rules the assistant must always follow, e.g. naming, folder layout, "never edit migrations by hand">

## Never
<3 things it must never do, e.g. commit secrets, change the public API without asking>

## When unsure
<what it should do instead of guessing>
```

## Then answer (3 lines)
1. Which line would you **cut** if the file had to be 10 lines? Why is shorter often better here? (Slide: *The context window is a budget*.)
2. Which of your rules is really a **procedure** that deserves its own skill instead of a line in this file?
3. Which rule should be **enforced by the harness** (a hook, a test, a permission) instead of trusted to the model?

📸 Post your file. If you have a coding assistant, try it on one real task with and without the file and write one line about the difference.
