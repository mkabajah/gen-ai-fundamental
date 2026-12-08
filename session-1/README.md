# Session 1 Lab · Gen-AI Foundations
## How LLMs really work — tokens, embeddings, next-token prediction, attention

Hands-on companion to **Session 1: Gen-AI Foundations**. Every lab matches slides you saw in class.

* ✅ Runs in **Google Colab** — click a badge, no installation
* ✅ **No API keys, no paid accounts** — we use free, open models
* ✅ Each lab ends with 2–3 questions to bring to the next session

---

## 🗺️ The labs

| # | Lab | You will… | Time | Open |
|---|---|---|---|---|
| 01 | **Tokens** | Split text into tokens, compare English vs Arabic, solve the 🍓 *strawberry* mystery, check if a document fits the context window | 20 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mkabajah/gen-ai-fundamental/blob/main/session-1/labs/01_tokens.ipynb) |
| 02 | **Embeddings** | Turn words into vectors, draw a map of meaning, see *cat = قطة = חתול*, build a mini search engine | 25 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mkabajah/gen-ai-fundamental/blob/main/session-1/labs/02_embeddings.ipynb) |
| 03 | **Be the LLM** | See GPT-2’s real probabilities for *“After the rain, the streets were…”*, watch it write token by token, turn the temperature dial | 25 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mkabajah/gen-ai-fundamental/blob/main/session-1/labs/03_next_token.ipynb) |
| 04 | **Attention** | Measure what *bank* pays attention to, and prove the two “banks” become different vectors | 20 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mkabajah/gen-ai-fundamental/blob/main/session-1/labs/04_attention.ipynb) |
| 05 | **Build a tiny LLM** | Write a language model from scratch in plain Python, make it generate, catch it hallucinating | 30 min | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mkabajah/gen-ai-fundamental/blob/main/session-1/labs/05_tiny_llm.ipynb) |
| 06 | **Break the chatbot** | Six detective experiments with free chatbots — no code | 25 min | [Open the guide](labs/06_break_the_chatbot.md) |
| 🎮 | **Play lab** | Interactive websites that show LLMs working in your browser | any | [Open the links](PLAY_LAB.md) |

---

## 📝 Homework for next session

**Required (≈ 1 hour):**
1. Lab **01 · Tokens**
2. Lab **03 · Be the LLM**
3. Lab **06 · Break the chatbot**

**Pick at least one more:** Lab 02, 04 or 05.

**Deliverable — post in the cohort channel before the next session:**
* 📸 One screenshot of your most surprising result
* ✍️ One sentence explaining **why** it happened, using a Session 1 idea (tokens, embeddings, next-token prediction, temperature, attention, context window, hallucination)

**🏆 Bonus challenge:** In Lab 05, train the tiny model on Arabic text, or build a 3-word context model and find the point where it stops *creating* and starts *copying*.

---

## 💻 Running locally instead of Colab (optional)

```bash
git clone https://github.com/mkabajah/gen-ai-fundamental.git
cd gen-ai-fundamental/session-1
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Labs 02–04 download small free models from Hugging Face the first time they run (about 0.5 GB each). Lab 05 runs fully offline.

---

## ❓ Stuck?
* Colab says *“Runtime disconnected”* → **Runtime › Restart and run all**.
* A download is slow → it only happens once per session; grab a coffee ☕.
* Still stuck → ask in the cohort channel with a screenshot of the error.
