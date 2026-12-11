# Session 2 · From a smart model to agents

**Prompt engineering · Context engineering · RAG · Memory · Tools · MCP · Skills · Agents · Guardrails**

In Session 1 we opened the model up: tokens, embeddings, next-token prediction. The model is frozen while it answers, so the only thing we control is **what we put in front of it**. Session 2 is about doing that well:

| Layer | The problem it fixes |
|---|---|
| **Prompt** | The model is general-purpose: it doesn’t know who to be, what exactly to do, or which format you need |
| **Context** | Putting everything in the prompt is slow, expensive, and the important part gets lost |
| **RAG** | The model doesn’t know your private, fresh data |
| **Memory** | The assistant forgets you between chats |
| **Tools** | The model can talk, but can’t act or read live data |
| **MCP** | Every AI app needs its own custom integration with every system |
| **Skills** | Access isn’t know-how: the agent doesn’t know your team’s procedures |
| **Agents + harness** | Multi-step work needs a loop, limits, a stop rule and human approval |

## Homework (this week)
This is an **intro** session, so the homework is about *seeing* the layers, not building them. Building a full RAG pipeline, MCP servers and agents comes later, in their own lectures.

| Lab | What you do | Time | |
|---|---|---|---|
| [01 · Prompt lab](labs/01_prompt_lab.ipynb) | Weak → strong prompt, priming, few-shot, step by step, JSON your code can trust. Free in Google Colab, no API key | 25 min | **Must** |
| [02 · Spot the layers](labs/02_spot_the_layers.md) | Inspect 3 AI apps you already use: context, search, RAG, memory, actions | 20 min · no code | **Must** |
| [03 · Break the chatbot](labs/03_break_the_chatbot.md) | Upload a handbook to any chatbot and try six attacks, including prompt injection | 15 min · no code | **Must** |
| [04 · Design challenge](labs/04_design_challenge.md) | Design an AI recruitment assistant: requirement → layer → why → trade-off | 45 min · no code | **Must** |

The labs use a **fictional** [Eastech intern handbook](data/eastech_intern_handbook.md). None of its rules are real.

## Optional previews (for the curious)
Not homework. Small Colab notebooks that preview the later lectures. They run free with a small open model (Qwen2.5); a T4 GPU (**Runtime › Change runtime type**) makes them faster.

| Notebook | Preview of |
|---|---|
| [context_budget](extras/context_budget.ipynb) | Counting tokens, needle-in-a-haystack, a tiny context assembler |
| [mini_rag](extras/mini_rag.ipynb) | Chunk → embed → search → answer with citations (RAG lecture) |
| [memory_bot](extras/memory_bot.ipynb) | A chat that stores facts in a JSON file and uses them next session |
| [tool_calling](extras/tool_calling.ipynb) | Weather, calculator and search tools with validation and an approval gate |
| [tiny_agent](extras/tiny_agent.ipynb) | A coding agent in a sandbox with a step limit and a tests-must-pass stop rule (agents lecture) |

## How to submit
Post in the cohort channel before Session 3:
1. Your table from Lab 02 and your results table from Lab 03.
2. Your design from Lab 04 (PDF, slides or a photo of a clear drawing).
3. One sentence: *the thing that surprised me most this week.*

## Read more
* [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) · Anthropic
* [Introducing contextual retrieval](https://www.anthropic.com/engineering/contextual-retrieval) · Anthropic
* [Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) · Claude docs
* [Prompt Engineering Guide](https://www.promptingguide.ai/) · DAIR.AI
* [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) · Lewis et al., 2020 (the original RAG paper)
* [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) · Liu et al., 2023
* [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) · Anthropic
* [Model Context Protocol](https://modelcontextprotocol.io) · official docs
* [Agent Skills](https://agentskills.io) · open standard
* [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) · Simon Willison
* [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) · Wei et al., 2022
