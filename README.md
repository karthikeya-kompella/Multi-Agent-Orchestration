# Multi-Agent Orchestration

A LangGraph research assistant in which a **supervisor agent** plans the work
and routes each step to a specialist — web research, knowledge-base retrieval,
code generation or report writing — with a **human approval** step before the
final answer.

> **Status: in progress.** The shared state, supervisor, hybrid knowledge base
> and web search are implemented; the specialist agent nodes and the compiled
> graph (`graph.py`) are being built. See [Roadmap](#roadmap).

---

## Overview

A single LLM call struggles with tasks that need several kinds of work — finding
current information, reading internal documents, writing code and summarising
it all. This project splits that work across agents that share one state object.
The supervisor decides, step by step, which agent acts next and stops when the
report is ready, with an iteration cap so it can never loop forever.

## Architecture

```
                 ┌──────────────────────────────┐
user query ────► │          Supervisor           │ ◄──────────────┐
                 │ structured JSON decision:     │                │
                 │ next_agent, reasoning, subtask│                │
                 └──────────────┬───────────────┘                │
            ┌───────────────┬───┴───────────┬───────────────┐     │
            ▼               ▼               ▼               ▼     │
       Web agent       RAG agent       Code agent     Report agent│
     (DuckDuckGo)   (hybrid search)                         │     │
            └───────────────┴───────────────┴───────────────┼─────┘
                                                            ▼
                                              Human review (interrupt)
                                                 approve / feedback
                                                            ▼
                                                      Final report
```

**Routing rules given to the supervisor**

- Research questions: web search first, then the knowledge base
- Code questions: knowledge base first, then code generation
- Always finish with the report agent
- At the iteration limit (`MAX_ITERATIONS = 6`), go straight to the report

## Features

| Area | Implementation |
|---|---|
| Orchestration | LangGraph `StateGraph`; supervisor returns typed JSON (`next_agent`, `reasoning`, `subtask`) parsed with a Pydantic schema |
| Shared state | `ResearchState` `TypedDict`; list fields use `operator.add` reducers so each agent **appends** findings instead of overwriting them |
| Knowledge base | PDF loading, recursive chunking (1,000 chars, 200 overlap), Chroma vector store persisted to disk |
| Hybrid retrieval | BM25 (30 %) + vector search with MMR for diversity (70 %) via `EnsembleRetriever` |
| Embedding cache | `CacheBackedEmbeddings` + `LocalFileStore`, so documents are never embedded twice |
| Web research | DuckDuckGo search returning title, URL and snippet |
| Human in the loop | Graph compiled with `interrupt_before=["human_review"]` and a `MemorySaver` checkpointer, so a run pauses for approval and can resume |
| Model routing | One OpenRouter key; a strong model for supervision and reports, a fast model for simple steps, a code model for code |

## Tech Stack

| Layer | Technology |
|---|---|
| Agent framework | LangGraph, LangChain |
| LLMs | OpenRouter (Claude 3.5 Sonnet, GPT-4o, GPT-4o-mini) |
| Vector store | ChromaDB |
| Retrieval | BM25 + MMR ensemble |
| Embeddings | OpenAI `text-embedding-3-small` (cached) |
| Search | DuckDuckGo |
| Language | Python |

## Project Structure

```
├── agents/
│   └── supervisor.py      supervisor node: decides the next agent
├── tools/
│   ├── knowledge_base.py  PDF ingestion + hybrid retriever
│   └── search.py          DuckDuckGo web search
├── state.py               shared ResearchState
├── config.py              models, RAG and agent settings
└── graph.py               graph wiring (draft)
```

## Getting Started

```bash
git clone https://github.com/karthikeya-kompella/Multi-Agent-Orchestration.git
cd Multi-Agent-Orchestration
pip install langgraph langchain langchain-openai langchain-community langchain-chroma \
            chromadb rank-bm25 pypdf duckduckgo-search python-dotenv
```

Create a `.env` file:

```env
OPENROUTER_API_KEY=sk-or-your-key
OPENAI_API_KEY=sk-your-key      # for embeddings
```

## Roadmap

- [x] Shared state with append-only reducers
- [x] Supervisor with structured routing decisions
- [x] Hybrid BM25 + MMR knowledge base with embedding cache
- [x] Web search tool
- [ ] Web, RAG, code and report agent nodes
- [ ] Complete `graph.py` (conditional edges, approval routing) and a `main.py` entry point
- [ ] Add `MAX_WEB_RESULTS` to `config.py`
- [ ] Evaluation of answer quality and routing decisions

## Author

**Karthikeya Kompella** — [GitHub](https://github.com/karthikeya-kompella) ·
[LinkedIn](https://www.linkedin.com/in/karthikeyakompella/)
