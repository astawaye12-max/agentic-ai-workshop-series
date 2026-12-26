# Agentic AI 101–103: MAJUS NEST Internship Workshop Series

Hands-on companion notebooks for a 3-part internship workshop series on
building AI agents — taught with a public health / HHS administration
focus, using entirely free tools (Google Colab, LangChain, LangGraph, and
the Gemini free-tier API).

Each notebook moves the agent one step further from "chatbot" toward
"autonomous worker": tool use → memory → multi-agent orchestration with
human oversight.

## Workshop 1: Tools — Outbreak Triage Agent
**[Outbreak triage agent](./Agentic_AI_101_Outbreak_Triage_Agent%20%281%29.ipynb)**

Introduces agentic AI as tool-using and reasoning, not just chatting. The
agent takes in an ambiguous public health rumor, searches the live web to
verify it, and returns a structured (JSON) threat assessment —
Low/Medium/High — instead of a free-text paragraph.

**Key concepts:** system prompts as persona/boundaries, tool calling,
structured output, the Thought → Action → Observation loop.

## Workshop 2: Memory — RAG Policy Agent
**[Policy assistant with retrieval-augmented generation](./Agentic_AI_102_RAG_Policy_Agent%20%281%29.ipynb)**

Gives the agent long-term memory via Retrieval-Augmented Generation (RAG).
Instead of searching the open web, the agent reads a specific policy
document, chunks and embeds it into a vector database, and answers
strictly from what it retrieves — refusing to answer questions the
document doesn't cover.

**Key concepts:** document loading/chunking, embeddings, vector search,
grounded (non-hallucinated) answers.

## Workshop 3: Teams — Multi-Agent Advisory Drafting with Human-in-the-Loop
**[Multi-agent advisory drafting with human approval](./Agentic_AI_103_MultiAgent_HITL%20%281%29.ipynb)**

Moves from a single agent to a specialized team: a Researcher, a Writer,
and a Reviewer collaborate to draft a public health advisory — with a
mandatory human approval checkpoint before anything is finalized.

**Key concepts:** LangGraph `StateGraph` orchestration, conditional
routing between agents, `interrupt_before` for human-in-the-loop, why
critical actions in government/HHS contexts should never be fully
autonomous.

## Running these notebooks

1. Download any `.ipynb` file and open it in [Google Colab](https://colab.research.google.com)
2. Run cells top to bottom (Shift+Enter)
3. When prompted, paste a free Gemini API key from [aistudio.google.com/apikey](https://aistudio.google.com/apikey)

No paid tools, accounts, or API keys beyond the free Gemini tier are
required for any notebook in this series.

## Stack

- **Colab** — free hosted notebook environment
- **LangChain** / **LangGraph** — agent framework and multi-agent orchestration
- **Gemini 2.5 Flash** — free-tier reasoning model
- **ddgs** — free web search
- **HuggingFace sentence-transformers** + **Chroma** — free local embeddings and vector database
