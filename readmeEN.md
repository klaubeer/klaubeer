[Versão em português](README.md)

# Klauber Fischer

**AI Engineer.** I build agents, RAG systems and LLM automations, from architecture to deployment.

I currently work on AI at Techfin (TOTVS + Itaú). Before that, I spent years rolling out ERP systems in companies, which is where my focus comes from: AI that solves a business problem, not just a demo.

[Portfolio](https://klauberfischer.online/) · [LinkedIn](https://linkedin.com/in/klaubeer) · [klaubeer@gmail.com](mailto:klaubeer@gmail.com)

---

## Featured projects

### [Vértice](https://github.com/klaubeer/vertice-ai) · [live demo](https://vertice.klauberfischer.online/)
Multi-agent support for a fictional retail chain. A router sends each question to the customer, inventory, HR or BI agent.

- Hybrid search (vector + BM25) with cross-encoder reranking
- Tool calling for structured inventory queries, instead of letting the model guess
- Observability with Langfuse

`Python` `Claude` `ChromaDB` `Streamlit` `Langfuse`

### [Sentinela](https://github.com/klaubeer/sentinela-ai) · [see the GIF](https://github.com/klaubeer/sentinela-ai/blob/main/sentinela.gif)
Evaluation and observability for LLM applications. A decorator captures each call, and evaluations run in the background.

- LLM-as-judge for faithfulness, relevance, toxicity and coherence, plus PII detection
- Drift detection and regression testing with golden datasets
- Queued evaluations that never block the monitored app

`Python` `FastAPI` `Celery` `Redis` `PostgreSQL`

### [Cookie Cash](https://github.com/klaubeer/cookie-cash)
Bookkeeping over WhatsApp for a homemade cookie business. It takes text, audio or a photo of a receipt and records everything in a spreadsheet.

- When extraction confidence is low, the bot asks for confirmation before saving
- The webhook replies right away, and processing runs in an async queue

`Python` `FastAPI` `GPT-4o mini` `Whisper` `Google Sheets`

### [Postador](https://github.com/klaubeer/postador-ai-agent) · [live demo](https://postador.klauberfischer.online/)
An agent that chats with the user and produces the full post: idea, caption, hashtags and image.

- A planner gathers context first, and only then triggers the generation pipeline
- Each step is an independent LangGraph node

`Python` `LangGraph` `FastAPI` `FAISS` `OpenAI`

---

## Other projects

| Project | What it does |
|---|---|
| [Trippin'](https://github.com/klaubeer/trippin) | Four agents build three travel itineraries in parallel |
| [TradeScan](https://github.com/klaubeer/trade-scan) | Backtester for Brazilian index, dollar and Bitcoin futures setups |
| [Data Navigator](https://github.com/klaubeer/ai-metadata-catalog) | Metadata catalog with natural-language search |
| [Markito's](https://github.com/klaubeer/ai-marketing-agency) · [demo](https://mkto.klauberfischer.online/) | Agents that simulate a marketing agency |
| [Review Analyzer](https://github.com/klaubeer/review-analyzer) | ML pipeline for sentiment in e-commerce reviews |
| [Slack Sales Copilot](https://github.com/klaubeer/slack-sales-copilot) · [video](https://youtu.be/xrpBH9gVwJQ) | Analyzes sales opportunities inside Slack |

---

## Stack

**AI:** OpenAI, Claude, LangChain, LangGraph, CrewAI, RAG, LLM evaluation  
**Backend:** Python, FastAPI, Django, Celery, Redis  
**Data:** PostgreSQL, pgvector, ChromaDB, FAISS  
**Infra:** Docker, Traefik, Linux, GitHub Actions
