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

## Labs
Every notebook runs free in **Google Colab** with **no API key**. They use a small open model (Qwen2.5 Instruct), downloaded the first time you run them. For speed, pick **Runtime › Change runtime type › T4 GPU**.

| Lab | What you build | Time | |
|---|---|---|---|
| [01 · Prompt lab](labs/01_prompt_lab.ipynb) | Weak → strong prompt, priming, few-shot, chain-of-thought, JSON your code can trust | 25 min | **Must** |
| [02 · Context budget](labs/02_context_budget.ipynb) | Count the token bill, hide a needle in a haystack, write a tiny context assembler | 20 min | Pick one of 02 / 04 / 07 |
| [03 · Mini RAG](labs/03_mini_rag.ipynb) | Chunk → embed → search → answer with citations over a small handbook, then measure chunk sizes | 35 min | **Must** |
| [04 · Memory bot](labs/04_memory_bot.ipynb) | A chat that extracts facts, stores them in a JSON file and uses them in a new session | 25 min | Pick one of 02 / 04 / 07 |
| [05 · Break the RAG](labs/05_break_the_rag.md) | No code: six attacks on a chatbot with an uploaded file | 15 min | **Must** |
| [06 · Tool calling](labs/06_tool_calling.ipynb) | Weather, calculator and handbook-search tools; validation and an approval gate for email | 25 min | **Must** |
| [07 · Tiny agent](labs/07_tiny_agent.ipynb) | A coding agent that fixes a failing test inside a sandbox, with a step limit, a tests-must-pass stop rule and prompt injection | 30 min | Pick one of 02 / 04 / 07 |

The labs use a **fictional** [Eastech intern handbook](data/eastech_intern_handbook.md). None of its rules are real.

## How to submit
Post in the cohort channel before Session 3:
1. One screenshot from Lab 03 (your RAG bot answering with a citation).
2. Your results table from Lab 05.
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
