[English version](readmeEN.md)

# Klauber Fischer

**Engenheiro de IA.** Construo agentes, sistemas RAG e automações com LLMs, da arquitetura ao deploy.

Hoje trabalho com IA na Techfin (TOTVS + Itaú). Antes disso, passei anos implantando ERP em empresas, e é de lá que vem meu foco: IA que resolve um problema de negócio, não só uma demo.

[Portfólio](https://klauberfischer.online/) · [LinkedIn](https://linkedin.com/in/klaubeer) · [klaubeer@gmail.com](mailto:klaubeer@gmail.com)

---

## Projetos em destaque

### [Vértice](https://github.com/klaubeer/vertice-ai) · [demo ao vivo](https://vertice.klauberfischer.online/)
Atendimento multi-agente para uma rede de lojas fictícia. Um roteador encaminha cada pergunta para o agente de cliente, estoque, RH ou BI.

- Busca híbrida (vetorial + BM25) com reranking por cross-encoder
- Tool calling para consultas estruturadas de estoque, em vez de deixar o modelo adivinhar
- Observabilidade com Langfuse

`Python` `Claude` `ChromaDB` `Streamlit` `Langfuse`

### [Sentinela](https://github.com/klaubeer/sentinela-ai) · [ver em GIF](https://github.com/klaubeer/sentinela-ai/blob/main/sentinela.gif)
Avaliação e observabilidade para aplicações com LLM. Um decorator captura cada chamada, e as avaliações rodam em background.

- LLM-as-judge para fidelidade, relevância, toxicidade e coerência, além de detecção de PII
- Detecção de drift e testes de regressão com datasets golden
- Avaliações em fila, sem travar a aplicação monitorada

`Python` `FastAPI` `Celery` `Redis` `PostgreSQL`

### [Cookie Cash](https://github.com/klaubeer/cookie-cash)
Controle financeiro pelo WhatsApp para um negócio de cookies artesanais. Aceita texto, áudio ou foto de recibo e lança tudo em uma planilha.

- Quando a confiança da extração é baixa, o bot pede confirmação antes de salvar
- Webhook responde na hora, e o processamento roda em uma fila assíncrona

`Python` `FastAPI` `GPT-4o mini` `Whisper` `Google Sheets`

### [Postador](https://github.com/klaubeer/postador-ai-agent) · [demo ao vivo](https://postador.klauberfischer.online/)
Agente que conversa com o usuário e gera o post completo: ideia, legenda, hashtags e imagem.

- Um planner coleta o contexto e só então aciona o pipeline de geração
- Cada etapa é um nó independente no LangGraph

`Python` `LangGraph` `FastAPI` `FAISS` `OpenAI`

---

## Outros projetos

| Projeto | O que faz |
|---|---|
| [Trippin'](https://github.com/klaubeer/trippin) | Quatro agentes montam três roteiros de viagem em paralelo |
| [TradeScan](https://github.com/klaubeer/trade-scan) | Backtester de setups para mini-índice, mini-dólar e BITFUT |
| [Data Navigator](https://github.com/klaubeer/ai-metadata-catalog) | Catálogo de metadados com busca em linguagem natural |
| [Markito's](https://github.com/klaubeer/ai-marketing-agency) · [demo](https://mkto.klauberfischer.online/) | Agentes que simulam uma agência de marketing |
| [Review Analyzer](https://github.com/klaubeer/review-analyzer) | Pipeline de ML para sentimento em avaliações de e-commerce |
| [Slack Sales Copilot](https://github.com/klaubeer/slack-sales-copilot) · [vídeo](https://youtu.be/xrpBH9gVwJQ) | Analisa oportunidades de venda dentro do Slack |

---

## Stack

**IA:** OpenAI, Claude, LangChain, LangGraph, CrewAI, RAG, avaliação de LLMs  
**Backend:** Python, FastAPI, Django, Celery, Redis  
**Dados:** PostgreSQL, pgvector, ChromaDB, FAISS  
**Infra:** Docker, Traefik, Linux, GitHub Actions
